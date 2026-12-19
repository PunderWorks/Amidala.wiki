# Dome Drive — Classic Roam-a-dome

Uses an RDH serial position sensor instead of an encoder motor.

## Setup

1. Wire the RDH device to a free UART header (`Serial 1` or `Serial 2`).
2. Define `RDH_SERIAL` (e.g. `#define RDH_SERIAL Serial2`) in `drive_config.h` and rebuild.

## Capabilities

- Home positioning (`domehome` on [Drive Systems](Drive-Systems) → Dome)
- Random seek mode
- Absolute angle targeting
