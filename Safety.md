# Safety

Path: `/safety`

Configures failsafe timeouts and E-Stop / Resume broadcast commands. All settings apply **live**.

## Settings

| Section | Setting | Key | Range (Default) | Notes |
| --- | --- | --- | --- | --- |
| Controller Failsafe | **Failsafe Timeout** | `fst` | `1000–3000 ms` (`2000`) | Stops motors after controller signal loss (shared with [RC Radio](RC-Radio)). |
| Dome Obstruction | **Stall Timeout** | `domestall` | `100–5000 ms` (`500`) | RoboClaw zero-motion cutoff (shared with [Drive Systems](Drive-Systems) → Dome). |
| E-Stop Broadcast | Command list | `estopstr=` | Up to `16` cmds, 47 chars ea. | Broadcast to downstream boards whenever E-Stop engages. |
| Resume Broadcast | Command list | `resumestr=` | Up to `16` cmds, 47 chars ea. | Broadcast whenever E-Stop or Power Stop is cleared. |

## How `MotorLock` Works

Four independent latches gate foot and dome motors so automatic reconnects can never restart a stopped motor:

| Latch | Trigger | Stops |
| --- | --- | --- |
| **E-Stop** | Header **E-STOP** button, controller E-Stop action, or Wi-Fi firmware upload start | Drive + dome, sequences, broadcasts `estopstr=` |
| **Foot Motors Off** | Controller toggle | Foot drive only |
| **Dome Motor Off** | Controller toggle | Dome only |
| **Power Stop** | DroidPowerSense cutoff / critical low battery ([Power](Power)) | Drive and/or dome per circuit mask, sequences |

Clicking **RESUME CONTROL** (Home overlay) or **Resume motors** ([Power](Power)) clears E-Stop and Power Stop, respects manual motor-off switches, and broadcasts `resumestr=`.

## DroneCAN Safety Permit

While CAN is enabled on V2 / V2 Lite, Amidala broadcasts a **10 Hz `SafetyPermit`** (and sends immediately on any state change, including OTA start). It reports stopped groups (`drive`, `dome`, `body`, `other`) with reason: **E-Stop** > **Power** > **Motors Off**. CAN boards stop if their group is stopped or the permit goes quiet.

## Auto E-Stop During Updates

Wi-Fi firmware uploads ([Firmware Update](Firmware-Update)) automatically E-Stop at upload start (including WCB and CAN broadcasts) and resume when the update finishes, fails, or is refused.
