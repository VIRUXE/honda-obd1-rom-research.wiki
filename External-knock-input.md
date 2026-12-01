A patch for ROM 230 (the P30-type program in a P28 box) that lets an external knock controller retard the ignition. The controller gives a 0-5 V signal that rises with knock. The ECU reads it on connector D17 and takes off ignition advance by a curve of that voltage, which you set in TunerPro.

The patch has been proven in the emulator only. It has not run in a car.

## Files

All in `patches/external-knock/` in the repository:

| File | What it is |
|---|---|
| `P28-230-external-knock.bin` | ROM 230 with the patch, checksum fixed. Its retard curve is all 0, so until you fill it in, it drives exactly like the stock ROM. |
| `obd1-p30-external-knock.xdf` | The P30-type definition plus the patch's two items. Use it with the patched bin only. |
| `external-knock.asm` | The patch source (rasm66k syntax). |
| `build.py` | Assembles the patch over `P28-230.bin` with rasm66k, fixes the checksum, and refuses the result if any byte outside the patch changed. `build.sh` runs it. |
| `emu.py`, `drive-sweep.txt` | The emulator checks below. |

## Wiring: connector D17

The input is **connector D17**, the EGR valve lift sensor input, which reaches A/D channel 3 (CPU pin 57). ROM 230 has EGR switched off, so nothing else acts on this input. From the board schematic (37820-P28-A51, sheet 3):

- **The series path:** D17 goes to resistor network RM2, pin 4, then through 100 kohm (RM2 pins 4 to 5) to the CPU.
- **On the CPU side:** 0.1 uF to ground, plus clamp diodes to 5 V and to ground.
- **The tie to the battery divider:** a second RM2 resistor, value not printed, ties D17 on the connector side to the battery-voltage divider (RM2 pin 6). That divider is the one the ECU reads its battery voltage from, through R51 (10 kohm) and mux U6.

What this means in practice:

- **The board is built for this.** It was designed for an EGR lift sensor, which is a 0-5 V output just like the controller's. Wire the controller's signal output to D17 and its signal ground to the ECU's sensor ground.
- **With nothing on D17, the input does not read 0 V.** It reads the battery divider: about 2.3 V at 12 V and 2.9 V at 14.5 V. The patch detects this case (see [Open input](#open-input)) and gives no retard.
- **The controller's output current passes into the divider node.** It flows through the tie resistor, so in principle the controller can move the ECU's battery reading a little. The tie resistor's value is not printed, so by how much is not known. An EGR lift sensor loads the same node in the same way.
- **Do not use A/D channel 5.** The ROM's own "torque reduction" input is on channel 5, and on the P28 board that pin (CPU pin 59) is tied straight to ground and goes to no connector (sheet 1). Using it would mean lifting a pin of the CPU.

## What the patch does

- **In the background loop** (`0x3D64`), every pass reads A/D channel 3 and keeps it in RAM 2FCh. Its retard, from the curve, goes in RAM 2FDh. The two instructions the hook replaces are run first, unchanged.
- **In the ignition sum** (`0x0F0A`), the retard is subtracted together with the knock retard 243h, saturating at 63.75 degrees. The engine computer's own limits on the final angle still apply afterwards.
- **Code and calibration** take 69 bytes of the free space at `0x7A50` to `0x7AA0`, plus two 4-byte hooks. The RAM bytes 2FCh and 2FDh are not referenced by the stock code and are outside the countdown blocks ([[Units-and-clocks]]).

## Calibration

Two items in `obd1-p30-external-knock.xdf`, under Ignition Corrections:

| Item | Address | What it is |
|---|---|---|
| External Knock Retard vs Input Voltage | `0x7A51` | 9 points of (input voltage, retard in degrees), interpolated. The voltages must fall from 4.98 V to 0 V, and the last one must stay 0 V. All 0 in the built image. |
| External Knock Open Input Window | `0x7A50` | How close the input may come to the battery reading and still count as open. 0.12 V. |

Set the curve to your controller's output: 0 degrees at its no-knock level, rising with its knock level. Keep its no-knock output well away from the battery-divider band (about 2.2 to 3.0 V): 0 V is best.

### Open input

With D17 open, channel 3 and the battery reading (0C3h) both read the same divider. When the two are within the window, the patch gives no retard. So a broken wire or an unplugged controller cannot pull timing. The cost is that a controller output that happens to sit inside that narrow band also gets no retard. The battery voltage moves the band, so this only matters for a controller whose knock range lies across 2.2 to 3.0 V.

## Proven in the emulator

These runs use hondaecu-cli. Its `d17=` drive setting (volts on D17, also a ramp `from..to`) was added for this.

- **The built image changes nothing.** Over the warm and cold drives, every leg's average spark angle matches the stock ROM's within 0.02 degrees, and injector times match within the emulator's timing jitter. The patch adds a few microseconds to each background-loop pass, so single samples differ by one count. With nothing on D17 the input read 147 and the battery reading 147, so the retard stayed 0.
- **The retard follows the curve.** A test image with 0 degrees up to 1.88 V, then 2.5, 5, 7, 8.5 and 10 degrees at 2.5, 3.13, 3.75, 4.38 and 4.98 V, was run at 3500 rpm and part load with D17 stepped from 0 to 5 V:

  | D17 | Input (2FCh) | Retard (2FDh) | Spark moved later by |
  |---|---|---|---|
  | open | 147 (= battery 147) | 0 | 0.00 |
  | 0 V | 0 | 0 | 0.01 |
  | 1.0 V | 51 | 0 | 0.01 |
  | 2.0 V | 102 | 0.25 | 0.22 |
  | 2.5 V | 128 | 2.50 | 2.34 |
  | 3.13 V | 160 | 5.00 | 4.73 |
  | 3.75 V | 191 | 6.75 | 6.32 |
  | 4.38 V | 224 | 8.50 | 7.97 |
  | 5.0 V | 255 | 10.00 | 9.37 |

  Spark moves are in degrees, from the leg averages. The emulator measures the spark about 6% short of the retard at every step, in the same proportion. Between points the lookup rounds down: 2.0 V gives 0.25 degrees where a straight line would give 0.47.
- **No fault codes.** The fault bytes 212h to 215h held the same values as with the stock ROM, and the EGR fault (code 12) never set while D17 swept 0 to 5 V.

To run them again: `python build.py 28,22,1C,14,0A,00,00,00,00` makes the test image, then `python emu.py <bin> drive-sweep.txt <out.csv>`.

## Limits

- **Not run in a car.** The emulator models the CPU and the board, not the engine's response.
- **The tie resistor's value is not known,** so neither is the effect of a driven D17 on the battery reading, and through it on injector dead time.
- **The controller decides what is knock.** The patch only turns its voltage into retard, and the knock detection is only as good as the external unit.
- **Retard applies at every rpm and load,** as the curve says. There is no rpm gate.
