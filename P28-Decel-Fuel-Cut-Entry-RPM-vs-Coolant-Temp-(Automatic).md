**obd1-p28.xdf**, category [[P28 Limits|P28-Limits]]. Address `0x645B` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) |
| Units | RPM (low-cam rpm code) |
| How sure | High |

Values: low-cam rpm code (A0h cold, 83h/80h mid, 5Bh hot). Breakpoints: coolant temperature (0D9h).

## In the code

Same table as the P30 type's 633B (the align file also paired 6182 and 631F with it; those are 628Fh and 643Fh). 45ED-45F3: with 216h.3 (automatic) set MOV X1,#tbl\_6469 ; MOV X2,#tbl\_645b, then the same two CAL 5839 lookups as 643Fh (45F8, 4600). Placeholder input is right.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear, in a stall test at part throttle, with the automatic put in gear straight after the start, with the A/T controller option on, its arming opened in the code and shifts signalled on the D4 and D3 lines.

The same table in the other firmware type: [[P30 Decel Fuel Cut Entry RPM vs Coolant Temp (Automatic)|P30-Decel-Fuel-Cut-Entry-RPM-vs-Coolant-Temp-(Automatic)]].
