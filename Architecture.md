<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/banner.png" width="100%">

# Architecture

This page describes the internal design of the plugin for contributors and curious users.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Overview

```mermaid
flowchart LR
    HUB["WeatherFlow Hub\n(UDP port 50222)"]
    UDP["pyweatherflowudp\nasyncio listener"]
    THREAD["Daemon thread\nasyncio event loop"]
    PLUGIN["Plugin callbacks\n(observation, wind,\nstrike, rain)"]
    INDIGO["Indigo\nupdateStatesOnServer"]

    HUB -->|UDP broadcast| UDP
    UDP --> THREAD
    THREAD -->|emit events| PLUGIN
    PLUGIN --> INDIGO
```

**Key design principle:** Indigo's plugin model is threading-based; `pyweatherflowudp` is asyncio-based. The plugin bridges the two by running the asyncio event loop in a dedicated daemon thread. Indigo's `updateStatesOnServer()` is documented as thread-safe, so callbacks from the async thread call it directly without any additional locking.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Component Breakdown

### WeatherFlowListener (pyweatherflowudp)

The bundled `pyweatherflowudp` library handles all UDP socket management, JSON parsing, and message dispatch. It provides:

- `WeatherFlowListener` — creates and manages the UDP datagram endpoint
- `TempestDevice`, `HubDevice` — typed device objects with Pint-quantity properties
- Event callbacks: `EVENT_OBSERVATION`, `EVENT_RAPID_WIND`, `EVENT_STRIKE`, `EVENT_RAIN_START`, `EVENT_STATUS_UPDATE`, `EVENT_LOAD_COMPLETE`, `EVENT_DEVICE_DISCOVERED`

All sensor values are returned as [Pint](https://pint.readthedocs.io/) `Quantity` objects carrying their native unit (e.g. `15.72 degC`, `1019.55 mbar`). The plugin extracts the magnitude and converts to the user's chosen display unit before writing to Indigo.

### Asyncio Event Loop Thread

```python
self._event_loop = asyncio.new_event_loop()
self._async_thread = threading.Thread(
    target=self._event_loop.run_forever,
    daemon=True,
    name="WeatherFlowEventLoop",
)
self._async_thread.start()
asyncio.run_coroutine_threadsafe(self._start_listener(), self._event_loop)
```

The loop runs forever in the background. Coroutines are submitted from Indigo's main thread via `run_coroutine_threadsafe`. Callbacks emitted by pyweatherflowudp execute on this async thread directly.

### runConcurrentThread (watchdog)

Indigo's `runConcurrentThread` runs as a 60-second heartbeat for two purposes:

1. **Listener health check:** Inspects the UDP socket task. If it has crashed, triggers a restart.
2. **Station silence detection:** Warns in the Event Log and updates `deviceStatus` if silent for > 5 minutes; repeats every 30 minutes while silent.

### Shutdown

```python
def shutdown(self):
    loop.call_soon_threadsafe(udp_task.cancel)
    loop.call_soon_threadsafe(loop.stop)
```

Both calls are synchronous callbacks — no `await`, no coroutine. This avoids a hang where `loop.stop()` races with a coroutine's `await`.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Unit Conversion

All unit conversions happen in two module-level tables:

| Table | Purpose |
|---|---|
| `_UNIT_SPECS` | Per-user-selectable categories (temp, pressure, wind, rain, altitude, distance) |
| `_FIXED_SPECS` | Fixed-unit categories (%, kg/m³, lux, W/m², V, dBm, s, min) |

The `_add_u()` helper converts using Pint's `.to()` where available (handles temperature offset correctly), falls back to a manual multiplication factor for units where Pint's spelling is unreliable, then writes a `{"key", "value", "uiValue", "decimalPlaces"}` dict to the state list.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Daily Rain — Runtime Monkey-Patching

`pyweatherflowudp` 1.5.2 parses the `obs_st` packet up to index 17. Index 18 (local daily rain) and index 21 (rain check status) are not exposed. Rather than modifying the pip-installed library files, the plugin patches the class at startup:

```python
_orig_parse = TempestDevice.parse_observation

def _parse_observation_extended(self, data):
    _orig_parse(self, data)
    for observation in data:
        n = len(observation)
        if n > 18 and observation[18] is not None:
            self._local_daily_rain_accumulation = observation[18]
        if n > 21 and observation[21] is not None:
            self._precipitation_analysis_type_raw = int(observation[21])

TempestDevice.parse_observation = _parse_observation_extended
TempestDevice.local_daily_rain_accumulation = property(...)
TempestDevice.rain_check = property(...)
```

The patch is guarded by `hasattr(TempestDevice, "local_daily_rain_accumulation")` so it runs at most once per process. The one-time diagnostic log uses an instance attribute (`self._obs_packet_logged`) rather than a closure variable, because closure variables persist in the patched function across plugin reloads.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## obs_st Packet Structure

```
Index  Field
  0    epoch (s UTC)
  1    wind_lull (m/s)
  2    wind_avg (m/s)
  3    wind_gust (m/s)
  4    wind_direction (°)
  5    wind_sample_interval (s)          ← exposed as wind_sample_interval state
  6    station_pressure (mbar)
  7    air_temperature (°C)
  8    relative_humidity (%)
  9    illuminance (lux)
 10    uv (index)
 11    solar_radiation (W/m²)
 12    rain_accumulated_previous_minute (mm)
 13    precipitation_type
 14    lightning_strike_avg_distance (km)
 15    lightning_strike_count
 16    battery (V)
 17    report_interval (min)             ← exposed as report_interval state
─── power-save cutoff: short packets end here (len=18) ───
 18    local_daily_rain_accumulation (mm) ← plugin reads via patch
 19    rain_accumulated_final (mm)
 20    local_daily_rain_accumulation_final (mm)
 21    precipitation_analysis_type        ← exposed as rain_check state
```

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## State Update Flow

```mermaid
sequenceDiagram
    participant Hub as WeatherFlow Hub
    participant UDP as pyweatherflowudp
    participant CB as Plugin callback
    participant Indigo as Indigo device

    Hub->>UDP: obs_st JSON (UDP broadcast)
    UDP->>UDP: parse_observation_extended()
    UDP->>CB: emit EVENT_OBSERVATION
    CB->>CB: midnight rollover check
    CB->>CB: get daily rain (index 18 or accumulate)
    CB->>CB: _build_observation_states()
    CB->>CB: unit conversion (_add_u)
    CB->>Indigo: updateStatesOnServer(states)
```

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Libraries

| Library | Role |
|---|---|
| [pyweatherflowudp](https://github.com/natekspencer/pyweatherflowudp) | UDP listener, JSON parsing, typed device properties, event dispatch |
| [Pint](https://pint.readthedocs.io/) | Physical quantity arithmetic and unit conversion |
| [PsychroLib](https://github.com/psychrometrics/psychrolib) | Wet bulb, delta-T, and related psychrometric calculations |
