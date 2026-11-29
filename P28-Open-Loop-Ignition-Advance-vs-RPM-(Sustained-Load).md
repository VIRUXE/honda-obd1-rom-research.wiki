**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x6D78` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | ° (shown = stored / 4) |
| How sure | Medium, carried from the P30 type |

Values: ignition advance, byte / 4 deg; stock identical to 6AC1. Breakpoints: engine speed, low-cam rpm code 236h, 6 points. Carried from the table at 0x6ACD of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's.

## In the code

0D28..0D31: same code as 6AC1; JBR 21Eh.3 keeps tbl\_6ac1, otherwise tbl\_6acd. 21Eh.3 copies 11Eh.3, set at 1673 once MAP has stayed above the lower open-loop threshold for the delay counted in 185h/187h (162D..1670), or always when option flag 116h.1 is clear.

## In the emulator

With its values raised by a quarter: spark +0.7° at steady load (second warm drive) and +0.6° at full throttle (second warm drive).

The same table in the other firmware type: [[P30 Open-Loop Ignition Advance vs RPM (Sustained Load)|P30-Open-Loop-Ignition-Advance-vs-RPM-(Sustained-Load)]].
