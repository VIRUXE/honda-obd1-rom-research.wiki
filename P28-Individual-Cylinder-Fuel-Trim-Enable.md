**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x60F8` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | High |

Values: option byte, 00 = off (stock): all injectors get the same pulse; non-zero = each pulse is multiplied by its byte of the Individual Cylinder Fuel Trim table 62C7h (80h = 1.0).

## In the code

226F-229D: LCB A,tbl\_60f8 ; JEQ 229F (one pulse for all) ; else MOV X1,#tbl\_62c7 and for each injector word up to 3BCh: LCB A,[X1] ; SWAP ; MUL ; SLL ; ROL, limited to FFFFh, VCAL 4, CAL 5991, ST A,[DP]. The P30 type runs the same loop unconditionally (1FBE-1FE4 with tbl\_61ba), so the byte is new.

## In the emulator

With the switch the other way: spark +0.6° at stall test (automatic drive).
