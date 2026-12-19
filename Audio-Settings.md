# Audio

Path: `/config/audio`

Configures Amidala's audio backend, boot volumes, emotes, and ambient random sounds (Muse). To browse, play, or upload sounds, open [Sounds](Sounds).

## Hardware

| Setting | Key | Values (Default) | Applies | Notes |
| --- | --- | --- | --- | --- |
| **Audio Board** | `audiohw` | `hcr` *(default)*, `native` *(V2 only)*, `none` | Live | Switches backend and reloads sections. `native` is rejected on V2 Lite. `hcr` is blocked while Maestro owns the main serial port. |
| **Serial Configuration** *(HCR)* | `hcrlink` | `0` Serial *(default)*, `1` WCB Native | Live | `0` sends raw `<...>` frames; `1` wraps as `;H,RAW,<frame>` for a WCB (fw 6.1.0+) hosting HCR. |

## Volume

| Setting | Key | Range (Default) | Applies | Notes |
| --- | --- | --- | --- | --- |
| **R2 Sounds Volume** | `volume` | `0–100%` (`50`) | Restart | Boot volume for HCR Voice or Native player. Presets: Mute / 50% / 100%. |
| **Channel A Volume** *(HCR)* | `volumeChA` | `0–100%` (`50`) | Restart | Boot volume for HCR Ch A (WAVs). |
| **Channel B Volume** *(HCR)* | `volumeChB` | `0–100%` (`50`) | Restart | Boot volume for HCR Ch B (WAVs). |
| **Volume Wheel** *(HCR)* | `volumewheel` | `0` Global *(default)*, `1` Voice, `2` Ch A, `3` Ch B | Live | Channel(s) controlled by controller volume wheel. |
| **Alt+Wheel** *(HCR)* | `altvolumewheel` | `0` Same as wheel *(default)*, `1` Voice, `2` Ch A, `3` Ch B | Live | Channel(s) adjusted while Alt is held. |

*(Live volume changes from wheels, [Droid Control](Droid-Control), or `AM,AUDIO,VOL` do not overwrite the boot defaults.)*

## HCR Emotes & Playback

| Section | Setting | Key | Options / Range (Default) | Applies |
| --- | --- | --- | --- | --- |
| Startup Emote | **Emotion / Level** | `startupem` / `startuplvl` | Happy, Sad, Mad, Scared, Overload (`0`) / Moderate (`0`), Strong (`1`) | Restart |
| Ack Emote | **Emotion / Level** | `ackem` / `acklvl` | Same options (defaults: Happy, Moderate) | Live |
| Sound Playback | **Startup Sound** | `startup` | On (`y`) / Off (`n`) *(default On)* | Restart |
| Sound Playback | **Random Sounds** | `rndon` | On / Off *(default On)* | Restart |
| Sound Playback | **Random Min / Max Delay** | `mindelay` / `maxdelay` | `0–1000 s` (`60` / `120`) | Restart *(live for post-sequence wait)* |
| Sound Playback | **Pause Muse During Sequences** | `seqpausemuse` | On / Off *(default On)* | Live |
| Sound Playback | **Ack Sounds** | `ackon` | On / Off *(default Off)* | Live |

When **Pause Muse During Sequences** is on for HCR, Amidala pauses muse if it was active, then waits a random `mindelay–maxdelay` after the sequence ends before re-enabling it (avoiding HCR's immediate chirp).

## Native Random Sounds *(V2 Only)*

| Setting | Key | Options / Range (Default) | Applies | Notes |
| --- | --- | --- | --- | --- |
| **Random Sounds** | `rndon` | On / Off *(default On)* | Live | Enables ambient SD playback (never repeats back-to-back). |
| **Play From** | `musefolder` | Any sound (`""`) or 1-level `/sounds` folder | Live | Limits random picks to one folder. |
| **Min / Max Delay (s)** | `mindelay` / `maxdelay` | `0–1000 s` (`60` / `120`) | Live | Wait range between random sounds. |
| **Pause Muse During Sequences** | `seqpausemuse` | On / Off *(default On)* | Live | Holds random sounds while a sequence runs (if muse was on). |
