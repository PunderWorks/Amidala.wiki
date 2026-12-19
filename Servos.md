# Servos

Path: `/config/servos`

Unified servo control across CAPI daughter boards, Amidala's local PWM headers, and manual/Pololu Maestro channels — plus **Named Servo Groups** for [Sequences](Sequences) and Snips analog bindings.

## Servo Sources

| Source | Setup | Controls & Limits |
| --- | --- | --- |
| **CAPI Daughter Boards** | Discovered on [Network & CAN](Network-and-CAN) | Board strip: **Save**, **Reset**, **Home**, **Refresh**. Edit Label, Group (`Area/Subgroup`), Closed/Open (`µs`), Speed (`ms`), Accel (`0–255`). Read-only or offline label/group edits save locally as **Amidala overrides**. |
| **Amidala Local PWM** | Assigned as `Servo` on [Pins](Pins) | Edit Label/Group (overrides), Min/Max/Neutral (`°`), Deadzone, Trim, Speed (`1–100`), Reversed. |
| **Manual / Maestro** | Click **`+ Add Servo`** | `maestro` (Amidala port), `wcb_maestro` (WCB mesh), or `other` (docs only, no live link). Set Board name, Device/Maestro #, Channel (`0–23`), Closed/Open (`µs`), Speed (`ms`). |

## Live Testing & Filters

- Each unlocked row has **Close (`0%`)**, a live **`0–100%` slider**, and **Open (`100%`)**.
- All controls disable automatically when `MotorLock` / E-Stop is active.
- **Badges:** `Panel`, `Managed` (locked by board), `<owner>` (motor-owned), `Offline`, `Saved on Amidala`, `Maestro` / `WCB Maestro` / `Manual`.
- **Filters:** Area chips (`All` + parsed Areas), search box, and **Hide managed / motor-owned**.
- **Global Pulse Limits** *(bottom collapsible, **restart required**)*: **Min Pulse Width** (`500–1500 µs`, default `1000`) and **Max Pulse Width** (`1500–2500 µs`, default `2000`).

## Named Servo Groups

Group up to **24 unlocked servos** across any CAPI, Amidala, or Maestro board (max **32 groups**; name 1–28 chars).

- **Quick-create from tag…:** One-click group creation from any `Area/Subgroup` with 2+ unlocked servos.
- **`+ New Group`:** Pick members by tag or individually, **Invert** any member (`~`), and reorder with `↑` / `↓` (**order sets wave stagger order** in sequences).
- **Live test:** Each group row has **Close**, **`0–100%` slider**, and **Open**.
- **Used in:**
  - **[Sequences](Sequences):** `servo_group` clips (simultaneous, wave stagger, **Random Subset**, **Random Flutter**)
  - **[Controllers](Controller-Setup):** Snips trigger/motion analog `%` target and binary `0% ↔ 100%` toggle action
