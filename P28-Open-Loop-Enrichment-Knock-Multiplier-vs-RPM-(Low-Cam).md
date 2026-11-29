**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6277` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | (shown = stored / 128) |
| How sure | High |

Read at 0x185A by low-cam rpm code 133h while flag 127h.1 is clear. Values: fuel factor, byte / 128 (stock all 80h = 1.0), multiplied into the open-loop enrichment only while the knock retard 246h is 0Ch (3 degrees) or more (0x1840 to 0x186A). Breakpoints: engine speed (low-cam rpm code 133h), 6 points.

## In the code

Same table as the P30 type's 616A (hint confirmed). 1858-1872: LB A,133h ; MOV X1,#tbl\_6277 kept when the high-cam flag 127h.1 is clear ; CAL 5839 ; MOVB r0,r2 ; MULB ; SLLB ; ROLB multiplies the factor r2 (map value x coolant multiplier 17Fh, 1832-183F) by it / 128, clamped to FFh and limited to 56h at 1874. A 6-pair curve, not plain data.

## In the emulator

With its values raised by a quarter: injector time +14 % at lift off (knock failsafe set-up without VTEC drive) and +3 % at full throttle (knock failsafe set-up without VTEC drive). The code read this table only with knock control on, no knock board and the failsafe tables filled, with knock control on, no knock board, the failsafe tables filled and VTEC off, with the P4.6 check bypassed and a knock retard above 7Fh, with the second retard curve, the P4.6 check bypassed and a knock retard above 7Fh.

The same table in the other firmware type: [[P30 Open Loop Enrichment Knock Multiplier vs RPM (Low Cam)|P30-Open-Loop-Enrichment-Knock-Multiplier-vs-RPM-(Low-Cam)]].
