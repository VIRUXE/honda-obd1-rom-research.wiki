**obd1-p28.xdf**, category [[P28 Ignition Corrections|P28-Ignition-Corrections]]. Address `0x7CB8` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

Ticked: with the automatic gearbox, the advance of A/T Throttle Ignition Advance vs Throttle Position can be added (0x7C14 to 0x7C8A). Its other conditions (engine speed and throttle above FEh, coolant byte under 01h) can hardly be met with the factory numbers in the code. Off in the factory ROM. Among the instructions (0x7CB8) in the ROM with number 304.

## In the emulator

With the switch the other way: injector time +249 % at cold lift off (cold drive); fuel cut stop 3802 resume 2519 became stop 3893 resume 2519 rpm at cold lift off (cold drive).
