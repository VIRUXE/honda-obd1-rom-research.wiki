**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6015` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | High |

Values: option byte used only when 6011 is non-zero; FF (stock) sets flag 217h.6; with 6011 = 0 the flag is 216h.2 if 600B = 0, else the inverted bit 7 of strap input 3BFh.

## In the code

5609 -&gt; 561C MB 217h.6,C (strap path 5EE4/5615). 217h.6 gates the ELD fault check (3CE5, code 20, value to 0C4h), the ELD-based idle tables (2C0F, 2C77-2CA9), the 0C4h compare at 178E, alternator control at 439A (clear = P0.2 never driven) and 5733, 5A49, 5E48, 77D2; set, it also blocks the O2 inhibit strap (5954).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

The same table in the other firmware type: [[P28 Debug Mode: Electrical Load Detector Fitted|P28-Debug-Mode-Electrical-Load-Detector-Fitted]].
