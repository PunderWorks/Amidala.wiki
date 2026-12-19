# Getting Started

Four steps from bare board to driving your droid.

## 1. Choose Your Hardware

### Board Variant

| Board | Best For | Key Differences |
| --- | --- | --- |
| **Amidala V2** | Full builds | Native PCM5102A audio + 3.5 mm jack, I²C header, SPI header, `GP 1–3` / PPM headers |
| **Amidala V2 Lite** | Compact / HCR builds | 13 mm narrower; drops native audio, I²C, SPI, and `GP 1–3` (assign PPM to a Servo header) |

See [Bill of Materials](Bill-of-Materials) for the full comparison and parts list.

### Compile-Time Motor Options

Selected when flashing (everything else is configured in the web UI):

| Foot Drive (`DRIVE_SYSTEM`) | Dome Drive (`DOME_DRIVE`) |
| --- | --- |
| `roboteq_pwm` *(default)* | `roboclaw` *(default — closed-loop + homing)* |
| `pwm` (RC ESC, controller mixes) | `pwm` (open-loop / Syren 10) |
| `saber` (Sabertooth packet serial) | `saber` (Sabertooth / Syren packet serial) |
| `roboteq_serial` | — |
| `roboteq_pwm_serial` (hybrid) | — |

### Runtime Options (Web UI)

- **Audio:** HCR vocalizer (V2 & V2 Lite) or Amidala native SD player (V2 only).
- **Controllers:** Snips, XBee Pocket / Stealth, Bluetooth HID gamepad, or RC (PPM).

## 2. Flash Firmware (First Flash via USB-C)

USB-C is only needed once to write the bootloader and partition table. Later updates run over Wi-Fi on [Firmware Update](Firmware-Update).

### Option A: Browser Firmware Installer *(recommended)*

Requires Chrome, Edge, or Opera.

1. Open **[Amidala Firmware Installer](https://punderworks.github.io/Amidala/firmware-installer/)**.
2. Pick **Board** (`V2` or `V2 Lite`), **Drive system**, and **Dome drive**.
3. Plug in USB-C. Hold **BOOT**, tap **RESET**, release **BOOT**.
4. Click **Connect**, pick the serial port, then **Flash Firmware**.

> Writes the full `*-factory.bin` image and erases saved settings. V2 and V2 Lite images are not interchangeable.

### Option B: PlatformIO

```bash
pio run -e esp32s3-v2 -t upload      # Amidala V2
pio run -e esp32s3-v2lite -t upload  # Amidala V2 Lite
```

## 3. Connect to the Web UI

1. Power on Amidala (`5 V` on the WAGO terminal, or USB-C for setup).
2. Join Wi-Fi network **`Amidala`** (default password **`Astromech`**).
3. Open **http://amidala.local** (or **http://192.168.4.1**).

## 4. First-Boot Checklist

- **Migrating an old config?** Convert it with the [Config Converter](https://punderworks.github.io/Amidala/config-converter/), then upload on [Backup & Restore](Backup-and-Restore).
- **XBee:** Open [Connectivity](Connectivity) → set as Coordinator + PAN ID, then pair remotes ([XBee Setup](XBee-Setup)).
- **Serial & I²C:** Assign motor/DPS/Maestro ports and I²C on [Serial & I²C](Serial-and-I2C).
- **Audio & Controllers:** Pick audio backend on [Audio](Audio-Settings) and map controls on [Controllers](Controller-Setup).
- **RoboClaw Dome:** Home and run **Calibrate Home** on [Drive Systems](Drive-Systems) → Dome.
- **Daughter boards / Power:** Discover CAPI boards on [Network & CAN](Network-and-CAN) and check batteries on [Power](Power).
