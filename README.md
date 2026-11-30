<img src="img/Heiman%20log.png" alt="Heiman" width="280">

# Heiman Dongle Firmware

Prebuilt firmware for the Heiman USB Zigbee/Thread dongle, built on the
Silicon Labs EFR32MG21A020F768IM32 module (768 kB flash, 64 kB RAM, +20 dBm PA).

`Unsigned_firmware/` holds raw `.gbl` images straight from the build pipeline —
internal testing and signing input only. `Signed_firmware/` holds the same
images after production signing with the Heiman image key; those are the
release artifacts for end users and mass production.

```
Signed_firmware/
├── README.md
├── Router/                 Zigbee Router (to be added)
├── Thread/                 Thread RCP, signed (to be added)
└── ZigbeeAndThread/        combined Zigbee + Thread (to be added)

Unsigned_firmware/
├── README.md
├── Zigbee/
│   ├── README.md           Zigbee NCP overview (EZSP)
│   └── ncp_7.5.0_20261126/
├── Thread/
│   ├── README.md           Thread RCP overview (Spinel)
│   └── ot_2.4.6_20261126/
├── Router/                 reserved
└── ZigbeeAndThread/        reserved
```

Each build folder contains a README with the exact stack configuration of that
build. Stack parameters can change between versions — check the README next to
the `.gbl` you plan to flash.

## Pinout and UART (shared by all builds)

<img src="img/dongle-hardware.png" alt="Heiman USB dongle: setting button and power LED" width="540">

Physical layout: the **setting button** enters the Gecko Bootloader, and the
**power LED** is the status LED. GPIO mapping is in the pin table below.

| Function | Pin | Notes |
| -- | -- | -- |
| UART TX (MCU → host) | PB01 | to host RX |
| UART RX (host → MCU) | PB00 | to host TX |
| UART CTS / RTS | PD03 / PD04 | hardflow builds only |
| Setting button | PA00 | active low; bootloader entry — free GPIO in custom firmware (see below) |
| LED | PC00 | active low; blinks 5×100 ms on power-up, then off |
| SWV trace | PA03 | Serial Wire Viewer, optional |

| UART parameter | Value |
| -- | -- |
| Port | USART0, 8-N-1 |
| Baud rate | 460800 (default) or 115200 — per file name |
| Flow control | `hardflow` uses CTS/RTS; `noflow` needs only TX/RX |
| Oversampling | 4x (required for 460800 baud) |

### Choosing baud rate and flow control

The baud rate and flow control are baked into the image, and the host serial
port must be configured to the same values — a mismatch shows up as garbled
frames or a silent NCP.

**Baud rate** — how fast data moves between dongle and host:

| Baud rate | Use when | Trade-off |
| -- | -- | -- |
| 460800 | Default choice. Recommended for most setups | Needs a host serial port that supports it (virtually all USB-serial adapters do) |
| 115200 | Older hosts, marginal wiring, or UART paths that prove unstable at 460800 | Lower throughput and more latency; on large Zigbee networks with heavy traffic this can become the bottleneck |

**Flow control** — how the host and dongle avoid overrunning each other's
receive buffers:

| Flow control | Wiring | Use when |
| -- | -- | -- |
| `hardflow` | 4 wires (TX, RX, CTS, RTS) | Recommended whenever the extra lines are wired. CTS/RTS handshaking pauses the sender before its peer's buffer overflows, which matters under bursty traffic on large networks |
| `noflow` | 2 wires (TX, RX only) | Simple 2-wire designs and small-to-medium networks. Without handshaking, frames can drop when the receiving side is busy — at 460800 the risk is higher |

Rule of thumb: **460800 + `hardflow`** if the host provides CTS/RTS;
**115200 + `noflow`** for minimal 2-wire hardware. Any combination works —
just keep host and firmware consistent.

The power-up LED blink applies to every build — no blink means the image or
bootloader is not running. After boot, LED behavior is firmware-specific:
Zigbee NCP builds expose it to the host via XNCP (see the build README);
Thread RCP builds leave it off.

## Naming

One directory per stack version and build date, `{category}/{stack}_{version}_{builddate}/`,
e.g. `Unsigned_firmware/Zigbee/ncp_7.5.0_20261126/`.

Image files follow `{stack}-{version}-{baudrate}-{flow}-unsinged-{date}.gbl`:

| Token | Values |
| -- | -- |
| `stack` | `zigbee-ncp`, `thread`, `zigbee-router`, `zigbee-thread` |
| `version` | stack version without dots, per stack: `750` = EmberZNet 7.5.0, `246` = OpenThread 2.4.6 |
| `baudrate` | `460800`, `115200` |
| `flow` | `hardflow` (CTS/RTS) or `noflow` |
| `unsinged` | historical spelling, kept as-is in all filenames |
| `date` | build date, `YYYYMMDD` |

Example: `zigbee-ncp-750-460800-hardflow-unsinged-20261126.gbl`.

Roadmap: Zigbee Router and combined Zigbee+Thread builds, signed counterparts
of every image, further baud rates if needed. New builds must follow the
naming above.

## Flashing

The dongle is a USB stick: its USB connector goes straight to the host and
exposes the module UART as a virtual COM port. No case opening, wiring, or
external programmer is needed — firmware download and testing run entirely
over USB.

1. Plug the dongle into a USB port and open the COM port.
2. Hold the setting button (PA00, active low) to enter the bootloader, then
   send the `.gbl` image with XMODEM-128 "upload gbl". The Gecko Bootloader (UART
   XMODEM variant for EFR32MG21) is preinstalled and stays intact across
   firmware updates.
3. When a Zigbee NCP update changes stack table sizes, format NVM3 and
   recreate the Zigbee network, then re-pair all devices.

## Custom firmware

The images in this repository are not the only option — any firmware you
develop for the EFR32MG21A020F768IM32 can be loaded and tested on the dongle
the same way:

* Build your application as a Gecko Bootloader upgrade image (`.gbl`) and
  upload it over USB with XMODEM-128, exactly like the prebuilt images.
* Keep the bootloader flash region untouched in your build — overwrite it and
  the dongle can no longer be updated over USB.
* The setting button (PA00) is yours to use: the bootloader only reads it at
  boot, so in normal firmware — for example a self-written Zigbee Router
  build — it can serve as a general-purpose function button (pairing reset,
  mode switch, etc.).
* If your custom firmware is a Zigbee NCP or Thread RCP, follow the pinout
  and UART settings above so it stays compatible with common host software
  (EZSP hosts, `ot-br-posix` / `ot-daemon`, etc.).
* The power-up LED blink on PC00 is a quick sanity check for any build —
  five 100 ms blinks means the image booted.
