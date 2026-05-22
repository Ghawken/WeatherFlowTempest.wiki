<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/banner.png" width="100%">

# Rain Data

Rain data is the most complex part of the plugin because the WeatherFlow hub only broadcasts what it currently knows, and the amount it broadcasts depends on the battery level of the Tempest.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## The obs_st Packet

Every observation from the Tempest arrives in a UDP message called `obs_st`. It is a JSON array of numeric values. The relevant indices are:

| Index | Field | Always present? |
|---|---|---|
| 12 | Rain accumulated in the previous minute (mm) | Yes |
| 13 | Precipitation type (0=none, 1=rain, 2=hail, 3=mix) | Yes |
| 18 | Local daily rain accumulation (mm) — resets at hub local midnight | **Only in full packets** |
| 19 | Rain accumulated (rain-check corrected) | Only in later firmware |
| 20 | Daily rain accumulation (rain-check corrected) | Only in later firmware |
| 21 | Precipitation analysis type — Rain Check (0=none, 1=on, 2=off) | Only in full packets |

**Full packet** (22 elements) is sent in power-save modes 0 and 1.
**Short packet** (18 elements, indices 0–17 only) is sent in power-save modes 2, 3, and 4.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Power-Save Modes and Packet Length

```
Battery level ──────────────────────────────────→ low
Mode:           0        1        2        3        4
Interval:      1 min    1 min    1 min   5 min   5 min
Rapid wind:     Yes      Yes      No       No       No
Index 18+:      Yes      Yes     ─────── No ────────
```

When battery voltage falls below roughly 2.35 V the Tempest transitions through progressively deeper power-save modes. In MODE_2 and below it stops sending the extended fields at index 18 onwards.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## How the Plugin Sources Daily Rain

### When index 18 is present (normal operation)

The hub maintains a running daily total internally, resetting it at local midnight. The plugin reads this value directly — it is authoritative, survives plugin restarts, and requires no calculation.

```
obs_st[18] → rain_today (hub)
```

### When index 18 is absent (power-save mode)

The plugin falls back to **accumulating per-minute values** from index 12:

```
each observation:
  rain_today = rain_today_raw_mm (stored state) + obs_st[12]
```

This is written back to the `rain_today_raw_mm` state after each observation, providing persistence across plugin restarts.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Data Flow Diagram

```mermaid
flowchart TD
    A[obs_st packet arrives] --> B{len > 18?}
    B -- Yes --> C[Read index 18
daily rain mm]
    B -- No --> D[Read index 12
prev-minute rain mm]
    C --> E[rain_today = index 18]
    D --> F[rain_today_raw_mm
from device state]
    F --> G[rain_today = prior + index 12]
    E --> H[Write rain_today state]
    G --> H
    H --> I[Write rain_today_raw_mm
for next restart]
```

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Midnight Rollover

At local midnight the hub resets its index 18 counter. The plugin detects the day change by comparing `datetime.date.today()` against the `rain_today_date` device state:

1. **Day changed while plugin was running:** Copies `rain_today_raw_mm` → `rain_yesterday`, then zeros the accumulator for the new day.
2. **Day changed between plugin runs:** Reads the stored `rain_today_date` on the first observation. If it differs from today, carries yesterday's value and resets.

This means `rain_yesterday` persists correctly across reboots and plugin restarts.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Switching Between Hub and Accumulated Mode

When the battery recovers and the Tempest exits power-save mode, the packet length grows back and the plugin **automatically switches to the hub's index 18 value**. No manual intervention is needed.

You can see which source is active in the **Indigo Event Log** at Debug level:

```
ST-00053701: observation  temp=18.4  humidity=78.2  rain_today=3.20 mm (hub)
ST-00053701: observation  temp=15.1  humidity=89.0  rain_today=0.04 mm (accumulated)
```

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Known Limitations

| Limitation | Detail |
|---|---|
| **Power-save accumulation is not retroactive** | If the plugin was not running while rain fell in power-save mode, those minutes are lost. |
| **Yesterday's rain requires at least one midnight** | If the plugin has never run across a midnight the `rain_yesterday` state will be 0 until the first rollover is observed. |
| **Hub midnight ≠ system midnight** | The hub resets index 18 at its own configured local midnight. If `rain_today` resets before the system clock hits midnight, the hub's timezone may be misconfigured. |
