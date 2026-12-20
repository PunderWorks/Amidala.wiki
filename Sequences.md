# Sequences

Path: `/sequences`

Multi-track timeline editor for choreographing audio, servos, servo groups, dome moves, CAPI board commands, and serial strings.

## Limits

- **`100`** sequences · **`30`** tracks (`Track 0` = 1 fixed Audio track, non-overlapping; `1–29` Animation)
- **`192`** events/seq · **`8`** loop regions/seq (`2–50` repeats, min `100 ms`)
- **40-step Undo / Redo** (`Ctrl/Cmd+Z`, `Ctrl/Cmd+Shift+Z`)
- Nested `AM,SEQ` and foot `AM,DRIVE` commands are blocked inside sequences.

## Asset Bin *(Collapsible Deck — shortcut `B`)*

Filter by text, **drag** onto a track, or **click** to insert at the playhead.

| Tab | Assets |
| --- | --- |
| **Audio** | Native SD sounds, HCR WAVs, HCR Emotes *(default `~1.0 s`)*, 5 HCR control actions |
| **Servos** | Home/Relax All, **Named Servo Groups**, per-board CAPI Home/Relax & servos, Amidala & Maestro servos |
| **Dome** | Angle presets (`0°`, `90°`, `180°`, `270°`), relative turns (`±45°`, `+90°`), Pause/Resume Random, Stop |
| **Boards** | Commands from registered CAPI boards |
| **Library** | Commands from the command library, by device. Devices unchecked on [Library](Library) are left out |
| **Serial** | Saved commands + `Custom Serial…` |

## Transport & Tools

- **Play / Pause (`Space`)**, Jump to Start (`Home`), Jump to End (`End`).
- **Live on Droid toggle:** `OFF` previews in browser (native audio only); `ON` runs on the droid via `/api/sequences/preview`.
- **Random pattern control** *(shown when a sequence has randomized clips)*: Toggle **`Fresh random`** / **`Same pattern`** (locks previews to repeat the exact same roll; click **`New Roll`** to pick a new one).
- **Tools:** **Select / Move (`V`)** (drag clips, resize servo/group edge) and **Track Select Forward (`A`)** (ripple-shift everything from that point forward).
- **Snap** (`50 ms` grid + playhead snap), **`+ Loop`**, **Zoom (`25–260 px/s`)**, **Fit**.

## Clip Types & Servo Group Randomization

Clip types: `audio_native`, `audio_hcr` (Ch A/B), `audio_emote`, `servo` (easing: `linear`, `ease-in`, `ease-out`, `ease-in-out`, `bounce`), `servo_group`, `dome`, `servo_op` (Home/Relax), `capi`, `serial`.

On **`servo_group`** clips, pick a **Randomize** mode:

| Mode | Behavior |
| --- | --- |
| **Off (All / Wave)** | Moves all members together (`0 ms` skew) or waves through them in group order (`Wave Stagger ms`). |
| **Random Subset** | Shuffles unlocked members, picks `N` (`0` = all), random target in `[Min %, Max %]`, random stagger `[Min, Max ms]`, optional slow-drift max duration. |
| **Random Flutter** | Repeatedly opens random non-repeating members to `[Open Min %, Open Max %]` and closes to `Closed %` at `Pulse Speed (ms)` for the **clip's dragged duration**. |

## Lifecycle Options & Saving

- **Auto-pause dome** — pauses random dome while running, resumes after.
- **Home on stop** — homes CAPI servos on early user stop.
- **Relax on end** — relaxes CAPI servos on normal finish.
- **On-stop sequence** — runs a cleanup sequence on early user stop.
- **Phone Cue Sheet:** Mobile defaults to a tappable chronological step list with **Mini Timeline** toggle and **`+ Add Step`**.
- **Explicit Save (`Ctrl/Cmd+S`):** No auto-save — leaving with unsaved changes prompts **Cancel**, **Discard Changes**, or **Save Changes**.
