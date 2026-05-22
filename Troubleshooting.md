# Troubleshooting

---

## Device Dropdown Shows "No Devices Discovered Yet"

**Cause:** The hub hasn't broadcast a UDP packet since the plugin started, or the broadcast is being blocked.

**Steps:**
1. Confirm the WeatherFlow hub and the Mac running Indigo are on the **same subnet**. UDP broadcast does not cross router boundaries or VLANs.
2. Check that the macOS firewall is not blocking UDP port 50222. Go to *System Preferences → Security & Privacy → Firewall → Firewall Options* and look for a block rule.
3. If you use a managed switch or access points with client isolation, ensure devices on the same VLAN can communicate via broadcast.
4. Wait 60 seconds (hubs broadcast status approximately once per minute) then use the **Reload** button in the device dialog.
5. Use **Plugins → WeatherFlow Tempest → List Discovered WeatherFlow Devices** in the Indigo Event Log to confirm whether any serial numbers have been seen.

---

## `deviceStatus` Shows "No data — last seen N min ago"

**Cause:** The Tempest has not sent an observation for more than 5 minutes.

**Steps:**
1. Check the WeatherFlow app on your phone — if it also shows no data, the issue is hardware-side (hub power, Tempest battery, RF range).
2. Check the hub's LED. A flashing or amber LED indicates a Wi-Fi or power problem.
3. Confirm the Tempest is within RF range of the hub (≈ 30–50 m line of sight without obstruction).
4. Use **Plugins → WeatherFlow Tempest → Restart UDP Listener** to rule out a socket issue on the Indigo Mac side.
5. Check the Indigo Event Log for listener error messages.

---

## `sea_level_pressure`, `cloud_base`, and `freezing_level` Are Missing

**Cause:** Altitude is set to `0` in the device configuration.

**Fix:** Edit the Tempest device, set **Altitude (m)** to your station's elevation above sea level. These states populate on the next observation.

---

## `rain_today` Shows 0.00 When It Has Rained

**Cause A — Power-save mode, no prior rain today:** If the Tempest is in MODE_2 or higher (low battery), the plugin accumulates from per-minute values. If the rain fell before the plugin was running, those minutes are lost and the total will be lower than actual.

**Cause B — Just installed:** The plugin has no history. `rain_today` builds up from the moment the plugin first runs.

**Workaround:** Charge the Tempest (move it to direct sun, or remove obstacles). Once the battery recovers and the device exits power-save mode, the hub's authoritative daily total (index 18 of the obs_st packet) reappears and the plugin switches to it automatically.

---

## `sensor_status` Shows All Sensors Failed

**Cause:** This is a known reporting artefact in firmware 181 (and possibly others). The Tempest broadcasts a hardware register value before its sensor self-test completes. All 9 sensor bits are set simultaneously — a pattern that cannot represent a real partial failure.

**Plugin behaviour:** The plugin detects this pattern and displays `OK` instead, matching the WeatherFlow app behaviour.

If only a **subset** of sensors appear as failed (e.g. just "Temperature Failed"), that is a genuine hardware fault and should be reported to WeatherFlow support.

---

## "Address Already in Use" After Plugin Restart

**Cause:** The old UDP socket had not fully released the OS port before the new listener tried to bind. This was a bug in earlier versions of the plugin.

**Fix:** Upgrade to the latest version. The plugin now waits 2 seconds after closing the socket before rebinding, which gives the kernel time to release the ephemeral binding.

If you still see the error occasionally after a manual **Restart UDP Listener**, wait a few seconds and try again — or simply leave it; the `runConcurrentThread` watchdog detects a failed socket and retries within 60 seconds.

---

## Plugin Hangs or Stops Responding on Shutdown

**Cause:** Earlier versions awaited async coroutines inside `shutdown()`, which could race with the event loop stopping.

**Fix:** Upgrade to the latest version. Shutdown now uses `call_soon_threadsafe` with synchronous callbacks only — no coroutines, no awaits, no hang.

---

## Enabling Debug Logging

For detailed diagnostics:

1. Open **Plugins → WeatherFlow Tempest → Configure**.
2. Set **Indigo Log Level** to *Debugging Messages*.
3. Click **Save**.

At debug level the Event Log shows:
- Every observation value (temperature, humidity, pressure, rain, wind) with magnitudes before and after unit conversion.
- The raw `obs_st` packet contents and which indices were present (useful for diagnosing rain data issues).
- Sensor status raw hex value alongside the decoded fault list.
- Power-save mode and battery level at each observation.

For even more detail, set **File Log Level** to *Detailed Debugging Messages*. The plugin log file is at:

```
~/Library/Application Support/Perceptive Automation/Indigo 2025.x/Logs/<plugin-id>.log
```

---

## Reading the Debug Log — Rain Example

A healthy debug log for rain looks like this when index 18 is present (full packet):

```
obs_st raw packet: len=22  full=[1748000000, 0.0, 1.2, 3.4, 180, 60, ...]
obs_st rain indices: [12]=0.5 [13]=1 [18]=12.3 [19]=12.3 [20]=12.3 [21]=absent
ST-00053701: observation  temp=14.2  humidity=88.0  rain_today=12.30 mm (hub)
```

In power-save mode (short packet):

```
obs_st raw packet: len=18  full=[1748000000, 0.0, 0.0, 0.0, 0, 60, ...]
obs_st rain indices: [12]=0.0 [13]=0 [18]=absent [19]=absent [20]=absent [21]=absent
ST-00053701: observation  temp=15.7  humidity=96.4  rain_today=0.04 mm (accumulated)
```

The `(hub)` / `(accumulated)` tag at the end of each observation line tells you which source is active.

---

## Reporting a Bug

Please open an issue at [github.com/Ghawken/WeatherFlowTempest/issues](https://github.com/Ghawken/WeatherFlowTempest/issues) and include:

- Indigo version
- Plugin version
- WeatherFlow hub firmware version (from the `firmware_revision` hub state)
- Tempest firmware version (from the `firmware_revision` Tempest state)
- Power-save mode (from `power_save_mode`)
- The relevant section of the Indigo Event Log at Debug level
