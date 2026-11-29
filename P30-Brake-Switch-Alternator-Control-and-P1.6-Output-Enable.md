**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x600A` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte, 00 = off (stock), non-zero = on; sets flag 227h.1.

## In the code

55AE: SLLB A, MB 227h.1,C. Tests: 43F3 (alternator output P0.2 logic: when set, brake switch 211h.4 reloads timer 2C7h and the 4401-443B path can run; when clear it goes straight to 4440), 44D0 (when clear P1.6 is held at 1 and timer 2B1h cleared), 5E77 (idle target selection uses 226h.4 instead of 22Ah.3).

## In the emulator

With the switch the other way: idle valve duty +0.8 points at idle ac.

The same table in the other firmware type: [[P28 Brake-Switch Alternator Control and P1.6 Output Enable|P28-Brake-Switch-Alternator-Control-and-P1.6-Output-Enable]].
