**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6103` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte used only when test mode 60FBh is non-zero; 00 (stock) clears flag 227h.2; with 60FBh = 0 the flag is bit 6 of strap input 3C7h; either way it is forced on when 227h.0 (option 7BA6h on an automatic) is set. Named from the P30 type's table at 0x6019; traced again in this ROM's code and read in the emulator (build/emu/cover-p28).

## In the code

607E..6087: r0 (60FBh) non-zero -&gt; LCB A,tbl\_6103 ; SLLB A ; 608C -&gt; 7B9A JBR 227h.0 ; SC ; 7B9E MB 227h.2,C. With r0 = 0 C is PSWL.4 (bit 6 of strap 3C7h, 6060..6063). In the test-mode survey (automatic car) setting it stopped the lock-up solenoid (on 71 % of the lift-off leg before, never after) and cleared the lock-up RAM 2AAh..2AFh.

## In the emulator

With the switch the other way: output lock-up high 71 to 0 % of the time at lift off (test-mode set-up drive). The code read this table only in test mode.

The same table in the other firmware type: [[P30 Debug Mode: No A/T Lock-Up Control|P30-Debug-Mode-No-A-T-Lock-Up-Control]].
