**obd1-p30.xdf**, category [[P30 Switches|P30-Switches]]. Address `0x6005` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

The wiki lists this byte as the oxygen sensor switch in one place and as an electrical load detector switch in another. Clearing it switches the oxygen sensor heater off and takes the closed-loop correction out of the fuel, and no alternator output changes, so it belongs to the oxygen sensor.

## In the emulator

With the switch the other way: injector time -29 % at load and -28 % at cruise 100 (automatic drive) (and in 28 more legs); spark +3.5° at stop in gear (automatic drive) and +3.4° at idle in gear (automatic drive) (and in 7 more legs); idle valve duty +6.1 points at low battery and +5.0 points at hot air (and in 32 more legs); 3 more kinds of output changed.
