**obd1-p30.xdf**, category [[P30 Closed Loop|P30-Closed-Loop]]. Address `0x60D0` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 1 x 2 bytes |
| Units | as stored (firings) |
| How sure | High |

Values: 2 bytes: number of passes between integral steps while the oxygen sensor reads lean (byte 0, counter 16Ah) and rich (byte 1, counter 16Bh). Values shown as stored. Counted on each pass of the engine calculation (0x1AD2, which ran twice per revolution in every leg of the emulator's drives).

## In the code

1AD2 loads both bytes into the counters 16Ah/16Bh when closed loop starts; 1B36-1B4B decrement the counter for the current sensor state (125h.2, rich picks byte 1 at 7815) and allow an integral step only when it reaches zero, then reload it.

## In the emulator

With its values raised by a quarter: injector time +15 % at hot air and -7 % at coast (second warm drive) (and in 16 more legs).
