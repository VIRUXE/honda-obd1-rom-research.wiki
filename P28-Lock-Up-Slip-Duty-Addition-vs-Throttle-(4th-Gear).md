**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6677` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + word (breakpoints: throttle position, V) |
| Units | % (shown = stored x 100 / 1023) |
| How sure | Medium |

Values: 5 triplets (byte, little-endian word): word added to the learned lock-up duty [318h], sum limited to 0300h, lock-up solenoid duty command 2A8h/2A6h. Stock 0200h at FFh, 0008h at 20h, 0010h at 10h, 0080h at 04h, 0 at 0. Breakpoints: throttle position 0D1h minus the slip-control high limit 2AFh (from 66B0h). Values shown as stored.

## In the code

3C55..3C64: when gear byte 2B2h is above 3, LB A,2AEh ; MOVB r0,2AFh ; MOV X1,#6677h and DP = 318h replace the 3rd-gear set; same use as 6668h (VCAL 0 at 3C71, ADD A,[DP], 2A8h at 3C98).

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and lock-up slip drives. The code read this table only with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window.
