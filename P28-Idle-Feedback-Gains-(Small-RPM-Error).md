**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x6981` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 3 words |
| Units | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) |
| How sure | High, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Carried from the table at 0x6747 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Shown in percent of the idle valve range per millisecond of crank period error (or change, for the derivative): the word / 65536 is valve command counts (3FFFh = 100 %) per period count, and a period count is 32 us of one revolution (rpm = 1875000 / period).

## In the code

Selected at 2F6E when period error 0B2h is within the 5D4C/5D68 threshold (5D41..2F6C), the steady idle case; consumed by 2FED..300D into integrator 284h and command 25Ch.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P30 Idle Feedback Gains (Small RPM Error)|P30-Idle-Feedback-Gains-(Small-RPM-Error)]].
