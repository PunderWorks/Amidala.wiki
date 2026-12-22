# Network & CAN

Path: `/network` *(polls every `2 s`)*

Discover and route daughter boards via **CapabilitiesAPI (CAPI)** and manage the **DroneCAN / PunderCAN** bus on V2 and V2 Lite.

## CapabilitiesAPI (CAPI) Daughter Boards

- Click **Find boards** to scan main serial, WCB mesh, and CAN bus (tracks up to `12` boards).
- Table shows ID, name/type, capabilities (`servos`, `commands`, `Wi-Fi update`, `CAN update`), firmware, link, and status.
- **Actions:** **Register** (saves to `config.txt` as `capiboard=`), **Re-read**, **Forget**. Registered boards are pinged every `30 s` and auto-re-read on firmware/settings change.
- **Warnings:** Flags duplicate board IDs and command prefix clashes (clashed prefixes are held back until resolved).

### Command Routes

Lists active command prefixes declared by registered boards. Matching is case-sensitive prefix match — **longest prefix wins**. `AM,...` commands always run locally. Unmatched pieces fall through to WCB mesh or main serial.

## DroneCAN / PunderCAN Bus

Runs at **`1 Mbit/s` (`80%` sample point)** via the onboard TCAN334G transceiver. Fit the `TERM` jumper only on the two physical ends of the CAN bus.

| Setting | Key | Notes |
| --- | --- | --- |
| **CAN** | `can` | On / Off |
| **Amidala's node ID** | `cannode` | `1–125` |

- **Live status:** Bus state + TX/RX frame counts, self node state, **10 Hz Motion Permit** state (`drive`, `dome`, `body`, `other` — see [Safety](Safety)), and fault warnings (`bus off`, `ID conflict`, unacked TX).
- **Boards on the bus:** Shows node ID, friendly board name, firmware/hardware version, health, and uptime.
- **DroidCANBridge boards** (node IDs `70–99`) also show their profile, baud and label, what Amidala has sent each one, and a **Try a DroidCANBridge** box. See [DroidCANBridge](DroidCANBridge).
- **Manual overrides (CAN):** Up to `8` routes (`canroute1–8`, `<node 1–127>,<prefix>`) taking priority over CAPI prefixes.
- **Board firmware (CAN OTA):** Upload a daughter board `.bin`, check matching board/hardware range, and click **Update** on an online node. Tracks progress and locks Amidala reboot/OTA while confirming.
