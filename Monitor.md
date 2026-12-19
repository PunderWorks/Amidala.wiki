# Monitor

Path: `/monitor`

Live browser console for outgoing/incoming serial traffic, mesh traffic, and firmware logs (`256`-line ring buffer, `1.5 s` poll).

## Filters & Send Destinations

Toggle buttons filter display; toggled-on ports also receive anything you type in **Send**.

| Button | Shows / Sends To |
| --- | --- |
| **TX** | Outgoing commands *(default ON)* |
| **RX** | Incoming serial lines *(default OFF)* |
| **LOG** | Boot banner, console replies, diagnostics *(default ON)* |
| **S3** | Main port (`Serial 3` / UART0) — hidden if Maestro owns it |
| **S1** | `Serial 1` — hidden if used by binary protocol (RoboClaw/Sabertooth/RoboteQ/DPS/Maestro) |
| **S2** | `Serial 2` — shown when unused/AUX |
| **WCB** | ESP-NOW mesh traffic (`MESH:`) — shown when WCB Client is enabled |

- **Pause / Resume:** Stops polling; resuming jumps straight to live output (no flood).
- **Clear:** Clears browser view only.
- **`?` Cheat-Sheet:** Quick popup of common `AM,...` and `dome=` commands.

## Sending Commands

Monitor handles `AM,...` commands, `dome=` commands (`home`, `calibrate`, `stop`, `front`, `rand`, `abstick`, `status`, `<deg>`, `±<deg>`), and `key=value` config changes locally, and also transmits raw strings to active port toggles.

## `AM,...` Command Reference

Case-insensitive, comma-separated (max `120` bytes). Accepted from Monitor, main serial, WCB mesh, CAN, buttons, and saved commands. **Never changes saved settings.**

### Dome *(RoboClaw; moves refused while `MotorLock` active)*
- `AM,DOME,<0–359>` — go to angle (`0` = front)
- `AM,DOME,+<1–359>` / `AM,DOME,-<1–359>` — turn relative degrees
- `AM,DOME,FRONT` · `AM,DOME,HOME` · `AM,DOME,STOP`
- `AM,DOME,RANDOM,ON` / `OFF`
- `AM,DOME,PAUSE[,<1–300>]` *(default 30 s)* · `AM,DOME,RESUME`

### Audio *(never blocked by `MotorLock`)*
- `AM,AUDIO,PLAY,<sound|folder>` *(V2 Native player only)* · `AM,AUDIO,STOP`
- `AM,AUDIO,VOL,<0–100>` · `AM,AUDIO,VOL,+<1–100>` / `-<1–100>`
- `AM,AUDIO,MUTE,ON|OFF|TOGGLE` · `AM,AUDIO,MUSE,ON|OFF|TOGGLE`

### Sequences
- `AM,SEQ,<name>` *(refused during E-Stop/Power Stop)* · `AM,SEQ,STOP`

### I²C *(requires I²C enabled on [Serial & I²C](Serial-and-I2C))*
- `AM,I2C,<1–127>,<text>` — send ASCII text
- `AM,I2C,BYTE,<1–127>,<0–255>` — send raw byte
