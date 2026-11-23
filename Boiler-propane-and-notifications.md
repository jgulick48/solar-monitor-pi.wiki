*Design written 2026-11-23 for the first field box. Nothing here is built yet; see Rollout and Open questions.*

## Summary

Three new modules for the neighbor's box: **Notifications** decides where alerts go (the HA phone app, ntfy, or both), **Propane** tracks the tank like the batteries (level, usage, days to empty, fill-ups), and **Boiler** watches the propane boiler and lets an HA automation power-cycle it when it fails, a limited number of times.

The modules only monitor, as all modules do. The one thing that switches anything is the boiler reset automation in Home Assistant, and it stops after 1 reset per 6 hours or 2 per 24 hours. Notifications comes first, because the other two send through it.

## The heating system

The propane boiler heats its own loop, which mixes into the floor loops at the manifold. Only the boiler is on the wall plug; the thermostat and the loop controls run from a separate 24 V supply, so a reset never takes them offline.

![heating system · what is powered from where, and where the probes go](images/boiler-heating-system.png)

The thermostat's call for heat is the demand signal, the plug's power draw shows what the boiler is doing, and the three probes show whether heat is made and delivered.

## Hardware

The box needs two radios and five devices; the thermostat is the only one already planned.

| Part | Radio | What it does | Must have |
| --- | --- | --- | --- |
| Zigbee coordinator (USB) | Zigbee | Talks to the plug and probes | Short USB extension, away from the SSD's USB 3 port |
| Z-Wave controller (USB) | Z-Wave | Talks to the thermostat | 800-series, US frequency |
| Metering plug | Zigbee | Boiler power reading and the reset switch | 15 A rating; power-on state set to **on** so the boiler returns after an outage |
| Probe sensors 1 and 2 | Zigbee | Floor supply and return, in the manifold wells | Probe rated past 100 °C that fits the wells; thermal paste in the well |
| Probe sensor 3 | Zigbee | Boiler loop supply, on the 1-inch PEX | Clamped and insulated (below) |
| Tank level sensor | Bluetooth or Zigbee | Propane level | Depends on the tank (open question) |
| Thermostat | Z-Wave | Call for heat | Already chosen: 24 V with batteries, on the loop controls' supply |

**Probe 3 on PEX.** PEX conducts heat about a thousand times worse than copper, so a probe on 1-inch PEX reads several degrees low and lags by minutes. That is fine for its job: it only has to show the supply *rising* after the burner lights, not the true temperature.

