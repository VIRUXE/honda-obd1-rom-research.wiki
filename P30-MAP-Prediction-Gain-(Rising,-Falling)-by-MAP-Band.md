**obd1-p30.xdf**, category [[P30 Fuel Corrections|P30-Fuel-Corrections]]. Address `0x6026` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 3 x 2 bytes |
| Units | (shown = stored / 16) |
| How sure | High |

Values: 3 pairs of gain bytes (rising, falling), gain = byte / 16: pair 0 for previous MAP 0A5h &gt;= B0h, pair 1 for 40h..AFh, pair 2 below 40h. Stock 40h (x4) rising, 30h (x3) falling in all bands.

## In the code

095D..098E: DP = tbl\_6026 advanced by 2 per band on 0A5h (CMPB #0B0h, #040h) and by 1 when MAP is falling (21Bh.4 clear); LCB A,[DP] ; MULB with the limited MAP delta r0 ; four SRL. 0993..09A9 adds (rising) or subtracts (falling) the product to the current MAP 235h and stores it in 0A7h, the MAP code used for the fuel column. Skipped below the start rpm (21Ah.2 clear), with SCS on or MAP faults.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.

The same table in the other firmware type: [[P28 MAP Prediction Gain (Rising, Falling) by MAP Band|P28-MAP-Prediction-Gain-(Rising,-Falling)-by-MAP-Band]].
