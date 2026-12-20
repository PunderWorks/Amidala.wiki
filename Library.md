# Library

Path: `/config/library`

The command library lists boards and devices that Amidala knows commands for. The [Command Builder](Commands#command-builder) and the [Sequence Builder](Sequences)'s Asset Bin build properly formatted commands from it. This page chooses which devices appear in those pickers.

> **Coming from Gadgets?** The Gadgets page was replaced by the Library in firmware **2.0.1**, and the **Gadgets** tab on [Droid Control](Droid-Control) went with it.
> - **Uppity Spinner** periscope commands are now a Library device. Build them on [Commands](Commands) like any other command.
> - Commands you put in gadget slots are still ordinary saved commands on [Commands](Commands). Star one as a **Favorite** to put it on Droid Control, or map it to a controller button.
> - Old `/config/gadgets` links open this page. Backups that contain `gadget=` lines still restore.

## Library Devices

Each device has a checkbox, and changes save as soon as you click.

| Control | What it does |
| --- | --- |
| **Checkbox** | Checked devices appear in the Command Builder and the Asset Bin. Unchecked devices are hidden there to cut clutter. |
| **`N cmds`** | How many commands the library has for that device. |
| **Detected** | Amidala's settings show this hardware is set up, so the Command Builder lists the device first. See [Detected devices](#detected-devices). |
| **Enable All / Disable All** | Check or uncheck every device at once. |

Unchecking a device changes no command. Saved commands and sequence steps that use it keep working, and can still be edited: opening one shows its device even when that device is unchecked. Unchecked devices stay hidden even with **Show all devices** ticked in the Command Builder.

The unchecked devices are kept in the `liboff` setting (comma-separated device IDs, e.g. `liboff=flthyhp,psipro`), so they're included in a `config.txt` [backup](Backup-and-Restore).

## Devices

| Device | ID | Commands | Notes |
| --- | --- | :---: | --- |
| **Maestro on Amidala's port** | `amidala` | 6 | A Pololu Maestro on Amidala's own serial port ([Serial & I²C](Serial-and-I2C)). Leave the device number out to use the one set there. |
| **Dome drive** | `dome` | 8 | `AM,DOME,...`. Needs a RoboClaw dome. Nothing moves while the e-stop, a power stop or switched-off dome motors hold it. |
| **Sounds** | `sounds` | 6 | `AM,AUDIO,...`. Volume, mute and stop work on whichever audio board is set. Playing a sound by name needs Amidala's own player (full V2). |
| **Sequences** | `sequences` | 2 | `AM,SEQ,...`. Start or stop a saved [sequence](Sequences). |
| **I2C device** | `i2c` | 2 | Sends a text string or byte to an I²C address. Enable I²C on [Serial & I²C](Serial-and-I2C) first. |
| **AstroPixels** | `astropixels` | 15 | AstroPixelsPlus firmware: Marcduino commands on its Serial2 header at 9600 baud. |
| **FlthyHP holoprojectors** | `flthyhp` | 13 | Serial at 9600 baud. The optional `\|seconds` runs a command for that long. |
| **PSI Pro** | `psipro` | 7 | Front and rear PSI, JawaLite commands. Direct serial (`4T6\|20`) or with the MarcDuino `@` prefix (`@4T6\|20`). I²C addresses 22 (front) and 23 (rear). Avoid EEPROM-saving commands (`0P`/`1P`/`2P`) in startup routines. |
| **WCB** | `wcb` | 24 | Wireless Communication Board, with its default command character `;`. **On WCB** sends the command to another WCB on the mesh. |
| **RGB-DPL panel lights** | `rgbdpl` | 5 | RGB data panel and CBI lighting over the WCB mesh. Leave **On WCB** blank to send locally. |
| **Periscope lifter** | `periscope` | 6 | Marcduino-style periscope lifter. |
| **Uppity Spinner periscope** | `uppity` | 17 | Lift, rotate, spin, random moves, light kit modes, stored sequences, emergency stop, and the `#` setup commands (Calibrate, Random aggressiveness, Lifter motor profile, Restart). Speed is optional, 1–100. |

The Amidala devices (Dome drive, Sounds, Sequences) run on Amidala when a button or saved command sends them. Another board can also send them over the main serial port, the WCB mesh or CAN (see the `AM,...` reference on [Monitor](Monitor)).

Commands that registered CAPI boards advertise are listed in the Command Builder too, under **Boards** in the Asset Bin. They come from the boards themselves ([Network & CAN](Network-and-CAN)), not from this list, so this page doesn't switch them off.

## Detected Devices

| Device | Detected when |
| --- | --- |
| Dome drive | Dome hardware is **RoboClaw** |
| Sounds | An audio board is set ([Audio](Audio-Settings)) |
| Maestro on Amidala's port | A Maestro port is set ([Serial & I²C](Serial-and-I2C)) |
| I2C device | I²C is enabled |
| WCB | The main serial port isn't taken by the Maestro, or the WCB mesh is on |

## See Also

- [Commands](Commands): saved commands and the Command Builder
- [Sequences](Sequences): the Asset Bin's **Library** tab
- [Droid Control](Droid-Control): Favorites
