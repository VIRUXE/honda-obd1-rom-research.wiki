**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x6104` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Medium |

Values: option byte, 00 = off (stock). Test mode (60FBh non-zero): bit 7 goes straight to the O2 feedback inhibit flag 219h.4. Normal mode: non-zero enables the strap, 219h.4 = (input 3CEh below 9Ah), unless the ELD flag 217h.6 is set.

## In the code

Combines the P30 type's 601A and 600D. 608F-6099: r0 non-zero -&gt; LCB A,tbl\_6104 ; SLLB A ; MB 219h.4,C (P30 5677, 601A). 609B-60BA: r0 = 0 -&gt; JBS 217h.6 leaves 0 ; LCB A,tbl\_6104 ; JEQ leaves 0 ; else MOV DP,#3CEh ; CMPB [DP],#9Ah ; MB 219h.4,C (P30 5953-569A, where the enable is 600D or 600B and 600E; that code is NOPs here). What 219h.4 does was read in the P30 type only (O2 check skipped, closed loop not ready).

## In the emulator

With the switch the other way: injector time -28 % at cruise 100 (test-mode set-up drive) and -27 % at cruise 60 (test-mode set-up drive) (and in 6 more legs). The code read this table only in test mode, without an electrical load detector.
