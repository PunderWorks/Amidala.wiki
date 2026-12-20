# Commands

Path: `/config/serial-strings`

Manage saved serial/CAPI/`AM,...` command strings, organize them into categories, check where they are used on your controllers, and build properly formatted commands without memorizing syntax.

## Navigation & Views

- **Search bar:** Live filter across command name, string, and category.
- **Categories drawer:** Rename (renaming to an existing name merges both) or delete categories (`|` is disallowed).
- **Smart Views** *(left rail on desktop, pills on mobile)*:
  - **All Commands** — grouped into collapsible category cards (`Uncategorized` last)
  - **★ Favorites** — pinned to the top of [Droid Control](Droid-Control)
  - **Used on Buttons** — mapped on the active controller's buttons or gestures
  - **Hidden** *(desktop)* — excluded from the Droid Control grid
  - **Utility** *(desktop)* — skipped on the Snips controller OLED
- **Row actions:** `★` toggle favorite, `▶` fire live, **Edit** (or click the row). Each mapped row shows a **`Used · N`** badge.

## Command Editor

| Field | Notes |
| --- | --- |
| **Name** | Required, no `|` (auto-filled by the Command Builder if blank). |
| **Command String** | Required, **max 99 chars** (`SerialString` limit). Inline **`▶ Test`** fires live. |
| **Category** | Optional; click a chip or type a new name (no `|`). |
| **Visibility & Behavior** | Toggle **Favorite**, **Hidden**, or **Utility**. |
| **Used On (N)** | Lists exact controller buttons/layers and gestures mapped to this command (also warned on Delete). |

## Command Builder

Opens automatically when a command matches a known template; otherwise click **`☰ Build from library`**. Click **`Edit as text`** to edit raw strings.

- **Device filtering:** Defaults to configured hardware and registered CAPI boards (plus devices already used). Check **Show all devices** to see the full catalog. Devices unchecked on [Library](Library) stay hidden either way.
- **Supported devices:**
  - **Registered CAPI boards** (dynamic commands from `/api/capi/commands`)
  - **Amidala built-ins:** Dome (`AM,DOME,...`), Sounds (`AM,AUDIO,...`), Sequences (`AM,SEQ,...`), I²C (`AM,I2C,...`, shown when I²C is enabled), Maestro (`MA...`)
  - **External devices:** AstroPixels, FlthyHP, PSI Pro, WCB (mesh/serial/Maestro/MP3/DFPlayer/HCR/WLED), RGB-DPL, Periscope lifter, Uppity Spinner periscope
  - **Raw strings:** Anything typed directly in **Command String**
- **WCB Serial Port wrapping:** For routable external devices, choose **Through a WCB serial port** to wrap as `[;W<1–20>,];S<1–5><cmd>` (inner limit: **60 chars**).
- **Delimiter split warning:** Flags any command containing your configured `serialdelim` (default `:`) and previews each split line it will transmit.

## Related

- [Monitor](Monitor) — full `AM,...` command reference
- [Network & CAN](Network-and-CAN) — CAPI prefix routing and CAN overrides
- [Controllers](Controller-Setup) — mapping commands to buttons and gestures
