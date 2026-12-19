# Power

Path: `/power` and `/power/circuit?c=1|2` *(polls every `1 s`)*

Monitors **DroidPowerSense (DPS)** boards on Circuits 1 and 2 over **DroneCAN** (default node IDs `61`/`62`, preferred when present) or **serial / WCB** ([Serial & I²C](Serial-and-I2C)).

## Overview (`/power`)

- **Power Stop banner:** Shown when cutoff or critical low battery trips a latch — lists affected motors and **Resume motors** button.
- **Circuit 1 & 2 cards:**
  - Live **Battery (V)**, **Output (V)**, **Current (A)**, **Charge (% SOC)**, preset name
  - Badges: `Load on/off`, `Regen`, `Cutoff pending regen`, `Critical`, `Low battery`, `LM5060 fault`, `Sensor fault`, `Unconfigured`
  - Details: cutoff reason, rest voltage, used/capacity Ah (`learned`), internal resistance (`mΩ`), temp (`°C`), session peak (`A`), and 5-minute sparkline
  - Controls: **Cut off load** (two-click confirm) and **Restore load**
- **CAN toggle:** `Power boards on CAN` (`dpscan`).
- **SD Power Log:** `Log to SD card` (`powerlog`), interval (`5–60 s`), size limit (`1–32 MB`), usage bar, download/delete CSVs (`/powerlog/power_NNNNN.csv`).

## Circuit Detail (`/power/circuit?c=1|2`)

- **Current over time chart:** **`5 min`**, **`15 min`**, **`30 min`** views plotting average current, min–max band, dashed battery voltage, offline gaps, and peak markers.
- **Session peaks:** Top `5` surges (`≥10 s` apart) with amps, watts, recent commands, and motor state, plus **Reset peaks**.
- **Battery preset & capacity:** Pick board preset (`0` = Unconfigured) and Ah (`0` = auto-learn for Li-ion/LiPo; manual recommended for LiFePO4).
- **This circuit powers (`dps1powers` / `dps2powers`):** Checkboxes for **Amidala itself**, **Foot motors**, **Dome motor**, **Other electronics**. Critical low battery stops drive immediately and parks dome `≥3 s` before cutoff; cutoffs stop affected motors immediately.
- **Recent events:** Last `16` board events (cutoff, low-batt, fault, restored).
- **Advanced:** Dynamic board parameters, **Restart board**, and **Restore defaults**.
