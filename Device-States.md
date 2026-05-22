# Device States Reference

---

## Tempest Weather Station

### Temperature

| State | Description | Unit | Notes |
|---|---|---|---|
| `air_temperature` | Ambient air temperature | °C / °F | Direct sensor reading |
| `temperature` | Alias for `air_temperature` | °C / °F | Backwards-compatibility alias |
| `feels_like_temperature` | Apparent / feels-like temperature | °C / °F | Combines wind chill and heat index depending on conditions |
| `dew_point_temperature` | Dew point | °C / °F | Derived from temperature + humidity |
| `wet_bulb_temperature` | Wet bulb temperature | °C / °F | Derived via psychrometric calculation |
| `wind_chill_temperature` | Wind chill | °C / °F | Only relevant below ~10°C with wind; `None` otherwise |
| `heat_index` | Heat index | °C / °F | Only relevant above ~27°C with humidity; `None` otherwise |
| `delta_t` | Delta-T (dry bulb − wet bulb) | Δ°C | Stays in Celsius regardless of temperature unit selection |

---

### Atmospheric

| State | Description | Unit | Notes |
|---|---|---|---|
| `relative_humidity` | Relative humidity | % | Direct sensor reading |
| `station_pressure` | Raw station pressure (not altitude-corrected) | hPa / mmHg / inHg | Reflects actual air pressure at sensor elevation |
| `sea_level_pressure` | Altitude-corrected sea-level pressure | hPa / mmHg / inHg | Requires **Altitude > 0** to be set in device config |
| `vapor_pressure` | Vapour pressure | hPa / mmHg / inHg | Derived from temperature + humidity |
| `air_density` | Air density | kg/m³ | Always metric — not affected by unit preferences |

---

### Derived — Altitude Required

These states are only populated when **Altitude (m)** is set to a non-zero value in the device configuration.

| State | Description | Unit |
|---|---|---|
| `cloud_base` | Estimated altitude AMSL of the cloud base | m / ft |
| `freezing_level` | Estimated altitude AMSL where temperature reaches 0°C | m / ft |

---

### Light and UV

| State | Description | Unit | Notes |
|---|---|---|---|
| `illuminance` | Illuminance | lux | Direct sensor reading |
| `solar_radiation` | Solar irradiance | W/m² | Direct sensor reading |
| `uv` | UV index | (dimensionless) | Scale: 0–11+; >6 is high |

---

### Rain

| State | Description | Unit | Notes |
|---|---|---|---|
| `rain_accumulation_previous_minute` | Rain accumulated during the previous minute | mm / in | Direct from hub (obs_st index 12) |
| `rain_rate` | Current rain rate | mm/h / in/h | Derived: previous-minute accumulation × 60 |
| `rain_intensity` | Human-readable rain intensity label | — | See table below |
| `rain_today` | Rain accumulated since local midnight | mm / in | See [[Rain-Data]] for sourcing details |
| `rain_yesterday` | Previous day's total rain | mm / in | Captured at midnight rollover |
| `precipitation_type` | Current precipitation type | — | `none`, `rain`, `hail`, or `rain_hail` |
| `last_rain_start` | Timestamp of the most recent rain-start event | UTC string | Fires from a discrete event, not an observation |

**Rain intensity labels:**

| Label | Rate (mm/h) |
|---|---|
| `None` | 0 |
| `Very Light` | < 0.5 |
| `Light` | 0.5 – 2.5 |
| `Moderate` | 2.5 – 10 |
| `Heavy` | 10 – 50 |
| `Violent` | > 50 |

> **Rain data persistence:** `rain_today` and `rain_yesterday` survive plugin restarts via the `rain_today_raw_mm` and `rain_today_date` states (see below). You do not need to do anything — recovery is automatic.

**Internal persistence states** (not intended for display, but safe to reference):

| State | Description |
|---|---|
| `rain_today_raw_mm` | `rain_today` in raw millimetres, used to resume after restart |
| `rain_today_date` | ISO date of the current `rain_today` total, used to detect day rollovers |

---

### Lightning

| State | Description | Unit | Notes |
|---|---|---|---|
| `lightning_strike_count` | Strikes detected in the last observation window | count | Resets each observation |
| `lightning_strike_average_distance` | Average distance of recent strikes | km | Rolling window |
| `last_strike_distance` | Distance of the most recent individual strike | km | Updated by the strike event, not the observation |
| `last_strike_energy` | Energy of the most recent strike | (relative units) | Raw energy value from the sensor |

