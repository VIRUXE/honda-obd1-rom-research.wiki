**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6F89` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | V of lift above closed (shown = stored x 5 / 256) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: EGR lift command byte (stock all FFh); 6 pairs for VCAL 0. Breakpoints: engine speed (low-cam rpm code 12Dh). Carried from the table at 0x640B of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's. Values shown as stored. Compared with the EGR lift sensor's reading above its closed position (top eight bits of 5 V).

## In the code

Inside the block gated by 116h.7 (option byte 6009, EGR system, off in stock) and 116h.3: when the serial tester command byte 39Bh is 32h, 210E-2113 look the table up with 12Dh and 21B7 stores the result as the EGR command 2F3h, which the lift control at 29C7-2A40 follows. The placeholder calls it data; it is a curve by engine speed.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 EGR Valve Command vs RPM (Test Mode)|P30-EGR-Valve-Command-vs-RPM-(Test-Mode)]].
