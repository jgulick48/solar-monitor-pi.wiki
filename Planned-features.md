*Planned 2026-11-25. Eleven features in four phases; each is its own PR and release. Status is in the table and is updated as they ship.*

## Summary

The box already says when to start the generator and watches the boiler, water and propane. These features make its advice better (it learns the week's rhythm, says when to stop the generator and when power is spare, and looks days ahead), catch more failures (a quiet dongle, a freeze), and make it easier to set up, move and compare over time. The last one lets a second box show a site without a second connection to the inverter's dongle.

| Phase | Feature | Status |
| --- | --- | --- |
| 1 | Weekly usage prediction | Built, in review (PR #92) |
| 1 | Dongle health | Built, in review (PR #93) |
| 2 | "Stop the generator" | Planned |
| 2 | "Good time to run big loads" | Planned |
| 2 | Storm and dull-spell outlook | Planned |
| 2 | Freeze protection | Planned |
| 3 | Snapshot notifications | Planned |
| 3 | First-run check | Planned |
| 3 | Config export and import | Planned |
| 3 | Year-over-year comparison | Planned |
| 4 | Follow another site | Planned |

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

It only advises. An auto-start generator keeps following the inverter's own stop setting.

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

Needs the solar forecast extended from 2 days to 5.

### Freeze protection

- The owner picks the temperatures to watch (boiler probes, the slab, any Home Assistant temperature sensor) and a threshold, 40 °F by default.
- Critical alert when one falls below it for 10 minutes.
- Earlier warning: a forecast low under 20 °F in the next 24 hours while the boiler has a fault, hasn't fired when it should, or the battery is under the low-battery level.
- Critical alerts ignore quiet hours, like the other critical alerts.

Works without the boiler module.

## Phase 3: convenience

### Snapshot notifications

Doorbell rings and people, with the camera's picture, from the cameras Home Assistant now has.

- A Home Assistant automation in the box's package, calling the notifications module's script, so quiet hours and routing apply.
- Per kind (doorbell, person, vehicle, animal, package), the same choices as the display's chimes; a cooldown per camera.
- The Home Assistant app shows the image directly. ntfy needs the image uploaded as an attachment, added second.

### First-run check

One page, a line per item, green or red with what to do about it: dongles found and sending; data being recorded; Home Assistant running and reading the box; location, time zone and forecast; a test notification; cameras playing; the backup stick and last backup; remote access reachable; disk space, temperature and power.

Each module gets a new `check` hook returning its own lines, so the page grows with the modules.

### Config export and import

- Export: one file with the site and module settings and the box's version.
- Import on another box: a preview of what will change, then applied through the same migrations an update uses, so a file from an older release works.
- Passwords, API keys and tokens are left out by default. An option includes them, encrypted with a passphrase the owner types.
- History, Home Assistant's own data and camera recordings are not included: that is what backups are for.

### Year-over-year comparison

A History page: each month beside the same month a year earlier, for solar, use, generator hours and fuel, lowest battery, and propane and water where those modules are on; a Grafana dashboard with the same figures. Sites with less than a year of data show what they have. It reuses the per-day samples the module dashboards already write.

## Phase 4: follow another site

A second box (another building, a relative's house) shows a site's inverters without connecting to their dongles, which cope badly with several clients.

- **Source box:** a *Share this site* switch turns on the bridge's raw-frame feed and creates a read-only login for it, limited to the raw frames. It shows a share code.
- **Following box:** the code is pasted on the setup page. The box runs the bridge's mirror for that inverter and adds it as if it were a local dongle; everything else (display, history, advice) works unchanged. The mirror is read-only and goes stale when the source does.
- **Reaching the source:** first on the same network or a VPN. Later through the source's existing remote-access tunnel, which needs MQTT over WebSocket in the bridge.

## Decisions

| Decision | Why |
| --- | --- |
| Usage prediction is backtested on each site and falls back to the flat average | A weekly pattern isn't guaranteed; a wrong profile would make the generator advice worse |
| The box advises on the generator and spare power; it switches nothing | Modules only monitor; control stays in Home Assistant automations |
| Spare-power notifications off by default | Useful to some, noise to others |
| Config export leaves out secrets unless asked | The file is likely to be emailed or left in a downloads folder |
| Follow another site starts with VPN or same network | Works today with no bridge change; the tunnel route follows |
