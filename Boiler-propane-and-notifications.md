*Design written 2026-11-23 for the first field box, updated the same day. Notifications (v0.2.36) and Propane (v0.2.37) are built; the rest is planned; see Rollout and Open questions.*

## Summary

Three new modules for the neighbor's box: **Notifications** decides where alerts go (the HA phone app, ntfy, or both), **Propane** tracks the tank like the batteries (level, usage, days to empty, fill-ups), and **Boiler** watches the propane boiler and lets an HA automation power-cycle it when it fails, a limited number of times.

The modules only monitor, as all modules do. The one thing that switches anything is the boiler reset automation in Home Assistant, and it stops after 1 reset per 6 hours or 2 per 24 hours. Notifications comes first, because the other two send through it.

## The heating system

The boiler is a **Ruud RUCBH199DVLP**, a propane condensing *combi* boiler (the same unit as the Rheem Prestige RCBH199DVLP): it heats its own loop, which feeds the floor loops through a pump panel, and it also makes the house's hot water. Heating input modulates from 18,000 to 120,000 BTU/h (about 1.3 gal of propane an hour at full fire), hot water up to 199,000 BTU/h, up to 95% AFUE, with an outdoor reset sensor. It has **no data connection**, so everything the box knows about it comes from its plug, the probes, the thermostat and the water pump. Only the boiler is on the wall plug; the thermostat and the loop controls run from a separate 24 V supply, so a reset never takes them offline.

Between the boiler and the floors is a **Hydro-Smart HSPS120LT pump panel**: a boiler (primary) pump and a floor (secondary) pump joined by closely spaced tees, an air separator, expansion tank, strainer and fill valve, rated for 150 °F at most. There is **no mixing valve**: the floors get the boiler's own water temperature, so the boiler's outdoor reset is the only thing setting the floor temperature. The panel's **Taco SR501** relay, on its own plug, starts both pumps when the thermostat calls and passes the call to the boiler. The thermostat is a **Honeywell T6 Z-Wave**.

![heating system · what is powered from where, and where the probes go](images/boiler-heating-system.png)

The thermostat's call for heat is the heating demand, the water pump's power shows a hot-water draw, the boiler plug's power draw shows what the boiler is doing, and the three probes show whether heat is made and delivered.

## Hardware

The box needs two radios and seven devices: two metering plugs, three probes, the Mopeka tank sensor and the thermostat.

| Part | Radio | What it does | Must have |
| --- | --- | --- | --- |
| Zigbee coordinator (USB) | Zigbee | Talks to the plugs and probes | Short USB extension, away from the SSD's USB 3 port |
| Z-Wave controller (USB) | Z-Wave | Talks to the thermostat | 800-series, US frequency |
| Metering plug, boiler | Zigbee | Boiler power reading and the reset switch | 15 A rating; power-on state set to **on** so the boiler returns after an outage |
| Metering plug, water pump (120 V) | Zigbee | Shows when water is drawn (a hot-water draw runs the boiler without a heat call) | The same model as the boiler's plug; power-on state **on**; the pump's running amps on its nameplate well under the plug's 15 A, since a motor draws several times that for a moment when it starts; monitoring only: no automation switches it and its switch is left off the dashboards |
| Probe sensors 1 and 2 | Zigbee | Floor supply and return, in the manifold wells | Probe rated past 100 °C; the wells fit them; thermal paste in the well |
| Probe sensor 3 | Zigbee | Boiler loop supply, on the metal fitting at the boiler outlet | Clamped with paste and insulated over |
| Tank level sensor | Bluetooth | Mopeka Pro Check on the 500 gal horizontal tank, above ground | No wiring; the box already reads Mopeka sensors over Bluetooth |
| Thermostat | Z-Wave | Call for heat, room temperature | Already chosen: 24 V with batteries, on the loop controls' supply |

**Probe 3** goes on the metal fittings that come straight out of the boiler, not on the 1-inch PEX: metal passes the heat through, so the probe sees the supply within a minute of the burner lighting.

## Notifications module

