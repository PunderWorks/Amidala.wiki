# Controllers

Path: `/config/controllers`

Visual SVG controller mapper, analog/motion bindings, RC aux switches, and joystick gestures. All edits save live.

## Controller Type

Dropdown at top (`controllertype`, saves immediately):

| Value | Controller | Layout |
| :---: | --- | --- |
| `0` | **XBee Pocket Remote** | Paired `L` (Dome) / `R` (Drive) |
| `1` | **Snips Controllers** | Paired `L` (Dome) / `R` (Drive) + **Motion** tab + underside triggers |
| `2` | **Bluetooth Gamepad** | Single Xbox/PlayStation layout (`LT`/`RT` support Send Percent) |
| `3` | **RC (PPM)** | Single FrSky layout + live Ch 7–12 aux switch mapping |

## Visual Mapper & Button Layers (`Buttons` Tab)

- **Paired L/R switch:** Toggles `L Left (Dome)` / `R Right (Drive)` on Snips and XBee.
- **Click to edit:** Click any button on the SVG or collapsed list to expand its inline editor. Click outside or press `Esc` to close.
- **Snips underside trigger:** Shown as the dedicated **Trigger (under)** pill above the SVG with glow highlight when selected.
- **Layers per button:**
  - **Press** — always shown (locked if assigned as Alt or legacy Mute button)
  - **Long Press** — always shown
  - **Double Press** — shown when **Double Press Timeout** `> 0`
  - **Alt Press** — shown when an **Alt Modifier** button is set (toggle inside any button editor or in **Controller Settings**)

## Unified Action Picker

Opens when assigning any button, gesture, RC aux position, or Snips button target. Includes live search, **Clear (None)**, optional HCR **Channel A / B** toggle, and 6 tabs:

| Tab | Actions |
| --- | --- |
| **Commands** | Saved commands from [Commands](Commands), grouped by category |
| **Sequences** | Saved timeline [Sequences](Sequences), plus **Toggle Sequence Pair (Open / Close)** |
| **Servos** | Binary `0% ↔ 100%` toggle for Named Servo Groups, CAPI servos, Amidala servos, and Maestro servos |
| **Sounds** | Native: individual sound, random from folder, Random On/Off. HCR: Ch A/B WAV, Musing toggle, 5 Emotions × Moderate/Strong |
| **Board Cmds** | Commands advertised by registered CAPI boards |
| **Droid** | E-Stop/Resume, All/Foot/Dome Motor toggles, Volume Up/Down (incl. Alt), Toggle Mute, Drive Throttle Up/Down, Drive Modes (Next or 1–3), Dome Random / Abs-Stick toggles |

Missing or offline targets show an inline warning below the picker.

## Analog Triggers & Snips Motion

- **Snips Trigger (under)** *(inline on Buttons)* and **Snips Motion** *(`Motion` tab — tilt pitch/roll, rotation X/Y/Z)*:
  - Targets: Drive accelerator, Dome speed, Dome position (`±1–180°`), Amidala servo, Virtual Button (full layers), **Send Percent** (prefix ≤15 chars + optional Alt), **Servo Group** (+ optional Alt), **CAPI Servo** (+ optional Alt), and **Dome Flick** *(Motion + Alt + rotation only)*.
  - Configurable pull/angle/rate range and **Invert**.
  - Dome Flick settings: `starts at` (°/s), `full speed at` (°/s), `top speed` (`flicktop`), `friction` (`flickfriction`).
- **Bluetooth Triggers (`LT` / `RT`):** Switch each between **Use as Button** and **Send Percent** (`0–100`, optional Alt command; sends `0` on release/disconnect).

## RC Aux Switches *(Type = RC)*

- Set **Channels** (`rcchn`, `6–12`) to unlock `Ch 7–12`. Live bars poll `/api/rc/channels` every `300 ms`.
- Click a transmitter switch (`SA–SH`) on the SVG to link an aux slot (`rcaux1–rcaux6`).
- Modes: **Off**, **Momentary** (Press/Long/Double + Invert), **2-Position** (Low/High), **3-Position** (Low/Mid/High). Adjustable split thresholds (`50–950`).

## Gestures (`Gestures` Tab)

- Settings: **Gesture Idle Timeout** (`500–2000 ms`, default `1000`), **Autocorrect Gestures** (`auto`: On/Off).
- Grid codes use `1–9` (`1 2 3` / `4 5 6` / `7 8 9`, max 8 chars).
- Click **Capture Gesture**, draw on the dome stick, then pick any action and click **Add**.

## Controller Settings Drawer *(Top-Right `⚙`)*

| Setting | Key | Default | Notes |
| --- | --- | --- | --- |
| **Alt Button** | `altbtn` | None | Non-RC only; can also be toggled per button |
| **Double Press Timeout** | `dbtimeout` | `300 ms` | Disabled / 200 / 300 / 400 / 500 ms |
| **Alt Dome Stick** | `altdomestick` | Off | Joystick maps to dome heading while Alt is held |
| **Volume Step** | `snipsvolumestep` | `5%` | `1–100%` per volume button press |
| **Throttle Step** | `snipsthrottlestep` | `10%` | `1–100%` per throttle step press |

*(RC stick calibration, deadzone, and failsafe live on [RC Radio](RC-Radio). Drive speeds/modes live on [Drive Systems](Drive-Systems).)*
