**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x60FF` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | High |

Values: option byte used only when test mode 60FBh is non-zero; FF (stock) sets flag 217h.6; with 60FBh = 0 the flag is 216h.2 if 60F2h = 0, else the inverted bit 7 of strap input 3C7h, and 0 when 60EAh is non-zero.

## In the code

Same table as the P30 type's 6015 (hint confirmed): 5FFF-6019 r0 non-zero -&gt; LCB A,tbl\_60ff ; SLLB A ; MB PSWL.4,C, copied to 217h.6 at 6037-6039 (P30 5609-561C). 217h.6 gates the alternator and fan block at 4CDE, blocks the O2 inhibit strap at 609C and gives specification code 04h/10h at 524E.

## In the emulator

With the switch the other way: spark +3.4° at idle in gear (test-mode set-up drive) and +1.9° at stop in gear (test-mode set-up drive) (and in 1 more leg); idle valve duty +3.7 points at idle in gear (test-mode set-up drive) and +2.2 points at stop in gear (test-mode set-up drive) (and in 7 more legs); fuel cut stop 3370 resume 911 became stop 3370 resume 986 rpm at lift off (test-mode set-up drive); 1 more kinds of output changed. The code read this table only in test mode.

The same table in the other firmware type: [[P30 Debug Mode: Electrical Load Detector Fitted|P30-Debug-Mode-Electrical-Load-Detector-Fitted]].
