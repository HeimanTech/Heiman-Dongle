# Heiman Zigbee/Thread Dongle Firmware

Firmware images for the Heiman USB Zigbee/Thread dongle family, built on
Silicon Labs **EFR32MG21A020F768IM32** modules (768 kB flash, 64 kB RAM,
Cortex-M33, +20 dBm PA).

This repository is organized by firmware type and signing status. Stack
configuration differs between firmware versions, so each build directory
contains its own README with the exact parameters of that build.

```
Signed_firmware/                    Production firmware signed with the Heiman image key
├── README.md
├── Router/                         Zigbee Router builds (planned)
├── Thread/                         Thread RCP builds, signed (planned)
└── ZigbeeAndThread/                Combined Zigbee + Thread builds (planned)

Unsigned_firmware/                  Raw (unsigned) builds for internal testing and signing
├── README.md
├── Zigbee/
│   ├── README.md                   Zigbee NCP firmware overview (EZSP)
│   └── ncp_7.4.6_20261126/         Build-specific config: README.md + .gbl images
└── Thread/
    ├── README.md                   Thread RCP firmware overview (Spinel)
    └── ot_2.4.6_20261126/          Build-specific config: README.md + .gbl images
```

## Signed vs. Unsigned firmware

* **Unsigned** builds are raw Gecko Bootloader upgrade images (`.gbl`)
  produced directly by the build pipeline. They are intended for internal
  development, bench testing, and as input to the signing process.
* **Signed** builds are the same images after being signed with the production
  image key. These are the official release artifacts for end users and mass
  production. Signed images for each category will be added to
  `Signed_firmware/` as they become available.

## GPIO Pinout (for DIY / custom host integration)

| Function | Pin | Notes |
| -- | -- | -- |
| UART TX (MCU → host) | **PB01** | Connect to host RX |
| UART RX (host → MCU) | **PB00** | Connect to host TX |
| UART CTS | **PD03** | Used only by `hardflow` builds |
| UART RTS | **PD04** | Used only by `hardflow` builds |
| Button | **PA00** | Active **LOW**; bootloader GPIO activation (enter bootloader / firmware update) |
| LED | **PC00** | Active **LOW**; status LED, controllable from the host on Zigbee NCP builds (custom XNCP frames). Power-on: blinks 5 × 100 ms, then off |
| SWV debug trace | **PA03** | Serial Wire Viewer output, optional |

Default host UART setting: **460800 baud, 8-N-1** (115200 baud builds planned,
see naming convention). `noflow` builds require only TX/RX wiring; `hardflow`
builds additionally use CTS/RTS.

## File Naming Convention

**Directory naming** — one folder per stack version and build date, under the
matching category:

```
{category}/{stack}_{version}_{builddate}/
```

Example: `Unsigned_firmware/Zigbee/ncp_7.4.6_20261126/`

**File naming** — every `.gbl` image must follow this format:

```
{stack}-{version}-{baudrate}-{flow}-{signed|unsinged}-{date}.gbl
```

| Token | Values |
| -- | -- |
| `stack` | `zigbee-ncp`, `thread`, `zigbee-router`, `zigbee-thread` |
| `version` | Stack version, no dots: `446` = EmberZNet 7.4.6 / OpenThread 2.4.6 |
| `baudrate` | Host UART baud rate: `460800`, `115200` |
| `flow` | `hardflow` (CTS/RTS on PD03/PD04) or `noflow` (TX/RX only) |
| `signed` / `unsinged` | `signed` = production-signed image; `unsinged` = raw build (historical spelling, kept for consistency) |
| `date` | Build date, `YYYYMMDD` |

Example: `zigbee-ncp-446-460800-hardflow-unsinged-20261126.gbl`
(Zigbee NCP, EmberZNet 7.4.6, 460800 baud, hardware flow control, unsigned,
built 2026-11-26).

### Planned variants

The following matrix will be extended over time; every new build must follow
the naming convention above:

| Dimension | Values |
| -- | -- |
| Baud rate | 460800 (current), **115200 (planned)** |
| Flow control | `hardflow`, `noflow` |
| Signing | `unsinged` (current), `signed` (planned) |
| Stacks | Zigbee NCP, Thread RCP, Zigbee Router (planned), Zigbee+Thread combined (planned) |

## Firmware upgrade and recovery procedure

1. Flash the Gecko Bootloader (UART XMODEM, EFR32MG21 target) once.
2. Use "upload gbl" with the XMODEM (128-byte frame) protocol to send the
   `.gbl` firmware file to the device.
3. For Zigbee NCP updates that change stack table sizes, format NVM3 /
   recreate the Zigbee network and re-pair all devices so the new tables
   start from a clean state.

Toolchain: GNU ARM Embedded 12.2.1 (`arm-none-eabi-gcc`); all firmware is
built from Simplicity Studio / SLC projects on Gecko SDK 4.4.6.
