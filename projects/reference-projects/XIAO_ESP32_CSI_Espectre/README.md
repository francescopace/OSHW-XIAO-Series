# 🛜 ESPectre for XIAO ESP32 Series👻

<p align="center">
    <img width="200" height= auto alt="image" src="https://github.com/user-attachments/assets/01f773b2-9588-4506-bf08-0d8307cc4b38" />

</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hardware-XIAO ESP32 Series -red" alt="XIAO ESP32 Series">
  <img src="https://img.shields.io/badge/Automation Center-Home Assistant-41BDF5" alt="Home Assistant"> 
  <img src="https://img.shields.io/badge/Communication Signal-WiFi-green" alt="WiFi">
  <img src="https://img.shields.io/badge/Component-ESPHome-orange" alt="esphome">
</p>

**Turn a [XIAO ESP32 board](https://www.seeedstudio.com/ESP32-Series-c-2580.html) into a motion sensor with ESPectre and ESPHome.** When someone moves in a room, the Wi-Fi signals traveling between the router and the XIAO change. It's like when you move your hand in front of a flashlight and see the shadow change. ESPectre measures these changes using Channel State Information (CSI) from the board's Wi-Fi connection.

**[Set up ESPectre 3.x on a XIAO](SETUP.md#quick-start)** using the [included YAML](examples/espectre-xiao.yaml). ESPHome's built-in ESPectre component fetches the matching SDK from the Espressif Component Registry during the first build.

> **Notice**
>
>This project is a fork of [francescopace/espectre](https://github.com/francescopace/espectre), with minor adjustments for compatibility with the XIAO ESP32 Series.
>
>This guide demonstrates a simplified use case; for full functionality and advanced features, please refer to the original project.
>
>We sincerely thank the original author and contributors of **espectre** for their open-source work, which forms the foundation of this project.


---

## Table of Contents

- [Features](#features)
- [What You Need](#what-you-need)
- [Quick Start](#quick-start)
- [System Architecture](#system-architecture)
- [What You Can Do With It](#what-you-can-do-with-it)
- [Security and Privacy](#security-and-privacy)
- [Technical Deep Dive](#technical-deep-dive)
- [Documentation](#documentation)


---

<a name="feature"></a>

## Features

- **Wi-Fi motion detection.** Use the XIAO and your existing router. You don't need a camera, microphone, or wearable device.
- **Local processing.** The XIAO detects motion even when Home Assistant is offline. You can watch the readings in a terminal.
- **Home Assistant integration.** Trigger automations, adjust sensitivity, and recalibrate the sensor without reinstalling the firmware.

---

## What You Need

### Hardware

- A XIAO ESP32-C3, C5, C6, or S3 and a USB-C data cable. If your board requires an external antenna, attach it before powering the board.
- A 2.4 GHz Wi-Fi network with IPv4. For this example, the Wi-Fi gateway needs to respond to pings.

| Board | Value for `xiao_board` | CPU (max.) | Wi-Fi | Onboard PSRAM |
| --- | --- | --- | --- | --- |
| [XIAO ESP32-C6](https://wiki.seeedstudio.com/xiao_esp32c6_getting_started/) | `seeed_xiao_esp32c6` | RISC-V, 160 MHz | Wi-Fi 6 | None |
| [XIAO ESP32-S3](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/) | `seeed_xiao_esp32s3` | Xtensa LX7, 240 MHz | Wi-Fi 4 | 8 MB |
| [XIAO ESP32-C3](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/) | `seeed_xiao_esp32c3` | RISC-V, 160 MHz | Wi-Fi 4 | None |
| [XIAO ESP32-C5](https://wiki.seeedstudio.com/xiao_esp32c5_getting_started/) | `seeed_xiao_esp32c5` | RISC-V, 240 MHz | Wi-Fi 6 | 8 MB |

The C5 also supports 5 GHz. For this walkthrough, use a 2.4 GHz network with any of the four boards. The example runs without PSRAM.

<a name="software-all-free"></a>

### Software

- [ESPHome 2026.12.0 or later](https://esphome.io/install/). Choose Device Builder for a graphical interface or the command-line tool to work in a terminal.
- Home Assistant on the same local network if you want to set up automations.

---

## Quick Start

**Upgrading an existing sensor?** [Back up your YAML and secrets](SETUP.md#upgrade-an-existing-sensor) first. If you use Home Assistant, update it to 2026.9.0 or later before installing the firmware.

### 1. Install ESPHome

Follow the [installation instructions](SETUP.md#install-esphome) for Device Builder, Python, or Docker.

### 2. Download a configuration file

Download [espectre-xiao.yaml](examples/espectre-xiao.yaml) and set `xiao_board` under `substitutions` to the value in the [hardware table](#hardware). The default is the C6. If you cloned this repository, you can also use a [local preset](SETUP.md#choose-your-xiao) to keep the original device name.

<a name="4-configure-wifi"></a>

### 3. Configure Wi-Fi and encryption

Set `wifi_ssid`, `wifi_password`, and `xiao_api_key` in ESPHome's private [secrets file](SETUP.md#configure-wi-fi-and-encryption) before installing the firmware. Reuse the board's existing API key if it has one.

<a name="3-build-and-flash"></a>

### 4. Build and flash

Connect the board over USB. Choose **Install** in Device Builder or follow the [command-line instructions](SETUP.md#install-and-connect). The XIAO connects to Wi-Fi using the credentials you supplied.

### 5. Place the Sensor

Start about 3–8 m from the access point. The best position depends on the layout of the room and where you want to detect movement.

> **Placement tips**
>
> - Try a desk or shelf about 1–1.5 m above the floor, near the path people walk. The XIAO can also pick up signals reflected by walls and furniture.
> - Secure the board and cable. Keep the antenna clear of metal cabinets, refrigerators, and other large obstacles.
> - Avoid enclosed spaces and corners far from the walking path. A nearby fan or a moving curtain can trigger the sensor.

Restart the board in its final position. Keep the room still while the default Lightweight detector calibrates. This usually takes about 10 seconds and can take up to 30 seconds if there is movement.

### 6. Home Assistant Integration

In **Settings → Devices & services**, [add the discovered ESPHome device](SETUP.md#home-assistant-integration) and enter its API key. You can also [read the states from a terminal](SETUP.md#check-motion-without-home-assistant) without Home Assistant. Wait for **Calibrating** to turn off before testing.

<a name="7-configuration-parameters"></a>

### 7. Test motion detection

Walk through the area you want to monitor. **Movement Score** should rise and **Motion** should turn on. Stand still and check that motion clears. If the sensor misses movement or triggers in an adjacent room, [check placement and sensitivity](SETUP.md#troubleshooting).

---

## System Architecture

### Processing Pipeline

While connected to Wi-Fi, the XIAO pings the gateway. The replies let it measure how the signal changes as people move around the room.

```text
┌─────────────────┐
│    CSI Data     │  The XIAO measures the Wi-Fi channel.
└────────┬────────┘
         ▼
┌─────────────────┐
│   Lightweight   │  Calibration sets a threshold for the room.
│    detector     │  The detector calculates a movement score.
└────────┬────────┘
         ▼
┌─────────────────┐
│     Motion      │  Consecutive readings above or below the
│                 │  threshold turn the motion sensor on or off.
└────────┬────────┘
         ▼
┌─────────────────┐
│   ESPHome API   │  Read the results in Home Assistant or
│                 │  from the command line.
└─────────────────┘
```

### Single or Multiple Sensors

```
┌─────────┐  ┌─────────┐  ┌─────────┐
│ ESP32   │  │ ESP32   │  │ ESP32   │
│ Room 1  │  │ Room 2  │  │ Room 3  │
└────┬────┘  └────┬────┘  └────┬────┘
     │            │            │
     └────────────┴────────────┘
                  │
                  │ ESPHome Native API
                  ▼
         ┌────────────────────┐
         │   Home Assistant   │
         │   (Auto-discovery) │
         └────────────────────┘
```

Give each device [a unique name and API key](SETUP.md#configure-wi-fi-and-encryption). Start with one board and check coverage in the intended room before adding more.

<a name="automatic-subcarrier-selection"></a>

### Automatic Calibration

A Wi-Fi channel contains many narrow frequency bands called subcarriers. The Lightweight detector samples a fixed set of subcarriers. During calibration, it measures how much the signal varies in a still room and uses that baseline to set the motion threshold.

---

## What You Can Do With It

### Practical Examples

- **[Hallway lighting](SETUP.md#automation-example).** Turn on a light when **Motion** turns on. Switch it off after five minutes without movement.
- **Activity notifications.** Have Home Assistant send a notification when the sensor detects movement in your workshop while you're away.
- **Room activity.** Compare motion events from several rooms in the Home Assistant history view.

A person sitting still may stop triggering the sensor. Use motion events to start an automation and allow for pauses before switching anything off.

---

## Security and Privacy

<details>
<summary>Privacy, Security & Ethical Considerations (click to expand)</summary>

### Nature of Collected Data

The system collects **anonymous data** related to the physical characteristics of the Wi-Fi radio channel:
- Amplitudes and phases of OFDM subcarriers
- Statistical signal variances
- **NOT collected**: personal identities, communication contents, images, audio

CSI data represents only the properties of the transmission medium and does not contain direct identifying information.

### Privacy Advantages

- **No cameras**: Respect for visual privacy
- **No microphones**: No audio recording
- **No wearables**: Doesn't require wearable devices
- **Aggregated data**: Only statistical metrics, not raw identifying data

### ⚠️ Disclaimer and Ethical Considerations

**WARNING**: Despite the intrinsic anonymity of CSI data, this system can be used for:

- **Non-consensual monitoring**: Detecting presence/movement of people without their explicit consent
- **Behavioral profiling**: With advanced AI models, inferring daily life patterns
- **Domestic privacy violation**: Tracking activities inside private homes

### Usage Responsibility

**The user is solely responsible for using this system and must:**

1. **Obtain explicit consent** from all monitored persons
2. **Respect local regulations** (GDPR in EU, local privacy laws)
3. **Clearly inform** about the presence of the sensing system
4. **Limit use** to legitimate purposes (home security, personal home automation)
5. **Protect data** with encryption and controlled access
6. **DO NOT use** for illegal surveillance, stalking, or violation of others' privacy

</details>

---

## Technical Deep Dive

The [ESPHome component reference](https://esphome.io/components/espectre/) explains motion detection, configuration options, and entities. The XIAO example is adapted from [ESPectre](https://espectre.dev/) by Francesco Pace.

---

## Documentation

| Document | Version | Description |
|----------|---------|-------------|
| [Intro](README.md) | 3.x | Project overview, hardware comparison, and quick start |
| [Setup Guide](SETUP.md) | 3.x | Installation, migration, Home Assistant automation, and troubleshooting |
| [ESPHome component](https://esphome.io/components/espectre/) | 3.x | Current configuration options and entities |
| [Algorithm Notes](ALGORITHMS.md) | 2.x archive | Original signal processing and calibration |
| [Tuning Guide](TUNING.md) | 2.x archive | Parameters for the earlier detector |
| [Performance](PERFORMANCE.md) | 2.x archive | Benchmarks, confusion matrix, and F1 score for the earlier detector |
| [The Game](docs/game/README.md) | 2.x archive | Browser game and USB streaming example |
