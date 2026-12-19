# Firmware Update

Path: `/update`

Update Amidala wirelessly over Wi-Fi — no USB cable needed after the first flash.

## Which File to Download?

Every [GitHub Release](https://github.com/PunderWorks/Amidala/releases) ships two files per board/drive/dome combo:

| File | Use For | Saved Settings |
| --- | --- | --- |
| `amidala-<v2\|v2lite>-drive_<drive>-dome_<dome>-ota.bin` | Wi-Fi updates on `/update` | **Preserved** |
| `amidala-<v2\|v2lite>-drive_<drive>-dome_<dome>-factory.bin` | First flash or full reset via [Firmware Installer](https://punderworks.github.io/Amidala/firmware-installer/) | **Erased** |

> V2 and V2 Lite images are **not** interchangeable.

## Wi-Fi Update Steps

1. Join Amidala's Wi-Fi network and open **http://amidala.local/update**.
2. Confirm your **Version** and **Board** (`Amidala V2` or `Amidala V2 Lite`).
3. Choose the matching **`*-ota.bin`** file.
4. Click **Flash Firmware** and leave power on until the board reboots (~30–60 s).

## Built-In Protections

- **Board guard:** Checks the image's embedded app descriptor before activating it. Images for another board or hardware variant (`V2` vs `V2 Lite`) are **always refused** (`409`).
- **Force checkbox:** Only bypasses missing/older descriptors (*"Install anyway if the image doesn't say which board it's for"*) — never bypasses a mismatched board.
- **Auto E-Stop & motion lock:** Blocks uploads while moving or during a CAN board update; automatically engages E-Stop (including WCB/CAN) during upload and resumes on finish or failure.
- **Dual-partition OTA:** Writes to the inactive slot (`ota_0` / `ota_1`); a failed upload leaves the previous firmware intact.

## Release Notes

Release builds embed GitHub Release notes for offline viewing. After any version change, Home displays an **"Updated to vX.Y.Z — See what's new →"** banner linking to `/update#notes` until viewed or dismissed.
