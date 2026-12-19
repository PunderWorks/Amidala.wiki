# Drive Systems

Path: `/config/drive` *(tabs: `#foot` and `#dome`)*

Combined configuration for foot drive and dome drive.

## Foot Drive Tab (`#foot`)

| Section | Setting | Key | Values / Range (Default) | Applies | Notes |
| --- | --- | --- | --- | --- | --- |
| Hardware | **Drive System** | `drivehw` | Read-only | Compile-time | Compiled `DRIVE_SYSTEM` (`roboteq-pwm`, `pwm`, `sabertooth`, `roboteq-serial`, `roboteq-pwm-serial`). |
| Safety | **Center Stick to Drive** | `drivecenter` | On / Off *(default On)* | Live | Requires stick neutral once after connect/resume before driving. |
| Drive Options | **Start in Slow Mode** | `goslow` | On / Off *(default Off)* | Stored | Legacy flag kept for config compatibility. |
| Drive Options | **Channel Mixing** | `mix12` | On / Off *(default Off)* | Stored | Legacy flag kept for config compatibility. |
| Drive Speed | **Drive Speed at Boot** | `drivespeedpct` | `0–100%` (`100`) | Boot default | Starting speed cap every boot. |
| Drive Speed | **Current Drive Speed** | `drivespeedcur` | Read-only `%` | Live status | Adjusted by controller throttle-step buttons; resets at boot. |
| Drive Modes | **Mode 1 / 2 / 3** | `drivemode1..3` | `name,max,up,down` | Live | Defaults: `Crowd,35,60,30`, `Normal,100,1,1`, `Smooth,100,30,15`. `1` = instant, higher = gentler ramp. Stops are always instant. |
| Drive Modes | **Drive Mode at Boot** | `drivemodeboot` | `1` / `2` / `3` (`2` Normal) | Boot default | Mode active after reboot. |
| Drive Modes | **Current Drive Mode** | `drivemodecur` | Read-only name | Live status | Active mode; switched by controller buttons. |

## Dome Drive Tab (`#dome`)

| Section | Setting | Key | Values / Range (Default) | Applies | Notes |
| --- | --- | --- | --- | --- | --- |
| Hardware | **Dome Drive** | `domehw` | Read-only | Compile-time | Compiled `DOME_DRIVE` (`roboclaw`, `saber`, `pwm`). |
| Speed | **Max Speed** | `domespeed` | `0–100%` (`100`) | Live | Top dome speed cap. |
| Speed | **Home Speed** | `domespeedhome` | `1–100%` (`40`) | Live* | Configured homing speed. |
| Speed | **Seek Speed** | `domespeedseek` | `1–100%` (`60`) | Live | Random wander speed (RoboClaw). |
| Speed | **Min Speed** | `domespeedmin` | `0–30%` (`5`) | Live | Deceleration floor / deadband (RoboClaw). |
| Speed | **Decel Zone** | `domedecelzone` | `5–90°` (`30`) | Live | Distance from target to start slowing (RoboClaw). |
| Position | **Home Position** *(non-RoboClaw)* | `domehome` | `0–360°` (`50`) | Live (RDH) | Hidden on RoboClaw builds. |
| Position | **Invert Direction** | `domeflip` | On / Off *(default On)* | Live | Flips dome motor rotation direction. |
| Position | **IMU Assist** | `domeimu` | On / Off *(default On)* | Live | Dome IMU assist flag. |
| Position | **Channel 6 Mode** | `domech6` | On / Off *(default Off)* | Stored | Reserved RC Ch 6 flag. |
| Seek Range | **Left / Right Seek** | `domeseekl` / `domeseekr` | `1–180°` (`80` / `80`) | Live | Random wander sweep limits from front. |
| Seek Range | **Position Fudge** | `domefudge` | `1–45°` (`10`) | Live | Arrival tolerance deadband. |
| RoboClaw | **Packet Address** | `domercaddr` | `128–135` (`128`) | Live | Packet-serial address. |
| RoboClaw | **Motor Channel** | `domercchan` | `M1` (`1`) / `M2` (`2`) | Live | Active motor/encoder channel. |
| RoboClaw | **QPPS** | `domercqpps` | `1–65535` (`800`) | Live | Encoder ticks/sec at max speed. |
| RoboClaw | **Front Offset** | `domefront` | `0–359°` (`0`) | Live | Hall sensor offset to dome front. |
| RoboClaw | **Stall Timeout** | `domestall` | `100–5000 ms` (`500`) | Live | Zero-motion cutoff; also on [Safety](Safety). |
| RoboClaw | **Error/Warning Logging** | `domeerrlog` | On / Off *(default Off)* | Live | Logs RoboClaw `ReadError()` changes at 1 Hz. |
| RoboClaw | **Calibrate Home** | *(Run button)* | Action (`dome=calibrate`) | Live | Runs 10-turn encoder calibration and saves to EEPROM. |

See [Dome Drive — RoboClaw](Dome-Drive-RoboClaw) for full wiring and calibration steps.
