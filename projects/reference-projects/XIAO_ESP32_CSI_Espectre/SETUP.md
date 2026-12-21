# Set up ESPectre on the XIAO ESP32 series

## Quick Start

Use [ESPHome 2026.12.0 or later](https://esphome.io/install/) and a 2.4 GHz Wi-Fi network with IPv4. The example uses ESPHome's built-in ESPectre component. Connect the build computer to the internet so ESPHome can fetch the matching SDK from the [Espressif Component Registry](https://components.espressif.com/components/francescopace/espectre).

### Upgrade an existing sensor

Before installing the firmware, back up your YAML and secrets. If you use Home Assistant, [update it to 2026.9.0 or later](https://esphome.io/blog/2026/12/16/esphome-2026-12/#upgrade-checklist) first. Earlier versions can recreate entities and remove associated helpers.

If your old YAML loads `espectre` under `external_components`, start with the new file below. Keep its top-level `espectre:` block and leave out the old Git source. Copy your previous `esphome.name` to keep the hostname. Check any custom detection settings against the [built-in component options](https://esphome.io/components/espectre/) before reapplying them. Use USB for the transition to encrypted updates.

<a name="1-install-esphome"></a>

### Install ESPHome

Use [ESPHome Device Builder](https://esphome.io/install/) in Home Assistant or on your computer. If you prefer the command line, choose the Python instructions below or use [Docker on Linux](#docker-on-linux) after preparing your configuration files.

<details>
<summary>Install the command-line tool in a Python virtual environment</summary>

Use Python 3.12 or later. Open a terminal in your project directory and run the commands for your operating system.

**macOS or Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "esphome>=2026.12.0"
```

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install "esphome>=2026.12.0"
```

Run `esphome version` to check the installation. If you open a new terminal, activate the environment again before running ESPHome commands.

</details>

<a name="2-download-a-configuration-file"></a>

### Choose your XIAO

Download [espectre-xiao.yaml](examples/espectre-xiao.yaml) with **Download raw file**. In ESPHome Device Builder, choose **Import from File**, then edit the configuration. For the command line, save it in a local directory.

Set `xiao_board` under `substitutions` for your model. The same file works on all four boards.

| XIAO | Board ID | Preset for a local checkout |
|------|----------|-----------------------------|
| ESP32-C3 | `seeed_xiao_esp32c3` | [espectre-c3.yaml](examples/espectre-c3.yaml) |
| ESP32-C5 | `seeed_xiao_esp32c5` | [espectre-c5.yaml](examples/espectre-c5.yaml) |
| ESP32-C6 | `seeed_xiao_esp32c6` (default) | [espectre-c6.yaml](examples/espectre-c6.yaml) |
| ESP32-S3 | `seeed_xiao_esp32s3` | [espectre-s3.yaml](examples/espectre-s3.yaml) |

If you cloned the repository, you can run a preset from `examples/` instead. It selects the board, keeps the original XIAO hostname, and includes `espectre-xiao.yaml` from the same directory. Keep both files together.

<a name="4-configure-wifi"></a>

### Configure Wi-Fi and encryption

Set the Wi-Fi credentials **before** installing the firmware. These examples do not start a fallback access point.

Open **Secrets** in Device Builder or create `secrets.yaml` beside the configuration file. Reuse existing Wi-Fi entries if they match your network. Add any missing entries and replace the placeholders.

```yaml
wifi_ssid: "Your network name"
wifi_password: "Your network password"
xiao_api_key: "Your base64-encoded 32-byte key"
```

If the board already has an API encryption key, reuse it for `xiao_api_key`. If you need a new key, copy the one generated in your browser on [ESPHome's Native API page](https://esphome.io/components/api/) or run `openssl rand -base64 32` in a terminal. Paste the key between the quotes. It protects the Home Assistant connection and over-the-air updates. Keep `secrets.yaml` private.

**For multiple boards**, give each one a unique `esphome.name` and API key. All four presets use the same `!secret xiao_api_key` reference in `espectre-xiao.yaml`.

- In Device Builder, make a copy of `espectre-xiao.yaml` for each board and set its `esphome.name` and `friendly_name`. In the shared `secrets.yaml`, give each key a different name, such as `hall_api_key` or `office_api_key`. In each copy, change `!secret xiao_api_key` to match, for example `!secret hall_api_key`.
- On the command line, use a separate directory for each board. Put `espectre-xiao.yaml`, the board's `secrets.yaml`, and the optional preset together. If you use a preset, set `esphome.name` and `friendly_name` in the preset. Each directory can use `xiao_api_key` with its own value.

<a name="3-build-and-flash"></a>

### Install and connect

Attach the antenna if your board requires one. Connect the XIAO with a USB data cable.

- **Device Builder.** Save the configuration, select **Install**, and follow the USB prompts.
- **Docker.** Follow the [Linux instructions](#docker-on-linux) below.
- **Python.** Activate your virtual environment. From the directory containing the YAML files, run the commands below and select the XIAO's USB port when prompted. If you use a preset, substitute its filename in both commands.

```bash
esphome config espectre-xiao.yaml
esphome run espectre-xiao.yaml --no-logs
```

The board uses the Wi-Fi credentials you set before installation. If it stays offline, check the network and password, then reinstall over USB.

<a name="docker--home-assistant-add-on"></a>

### Docker on Linux

Run the [ESPHome container](https://esphome.io/install/docker/) from the directory containing `espectre-xiao.yaml` and `secrets.yaml`. If you use a preset, keep it in that directory and substitute its filename in both commands. Set `port` to the XIAO's serial device on the host, for example `/dev/ttyACM0` or `/dev/ttyUSB0`.

```bash
port=/dev/ttyACM0
docker run --rm -v "$PWD:/config" ghcr.io/esphome/esphome:2026.12 \
  config espectre-xiao.yaml
docker run --rm -it -v "$PWD:/config" --device="$port" \
  ghcr.io/esphome/esphome:2026.12 run espectre-xiao.yaml --device "$port" --no-logs
```

The first `docker run` command checks the configuration. The second gives the container access to the selected USB port and installs the firmware. The `2026.12` image tag follows patch releases in that series.

### Place and test the sensor

Start with the [placement tips](README.md#5-place-the-sensor) and restart the XIAO in its final position. Keep the room still while the default Lightweight detector calibrates. This usually takes about 10 seconds and can take up to 30 seconds if there is movement. **Motion** can be `unknown` during calibration. Wait for a valid reading before testing.

Check the readings in [Home Assistant](#home-assistant-integration) or [from a terminal](#check-motion-without-home-assistant). Walk across the room. **Movement Score** should rise and **Motion** should turn on. Stand still and check that motion clears.

### Check motion without Home Assistant

The board keeps sensing over Wi-Fi while Home Assistant is disconnected. If you installed the ESPHome command-line tool, run the following command from the directory containing the YAML and secrets. Walk across the room after calibration. Watch **Motion** and **Movement Score**. Press **Ctrl+C** to exit.

```bash
esphome logs espectre-xiao.yaml --device espectre-xiao.local --states
```

For a preset or a renamed device, use its YAML filename and the board's IP address. The API key in `secrets.yaml` secures this connection and firmware updates even when you do not use Home Assistant.

For Docker on Linux, replace `192.0.2.10` with the board's IP address and use the same filename you used for installation.

```bash
docker run --rm -it -v "$PWD:/config" ghcr.io/esphome/esphome:2026.12 \
  logs espectre-xiao.yaml --device 192.0.2.10 --states
```

<a name="connect-to-home-assistant"></a>

## Home Assistant Integration

1. In Home Assistant, open **Settings → Devices & services**.
2. Look for your XIAO under **Discovered**. Select **Add** or **Configure** on its ESPHome card. If the board does not appear, choose **Add integration → ESPHome** and enter its IP address and port `6053`.
3. When prompted, paste the board's API encryption key. Open the device and wait for **Calibrating** to turn off.

### Entities Created

| Entity | Type | What it does |
| --- | --- | --- |
| **Motion** | Binary sensor | Turns on when the XIAO detects movement. Use it to trigger automations. |
| **Movement Score** | Sensor | Shows the detector's score from 0 to 1. |
| **Threshold** | Number | Sets the score above which a reading counts toward motion. |
| **Calibrating** | Binary sensor | Stays on while the detector calibrates. |
| **Recalibrate** | Button | Starts a new calibration. |

If you upgraded an existing sensor, check the entity IDs in your automations and dashboards. The dashboard files in `examples/` use the older 2.x entities and score range.

To adjust sensitivity, lower **Threshold** for missed motion or raise it for false alarms. The range is 0–1. Manual changes last until the next calibration or restart. After rearranging furniture, press **Recalibrate** and keep the room still until **Calibrating** turns off.

### Automation Example

Turn on the hallway light when **Motion** turns on and switch it off after five continuous minutes without motion. Someone sitting still may stop triggering the sensor.

In Home Assistant, create a new empty automation and choose **Edit in YAML**. Paste this [automation](https://www.home-assistant.io/docs/automation/yaml/) into that editor. Replace `binary_sensor.espectre_xiao_motion` and `light.hallway` with the entity IDs of your sensor and light. Each appears twice. Save the automation.

```yaml
alias: Hallway light on motion
triggers:
  - trigger: state
    entity_id: binary_sensor.espectre_xiao_motion
    to: "on"
    id: motion
  - trigger: state
    entity_id: binary_sensor.espectre_xiao_motion
    to: "off"
    for: "00:05:00"
    id: clear
actions:
  - if:
      - condition: trigger
        id: motion
    then:
      - action: light.turn_on
        target:
          entity_id: light.hallway
    else:
      - action: light.turn_off
        target:
          entity_id: light.hallway
mode: restart
```

Walk past the sensor to check the light. The countdown starts when **Motion** changes to `off`, including after a reconnection. New motion or an unavailable reading interrupts it. Restarting Home Assistant or reloading automations cancels a pending countdown.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| USB port missing or installation fails | Use a data cable and close any serial monitor using the port. Hold **BOOT**, press and release **RESET**, then release **BOOT**. Select the port again and retry the USB installation. |
| XIAO stays offline | Check the 2.4 GHz network name and password in `secrets.yaml`. Verify that the network provides IPv4. After changing credentials, reinstall over USB. |
| Home Assistant does not discover the XIAO | Add the [ESPHome integration](https://www.home-assistant.io/integrations/esphome/) manually using the board's IP address and port `6053`. Use the API key for that board. |
| **Motion** stays `unknown` | Allow startup and calibration to finish. Check that the gateway answers pings and that the Wi-Fi connection is stable. The detector needs [usable CSI data](https://esphome.io/components/espectre/#binary-sensors). |
| Missed movement | Move the board closer to the path you want to monitor, restart it, and test again. If needed, lower **Threshold** in small steps. |
| False positives | Check for moving curtains, fans, or vibration of the board or cable. Test with the room still, then raise **Threshold** in small steps if needed. |
| Readings change after reconnecting to a mesh network | Check which access point the XIAO joined. If it changed, restart the board and let it calibrate. You can [select one access point by BSSID](https://esphome.io/components/wifi/) in the Wi-Fi network settings. The board will stay offline if that access point goes down. |

## Next Steps

- Try the [other automation ideas](README.md#practical-examples) after you have checked coverage in one room.
- To add another sensor, review [the settings for multiple boards](#configure-wi-fi-and-encryption).

---

<details>
<summary>Archived configuration and troubleshooting for ESPectre 2.2.0</summary>

These notes apply to the [original XIAO configurations](https://github.com/Seeed-Studio/OSHW-XIAO-Series/tree/eeb8716fd7043543cf57dede34efd88c846a9388/projects/reference-projects/XIAO_ESP32_CSI_Espectre/examples). See the [original README](https://github.com/Seeed-Studio/OSHW-XIAO-Series/blob/eeb8716fd7043543cf57dede34efd88c846a9388/projects/reference-projects/XIAO_ESP32_CSI_Espectre/README.md) and [setup guide](https://github.com/Seeed-Studio/OSHW-XIAO-Series/blob/eeb8716fd7043543cf57dede34efd88c846a9388/projects/reference-projects/XIAO_ESP32_CSI_Espectre/SETUP.md) for the complete 2.x walkthrough. The old examples reference a moving Git branch. For current installations, use the [Quick Start](#quick-start) and [ESPHome component reference](https://esphome.io/components/espectre/).

## Configuration Parameters

### ESPectre Component

All parameters can be adjusted in the YAML file under the `espectre:` section:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `traffic_generator_rate` | int | 100 | Packets/sec for CSI generation (0=disabled, use external traffic) |
| `traffic_generator_mode` | string | dns | Traffic generator mode: `dns` (UDP queries) or `ping` (ICMP) |
| `publish_interval` | int | auto | Packets between sensor updates (default: same as traffic_generator_rate, or 100 if traffic is 0) |
| `segmentation_threshold` | float | 1.0 | Motion sensitivity (lower=more sensitive) |
| `segmentation_window_size` | int | 50 | Moving variance window in packets |
| `selected_subcarriers` | list | auto | Fixed subcarriers (omit for auto-calibration) |
| `lowpass_enabled` | bool | false | Enable low-pass filter for noise reduction |
| `lowpass_cutoff` | float | 11.0 | Low-pass filter cutoff frequency in Hz (5-20) |
| `hampel_enabled` | bool | false | Enable Hampel outlier filter |
| `hampel_window` | int | 7 | Hampel filter window size |
| `hampel_threshold` | float | 4.0 | Hampel filter sensitivity (MAD multiplier) |
| `gain_lock` | string | auto | AGC/FFT gain lock: `auto`, `enabled`, `disabled` |

For detailed parameter tuning (ranges, recommended values, troubleshooting), see [TUNING.md](TUNING.md).

### Integrated Sensors (Created Automatically)

All sensors are created automatically when the `espectre` component is configured. You can optionally customize their names.

| Sensor Config | Type | Default Name | Description |
|---------------|------|--------------|-------------|
| `movement_sensor` | sensor | "Movement Score" | Current motion intensity value |
| `motion_sensor` | binary_sensor | "Motion Detected" | Motion state (on/off) |
| `threshold_number` | number | "Threshold" | Detection threshold (adjustable from HA) |
| `calibrate_switch` | switch | "Calibrate" | Trigger NBVI recalibration (ON during calibration) |

### Customizing Sensors

All sensor entities support standard ESPHome options:

| Option | Type | Description |
|--------|------|-------------|
| `name` | string | Custom entity name |
| `internal` | bool | If `true`, hide from Home Assistant (still processes data) |
| `icon` | string | Custom MDI icon (e.g., `mdi:motion-sensor`) |
| `disabled_by_default` | bool | Entity disabled until manually enabled in HA |

The `movement_sensor` also supports ESPHome [sensor filters](https://esphome.io/components/sensor/#sensor-filters) for data transformation.

Common filters:

| Filter | Example | Description |
|--------|---------|-------------|
| `multiply` | `multiply: 100` | Scale values (e.g., 0-1 → 0-100) |
| `round` | `round: 1` | Round to N decimal places |
| `clamp` | `min_value: 0, max_value: 100` | Limit value range |
| `offset` | `offset: -0.5` | Add/subtract constant |
| `sliding_window_moving_average` | `window_size: 5` | Smooth noisy readings |

See the [ESPHome sensor filters documentation](https://esphome.io/components/sensor/#sensor-filters) for the complete list.

**Example:**

```yaml
espectre:
  movement_sensor:
    name: "Living Room Movement"
    internal: true              # Hide from Home Assistant
    icon: "mdi:sine-wave"
    filters:
      - multiply: 100           # Scale 0-1 to 0-100
      - clamp:
          min_value: 0
          max_value: 100        # Cap at 100%
      - round: 1                # Round to 1 decimal
  motion_sensor:
    name: "Living Room Motion"
    icon: "mdi:motion-sensor"
  threshold_number:
    name: "Living Room Threshold"
```

> **Tip:** Use `internal: true` on `movement_sensor` to reduce data sent to Home Assistant while keeping `motion_sensor` for automations.

---

## Home Assistant Integration

ESPHome provides **automatic Home Assistant integration**. Once the device is flashed and connected to WiFi:

1. Home Assistant will automatically discover the device
2. Go to **Settings** → **Devices & Services** → **ESPHome**
3. Click **Configure** on the discovered device
4. All sensors will be automatically added


If you find that Home Assistant can detect the Espectre device but fails to add it successfully, simply try lowering the `traffic_generator_rate`.

> When collecting CSI data, the CPU operates under a high interrupt load (100 times per second or more). As a result, resource contention occurs between the CSI data collection process and the Home Assistant communication tasks, either at the hardware level or due to limited network bandwidth.


### Entities Created

Entity names are based on the device name in your YAML (default: `espectre`):

- **binary_sensor.espectre_motion_detected** - Motion state (on/off)
- **sensor.espectre_movement_score** - Movement intensity value
- **number.espectre_threshold** - Detection threshold (adjustable from Home Assistant)
- **switch.espectre_calibrate** - Trigger recalibration (ON during calibration)

> **Note:** If you change the device name, replace `espectre` with your device name in automations and dashboards.

### Automation Example

```yaml
automation:
  - alias: "Turn on light on motion"
    trigger:
      - platform: state
        entity_id: binary_sensor.espectre_motion_detected
        to: "on"
    action:
      - service: light.turn_on
        target:
          entity_id: light.living_room

  - alias: "Turn off light after no motion"
    trigger:
      - platform: state
        entity_id: binary_sensor.espectre_motion_detected
        to: "off"
        for:
          minutes: 5
    action:
      - service: light.turn_off
        target:
          entity_id: light.living_room
```

**Inactivity alert:**

```yaml
automation:
  - alias: "Inactivity Alert"
    trigger:
      - platform: state
        entity_id: binary_sensor.espectre_motion_detected
        to: "off"
        for:
          hours: 4
    condition:
      - condition: time
        after: "08:00:00"
        before: "22:00:00"
    action:
      - service: notify.mobile_app
        data:
          message: "No movement detected for 4 hours"
```

### Dashboard Examples

Two dashboard examples are available:

| Dashboard | Description |
|-----------|-------------|
| [home-assistant-dashboard.yaml](examples/home-assistant-dashboard.yaml) | Production dashboard with motion sensors |
| [home-assistant-dashboard-dev.yaml](examples/home-assistant-dashboard-dev.yaml) | Development dashboard with debug sensors (Free Heap, Loop Time, etc.) |

**How to use:**
1. Go to **Settings** → **Dashboards** → **Add Dashboard**
2. Open the new dashboard and click **Edit** (pencil icon)
3. Click the three dots menu → **Raw configuration editor**
4. Replace ALL content with the YAML from the file (delete the default content first)
5. Click **Save**

> **Note:** If you changed the device name from `espectre`, replace all occurrences of `espectre_` with your device name (e.g., `espectre_living_room_`).

> ⚠️ **Multiple devices?** If you uncommented `name_add_mac_suffix: true` in your YAML, entity names will include the MAC suffix (e.g., `sensor.espectre_a1b2c3_movement_score`). Update the dashboard entities accordingly.

**Production dashboard includes:**
- **Gauge**: Visual representation of movement score with color-coded severity
- **Motion tile**: Current motion state with last changed time
- **Threshold control**: Adjustable detection threshold
- **History graph**: 24-hour view of movement and threshold

**Development dashboard adds:**
- **Free Heap**: Available memory (monitor for leaks)
- **Max Free Block**: Largest contiguous memory block
- **Loop Time**: Main loop execution time

---

## Traffic Generator

The traffic generator creates network packets that trigger CSI callbacks from the WiFi driver. Default rate is **100 pps** (packets per second).

> ⚠️ **Important**: The traffic generator runs **continuously** while the device is powered on, not just during calibration. Each ESPectre device constantly sends packets to generate CSI data for motion detection. See [Network Impact](#network-impact) below to understand the bandwidth and airtime implications for your WiFi network.

```yaml
espectre:
  traffic_generator_rate: 100  # packets per second (0-1000)
  traffic_generator_mode: dns  # dns (default) or ping
```

### Traffic Generator Mode

Two modes are available:

| Mode | Protocol | Description |
|------|----------|-------------|
| `dns` | UDP | Sends DNS queries to gateway:53. Works with most routers. (default) |
| `ping` | ICMP | Sends ICMP echo requests to gateway. Alternative if DNS doesn't work. |

Both modes generate minimal network traffic (<20 bytes per packet). 

**Choosing a mode:**
- Start with `dns` (default) - works with most home routers
- Try `ping` if you get low packet rates - some routers don't respond to root domain DNS queries
- Note: some routers/firewalls may rate-limit or block ICMP ping responses

```yaml
espectre:
  traffic_generator_rate: 100
  traffic_generator_mode: ping  # Use ICMP ping instead of DNS
```

Both modes work reliably across different boards and antenna configurations.

For detailed rate recommendations and Nyquist-Shannon sampling theory, see [TUNING.md](TUNING.md#traffic-generator-rate-0-1000-pps).

### Network Impact

Each ESPectre device generates **continuous** WiFi traffic as long as it's powered on. This is required for motion detection to work. Here's the approximate impact per device:

| Rate | Packets/sec | Approximate Bandwidth |
|------|-------------|----------------------|
| 50 pps | 50 | ~4.5 KB/s |
| 100 pps (default) | 100 | ~9 KB/s |
| 200 pps | 200 | ~18 KB/s |

For single devices or small deployments (< 5 devices), the default 100 pps has negligible impact on most home networks (typically <1% of available bandwidth).

> ⚠️ **Planning a large deployment?** With many ESPectre devices, the cumulative traffic can consume noticeable WiFi airtime. For example, 10 devices at 100 pps each = 2000 packets/sec (1000 requests + 1000 responses), using approximately 10-15% of airtime. Consider using [External Traffic Mode](#external-traffic-mode) with UDP broadcast to reduce this to ~0.5% airtime.

### External Traffic Mode

You can disable the internal traffic generator and rely on external WiFi traffic:

```yaml
espectre:
  traffic_generator_rate: 0      # Disable internal generator
  publish_interval: 100          # Publish sensors every 100 packets
```

This is useful when:
- You have multiple ESPectre devices and want to reduce total network traffic
- You already have continuous WiFi traffic on your network
- You want centralized control over traffic generation

**Generating external traffic:**

When `traffic_generator_rate: 0`, ESPectre opens a UDP listener on **port 5555**. Send UDP packets to this port to generate CSI data.

Use the standalone Python script: [`espectre_traffic_generator.py`](examples/espectre_traffic_generator.py)

**Configuration:** Edit the script and set your device IP(s):

```python
TARGETS = ['192.168.1.255']  # Broadcast address (recommended for multiple devices)
# TARGETS = ['192.168.1.100', '192.168.1.101']  # Or list specific device IPs
PORT = 5555
RATE = 100  # packets per second (recommended: 100)
```

> ⚠️ **ESP32 (original) limitation:** The CSI driver on ESP32 has a known issue where it doesn't detect traffic that was already flowing when CSI was enabled. You must start the external traffic generator **after** the ESP32 connects to WiFi. Additionally, broadcast mode is not supported - use unicast (specific device IP) instead. ESP32-C3, ESP32-C5, ESP32-C6, and ESP32-S3 don't have these limitations. See [espressif/esp-csi#247](https://github.com/espressif/esp-csi/issues/247) for details.

**Usage:**

```bash
python3 espectre_traffic_generator.py run      # Foreground (Ctrl+C to stop)
python3 espectre_traffic_generator.py start    # Background daemon
python3 espectre_traffic_generator.py stop     # Stop daemon
python3 espectre_traffic_generator.py status   # Check if running
```

Run on any device on the network: Raspberry Pi, NAS, Home Assistant server, etc.

**Home Assistant integration:**

Copy the script to `/config/python_scripts/espectre_traffic_generator.py` and add to `configuration.yaml` (see [command_line integration docs](https://www.home-assistant.io/integrations/command_line/)):

```yaml
command_line:
  - switch:
      name: "ESPectre Traffic Generator"
      command_on: "python3 /config/python_scripts/espectre_traffic_generator.py start"
      command_off: "python3 /config/python_scripts/espectre_traffic_generator.py stop"
      command_state: "python3 /config/python_scripts/espectre_traffic_generator.py status"
      value_template: '{{ "Running" in value }}'
      unique_id: espectre_traffic_generator
```

This creates a `switch.espectre_traffic_generator` entity you can toggle from dashboards or use in automations.

<details>
<summary><b>Why UDP instead of ping?</b></summary>

You might wonder why we don't just use `ping -b` (broadcast ping) for external traffic. While ping works for CSI generation, UDP has significant advantages:

| Aspect | Ping broadcast | UDP broadcast |
|--------|----------------|---------------|
| Response traffic | Yes (ICMP Echo Reply from each device) | None |
| Network overhead | N+1 packets (1 request + N replies) | 1 packet |
| Root required | Yes (for broadcast and high-rate) | No |

For 10 devices at 100 pps, ping broadcast generates 1100 packets/sec (100 requests + 1000 replies), while UDP broadcast generates only 100 packets/sec total.

</details>

### Network Impact: Internal vs External Traffic

**Packet sizes by mode:**

| Mode | Payload | IP packet | On-wire (with MAC) |
|------|---------|-----------|-------------------|
| DNS (default) | 17 bytes | 45 bytes | ~75 bytes |
| Ping | 8 bytes | 28 bytes | ~58 bytes |
| External UDP | 3 bytes | 31 bytes | ~61 bytes |

*On-wire size includes WiFi MAC header (~30 bytes). Actual size varies with encryption and PHY rate.*

**Comparison for 10 devices at 100 pps:**

| Approach | Total packets/sec | Total airtime |
|----------|-------------------|---------------|
| Internal traffic generator (DNS) | 1000 + 1000 replies | ~14% |
| Internal traffic generator (Ping) | 1000 + 1000 replies | ~11% |
| **UDP broadcast (recommended)** | **100** | **~0.5%** |

UDP broadcast is the most efficient option for multi-device deployments: one packet reaches all devices, with no response traffic.

<details>
<summary><b>What is airtime?</b></summary>

Airtime is the percentage of time the WiFi channel is occupied by transmissions. Since WiFi is a shared medium, only one device can transmit at a time.

Each packet occupies the channel for:
- **Transmission time**: packet size / PHY rate (e.g., 60 bytes at 54 Mbps ≈ 9 µs)
- **Protocol overhead**: preamble, inter-frame spacing, ACK (~40 µs)

At 100 pps with ~50 µs per packet: **airtime = 0.5%**

High airtime (>30-50%) causes network congestion, increased latency, and packet loss. The UDP broadcast approach keeps airtime minimal even with many ESPectre devices.

</details>

---

## NBVI Auto-Calibration

> ⚠️ **CRITICAL**: The room must be **still** during the first 10 seconds after boot. Movement during calibration will result in poor detection accuracy!

ESPectre automatically calibrates in two phases:

1. **Gain Lock** (~3 seconds, 300 packets): Stabilizes AGC/FFT for consistent amplitudes
2. **NBVI Calibration** (~7 seconds, 700 packets): Selects optimal 12 subcarriers
3. Saves configuration (persists across reboots)

Room must be quiet during the entire ~10 second calibration.

**Sensor placement:** Position the sensor 2-8 meters from your access point for optimal performance. See [Sensor Placement](TUNING.md#sensor-placement) in the Tuning Guide for details.

**Gain lock modes:** The `gain_lock` parameter (`auto`/`enabled`/`disabled`) controls AGC stabilization. See [Gain Lock](TUNING.md#gain-lock) in the Tuning Guide.

**Runtime recalibration:** You can trigger recalibration from Home Assistant using the Calibrate switch (`switch.espectre_calibrate`). The switch is automatically disabled during calibration to prevent accidental interruption. For a complete reset, erase flash and re-flash.

---

## Custom Hardware Configuration

ESPectre now provides example configurations for all ESP32 variants with CSI support. If you need to customize further, use these guidelines:

### Automatic sdkconfig options

ESPectre automatically sets all required and recommended sdkconfig options. You don't need to manually configure anything in most cases.

The component automatically configures:

| Option | Value | Purpose |
|--------|-------|---------|
| `CONFIG_ESP_WIFI_CSI_ENABLED` | `y` | Enable CSI (mandatory) |
| `CONFIG_PM_ENABLE` | `n` | Disable power management |
| `CONFIG_ESP_WIFI_STA_DISCONNECTED_PM_ENABLE` | `n` | Disable disconnected PM |
| `CONFIG_ESP_WIFI_AMPDU_TX_ENABLED` | `n` | More CSI callbacks |
| `CONFIG_ESP_WIFI_AMPDU_RX_ENABLED` | `n` | More CSI callbacks |
| `CONFIG_ESP_WIFI_DYNAMIC_RX_BUFFER_NUM` | `128` | Larger RX buffer |
| `CONFIG_FREERTOS_HZ` | `1000` | 1ms tick for precise timing |

### Platform-specific options (optional)

You only need to add sdkconfig options for platform-specific features:

```yaml
esp32:
  variant: ESP32C6  # or ESP32S3, etc.
  framework:
    type: esp-idf
    version: 5.5.1
    sdkconfig_options:
      # WiFi 6 (optional - C5, C6 only)
      CONFIG_ESP_WIFI_11AX_SUPPORT: y
      
      # CPU frequency (platform-dependent)
      CONFIG_ESP_DEFAULT_CPU_FREQ_MHZ: "160"  # 160 for C6, 240 for S3
      
      # PSRAM (if available on your board)
      # CONFIG_ESP32S3_SPIRAM_SUPPORT: y
```

**Reference:** For advanced sdkconfig tuning see official Espressif documentation: [ESP32 WiFi](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/wifi.html#how-to-configure-parameters).

---

## Flash Size and Partitions

### ESPectre Flash Footprint

ESPectre itself is very lightweight. The actual code overhead is minimal:

| Configuration | Flash | RAM | Notes |
|---------------|-------|-----|-------|
| ESPHome base + provisioning | 1,464 KB | 49.9 KB | BLE, captive portal, improv |
| ESPectre production | 1,535 KB | 50.0 KB | Full featured |
| **ESPectre overhead** | **~70 KB** | **88 bytes** | Just the CSI code |

The ESPectre component adds only **~70KB of Flash** and less than **100 bytes of RAM**. The majority of flash usage comes from standard ESPHome components (WiFi, API, OTA, provisioning).

### Custom Partition Table

ESPectre includes a custom partition table (`partitions.csv`) that is automatically applied during compilation. This partition table:

- Supports **OTA updates** (dual app partitions)
- Includes **SPIFFS** for calibration buffer (192KB, used during boot only)
- App partition size: **~1.87MB** per slot

```
# ESPectre Partition Table (4MB flash)
# Name,   Type, SubType, Offset,   Size
nvs,      data, nvs,     0x9000,   0x5000
otadata,  data, ota,     0xe000,   0x2000
app0,     app,  ota_0,   0x10000,  0x1E0000   # ~1.87MB
app1,     app,  ota_1,   0x1F0000, 0x1E0000   # ~1.87MB
spiffs,   data, spiffs,  0x3D0000, 0x30000    # 192KB
```

### Combining with Other Components

If you want to add ESPectre to an existing ESPHome configuration with other heavy components, be aware that ESPectre's partition table may override your existing partitions.

**To use your own partition table**, you can override it in your YAML using an **absolute path**:

```yaml
esphome:
  name: my-device
  platformio_options:
    board_build.partitions: /path/to/partitions_custom.csv
```

Then create the `partitions_custom.csv` file at that location.

**Example for 4MB flash** (no OTA, ~3.7MB for app):

```
# Name,   Type, SubType, Offset,  Size
nvs,      data, nvs,     0x9000,  0x5000,
phy_init, data, phy,     0xe000,  0x1000,
app0,     app,  factory, 0x10000, 0x3C0000,
spiffs,   data, spiffs,  0x3D0000,0x30000,
```

**Example for 8MB flash** (no OTA, ~7.7MB for app):

```
# Name,   Type, SubType, Offset,   Size
nvs,      data, nvs,     0x9000,   0x5000,
phy_init, data, phy,     0xe000,   0x1000,
app0,     app,  factory, 0x10000,  0x7C0000,
spiffs,   data, spiffs,  0x7D0000, 0x30000,
```

**Notes**:
- SPIFFS is required. ESPectre uses it as a temporary buffer during calibration. Removing SPIFFS will cause the component to fail during initialization.
- If you remove OTA partitions, you must also remove the `ota:` section from your YAML (OTA updates won't work without the partitions).

---

## Troubleshooting

### No motion detection

1. **Verify traffic generator is enabled** (`traffic_generator_rate > 0`)
2. Check WiFi is connected (look for IP address in logs)
3. Wait for NBVI calibration to complete (~10 seconds after boot)
4. Adjust `segmentation_threshold` (try 0.5-2.0 for more sensitivity)

### False positives

1. Increase `segmentation_threshold` (try 2.0-5.0)
2. Check for interference sources (fans, AC, moving curtains)
3. Increase `segmentation_window_size` for more stable detection

### Calibration fails

1. Ensure room is quiet during calibration (first 5-10 seconds after boot)
2. Check traffic generator is running
3. Verify WiFi connection is stable

**Note:** If NBVI subcarrier selection fails, the system automatically falls back to default subcarriers [11-22] while still applying baseline normalization. Motion detection will work but may be less optimal. Look for the log message `⚠ Fallback calibration: default subcarriers with normalization`.

### SPIFFS partition not found

If you see `SPIFFS partition could not be found` in logs, ESPectre's partition table was not applied correctly. This commonly happens when:

- Combining ESPectre with other components like `bluetooth_proxy` or `esp32_ble_tracker`
- Using a custom YAML instead of the provided examples
- Another component is overriding the partition table

**Solution:**

1. First, try a full flash erase and reflash:
   ```bash
   # Erase flash completely (replace /dev/ttyUSB0 with your port)
   esptool.py --port /dev/ttyUSB0 erase_flash
   # Then reflash
   esphome run your-config.yaml
   ```
   Or use the ESPHome dashboard: click the three dots menu → "Install" → "Erase device before installing".

2. If the problem persists, create a custom partition table that includes SPIFFS. See the "Combining with Other Components" section above for examples.

### Unstable detection with mesh networks

If you have a mesh WiFi network, the sensor may roam between access points causing CSI inconsistencies. Lock it to a specific AP using the BSSID.

**For development files** (`espectre-*-dev.yaml`):
1. Add `wifi_bssid` to your `secrets.yaml`:
   ```yaml
   wifi_bssid: "AA:BB:CC:DD:EE:FF"
   ```
2. Uncomment the `bssid` line in your config file:
   ```yaml
   wifi:
     networks:
       - ssid: !secret wifi_ssid
         password: !secret wifi_password
         bssid: !secret wifi_bssid
   ```

**For production files** (`espectre-*.yaml` with provisioning):
Add the BSSID directly after configuring WiFi, or use the ESPHome dashboard to edit the configuration.

To find your AP's BSSID:
- Check your router's admin page
- Use a WiFi analyzer app on your phone
- Look in ESPectre logs after connection (shows connected BSSID)


### Flash failed

1. Hold BOOT button on ESP32
2. Press RESET button
3. Release BOOT button
4. Run flash command again

### View logs

```bash
# Via USB
esphome logs <your-config>.yaml

# Via network (after first flash)
esphome logs <your-config>.yaml --device espectre.local
```

---

</details>

## License

GPLv3 - See [LICENSE](LICENSE) for details.
