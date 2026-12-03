*Design written 2026-11-23 for the first field box, updated the same day. Notifications (v0.2.36), Propane (v0.2.37), the probe board and radios (v0.2.38), Home Assistant states for the modules (v0.2.39) the boiler module's monitoring (v0.2.40), wall-display panels (v0.2.41) the boiler resets (v0.2.42) and the efficiency figures (v0.2.43) are built: every step of the rollout; see Rollout and Open questions. The probe board's carrier PCB and printed enclosure followed (v0.2.49, fixes in v0.2.50), and the box installs the board's firmware itself from the setup page (v0.2.50). A DIN-rail version of the carrier and case followed in v0.2.63 (PR #112); it is not yet built or printed. The board's lines on the check-up page came in v0.2.64 (PR #113).*

## Summary

Three new modules for the neighbor's box: **Notifications** decides where alerts go (the HA phone app, ntfy, or both), **Propane** tracks the tank like the batteries (level, usage, days to empty, fill-ups), and **Boiler** watches the propane boiler and lets an HA automation power-cycle it when it fails, a limited number of times.

The modules only monitor, as all modules do. The one thing that switches anything is the boiler reset automation in Home Assistant, and it stops after 1 reset per 6 hours or 2 per 24 hours. Notifications comes first, because the other two send through it.

## The heating system

The boiler is a **Ruud RUCBH199DVLP**, a propane condensing *combi* boiler (the same unit as the Rheem Prestige RCBH199DVLP): it heats its own loop, which feeds the floor loops through a pump panel, and it also makes the house's hot water. Heating input modulates from 18,000 to 120,000 BTU/h (about 1.3 gal of propane an hour at full fire), hot water up to 199,000 BTU/h, up to 95% AFUE, with an outdoor reset sensor. It has **no data connection**, so everything the box knows about it comes from its plug, the probes, the thermostat and the water pump. Only the boiler is on the wall plug; the thermostat and the loop controls run from a separate 24 V supply, so a reset never takes them offline.

Between the boiler and the floors is a **Hydro-Smart HSPS120LT pump panel**: a boiler (primary) pump and a floor (secondary) pump joined by closely spaced tees, an air separator, expansion tank, strainer and fill valve, rated for 150 °F at most. There is **no mixing valve**: the floors get the boiler's own water temperature, so the boiler's outdoor reset is the only thing setting the floor temperature. The panel's **Taco SR501** relay, on its own plug, starts both pumps when the thermostat calls and passes the call to the boiler. The thermostat is a **Honeywell T6 Z-Wave**.

![heating system · what is powered from where, and where the probes go](images/boiler-heating-system.png)

The thermostat's call for heat is the heating demand, probe 5 on the hot-water outlet shows a hot-water draw (the water pump's power backs it up), the boiler plug's power draw shows what the boiler is doing, and the other probes show whether heat is made and delivered.

## Hardware

The temperatures come from DS18B20 probes on a wired, PoE-powered Waveshare ESP32-P4-ETH board running ESPHome, plugged into a carrier board with eight probe ports (three probes required); the rest is two metering plugs, the Mopeka tank sensor and the thermostat.

