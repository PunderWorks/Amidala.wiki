# Web Configuration

The Amidala web interface gives you complete control over your droid without needing to touch a config file or a serial console.

---

## Connecting

1. Power on your droid (or just the Amidala PCB)
2. On your phone or laptop, connect to the `Amidala` Wi-Fi network (default; configurable)
3. Open **http://amidala.local** in a browser

If mDNS doesn't resolve, use **http://192.168.4.1** instead.

---

## Pages

| Page | What it covers |
|------|----------------|
| [General Settings](General-Settings) | Serial output, baud rates, failsafe timeouts, and other global settings |
| [Audio Settings](Audio-Settings) | Audio system, volume, sound banks |
| [Dome Drive Configuration](Dome-Drive-Configuration) | Dome motor settings, homing, calibration |
| [Controller Setup](Controller-Setup) | Button mapping for all three layers (short/long/alt press) |
| [Servos](Servos) | Servo channel positions and trim |
| [Pins](Pins) | Reassign the role of any of the board's 11 header pins (digital out, analog in, servo, PPM, hall sensor) |
| [Serial Ports](Serial-Ports) | Reassign which physical UART the dome drive and drive system's serial link each use |
| [Connectivity](Connectivity) | XBee addresses, Wi-Fi password, Bluetooth pairing |
| [Serial Commands](Serial-Commands) | Define and manage serial string templates |
| [Gadgets](Gadgets) | Configure downstream devices that receive serial commands |
| [Droid Control](Droid-Control) | Trigger actions, sounds, emotes, and dome moves live |
| [Serial Monitor](Serial-Monitor) | View outgoing serial traffic and live log |
| [Firmware Update](Firmware-Update) | Flash new firmware wirelessly |
| [Safety](Safety) | E-stop commands, safety timeouts |
| [Droid Status](Droid-Status) | Live status of connected controllers, dome position, and pin states |
