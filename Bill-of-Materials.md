# Bill of Materials

Parts needed to populate a fabricated **AmidalaShield** PCB and get it ready to plug in and flash. This covers the connectors you solder to the board plus the pluggable modules (ESP32-S3 devkit, XBee3 radios, antennas) — not PCB fabrication itself. If you're ordering bare boards or assembly from a fab, see the [PCB repo](https://github.com/thePunderWoman/Amidala/tree/main/PCB) for gerbers.

---

## Through-Hole Headers

Breakaway headers, 2.54mm pitch. These are normally sold as long breakaway strips (e.g. 1×40) that you snap to length, so one or two strips covers the whole board.

| Qty | Pins | Used for |
|-----|------|----------|
| 12 | 3-pin | Servo outputs, digital I/O, etc. |
| 4 | 4-pin | Serial headers, Aux I2C |
| 1 | 6-pin | SPI Header |

---

## Pin Sockets — ESP32-S3 DevKit

**2 × 22-pin, 2.54mm pitch** female headers — the DevKit plugs into these.

Example: [Female PCB Header, 22-way, 2.54mm pitch (40-pack)](https://www.amazon.com/dp/B0CTKF8V53) — only 2 needed per board; the pack is sized for spares/multiple builds.

---

## Pin Sockets — XBee

**2 × 2mm pitch, 10-pin XBee socket** — one pair per XBee3 module (2 modules per board: drive + dome).

[2mm 10-pin XBee Socket — SparkFun PRT-08272](https://www.sparkfun.com/2mm-10pin-xbee-socket.html) — $1.25 ea

---

## Power Header

**1 × 2-pin, 5mm pitch terminal block connector, 300V/10A**

Example: [2-Pin 5mm Terminal Block Connector, 300V 10A (50-pack)](https://www.amazon.com/dp/B07CZYGQQ3)

---

## Jumper Cap

**1 × 2.54mm jumper cap/shunt** — sets the 3.3V/5V select header.

Example: [2.54mm Jumper Caps (100-pack)](https://www.amazon.com/dp/B0BRK36G33)

---

## Pluggable Modules

These aren't soldered — they plug into the sockets above.

### ESP32-S3 DevKit

| Variant | Notes | Source |
|---|---|---|
| **N16R8** (recommended) | 16MB flash / 8MB PSRAM | [ESP32-S3 DevKitC, N16R8, external antenna, USB-C (3-pack)](https://www.amazon.com/dp/B0G8HJPF69) |
| N8R2 (backup) | 8MB flash / 2MB PSRAM — lower cost, less headroom. Same DevKitC-1 form factor/pinout. | Search for an **ESP32-S3-DevKitC-1-N8R2** listing |

Must be the DevKitC-1 form factor (2×22-pin 2.54mm headers) to fit the board's sockets. See [platformio.ini](https://github.com/thePunderWoman/Amidala/blob/main/platformio.ini) — flash/PSRAM size is baked in at build time, so pick the matching PlatformIO environment (`esp32s3-n16r8` or `esp32s3-n8r2`) for whichever variant you buy.

### XBee3 Modules (× 2 — drive controller + dome controller)

[Digi XB3-24AUT](https://www.digikey.com/en/products/detail/digi/XB3-24AUT/13627551) — XBee3, 802.15.4 firmware, U.FL antenna connector. ~$38 ea.

This is the firmware-required variant — see [XBee Setup](XBee-Setup): Amidala needs XBee 3 modules with SPI support, and 802.15.4 firmware specifically (not Zigbee/DigiMesh).

### U.FL Antennas (× 2 — one per XBee module)

[PCB Antenna, U.FL, 2.4GHz — SparkFun WRL-18086](https://www.sparkfun.com/pcb-antenna-u-fl-2-4ghz.html) — $1.95 ea. Small adhesive-backed PCB antenna on a 100mm U.FL pigtail — compact enough to stick inside a dome or body shell.

> Make sure whatever U.FL antenna you buy uses the **standard-size U.FL/MHF1 connector** — the same family used by most RF modules (ESP-01, LoRa, etc.). Some newer antenna cables marketed for M.2 Wi-Fi cards use a smaller **4th-generation MHF4/IPEX4** connector, which looks similar but will not physically mate with the XBee3's U.FL connector.

---

## Related

- [XBee Setup](XBee-Setup) — programming the XBee3 modules once you have them
- [Getting Started](Getting-Started) — flashing firmware and first boot
- [PCB repo](https://github.com/thePunderWoman/Amidala/tree/main/PCB) — schematics, gerbers, and the GPIO table
