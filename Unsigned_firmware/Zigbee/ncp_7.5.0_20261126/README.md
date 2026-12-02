# Zigbee NCP 7.5.0 — 2026-11-26

EmberZNet 7.5.0. EZSP v13 (0x0D) — the host must implement
v13 framing. Images: `zigbee-ncp-750-{460800,115200}-{hardflow,noflow}-unsinged-20261126.gbl`.

Pinout and UART settings are shared across builds — see the
[top-level README](../../../README.md#pinout-and-uart-shared-by-all-builds).

## Stack configuration

| Parameter | Value |
| -- | -- |
| `EMBER_MAX_END_DEVICE_CHILDREN` | 64 (Zigbee PRO hard limit) |
| `EMBER_PACKET_BUFFER_COUNT` | 250 |
| `EMBER_SOURCE_ROUTE_TABLE_SIZE` | 200 |
| `EMBER_NEIGHBOR_TABLE_SIZE` | 26 |
| `EMBER_ADDRESS_TABLE_SIZE` | 64 |
| `EMBER_KEY_TABLE_SIZE` | 32 |
| `EMBER_BINDING_TABLE_SIZE` | 32 |
| `EMBER_BROADCAST_TABLE_SIZE` | 32 |
| `EMBER_APS_UNICAST_MESSAGE_COUNT` | 32 |
| UART RX buffer | 128 |

Capacity:

- 64 directly-attached sleepy end devices — the Zigbee PRO maximum
- more devices can join through mains-powered routers, which don't consume
  child table entries
- the 200-entry source route table and 250-buffer pool handle 100+ devices
  in a routed topology

## Host notes

- The 128-byte RX buffer avoids `ERROR_EXCEEDED_MAXIMUM_ACK_TIMEOUT_COUNT`
  under heavy traffic — smaller buffers will hit it.
- LED control runs through the XNCP extension (manufacturer ID 0xABCD,
  version 0x1234): custom EZSP frames (`ezspCustomFrame`) with SET_LED /
  CLEAR_LED / STROBE_LED / GET_LED and GET_FREQ / SET_FREQ. Only the
  power-up blink is firmware-generated.
- Initial TX power is 19.5 dBm; the host can change it at runtime via EZSP
  `setRadioPower`. Host stacks often set their own power when forming the
  network (ZHA has historically defaulted to 8 dBm) — check your host's TX
  power setting if range falls short of expectations.
