# Solar monitor wiki

Design notes for the solar monitor box: a Raspberry Pi image that watches EG4 / LuxPower inverters, runs Home
Assistant and a wall display, and grows through optional modules. How to install and use the box is in the
[README](https://github.com/jgulick48/solar-monitor-pi#readme); this wiki holds the designs and the decisions behind them.

| Page | What it covers | Status |
| --- | --- | --- |
| [Design decisions](Design-decisions) | Every decision that shaped the box, newest first, with the reason | Kept current |
| [Modules design](Modules-design) | Core plus built-in optional modules; module interface, settings, wall display, rollout phases | Phase 1 features moved (v0.2.34); cameras and a phone-first Home dashboard in Home Assistant (v0.2.52) |
| [Boiler, propane and notifications](Boiler-propane-and-notifications) | Notifications routing, propane tank tracking, boiler monitoring with a limited automatic reset, efficiency | Notifications (v0.2.36, ntfy on the box v0.2.47), Propane (v0.2.37) built; boiler monitoring v0.2.40, panels v0.2.41, resets v0.2.42, efficiency v0.2.43: all built; Grafana dashboard v0.2.46; probe carrier PCB and enclosure v0.2.49; firmware installed from the setup page v0.2.50; firmware for revision 3 ESP32-P4 chips v0.2.60 |
| [Water module](Water-module) | Water pump, storage tank and water meter from Home Assistant: run time, use per day, days of water left, leak and pump alerts | Built (v0.2.45); Grafana dashboard v0.2.46 |
| [Planned features](Planned-features) | The eleven features planned on 2026-11-25, in four phases, with what was built and where it differs from the design; then the six roadmap ideas that followed, and v0.2.64's probe board check, generator follow-through and away mode | All built: phases 1 to 4 in v0.2.55 to v0.2.58, the roadmap ideas by v0.2.61, two smaller items in v0.2.62, three features in v0.2.64, the setup page's section list in v0.2.65, module tiles sized to fit the wall display in v0.2.66, screen rotation and vertical-screen camera layouts in v0.2.67 to v0.2.69, the battery estimate for an auto-start generator in v0.2.70 |
| [Roadmap](https://github.com/jgulick48/solar-monitor-pi/blob/main/docs/roadmap.md) | What is left: the field test and the upgrade test | In the repository |

Releases and what changed in each are on the [releases page](https://github.com/jgulick48/solar-monitor-pi/releases).
