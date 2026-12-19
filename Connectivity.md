# Connectivity

Path: `/config/connectivity`

Manages XBee remotes and local radio settings, Wi-Fi AP, Bluetooth HID gamepads, and the WCB ESP-NOW mesh.

## XBee Remotes & Module

Setup walkthrough: [XBee Setup](XBee-Setup).

### Paired Remotes *(requires restart)*

| Setting | Key | Format | Purpose |
| --- | --- | --- | --- |
| **Right** | `xbr` | 8 hex digits (`SL`) | Drive Pocket remote or Right Snips controller |
| **Left** | `xbl` | 8 hex digits (`SL`) | Dome Pocket remote or Left Snips controller |

### Live XBee Module Panel *(SPI AT commands, saved to XBee NVRAM)*

| Field | Action |
| --- | --- |
| **PAN ID** (`ID`) | Hex ID (`1–16` digits); must match all controllers |
| **Role** (`CE`/`SM`/`NJ`) | Click **Set as Coordinator** if not already coordinator |
| **Joining** (`NJ`) | Coordinator only — click **Keep Open** (`0xFF`) so remotes can join anytime |
| **Encryption** (`EE`) | Shows On/Off; **Turn Off** disables without clearing key |
| **Link Key** (`KY`) | 1–16 chars (`A–Z`, `0–9`, space, `-`); sets key, turns encryption on, mirrors hex to `xbeekey` |

## WiFi Access Point

All Wi-Fi settings require a **restart**.

| Setting | Key | Range / Limits | Default |
| --- | --- | --- | --- |
| **Enable WiFi AP** | `wifion` | On / Off | On (`y`) |
| **SSID** | `wifissid` | Max 32 chars | `amidala` |
| **Password** | `wifipassword` | 8–64 chars | `Astromech` |
| **Channel** | `wifichannel` | `1–13` | `1` |

> **WCB channel rule:** Wi-Fi AP and WCB (ESP-NOW) share one radio. If WCB Client is enabled, pick a fixed channel in **`1–11`** on every board (not `12` or `13`).

## Bluetooth Controller

| Setting | Key | Applies |
| --- | --- | --- |
| **Enable Bluetooth Controller** | `btcontrolleron` | Live |

1. Put your gamepad in pairing mode.
2. Click **Scan** (6 s BLE HID scan).
3. Click **Pair** next to your controller (saves `btaddr` and reconnects on future boots). Use **Forget** to clear.

## WCB Client (Mesh Network)

Connects Amidala to a [WCB](https://github.com/greghulette/WCBClient) ESP-NOW mesh. Status row shows connection state and `Device ID: X of Y`.

| Setting | Key | Range / Notes | Applies |
| --- | --- | --- | --- |
| **Enable WCB Client** | `wcbenable` | On / Off (`n`) | Live on first enable |
| **MAC Octet 2 / 3 (HEX)** | `wcboct2` / `wcboct3` | `00–FF` — must match all WCB boards | Restart if already running |
| **Mesh Password** | `wcbpassword` | Max 39 chars, required | Restart if already running |
| **WCB Quantity** | `wcbquantity` | `0–19` (must be `≥ 1` to join) | Restart if already running |
| **This Device ID** | `wcbid` | `1–19` (or `20` special slot) | Restart if already running |
| **Outbound Destination** | `outboundserial` | `0` Wired (`Serial 3`), `1` WCB Mesh | Live *(falls back to wired if offline)* |

*(Changing any of the 5 mesh identity fields after WCB is already running triggers the shared **Restart Required** banner.)*
