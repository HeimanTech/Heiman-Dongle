# Unsigned Firmware

Raw `.gbl` images straight out of the build pipeline — for internal testing and
as signing input. Signed production versions live in `Signed_firmware/`.

## Builds — 2026-11-26

Zigbee NCP, EmberZNet 7.5.0 ([build README](Zigbee/ncp_7.5.0_20261126/README.md)):

```
Zigbee/ncp_7.5.0_20261126/
├── zigbee-ncp-750-460800-hardflow-unsinged-20261126.gbl
├── zigbee-ncp-750-460800-noflow-unsinged-20261126.gbl
├── zigbee-ncp-750-115200-hardflow-unsinged-20261126.gbl
└── zigbee-ncp-750-115200-noflow-unsinged-20261126.gbl
```

Thread RCP, OpenThread 2.4.6 ([build README](Thread/ot_2.4.6_20261126/README.md)):

```
Thread/ot_2.4.6_20261126/
├── thread-246-460800-hardflow-unsinged-20261126.gbl
├── thread-246-460800-noflow-unsinged-20261126.gbl
├── thread-246-115200-hardflow-unsinged-20261126.gbl
└── thread-246-115200-noflow-unsinged-20261126.gbl
```

Zigbee Router, V10 ([build README](Router/router_10_20261209/README.md)):

```
Router/router_10_20261209/
└── zigbee-router-10-20261209.gbl
```

All NCP/RCP images use USART0 (TX PB01 / RX PB00, CTS PD03 / RTS PD04), 8-N-1.
The Router build does not expose its UART to the host — see
[Router/README.md](Router/README.md).
Firmware overviews: [Zigbee](Zigbee/README.md), [Thread](Thread/README.md),
[Router](Router/README.md).

Verify downloads against `checksums.txt` (SHA256): `sha256sum -c checksums.txt`.
Per-image MD5, SHA256, and file size are also available in
[`firmware-manifest.json`](firmware-manifest.json) for scripted verification.

## Adding builds

Coming next: combined Zigbee + Thread, and signed counterparts of the images
above. Follow the naming convention in the top-level README and place each
image in a `{stack}_{version}_{builddate}/` directory with its own README.
Router images omit the `{baudrate}` and `{flow}` tokens, since the Router
build has no host-facing serial interface.
