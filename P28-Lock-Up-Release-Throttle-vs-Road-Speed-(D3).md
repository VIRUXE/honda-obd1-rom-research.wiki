**obd1-p28.xdf**, category [[P28 Automatic Gearbox|P28-Automatic-Gearbox]]. Address `0x65F4` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | curve, 12 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | V (shown = stored x 5 / 256) |
| How sure | High, carried from the P30 type |

Values: throttle sensor byte 0B9h above which lock-up is released (FAh = never). Breakpoints: road speed km/h. Carried from the table at 0x648E of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

## In the code

31E5..31F8: looked up with 0B4h, compared with 0B9h while 22Eh.5 is clear, sets 22Eh.5; with selector input 211h.6 (D3) 22Eh.5 reloads timer 2CDh at 336B, which blocks lock-up solenoid A (P0.4, 3387).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in test mode, with EGR switched on and its thresholds in the code opened (an automatic), with the lock-up clutch on and the throttle swept through its slip window, with the automatic gearbox and the A/C on in gear, in a stall test at part throttle, with the automatic put in gear straight after the start.

The same table in the other firmware type: [[P30 Lock-Up Release Throttle vs Road Speed (D3)|P30-Lock-Up-Release-Throttle-vs-Road-Speed-(D3)]].
