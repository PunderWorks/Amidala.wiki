# Getting Started

This page walks you through setting up Amidala for the first time — from hardware choices through your first Wi-Fi connection.

---

## 1. Choose Your Hardware

### Audio

| Option | Description |
|--------|-------------|
| **HCR** (default) | Human Cyborg Relations vocalizer board. Three independent channels (Voice, Ambient, Background) with emotion, emote, and Muse ambient playback modes. Recommended for most builds. |
| **VMusic2** | USB-based audio. Sound banks are organised as folders on a USB drive. |

Set `audio=hcr` or `audio=vmusic` in your `config.txt`.

### Dome Drive

| Option | Description |
|--------|-------------|
| **RoboClaw + Encoder** | Closed-loop control. Requires a Pololu encoder motor, RoboClaw motor controller, and a hall-effect sensor. Supports automatic homing, calibration, random wander, and absolute positioning. Recommended for precision builds. See [Dome Drive — RoboClaw](Dome-Drive-RoboClaw). |
| **Basic PWM / Syren 10** | Simple open-loop speed controller. No position feedback. See [Dome Drive — PWM](Dome-Drive-PWM). |
| **Roam-a-dome** | RDH serial position sensor. See [Dome Drive — Roam-a-dome](Dome-Drive-Roam-A-Dome). |

### Foot Drive

| Option | Description |
|--------|-------------|
| **PWM** (default) | Standard PWM motor controller (e.g. Dimension Engineering Sabertooth in RC mode). |
| **Sabertooth Serial** | Packet-serial mode for a Sabertooth controller. |
| **RoboteQ PWM** | RoboteQ controller driven by PWM signals. |
| **RoboteQ Serial** | RoboteQ controller driven via serial. |
| **RoboteQ PWM+Serial** | Hybrid mode. |

Set via `DRIVE_SYSTEM` in `drive_config.h` (compile-time choice).

### Controller

| Option | Description |
|--------|-------------|
| **XBee Pocket Controllers** | Two XBee 3 Pocket (Stealth) controllers — one for drive, one for dome. Recommended. See [XBee Setup](XBee-Setup). |
| **Bluetooth Gamepad** | Standard Bluetooth HID gamepad. Pair via the Connectivity page in the web UI. |
| **RC (PPM)** | Analog RC receiver connected to the PPM input. |

---

## 2. Initial Config File

Configuration lives in a file called `config.txt` on the micro SD card. Create the file and add the settings you need. Start minimal — most defaults are sensible.

**Migrating from a Stealth RC or OG Amidala config?** Use the **[Config Converter wizard](https://thepunderwoman.github.io/Amidala/config-converter/)** — it handles renamed keys, splits joystick calibration values, and walks you through naming any serial strings. Download the converted file and drop it on your SD card.

A fully annotated reference config is available at [`example_config.txt`](../example_config.txt) in the repo.

---

## 3. Flash the Firmware

The first flash must be done via USB — it's what programs the partition table. After that, firmware updates can be done wirelessly via the [Firmware Update](Firmware-Update) page. There are two ways to do this first flash:

### Option A: Firmware Installer wizard (recommended for most users)

The **[Amidala Firmware Installer](https://thepunderwoman.github.io/Amidala/firmware-installer/)** builds and flashes the latest release straight from your browser over USB — no toolchain to install. Requires a Chromium-based browser (Chrome, Edge, Opera) since it uses Web Serial.

1. Connect the Amidala PCB to your computer via USB.
2. Open the [Firmware Installer](https://thepunderwoman.github.io/Amidala/firmware-installer/) and follow the on-screen steps.

> **Note:** This flashes a fresh factory image and erases any saved settings (Wi-Fi, config, calibration) on the board — expected for first-time setup, but keep it in mind if you ever reuse it to reset a board later.

### Option B: PlatformIO (for local development/customization)

You'll need [PlatformIO](https://platformio.org/) installed (CLI or the VS Code extension).

1. Clone or download the [Amidala Firmware repository](https://github.com/thePunderWoman/Amidala).
2. Connect the Amidala PCB to your computer via USB.
3. Run:

```bash
pio run --target upload
```

---

## 4. Connect to Wi-Fi

After booting for the first time, Amidala creates a Wi-Fi access point:

- **SSID:** `Amidala` (configurable)
- **Password:** `Astromech` (configurable — set `wifipassword=` in `config.txt` ahead of time, or change it later on the Connectivity page)

Connect your phone or laptop to that network and open **http://amidala.local** in a browser. If mDNS doesn't resolve, try **http://192.168.4.1**.

From there you can configure everything through the web UI. See [Web Configuration](Web-Configuration) for a page-by-page guide.
