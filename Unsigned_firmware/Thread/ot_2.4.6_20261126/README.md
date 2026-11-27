# Thread RCP 2.4.6 — 2026-11-26

OpenThread 2.4.6. The RCP has no stack-side configuration tables — there is
nothing to tune inside the firmware. Images:
`thread-446-{460800,115200}-{hardflow,noflow}-unsinged-20261126.gbl`.

Pinout and UART settings are shared across builds — see the
[top-level README](../../../README.md#pinout-and-uart-shared-by-all-builds).

## Host notes

- Run `ot-daemon` (or anything Spinel-compatible) with the baud rate matching
  the file name; Spinel protocol over UART.
- The RCP does not drive the LED after boot, and there is no LED control over
  Spinel — only the power-up blink is firmware-generated.
