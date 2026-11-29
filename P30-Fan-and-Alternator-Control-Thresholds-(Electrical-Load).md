**obd1-p30.xdf**, category [[P30 Outputs|P30-Outputs]]. Address `0x642C` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | grid, 2 x 2 bytes |
| Units | V (shown = stored x 5 / 256) |
| How sure | Medium |

Values: 7 hysteresis pairs (release byte, set byte) into flags 224h.1-.7: bytes 0-1 engine speed low-cam rpm code (98/A8, about 2750/3250 rpm); 2-3, 4-5, 6-7 road speed km/h (10/30, 60/64, 60/64); 8-9, 10-11 filtered electrical load 0F7h (set below 80h / 60h, released at 88h / 70h); 12-13 coolant sensor byte (set below 26h = hotter, released at 29h).

## In the code

436E: X1 = table, CAL 5277 (comparator array) with r2 = 236h, then 0B4h x3, then 0F7h x2 and 0C1h x1 inverted (PSWL.4); flags 224h.1-.7 are tested only at 43A9-4440, the code that drives P0.3 (wiki: fan) and P0.2 (wiki: alternator control). Which output each pair gates was not fully traced.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.
