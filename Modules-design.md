*Design written 2026-11-22. Phase 1 (today's features moved into modules) is done as of v0.2.34; the setup page has an Optional features switch per module.*

The solar monitor should become a core plus optional **built-in modules** with one common shape, not an open plugin system. New kinds of equipment (water tanks, boilers, mini splits) come in through the Home Assistant the box already runs, not through device drivers written here. Dedicated modules are written only where they add logic Home Assistant doesn't have.

## Goals and non-goals

The aim is to let each site turn on only what it has, and to add new kinds of equipment without making the two largest files bigger.

**Goals**

- A site chooses its modules on the setup page: cameras, weather, generator, water, heating, mini splits and so on.
- Every module has the same shape, so adding one touches its own files, not `display.py` and `solar_web.py`.
- Equipment that Home Assistant already supports needs no new code here: pick its entities and it shows up.
- A module that is off costs nothing: no service running, no polling, no tile, no setup section.
- Existing boxes update without losing settings or history.

**Non-goals**

- **No third-party plugins.** Every module lives in this repository, is reviewed and tested here, and ships in a release. See *Security and Pi 4 resources*.
- **No device drivers** for equipment Home Assistant already handles.
- **No new user interface framework.** The setup page and the wall display stay plain server-rendered HTML and one page of JavaScript.

## Today

Six features are already optional, but each one is switched on in its own way and wired into the same few large files by hand. `display.py` is 1,325 lines and `solar_web.py` 1,654 lines (v0.2.26).

| Feature | How it's switched on | Where it's wired |
| --- | --- | --- |
| Cameras | Camera list in `display.json`; UniFi Protect section | `display.py` (go2rtc config, page slots, sounds), `protect.py`, `solar_web.py` (two setup sections) |
| Weather | `weather` flag in `display.json` | `wx.py`, `weather.py`, collector loop (30 and 10 min), `display.py` page block, `solar_web.py` (station push endpoints) |
| Generator | `generator` in `site.json` (none, manual, auto) | `genlog.py`, collector loop (5 min), `display.py` advice, `ha_fields` |
| Voice announcements | `speak` flag; Compose profile `tts` | `tts.py`, `display.py` sounds, `solar_web.py` progress page |
| Backup | Compose profile `backup`; USB stick section | `backup.py`, `solar-backup.timer`, `ha_fields` |
| Remote support | Compose profiles `support` and `tunnel` | `support.py`, `tunnel.py`, `solar_web.py` sections |

The pattern to keep is the Compose profile: an optional service that simply isn't started. The pattern to remove is the rest: a new feature today means edits in the setup page, the collector loop, the wall display page and its data, and the Home Assistant fields, all in shared files.

## At a glance

![architecture · core, modules, Home Assistant](images/modules-architecture.png)

Home Assistant supplies device states; modules add settings, collection, tiles and alerts through one manifest; the core runs them and stays the only code that touches the setup page, display and outputs.

## The module interface

A module is one Python package under `setup/modules/<name>/` with a manifest. The core finds the modules, asks which are enabled, and calls only those. Every contribution is optional: a module provides only the parts it needs.

```python
# setup/modules/water/__init__.py
MODULE = Module(
    id="water",
    title="Water storage and use",
    default_enabled=False,
    requires=["homeassistant"],          # other modules it builds on
    settings=WaterSettings,               # dataclass: defaults, validation, migration
    compose_profile=None,                 # or a profile name for an extra service
    every={300: collect},                 # collector hooks: seconds -> function
    tiles=[tank_tile, use_tile],          # wall-display tiles
    alerts=check_alerts,                  # -> list of {id, level, text}
    ha_fields=ha_fields,                  # extra /api/ha fields
    dashboard="water.json",               # Grafana dashboard, provisioned when enabled
    setup_section=setup_section,          # HTML for its setup-page fieldset
)
```

| Contribution | What the core does with it |
| --- | --- |
| `settings` | Stores them in `state/modules/<id>.json`; renders defaults; validates the form; runs `migrate()` on update |
| `setup_section` | Adds the module's fieldset to the setup page, with an on/off switch at the top. As built there are two kinds: `form_section` (fields saved by the main form's *Save site settings*) and `setup_section` (a form with its own button, shown in a box under *Saved separately*, v0.2.48) |
| `compose_profile` | Adds the profile to the stack when enabled, so its service starts; removes it when disabled |
| `every` | Runs each hook in the collector on its own schedule; a failing hook is logged and retried, never stops the others |
| `tiles` | Registers tiles with the wall display (see *Wall display*) |
| `alerts` | Merged into the display's alerts and the Home Assistant alert list |
| `ha_fields` | Merged into `/api/ha`, prefixed with the module id to avoid clashes |
| `dashboard` | Planned as copied in when enabled; as built (v0.2.46) the module dashboards always ship and show nothing while their module is off |

