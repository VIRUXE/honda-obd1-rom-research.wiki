**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6197` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 4 words |
| Units | per firing (shown = stored / 2097152) |
| How sure | Medium |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 4 little-endian 8.8 fixed-point words, same layout as the manual table. Named from the P30 type's table at 0x609F; traced again in this ROM's code and read in the emulator (build/emu/cover-p28). Values shown as stored.

## In the code

162B..1634: JBR 11Eh.3 keeps tbl\_6187 ; 11Eh.3 (copy of 216h.3, automatic) set -&gt; tbl\_618f ; JBS 119h.5 keeps it ; else tbl\_6197. 119h is the copy of 211h (latch 4700h XOR 1Ah, 2896/2DD0), so 119h.5 is the park/neutral input: 6197h is used in gear. Read in the emulator only with the automatic put in D4 straight after the start (cover-p28/drive-afterstart.txt); raising it shortened the injector time in those legs.

## In the emulator

With its values raised by a quarter: injector time -1 % at after start gear (in-gear start drive) and -1 % at idle in gear (in-gear start drive). The code read this table only with the lock-up clutch on and the throttle swept through its slip window, in a stall test at part throttle, with the automatic put in gear straight after the start, with the A/T controller option on, its arming opened in the code and shifts signalled on the D4 and D3 lines.

The same table in the other firmware type: [[P30 After-Start Enrichment Decay Rates (Auto, In Gear)|P30-After-Start-Enrichment-Decay-Rates-(Auto,-In-Gear)]].
