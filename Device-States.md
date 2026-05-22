<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/banner.png" width="100%">

# Device States Reference

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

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

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

### Atmospheric

| State | Description | Unit | Notes |
|---|---|---|---|
| `relative_humidity` | Relative humidity | % | Direct sensor reading |
| `station_pressure` | Raw station pressure (not altitude-corrected) | hPa / mmHg / inHg | Reflects actual air pressure at sensor elevation |
| `sea_level_pressure` | Altitude-corrected sea-level pressure | hPa / mmHg / inHg | Requires **Altitude > 0** to be set in device config |
| `vapor_pressure` | Vapour pressure | hPa / mmHg / inHg | Derived from temperature + humidity |
| `air_density` | Air density | kg/m³ | Always metric — not affected by unit preferences |
| `cloud_base` | Estimated altitude AMSL of the cloud base | m / ft | Requires altitude > 0 |
| `freezing_level` | Estimated altitude AMSL at 0°C | m / ft | Requires altitude > 0 |

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

### Light and UV

| State | Description | Unit | Notes |
|---|---|---|---|
| `illuminance` | Illuminance | lux | Direct sensor reading |
| `solar_radiation` | Solar irradiance | W/m² | Direct sensor reading |
| `uv` | UV index | (dimensionless) | Scale: 0–11+; >6 is high |

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

### Rain

| State | Description | Unit | Notes |
|---|---|---|---|
| `rain_accumulation_previous_minute` | Rain accumulated during the previous minute | mm / in | Direct from hub (obs_st index 12) |
| `rain_rate` | Current rain rate | mm/h / in/h | Derived: previous-minute accumulation × 60 |
| `rain_intensity` | Human-readable rain intensity label | — | None / Very Light / Light / Moderate / Heavy / Violent |
| `rain_today` | Rain accumulated since local midnight | mm / in | See [[Rain-Data]] for sourcing details |
| `rain_yesterday` | Previous day's total rain | mm / in | Captured at midnight rollover |
| `rain_check` | WeatherFlow Rain Check verification status | — | `none` / `on` / `off`  (obs_st index 21) |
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

**Internal persistence states** (used for restart recovery — not intended for display):

| State | Description |
|---|---|
| `rain_today_raw_mm` | `rain_today` in raw millimetres |
| `rain_today_date` | ISO date of the current `rain_today` total |

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

### Lightning

| State | Description | Unit | Notes |
|---|---|---|---|
| `lightning_strike_count` | Strikes detected in the last observation window | count | Resets each observation |
| `lightning_strike_average_distance` | Average distance of recent strikes | km | Rolling window |
| `last_strike_distance` | Distance of the most recent individual strike | km | Updated by the strike event |
| `last_strike_energy` | Energy of the most recent strike | (relative) | Raw energy value from the sensor |
| `last_strike_time` | Timestamp of the most recent strike | UTC string | Updated by the strike event |

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

### Wind

| State | Description | Unit | Notes |
|---|---|---|---|
| `wind_speed` | Most recent instantaneous wind speed | m/s / km/h / mph / kn | Updated by rapid-wind (~3 s) |
| `wind_average` | 1-minute average wind speed | m/s / km/h / mph / kn | From the observation packet |
| `wind_gust` | 1-minute wind gust | m/s / km/h / mph / kn | Highest 3-second reading in the past minute |
| `wind_lull` | 1-minute wind lull | m/s / km/h / mph / kn | Lowest 3-second reading in the past minute |
| `wind_direction` | Most recent instantaneous wind direction | ° | Updated by rapid-wind |
| `wind_direction_average` | 1-minute average wind direction | ° | From the observation packet |
| `wind_direction_cardinal` | Instantaneous cardinal direction | string | N, NE, E, SE, S, SW, W, NW |
| `wind_direction_average_cardinal` | Average cardinal direction | string | N, NE, E, SE, S, SW, W, NW |
| `wind_sample_interval` | Duration of the wind sample window | seconds | Typically 3 s (rapid-wind) or 60 s (observation) |

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

### Battery and Power

| State | Description | Unit | Notes |
|---|---|---|---|
| `battery` | Battery voltage | V | 2.355 V ≈ 100 %, 1.8 V = 0 % |
| `battery_percent` | Battery level | % | Derived from voltage |
| `power_save_mode` | Active power-save mode | string | `MODE_0` – `MODE_4`; affects observation frequency and packet content |
| `report_interval` | Observation reporting frequency | minutes | 1 min normal; 5 min in deep power-save |

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

### Unit Indicators

| State | Example |
|---|---|
| `unit_temperature` | `°C`, `°F` |
| `unit_pressure` | `hPa`, `mmHg`, `inHg` |
| `unit_wind` | `km/h`, `m/s`, `mph`, `kn` |
| `unit_rain` | `mm`, `in` |

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

### Diagnostics

| State | Description | Notes |
|---|---|---|
| `rssi` | Tempest RF signal strength (dBm) | Signal to hub; > −80 dBm is good |
| `hub_rssi` | Hub RF signal strength (dBm) | Hub's view of the Tempest signal |
| `firmware_revision` | Tempest firmware version | e.g. `181` |
| `hub_sn` | Hub serial number | e.g. `HB-00042529` |
| `up_since` | Timestamp when the Tempest last powered on | UTC string |
| `last_report` | Timestamp of the most recent observation | UTC string |
| `sensor_status` | Sensor fault flags, or `OK` | All-bits-set is a firmware artifact — plugin displays `OK` |
| `deviceStatus` | Connection health | `Waiting for data` / `Active` / `No data — last seen N min ago` |

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## WeatherFlow Hub

| State | Description | Notes |
|---|---|---|
| `firmware_revision` | Hub firmware version | e.g. `191` |
| `rssi` | Hub Wi-Fi signal strength (dBm) | Signal to router |
| `up_since` | Timestamp of last hub boot | UTC string |
| `uptime` | Seconds since last boot | Raw integer |
| `reset_flags` | Reason(s) for the last reset | Comma-separated; e.g. `PIN, WDG` |
| `deviceStatus` | Connection status | `Active` or `Waiting for data` |
