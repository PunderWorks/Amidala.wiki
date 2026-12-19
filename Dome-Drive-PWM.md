# Dome Drive — PWM / Syren 10

Open-loop dome speed control for a single-channel PWM ESC (Syren 10, Syren 25, etc.).

## Wiring & Setup

1. Connect the ESC signal input to the **`Servo 4`** header on Amidala V2 / V2 Lite *(default PWM dome channel)*.
2. Select **`PWM`** for **Dome drive** in the [Firmware Installer](https://punderworks.github.io/Amidala/firmware-installer/), or build with `-D DOME_DRIVE=3` (`DOME_DRIVE_PWM`).

## Limitations

No position feedback — homing, random wander, and absolute angles are unavailable. Use [RoboClaw](Dome-Drive-RoboClaw) for closed-loop dome control.
