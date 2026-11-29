**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6CCD` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 5 x 1 bytes |
| Units | as stored |
| How sure | High |

Values: 5 count limits, one byte each, for debounce counters 1AFh..1B3h (same values as the debounce table 6C68h entries 27h..2Bh). Values shown as stored.

## In the code

36E8..3711: every 2 ticks of timer 2AEh each counter 1AFh..1B3h is incremented up to its limit and the pending fault index 0EAh (27h..2Bh) is released; the fault pass at 49EE..4A16 counts the same bytes down. Fault-system plumbing, not a tuning value.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 Fault Recovery Counter Limits (Fault Bits 39-43)|P28-Fault-Recovery-Counter-Limits-(Fault-Bits-39-43)]].
