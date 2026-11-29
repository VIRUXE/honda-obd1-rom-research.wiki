**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x60F1` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium, carried from the P30 type |

Values: option byte, 00 = off (stock), non-zero = on; sets flag 227h.1. Carried from the table at 0x600A of the P30 type, whose code this was read from (the tables were paired by code 10); the RAM addresses named are that ROM's.

## In the code

55AE: SLLB A, MB 227h.1,C. Tests: 43F3 (alternator output P0.2 logic: when set, brake switch 211h.4 reloads timer 2C7h and the 4401-443B path can run; when clear it goes straight to 4440), 44D0 (when clear P1.6 is held at 1 and timer 2B1h cleared), 5E77 (idle target selection uses 226h.4 instead of 22Ah.3).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Brake-Switch Alternator Control and P1.6 Output Enable|P30-Brake-Switch-Alternator-Control-and-P1.6-Output-Enable]].
