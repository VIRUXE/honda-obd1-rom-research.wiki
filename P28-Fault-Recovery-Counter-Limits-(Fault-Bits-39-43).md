**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6F95` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 5 x 1 bytes |
| Units | as stored |
| How sure | High, carried from the P30 type |

Values: 5 count limits, one byte each, for debounce counters 1AFh..1B3h (same values as the debounce table 6C68h entries 27h..2Bh). Carried from the table at 0x6CCD of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

36E8..3711: every 2 ticks of timer 2AEh each counter 1AFh..1B3h is incremented up to its limit and the pending fault index 0EAh (27h..2Bh) is released; the fault pass at 49EE..4A16 counts the same bytes down. Fault-system plumbing, not a tuning value.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Fault Recovery Counter Limits (Fault Bits 39-43)|P30-Fault-Recovery-Counter-Limits-(Fault-Bits-39-43)]].
