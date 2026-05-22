<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/banner.png" width="100%">

# Troubleshooting

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Device Dropdown Shows "No Devices Discovered Yet"

**Cause:** The hub hasn't broadcast a UDP packet since the plugin started, or the broadcast is being blocked.

**Steps:**
1. Confirm the WeatherFlow hub and the Mac running Indigo are on the **same subnet**. UDP broadcast does not cross router boundaries or VLANs.
2. Check that the macOS firewall is not blocking UDP port 50222.
3. If you use a managed switch or access points with client isolation, ensure devices on the same VLAN can communicate via broadcast.
4. Wait 60 seconds then use the **Reload** button in the device dialog.
5. Use **Plugins → WeatherFlow Tempest → List Discovered WeatherFlow Devices** to confirm whether any serial numbers have been seen.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## `deviceStatus` Shows "No data — last seen N min ago"

**Cause:** The Tempest has not sent an observation for more than 5 minutes.

**Steps:**
1. Check the WeatherFlow app on your phone — if it also shows no data, the issue is hardware-side (hub power, Tempest battery, RF range).
2. Check the hub's LED. A flashing or amber LED indicates a Wi-Fi or power problem.
3. Confirm the Tempest is within RF range of the hub (≈ 30–50 m line of sight).
4. Use **Plugins → WeatherFlow Tempest → Restart UDP Listener** to rule out a socket issue.
5. Check the Indigo Event Log for listener error messages.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## `sea_level_pressure`, `cloud_base`, and `freezing_level` Are Missing

**Cause:** Altitude is set to `0` in the device configuration.

**Fix:** Edit the Tempest device, set **Altitude (m)** to your station's elevation above sea level. These states populate on the next observation.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## `rain_today` Shows 0.00 When It Has Rained

**Cause A — Power-save mode:** If the Tempest is in MODE_2 or higher (low battery), the plugin accumulates from per-minute values. If rain fell before the plugin was running, those minutes are lost.

**Cause B — Just installed:** The plugin has no history. `rain_today` builds up from the moment the plugin first runs.

**Workaround:** Charge the Tempest (ensure it has direct sun). Once the battery recovers and the device exits power-save mode, the hub's authoritative daily total (index 18) reappears and the plugin switches to it automatically.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## `sensor_status` Shows All Sensors Failed

**Cause:** This is a known reporting artefact in firmware 181 (and possibly others). The Tempest broadcasts a hardware register value before its sensor self-test completes. All 9 sensor bits are set simultaneously — a pattern that cannot represent a real partial failure.

**Plugin behaviour:** The plugin detects this pattern and displays `OK` instead, matching the WeatherFlow app behaviour. If only a **subset** of sensors appear as failed, that is a genuine hardware fault.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## "Address Already in Use" After Plugin Restart

**Cause:** The old UDP socket had not fully released the OS port before the new listener tried to bind.

**Fix:** Upgrade to the latest version. The plugin now waits 2 seconds after closing the socket before rebinding. If you still see it occasionally, wait a few seconds — the watchdog retries within 60 seconds automatically.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Enabling Debug Logging

1. Open **Plugins → WeatherFlow Tempest → Configure**.
2. Set **Indigo Log Level** to *Debugging Messages*.
3. Click **Save**.

At debug level you can see:
- Every observation value before and after unit conversion.
- The raw `obs_st` packet contents and which indices were present.
- Which rain source is active: `(hub)` vs `(accumulated)`.
- Sensor status raw hex value alongside the decoded fault list.

For maximum detail, set **File Log Level** to *Detailed Debugging Messages*. The plugin log file is at:

```
~/Library/Application Support/Perceptive Automation/Indigo 2025.x/Logs/<plugin-id>.log
```

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Reading the Debug Log — Rain Example

Healthy debug output when index 18 is present (full packet, normal battery):

```
obs_st raw packet: len=22  full=[1748000000, 0.0, 1.2, 3.4, 180, 60, ...]
obs_st extended indices: [18]=12.3 [19]=12.3 [20]=12.3 [21]=1
ST-00053701: observation  temp=14.2  humidity=88.0  rain_today=12.30 mm (hub)
```

In power-save mode (short packet, low battery):

```
obs_st raw packet: len=18  full=[1748000000, 0.0, 0.0, 0.0, 0, 60, ...]
obs_st extended indices: [18]=absent [19]=absent [20]=absent [21]=absent
ST-00053701: observation  temp=15.7  humidity=96.4  rain_today=0.04 mm (accumulated)
```

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Reporting a Bug

Please open an issue at [github.com/Ghawken/WeatherFlowTempest/issues](https://github.com/Ghawken/WeatherFlowTempest/issues) and include:

- Indigo version and plugin version
- Tempest firmware version (`firmware_revision` state)
- Power-save mode (`power_save_mode` state)
- The relevant section of the Indigo Event Log at Debug level
