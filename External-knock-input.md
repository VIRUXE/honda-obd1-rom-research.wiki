How an external knock monitor could be connected to these ECUs, and what the ROMs' own knock logic needs to use it. This is research only. No patched ROM is published: the option is meant for an editor to offer.

## The ROMs' own knock logic

Both firmware types carry the same knock logic. The P30-type program uses it in P30 boxes; the P28-type program has it too.

- **The input is a knock board, not a voltage.** The board sits on connector FC1 inside the box. Once per crank tooth the ROM reads 82C55 port A bits 0 and 1 (P30 type `0x4DFF`; P28 type `0x57CF`). Six pairs make one frame per revolution segment. The ROM checks parity, then takes the knock level from the frame into the knock retard: 243h (P30 type) or 246h (P28 type).
- **The board must also keep a heartbeat.** Port A bit 2 must change at least once in about 100 ms, or the ROM stores code 24. A frame flag stores code 23, the knock sensor code. hondaecu-cli's `knock.rs` has the full frame layout.
- **What happens with the knock level:**
  - The retard is subtracted in the ignition sum (P30 type `0x0F0A`).
  - Above a retard of 15h, the knock enrichment multipliers add fuel (P30 `0x616A`, `0x6176`).
  - With a fault, fixed failsafe retard tables take over (P30 `0x6B34`, `0x6B48`; P28 `0x6DF0`, `0x6E04`).

## Two bytes decide whether it runs

| | Knock control option | Speed gate (the byte after `CMPB 0ADh/0C5h, #`) | Effect |
|---|---|---|---|
| P30 mask 203 (a P30 box, knock board fitted) | `0x6002` = FF | `0x0CDB` = 0Dh | knock retard from about 520 rpm up, so whenever the engine runs |
| ROM 230 (P30-type program in a P28 box) | `0x6002` = 00 | `0x0CDB` = 00h | knock control off; even switched on, the retard would only apply above about 7320 rpm |
| ROM 304 (P28 type) | `0x60E7` = 00 | `0x0D0B` = 00h | the same as ROM 230 |

The gate compares the high byte of the crank period word: 0ADh in the P30 type, 0C5h in the P28 type, at 32 us per count. The knock retard applies while that byte is at most the gate. 0Dh means a period under 3584 counts, which is above about 520 rpm. 00h means under 256 counts, which is above about 7320 rpm.

So on ROM 230 the original logic is switched on by setting those two bytes to the values of the factory P30 ROM 203. No code is added.

## Connecting a monitor

- **FC1, the knock board socket.** A P28 box has FC1 with nothing fitted, but the board's pull resistors and the lines to the 82C55 are there (Bomarc sheet 5). FC1 also brings what a board needs: the shaped crank signal (pin 3), the cylinder signal (pin 14), +5 V (pin 1), ground (pins 11, 12), the reset line (pin 2) and the sensor wire from connector D10 (pin 10). A monitor that drives FC1 with the knock board's frame and heartbeat uses the ROM's logic exactly as a P30 box does. A monitor with only a 0-5 V output needs a small adapter, a microcontroller that turns the voltage into that frame in step with the crank signal.
- **Not A/D channel 5.** The P30 type's "torque reduction" input is A/D channel 5. On the P28 board that pin, CPU pin 59, is tied to ground and reaches no connector (sheet 1).
- **D17, the EGR lift sensor input** (A/D channel 3, CPU pin 57), would take a 0-5 V signal directly. The path is 100 kohm in series (RM2 pins 4 to 5), 0.1 uF to ground, and clamps to 5 V and ground. But the ROM's knock logic does not read it, so using it means adding code. Also, with nothing connected, D17 reads the battery divider, about 2.3 to 2.9 V, because a resistor of unprinted value ties it to that node. ROM 230 has EGR switched off, so the input is otherwise free.

### An experiment with D17

A trial patch on ROM 230 (since removed) read D17, turned it into a retard by a curve, and subtracted it with the knock retard. In the emulator, with hondaecu-cli's `d17=` drive setting:
- the spark followed the curve (10 degrees asked at 5 V gave 9.4 degrees in the emulator's measure);
- an open input, recognised by matching the battery reading, gave no retard;
- no fault code was stored.

That shows the input works. The option to offer is the one above, the ROM's own logic.
