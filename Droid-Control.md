# Droid Control

Path: `/droid-control`

Live browser remote for triggering actions, spinning the dome, running sequences, and testing commands.

## Persistent Top Bar

- **Volume slider (`0–100%`)** — live adjustment. HCR builds include a channel selector (**Global**, **Voice**, **Ch A**, **Ch B**).

## Tabs

| Tab | What's Inside |
| --- | --- |
| **Favorites** *(default)* | Grid of starred commands from [Commands](Commands) |
| **Dome** | Red **STOP**, live compass dial (`0°/90°/180°/270°`), **Face Front**, custom angle input, 8 angle presets (`0°–315°`), relative moves (`±45°`, `±90°`), **Toggle Random**, **Toggle Abs-Stick** |
| **Sequences** | Link to [Sequences](Sequences), live running progress + **STOP** banner, saved timeline sequences, and non-hidden saved commands grouped by category |
| **Axes** *(when a board reports axes)* | Live sliders for axes on registered CAPI boards ([Network & CAN](Network-and-CAN)) |
| **Lights** *(when a board reports lights)* | Power, brightness, colour and mode for light zones on registered CAPI boards |
| **HCR** *(HCR only)* | **Toggle Musing** + Happy, Sad, Mad, Scared (`Moderate` / `Strong`) |

> **Looking for these?** Global **E-STOP** is in the top-right header (overlay on Home). **Calibrate Home** is on [Drive Systems](Drive-Systems) → Dome. Audio files are on [Sounds](Sounds).
