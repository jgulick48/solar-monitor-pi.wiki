# Design decisions

Newest first. Each entry says what was decided and why; the linked design pages have the detail.

## Rules that apply everywhere

- **Modules only monitor.** Anything that switches equipment is a Home Assistant automation in the box's HA
  package, never module code. Control needs confirmation rules and testing that HA automations already give.
- **Built-in modules only.** Every module lives in this repository and ships in a release; no third-party plugins,
  because the box holds the site's passwords and runs services as root.
- **Local first.** The box works with no internet and opens no inbound ports. Remote access and remote support are
  optional modules that use an outbound Cloudflare tunnel.
- **Equipment Home Assistant already supports gets no driver here.** Modules take HA entities as inputs.
- **A switched-off module costs nothing:** no container, no collector hook, no tile.
- **Updates never lose settings or history,** and a failed update rolls back on its own.

## Log

| Date | Decision | Why |
| --- | --- | --- |
| 2026-11-28 | A module's tiles on the wall display are sized by the page to fit their panel (v0.2.66) | A module's values are text of any length in a box of fixed height; a fixed size clipped the boiler panel's second row. Measuring in the page works for any module, screen shape and number of tiles |
| 2026-11-28 | Setup page: a list of sections down the left side, built on the server from the page itself, in the two groups *Saved together* and *Saved separately*; green and blue edges tell the two kinds apart | The page had about twenty sections and the owner found it hard to navigate; building the list from the page means no module has to register its section |
| 2026-11-28 | The check-up page reads the probe board itself (its web page's event stream), not Home Assistant | It works while the board is being installed, and publishing its entities to the box would restart Home Assistant |
| 2026-11-28 | A probe port counts as faulty only if it has had a probe before; a button forgets that | Unused ports would otherwise always show red, and a pulled plug would look the same as an empty port |
| 2026-11-28 | Generator reminders follow the battery (10 more points, then within 2 hours of the low level) on top of Home Assistant's existing alerts, as critical alerts | With a hand-started generator the advice only works if somebody acts; a 4-hour repeat is too slow for one night |
| 2026-11-28 | Fuel on hand is a count from an entered amount, not a sensor | A portable generator's cans have no gauge; the log already works out each run's fuel |
| 2026-11-28 | Away mode is one switch that makes existing alerts earlier and adds a daily report; it controls nothing | Control is still an open question for modules; a daily "all is well" means silence is never the only sign |
| 2026-11-28 | Config export leaves out being away and the fuel count | They are one box's state at one moment, not settings |
| 2026-11-27 | DIN-rail probe board: a second layout of the same carrier with the same pins, flat on the rail, ports on the top and bottom edges only | One firmware and one parts list for both boards; clear sides let other modules sit against it |
| 2026-11-27 | DIN case: cover screws go into pillars that stand in notches in the board's edge; hooks and latch are separate prints screwed on from inside | Pillars along the walls would have widened the case; parts behind the base's floor could not print without supports |
| 2026-11-27 | DIN case latch: a slider in a guide with a zigzag spring printed in one piece, instead of a bending arm | Asked for by the owner; a slider releases with a straight pull and keeps the tooth pressed against the rail by a preloaded spring |
| 2026-11-26 | The advisor's monthly generator figures come from the generator log, and from the 15-minute history only when the log doesn't cover the whole period (v0.2.62) | One count of generator time on every page; a log still catching up must not show months with no generator |
| 2026-11-26 | Grafana's *Battery and generator* dashboard is generated from the Battery page's and the generator log's own queries, with a test that fails when they drift (v0.2.62) | A dashboard that reads the cells differently from the page would show a different spread |
| 2026-11-26 | The probe board's CPU stays at 360 MHz | ESPHome's default for a revision 3 ESP32-P4 is 400 MHz, which it marks experimental ("may not boot"); reading probes needs neither |
| 2026-11-26 | The monthly report is sent on the 1st after 8:00, and a box installed or updated after the 7th makes it for the page without sending it (v0.2.61) | A report weeks late reads as a fault; 8:00 keeps it out of the night |
| 2026-11-26 | The monthly report takes its month figures from the History page's stored days (v0.2.61) | Two pages adding up a month separately would sooner or later disagree |
| 2026-11-25 | Probe board firmware is built for ESP32-P4 revision 3 and later; a checkbox builds for older chips (v0.2.60) | Boards sold now have revision 3 chips, and a build for the wrong kind never starts (found on the first real board) |
| 2026-11-25 | Generator fuel and cost are worked out when shown, never stored (v0.2.59) | A corrected generator size, measured fuel use or price then applies to every past run |
| 2026-11-25 | Overload is judged on the highest 1-minute average in 3 minutes, per inverter and per 120 V leg, on VA where the inverter reports it (v0.2.58) | A motor start shouldn't alert, and one leg can be at its limit while the inverter as a whole is not |
| 2026-11-25 | Panel and inverter checks compare each string and inverter with its own share learned over 4 weeks, and judge nothing with the battery at 95% or more (v0.2.58) | Nothing to enter per string; normal shading doesn't alert; a full battery holds the panels back on purpose |
| 2026-11-25 | Following another site uses a share code and a read-only login for the raw frames, over TLS on the same network or a VPN (v0.2.58) | The dongles cope badly with several clients; no bridge change was needed for the first version |
| 2026-11-25 | With a Chargeverter's current entered, the generator advice says how long to run: the kWh needed over amps × the battery's resting voltage (51.2 V without a reading), rounded up to 15 minutes (v0.2.53) | The owner sets the charger's amps on its dial, so the charging power is known; the resting voltage is below the charging voltage, so the estimate errs long, which is the safe side |
| 2026-11-25 | The box adds Home Assistant's UniFi Protect integration itself, with its own API key (API-key-only mode), once; a deleted one stays deleted, the owner's own is left alone | The cameras belong in the phone app too, and the box already holds a key; a second Protect login would be one more thing to set up |
| 2026-11-25 | A phone-first *Home* dashboard written by the box (YAML, from the enabled modules and Home Assistant's camera registry), replaced on every change | One page to check on the place when away; generated so it follows the modules and cameras without the owner editing it; YAML dashboards reload without restarting Home Assistant |
| 2026-11-25 | Remote support makes Home Assistant trust a proxy on localhost, as remote access does, and leaves it on afterwards | The helper's Home Assistant hostname comes through cloudflared on localhost and got 400 on boxes without remote access; the setting trusts only the box itself |
| 2026-11-25 | Camera names on the wall display and in announcements follow UniFi Protect, checked every 5 minutes, with no new stream links | Protect's event stream doesn't carry device changes; re-fetching links would restart the camera service for a rename |
| 2026-11-25 | The box builds the probe board's firmware itself (ESPHome's container), installs it over USB and then over the network, and writes the board's Home Assistant entry with the key | Each box keeps its own encryption key and update password, which a prebuilt firmware couldn't carry; nobody has to type the key |
| 2026-11-25 | A test compares the enclosure with the carrier board (holes, ports, jacks), reading both source files | The case's standoffs stayed at the old places when the board's holes moved |
| 2026-11-25 | With a local weather station, current conditions come from the station but the forecast still comes from Open-Meteo, calibrated against the station | A station has no forecast, and the advisor needs one |
| 2026-11-25 | Restoring a backup re-applies SSH access | A restore brought back the SSH settings but not the access itself |
| 2026-11-24 | Probe board: one 1-Wire bus per probe port, each on its own GPIO, on a carrier PCB with pluggable terminals; CT clamps on 3.5 mm jacks | The port identifies the probe (no addresses), a bad probe or long run affects only itself, and the clamps plug in without cutting |
| 2026-11-24 | Setup page: one *Save site settings* bar for the main form, shown pinned with an unsaved-changes state; buttons inside the form act without reloading the page; sections with their own forms grouped under *Saved separately* | The owner couldn't tell what saved on its own or which Save to press; test buttons used to discard unsaved edits and say "Saved" |
| 2026-11-24 | ntfy on the box itself: deny-all server reached only through the box's tunnel, a write-only token for the box and a read-only password for the phones; iPhone pushes through ntfy.sh's upstream with only a topic hash | Alerts stay off third-party servers; the box never opens a port |
| 2026-11-24 | Module dashboards (*Boiler*, *Water*) always ship in Grafana, empty while their module is off, instead of being added and removed with the module | Simpler, and history stays browsable after a module is turned off |
| 2026-11-24 | Per-day bars come from one sample per finished day, stamped at local noon and written once (`setup/vmdays.py`), not from the "today" counters | Grafana cuts days at UTC midnight (17:00 in Arizona), so bars from the counters would mix two local days |
| 2026-11-24 | A panel showing a Home Assistant entity's raw readings finds it through `<module>_role_info{role,entity_id}` | The entity differs per site; the dashboard needs no editing when the owner picks a different one |
| 2026-11-24 | Water module: pump plug, tank level and water meter are all optional; use per day comes from the meter, else the tank's drops, else run time × the pump's flow (shown as an estimate) | Sites differ: a well with a pressure tank may have only the pump plug; each extra input makes the numbers measured instead of estimated |
| 2026-11-24 | Pump runs are found from every plug reading stored in VictoriaMetrics, not from the once-a-minute step | A pressure tank gives runs of 20 s or less; a minute's look would miss most of them and undercount starts |
| 2026-11-24 | The overnight leak check needs water in every hour from 1 to 5 am (meter flow, or else a pump start in each hour) | One trip to the bathroom shouldn't alert; a running toilet or a leak shows in every hour |
| 2026-11-24 | Low-power alert against the pump's own learned power (median of 20 runs of a minute or more); over-nameplate alert from its nameplate amps × 120 V | A pump that loses its prime draws less than usual, and the usual figure differs per pump; a failing motor draws more than its rating |
| 2026-11-23 | Propane for heating = the tank's daily drop split by the boiler's burner time (heating, hot water, other) | The boiler has no fuel meter; burner time is the one share the box measures, and the tank's total keeps the sum right |
| 2026-11-23 | Heat loss and efficiency are shown over 7 and 28 days, each only after 3 days that give it | Single days swing with sun, wind and stored slab heat; a week follows trends |
| 2026-11-23 | Boiler resets: the box decides whether a reset may run; a Home Assistant automation in the box's own package does the switching and asks the box first | Modules only monitor; the box records each attempt before the plug moves, so the limits can't be bypassed by a repeat trigger |
| 2026-11-23 | Resets need two switches: the box's setting and Home Assistant's *Boiler automatic resets* (starts off) | A deliberate step to turn on, and an easy summer off in Home Assistant |
| 2026-11-23 | Reaching 2 resets in 24 hours locks resets until *Clear* or 24 hours without a fault; Clear restarts the count | A boiler that keeps failing needs a person, not more power cycles |
| 2026-11-23 | Home Assistant's token for the box goes in an Authorization header (module routes read it from there) | Home Assistant logs a rest_command's payload on an error; tokens stay out of it |
| 2026-11-23 | Modules show on the wall display as panels: one main panel (Solar by default, or a module) keeps its tiles on top; the others take turns in the chart's place | The owner's choice over sharing the camera slots: no camera time lost, and the most important system stays in sight |
| 2026-11-23 | A module's panel is data (title, level, note, tiles), drawn by the page; panels with an alert come first | Consistent look, one page file, and no module can break the display's script |
| 2026-11-23 | The boiler's floor flow (GPM) and heating fluid are settings now, ahead of the efficiency step | So the boiler panel can show the heat delivered to the floor as soon as the flow is known |
| 2026-11-23 | Boiler module v0.2.40 is monitoring only: the three reset fault rules are logged, never acted on | One week of real data first, to find false faults before anything switches the boiler |
| 2026-11-23 | Probe offsets are learned on the box (after 30 quiet minutes), and a pair over 2 °C apart at rest is flagged, not learned | A learned offset can't hide a probe that has slipped out of its well |
| 2026-11-23 | The boiler plug's power levels are learned (k-means on a day of readings) or set by hand | Each boiler draws differently; a manual threshold covers a plug that reads oddly |
| 2026-11-23 | The "water pump ran, burner didn't" alert is left out of v0.2.40 | The pump also runs for cold water; the monitoring week decides whether it is useful |
| 2026-11-23 | Probe board: Waveshare ESP32-P4-ETH with its PoE module, two 1-Wire buses (boiler room, and the slab with a near and a far probe) | The board the owner bought; 1-Wire has no five-probe limit, but the long slab run on its own bus keeps the boiler bus clean |
| 2026-11-23 | Three probes required (floor supply, floor return, boiler supply); boiler return, hot-water outlet and the two slab probes optional | Heat delivered and boiler firing need only those three; each optional probe adds accuracy, with a fallback where one exists (the water pump's plug for hot water) |
| 2026-11-23 | The boiler module picks each probe role from Home Assistant's temperature sensors (required roles marked) instead of fixed entity names | Probes can be renamed, and a sensor from another device can fill a role |
| 2026-11-23 | Z-Wave through a PoE network controller (SONOFF Z-Wave 800 Dongle Max, Dongle-MZG23) with Z-Wave JS UI on the box over TCP; its data (security keys) in the USB backup | Both radios on the network: nothing plugged into the box; losing the keys would mean pairing every device again |
| 2026-11-23 | Zigbee for the metering plugs, through a PoE network coordinator (SONOFF Dongle Max, EFR32MG24: Zigbee2MQTT's ember adapter over TCP) and Zigbee2MQTT on the box | More Zigbee devices are planned; a network coordinator needs no USB stick on the box and can sit in a central spot |
| 2026-11-23 | Temperatures from DS18B20 probes on a wired PoE ESP32 board running ESPHome (connected to Home Assistant), not Zigbee probes | Wired and powered over Ethernet in the mechanical room; probes cost a few dollars, so more of them |
| 2026-11-23 | Six probes: floor supply and return, boiler supply and return, the combi's hot-water outlet, and the slab (monitoring only) | The hot-water outlet tells hot-water runs from heating within seconds; the slab probe lets heat-loss and efficiency estimates count stored heat |
| 2026-11-23 | The boiler module zeroes each probe pair against each other when the pumps have been off long enough | DS18B20s are ±0.5 °C each, up to about 12% error on a 15 °F floor difference |
| 2026-11-23 | Control stays with the thermostat's air temperature; no slab-sensor control | Outdoor reset sets the water; air control counts sun and internal gains; the water cap protects the slab |
| 2026-11-23 | The box reads ESPHome and other HA devices through MQTT statestream; Mosquitto stays local to the box | Keeps the broker off the network; no Home Assistant token on the box |
| 2026-11-23 | Floor water temperature is set only by the boiler's outdoor reset (Hydro-Smart HSPS120LT pump panel, primary/secondary tees, no mixing valve); the box's floor-supply alert at 122 °F guards it | The panel is rated for 150 °F and nothing else limits the slab's water |
| 2026-11-23 | Propane level from pro-check-server (the owner's own Mopeka reader) as an optional container, not Home Assistant's Mopeka integration | It already converts to percent and gallons for a 500 gal horizontal tank, scans without BlueZ, and publishes Home Assistant entities itself |
| 2026-11-23 | Alerts raised by the box's own modules go through a webhook into `script.solar_notify` | They show in Home Assistant and follow the Notifications settings like every other alert |
| 2026-11-23 | The propane module unblocks Bluetooth when it starts | Raspberry Pi OS keeps the radio soft-blocked and restores that at boot (found on the test box) |
| 2026-11-23 | MQTT statestream for Home Assistant states is left for the boiler module | Propane doesn't need it; the thermostat will |
| 2026-11-23 | The boiler module tells heating from hot water by the thermostat's call, the water pump's power and the boiler-loop probe; fault rules only judge heating runs | The boiler is a combi (Ruud RUCBH199DVLP) with no data connection: it fires for hot water with no heat call |
| 2026-11-23 | Boiler limits are learned against outdoor temperature | The boiler's outdoor reset lowers its supply temperature in mild weather |
| 2026-11-23 | Heat delivered = 500 × floor flow (GPM, entered once from the manifold's flow meters) × floor supply minus return (°F); no heat meter | Flow is constant while the floors heat; about ±10–15%, enough for trends, heat loss and weekly efficiency |
| 2026-11-23 | Tank level from a Mopeka Pro Check; the water pump gets the same metering plug as the boiler, monitoring only | No wiring for the tank; the box already reads Mopeka over Bluetooth; the pump is 120 V |
| 2026-11-23 | Alerts are routed by the box, not by Home Assistant: `script.solar_notify` hands each alert to the box, which falls back to every phone if it doesn't answer | Routing, quiet hours, repeats and the sent log are plain Python with tests; a broken or switched-off module never silences alerts |
| 2026-11-23 | Boxes already set up start with no quiet hours; new boxes start with 22:00 to 07:00 | An update must not start holding alerts the owner gets at night today |
| 2026-11-23 | Alerts go only to phones in Home Assistant's registry, and the HA delivery filters to the app's current phones | A notify action that no longer exists stops HA's loop even with `continue_on_error` (found on the test box) |
| 2026-11-23 | ntfy: the owner chooses ntfy.sh or a server of their own; the setup page recommends their own when remote access is set up | ntfy.sh topics are public to anyone who knows the name |
| 2026-11-23 | Boiler, propane and notifications become three modules; all alerts go through one HA script (`script.solar_notify`) that the Notifications module configures for the HA phone app, ntfy, or both | One place decides routing, priorities and quiet hours; see [Boiler, propane and notifications](Boiler-propane-and-notifications) |
| 2026-11-23 | Propane is its own module (level, use, days to empty, fill-ups), not part of the boiler | It is useful without a boiler and also feeds a future propane generator |
| 2026-11-23 | The boiler reset is an HA automation with limits (1 per 6 h, 2 per 24 h), started only after a week of monitoring-only data | A power-cycle clears a lockout but repeated resets hide a real fault; false faults must be ruled out first |
| 2026-11-23 | Boiler supply probe on 1-inch PEX is used for a temperature *rise*, not an absolute reading | PEX conducts heat poorly, so the reading is low and slow; the plug's power draw is the first sign the burner runs |
| 2026-11-23 | Bridge image 2026.11.23-0324 | Describes inverter holding register 237 correctly: the delay after the generator contact opens before the inverter takes generator power again (0.1 min steps) |
| 2026-11-22 | Home Assistant states reach modules through MQTT statestream | No HA access token has to be created or stored on the box |
| 2026-11-22 | Voice announcements are their own module with an announce queue | Cameras, the generator and later the boiler all announce through it |
| 2026-11-22 | The setup page has an *Optional features* switch per module, each module's fields in its own section | One save covers everything; switching a module reaches HA in the same save |
| 2026-11-22 | Module settings live in `state/modules/<id>.json` as `{version, enabled, settings}` with a migration per module | Older boxes update with nothing to redo; backups include the folder |
| 2026-11-22 | The wall display page moved to its own file (`setup/display.html`) | Keeps `display.py` small enough to review |
| 2026-11-22 | Displayed inverter values hold their last reading for 5 minutes when a dongle drops | Metrics go stale the moment a dongle drops, which blanked the totals |
| 2026-11-22 | Battery health is read only from the inverter that has the BMS link | In a parallel pair only one 6000XP reports BMS data; the other's zeros showed 0 °C, SOH 0 and double the capacity |
| 2026-11-22 | House energy uses the EPS energy counter when the load counter reads 0 | The 6000XP leaves its load energy counter at 0 |
| 2026-11-22 | Generator power and energy use the GEN port only while GEN voltage is present and the value is in range | The 6000XP's GEN registers return impossible values with nothing connected |
| 2026-11-22 | Cameras stay H.264 (Protect *Enhanced Encoding* off) | The kiosk's Chromium cannot play H.265 on a Pi 4 or a Pi 5 |
| 2026-11-21 | Speech and chimes share one Web Audio context | HDMI audio on the Pi has no mixing, so a second player stays silent |
| 2026-11-21 | Recommend a Pi 5 with NVMe and an active cooler for boxes with cameras and voice | A Pi 4 reached 85 °C and throttled with cameras and speech running |
| 2026-11-21 | Release images are zero-filled before compression, with a size check in the build | GitHub release assets are limited to 2 GiB |
| 2026-11-21 | Updates run through `tools/update.sh` with a health check and automatic rollback | A box on site must never be left broken by an update |
| 2026-11-21 | Remote access: the box creates its own Cloudflare tunnel from an account and domain entered on the setup page | Owners get HA away from home without opening ports |
| 2026-11-21 | Backups: restic to a USB stick, key stored on the stick | Restores need nothing but the stick; no cloud account |
| 2026-11-21 | Home Assistant dashboard and alerts ship as an HA package synced by setup on every run | Box updates can change them without touching the owner's own HA config |
| 2026-11-20 | Inverters are read through their WiFi dongle with lxp-bridge-go in read-only mode; metrics in VictoriaMetrics, HA through MQTT discovery | No wiring to the inverters; the box cannot change inverter settings |
| 2026-11-20 | Dongles are found by listening: their heartbeats carry the datalog serial and replies carry the inverter serial | Setup finds inverters without sending anything to them |
| 2026-11-20 | Raspberry Pi booting a USB SSD, image built by GitHub Actions and attached to each release | Plug-and-play for an owner; SD cards wear out |
