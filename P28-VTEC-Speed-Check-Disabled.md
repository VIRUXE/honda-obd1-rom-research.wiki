**obd1-p28.xdf**, category [[P28 VTEC|P28-VTEC]]. Address `0x60FA` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | High |

Values: option byte, 00 = off (stock): VTEC waits for the road speed flag; non-zero = no road speed condition.

## In the code

Same table as the P30 type's 6010 (align: sure). 1295-129B in the VTEC routine: LCB A,tbl\_60fa ; JNE 129E ; JBR 131h.0 -&gt; 12AA (RB P1.0, VTEC off). Reached with coolant 0D9h below 44h and 0F3h at or above 32h; 129E-12A7 go on to the load test (131h.1) and the switch (127h.1, P1.0).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 VTEC Speed Check Disabled|P30-VTEC-Speed-Check-Disabled]].
