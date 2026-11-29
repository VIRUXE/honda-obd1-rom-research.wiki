**obd1-p28.xdf**, category [[P28 Fuel Corrections|P28-Fuel-Corrections]]. Address `0x6243` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 8 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) |
| Units | kPa (shown = stored x 0.36105 + 11.43) |
| How sure | Medium, carried from the P30 type |

Values: MAP code threshold (kPa = code x 0.36105 + 11.43), lowered by the barometric offset 16Eh. Breakpoints: engine speed (low-cam rpm code 12Dh). Carried from the table at 0x6136 of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's.

## In the code

15F6 uses it instead of the main threshold only when option flag 116h.1 is set, rpm is above about 3900 (127h.0), coolant is not hot (127h.2) and 118h.6 is clear; 1600-1616 compare it with MAP 12Ch into 128h.4/128h.5, which run the delay counters 185h-187h at 162D-1670 and gate enrichment at 16BE. Identical to the main table in stock; what 118h.6 stands for was not traced.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Open Loop MAP Threshold vs RPM (High RPM, Delayed)|P30-Open-Loop-MAP-Threshold-vs-RPM-(High-RPM,-Delayed)]].
