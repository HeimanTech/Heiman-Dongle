# Signed Firmware

Production firmware images signed with the Heiman image key. These are the
official release artifacts for end users and mass production.

## Planned Categories

| Directory | Contents | Status |
| -- | -- | -- |
| `Zigbee/` | Zigbee NCP firmware (EmberZNet), signed | To be added |
| `Router/` | Zigbee Router firmware | To be added |
| `Thread/` | Thread RCP firmware, signed | To be added |
| `ZigbeeAndThread/` | Combined Zigbee + Thread firmware | To be added |

The signed images are functionally identical to the corresponding builds under
`Unsigned_firmware/` (same stack configuration, UART settings, and flow-control
variants); only the Gecko Bootloader image signature differs.

For stack parameters, UART configuration, and build variants, refer to the
READMEs under `Unsigned_firmware/`.
