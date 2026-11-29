**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x640B` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | V of lift above closed (shown = stored x 5 / 256) |
| How sure | Medium |

Values: EGR lift command byte (stock all FFh); 6 pairs for VCAL 0. Breakpoints: engine speed (low-cam rpm code 12Dh). Values shown as stored. Compared with the EGR lift sensor's reading above its closed position (top eight bits of 5 V).

## In the code

Inside the block gated by 116h.7 (option byte 6009, EGR system, off in stock) and 116h.3: when the serial tester command byte 39Bh is 32h, 210E-2113 look the table up with 12Dh and 21B7 stores the result as the EGR command 2F3h, which the lift control at 29C7-2A40 follows. The placeholder calls it data; it is a curve by engine speed.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and EGR test-command set-up drives. The code read this table only with the EGR test command forced.

The same table in the other firmware type: [[P28 EGR Valve Command vs RPM (Test Mode)|P28-EGR-Valve-Command-vs-RPM-(Test-Mode)]].
