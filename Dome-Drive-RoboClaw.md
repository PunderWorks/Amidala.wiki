# Dome Drive — RoboClaw Encoder

Closed-loop dome control with homing, absolute positioning, random wander, and obstruction cutoff. Use a geared dome drive (friction drives can slip and drift home).

## Hardware

- **Motor:** [Pololu 37D 19:1 24 V w/ 64 CPR Encoder](https://www.pololu.com/product/4691) *(or [12 V version](https://www.pololu.com/product/4751))*
- **Controller:** [BasicMicro RoboClaw 2×7A](https://www.pololu.com/product/3682) *(1 channel used)*
- **Hall Sensor:** [Adafruit US5881LUA](https://www.adafruit.com/product/158) triggered by a magnet on the dome bearing

## Wiring (V2 & V2 Lite)

- **RoboClaw:** Connect to **`Serial 1`** *(default, 38400 baud)* or **`Serial 2`** — assign on [Serial & I²C](Serial-and-I2C).
- **Hall sensor:** Connect to the dedicated **`Hall`** JST-XH 3-pin header (`GND`, `+5 V`, `SIG`).

## Settings & First-Time Calibration

All RoboClaw settings live on **[Drive Systems](Drive-Systems)** → **Dome** (apply live):

1. Set **Packet Address** *(default `128`)*, **Motor Channel** (`M1`/`M2`), and **QPPS** (tuned in BasicMicro Motion Studio).
2. Home the dome (**`AM,DOME,HOME`** or `dome=home` in [Monitor](Monitor)).
3. Click **Calibrate Home → Run** (`dome=calibrate`). The dome makes **10 revolutions** and saves ticks-per-revolution to EEPROM.
4. Set **Front Offset (`0–359°`)** if your magnet isn't at dead-front.

## Operating Modes & Safety

- **Manual** — default on boot until homed.
- **Random Wander** — seeks between `Left Seek` / `Right Seek` limits.
- **Abs-Stick** — stick angle maps directly to dome heading (toggle via controller or Alt Dome Stick).
- **Obstruction cutoff** — cuts power if encoder stops for **Stall Timeout** (`domestall`, default `500 ms`); move the stick manually to clear.