- Best: clamp it to metal near the boiler outlet (the boiler's outlet pipe or a brass PEX fitting), if there is one.
- Otherwise: on the PEX within 30 cm of the boiler, with paste, a strap and pipe insulation over it.
- The plug's power draw is the first sign the burner is running; probe 3 confirms heat. The fault rules use a rise, not a set temperature, so the offset does not matter.

## Notifications module

Every alert on the box goes through one place, `script.solar_notify` in the box's HA package, and the Notifications module decides what that script does. Modules call it through the existing HA webhook; HA automations (the boiler reset, the existing solar alerts) call it directly.

| Channel | How it reaches the phone | Setup on the box | Notes |
| --- | --- | --- | --- |
| HA phone app | HA's push relay to the companion app | Pick the phones (`notify.mobile_app_*`) | Needs the app signed in to the box, remotely through the Cloudflare tunnel |
| ntfy | A topic on ntfy.sh, or a self-hosted ntfy behind the tunnel | Server URL, topic, optional token | Works without the HA app; on ntfy.sh use a long random topic and a token |
| Wall display | Voice module announcement + chime | Already there | For critical alerts only, during display on-hours |

Each alert carries a **priority**, and the module routes by priority:

- **Critical** (boiler failed after reset, freeze risk, propane under 10%): every chosen channel, ignores quiet hours, repeats every 4 hours until cleared.
- **Warning** (boiler reset started, propane under 20%, device offline): chosen channels, held during quiet hours.
- **Info** (boiler running again, propane filled, daily summary): one channel, never at night.

The same alert is not sent twice within 30 minutes. The module's page shows the last 100 sent alerts, a test button per channel, and quiet hours (default 22:00 to 07:00). The existing solar alerts move onto it without changing what they say.

## Propane module

The Propane module treats the tank like the battery bank: a level, a rate of use, a time to empty, and a log of fill-ups. It works on its own and does not need the boiler module.

**Level.** The sensor's reading becomes percent and gallons from the tank size entered on the setup page (a tank is filled to 80% at most). Ultrasonic readings move with temperature and sloshing, so the level is a 1-hour median and usage is computed from that.

**Usage.** Daily use is the drop in level, ignoring rises. It is shown per day and per month, with cost from a price per gallon under Prices. When the boiler module is on, burner hours from the plug split use into *boiler* and *everything else*; when the generator module is on with a propane generator, its run hours are split out too.

**Days to empty.** Gallons above a 10% reserve divided by the expected daily use. Heating use follows the weather, so expected use is the last 14 days' gallons per heating degree day times the coming week's degree days from the Open-Meteo forecast the box already fetches. Before 14 days of data it uses the plain 7-day average.

**Fill-ups.** A rise of more than 10 points within 2 hours is a fill: it logs the date, the gallons delivered and the level after, and sends an *info* alert ("Propane filled: +180 gal, now 78%"). The log shows gallons per fill and the days between fills.

**Alerts.** Under 20%: warning, order propane. Under 10%: critical. No reading for 6 hours: warning. While propane is under 10% or has no reading, the boiler automation sends "Propane low" instead of resetting the boiler.

The module adds a propane card to the wall display, a page with level and use over 90 days, and HA sensors for level, gallons, daily use and days to empty.

## Boiler module

The module combines three signals into one boiler state (idle, heating, fault) and the HA automation acts on a fault. The plug's power levels differ per boiler, so the module learns them in the first week: controls only, pump, and pump plus fan and burner.

| Fault | Condition | Held for |
| --- | --- | --- |
| Not running on demand | Thermostat calling, plug power at controls-only level | 15 min |
| Running but no heat | Fan and burner power drawn, probe 3 has not risen 5 °C | 10 min |
| Stopped during a call | Power dropped to idle while the thermostat still calls, and probe 3 is below its learned low point | 10 min |

A modulating boiler stops when its water is hot, so a stop only counts when the supply is also cold.

![boiler reset automation · 2 checks, 3 outcomes](images/boiler-reset-flow.png)

**Safe to reset** means all of these: the plug, the probes and the thermostat are online; propane is above 10% with a recent reading; the heating season switch is on; and the reset limit is not reached. **Heat back** means the burner draws power, probe 3 rises at least 5 °C, and probe 1 starts climbing within 20 minutes. The floors respond slowly, so probe 1 only has to rise, not reach a target.

**Limits.** At most 1 reset per 6 hours and 2 per 24 hours. Once reached, faults only notify until someone presses *Clear* on the boiler page or 24 hours of normal running pass. Every attempt is logged with its fault, the readings and the result.

**Alerts that never reset anything:**

- Floor supply (probe 1) above 50 °C: the mixing valve may be sending boiler water into the floors.
- Boiler supply rising past its learned maximum: overheat.
- Burner running with no call for heat.
- Floor return (probe 2) below 10 °C: freeze risk, critical.
- A device offline for 30 minutes, or a low sensor battery.

## Software on the box

Everything follows the existing module pattern: settings in `state/modules/<id>.json`, a switch under *Optional features*, its own setup section, page, display card and HA fields.

| Piece | Kind | What it adds |
| --- | --- | --- |
| Zigbee2MQTT | Compose profile `zigbee` | Coordinator on the existing Mosquitto; devices appear in HA through MQTT discovery; pairing linked from the setup page |
| Z-Wave JS UI | Compose profile `zwave` | Controller for the thermostat; HA's Z-Wave integration connected by the setup |
| `notifications` module | Module | Channels, priorities, quiet hours, sent log; writes `script.solar_notify` into the HA package |
| `propane` module | Module + collector job | Level, use, days to empty, fill log; HA sensors; display card |
| `boiler` module | Module + collector job | Device choice, learned power levels, boiler state, reset log; display card and page with the loop drawing |
| Boiler reset automation | HA package | The only part that switches anything; reads the module's state and limits, calls `script.solar_notify` |

The two radio containers are switched on by the modules that need them, the way the cameras module turns on go2rtc.

## Rollout

Each step is its own PR and release; the boiler resets come last, after a week of watching.

1. **Notifications module.** HA app and ntfy channels; the existing solar alerts move onto it. Tested on the test Pi, then on the neighbor's box.
2. **Radios.** Zigbee2MQTT and Z-Wave JS containers with pairing from the setup page. Tested with simulated devices in the test HA first.
3. **Propane module.** Can ship before the boiler hardware arrives.
4. **Boiler module, monitoring only.** One week of learning power levels, warm-up times and floor response, with faults logged but no resets. I review that week for false faults before step 5.
5. **Boiler resets on.** With the limits above.

## Open questions

- [ ] Inside diameter and depth of the manifold wells, so the probes fit.
- [ ] Is there metal near the boiler outlet for probe 3, or only PEX?
- [ ] The propane tank: size, above or below ground, and does its gauge take a remote sender? This picks the level sensor.
- [ ] ntfy on ntfy.sh, or self-hosted behind the tunnel?
- [ ] Who gets notified, and which phones have the HA app?
