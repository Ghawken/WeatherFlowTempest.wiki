<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/banner.png" width="100%">

# Tempest Device Configuration

Each Tempest device has its own configuration dialog. Open it via **Devices → (double-click the device) → Edit Device Settings**.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Configuration Fields

| Field | Description |
|---|---|
| **Tempest Device** | Serial number of the Tempest to associate with this Indigo device (format: `ST-xxxxxxxx`). Devices are populated in the dropdown automatically as soon as the hub has broadcast. |
| **Altitude (m)** | Station elevation in **metres above sea level**. Used to calculate sea-level pressure, cloud base, and freezing level. Set to `0` to disable those derived states. |
| **Temperature Unit** | `°C` (Celsius) or `°F` (Fahrenheit) |
| **Pressure Unit** | `hPa` (= mbar), `mmHg`, or `inHg` |
| **Wind Speed Unit** | `m/s`, `km/h`, `mph`, or `kn` (knots) |
| **Rain Unit** | `mm` or `in` (inches) |

Unit selections are **independent** — mix and match as needed (e.g. °C with inHg and mph).

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Unit Labels

The active unit for each category is reflected in four `unit_*` states on the device:

| State | Example values |
|---|---|
| `unit_temperature` | `°C`, `°F` |
| `unit_pressure` | `hPa`, `mmHg`, `inHg` |
| `unit_wind` | `m/s`, `km/h`, `mph`, `kn` |
| `unit_rain` | `mm`, `in` |

These are useful in Indigo Control Pages to display the unit alongside the value dynamically.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Altitude — Why It Matters

Setting a non-zero altitude unlocks three additional states:

| State | What it shows |
|---|---|
| `sea_level_pressure` | Station pressure corrected for altitude. Comparable to official weather reports (which always use sea-level pressure). |
| `cloud_base` | Estimated altitude above mean sea level of the cloud base, derived from temperature and humidity. |
| `freezing_level` | Estimated altitude above mean sea level where the air temperature reaches 0°C (32°F). |

```
Example:
  altitude = 150 m
  station_pressure = 1003.2 hPa
  sea_level_pressure = 1021.0 hPa   ← what a weather bureau would report
```

To find your altitude: right-click your location in Google Maps and read the elevation, or use a GPS app outdoors.

> Round to the nearest metre. The formula is not sensitive to small errors — ±10 m is fine.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Changing Units

Unit changes take effect on the **next observation** (within ~1 minute for normal operation, up to 5 minutes in power-save mode). The `uiValue` for all affected states updates at the same time as the value — both the number and the label switch atomically.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Hub Device Configuration

The Hub device has only one configurable field: the **Hub serial number** (`HB-xxxxxxxx`). Everything else is read directly from the hub's status broadcasts.

Hub states are updated whenever the hub sends a status message (approximately once per minute).
