# Dome Drive Overview

Choose your dome drive at flash time (Web Installer dropdown or `DOME_DRIVE` in `drive_config.h`).

| System | Feedback | Notes |
| --- | --- | --- |
| **[RoboClaw + Encoder](Dome-Drive-RoboClaw)** *(default)* | Encoder + Hall | Closed-loop homing, random wander, absolute angles, obstruction cutoff |
| **[PWM / Syren 10](Dome-Drive-PWM)** | None | Open-loop speed control only |
| **Sabertooth Packet Serial** | None | Serial speed control via `Serial 1` or `Serial 2` |
| **[Classic Roam-a-dome](Dome-Drive-Roam-A-Dome)** | RDH serial sensor | Position-sensor dome control (`RDH_SERIAL`) |
