# Thread RCP 2.4.6 — Build 2026-11-26

Build: `thread-446-{baudrate}-{flow}-unsinged-20261126.gbl`
(hardflow and noflow variants). Unsigned; the signed production version will
be published under `Signed_firmware/`.

OpenThread 2.4.6 stack, Gecko SDK Suite 4.4.6. The RCP firmware has no
stack-side configuration tables; the UART link settings below are the only
parameters that matter for host integration.

## UART Settings

| Parameter | Value |
| -- | -- |
| UART | USART0, TX PB01 / RX PB00 |
| CTS / RTS | PD03 / PD04 (`hardflow` builds only) |
| Baud rate | **460800** 8-N-1 (per file name) |
| Flow control | per file name: `hardflow` / `noflow` |
| Oversampling | 4x (required to reach 460800 baud) |

## LED Behavior

| Phase | Indication |
| -- | -- |
| Power-on / reset | LED (green) blinks **5 times at 100 ms intervals** (~1 s), then turns off |
| Running | LED off — the RCP firmware does not drive the LED after boot; the host has no LED control over Spinel |

The power-on blink confirms the firmware booted successfully — if the LED
does not blink at power-up, the image or bootloader is not running.

Host side: run `ot-daemon` (or `ot-rcp` compatible tooling) with the matching
baud rate; Spinel protocol over UART.
