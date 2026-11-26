# Unsigned Firmware

Raw (unsigned) Gecko Bootloader upgrade images (`.gbl`) produced directly by
the build pipeline. They are intended for internal development, bench testing,
and as input to the image-signing process. The signed production versions are
published under `Signed_firmware/`.

## Current Builds (2026-11-26)

| File | Stack | Variant |
| -- | -- | -- |
| `Zigbee/ncp_7.4.6_20261126/zigbee-ncp-446-460800-hardflow-unsinged-20261126.gbl` | Zigbee NCP (EmberZNet 7.4.6) | hardware flow control |
| `Zigbee/ncp_7.4.6_20261126/zigbee-ncp-446-460800-noflow-unsinged-20261126.gbl` | Zigbee NCP (EmberZNet 7.4.6) | no flow control |
| `Thread/ot_2.4.6_20261126/thread-446-460800-hardflow-unsinged-20261126.gbl` | Thread RCP (OpenThread 2.4.6) | hardware flow control |
| `Thread/ot_2.4.6_20261126/thread-446-460800-noflow-unsinged-20261126.gbl` | Thread RCP (OpenThread 2.4.6) | no flow control |

All images are built for **460800 baud 8-N-1** on USART0 (TX PB01 / RX PB00,
CTS PD03 / RTS PD04) of the EFR32MG21A020F768IM32 module.

## Adding New Builds

Additional variants will be added over time: **115200 baud** builds,
`hardflow` / `noflow` pairs for each baud rate, and their signed production
counterparts. Every new image must follow the naming convention and be placed
in a `{stack}_{version}_{builddate}/` directory — see
[the naming convention in the top-level README](../README.md#file-naming-convention).

See the README in each subdirectory for the firmware overview, and the README
inside each build directory for the exact configuration of that build:
* [`Zigbee/README.md`](Zigbee/README.md) — Zigbee NCP overview
* [`Zigbee/ncp_7.4.6_20261126/README.md`](Zigbee/ncp_7.4.6_20261126/README.md) — this build's stack configuration
* [`Thread/README.md`](Thread/README.md) — Thread RCP overview
* [`Thread/ot_2.4.6_20261126/README.md`](Thread/ot_2.4.6_20261126/README.md) — this build's UART settings
