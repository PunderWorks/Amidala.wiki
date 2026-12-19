# Pins

Path: `/config/pins`

Reassign the role of each breakout header without rewiring or reflashing. Every row is labeled by the **PCB silkscreen name** (no raw GPIO numbers). **Restart required** after any change.

## Available Roles & Ceilings

| Role | Config Value | Limit | Notes |
| --- | --- | --- | --- |
| **Servo** | `servo` | Max `8` | Hardware LEDC PWM channels |
| **Digital Out** | `dout` | Pool size | On/off output |
| **Analog In** | `analog` | ADC1 headers | **V2 only** (`GP 1–3`); hidden on V2 Lite |
| **PPM In** | `ppm` | Max `1` | Single-wire RC receiver input |
| **Hall Sensor** | `hall` | Max `1` | RoboClaw dome builds only; moving it demotes the old pin to Digital Out |

## Header Pool (V2 vs V2 Lite)

| Silkscreen Label | V2 | V2 Lite | Allowed Roles | Default |
| --- | :---: | :---: | --- | --- |
| **Servo 1** | Yes | Yes | `servo`, `dout`, `ppm` | `servo` |
| **Servo 2** | Yes | Yes | `servo`, `dout`, `ppm` | `servo` |
| **Servo 3** | Yes | Yes | `servo`, `dout`, `ppm` | `servo` |
| **Servo 4** | Yes | Yes | `servo`, `dout`, `ppm` | `servo` |
| **GP 1** | Yes | — | `dout`, `analog`, `ppm`, `servo`, `hall` | `dout` |
| **GP 2** | Yes | — | `dout`, `analog`, `ppm`, `servo`, `hall` | `dout` |
| **GP 3 / PPM** | Yes | — | `dout`, `analog`, `ppm`, `servo`, `hall` | `ppm` |
| **Hall** | Yes | Yes | `hall`, `dout` | `hall` *(RoboClaw)* / `dout` |

- **V2 (`8` headers):** Full pool, including 3 ADC1-capable `GP` pins. `GP3_VIO` jumper sets `GP 3` power to `3.3 V` *(default)* or `5 V`.
- **V2 Lite (`5` headers):** No `GP 1–3`, so zero **Analog In** pins and no default PPM header — assign **PPM In** to one of `Servo 1–4`.
- **Fixed outside this page:** I²C header (V2) and all 3 hardware UARTs (`Serial 1–3`).

*(Config keys: `pin<gpio>role=<role>` in `config.txt`.)*
