*Planned 2026-11-25; all eleven features were built by v0.2.58 (2026-11-25). Each was its own PR. The table says which release has each one. The six roadmap ideas that followed are at the end of the page, then the three features of v0.2.64.*

## Summary

The box already says when to start the generator and watches the boiler, water and propane. These features make its advice better (it learns the week's rhythm, says when to stop the generator and when power is spare, and looks days ahead), catch more failures (a quiet dongle, a freeze), and make it easier to set up, move and compare over time. The last one lets a second box show a site without a second connection to the inverter's dongle.

| Phase | Feature | Status |
| --- | --- | --- |
| 1 | Weekly usage prediction | Built: v0.2.55 (PR #92) |
| 1 | Dongle health | Built: v0.2.55 (PR #93) |
| 2 | "Stop the generator" | Built: v0.2.56 (PR #94) |
| 2 | "Good time to run big loads" | Built: v0.2.56 (PR #95) |
| 2 | Storm and dull-spell outlook | Built: v0.2.56 (PR #96) |
| 2 | Freeze protection | Built: v0.2.56 (PR #97) |
| 3 | Snapshot notifications | Built: v0.2.57 (PR #99) |
| 3 | First-run check | Built: v0.2.57 (PR #100), as the *Check-up* page |
| 3 | Config export and import | Built: v0.2.57 (PR #101) |
| 3 | Year-over-year comparison | Built: v0.2.57 (PR #102), as the *History* page |
| 4 | Follow another site | Built: v0.2.58 (PR #103) |

The usage prediction comes first because the generator advice, spare power and the outlook all need "how much will the house use, and when".

## Phase 1: foundations

### Weekly usage prediction

**Today** the advice assumes the house uses the average of the last 3 days, flat through the day and night. Use follows the week instead (workdays, laundry day, weekends away), and it follows the clock.

**Design.**

- A profile of 168 values, one per hour of the week in the site's time zone: the median load in that hour over the last 4 to 8 weeks. The median ignores one-off days.
- A level factor: how the last 3 days compare with what the profile expected for those same hours, limited to 0.6 to 1.6. Guests, a cold snap or a new freezer raise the whole profile at once instead of waiting weeks.
- Expected load at a time = profile for that hour of the week × level.
- The collector rebuilds it every hour from VictoriaMetrics, so the level stays current, and keeps it in `state/load-profile.json`.

**Proving it.** The same job backtests both methods on the site's own history: for each of the last 28 nights, predict the use from 4 PM to 9 the next morning both ways, with only what was known at 4 PM, and compare with what happened. That window is the one the generator advice has to get right, and it lets a site with no weekly rhythm still gain from the profile's shape through the day. The box uses the profile only when its error is lower, and records both errors so the choice is visible. With under 2 weeks of history, or fewer than 7 nights to test on, it stays on the flat average.

**First result.** On 84 days from a site whose load is nearly constant around the clock, both methods were off by about 0.65 kWh a night, so that site stays on the flat average: the check works as intended.

**Where it's used.** The generator advice's overnight simulation, "lasts about", and in Phase 2 the stop advice, spare power and the outlook. Home Assistant gets *expected use tomorrow* (kWh) with the usual figure for that weekday.

### Dongle health

**Today** the box alerts when a dongle's connection is down. A dongle can also stay connected and send nothing (seen for 10 minutes at a time), which shows only as stale figures.

**Design.** Per dongle, from the bridge's own metrics: seconds since its last valid data, whether it's connected, and reconnects in the last 24 hours. Shown on the status page beside each dongle and sent to Home Assistant. A new alert, *dongle quiet*: connected, but no data for 3 minutes; Home Assistant notifies after 5. Box health already notes a dongle that drops off the network 6 or more times in a day: that points at weak Wi-Fi or too many clients on the dongle.

## Phase 2: advice

### "Stop the generator"

While the generator charges the battery (on the GEN input or through a DC charger), the overnight simulation runs again every few minutes from the current battery level.

- Still short: "About 40 minutes more", from the kWh still needed and the charge rate measured over the last 10 minutes.
- Enough, with a margin (the larger of 0.5 kWh and 5% of the battery): "The generator can be shut down: the battery will last until the sun is back."
- Announced once per run: the wall display, the voice, and a notification through the notifications module.

It only advises. An auto-start generator keeps following the inverter's own stop setting (since v0.2.70 it gets the overnight estimate, but still no stop advice).

**As built (v0.2.56).** For a hand-started generator, as designed. The run time for a DC charger comes from the charger current entered in the generator settings (v0.2.53).

### "Good time to run big loads"

Solar is thrown away once the battery is full. The box says when that is happening or about to.

- Spare power now = what the panels could make (the forecast, calibrated as the advisor does) minus the expected use, counted only while the battery is above 90% or will fill within the hour.
- Shown when it's above 1 kW and expected to last at least an hour: "About 2 kW spare until 3 PM".
- Home Assistant gets *spare power* (W) and *spare until*, so an owner's automation can start a water heater or a charger. The box itself switches nothing.
- A phone notification is optional, off by default, at most once a day.

### Storm and dull-spell outlook

A look 3 to 5 days ahead, once a day in the afternoon and whenever a weather warning appears.

- For each coming day: forecast solar against expected use, carried forward through the battery. The result is the generator hours likely needed over the period.
- With the propane and water modules on, their days left are checked against the same period.
- A text such as: "Three dull days ahead: expect about 6 generator hours; propane is at 34%."
- An active warning (winter storm, high wind, extreme cold) adds a short checklist: charge to full, check fuel, fill water.

**As built (v0.2.56).** The solar forecast reaches 5 days. The outlook speaks up with 2 or more dull days and a battery that would run low, on the wall display and as *Site outlook* in Home Assistant.

### Freeze protection

- The owner picks the temperatures to watch (boiler probes, the slab, any Home Assistant temperature sensor) and a threshold, 40 °F by default.
- Critical alert when one falls below it for 10 minutes.
- Earlier warning: a forecast low under 20 °F in the next 24 hours while the boiler has a fault, hasn't fired when it should, or the battery is under the low-battery level.
- Critical alerts ignore quiet hours, like the other critical alerts.

Works without the boiler module.

**As built (v0.2.56).** A module, off by default, watching up to 4 temperature sensors or thermostats. Differences from the design: the cold alert comes after 5 minutes under the threshold, not 10, and clears 1 °C above it; the earlier warning uses the boiler module's fault and the low battery level; and a third alert says when a watched sensor has given no reading for 30 minutes.

## Phase 3: convenience

### Snapshot notifications

Doorbell rings and people, with the camera's picture, from the cameras Home Assistant now has.

- A Home Assistant automation in the box's package, calling the notifications module's script, so quiet hours and routing apply.
- Per kind (doorbell, person, vehicle, animal, package), the same choices as the display's chimes; a cooldown per camera.
- The Home Assistant app shows the image directly. ntfy needs the image uploaded as an attachment, added second.

**As built (v0.2.57).** Doorbell rings (warning) and people (info), chosen per kind under Cameras, with a cooldown per camera. ntfy shows the picture as a link through remote access, so only while remote access is on; nothing is uploaded.

### First-run check

One page, a line per item, green or red with what to do about it: dongles found and sending; data being recorded; Home Assistant running and reading the box; location, time zone and forecast; a test notification; cameras playing; the backup stick and last backup; remote access reachable; disk space, temperature and power.

Each module gets a new `check` hook returning its own lines, so the page grows with the modules.

**As built (v0.2.57).** The *Check-up* page in the header, problems first. Later checks added their own lines: panels and inverters (v0.2.58).

### Config export and import

- Export: one file with the site and module settings and the box's version.
- Import on another box: a preview of what will change, then applied through the same migrations an update uses, so a file from an older release works.
- Passwords, API keys and tokens are left out by default. An option includes them, encrypted with a passphrase the owner types.
- History, Home Assistant's own data and camera recordings are not included: that is what backups are for.

**As built (v0.2.57).** As designed, with one difference: the export that includes secrets, encrypted with a passphrase, is run from the box's command line, not from the page.

### Year-over-year comparison

A History page: each month beside the same month a year earlier, for solar, use, generator hours and fuel, lowest battery, and propane and water where those modules are on; a Grafana dashboard with the same figures. Sites with less than a year of data show what they have. It reuses the per-day samples the module dashboards already write.

**As built (v0.2.57).** Solar, use, generator hours, propane and water, with the weather beside them (average temperature, heating degree days, wind, strongest gust), since a colder month explains more propane or generator time. The box stores each finished day's totals and went back over the data it already had. Added later: the day's highest load (v0.2.58) and the lowest battery level (v0.2.61). Generator fuel is on the Generator page and in the monthly report, not on this page.

## Phase 4: follow another site

A second box (another building, a relative's house) shows a site's inverters without connecting to their dongles, which cope badly with several clients.

- **Source box:** a *Share this site* switch turns on the bridge's raw-frame feed and creates a read-only login for it, limited to the raw frames. It shows a share code.
- **Following box:** the code is pasted on the setup page. The box runs the bridge's mirror for that inverter and adds it as if it were a local dongle; everything else (display, history, advice) works unchanged. The mirror is read-only and goes stale when the source does.
- **Reaching the source:** first on the same network or a VPN. Later through the source's existing remote-access tunnel, which needs MQTT over WebSocket in the bridge.

**As built (v0.2.58).** Share code, read-only login and TLS, on the same network or a VPN. The route through the remote-access tunnel is not built. A test with two real boxes is still to do.

## After the plan: the roadmap ideas

Six ideas from the [roadmap](https://github.com/jgulick48/solar-monitor-pi/blob/main/docs/roadmap.md) followed the eleven features. All are built.

| Idea | Release | What it does |
| --- | --- | --- |
| Panel and inverter checks | v0.2.58 (PR #104) | A PV string under 20% of its usual share for 2 hours, or an inverter's output under 10% for 30 minutes. The usual shares are learned over 4 weeks; nothing to set up |
| Underperformance alert | v0.2.58 (PR #104) | The whole site under 40% of what the sunlight should give for 2 full hours (snow, dirt, a tripped breaker). Not judged with the battery at 95% or more |
| The box's own health | Already there (built 2026-11-21, before the plan) | Temperature, power, disk and dongle drop-outs, with a test notification on the start page |
| Overload warning | v0.2.58 (PR #105) | An inverter, or one of its 120 V legs, at 90% of its limit on a 1-minute average. The day's highest load is kept in the history |
| Generator fuel and cost | v0.2.59 (PR #107) | Fuel and cost per run and per month: the owner's measured gallons per hour, else a typical figure for the generator's size at the load the run carried. Worked out when shown, so a corrected size or price reprices the whole log |
| Monthly report | v0.2.61 (PR #110) | One notification on the 1st after 8:00 and a *Report* page: last month's solar, use, highest load, lowest battery, generator hours with fuel and cost, propane and water, beside the same month a year earlier, with battery health and the last backup |

Two smaller items shipped in v0.2.62 (PR #111): the Grafana dashboard *Battery and generator*, and the advisor's monthly generator figures taken from the generator log.

## v0.2.64: three features for a site nobody lives at

Released 2026-11-28, each its own PR, for the first field site: a hand-started generator, a boiler, and often nobody there. None was tried on real hardware before release, so the timings and margins are first guesses.

| Feature | PR | What it does |
| --- | --- | --- |
| Probe board on the check-up page | #113 | Three lines read straight from the board's own web page, not through Home Assistant: on the network or not, what each probe port reads by number and name, and the clamps and heat call. The box remembers which ports have had a probe; one that had a probe and has none now is red ("No probe answers on P3 (Boiler supply)"), an unused port is only listed. *Forget missing probes* on the setup page clears the memory |
| Generator follow-through | #114 | A notice when the generator has run 3 minutes and when it has been off 5: run time, energy, fuel and cost, battery before and after; a stop while the box still said "keep it running" is a warning with the kWh still needed. While a hand-started generator is needed and not running, a reminder each time the battery falls 10 more points and one "start it now" within 2 hours of the low-battery level, never within 30 minutes of the last word. Fuel on hand: gallons entered on the Generator page, counted down with each run, with one warning under 2 hours of running |
| Away mode | #115 | A new optional module with one switch (start page, setup page, optional last day away). While on: freeze protection's cold level is raised 5 °F and a forecast hard freeze is told whatever the heat and battery say; a battery warning within 15 points of the low level; any water pump run is told, at most every 6 hours; and a daily report at 08:00, titled "All is well" when the check-up page has nothing red and no alert is open |

**Already there, unchanged:** Home Assistant's first "start the generator" alert, its reminder before sunset, the 4-hour repeat of critical alerts and the "it can be shut down" notice. The generator work adds to these.

**How they are built.** The generator's decisions are in `setup/genwatch.py` and away mode's in `setup/away.py`, both plain functions with their state in one file each; the modules send through the same alert path as everything else. Away mode only monitors. Config export carries away mode's margins and report time and the generator's switches, but not the fact of being away or the fuel count.

**v0.2.65 (2026-11-28, PR #116)** added a list of sections down the left side of the setup page and made the sections easier to tell apart; see [Modules design](Modules-design), *Setup page*.

**v0.2.66 (2026-11-28, PR #117)** sizes a module's tiles on the wall display to fit their panel, after the boiler panel had parts cut off; see [Modules design](Modules-design), *Main panel and rotation*.

**v0.2.67 to v0.2.69 (2026-11-28, PRs #118 to #120)** are about a screen on its side: the picture can be turned by 90°, 180° or 270°; on a vertical screen the cameras keep their shape; and the two cameras can sit side by side or one on top of the other. v0.2.68 also put the setup page's sections in alphabetical order and fixed a test that failed now and then (`test_reachable`). See [Modules design](Modules-design), *A screen on its side or upside down* and *Setup page*.

**v0.2.70 (2026-11-28, PR #121)** gives an auto-start generator the overnight battery estimate, which until then was only worked out for a generator started by hand:

- **Wording.** "The generator will probably run: at the usual use the battery reaches 25% about 02:15, before the sun is back. About 4.2 kWh more is needed." A dull tomorrow gives the "tomorrow looks dull" form. When the battery lasts, the note is the same "No generator needed tonight: about 54% at sunrise ..." as for a hand-started generator.
- **Where it shows.** A plain note on the wall display (not a warning); in Home Assistant, `sensor.site_generator_advice` with the new state `expect`, the new `binary_sensor.site_generator_expected`, and the automation *Solar: the generator is expected to run*: one information notice once the estimate has held 10 minutes, withdrawn when it improves or the generator starts. Away mode's low-battery warning carries the text too.
- **What an auto-start generator still does not get.** "Start the generator", the reminders that follow the battery, "run it N hours" and "the generator can be shut down"; nothing is said while it runs, because the inverter decides.
- **Limit.** The estimate counts down to the *Low battery alert* level, not the inverter's own generator start level, which the box does not read. The setup page says to set the two near each other.
- **Checked.** On the Pi 5 test box, set to auto-start, the "no generator needed" form showed after the update. The "will probably run" wording and its notification have not been seen on a box, and the rule that nothing is said while the generator runs has no test of its own.

What is left is on the roadmap under *Before relying on it*: a field test on the real Pi and an upgrade test. The first field box was updated to v0.2.64 and v0.2.65 on the days they were released.

## Decisions

| Decision | Why |
| --- | --- |
| Usage prediction is backtested on each site and falls back to the flat average | A weekly pattern isn't guaranteed; a wrong profile would make the generator advice worse |
| The box advises on the generator and spare power; it switches nothing | Modules only monitor; control stays in Home Assistant automations |
| Spare-power notifications off by default | Useful to some, noise to others |
| Config export leaves out secrets unless asked | The file is likely to be emailed or left in a downloads folder |
| Follow another site starts with VPN or same network | Works today with no bridge change; the tunnel route follows |
| The monthly report takes its figures from the History page's stored days | Two pages that add up a month separately would sooner or later disagree |
| A box installed or updated after the 7th makes last month's report but doesn't send it | A report arriving weeks late reads as a fault |
| Panel and inverter checks compare each string with its own learned share | No panel sizes per string to enter, and shading that is normal for a string doesn't alert |
| Generator fuel and cost are worked out when shown, never stored | A corrected generator size or fuel price then applies to every past run |
| The advisor uses the generator log only when the log covers the whole period | A log that is still catching up would show months with no generator time |
