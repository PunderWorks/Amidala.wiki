# RC Radio

Path: `/config/rc-radio` *(shown on Home only when Controller Type = RC PPM)*

Configure PPM channel count, failsafe, and stick calibration for analog RC receivers. Aux switch actions (`Ch 7–12`) are mapped on [Controllers](Controller-Setup).

> **V2 Lite note:** There is no dedicated `GP 3 / PPM` header on V2 Lite. Assign **PPM In** to one of `Servo 1–4` on [Pins](Pins).

## Settings

| Section | Setting | Key | Range (Default) | Applies | Notes |
| --- | --- | --- | --- | --- | --- |
| Radio | **Channel Count** | `rcchn` | `6–12` (`0` = off) | Live | Ch 1–2 drive, Ch 3–4 dome, Ch 5–6 wheels, Ch 7–12 aux switches. |
| Radio | **Deadzone** | `rcd` | `1–50` (`30`) | Stored | Stick deadzone reference. |
| Radio | **Jitter Filter** | `rcj` | `1–40` (`5`) | Stored | Signal jitter filter reference. |
| Radio | **Failsafe Timeout** | `fst` | `1000–3000 ms` (`2000`) | Live | Shared with [Safety](Safety). Stops motors after signal loss. |
| Right Joystick | **Min / Max Reference** | `rvrmin` / `rvrmax` | `0–100` / `900–1023` | Stored | Foot drive stick endpoint values. |
| Left Joystick | **Min / Max Reference** | `rvlmin` / `rvlmax` | `0–100` / `900–1023` | Stored | Dome stick endpoint values. |
| Joystick Adjustment | **Vertical / Horizontal Adjust** | `j1adjv` / `j1adjh` | `0–80` (`0`) | Stored | Fine stick trim fields (reserved). |

## Channel Map

| Ch | Function |
| :---: | --- |
| 1–2 | Drive steering & throttle |
| 3–4 | Dome rotation & pitch |
| 5–6 | Drive throttle trim (S1) & dome speed scale (S2) |
| 7–12 | Aux switches — assign on [Controllers](Controller-Setup) |
