# Serial & I²C

Path: `/config/serial-ports`

Assigns Amidala's three hardware UARTs, serial formatting, DroidPowerSense links, Pololu Maestro direct control, and I²C bus.

## Hardware UARTs (V2 & V2 Lite)

All ports use JST-XH 4-pin headers (`GND`, `3.3 V`, `TX`, `RX`, 5 V-safe RX).

| Silkscreen | Firmware | Monitor Tag | Purpose |
| --- | --- | --- | --- |
| **Serial 3** | UART0 (`Serial0`) | `S3` | Fixed main serial out (WCB / body / HCR), unless claimed by Maestro |
| **Serial 1** | UART1 (`Serial1`) | `S1` | Reassignable (motor link, DPS power board, or Maestro) |
| **Serial 2** | UART2 (`Serial2`) | `S2` | Reassignable (motor link, DPS power board, Maestro, or AUX) |

## Serial Ports (Motor Links)

Shown only when the compiled drive/dome uses serial. **Restart required.**

| Setting | Key | Options | Default |
| --- | --- | --- | --- |
| **Dome Drive Serial Port** | `domeserialport` | `serial1`, `serial2` | `serial1` (RoboClaw) / `serial2` (Sabertooth) |
| **Drive Serial Port** | `driveserialport` | `serial1`, `serial2` | `serial2` |

- **Auto-swap:** If both motors use serial, picking the other motor's port swaps them automatically.
- **No swap with DPS/Maestro:** Ports held by a Power Board or Maestro are hidden until freed.

## Serial Settings

| Setting | Key | Options / Range (Default) | Applies |
| --- | --- | --- | --- |
| **Baud Rate** | `serialbaud` | `300–115200` (`9600`) | Restart |
| **Delimiter** | `serialdelim` | Single ASCII char (`:`) | Live |
| **End of Line** | `serialeol` | `10` LF, `13` CR *(default)*, `0` CRLF | Live |
| **Enable Serial 2** | `auxserial3` | On / Off *(default Off)* — forces UART2 on at `serialbaud` | Restart |

## Power Boards (DroidPowerSense)

Slots `1` and `2` — all apply **live**, never swap.

| Setting | Key | Options / Range (Default) |
| --- | --- | --- |
| **Power Board 1/2 Serial Port** | `dpsport1` / `dpsport2` | `none`, `serial1`, `serial2`, `wcb` *(via `Serial 3`)* |
| **Baud Rate** *(direct serial)* | `dpsbaud1` / `dpsbaud2` | `9600–1000000` (`115200`) |
| **WCB Port** *(WCB)* | `dpswcb1` / `dpswcb2` | Max 6 chars (e.g. `S1–S5`, `W2S3`) |

## Maestro (Direct Serial)

All apply **live**, never swap.

| Setting | Key | Options / Range (Default) |
| --- | --- | --- |
| **Maestro Serial Port** | `maestroport` | `none`, `serial1`, `serial2`, `main` *(`Serial 3`)* |
| **Baud Rate** | `maestrobaud` | `300–200000` (`9600`) |
| **Device Number** | `maestrodev` | `0–127` (`12`) |

> Assigning Maestro to `main` (`Serial 3`) dedicates that port to Maestro only and blocks HCR audio and WCB-routed DPS links.

Commands: `MA,sub,<n>`, `MA,stopScript`, `MA,goHome`, `MA,setTarget,<ch>,<q_us>`, `MA,setSpeed`, `MA,setAccel`, or `MA<dev>,...`.

## I²C

All apply **live**.

| Setting | Key | Range (Default) | Notes |
| --- | --- | --- | --- |
| **Enable I²C Bus** | `i2cenable` | On / Off *(default Off)* | `100 kHz`, 3.3 V Qwiic-order JST-XH 4-pin header (`GND, 3.3V, SDA, SCL`). Unlocks `AM,I2C,...` commands. |
| **This Board's Address** | `myi2c` | `0–100` (`0`) | Shown when enabled. |

> **V2 Lite note:** V2 Lite omits the physical I²C header; these keys remain in config for portability.
