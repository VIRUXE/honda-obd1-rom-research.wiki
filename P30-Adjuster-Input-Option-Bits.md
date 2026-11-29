**obd1-p30.xdf**, category [[P30 Firmware and Options|P30-Firmware-and-Options]]. Address `0x6000` in `P28-230.bin (ROM number 230)`.

| | |
|---|---|
| Shape | 1 bytes |
| Units | as stored |
| How sure | Medium |

Values: one byte of flag bits (stock 00): bit 1 = use analog input 3C2h directly as trim 241h instead of the resistor-coded lookup in 638Bh; bit 0 = with option 6011h, take adjuster 137h from input 3CCh; bit 2 = trim 2F1h from input 3CBh; bit 3 = idle valve offset 282h from input 3CBh. Values shown as stored.

## In the code

4071, 40BF and 40D2 load the byte and shift bits 1, 0, 2 and 3 into carry to pick the source of 150h/241h, 137h, 2F1h and 282h (282h is added to the idle valve command at 31A3). The listed first reference, 2996, is not a table read: MOV er0,#6000h is the filter coefficient (0.375) of the ELD average 0F6h.

## In the emulator

With every byte raised by 2: spark +29.8° at stop in gear (automatic drive) and +29.8° at low battery (and in 38 more legs); dwell +5 % at cruise (second warm drive) and +3 % at full throttle (second warm drive) (and in 21 more legs).

The same table in the other firmware type: [[P28 Adjuster Input Option Bits|P28-Adjuster-Input-Option-Bits]].
