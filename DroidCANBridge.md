# DroidCANBridge

*V2 and V2 Lite, with CAN on.* A **DroidCANBridge** puts a serial device (a PSI Pro, AstroPixels, an HCR Vocalizer, a Pololu Maestro, or anything with a UART) on the CAN bus. Amidala sends text or Maestro moves to it by the bridge's **label**, so the device doesn't need its own serial port on Amidala.

## Setting up a bridge

- Each bridge has a node ID in `70–99`, a **profile** for what's attached (Custom, AstroPixels, PSI Pro, Maestro, HCR Vocalizer), which sets its default baud, and a **label** of up to `32` characters. All three are set on the bridge itself.
- Give every bridge its own label. Labels match without regard to case. A bridge with no label, or one that shares its label with another bridge, gets nothing from Amidala until that's fixed.
- With CAN on, Amidala finds bridges on its own. They're listed on the [Network & CAN](Network-and-CAN) page under **Boards on the bus**, showing profile, baud, format and label. That list also flags a missing or shared label, and says when a bridge is waiting in its bootloader for a firmware update.

## Sending to a bridge

| From | How |
| --- | --- |
| **Sequences** | A **bridge** step (the asset bin's **Bridges** tab): the bridge's label, the text, and a line ending. See [Sequences](Sequences). |
| **Commands** | `AM,BRIDGE,<label>,<text>`, from a button, a saved command, the main serial port, the WCB mesh or CAN. The [Library](Library) lists it under **DroidCANBridge**. |
| **Servos** | A servo of kind **Maestro behind a DroidCANBridge**, picked by label. Moves go as Pololu packets. See [Servos](Servos). |
| **Audio** | **HCR Link → DroidCANBridge** with the bridge's label. See [Audio](Audio-Settings). |
| **Network page** | **Try a DroidCANBridge**: pick a bridge, type text, press **Send**. |

- Text goes to the device exactly as written, then the line ending. **Auto** adds CR, or nothing for an HCR Vocalizer (its `<...>` commands carry their own ends) or a Maestro. A step can choose None, CR, LF or CR LF instead.
- A bridge step's command form offers the devices behind the bridge's profile first (PSI Pro commands for a PSI Pro bridge, say). **Show all devices** lists the rest.
- Maestro moves go only to a bridge whose profile is Maestro or Custom.
- Amidala claims a bridge's port the first time it sends to it, and claims it again if the bridge restarts.

## Replies

Whatever the device sends back shows in the [Monitor](Monitor) as RX lines under the bridge's label, for example `dome-hcr: ...`. A reply ends at CR or LF, or after `100 ms` of silence. Replies arrive only from bridges Amidala has sent to. An HCR on a bridge sends its replies (its WAV list) to Amidala's HCR driver as well.

## When nothing is sent

| Why | Where it shows |
| --- | --- |
| No bridge has that label, or two share it | A step's clip and cue card turn amber, and a banner above the timeline lists the problem. The CAN log shows `not sent: ...`. |
| CAN is off, or the board has no CAN | Same banner. `AM,BRIDGE` answers with the reason. |
| **E-stop** | Nothing goes to any bridge while the e-stop is on, whatever is attached, and text still waiting in Amidala is dropped. That includes an HCR on a bridge. |
| The bridge is still busy | Each bridge buffers `512` bytes in Amidala. Text that doesn't fit is refused and counted. |

The Network page shows, for each bridge, what Amidala has sent it: messages, bytes, refusals, bytes back, and whether Amidala holds its port.
