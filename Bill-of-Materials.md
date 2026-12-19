# Bill of Materials (V2 & V2 Lite)

PCBWay assembles all SMD parts (ESP32-S3-WROOM-1-N16R8, USB-C, microSD slot, buttons, LED, TCAN334G, and on V2 the PCM5102A DAC + 3.5 mm jack). You only solder the through-hole connectors and plug in the XBee 3 and microSD card.

Gerbers, stackup files, and 3D-printable solder jigs/standoffs live in [`PCB/`](https://github.com/PunderWorks/Amidala/tree/main/PCB).

## V2 vs V2 Lite Comparison

| Feature | Amidala V2 (`esp32s3-v2`) | Amidala V2 Lite (`esp32s3-v2lite`) |
| --- | --- | --- |
| **Size / Layers** | 99.8 × 80 mm, 4-layer ENIG, 4× M3 | 87 × 80 mm (13 mm narrower), 4-layer ENIG, 4× M3 |
| **MCU / Memory** | ESP32-S3-WROOM-1-N16R8 (16 MB flash, 8 MB PSRAM) | Same |
| **USB** | USB-C native USB (`GPIO19/20`), ESD protected, powers 3.3 V logic only | Same (moved to left edge) |
| **Power Input** | 5 V ±5% (`4.75–5.25 V`) on WAGO lever block; reverse-polarity & TVS protected | Same (WAGO faces down) |
| **CAN Bus** | TCAN334G (`1 Mbit/s`), 2× JST-XH 3-pin daisy-chain, `TERM` jumper | Same |
| **Native Audio** | TI PCM5102A I²S DAC + quiet 3.3 V LDO + 3.5 mm stereo line-out jack | **Not fitted** (HCR audio only) |
| **microSD Slot** | Hirose push-push (`20 MHz` SPI for WAV streaming) | Same (`4 MHz` SPI) |
| **XBee 3 (SPI)** | Socketed TH XBee 3 (`CS=21`, `ATTN=47`, always awake) | Same |
| **Serial (UARTs)** | 3× JST-XH 4-pin (`Serial 1`, `Serial 2`, `Serial 3`/main), 5 V-safe RX | Same |
| **I²C Header** | JST-XH 4-pin Qwiic-order (`3.3 V`, 4.7 kΩ pull-ups) | **Not fitted** |
| **SPI Header** | 1×6 2.54 mm female socket (`3.3 V`) | **Not fitted** |
| **GP 1–3 / PPM** | 3×3 2.54 mm header (all ADC1) + `GP3_VIO` (`3.3 V`/`5 V`) jumper | **Not fitted** (assign PPM to a Servo header) |
| **Servo / PWM** | 4× dual-footprint (`JST-XH 3-pin` + `1×3 2.54 mm`), `1 A` shared `+5 V` | Same |
| **Hall Header** | JST-XH 3-pin (`+5 V`, RC-filtered, pull-up) | Same |
| **Controls / LED** | SMD `RESET`, `BOOT`, green `STATUS` LED (double-blink every 2 s) | Same |

> **Servo power note:** Servo and Hall `+5 V` pins share a `1 A` budget (fine for ESC signals and small accessories). Power high-torque servos from a separate supply.

## Hand-Fit Connectors & Pluggable Parts

| Part | V2 Qty | V2 Lite Qty | Part Number / Source | Purpose |
| --- | :---: | :---: | --- | --- |
| **WAGO 2-pin lever terminal** | 1 | 1 | WAGO `2601-1102` (3.5 mm; Mouser `1089-2601-1102`) | `5 V` input from DroidPowerSense |
| **JST-XH 4-pin vertical** | 4 | 3 | JST `B4B-XH-A(LF)(SN)` (LCSC `C144395`) | V2: `Serial 1–3` + `I2C`; Lite: `Serial 1–3` |
| **JST-XH 3-pin vertical** | 7 | 7 | JST `B3B-XH-A(LF)(SN)` (LCSC `C144394`) | 2× CAN, 1× Hall, 4× Servo 1–4 |
| **1×3 2.54 mm male header** | 5 | 4 | XFCN `PZ254V-11-03P` (LCSC `C2937625`) | V2: 4× Servo + `GP3_VIO`; Lite: 4× Servo |
| **1×2 2.54 mm male header** | 1 | 1 | XFCN `PZ254V-11-02P` (LCSC `C492401`) | CAN `TERM` (120 Ω jumper) |
| **3×3 2.54 mm male header** | 1 | — | Samtec `TSW-103-07-G-T` | `GP 1–3 / PPM` block (V2 only) |
| **1×6 2.54 mm female socket** | 1 | — | BOOMELE `2.54-1*6PFemale` (LCSC `C40877`) | External SPI header (V2 only) |
| **2.54 mm jumper shunt** | 2 | 1 | Würth `60900213421` (DigiKey `732-2678-ND`) | V2: `GP3_VIO` + `TERM`; Lite: `TERM` |
| **1×10 2.00 mm XBee socket** | 2 | 2 | Sullins `NPPN101BFCN-RC` (LCSC `C5833884`) | Pair of sockets for 1× XBee 3 |
| **XBee 3 TH module** *(plug-in)* | 1 | 1 | Digi `XB3-24Z8UT-J` (Mouser `888-XB3-24Z8UT-J`) | Wireless controller radio (+ U.FL/MHF1 antenna if U.FL variant) |
| **microSD card** *(user)* | 1 | 1 | Standard microSD card | Config, servos, sequences, logs, V2 `/sounds` |

> **Antenna connector:** Buy **standard U.FL / MHF1** pigtails — not smaller MHF4/IPEX4 connectors used on M.2 Wi-Fi cards.

## Printable Jigs & Standoffs

- Solder jigs: `amidala-v2-solder-jig.stl` / `amidala-v2-lite-solder-jig.stl` in `PCB/solder-jigs/`
- 6 mm standoffs: `amidala-v2-standoff.stl` / `amidala-v2-lite-standoff.stl` in `PCB/standoffs/`

## Related

- [Getting Started](Getting-Started) · [XBee Setup](XBee-Setup) · [Pins](Pins) · [Serial & I²C](Serial-and-I2C)