| Part | Connection | What it does | Must have |
| --- | --- | --- | --- |
| Probe board: Waveshare ESP32-P4-ETH with its PoE module | Ethernet (PoE) | Reads the probes; ESPHome, connected to Home Assistant | A PoE switch port or injector; near the boiler and manifold; not isolated, so its first install is over USB with the Ethernet cable unplugged (from the box's setup page, see below) |
| Probe 1: floor supply | DS18B20 on port P1 | In the manifold's supply well | Required. Stainless waterproof probe with silicone cable; thermal paste in the well |
| Probe 2: floor return | DS18B20 on port P2 | In the manifold's return well | Required. As probe 1 |
| Probe 3: boiler supply | DS18B20 on port P3 | On the metal fitting at the boiler outlet | Required. Clamped with paste, insulated over |
| Probe 4: boiler return | DS18B20 on port P4 | On the boiler's return fitting | Optional: shows whether the boiler condenses (return under about 130 °F). As probe 3 |
| Probe 5: hot-water outlet | DS18B20 on port P5 | On the combi's domestic hot-water outlet pipe: jumps within seconds of any hot-water draw | Optional: without it the water pump's plug signals a draw. As probe 3 |
| Probe 6: slab near the boiler | DS18B20 on port P6 | In a sensor conduit in the slab if one was poured (mid-floor, between two tubes), else on the floor surface in an inside spot out of the sun | Optional, monitoring only: the thermostat's air temperature stays in control |
| Probe 7: slab far | DS18B20 on port P7 | As probe 6, at the far end of the floor's loops (the coolest part of the slab) | Optional: with probe 6, how evenly the slab heats |
| Optional: heat-call sense | The carrier's HEAT terminal | The Taco SR501's call to the boiler, wired, independent of the Z-Wave thermostat | An isolated 24 VAC sensing input (optocoupler) |
| Optional: pump current | Clamps on 3.5 mm plugs, into the carrier's CT1 and CT2 jacks | The panel's boiler and floor pumps actually running | Split-core clamps with 3.5 mm plugs (no cutting), one per pump |
| Metering plug, boiler | Zigbee | Boiler power reading and the reset switch | 15 A rating; power-on state set to **on** so the boiler returns after an outage |
| Metering plug, water pump (120 V) | As the boiler's | Backup hot-water signal (the pump also runs for cold water); also the [Water module](Water-module)'s pump input | The same model as the boiler's; power-on state **on**; the pump's nameplate running amps well under the plug's 15 A; monitoring only: no automation switches it |
| Zigbee coordinator: SONOFF Dongle Max (Dongle-M), PoE | Zigbee | The metering plugs now, and Zigbee devices added later | On Ethernet in a central spot, no USB on the box; EFR32MG24 chip, so Zigbee2MQTT uses its ember adapter over TCP (the address and port its web page shows); kept in Zigbee coordinator mode (it can be switched to a Thread radio, but only one at a time); a Zigbee channel clear of the Wi-Fi (15, 20 or 25) |
| Z-Wave controller: SONOFF Z-Wave 800 PoE Dongle Max (Dongle-MZG23) | Z-Wave | Talks to the thermostat | On Ethernet, no USB on the box; Z-Wave JS UI connects to it over TCP (the address and port its web page shows); US region; the network's security keys live in Z-Wave JS UI's data, which the box's USB backup must include (lose them and every device has to be paired again) |
| Tank level sensor | Bluetooth | Mopeka Pro Check on the 500 gal horizontal tank, above ground | Built: the propane module (v0.2.37) |
| Thermostat | Z-Wave | Honeywell T6 Z-Wave: call for heat, room temperature | 24 V with batteries, on the loop controls' supply; on an inside ground-floor wall, out of the sun and away from the stairwell |

**Probe wiring.** Each probe has its own port and its own 1-Wire bus on its own GPIO (v0.2.49), so the port *is* the probe's identity: no addresses to find, a long slab run doesn't load the others, and a failed probe takes out only itself. P8 is spare. Each port is a 3-pin pluggable terminal (3.81 mm, or open-ended 5.08 mm on the `-508` boards; see *Assembly fixes* below) (3V3, data, ground: three wires, not parasite power) with its own 4.7 kΩ pull-up on the carrier; twisted pair such as Cat5 works for tens of feet.

**Carrier board and enclosure (v0.2.49).** A 100 × 60 mm two-layer carrier (`esphome/carrier/`: the KiCad board is generated by a script and routed with Freerouting; through-hole and SMD versions, Gerbers in the repository) takes the ESP32-P4-ETH with its PoE module on headers, four probe ports on each long side, the HEAT terminal, the two CT jacks, and headers for an SSD1306 OLED, a wake button and spare GPIOs. The PETG enclosure (`esphome/enclosure/`, OpenSCAD) splits along the top of the terminals so the board drops in. It has screw tabs, the RJ45 flush with the wall, holes for BOOT, RESET and the lid's wake button, a window for the OLED, and labels as a second colour for multi-material printers. A test checks the case against the board (standoffs under the mounting holes, port windows, jacks), added after the standoffs drifted once (fixed in v0.2.50).

**DIN-rail version (v0.2.63, PR #112; not yet built or printed).** A second layout of the same carrier, 111.5 × 88 mm, for a 35 mm top-hat rail (`din-tht` and `din-smd` in `esphome/carrier/`). Every port is on the GPIO it has on the box board, so the firmware and the parts list are the same. CT1, CT2 and P1–P4 are on the top edge; the network jack, P5–P8 and HEAT are on the bottom; the sides are clear so other modules can sit against it.

**Circuit diagram, and R10 is 47 kΩ (2026-12-01, PR #122; on `main`, no release).** The carrier had no schematic, because the boards are built by a script from a list of parts and nets. `esphome/carrier/schematic.py` now draws one, and the [carrier's README](https://github.com/jgulick48/solar-monitor-pi/tree/main/esphome/carrier#circuit) shows it:

![Circuit diagram of the carrier board](https://raw.githubusercontent.com/jgulick48/solar-monitor-pi/main/esphome/carrier/schematic.svg)

- **The heat-call input works on AC.** U1 is a PC814 (EL814 on the SMD boards), the AC-input type with two LEDs back to back, so one conducts on each half of the 24 VAC cycle. The look-alike PC817 has one LED and must not be fitted: on AC it sees half the cycle, and the other half puts about 34 V across an LED rated for a few volts in reverse.
- **R10, the pull-up on GPIO46, went from 10 kΩ to 47 kΩ.** R9 gives the LEDs about 2 mA on average, and an 814 of the lowest rank passes as little as 20% of that, which could only just pull 10 kΩ (0.33 mA) low. 47 kΩ needs 0.07 mA. The footprint is the same, so the copper and the Gerbers did not change; the factory parts list uses LCSC C17713. A board already built with 10 kΩ works with most parts and only needs R10 swapped if its heat call never reads on.
- **Kept in step by a test.** `tests/test_carrier.py` fails when the drawing is out of date or disagrees with the board script on the ports, the pins or the values.
- **Not checked.** The drawing was not seen rendered when it was written, the board files were edited as text and not rebuilt or opened in KiCad, and the transfer ratios behind the 47 kΩ choice are from memory of the datasheets. No carrier has been built yet.

**Assembly fixes: 3.81 mm blocks and PJ-307 jacks at the edge (2026-12-03, PRs #123 and #124; on `main`, no release).** Assembling the first box boards turned up three problems and a silkscreen error. The boards are now box v3 and DIN v3 (printed on the back); all four variants were rebuilt and both cases updated.

- **Ports are 3-pin 3.81 mm blocks.** Two 5.08 mm plugs did not fit side by side on ports 16 mm apart. A 3.81 mm block (15EDG-3.81, or Phoenix MC 1,5/3-G-3,81) is 12.9 mm wide and leaves about 3 mm between neighbours, so the ports stay on the same centres and the case windows have not moved. Spreading 5.08 mm blocks out was not possible on the DIN board, whose bottom row is full.
- **The clamp jacks take the PJ-307 hole pattern** (five pins, five pegs, 1.5 × 0.8 mm slots). The CUI SJ1-3523N and SJ1-3525N share it, so either fits.
- **The jacks sit 1.8 mm nearer the edge, over a notch.** The collar now stands 2 mm past the board and reaches into the case wall's hole. It is 6 mm across on a 5 mm body, so it hangs about 0.5 mm below the board's top: each jack has a 4.4 × 1.4 mm notch in the board edge under it. The earlier boards had no notch, so a jack could not have seated flat.
- **Every block's face is 0.6 mm past the board's edge.** DIN v2 had its bottom row (P5–P8 and HEAT) 2 mm inside the edge, to keep the pin tails off two of the case's latch screws under P6 and P7. DIN v3 (2026-12-03, PR #125) puts that row at the edge and moves those screws 0.9 mm in the case, so their heads sit beside the tails (3.3 mm centre to centre). The DIN base, latch and latch guide need reprinting.
- **Header labels sit on their pins (PR #124).** OLED, BTN and SPARE each had one text string beside the row, which drifted off the 2.54 mm pins. Every label is now placed from its own pad.
- **Cases.** Block width 12.9 mm, jack axis 2.5 mm above the carrier (it was a 3.0 mm guess), new HEAT pin positions; base and cover STLs re-rendered for both.
- **Not checked.** Nothing was built or printed. The PJ-307 dimensions are from three makers' drawings and the 3.81 mm header's from KiCad's Phoenix footprint, not from parts in hand; the jack's 2.5 mm axis height is half the drawn body height, not a dimensioned figure.

**Boards for 3.81 or 5.08 mm blocks, and a case window per port (2026-12-03, PR #126; on `main`, no release).** Open-ended 5.08 mm headers (2EDGR: no side walls, 15.24 mm wide) do fit side by side on the 16 mm port spacing, so both sizes are kept.

- **Eight boards.** `build.sh` builds every board in both sizes: `tht`, `smd`, `din-tht`, `din-smd` with 3.81 mm blocks, and the same four with `-508` for 5.08 mm. The 5.08 mm boards are the current design (PJ-307 jacks at the edge, per-pin header labels, 47 kΩ R10) with the original 5.08 mm footprint. The size is printed on the back next to the version.
- **Which 5.08 mm header.** Only open-ended ones. Closed-ended headers (2EDGRC, Phoenix MSTBA) are 16.6 to 17.2 mm wide, more than the spacing, which is what went wrong on the first boards.
- **A window per port.** Each port's window in the case is 0.5 mm wider than its block on each side, in place of one long window a row. With 3.81 mm blocks a 2.1 mm post stands between neighbours. 5.08 mm blocks are wider than the spacing, so their windows run together: `base-508.stl` and `din-base-508.stl` are the bases for those boards (the `term` setting in the case files). Covers and all other parts are shared.
- **Not checked.** Nothing was built or printed. The posts stand free in the base until the cover closes them, and whether they print cleanly is untested. Two open-ended 5.08 mm plugs have under a millimetre between them on paper. The windows keep the 13 mm height made for 5.08 mm plugs, because the cases split at the window top.

The DIN case (`esphome/enclosure/boiler-probes-din.scad`) is 116.9 mm along the rail (under seven 17.5 mm modules), 93.4 mm high and 45.2 mm deep, plus 5.5 mm behind for the rail. The base and cover join with four M3 × 12 screws into pillars that stand in notches in the board's edge. The OLED, the WAKE button and the labels are on the front. Two printed hooks hang on the rail's top edge. A sliding latch catches the bottom edge: a slider in a guide on the back, with a zigzag spring printed in one piece with it, released by pulling a tab below the case with a screwdriver. Hooks, guide and the spring's anchor screw on from inside with eight M3 × 6 screws.

| From the front | From behind: hooks and the sliding latch |
| --- | --- |
| ![DIN case from the front](images/boiler-din-case-front.png) | ![DIN case from behind](images/boiler-din-case-back.png) |

Two things differ from the box: RESET can't be reached with the cover on (BOOT can, through the left wall), and the case is 93.4 mm high, a little over the usual 90 mm. Tests check the case against the board and keep the latch's screws 5 mm from the port pins. Still to verify on a first print: the hook and latch fit on the rail (a 1.0 mm rail edge is assumed), the spring's force, and the pillars' fit in the notches.

**On the check-up page (v0.2.64, PR #113).** The box's check-up page has three lines for the board, read straight from the board's own web page (`boiler-probes.local`), not through Home Assistant, so they work while probes are being plugged in: whether it is on the network, what each port reads by number and name, and what the two clamps and the heat call read. The box remembers which ports have had a probe. A port that had one and has none now is red ("No probe answers on P3 (Boiler supply)"), which is what a pulled plug or a loose wire looks like; a port that never had one is only listed as unused. *Forget missing probes* on the setup page clears the memory after a probe is taken out on purpose. Not yet tried against a real board.

**Installing the firmware from the box (v0.2.50).** The setup page's *Boiler probe board* module:

- names the eight ports (the names go into Home Assistant and onto the OLED);
- builds the firmware on the box with ESPHome's own container and the box's own encryption key and update password (the first build downloads about 2 GB: ESPHome and the ESP32 toolchain);
- installs it over USB the first time (the ESP32 plugged into the Pi, PoE unplugged) and over the network after that;
- adds the board to the box's Home Assistant with the key, so nobody types it.

**Probe accuracy.** Each DS18B20 is ±0.5 °C, so a difference between two probes can be off by up to about 2 °F, around 12% of a 15 °F floor difference. The boiler module zeroes each pair against each other (1 and 2, 3 and 4) whenever the pumps have been off long enough for both to read the same, and keeps the learned offsets. Putting the probes in one cup of water before installing gives a first offset.

## Notifications module

**Built and released in v0.2.36** (PR #65), as below. Recipients are chosen on the box's setup page: every phone with the Home Assistant app, or only the ticked ones; ntfy on ntfy.sh or the owner's own server, recommended when remote access is set up.

Every alert on the box goes through one place, `script.solar_notify` in the box's HA package, and the Notifications module decides what that script does. Modules call it through the existing HA webhook; HA automations (the boiler reset, the existing solar alerts) call it directly.

| Channel | How it reaches the phone | Setup on the box | Notes |
| --- | --- | --- | --- |
| HA phone app | HA's push relay to the companion app | Pick the phones (`notify.mobile_app_*`) | Needs the app signed in to the box, remotely through the Cloudflare tunnel |
| ntfy | A topic on ntfy.sh or another server, or ntfy on the box itself (v0.2.47) | Server URL, topic, optional token; or "this box" | Works without the HA app; on ntfy.sh use a long random topic and a token |
| Wall display | Voice module announcement + chime | Already there | For critical alerts only, during display on-hours |

Each alert carries a **priority**, and the module routes by priority:

- **Critical** (boiler failed after reset, freeze risk, propane under 10%): every chosen channel, ignores quiet hours, repeats every 4 hours until cleared.
- **Warning** (boiler reset started, propane under 20%, device offline): chosen channels, held during quiet hours.
- **Info** (boiler running again, propane filled, daily summary): one channel, never at night.

The same alert is not sent twice within 30 minutes. The module's page shows the last 100 sent alerts, a test button per channel, and quiet hours (default 22:00 to 07:00). The existing solar alerts move onto it without changing what they say.

### ntfy on this box

**Built: v0.2.47 (PR #77).** The ntfy channel can post to an ntfy server running on the box itself, instead of ntfy.sh or a server of the owner's. Nothing about the alerts then passes through anyone else's server. It is chosen on the setup page under Notifications, ntfy, *Where*: "this box" or "a server". "This box" needs remote access (the box's own Cloudflare tunnel) and is greyed out without it, since the phones have to reach the server from anywhere.

- **The server:** the `ntfy` compose service (the official ntfy image, pinned), started only while chosen. It listens on the box's localhost only; the tunnel carries it to the phones at `<name>-ntfy.<domain>`, next to the box's own address. The route and its DNS record are added and removed with the choice, follow a rename of remote access, and go when remote access is turned off.
- **Locked down:** the server denies everything by default, with no sign-up, no logins on the web and no web app. Two accounts are written into its config, both with generated secrets kept in the box's secrets file:
  - `box` can only post to the alert topic, with an access token; the module posts over localhost.
  - `phone` can only read that topic, with a password.
- **Phones:** the setup page shows what to enter in the ntfy app: the server address, the topic, the user `phone` and its password. A button makes a new password; phones then need it entered again.
- **iPhones:** Apple only delivers pushes through ntfy.sh's account, so for each message the box sends ntfy.sh a wake-up that carries only a hash of the topic, never the message. The phone then fetches the message from the box itself.

Tested on the test Pi with a real server: the box's token posts, the phone's password reads, and everything else is refused (anonymous, the box reading, the phone posting, another topic, a wrong password, the web app, sign-up). **Not tested yet:** the live Cloudflare route and the phone apps. The first field box has no remote access of its own, so it stays on the HA app.

## Propane module

The Propane module treats the tank like the battery bank: a level, a rate of use, a time to empty, and a log of fill-ups. It works on its own and does not need the boiler module.

**Level.** The sensor's reading becomes percent and gallons from the tank size entered on the setup page (a tank is filled to 80% at most). Ultrasonic readings move with temperature and sloshing, so the level is a 1-hour median and usage is computed from that.

**Usage.** Daily use is the drop in level, ignoring rises. It is shown per day and per month, with cost from a price per gallon under Prices. When the boiler module is on, its burner time splits use into *heating*, *hot water* and *everything else* (the boiler's firing rate is unknown, so the split is by burner time, scaled to the gallons the tank actually lost); when the generator module is on with a propane generator, its run hours are split out too.

**Days to empty.** Gallons above a 10% reserve divided by the expected daily use. Heating use follows the weather, so expected use is the last 14 days' gallons per heating degree day times the coming week's degree days from the Open-Meteo forecast the box already fetches. Before 14 days of data it uses the plain 7-day average.

**Fill-ups.** A rise of more than 10 points within 2 hours is a fill: it logs the date, the gallons delivered and the level after, and sends an *info* alert ("Propane filled: +180 gal, now 78%"). The log shows gallons per fill and the days between fills.

**Alerts.** Under 20%: warning, order propane. Under 10%: critical. No reading for 6 hours: warning. While propane is under 10% or has no reading, the boiler automation sends "Propane low" instead of resetting the boiler.

The module adds a propane card to the wall display, a page with level and use over 90 days, and HA sensors for level, gallons, daily use and days to empty.

## Boiler module

**Monitoring built in v0.2.40** (PR #70); the resets come after a week of it has been reviewed. What is built:

- **Setup:** a field for each role that lists Home Assistant's entities of the right kind (temperature sensors for the probes, a `climate` entity for the thermostat, power sensors for the plugs, current sensors for the clamps), with each one's value now. Floor supply, floor return and boiler supply are required; the thermostat and the boiler plug's power are recommended, because the fault rules need them; the rest are optional and each says what it adds. The chosen entities go through the Home Assistant state feed and are kept in VictoriaMetrics.
- **Learned:** each probe pair's offset (after 30 quiet minutes: no call, burner off, temperatures steady; a pair over 2 °C apart at rest is flagged as a probe problem instead), and the boiler plug's three power levels from a day of readings (or a burner threshold entered in setup).
- **Every minute:** the state (idle, heating, hot water, unclear), burner runs with their kind and length, per-day burner, heating and hot-water minutes, and the boiler supply against the outdoor temperature (the outdoor reset curve).
- **Fault rules** as below, **logged only**. Until the curve is learned, "the supply is cold" means it has fallen to within 2 °C of the floor return.
- **Alerts** through the notifications module: floor supply too hot, freeze risk, sensors offline for 30 minutes (switchable). The burner running 30 minutes with no call and no draw is logged. The water pump running without the burner is left out for now: the pump also runs for cold water, so the monitoring week has to show whether it is useful first.
- **Without the boiler plug** the burner can't be seen: heating is judged from the floor difference and the fault rules stay off.
- `/boiler` page, a start-page card, Home Assistant sensors (*Site boiler state*, *Site boiler fault*, *Site floor heat difference*, *Site boiler burner today*) and `boiler_*` metrics.

The module combines the signals into one boiler state (idle, heating, hot water, fault) and the HA automation acts on a fault. The plug's power levels differ per boiler, so the module learns them in the first week: controls only, pump, and pump plus fan and burner.

**Heating or hot water.** The boiler is a combi, so the burner also fires for every hot-water draw, with no call from the thermostat, and like most combis it pauses heating while it makes hot water. Each burner run is classed as:

| Run | Signals |
| --- | --- |
| Hot water | Burner power while probe 5 (hot-water outlet) is rising or hot; the water pump running backs it up |
| Heating | Burner power while the thermostat (or the wired heat-call sense) calls, probe 5 idle, and probe 3 rising |
| Unclear | Anything else: logged, never acted on |

Probe 5 answers within seconds of a hot-water draw, so it decides; the water pump runs for cold water too and a pressure tank lets small draws pass without it, so the pump is only a backup when probe 5 is offline. Fault rules only look at heating, and pause during a hot-water draw and for 10 minutes after it.

**Outdoor reset.** The boiler aims for a cooler supply in mild weather, so "cold" and "too hot" are learned against outdoor temperature (from the box's weather data) rather than fixed numbers.

| Fault | Condition | Held for |
| --- | --- | --- |
| Not running on demand | Thermostat calling, no hot-water draw, plug power at controls-only level | 15 min |
| Running but no heat | Fan and burner power drawn with no hot-water draw, probe 3 has not risen 5 °C | 10 min |
| Stopped during a call | Power dropped to idle while the thermostat still calls, and probe 3 is below its learned low point for the outdoor temperature | 10 min |

A modulating boiler stops when its water is hot, so a stop only counts when the supply is also cold.

![boiler reset automation · 2 checks, 3 outcomes](images/boiler-reset-flow.png)

**Safe to reset** means all of these: the plug, the probes and the thermostat are online; propane is above 10% with a recent reading; the heating season switch is on; and the reset limit is not reached. **Heat back** means the burner draws power, probe 3 rises at least 5 °C, and probe 1 starts climbing within 20 minutes. The floors respond slowly, so probe 1 only has to rise, not reach a target.

**Built in v0.2.42** (PR #72), off by default and turned on in two places: *Automatic resets* in the box's boiler setup (which needs the plug's switch and power and the thermostat or the wired call for heat, and warns until a week of monitoring has passed), and Home Assistant's *Boiler automatic resets* switch, which starts off and turns resets off for the summer. The box decides and Home Assistant switches:

- Every minute the box works out whether a reset may run (the checks above) and publishes it to Home Assistant (*Site boiler reset allowed*, *state* and *blocked*, with the reason).
- The module writes its own Home Assistant package, `packages/solar_boiler.yaml`. Its automation asks the box to start (the box records the attempt, so it counts towards the limits, or refuses), notifies, turns the plug off for 30 seconds and on again, waits for the box's verdict and notifies *Boiler running again* or *Boiler did not restart* (critical). A second automation turns the plug back on if a reset ever leaves it off (Home Assistant restarted in the middle).
- A fault the box won't reset sends a critical alert with the reason (*propane low (8%): a reset won't help*, *1 reset in the last 6 hours*), and so does one Home Assistant hasn't acted on within 10 minutes.
- Tested end to end on the test box with simulated devices in Home Assistant: fault, reset, plug off 32 seconds, heat back after 4.6 minutes.

**Limits.** At most 1 reset per 6 hours and 2 per 24 hours. Once reached, faults only notify until someone presses *Clear* on the boiler page or 24 hours of normal running pass. Every attempt is logged with its fault, the readings and the result.

**Alerts that never reset anything:**

- Floor supply (probe 1) above 50 °C: with no mixing valve, the boiler's outdoor reset is set too hot or isn't working (the pump panel is rated for 150 °F).
- Boiler supply rising past its learned maximum for the outdoor temperature: overheat.
- Burner running for over 30 minutes with no call for heat and no water draw: neither heating nor hot water explains it.
- Hot water: the water pump ran for 5 minutes with no burner power, while the boiler should be firing (a hot-water failure the reset does not cover).
- Floor return (probe 2) below 10 °C: freeze risk, critical.
- A device offline for 30 minutes, or a low sensor battery.

## Efficiency and heat output

**Built in v0.2.43** (PR #73). The settings below are in the box's boiler setup (the floor flow and fluid since v0.2.41). The boiler page shows, for the last 7 and 28 finished days: heat to the floor, the house's heat loss (BTU/h per °F, from days at least 5 °F apart), the boiler's heating efficiency (91,500 BTU per gallon of propane), gallons per degree day and the heating cost, short cycling (heating runs, median length, share under 10 minutes), the sizing check, and a daily table. Indoor is the thermostat's room temperature, outdoor the forecast's. The propane page splits each day's use into heating, hot water and other while the boiler module is on. Each figure waits for 3 days that give it. Home Assistant gets *Site floor heat today*, *Site house heat loss* and *Site boiler efficiency*.

Heat delivered to the floors is measured from the manifold's own flow meters and the two manifold probes, so no extra meter is needed. A few boiler and building specs are entered once; the rest is measured.

| Entered once (boiler module settings) | Used for |
| --- | --- |
| Floor flow: the total of the manifold's loop flow meters while the floors heat (GPM) | Heat delivered (below); flow is constant whenever the floors heat |
| Heating fluid: water, propylene glycol or ethylene glycol, and the glycol percent | The factor in the heat formula, from the fluid's density and heat capacity: water 500; propylene glycol about 477 at 30%, 466 at 40%, 452 at 50%; ethylene glycol about 428 at 50% (approximate); or the factor entered directly |
| Boiler: model, heating input range (18,000 to 120,000 BTU/h) | Short-cycling check, propane burned at minimum and full fire, and the sizing check |
| Building: heated floor area, indoor temperature aimed for | Comparing the measured heat loss with what a building that size should need |
| Propane price per gallon (Prices) | Cost per day, month and degree day |

**Heat delivered.** While the floors heat (the thermostat calls and the loop pumps run), every minute:

```math
\text{BTU/h} = 500 \times \text{GPM} \times (T_\text{floor supply} - T_\text{floor return})\;[^\circ\text{F}]
```

For example, 4 GPM with probe 1 at 110 °F and probe 2 at 95 °F is 30,000 BTU/h. Summed over the day it gives heat delivered to the floors; the probes are a pair, so they are checked against each other when no heat flows (they should read the same).

| Measured | How |
| --- | --- |
| Heat delivered to the floors (BTU/h, kBTU per day) | The formula above |
| Heat loss of the house (BTU/h per °F of indoor minus outdoor) | Heat delivered against the thermostat's room temperature and the outdoor temperature, per week; a drop after insulation or window work shows it helped |
| Boiler heating efficiency | Heat delivered against propane burned for heating (the heating share of the tank's drop), per week or longer; this includes the pipe losses between boiler and manifold, so it reads a little under the boiler's own rating |
| Propane per heating degree day | Tank level and the heating share of burner time |

**Sizing check.** The measured heat loss (BTU/h per °F) times the difference between indoor and the local design temperature gives the heat needed on the coldest days; the module compares it with the boiler's heating output and with what the slab can deliver (about 25 to 35 BTU/h per square foot of floor at comfortable floor temperatures), and says which one runs out first.

**Accuracy.** The manifold's sight-glass flow meters are not calibrated, and the DS18B20 pair is good to about ±1 °C on the difference before the box zeroes it: expect about ±10 to 15% on heat delivered at first, better once the offsets are learned. Good enough to follow trends week to week and season to season; a calibrated heat meter stays possible later, and would also count heat lost before the manifold. Probes 6 and 7 (slab) let the heat-loss and efficiency estimates count the heat the slab stores, so they settle faster.

## Software on the box

Everything follows the existing module pattern: settings in `state/modules/<id>.json`, a switch under *Optional features*, its own setup section, page, display card and HA fields.

| Piece | Kind | What it adds |
| --- | --- | --- |
| ESPHome probe board | On the network, not on the box | The probes and optional sensing inputs, connected to Home Assistant's ESPHome integration |
| `probeboard` module | Module (v0.2.50) | Port names; builds the board's firmware on the box (ESPHome container), installs it over USB or the network, adds it to Home Assistant |
| Home Assistant states for the modules | MQTT statestream in the box's HA package, a listener in the collector | The boiler module reads the probes, plugs and thermostat without a Home Assistant token; Mosquitto stays local to the box |
| Z-Wave JS UI | Compose profile `zwave` | Controller for the thermostat; HA's Z-Wave integration connected by the setup |
| Zigbee2MQTT | Compose profile `zigbee` | Talks to the network Zigbee coordinator; the plugs and any Zigbee devices added later appear in Home Assistant through MQTT discovery |
| `notifications` module | Module (v0.2.36) | Channels, priorities, quiet hours, sent log; routes `script.solar_notify` |
| `propane` module | Module + container (v0.2.37) | Level, use, days to empty, fill log; HA sensors; card and page |
| `boiler` module | Module + collector job (v0.2.40; resets v0.2.42) | Device choice (a picker per role from Home Assistant's temperature sensors: floor supply, floor return and boiler supply required, the rest optional, each showing what it adds), probe offsets, learned power levels, boiler state, heat delivered, reset log; card and page with the loop drawing |
| Grafana dashboard *Boiler* | `stack/grafana/dashboards/boiler.json` (v0.2.46) | Burner state and share, probe temperatures with a °F/°C switch, burner/call/hot-water timeline, floor difference, heat to the floor, faults; per day burner minutes (heating vs hot water), heat delivered, degree days with the outdoor mean, runs and faults; probe offsets |
| Boiler reset automation | HA package `solar_boiler.yaml`, written by the boiler module (v0.2.42) | The only part that switches anything; reads the module's state and limits, calls `script.solar_notify` |

The radio containers are switched on by the modules that need them, the way the cameras module turns on go2rtc.

## Rollout

Each step is its own PR and release; the boiler resets come last, after a week of watching.

1. ~~**Notifications module.**~~ Done: v0.2.36 (PR #65). HA app and ntfy channels, the wall display for critical alerts; the existing solar alerts go through it. ntfy on the box itself followed in v0.2.47 (PR #77).
2. ~~**Propane module.**~~ Done: v0.2.37 (PR #66). Mopeka Pro Check through pro-check-server.
3. ~~**Probe board and radios.**~~ Done: the ESPHome configuration for the Waveshare ESP32-P4-ETH board (PR #68), Z-Wave JS and Zigbee2MQTT (v0.2.38), and Home Assistant states for the modules through statestream, kept in VictoriaMetrics (v0.2.39, PR #69). Then the carrier PCB and enclosure (v0.2.49, PR #79; fixes PR #82, #83) and installing the firmware from the setup page (v0.2.50, PR #84).
4. **Boiler module, monitoring only.** Built: v0.2.40 (PR #70); the week starts once the probe board, the plugs and the thermostat are in Home Assistant and the module is on. One week of learning power levels, probe offsets, warm-up times, hot-water runs and floor response, with faults logged but no resets. I review that week for false faults before step 5.
5. ~~**Boiler resets on.**~~ Built: v0.2.42 (PR #72), with the limits above; turned on at the site once a week of monitoring has been reviewed.
6. ~~**Efficiency and heat output.**~~ Built: v0.2.43 (PR #73); the figures start once the floor flow is entered. Floor flow, heating fluid and specs in the module settings; heat delivered, the house's heat loss and boiler heating efficiency.

## Open questions

- [x] Inside diameter and depth of the manifold wells, so the probes fit.

  Answer: probes will fit without issues.
- [x] Is there metal near the boiler outlet for probe 3, or only PEX?

  Answer: there are metal fittings that come right out of the boiler that can be used.
- [x] The propane tank: size, above or below ground, and does its gauge take a remote sender?

  Answer: 500 gallon horizontal, above ground; it supports a remote sender but could also use the Mopeka Pro Check sensor.
- [x] ntfy on ntfy.sh, or self-hosted behind the tunnel?

  Answer: let the user choose; if a Cloudflare site is already set up, recommend self-hosted. Built as ntfy on the box itself (v0.2.47).
- [x] Who gets notified, and which phones have the HA app?

  Answer: configurable in the setup (built: tick phones on the setup page).
- [x] Boiler model and data connections?

  Answer: Ruud RUCBH199DVLP propane combi boiler; no data connections. A power monitor goes on the water pump.
- [x] Mopeka Pro Check or the remote sender for the tank?

  Answer: the Mopeka.
- [x] Fit a heat meter, or estimate?

  Answer: no heat meter; the manifolds have flow meters, so a static flow and the floor supply/return difference give the heat delivered. Flow is constant while the floors heat.
- [x] Which power monitor for the water pump?

  Answer: the pump is 120 V, so the same metering plug as the boiler's.
- [ ] The floor loops' total flow (GPM) from the manifold flow meters.
- [x] Water or a glycol mix in the floor loops?

  Answer: 50/50 propylene glycol (the boiler module's *Propylene glycol 50%*, factor 452).
- [x] The water pump's running amps from its nameplate, to confirm the plug's rating.

  Answer: 10 A at 120 V, well under the plug's 15 A. The same plug also feeds the [Water module](Water-module), which uses the 10 A for its over-nameplate alert.
