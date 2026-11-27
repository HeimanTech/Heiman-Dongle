# Zigbee NCP

EmberZNet NCP coordinator firmware. The dongle runs the Zigbee PRO stack and
talks EZSP (EmberZNet Serial Protocol) to the host over UART; network
formation, pairing and device management all happen host-side.

Stack parameters can change between versions, so check the README inside the
build folder before flashing.

Builds:

- [ncp_7.4.6_20261126](ncp_7.4.6_20261126/README.md) — EmberZNet 7.4.6,
  EZSP v13 (0x0D)
