**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x62D7` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: MAP code, kPa) |
| Units | x (shown = 1 + stored / 128) |
| How sure | High |

Values: gain on the barometric correction, gain = (128 + byte) / 128 (stock 00h from code 70h up, 15h at 50h, 26h at 30h, E0h at 10h, FFh at 00h). Breakpoints: MAP code 132h, 6 points. Values shown as stored. Shown as the gain itself, (128 + byte) / 128.

## In the code

Same table as the P30 type's 61CA (by order, between 62CBh and 62E3h; similar bytes). 1ED8-1EF7: LB A,132h ; MOV X1,#tbl\_62d7 ; CAL 5839 ; ADD A,#80h ; multiplied by the barometric factor 169h (table 62CBh) ; SLL / ROL ; ADD A,#200h ; ST A,160h, a fuel factor of the pulse calculation. The scaling differs from the P30 type (there 1 + byte / 512). Placeholder gave no input: it is MAP.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Barometric Fuel Correction Gain vs MAP|P30-Barometric-Fuel-Correction-Gain-vs-MAP]].
