<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/banner.png" width="100%">

# Installation

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Requirements

| Requirement | Notes |
|---|---|
| **Indigo** | Version 2025.2 or later. ServerApiVersion 3.4 is required for the state definitions used by this plugin. |
| **WeatherFlow hub** | Any model. Must be on the **same subnet** as the Mac running Indigo. UDP broadcast does not cross router boundaries or VLANs. |
| **UDP port 50222** | Must be reachable. Ensure the macOS firewall and any managed switch ACLs allow UDP traffic on this port. |

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Install the Plugin

1. Download `WeatherFlowTempest.indigoPlugin` from the [Releases](https://github.com/Ghawken/WeatherFlowTempest/releases) page.
2. Double-click the file — Indigo opens an install dialog.
3. Click **Install and Enable**.
4. The plugin starts immediately and begins listening for UDP broadcasts on port **50222**.

> **No further configuration is required** to receive data. The hub broadcasts automatically every ~60 seconds and the plugin picks it up.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Create Devices — Auto Method (Recommended)

The quickest way to get started:

1. Open **Plugins → WeatherFlow Tempest Weather Station → Configure**.
2. Click **Generate Devices**.
3. The plugin scans the list of discovered hardware and creates one Indigo device for every Tempest and Hub currently broadcasting on the network.
4. Devices appear in the main Indigo device folder and can be moved to any folder afterward.

> **If the button creates nothing:** the hub hasn't broadcast yet. Wait 60 seconds and try again. If the problem persists see [[Troubleshooting]].

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Create Devices — Manual Method

1. Go to **Devices → New Device**.
2. Set **Type** to *WeatherFlow Tempest Weather Station*.
3. Choose either **Tempest Weather Station** or **WeatherFlow Hub** as the device model.
4. In the device dialog, select your unit from the **Tempest Device** (or **Hub**) dropdown. Devices appear in the list as soon as the hub has broadcast at least once.
5. Click **Save**.

> **Tip:** If the dropdown shows *"No devices discovered yet"*, use the **Reload** button in the dialog after waiting 30–60 seconds for the hub to broadcast.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Upgrading

To upgrade the plugin:

1. Download the new `.indigoPlugin` bundle.
2. Double-click it — Indigo prompts to update the existing plugin.
3. Click **Install and Enable**.

Existing devices are preserved. New states added in the update are picked up automatically when the device next communicates (`stateListOrDisplayStateIdChanged()` is called on startup — no manual intervention needed).

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Uninstalling

1. In Indigo, go to **Plugins → WeatherFlow Tempest → Disable**, then **Remove Plugin**.
2. Delete any WeatherFlow devices you no longer want.

<img src="https://raw.githubusercontent.com/Ghawken/WeatherFlowTempest/main/Images/weather_divider_top_animated.gif" width="100%">

## Bundled Libraries

The plugin bundles the following Python packages (installed automatically by Indigo's package manager):

| Library | Version | Purpose |
|---|---|---|
| [pyweatherflowudp](https://github.com/natekspencer/pyweatherflowudp) | 1.5.2 | UDP listener, message parsing, sensor properties |
| [Pint](https://pint.readthedocs.io/) | 0.25.3 | Physical unit handling and conversion |
| [PsychroLib](https://github.com/psychrometrics/psychrolib) | 2.5.0 | Psychrometric calculations (wet bulb, delta-T) |

These are pip-installed by Indigo when the plugin is enabled and live in `Contents/Packages/` inside the plugin bundle. They are **not** modified by the plugin — all customisation is done at runtime.
