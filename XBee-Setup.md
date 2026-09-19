# XBee Setup

Amidala uses XBee 3 modules for wireless control. The board has a native XBee slot (SPI), so no USB or serial adapter is needed on the droid side.

---

## Supported Modules

Amidala specifically requires **XBee 3** modules with SPI support. The SPI transport is what allows low-latency, reliable communication at the speeds a live droid needs.

Required Modules:
- XBee 3 Pro Zigbee TH Module - [XB3-24Z8UT](https://www.digi.com/products/models/xb3-24z8ut)

> Earlier XBee modules (XBee 2, etc.) use UART and are **not** compatible with the Amidala SPI interface.

---

## Installing the Xbee 3 Module

The recommended Xbee 3 Pro modules come natively installed with the proper firmware. Amidala has native support for configuring the Xbee module to work correctly. Place the Xbee module in the socket, making sure it is properly oriented with the silkscreen on the board.

Once you boot Amidala the first time, there will be an error in the logs letting you know the Xbee is not yet set as coordinator. Navigate to the Connectivity page and scroll to find the Xbee settings. Click the button to set the Xbee as a coordinator. You'll also need to set a unique PAN ID. This ID is what identifies the network that your controllers will connect to. It will have to match your controllers. So come up with an ID that is memorable.

The PAN ID is a 64-bit value ranging from 0 – 0xFFFFFFFFFFFFFFFF. You can put any number within that range in the field to identify this droid. In practice you can use a shorter value, for example 1138 will work fine. Set your PAN ID, and you should be done.

---

## Programming Controllers

### Snips Controllers

1. Insert the Xbee 3 Pro module into the socket.
2. Boot up your Snips Controller
3. Press left up and left down simultaneously for 1 second to open the settings menu.
4. Scroll to "Manage Droids" and press the thumbstick to select.
5. Choose "+ Add New".
6. Give this droid a name, and then enter your PAN ID.
7. Confirm with `[DONE]` and then use the bumper button to navigate back.
8. Then navigate to Switch Droid and select your newly added droid.

You should see a few messages as the controller joins the network and ends with a success message. You are done. Do this with both of your Snips controllers.

Final step: In the controller menu, navigate to Device Info. Take the XBee SL value and enter it in Amidala's Connectivity menu under "XBee Remotes". You can pick whichever is which for left hand or right hand.

### Programming Pocket / Stealth Controllers

Each XBee Pocket Controller has its own XBee module that needs to be configured as a router (not coordinator). Stealth controllers directly wire the various buttons into the Xbee module, and otherwise has no MCU. So you'll need to do additional configuration to make them functional.

1. Remove the XBee from the pocket controller and insert into an [XBee Explorer USB](https://www.sparkfun.com/sparkfun-xbee-explorer-usb.html)
2. In Digi XBee Studio, configure:

| Parameter | Value |
|-----------|-------|
| ID (PAN ID) | **Same PAN ID** as the board module |
| CE | `0` — End device |
| SM | `0` — No sleep (or `1` if battery-operated and the controller supports it) |
| AP | `1` | - This __must__ match Amidala, which requires AP mode 1.
| DH/DL | Set to the address of the Amidala board XBee |

3. Write settings, reinsert into the controller.

---

### Pairing in the Web UI

Once both modules are programmed with matching PAN IDs, go to **Connectivity** in the web UI. The XBee addresses of connected controllers will appear there, and you can assign which controller is Drive and which is Dome.

See [Connectivity](Connectivity) for details.
