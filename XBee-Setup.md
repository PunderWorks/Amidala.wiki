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

Each XBee Pocket Controller has its own XBee module that needs to be configured as a router (not coordinator). Stealth controllers directly wire the various buttons into the Xbee module and otherwise has no MCU. So you'll need to do additional configuration to make them functional.

**For XBee 2 Pro modules**

Amidala does require XBee 3 modules, but Stealth controllers can work with older XBee 2 modules or XBee 3 modules. If you're using your pre-configured XBee 2 pro modules that were already set up with your existing Stealth controllers, you'll need to force them to forget and join the new network.

1. Make sure Amidala is powered on so the coordinator is active.
2. Remove the XBee from the pocket controller and insert into an [XBee Explorer USB](https://www.sparkfun.com/sparkfun-xbee-explorer-usb.html).
3. In Digi XBee Studio, Ensure the PAN ID is set and matches Amidala's PAN ID.
4. In Digi XBee Studio, Trigger the leaving of the prior network and rejoining of the new network.
5. Wait for it to connect to the new PAN ID network.
6. Take note of the SL (Serial Low) value. This will need to be added to Amidala in the Connectivity settings for which controller it is.
7. Re-insert the module into your controller.
8. Repeat with second controller XBee Module.

You should be all set for the Xbee 2 Pro modules.

**For XBee 3 Pro modules**

1. Make sure Amidala is powered on so the coordinator is active.
2. Remove the XBee from the pocket controller and insert into an [XBee Explorer USB](https://www.sparkfun.com/sparkfun-xbee-explorer-usb.html).
3. Download the [XBee Stealth Profile](https://github.com/thePunderWoman/Amidala/blob/main/xbee/stealth-profile.xpro) provided in the repo.
4. In Digi XBee Studio, Apply the downloaded profile to the module.
5. In Digi XBee Studio, Ensure the PAN ID is set and matches Amidala's PAN ID.
6. Apply all settings and let the module connect to the PAN ID network.
7. Take note of the SL (Serial Low) value. This will need to be added to Amidala in the Connectivity settings for which controller it is.
8. Re-insert the module into your controller.
9. Repeat with second controller XBee Module.

You should be all set for the Xbee 3 Pro modules.

---

### Pairing in the Web UI

Once both modules are programmed with matching PAN IDs, go to **Connectivity** in the web UI. The XBee addresses of connected controllers will appear there, and you can assign which controller is Drive and which is Dome.

See [Connectivity](Connectivity) for details.
