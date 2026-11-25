# Solar monitor wiki

Design notes for the solar monitor box: a Raspberry Pi image that watches EG4 / LuxPower inverters, runs Home
Assistant and a wall display, and grows through optional modules. How to install and use the box is in the
[README](https://github.com/jgulick48/solar-monitor-pi#readme); this wiki holds the designs and the decisions behind them.

| Page | What it covers | Status |
| --- | --- | --- |
| [Design decisions](Design-decisions) | Every decision that shaped the box, newest first, with the reason | Kept current |
| [Modules design](Modules-design) | Core plus built-in optional modules; module interface, settings, wall display, rollout phases | Phase 1 features moved (v0.2.34); cameras and a phone-first Home dashboard in Home Assistant (v0.2.52) |
| [Boiler, propane and notifications](Boiler-propane-and-notifications) | Notifications routing, propane tank tracking, boiler monitoring with a limited automatic reset, efficiency | Notifications (v0.2.36, ntfy on the box v0.2.47), Propane (v0.2.37) built; boiler monitoring v0.2.40, panels v0.2.41, resets v0.2.42, efficiency v0.2.43: all built; Grafana dashboard v0.2.46; probe carrier PCB and enclosure v0.2.49; firmware installed from the setup page v0.2.50 |
| [Water module](Water-module) | Water pump, storage tank and water meter from Home Assistant: run time, use per day, days of water left, leak and pump alerts | Built (v0.2.45); Grafana dashboard v0.2.46 |
| [Planned features](Planned-features) | The next eleven features in four phases: usage prediction, dongle health, generator and spare-power advice, outlook, freeze protection, snapshots, first-run check, config export, year-over-year, following another site | Planned 2026-11-25 |
| [Roadmap](https://github.com/jgulick48/solar-monitor-pi/blob/main/docs/roadmap.md) | Feature ideas not yet started | In the repository |

Releases and what changed in each are on the [releases page](https://github.com/jgulick48/solar-monitor-pi/releases).