---

### Wind

| State | Description | Unit | Notes |
|---|---|---|---|
| `wind_speed` | Most recent instantaneous wind speed | m/s / km/h / mph / kn | Updated by rapid-wind (~3 s); falls back to observation average |
| `wind_average` | 1-minute average wind speed | m/s / km/h / mph / kn | From the observation packet |
| `wind_gust` | 1-minute wind gust | m/s / km/h / mph / kn | Highest 3-second reading in the past minute |
| `wind_lull` | 1-minute wind lull | m/s / km/h / mph / kn | Lowest 3-second reading in the past minute |
| `wind_direction` | Most recent instantaneous wind direction | ° | Updated by rapid-wind |
| `wind_direction_average` | 1-minute average wind direction | ° | From the observation packet |
| `wind_direction_cardinal` | Instantaneous cardinal direction | string | N, NE, E, SE, S, SW, W, NW |
| `wind_direction_average_cardinal` | Average cardinal direction | string | N, NE, E, SE, S, SW, W, NW |

---

### Battery and Power

| State | Description | Unit | Notes |
|---|---|---|---|
| `battery` | Battery voltage | V | 2.355 V = ~100 %, 1.8 V = 0 % |
| `battery_percent` | Battery level | % | Derived from voltage using WeatherFlow's characteristic curve |
| `power_save_mode` | Active power-save mode | string | `MODE_0` – `MODE_4`; affects observation frequency and packet content |

**Power-save modes:**

| Mode | Report interval | Rapid-wind | Full obs_st packet (index 18+) |
|---|---|---|---|
| `MODE_0` | 1 minute | Yes | Yes |
| `MODE_1` | 1 minute | Yes | Yes |
| `MODE_2` | 1 minute | No | No — daily rain from index 18 unavailable |
| `MODE_3` | 5 minutes | No | No |
| `MODE_4` | 5 minutes | No | No |

In modes 2–4 the plugin automatically falls back to accumulating daily rain from per-minute values. See [[Rain-Data]].

---

### Unit Indicators

| State | Description | Example |
|---|---|---|
| `unit_temperature` | Active temperature unit | `°C`, `°F` |
| `unit_pressure` | Active pressure unit | `hPa`, `mmHg`, `inHg` |
| `unit_wind` | Active wind speed unit | `km/h`, `m/s`, `mph`, `kn` |
| `unit_rain` | Active rain unit | `mm`, `in` |

---

### Diagnostics

| State | Description | Notes |
|---|---|---|
| `rssi` | Tempest RF signal strength (dBm) | Signal to hub; > −80 dBm is good |
| `hub_rssi` | Hub RF signal strength (dBm) | Hub's view of the Tempest signal |
| `firmware_revision` | Tempest firmware version | e.g. `181` |
| `hub_sn` | Hub serial number | e.g. `HB-00042529` |
| `up_since` | Timestamp when the Tempest last powered on | UTC string |
| `last_report` | Timestamp of the most recent observation | UTC string |
| `sensor_status` | Sensor fault flags, or `OK` | See note below |
| `deviceStatus` | Connection health | See table below |

**`sensor_status` note:** Firmware version 181 (and possibly others) broadcasts a value where all sensor bits are set simultaneously immediately after boot — before the sensor self-test completes. The WeatherFlow app displays `OK` in this case; this plugin matches that behaviour. If only a *subset* of sensors are listed as failed, that is a genuine hardware fault.

**`deviceStatus` values:**

| Value | Meaning |
|---|---|
| `Waiting for data` | Plugin just started; no observation received yet |
| `Active` | Data is flowing normally |
| `No data — last seen N min ago` | No observation in > 5 minutes |

---

## WeatherFlow Hub

| State | Description | Notes |
|---|---|---|
| `firmware_revision` | Hub firmware version | e.g. `191` |
| `rssi` | Hub Wi-Fi signal strength (dBm) | Signal to router |
| `up_since` | Timestamp of last hub boot | UTC string |
| `uptime` | Seconds since last boot | Raw integer |
| `reset_flags` | Reason(s) for the last reset | Comma-separated; e.g. `PIN, WDG` |
| `deviceStatus` | Connection status | `Active` or `Waiting for data` |