**Built and released in v0.2.36** (PR #65), as below. Recipients are chosen on the box's setup page: every phone with the Home Assistant app, or only the ticked ones; ntfy on ntfy.sh or the owner's own server, recommended when remote access is set up.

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

**Usage.** Daily use is the drop in level, ignoring rises. It is shown per day and per month, with cost from a price per gallon under Prices. When the boiler module is on, its burner time splits use into *heating*, *hot water* and *everything else* (the boiler's firing rate is unknown, so the split is by burner time, scaled to the gallons the tank actually lost); when the generator module is on with a propane generator, its run hours are split out too.

**Days to empty.** Gallons above a 10% reserve divided by the expected daily use. Heating use follows the weather, so expected use is the last 14 days' gallons per heating degree day times the coming week's degree days from the Open-Meteo forecast the box already fetches. Before 14 days of data it uses the plain 7-day average.

**Fill-ups.** A rise of more than 10 points within 2 hours is a fill: it logs the date, the gallons delivered and the level after, and sends an *info* alert ("Propane filled: +180 gal, now 78%"). The log shows gallons per fill and the days between fills.

**Alerts.** Under 20%: warning, order propane. Under 10%: critical. No reading for 6 hours: warning. While propane is under 10% or has no reading, the boiler automation sends "Propane low" instead of resetting the boiler.

The module adds a propane card to the wall display, a page with level and use over 90 days, and HA sensors for level, gallons, daily use and days to empty.

## Boiler module

The module combines the signals into one boiler state (idle, heating, hot water, fault) and the HA automation acts on a fault. The plug's power levels differ per boiler, so the module learns them in the first week: controls only, pump, and pump plus fan and burner.

**Heating or hot water.** The boiler is a combi, so the burner also fires for every hot-water draw, with no call from the thermostat, and like most combis it pauses heating while it makes hot water. Each burner run is classed as:

| Run | Signals |
| --- | --- |
| Hot water | Burner power while the water pump is running (or within 2 minutes of it), and probe 3 not rising |
| Heating | Burner power while the thermostat calls and the water pump is idle, and probe 3 rising |
| Unclear | Anything else: logged, never acted on |

The water pump runs for any draw, hot or cold, and a pressure tank lets small draws pass without it, so the pump is a hint, not proof; the module learns how often a burner run with the pump on turns out to be hot water. Fault rules only look at heating, and pause during a hot-water draw and for 10 minutes after it.

**Outdoor reset.** The boiler aims for a cooler supply in mild weather, so "cold" and "too hot" are learned against outdoor temperature (from the box's weather data) rather than fixed numbers.

| Fault | Condition | Held for |
| --- | --- | --- |
| Not running on demand | Thermostat calling, no hot-water draw, plug power at controls-only level | 15 min |
| Running but no heat | Fan and burner power drawn with no hot-water draw, probe 3 has not risen 5 °C | 10 min |
| Stopped during a call | Power dropped to idle while the thermostat still calls, and probe 3 is below its learned low point for the outdoor temperature | 10 min |

A modulating boiler stops when its water is hot, so a stop only counts when the supply is also cold.

![boiler reset automation · 2 checks, 3 outcomes](images/boiler-reset-flow.png)

**Safe to reset** means all of these: the plug, the probes and the thermostat are online; propane is above 10% with a recent reading; the heating season switch is on; and the reset limit is not reached. **Heat back** means the burner draws power, probe 3 rises at least 5 °C, and probe 1 starts climbing within 20 minutes. The floors respond slowly, so probe 1 only has to rise, not reach a target.

**Limits.** At most 1 reset per 6 hours and 2 per 24 hours. Once reached, faults only notify until someone presses *Clear* on the boiler page or 24 hours of normal running pass. Every attempt is logged with its fault, the readings and the result.

**Alerts that never reset anything:**

- Floor supply (probe 1) above 50 °C: with no mixing valve, the boiler's outdoor reset is set too hot or isn't working (the pump panel is rated for 150 °F).
- Boiler supply rising past its learned maximum for the outdoor temperature: overheat.
- Burner running for over 30 minutes with no call for heat and no water draw: neither heating nor hot water explains it.
- Hot water: the water pump ran for 5 minutes with no burner power, while the boiler should be firing (a hot-water failure the reset does not cover).
- Floor return (probe 2) below 10 °C: freeze risk, critical.
- A device offline for 30 minutes, or a low sensor battery.

## Efficiency and heat output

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

**Accuracy.** The manifold's sight-glass flow meters and the clamped probes are not calibrated: expect about ±10 to 15% on heat delivered. Good enough to follow trends week to week and season to season; a calibrated heat meter in the boiler loop stays possible later, and would also count heat lost before the manifold.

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

1. ~~**Notifications module.**~~ Done: v0.2.36 (PR #65). HA app and ntfy channels, the wall display for critical alerts; the existing solar alerts go through it. Self-hosted ntfy on the box comes later.
2. **Radios.** Zigbee2MQTT and Z-Wave JS containers with pairing from the setup page. Tested with simulated devices in the test HA first.
3. **Propane module.** Mopeka Pro Check over Bluetooth; can ship before the boiler hardware arrives.
4. **Boiler module, monitoring only.** One week of learning power levels, warm-up times, hot-water runs and floor response, with faults logged but no resets. I review that week for false faults before step 5.
5. **Boiler resets on.** With the limits above.
6. **Efficiency and heat output.** Floor flow and specs on the setup page; heat delivered, the house's heat loss and boiler heating efficiency.

## Open questions

- [x] Inside diameter and depth of the manifold wells, so the probes fit.

  Answer: probes will fit without issues.
- [x] Is there metal near the boiler outlet for probe 3, or only PEX?

  Answer: there are metal fittings that come right out of the boiler that can be used.
- [x] The propane tank: size, above or below ground, and does its gauge take a remote sender?

  Answer: 500 gallon horizontal, above ground; it supports a remote sender but could also use the Mopeka Pro Check sensor.
- [x] ntfy on ntfy.sh, or self-hosted behind the tunnel?

  Answer: let the user choose; if a Cloudflare site is already set up, recommend self-hosted.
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
- [ ] The floor loops' total flow (GPM) from the manifold flow meters, and whether the loops hold water or a glycol mix.
- [ ] The water pump's running amps from its nameplate, to confirm the plug's rating.
