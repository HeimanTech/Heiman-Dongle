# Zigbee Router V10 — 2026-12-09

Standalone Zigbee Router build. The dongle runs the Zigbee PRO router role
on-device and relays traffic for the network; it does not expose its UART to
the host. Original build artifact: `HS1ZT-E_MG21_Router_V10_20261209.gbl`.

Image: `zigbee-router-10-20261209.gbl`.

Pinout and UART settings are shared across builds — see the
[top-level README](../../../README.md#pinout-and-uart-shared-by-all-builds).

## Serial interface

The serial port is **not** a user interface on this build. It is reserved for
internal bring-up and debugging; do not connect host software expecting an
EZSP/Spinel interface. If a serial interface is needed, write custom firmware
that enables it (see the top-level README's
[Custom firmware](../../../README.md#custom-firmware) section).
