**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x6668` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 5 points of breakpoint byte + word (breakpoints: throttle position, V) |
| Units | % (shown = stored x 100 / 1023) |
| How sure | Medium |

Values: 5 triplets (byte, little-endian word): word added to the learned lock-up duty [316h]; the sum is limited to 0300h and becomes the lock-up solenoid duty command 2A8h/2A6h. Stock 0200h at FFh, 0070h at 10h, 0050h at 08h, 0080h at 04h, 0 at 0. Breakpoints: throttle position 0D1h minus the slip-control high limit 2ADh (from 6694h). Values shown as stored.

## In the code

3C42..3C7E: LB A,2ACh ; MOVB r0,2ADh ; MOV X1,#6668h ; DP = 316h; when the throttle 0D1h is above both limits, SUBB A,r0 ; VCAL 0 (triplet lookup at 5894 in this ROM) ; ADD A,[DP], clamp 0300h, CAL 5B75, stored in 2A8h (3C98) and 2A6h (3CBE). Used while gear byte 2B2h is 3 or less (3C51); the P30 type has no such table in its data area. That 2A6h is the solenoid duty is taken from the P30 notes on the slip-control block, not traced here.

## In the emulator

Changing it changed no output in the warm, cold, automatic, second warm and lock-up slip drives. The code read this table only with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear.
