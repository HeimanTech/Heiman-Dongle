# Zigbee NCP 7.4.6 — Build 2026-11-26

Build: `zigbee-ncp-446-{baudrate}-{flow}-unsinged-20261126.gbl`
(hardflow and noflow variants). Unsigned; the signed production version will
be published under `Signed_firmware/`.

EmberZNet 7.4.6 stack libraries, Gecko SDK Suite 4.4.6, EZSP protocol version
**v13 (0x0D)** — the host application must implement EZSP v13 framing.

## EmberZNet NCP Configuration Parameter Values (this build)

| Configuration Parameter | Value |
| -- | -- |
| `EMBER_MAX_END_DEVICE_CHILDREN` (Child Table Size) | **64** (Zigbee PRO hard limit) |
| `EMBER_PACKET_BUFFER_COUNT` | **250** |
| `EMBER_SOURCE_ROUTE_TABLE_SIZE` | **200** |
| `EMBER_NEIGHBOR_TABLE_SIZE` | **26** |
| `EMBER_ADDRESS_TABLE_SIZE` | **64** |
| `EMBER_KEY_TABLE_SIZE` | **32** |
| `EMBER_BINDING_TABLE_SIZE` | **32** |
| `EMBER_BROADCAST_TABLE_SIZE` | **32** |
| `EMBER_APS_UNICAST_MESSAGE_COUNT` | **32** |
| UART RX buffer | **128** |

## Capacity Notes

* The child table supports **64 directly-connected sleepy end devices** — the
  maximum allowed by the Zigbee PRO stack (`EMBER_MAX_END_DEVICE_CHILDREN`
  cannot exceed 64).
* Additional devices may join the network through mains-powered router
  devices; router children do **not** consume coordinator child table entries.
* The 200-entry source route table and 250-buffer pool support multi-hop
  routing for **100+ devices** in a routed topology.

## UART Settings

| Parameter | Value |
| -- | -- |
| UART | USART0, TX PB01 / RX PB00 |
| CTS / RTS | PD03 / PD04 (`hardflow` builds only) |
| Baud rate | **460800** 8-N-1 (per file name) |
| Flow control | per file name: `hardflow` / `noflow` |
| RX buffer | 128 bytes |

## LED Behavior

| Phase | Indication |
| -- | -- |
| Power-on / reset | LED (green) blinks **5 times at 100 ms intervals** (~1 s), then turns off |
| Running | LED off by default; fully controlled by the host via XNCP commands (SET_LED / CLEAR_LED / STROBE_LED / GET_LED / GET_FREQ / SET_FREQ) |

The power-on blink confirms the firmware booted successfully — if the LED
does not blink at power-up, the image or bootloader is not running.

## Host Integration Notes

* A small UART RX buffer can cause `ERROR_EXCEEDED_MAXIMUM_ACK_TIMEOUT_COUNT`
  under heavy traffic; this build uses a 128-byte RX buffer to avoid it.
* The NCP firmware exposes a sample XNCP extension (manufacturer ID `0xABCD`,
  version `0x1234`) allowing the host to control the status LED (PC00) via
  custom EZSP frames (`ezspCustomFrame`, commands SET/CLEAR/STROBE/GET_LED and
  GET/SET_FREQ).
* Default initial TX power: 19.5 dBm (the host can override it at runtime via
  EZSP `setRadioPower`).
