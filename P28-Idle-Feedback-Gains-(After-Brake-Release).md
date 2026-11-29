**obd1-p28.xdf**, category [[P28 Idle|P28-Idle]]. Address `0x699F` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | grid, 1 x 3 words |
| Units | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) |
| How sure | Medium, carried from the P30 type |

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Carried from the table at 0x6765 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

## In the code

Selected at 2F58 while timer 2D6h is non-zero; 2D6h is loaded with 8 at 295F when input 211h.4 (brake switch per the wiki) drops; consumed by 2FED..300D.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in test mode, in a stall test at part throttle.

The same table in the other firmware type: [[P30 Idle Feedback Gains (After Brake Release)|P30-Idle-Feedback-Gains-(After-Brake-Release)]].
