# Backup & Restore

Path: `/backup`

Download, validate, upload, and roll back Amidala's three SD card configuration files (`64 KB` max each).

## Supported Files

| File | Contents | After Restore |
| --- | --- | --- |
| **`config.txt`** | Main settings, Wi-Fi, controllers, buttons, commands, pins, serial, CAN | **Restarts droid** *(warns if Wi-Fi SSID changed)* |
| **`servos.txt`** | Manual/Maestro servos, label/group overrides, named servo groups | **Reloads live** *(no restart)* |
| **`sequences.txt`** | Saved timeline sequences | **Reloads live** *(no restart)* |

*(CAPI daughter-board servo settings live on those boards, not in `servos.txt`.)*

## Actions

- **Download:** Saves `<droidName>-<type>-YYYY-MM-DD.txt`.
- **Upload & Validate:** Parses every line before touching the live file. Existing file rotates to `.bak` on atomic swap.
- **Problem Report:** Lists rejected lines (line number + text, up to 20 shown). Nothing is changed until you fix the file or click **Restore Anyway** (`?force=1`, loads valid lines and skips rejected ones).
- **Restore Previous:** Swaps the live file with `.bak` (clicking again undoes the undo).
