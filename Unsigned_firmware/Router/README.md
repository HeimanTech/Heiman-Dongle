# Zigbee Router

Standalone Zigbee Router firmware. Unlike the NCP/RCP builds, this is **not** a
host-facing serial radio: the dongle runs the Zigbee PRO router role entirely
on-device and does not expose its UART for end-user use. There is no EZSP or
Spinel host interface — the serial port is reserved for internal bring-up and
debugging only.

Because the serial port is not a user interface, the `{baudrate}` and `{flow}`
tokens from the standard naming convention do not apply to Router images; their
file names carry only `{stack}-{version}-{date}`. If a serial interface is
needed, build custom firmware that enables it — see
[Custom firmware](../../../README.md#custom-firmware) in the top-level README.

Builds:

- [router_10_20261209](router_10_20261209/README.md) — Zigbee Router, V10
