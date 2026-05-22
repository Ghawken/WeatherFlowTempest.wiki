<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/banner.png" width="100%">

# Plugin Configuration

Open the plugin preferences via **Plugins → WeatherFlow Tempest Weather Station → Configure**.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Settings Reference

| Setting | Default | Description |
|---|---|---|
| **Generate Devices** | — | Scans discovered hardware and creates one Indigo device per Tempest and Hub. Safe to re-run; already-existing devices are skipped. |
| **UDP Port** | `50222` | The port the WeatherFlow hub broadcasts on. Change only if you have modified your hub's broadcast port (very rare). Must be in the range 1024–65535. |
| **Listen Address** | `0.0.0.0` | Network interface to listen on. `0.0.0.0` means *all interfaces*, which is correct for most setups. Set to a specific IP if you need to restrict to one interface. |
| **Indigo Log Level** | Info | Verbosity of messages in the **Indigo Event Log**. Set to *Debugging Messages* for verbose output during troubleshooting. |
| **File Log Level** | Debug | Verbosity of the plugin's **log file** (`~/Library/Application Support/Perceptive Automation/Indigo 2025.x/Logs/`). *Detailed Debugging Messages* gives maximum detail. |

> **Saving preferences** automatically restarts the UDP listener with the new settings.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Log Levels

| Indigo Level | What you see |
|---|---|
| Critical | Plugin startup/shutdown only |
| Error | Listener failures, device errors |
| Warning | Station silence detected, sensor faults |
| Info | Device discovery, observation confirmed, daily rain rollovers |
| Debug | Every observation value, unit conversions, raw UDP packet indices |

For day-to-day use, **Info** is recommended. Use **Debug** when diagnosing a missing state or unexpected value.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Plugin Menu

Two commands are available under **Plugins → WeatherFlow Tempest Weather Station**:

### List Discovered WeatherFlow Devices
Writes a summary of all currently-discovered hardware to the Event Log:

```
Discovered WeatherFlow devices (2):
  ST-00053701  model=Tempest   firmware=181
  HB-00042529  model=Hub       firmware=191
```

Use this to confirm the hub is broadcasting and the correct serial numbers are visible before creating devices manually.

### Restart UDP Listener
Stops and restarts the background socket without reloading the plugin. Useful after:
- A network change (Wi-Fi handoff, VPN toggle)
- The `deviceStatus` on all stations shows *"No data"* but the hub is clearly online
- Changing the macOS firewall settings

The listener also restarts automatically within 60 seconds if the socket task crashes for any reason.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Generate Devices — Detail

When you click **Generate Devices**, the plugin:

1. Iterates all entries in its discovery cache (devices that have broadcast since the plugin started).
2. Checks whether an Indigo device with the same serial number already exists.
3. Creates missing devices with default settings:
   - Temperature: **°C**
   - Pressure: **hPa**
   - Wind: **m/s**
   - Rain: **mm**
   - Altitude: **0** (sea-level pressure and derived altitude states disabled until set)

You can change unit preferences per-device at any time — see [[Tempest-Device-Configuration]].
