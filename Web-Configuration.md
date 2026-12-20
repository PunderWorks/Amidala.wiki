# Web Configuration

Every runtime setting lives in Amidala's built-in web UI — no config file editing required.

## Connecting

1. Power on Amidala.
2. Join the **`Amidala`** Wi-Fi network (default password **`Astromech`**).
3. Open **http://amidala.local** (fallback: **http://192.168.4.1**).

Want to explore without hardware? Open the **[Live Web UI Demo](https://punderworks.github.io/Amidala/demo/)**.

## Shared Controls

- **E-STOP** (top-right on every page): Cuts drive/dome motors and broadcasts stop commands + CAN permits. Home page displays the full-screen overlay with **RESUME CONTROL**.
- **Theme toggle** (`☀` / `☾`): Switches light/dark mode (saved in browser).
- **Restart Required banner:** Appears automatically when a saved setting needs a reboot, with a **Restart Now** button.
- **What's New banner:** Appears on Home after a firmware version change; links to embedded release notes on [Firmware Update](Firmware-Update).
- **Mobile home shortcut:** Phone screens show a prominent **Droid Control** card at the top of Home.

## Configuration Pages

*(Listed in the exact A–Z order shown on Home.)*

| Page | Path | Covers |
| --- | --- | --- |
| [Audio](Audio-Settings) | `/config/audio` | Audio backend (HCR / Native), volume, emotes, Muse |
| [Commands](Commands) | `/config/serial-strings` | Categories, smart views, Command Builder, usage map |
| [Connectivity](Connectivity) | `/config/connectivity` | XBee AT/pairing, Wi-Fi AP, Bluetooth gamepad, WCB mesh |
| [Controllers](Controller-Setup) | `/config/controllers` | Visual SVG mapper, layers, Action Picker, motion, RC aux, gestures |
| [Drive Systems](Drive-Systems) | `/config/drive` | Foot drive modes/speeds & dome drive/RoboClaw calibration |
| [Library](Library) | `/config/library` | Which command-library devices the Command Builder and Sequence Builder offer |
| [Pins](Pins) | `/config/pins` | Reassignable header roles (V2: 8 headers, V2 Lite: 5) |
| [RC Radio](RC-Radio) | `/config/rc-radio` | Channel count, calibration, failsafe *(shown when type = RC)* |
| [Safety](Safety) | `/safety` | Failsafe, stall timeout, E-Stop / Resume broadcast commands |
| [Serial & I²C](Serial-and-I2C) | `/config/serial-ports` | UART assignments, baud/delimiter/EOL, DPS, Maestro, I²C |
| [Servos](Servos) | `/config/servos` | CAPI/local/Maestro servos, live sliders, named servo groups |

## Tools Pages

| Page | Path | Covers |
| --- | --- | --- |
| [Backup & Restore](Backup-and-Restore) | `/backup` | Export, validate, restore, and rollback `config.txt`, `servos.txt`, `sequences.txt` |
| [Debugging](Debugging) | `/debugging` | SD debug log capture, log viewer, `config.txt` viewer |
| [Droid Control](Droid-Control) | `/droid-control` | Live volume, favorites, dome dial, sequences, axes, lights, HCR |
| [Droid Status](Droid-Status) | `/diagnostics` | Alerts, heap, dome/hall, power, network, Snips battery, I/O |
| [Firmware Update](Firmware-Update) | `/update` | Wi-Fi `*-ota.bin` upload, board guard, release notes |
| [Monitor](Monitor) | `/monitor` | Live serial/mesh/log console, `?` cheat-sheet, `AM,...` commands |
| [Network & CAN](Network-and-CAN) | `/network` | CAPI discovery/routing, DroneCAN bus, CAN OTA updates |
| [Power](Power) | `/power` | DroidPowerSense telemetry, load control, charts, peaks, SD logs |
| [Sequences](Sequences) | `/sequences` | Multi-track timeline editor, Asset Bin, loops, randomization |
| [Sounds](Sounds) | `/sounds` | Native SD sound player/uploader (V2) & HCR WAV browser |
