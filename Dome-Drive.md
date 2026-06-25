# Dome Drive Overview

Amidala supports three dome drive systems. Choose the one that matches your hardware.

| System | Position Feedback | Notes |
|--------|------------------|-------|
| [RoboClaw + Encoder](Dome-Drive-RoboClaw) | Yes — encoder + hall sensor | Full auto modes: homing, random wander, absolute positioning |
| [Basic PWM / Syren 10](Dome-Drive-PWM) | No | Open-loop speed control only |
| [Roam-a-dome](Dome-Drive-Roam-A-Dome) | Yes — RDH serial sensor | Position-sensor based, no encoder motor required |

The dome drive system is selected at compile time in `drive_config.h` using the `DOME_DRIVE` define.

---

Continue to the page for your system:

- [RoboClaw Encoder Drive →](Dome-Drive-RoboClaw)
- [Basic PWM / Syren 10 →](Dome-Drive-PWM)
- [Classic Roam-a-dome →](Dome-Drive-Roam-A-Dome)