Metrics a module writes to VictoriaMetrics are named `<id>_<what>_<unit>` (for example `water_tank_level_percent`), so dashboards and alerts never collide.

Modules talk to the core through a small API (`core.vm_query`, `core.vm_import`, `core.site`, `core.ha_states`), never by importing `display.py` or `solar_web.py`. That keeps the large files from growing and lets each module be tested on its own.

## Home Assistant devices

One generic module, `ha_devices`, turns chosen Home Assistant entities into wall-display tiles, VictoriaMetrics history and alerts. The box already runs Home Assistant (2026.11.2, in the stack), which supports tank sensors, flow meters, boilers, ESPHome devices and multi-zone mini splits (Tuya, Midea, Daikin, Mitsubishi and others). Writing drivers for those here would rebuild that, badly.

**How the states reach the box.** The module writes Home Assistant's `mqtt_statestream` settings into the managed package (as `solar_setup` already does for `packages/solar_monitor.yaml`), listing only the chosen entities. Home Assistant then publishes their states to the box's own Mosquitto, so no Home Assistant token has to be created or stored. A collector hook subscribes, keeps the latest values for the display, and writes numeric states to VictoriaMetrics as `ha_<entity>` with the unit as a label.

**On the setup page**, the user adds entities from a searchable list (read from Home Assistant's registry) and gives each:

- a **tile kind**: level (gauge with low/high marks), temperature, power, on/off, or text
- a **label** and, for levels, a **capacity** (for example 500 gal) so the tile can show volume as well as percent
- an optional **alert**: below / above a value for a time, or a state for a time ("pump on for over 30 min")

**Limits.** It shows what Home Assistant knows, nothing more. It does no unit conversions beyond the display's own unit setting. Anything that needs logic across several entities (days of water left, a boiler's temperature difference) belongs in a domain module, which can build on `ha_devices` for its inputs.

### The other way: the box in Home Assistant

Besides reading Home Assistant, the box puts its own things into it, so the Home Assistant app is the way to check on the place when away (through remote access):

