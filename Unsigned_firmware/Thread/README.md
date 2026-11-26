# Thread RCP Firmware

Silicon Labs OpenThread **RCP** (Radio Co-Processor) firmware. The dongle acts
as a minimal MAC-layer radio controller; the OpenThread core runs on the host
processor (for example, an OpenThread Border Router running `ot-br-posix`),
communicating with the RCP over UART using the **Spinel** protocol, managed by
the OpenThread Daemon (`ot-daemon`). For more information refer to
_AN1256: Using the Silicon Labs RCP with the OpenThread Border Router_.

Each build directory (`{stack}_{version}_{builddate}/`) contains its own
README with the UART settings of that build.

Builds available:

* [`ot_2.4.6_20261126/`](ot_2.4.6_20261126/README.md) — OpenThread 2.4.6,
  built 2026-11-26
