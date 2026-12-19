# Droid Status

Path: `/diagnostics` *(auto-refreshes every `2 s`)*

Live health snapshot of the board, controllers, dome, power, network, and header I/O.

## Sections

| Section | Shows |
| --- | --- |
| **Raised Errors & Alerts** | Green when clear; otherwise color-coded cards with **Inspect →** links for E-Stop, Power Stop, circuit alerts, Dome obstruction/homing/controller fault, unexpected restart, CAN bus fault, and CAPI prefix clashes |
| **Device** | **Restart** button, **Last Start** reset reason (warns on crash/watchdog/brownout), **Free Heap** (`KB`) |
| **Dome** | **Position** (`Obstructed`, `Homing…`, `Calibrating…`, `<deg>°`, `Not homed`) and **Hall Effect Sensor** state |
| **Power** | Per-circuit summary (`V`, `% SOC`, `A`, or `Offline`) + link to [Power](Power) |
| **Network** | **CAN Bus** state/node count and **Daughter Boards** registered/reporting + link to [Network & CAN](Network-and-CAN) |
| **Connectivity** | `XBee Drive/Dome` (or `Snips Right/Left` with **battery `%` + charging status**; amber `≤20%`, red `≤10%`) and `Bluetooth` |
| **Digital Outputs** | Live `HIGH` / `LOW` state for every header assigned `Digital Out` |
| **Analog Inputs** | Raw ADC reading for every header assigned `Analog In` *(V2 only)* |
