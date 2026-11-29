**obd1-p30.xdf**, category [[P30 Automatic Gearbox|P30-Automatic-Gearbox]]. Address `0x648E` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | curve, 12 points of breakpoint byte + byte (breakpoints: road speed, km/h) |
| Units | V (shown = stored x 5 / 256) |
| How sure | High |

Values: throttle sensor byte 0B9h above which lock-up is released (FAh = never). Breakpoints: road speed km/h.

## In the code

31E5..31F8: looked up with 0B4h, compared with 0B9h while 22Eh.5 is clear, sets 22Eh.5; with selector input 211h.6 (D3) 22Eh.5 reloads timer 2CDh at 336B, which blocks lock-up solenoid A (P0.4, 3387).

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox, in a stall test at part throttle.

The same table in the other firmware type: [[P28 Lock-Up Release Throttle vs Road Speed (D3)|P28-Lock-Up-Release-Throttle-vs-Road-Speed-(D3)]].
