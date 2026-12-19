# Gadgets

Path: `/config/gadgets`

Enable up to 7 gadget slots and link commands from [Commands](Commands) so they appear under **Gadgets** on [Droid Control](Droid-Control).

## Gadget Slots

| Slot | Gadget | Options | Config Key |
| :---: | --- | --- | --- |
| 0 | **Periscope** | `Disabled` (`0`), `Uppity Spinner` (`2`) | `gadget=0,<type>` |
| 1 | **Lifeform Scanner** | `Disabled` (`0`), `Enabled` (`1`) | `gadget=1,<type>,<cmd_idx...>` |
| 2 | **Lightsaber Launcher** | `Disabled` / `Enabled` | `gadget=2,...` |
| 3 | **Bubble Gun** | `Disabled` / `Enabled` | `gadget=3,...` |
| 4 | **Zapper Arm** | `Disabled` / `Enabled` | `gadget=4,...` |
| 5 | **Gripper** | `Disabled` / `Enabled` | `gadget=5,...` |
| 6 | **Data Probe** | `Disabled` / `Enabled` | `gadget=6,...` |

## Periscope — Uppity Spinner

When set to **Uppity Spinner**, Amidala shows its command reference and 7 one-click setup buttons:

- **Calibrate** (`#PSC`), **Show Config** (`#PCONFIG`), **Status** (`#PSTATUS`)
- **Gentle** (`#PAGGRESSION0`), **Medium** (`#PAGGRESSION1`), **Aggressive** (`#PAGGRESSION2`)
- **Restart** (`#PRESTART`)

At boot *(restart required after enabling)*, 11 operational commands are auto-added: `:PH`, `:PP100`, `:PP50`, `:PMG`, `:PMM`, `:PMA`, `:PX`, `:PA0`, `:PR30`, `:PR-30`, `:PR0`.

## Serial Gadgets (Slots 1–6)

Set to **Enabled**, then pick up to **16** saved commands from the dropdown (`+ Add` / `✕`). Changes apply live. You can also organize commands by matching category names on [Commands](Commands).