- **Cameras (v0.2.52, PR #87).** Once UniFi Protect is connected on the setup page, the box adds Home Assistant's own UniFi Protect integration with the same API key, in its API-key-only mode (Home Assistant 2026.11). That gives live video, snapshots, detections and doorbell events, without a second Protect login. It writes the config entry once, while Home Assistant is stopped. An integration the owner deletes stays deleted, and one the owner added with a Protect login is left alone.
- **Home dashboard (v0.2.52, PR #87).** A phone-first YAML dashboard, *Home*, written by the box from its enabled modules and the camera entities in Home Assistant's registry. It shows alerts and generator advice, battery and solar, the cameras (the wall display's picks first), a short section per enabled module, and today's totals with links to the Solar and Energy pages. Home Assistant re-reads YAML dashboards when they're opened, so the box can rewrite it (every 5 minutes, when anything changed) without restarting Home Assistant. Like the Solar dashboard it's replaced on every change: owners copy cards into a dashboard of their own to customise.
- **Camera names follow Protect (v0.2.51, PR #85).** The wall display and the voice keep a copy of the picked cameras' names. The box checks Protect's names every 5 minutes, and whenever the setup page lists the cameras, so a rename in Protect reaches both without changing the stream links.

## Domain modules

A domain module is worth writing only when it adds logic Home Assistant doesn't have, as the battery-high estimate and the generator advice do for solar. Each takes its inputs from `ha_devices` entities, so it works with any brand of sensor.

| Module | Inputs (HA entities) | What it adds | Wall-display tile |
| --- | --- | --- | --- |
| Water (**built, v0.2.45**: [Water module](Water-module)) | Pump plug power, tank level, water meter: each optional | Days of storage left at the usual use (last 7 days); daily use; leak alert when water is used in every hour from 1 to 5 am; pump run time and starts; pump alerts (nonstop, low power, over nameplate, rapid cycling) | Pump, pump today, tank, water left, used today |
| In-floor heating | Boiler supply and return temperature, burner or pump state, optional fuel level | Supply/return difference, run time and cycles per hour (short-cycling alert), heat delivered when there's a flow reading, fuel days left | Supply/return temperatures, *running 38% of the last hour* |
| Mini splits | Per zone: climate entity, power, room temperature | Energy per zone and per day, which zone is drawing now, electric-heat use, COP estimate once there is enough steady data (the method from an earlier site's fit) | Zone list: mode, setpoint vs room, watts |

**Order:** water first. It's the simplest, with the clearest everyday value ("how long will the water last"), and the leak alert is a strong reason to have it. Heating and mini splits follow when a site with that equipment can test them.

**Voice announcements** are a module of their own, not part of cameras (decided 2026-11-22). The voice module runs the speech service and offers an announcement service other modules call: cameras for what they see today, and later a stopped boiler, a water leak, or "start the generator" and "the generator can be shut down". The speech service runs only while the voice module is on.

## Wall display

The wall display's layout is hand-built around the solar tiles, the weather block, the chart and two camera slots. Modules get on it through **panels** (decided 2026-11-23, PR #71), not by changing that layout.

**A panel** is data, never HTML from the module: a title, an alert level (none, warning, red), a short note, and up to eight tiles, each a label, a value, a line under it, a colour from the display's own set, and an optional bar. The page draws every panel the same way, so the look stays consistent, the page stays one file, and a module can't break its script. A module whose panel fails is left out, not the whole screen.

**Main panel and rotation:**

1. One panel is the **main panel**, chosen under Setup → Screen. Its tiles stay on top all the time. Solar is the default; a module can take its place (a site that mostly cares about its heating can put the boiler there).
2. The other panels **take turns in the chart's place**: the solar chart, then each module's panel (and the solar figures, when a module is the main panel), every 15 seconds by default (10 to 60), with page dots. The cameras keep their own slots and their own rotation.
3. A panel with an alert comes first in the order, and one that turns red is shown at once; its note also stays in the notes row while it waits its turn.
4. `?panel=<id>` on the display's address pins one panel, for testing and screenshots, like `?layout=`.
5. **A module's tiles are sized to fit (v0.2.66, PR #117).** The panel in the chart's place has only the chart's height, and a module's values are text of any length (`112° / 104°`, `24k BTU/h`). The boiler panel's second row of tiles was clipped and long values ran past their tiles. The page now steps the tiles' size down in 5% steps, to 45% at the least, until every row is inside the panel and every value is inside its tile; smaller tiles also fit more to a row. It runs when a panel takes its turn, after the notes are drawn (they take height from the panel) and when the window changes size. The line under a value wraps instead of ending in an ellipsis. The solar tiles are not changed. This was released without having been seen in a browser.

**A screen on its side or upside down (v0.2.67 to v0.2.69, PRs #118 to #120):**

1. **Turning the picture.** *Setup → Screen → Picture turned* offers 0°, 90°, 180° and 270°. The setting (`rotate` in `display.json`) is the value for `wlr-randr --transform`. The kiosk sets it together with the screen mode when it starts; its user can't read the settings file, so it asks the web server (`/display/power`). The screen power service, which already asks that address every few seconds, turns a running picture when the choice changes, so nothing has to be restarted. Which way 90° goes is the compositor's; setup says to choose 270° if it comes out the wrong way up. A touch screen's touches are not turned.
2. **Cameras keep their shape.** On a portrait screen the camera places used to be taller than wide and the picture was cropped to fill them. Since v0.2.68 the camera row is exactly as tall as two 16:9 pictures side by side (28.125% of the width), a picture of another shape is shown whole, and the figures get the rest of the height.
3. **Side by side or stacked (v0.2.69).** *Cameras on a screen on its side* chooses between the two cameras side by side (the default: small cameras, most room for the figures) and one on top of the other, each at the screen's full width. Stacked, two cameras take 112.5% of the width in height, about 63% of a 9:16 screen. The figures go in what is left, with the layout unit sized so about 46 units of height fit and the tiles in one row. It applies only at 2:3 or taller; a squarer screen has no room left and stays side by side.
4. None of this was seen in a browser when it was written. The owner tried the rotation on the test box's vertical screen (that is where the cropped cameras were found); the stacked layout had not been reported on when this was written. The figure of 46 units is an estimate: if the bottom of the figures is cut off when stacked, that is the number to change.

**Constraints to keep:** everything is tested in the kiosk's DejaVu Sans font at 1920×1080 and 1280×720; tiles keep the burn-in drift; the page stays light enough for a Pi 4 that also decodes two camera streams.

## Settings, updates and migration

Existing boxes must update to the module version with nothing to redo. Each module's settings live in `state/modules/<id>.json` with a `version` number, and the module's `migrate()` brings older files up to date when the box updates.

- **First update to the module system:** a one-time migration moves today's scattered settings into module files: cameras and weather from `display.json`, generator from `site.json`, the `tts`, `backup`, `support` and `tunnel` profiles from the stack. Each module starts **enabled exactly when the feature was in use before**, so no screen or service changes.
- **Backups** include `state/modules/`, so a restore brings the module choices back.
- **Turning a module off** keeps its settings and history; it only stops its service, hooks, tiles and dashboard. Turning it back on resumes where it was.
- **A module removed in a later release** has its settings file kept but ignored, and its release notes say so.
- **Safety net:** the existing `update.sh` rollback (restore the previous version if the stack doesn't come back) still covers a bad migration.

## Security and Pi 4 resources

**Why only built-in modules.** The box runs its services as root, holds the site's passwords and API keys, and can be reached through remote support. Code from outside this repository would run with all of that. Keeping modules in the repository means each is reviewed, tested in CI and shipped in a signed-off release, like the rest of the box. This can be revisited later with a sandbox (a separate container with no access to the host or secrets), but not in this design.

**Resources.** Today's box already runs nine services plus the kiosk browser decoding camera streams. To keep a Pi 4 comfortable:

- A disabled module costs nothing: no container, no collector hook, no page code running.
- Collector hooks share the existing collector process; no new process per module.
- `ha_devices` reuses the box's Home Assistant and Mosquitto; it adds no service.
- A module that needs its own service (like `tts` today) declares a Compose profile and states its memory use on its setup section.

## Rollout

Three phases, each a series of normal-sized PRs and releases. Each phase starts only when the previous one's gate is met.

1. **Move today's features into modules, with no behaviour change.** Build the module interface and the core's loader, then move cameras, weather, generator, voice, backup and remote support into it one PR at a time, plus the one-time settings migration.
   - Gate: the test box and the first field box update through every release with identical screens, settings and Home Assistant fields; `display.py` and `solar_web.py` are well under half their size.
2. **Add `ha_devices` and the tile registry.** Statestream setup, the entity picker on the setup page, the fixed tile kinds, priority placement and paging.
   - Gate: a site shows at least three Home Assistant entities (for example a tank level, a temperature and a switch) on the wall display and in Grafana, with an alert that fires and clears.
3. **Domain modules, one at a time,** starting with water, then heating and mini splits when a site with that equipment can test them.
   - Gate per module: a week of real data on a site that has the equipment, and its numbers checked by hand (as with the battery-high estimate).

Phase 1 is most of the work but carries no feature risk: it is the refactor every later phase depends on.

**Setup page (decided 2026-11-22).** Weather, cameras and voice keep their settings in the setup page's main form, so phase 1 reorganizes that page instead of keeping it identical. An **Optional features** fieldset at the top has one switch per module, and each module's fields get their own fieldset under the same Save. The gate for these steps: the wall display, Home Assistant fields and saved settings stay identical, and the setup page changes only in layout.

**Saving made clear (v0.2.48, PR #78).** The owner found it unclear what saved on its own and which button saved what. Nothing auto-saved, but test buttons inside the main form reloaded the page from the saved settings (losing unsaved edits) and then said "Saved: …". Now:
- The main form's button is **Save site settings**, in a bar pinned to the bottom of the window that shows **Unsaved changes** once anything is edited; leaving with unsaved edits asks first.
- Test and restart buttons inside the form run through the page's script (header `X-Solar-Action: 1`, a JSON reply) and show their result beside the button, so edits stay. Without the script they still reload the page, saying "Done:".
- Sections with their own forms (cameras, SSH access, remote support, remote access) sit under **Saved separately**, each in a box, with buttons that name what they save.
- **A list of sections down the left side (v0.2.65, PR #116).** The page had grown to about twenty sections and was hard to find things on. A list beside it has two groups, *Saved together* and *Saved separately*, and each entry jumps to its section. A small script highlights the section in view and puts a dot on sections of the main form with unsaved changes. Under 1000 px wide the list is a row of buttons under the header. The list is built on the server from the finished page (the main form's top-level fieldsets and each module section's heading), so a module registers nothing and a new section appears by itself. Sections are also styled apart: a coloured left edge, a tinted background and a framed heading, green for the main form and blue with an "own button" tag for the separately saved ones. Released without having been seen in a browser; the first field box showed the list complete with every link resolving.
- **Sections in alphabetical order (v0.2.68, PR #119).** Each group is ordered by name, in the list and on the page itself, so a section is found the same way in both. *Optional features* stays first, because it decides which other sections there are. A module's hidden field that sits before its section moves with it; field names are unchanged, so saving is not affected.
- A changed feature switch says it takes effect on *Save site settings*.

**Progress:** backups (v0.2.27), remote access and remote support (v0.2.29), feature switches and weather (PR #57). Next: voice, then cameras, then the generator.

## Open questions

- [ ] Is MQTT statestream the right way to get Home Assistant states, or should the box create a Home Assistant token and use its API (needed anyway if a module ever controls a device)? Yes
- [ ] Should modules ever **control** equipment (turn off a mini split's electric heat on low battery, as another site does), or only monitor? Control needs confirmation rules and a much higher bar for testing. Answer: modules should not control equipment, that should be handled by automation within HA and not done external to it.
- [ ] Which sites can test which modules: who has a water tank sensor, a boiler, multi-zone mini splits? (The first field box has a boiler and a metered water pump; no tank sensor or water meter yet.)
- [ ] Is the Pi 4 the minimum hardware, or should module-heavy sites be pointed to a Pi 5?
- [x] Does Grafana stay per-module dashboards, or one site dashboard that grows a row per enabled module?

  Answer (v0.2.46): one dashboard per module (*Boiler*, *Water*) beside the Solar overview. They ship as files in the stack and are always there, empty while their module is off, rather than being added and removed by the module switch: simpler, and a module's history stays browsable after it is turned off.
