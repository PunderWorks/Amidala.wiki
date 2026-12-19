# XBee Setup

Amidala V2 and V2 Lite have a single socketed **XBee 3** slot wired over SPI — no USB adapter is needed on the droid side.

## Supported Board Module

- **XBee 3 Pro Zigbee TH** — [Digi `XB3-24Z8UT-J`](https://www.digi.com/products/models/xb3-24z8ut) (plus a standard **U.FL / MHF1** 2.4 GHz antenna if using the U.FL variant).
- Older XBee 2 modules do not support SPI and cannot be used on the Amidala board itself.

## 1. Set Up Amidala's XBee (Coordinator)

1. Insert the XBee 3 matching the PCB silkscreen and power on Amidala.
2. Open **[Connectivity](Connectivity)** → **XBee Module**.
3. Click **Set as Coordinator**.
4. Set a unique **PAN ID** (hex, e.g. `1138`) — controllers must use the same ID.
5. Click **Keep Open** so controllers can join anytime.
6. *(Optional)* Set a **Link Key** (turns encryption on and saves a copy to `xbeekey`).

## 2. Pair Controllers

### Snips Controllers

1. Boot each Snips controller and hold **Left Up + Left Down** (1 s) for settings.
2. Go to **Manage Droids → + Add New**, enter a name and Amidala's **PAN ID**, and confirm.
3. Go to **Switch Droid** and select your droid to join.
4. Open **Device Info** and copy each controller's **SL** address.

### Pocket / Stealth Controllers

- **XBee 2 Pro:** Insert in an [XBee Explorer USB](https://www.sparkfun.com/sparkfun-xbee-explorer-usb.html), open Digi XBee Studio, match the **PAN ID**, leave/rejoin network, and note **SL**.
- **XBee 3 Pro:** Same Explorer USB + Digi XBee Studio, apply [`stealth-profile.xpro`](https://github.com/PunderWorks/Amidala/blob/main/xbee/stealth-profile.xpro), match the **PAN ID**, let it join, and note **SL**.

## 3. Enter Addresses in Amidala

On **[Connectivity](Connectivity)** → **XBee Remotes**, enter the 8-hex **SL** values for **Right** (Drive / Right Snips) and **Left** (Dome / Left Snips), then **Restart**.
