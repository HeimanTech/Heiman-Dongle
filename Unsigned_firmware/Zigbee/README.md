# Zigbee NCP Firmware

Silicon Labs EmberZNet NCP Zigbee Coordinator firmware communicating with the
host over UART using EZSP (EmberZNet Serial Protocol). The dongle runs the
Zigbee PRO stack; network formation, pairing, and device management are
performed by the host application.

Each build directory (`{stack}_{version}_{builddate}/`) contains its own
README with the exact stack configuration parameters of that build — stack
parameters can differ between versions, so always check the README next to
the `.gbl` file you intend to flash.

Builds available:

* [`ncp_7.4.6_20261126/`](ncp_7.4.6_20261126/README.md) — EmberZNet 7.4.6
  (EZSP v13 / 0x0D), built 2026-11-26
