**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x60F4` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte, 00 = off (stock); non-zero makes the reported specification code 3A7h = 20h (when the oxygen sensor option 219h.3 is set).

## In the code

Position of the P30 type's 600D in the specification code routine (P30 48E6), but only that role is left: 521A-5220 MOVB r0,#20h ; LCB A,tbl\_60f4 ; JNE 5253 stores r0 in 3A7h (5253-5257). The O2 feedback inhibit strap enable that 600D also had is done by 6104h in this ROM (609F), and the code after 5220 is blanked with NOPs. Not read anywhere else.

## In the emulator

With the switch the other way: injector time +248 % at cold lift off (cold drive); spark +0.6° at stall test (automatic drive); fuel cut stop 3802 resume 2519 became stop 3893 resume 2519 rpm at cold lift off (cold drive).
