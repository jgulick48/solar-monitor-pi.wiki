# Water module

**Built: v0.2.45 (PR #75).** Off by default and monitoring only: nothing in the module switches the pump. It is the first domain module in [Modules design](Modules-design)'s list. It watches the water system through the Home Assistant the box already runs, using the same HA state feed as the boiler module.

## Inputs

On the setup page, the owner picks a Home Assistant entity for each input the site has. Every input is optional.

| Input | Entity | Gives |
| --- | --- | --- |
| Pump plug power (recommended) | A metering plug's power sensor (W or kW) | When the pump runs: run time, starts, and the pump alerts |
| Storage tank level | A level sensor in %, or in gallons or litres | Days of water left at the usual use, fill-ups, low-tank alerts |
| Water meter | A meter's running total (gal, L, m³, ft³ or CCF) | Measured use per day, and the overnight leak check |

Settings:
- **Nonstop-run limit:** default 20 minutes.
- **Pump nameplate amps:** used for the over-nameplate alert.
- **Pump flow:** used to estimate use from run time. Timing a bucket at a tap while the pump runs is close enough.
- **Tank:** its capacity, plus warning and critical levels (30% and 15%).

Metric sites enter and see litres; volumes are kept in US gallons inside the module.

The first field box has the water pump on the same metering plug model as the boiler (120 V, 10 A nameplate). That plug also backs up the [boiler module](Boiler-propane-and-notifications)'s hot-water detection.

## Pump runs

A pressure tank makes short runs, often 20 seconds or less. A once-a-minute look would miss most of them. So each minute the module reads every power reading the plug sent since its last look. The HA state feed keeps each one in VictoriaMetrics, so the module reads them back from its raw export.

- The pump counts as running above 30 W.
- Each run records its start, its length and its average power. The first 5 seconds are left out of the average, so the start-up surge doesn't count.
- The module only moves on once it has the readings. If VictoriaMetrics is down for a while, the runs in that gap are found once it answers, up to an hour back.
- Its **usual running power** is the median of its last 50 runs of a minute or more. It's only trusted after 20 such runs.

## Use and days left

Use per day comes from the first of these the site has:

1. **The meter:** the rise in its total. A drop (a reset or new meter), or a jump of over 2,000 gal in a minute, is ignored.
2. **The tank:** its drops, with a deadband for sensor noise (1%). A rise of 2% or more is a fill-up and is logged. This needs the tank's capacity unless the sensor reports volume.
3. **The pump:** run time × the pump's flow rate, shown as an estimate.

**Days left** = the tank's gallons ÷ the average use per full day over the last 7 days. It's shown once there are at least 3 full days; the first, partial day isn't counted. It assumes no refill, so for a tank that the well tops up it's a "how long without the well" figure.

## Alerts

Alerts go through the notifications module and can be switched off. Every alert is also logged on the Water page, and each one clears itself when the condition ends.

| Alert | When | Likely cause |
| --- | --- | --- |
| Running nonstop (critical) | One run longer than the limit (default 20 min) | A broken pipe, an open tap, a stuck pressure switch, lost prime |
| Low power | Running 3 minutes at under 70% of its usual power | Lost prime or running dry |
| Over nameplate | Running a minute or more above nameplate amps × 120 V, held 2 minutes | A failing motor or bearings |
| Rapid cycling | 6 runs of under 20 s within 10 minutes | A waterlogged pressure tank (check its air charge) or a failing pressure switch |
| Water used all night | Water in every hour from 1 to 5 am: meter flow, or without a meter a pump start in each hour. Checked at 5 am; it stays on that day | A running toilet or a leak |
| Tank low / very low (critical) | Under the warning or critical level for 10 minutes | Low water |
| Sensors offline | A chosen input has given no reading for 30 minutes | A plug or sensor dropped off its network |

The nonstop alert comes up to about a minute after the limit: the 30 s allowed for readings to reach VictoriaMetrics, plus the minute between steps.

## What it shows

- **Water page (`/water`):**
  - pump state, today's run time and runs, and starts in the last hour;
  - tank level, today's use (and where it came from), the usual use and days left;
  - the active alerts;
  - per-day table: use, pump run time, runs, longest run, fills, and how many night hours had water use;
  - the last 20 runs;
  - the alert log.
- **Wall display panel:** pump (running or off, for how long and at what power), pump today, tank, water left, used today. It turns red for a nonstop run or a critically low tank.
- **Home Assistant (`/api/ha`):** `Site water pump running`, `Site water pump run today`, `Site water pump starts today`, `Site water used today`, `Site water days left`, `Site water tank level`, `Site water alert`.
- **VictoriaMetrics:**
  - `water_pump_running`, `water_pump_run_seconds_today`, `water_pump_starts_today`, `water_pump_usual_watts`;
  - `water_used_today_gal{source}`, `water_tank_level_percent`, `water_tank_gallons`, `water_days_left`;
  - `water_rule_active{rule}`;
  - `water_role_info{role,entity_id}`: which Home Assistant entity fills each role (v0.2.46);
  - one sample per finished day, stamped at local noon (v0.2.46): `water_day_used_gal{source}`, `water_day_pump_run_minutes`, `water_day_pump_runs`, `water_day_longest_run_seconds`, `water_day_tank_filled_gal`, `water_day_night_hours`.
- **Grafana dashboard *Water*** (v0.2.46, Solar folder):
  - top row: pump now, run time and starts today, used today, tank, alerts now;
  - the pump plug's raw power, with the highest reading per slot so short runs still show at long ranges;
  - starts and run time per hour, tank level, meter total, days left, an alerts timeline;
  - per day: use (by source), pump run time, runs with the longest run, night hours with water use.

State is kept in `state/water.json`.

## Testing

- **Unit tests:** 18 in `tests/test_water.py`. They feed simulated plug readings every 10 seconds and cover short runs between steps, late readings, each alert, meter resets, tank use and fills, days left, metric units, and the setup form.
- **Test Pi** (simulated plug and meter over MQTT, alerts off):
  - runs of 20, 40 and 240 seconds were found exactly;
  - the meter's 40 gal matched 5 minutes at 8 GPM;
  - the nonstop alert was logged and then cleared;
  - Home Assistant created the 7 sensors.
- **Not tested yet:** real hardware. The module is off at the first field box until the pump plug is in Home Assistant.

## Open questions

- [ ] Is the field box's pump a well pump with a pressure tank, or a booster from a storage tank? With a tank sensor, days left becomes meaningful.
- [ ] The pump's flow rate, for the use estimate until there is a meter.
- [ ] After a week of real runs: are the rapid-cycling thresholds (6 runs under 20 s in 10 minutes) and the 70% low-power line right for this pump?
