**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x60FB` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte, 00 = off (stock); non-zero = the option flags come from the debug bytes 60FCh-6105h instead of the strap inputs.

## In the code

Same table as the P30 type's 6011 (align: sure). 5F99 -&gt; 7DF4 STB A,r0: every CMPB r0,#0 in the option routine (5FC1, 5FCE, 5FEA, 5FFF, 601B, 603C, 6054, 6065, 607E, 608F, 60BD) picks the debug byte when it is non-zero, and 7DFA takes 227h.5 from 7E02h. Other reads: 2BA9 (non-zero suppresses the fault action at 2BAF), 3D22/3DA3/4B9A (test 0AFh first), 499D (with bit 1 of 60E5h zeroes a trim). Their purpose was not worked out. The P30 name carries its own address (6011); here the byte is 60FBh.

## In the emulator

With the switch the other way: injector time -9 % at cold pull (cold drive) and -9 % at cold cruise (cold drive) (and in 5 more legs); spark -0.9° at idle ac and -0.9° at idle (second warm drive) (and in 4 more legs); idle valve duty +12.6 points at cool idle (cold drive) and +11.9 points at cold idle (cold drive) (and in 27 more legs); 2 more kinds of output changed.
