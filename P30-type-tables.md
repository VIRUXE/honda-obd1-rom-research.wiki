# P30-type tables

Every item of `obd1-p30.xdf`, grouped as TunerPro shows them. The ROM studied is `P28-230.bin (ROM number 230)`; its calibration area is `0x6000` to `0x7649`. This page is made by a script from `obd1-p30.maps.toml`, `obd1-p30.extra.toml`, `obd1-p30.auto.toml` and `obd1-p30.names.tsv`, with the emulator notes of `obd1-p30.emu.toml`, so it says what those files say and nothing more.

How to read an entry:

- **Address**: where the item starts in the ROM image. Words (two bytes) are stored low byte first.
- **Shape**: how the bytes are laid out. A curve is a list of entries, each a breakpoint byte followed by its value; the breakpoints fall from `FF` to `00`.
- **Units**: what TunerPro shows. "As stored" means the raw number; see [[Encodings]] for what the stored numbers mean.
- **Confidence**: for the tables named from the names file, High (identified from the code), Medium (part of the reading is inferred) or Low (the evidence is weak). "Hand-named" items were each read from the code. "Carried from the P30 type" means the name was carried over from the paired table of the other ROM; see [[Status-and-limits]].
- **Code**: the trace in the code that the name rests on, from the names file. Addresses there with an `h` are RAM; four-digit addresses are instructions of the listing.
- **In the emulator**: what changed when the item was changed in the emulator survey, or that the code never read it. See [[Emulator-method]].

273 entries (the multiplier rows and the breakpoint tables of the main maps are listed as entries of their own). Confidence: 104 High, 84 Medium, 65 Hand-named, 9 Main map of the maps file, 5 Low, 5 Filler, 1 Leftover bytes of a named table.

## Contents

- [Fuel](#fuel) (8)
- [Ignition](#ignition) (3)
- [Limits](#limits) (24)
- [VTEC](#vtec) (5)
- [Fuel Corrections](#fuel-corrections) (61)
- [Ignition Corrections](#ignition-corrections) (30)
- [Idle](#idle) (56)
- [Closed Loop](#closed-loop) (8)
- [Outputs](#outputs) (5)
- [Automatic Gearbox](#automatic-gearbox) (20)
- [Switches](#switches) (10)
- [Firmware and Options](#firmware-and-options) (32)
- [Other Tables](#other-tables) (2)
- [Breakpoints](#breakpoints) (3)
- [Unmapped Data](#unmapped-data) (1)
- [Unused Bytes](#unused-bytes) (5)

## Fuel

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x7032` | Fuel Map (Low Cam) | map, 20 rows x 10 columns (rows: RPM at 0x700A; columns: MAP kPa at 0x7000) | (shown = cell x column multiplier x 0.25) | Main map of the maps file |
| `0x70FA` | Fuel Map (Low Cam) Column Multipliers | 1 row x 10 bytes | as stored | Main map of the maps file |
| `0x7104` | Fuel Map (High Cam) | map, 20 rows x 10 columns (rows: RPM at 0x701E; columns: MAP kPa at 0x7000) | (shown = cell x column multiplier x 0.25) | Main map of the maps file |
| `0x71CC` | Fuel Map (High Cam) Column Multipliers | 1 row x 10 bytes | as stored | Main map of the maps file |
| `0x71D6` | Fuel Map (Low Cam, EGR On) | map, 11 rows x 10 columns (rows: RPM at 0x700A; columns: MAP kPa at 0x7000) | (shown = cell x column multiplier x 0.25) | Hand-named, read from the code |
| `0x7244` | Fuel Map (Low Cam, EGR On) Column Multipliers | 1 row x 10 bytes | as stored | Hand-named, read from the code |
| `0x744C` | Open Loop Enrichment Map (Low Cam) | map, 20 rows x 10 columns (rows: RPM at 0x700A; columns: MAP kPa at 0x7000) | (shown = cell x 0.0078125) | Hand-named, read from the code |
| `0x7514` | Open Loop Enrichment Map (High Cam) | map, 20 rows x 10 columns (rows: RPM at 0x701E; columns: MAP kPa at 0x7000) | (shown = cell x 0.0078125) | Hand-named, read from the code |

**`0x7032` Fuel Map (Low Cam)**

How much fuel the engine gets at each engine speed (rows) and engine load (columns) while VTEC is off. A bigger number means more fuel.

In the emulator: With its values raised by a quarter: injector time +23 % at stall test (automatic drive) and +23 % at tip in (and in 37 more legs).

**`0x70FA` Fuel Map (Low Cam) Column Multipliers**

One multiplier for each column of "Fuel Map (Low Cam)": every cell of the column is multiplied by it.

**`0x7104` Fuel Map (High Cam)**

How much fuel the engine gets at each engine speed (rows) and engine load (columns) while VTEC is on. A bigger number means more fuel.

In the emulator: With its values raised by a quarter: injector time +11 % at coast 2 (second warm drive) and +11 % at lift off (and in 2 more legs).

**`0x71CC` Fuel Map (High Cam) Column Multipliers**

One multiplier for each column of "Fuel Map (High Cam)": every cell of the column is multiplied by it.

**`0x71D6` Fuel Map (Low Cam, EGR On)**

Eleven rows the ROM uses in place of the first rows of the low-cam fuel map while exhaust gas recirculation is flowing (flag 219h.6, read from the code; the wiki calls it limp mode). All zero in the factory ROM, which has EGR switched off.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x7244` Fuel Map (Low Cam, EGR On) Column Multipliers**

One multiplier for each column of "Fuel Map (Low Cam, EGR On)": every cell of the column is multiplied by it.

**`0x744C` Open Loop Enrichment Map (Low Cam)**

Fuel multiplier for full load, with the rows and columns of the low-cam fuel map (read at 0x169A, used from 0x16A0 to 0x1758 and at 0x1CFC). When the engine computer enriches under load it takes the place of the coolant fuel correction: the fuel is multiplied by one or the other, never both. 1.00 changes nothing; the factory ROM holds 1.18 over most of the loaded columns and 1.28 at the lowest speeds. Before it is used it is multiplied by the Open Loop Enrichment Coolant Multiplier and limited to 1.34, and it is dropped when the Coolant Fuel Correction (Open Loop, High Load) is the larger of the two. From the code, not seen in the emulator: above 6000 rpm a countdown of 52 ticks starts, and once it has run out, or at once while the coolant is under 75 °C, the multiplier is 1.34 whatever the map says. The wiki calls the map the closed-loop target; other tuning programs call it VE.

In the emulator: With its values raised by a quarter: injector time +14 % at steady load (second warm drive) and +14 % at kick down (automatic drive) (and in 4 more legs).

**`0x7514` Open Loop Enrichment Map (High Cam)**

The high-cam partner of the Open Loop Enrichment Map (Low Cam), read at 0x1686 while VTEC is on. 1.00 changes nothing.

In the emulator: With its values raised by a quarter: injector time +14 % at coast 2 (second warm drive) and +14 % at lift off (and in 2 more legs).


## Ignition

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x724E` | Ignition Map (Low Cam) | map, 20 rows x 10 columns (rows: RPM at 0x700A; columns: MAP kPa at 0x7000) | ° BTDC (shown = cell x 0.25 - 6) | Main map of the maps file |
| `0x7316` | Ignition Map (High Cam) | map, 20 rows x 10 columns (rows: RPM at 0x701E; columns: MAP kPa at 0x7000) | ° BTDC (shown = cell x 0.25 - 6) | Main map of the maps file |
| `0x73DE` | Ignition Map (Low Cam, EGR On) | map, 11 rows x 10 columns (rows: RPM at 0x700A; columns: MAP kPa at 0x7000) | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |

**`0x724E` Ignition Map (Low Cam)**

When the spark fires at each engine speed (rows) and engine load (columns) while VTEC is off, in degrees before the piston reaches the top. A bigger number means an earlier spark.

In the emulator: With its values raised by a quarter: spark +11.1° at cruise 100 (automatic drive) and +9.9° at cruise rich (and in 38 more legs); dwell +2 % at cold tip in (cold drive) and +2 % at cold idle (cold drive) (and in 1 more leg); idle valve duty +4.5 points at cold lift off (cold drive).

**`0x7316` Ignition Map (High Cam)**

When the spark fires at each engine speed (rows) and engine load (columns) while VTEC is on, in degrees before the piston reaches the top. A bigger number means an earlier spark.

In the emulator: With its values raised by a quarter: spark +5.0° at full throttle (second warm drive) and +4.5° at full throttle (and in 2 more legs).

**`0x73DE` Ignition Map (Low Cam, EGR On)**

Eleven rows the ROM uses in place of the first rows of the low-cam ignition map while exhaust gas recirculation is flowing (flag 219h.6, read from the code; the wiki calls it limp mode). All zero in the factory ROM, which has EGR switched off.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.


## Limits

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x1831` | Speed Limit | one byte | km/h (shown = stored) | Hand-named, read from the code |
| `0x584D` | Torque Reduction Request Level Thresholds | grid, 7 x 4 bytes | V (shown = stored x 5 / 256) | Hand-named, read from the code |
| `0x6013` | Debug Mode: Speed Limiter Variant | switch (00 off, FF on) | on / off | High |
| `0x62B8` | Fuel Cut Recovery Fuel Decay Step vs Coolant | curve, 5 points of breakpoint byte + word (breakpoints: temperature byte, °C) | as stored | Medium |
| `0x631F` | Decel Fuel Cut Entry RPM vs Coolant Temp | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | High |
| `0x632D` | Decel Fuel Cut Resume RPM vs Coolant Temp | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | High |
| `0x633B` | Decel Fuel Cut Entry RPM vs Coolant Temp (Automatic) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | High |
| `0x6349` | Decel Fuel Cut Resume RPM vs Coolant Temp (Automatic) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | High |
| `0x6357` | Decel Fuel Cut MAP Threshold vs RPM (Cut Active) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | kPa (shown = stored x 0.36105 + 11.43) | High |
| `0x6363` | Decel Fuel Cut MAP Threshold vs RPM | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | kPa (shown = stored x 0.36105 + 11.43) | High |
| `0x636F` | Decel Fuel Cut MAP Threshold Altitude Offset | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) | kPa (shown = stored x 0.36105) | High |
| `0x6373` | Rev Limit Resume (Low Cam) (Whole Entry) | 6 bytes | as stored | High |
| `0x6375` | Rev Limit Resume (Low Cam) | one word | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x6379` | Rev Limit Cut (Low Cam) (Whole Entry) | 6 bytes | as stored | High |
| `0x637B` | Rev Limit Cut (Low Cam) | one word | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x637F` | Rev Limit Resume (High Cam) (Whole Entry) | 6 bytes | as stored | High |
| `0x6381` | Rev Limit Resume (High Cam) | one word | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x6385` | Rev Limit Cut (High Cam) (Whole Entry) | 6 bytes | as stored | High |
| `0x6387` | Rev Limit Cut (High Cam) | one word | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x653A` | Coolant Fuel Correction (Cylinder Cut Mode) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 64) | Low |
| `0x6548` | Torque Reduction Fuel Factor vs MAP | curve, 7 points of breakpoint byte + byte (breakpoints: MAP code, kPa) | (shown = stored / 256) | Medium |
| `0x65C6` | Torque Reduction Fuel Cut Cylinder Pattern | grid, 1 x 6 bytes | as stored | Medium |
| `0x65CC` | Cylinder Cut Recovery Fuel vs Coolant Temperature | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) | ms (shown = stored x 0.0032) | Medium |
| `0x7A4D` | Speed Limiter Always On | switch (00 off, FF on) | on / off | Hand-named, read from the code |

**`0x1831` Speed Limit**

Road speed of the speed limiter, in km/h. 255 means none. This number is inside an instruction (CMPB 0B4h at 0x182E) of the ROM with number 230; do not use it on another ROM without checking.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x584D` Torque Reduction Request Level Thresholds**

Thresholds for the torque reduction request input 0BFh: the request level is 1 plus the number of rows whose threshold it exceeds (0x10D2 to 0x10E3 with the comparisons at 0x5828). The column depends on engine speed and manifold pressure flags. FFh throughout in the factory ROM, so the request never rises. Among the instructions (0x584D) in the ROM with number 230; the P28 type keeps this table at 0x66EA. Shown as the voltage of the torque reduction request input 0BFh (an A/D channel, top eight bits of 5 V).

**`0x6013` Debug Mode: Speed Limiter Variant**

Values: option byte used only when 6011 is non-zero; bit 7 becomes flag 216h.2, the variant that has the road speed limiter (0x7A3E, 0x1828); with 6011 = 0 the flag is the inverted bit 6 of the gearbox strap input, or 0 when 600B is non-zero.

Code: 0x55D3 to 0x55EC: when r0 (byte 6011) is not zero, LCB A, tbl\_6013; SLLB A; MB 216h.2, C; otherwise RC, and with 600B = 0 the strap sample shifted twice and inverted

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

**`0x62B8` Fuel Cut Recovery Fuel Decay Step vs Coolant**

Values: word, amount subtracted per step from the added fuel 1DEh (4Bh cold, 7Dh warm). Breakpoints: coolant temperature (0C1h). Values shown as stored.

Code: 3FB9..3FBF VCAL 1 (word result, stored at 1E0h); 1E6F..1E77 subtracts 1E0h from 1DEh every fourth pass (counter 17Eh); 1DEh is loaded at 1E8D..1EAD after a fuel cut (counter 17Dh, set from 11Ch.2) and copied to 142h. 3-byte entries: breakpoint, word.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x631F` Decel Fuel Cut Entry RPM vs Coolant Temp**

Values: low-cam rpm code (A0h = 3000 rpm cold, 5Bh = 1422 rpm hot). Breakpoints: coolant temperature (0C1h).

Code: 3EF0/3F00 VCAL 0 on 0C1h, high byte of 17Ah (17Bh); 177C loads it while the cut is not active (11Ch.2 clear), compared with 12Dh at 17BF. Manual gearbox (216h.3 clear).

In the emulator: With its values raised by a quarter: injector time -3 % at cold lift off (cold drive); fuel cut stop 3880 resume 2519 became - rpm at cold lift off (cold drive); number of injections 239 to 622 at cold lift off (cold drive).

**`0x632D` Decel Fuel Cut Resume RPM vs Coolant Temp**

Values: low-cam rpm code (90h = 2500 rpm cold, 40h = 1000 rpm hot). Breakpoints: coolant temperature (0C1h).

Code: 3EED/3EFC VCAL 0 on 0C1h, low byte of word 17Ah (5FB5); 1783 loads it when cut flag 11Ch.2 is set and 17BF compares it with rpm 12Dh. Manual gearbox: selected when 216h.3 is clear (3EF3).

In the emulator: With its values raised by a quarter: injector time -4 % at coast 2 (second warm drive) and -3 % at cold lift off (cold drive) (and in 1 more leg); fuel cut stop 3880 resume 2519 became stop 3880 resume 3649 rpm at cold lift off (cold drive) and stop 4872 resume 905 became stop 4872 resume 1079 rpm at coast 2 (second warm drive) (and in 1 more leg); number of injections 4 to 12 at coast 2 (second warm drive) and 239 to 520 at cold lift off (cold drive) (and in 1 more leg).

**`0x633B` Decel Fuel Cut Entry RPM vs Coolant Temp (Automatic)**

Values: low-cam rpm code. Breakpoints: coolant temperature (0C1h).

Code: Same use as 631F (17Bh, read at 177C); 3EF9 selects it when 216h.3 is set. Bytes identical to 631F.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

**`0x6349` Decel Fuel Cut Resume RPM vs Coolant Temp (Automatic)**

Values: low-cam rpm code. Breakpoints: coolant temperature (0C1h).

Code: Same use as 632D (17Ah, read at 1783); 3EF6 selects it when the automatic flag 216h.3 is set.

In the emulator: With its values raised by a quarter: fuel cut stop 3370 resume 911 became stop 3370 resume 1075 rpm at lift off (automatic drive); number of injections 38 to 58 at lift off (automatic drive). The code read this table only with the automatic gearbox.

**`0x6357` Decel Fuel Cut MAP Threshold vs RPM (Cut Active)**

Values: MAP code threshold (kPa = code x 0.36105 + 11.43), lowered by the barometric offset 17Ch. Breakpoints: engine speed (low-cam rpm code 12Dh).

Code: 176D selects it while the decel fuel cut is active (11Ch.2 set); 8 counts higher than the entry table, so fuel resumes at a higher manifold pressure. Same compare at 1772-5984 into 126h.0. Also read at 1930 while the decel lean-out flag 123h.5 is set.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6363` Decel Fuel Cut MAP Threshold vs RPM**

Values: MAP code threshold (kPa = code x 0.36105 + 11.43), lowered by the barometric offset 17Ch. Breakpoints: engine speed (low-cam rpm code 12Dh).

Code: 1767 selects it while no cut is active (11Ch.2 clear); VCAL 0 at 1772, minus 17Ch, compared with MAP 12Ch at 5984 into 126h.0, which blocks the decel fuel cut at 1856. Also read at 1928 (plus 2) for the 5 percent decel lean-out 154h = F3h, and at 5A9E (plus 10h).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x636F` Decel Fuel Cut MAP Threshold Altitude Offset**

Values: MAP code subtracted from the cut threshold (0 at F9h, 30h at 00h). Breakpoints: barometric sample (0A4h), 2 points, clamped.

Code: 3EE5..3EEB VCAL 2 on 0A4h, stored in 17Ch; subtracted at 1773 and 1940 from the fuel-cut MAP threshold curves tbl\_6363/tbl\_6357 before the compare with MAP 12Ch. Layout: x high, y, x low, y.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6373` Rev Limit Resume (Low Cam) (Whole Entry)**

Values: 3 little-endian words: [0] threshold on word 0B6h (2B1Eh), [2] crank period, rpm = 1875000 / value (0101h = 7296), [4] slope raising the period per unit of 0B6h above [0]. Values shown as stored.

Code: 3F36/3F45 loads word [2]; 3F51..3FA2 ramps 182h (wiki 'Actual Rev Resume') toward it, through 511D (period = [2] + (0B6h - [0]) x [4] / 65536) when warm and above the rpm gate 223h.2; 181A compares with 0ACh. Low cam = 21Fh.1 clear (3F3C). Wiki: 6375 Low Cam Rev Limit Reset. 0B6h looks like the road-speed pulse period (not proven here).

In the emulator: With every byte raised by 2: fuel cut stop 3880 resume 2519 became stop 3880 resume 2428 rpm at cold lift off (cold drive).

**`0x6375` Rev Limit Resume (Low Cam)**

Fuel comes back below this engine speed while VTEC is off. Keep it below the cut.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6379` Rev Limit Cut (Low Cam) (Whole Entry)**

Values: 3 little-endian words: [0] threshold on 0B6h, [2] crank period, rpm = 1875000 / value (00FDh = 7411), [4] slope. Values shown as stored.

Code: 3F39/3F4A loads word [2] of X2; 3F51..3F9F ramps 180h (wiki 'Actual Rev Cut') toward it, same 511D formula; compared with 0ACh at 181A. Low cam (21Fh.1 clear). Wiki: 637B Low Cam Rev Limit Set.

In the emulator: With every byte raised by 2: injector time +403 % at lift off (automatic drive) and +219 % at cold lift off (cold drive) (and in 13 more legs); idle valve duty +4.5 points at cold lift off (cold drive) and -3.4 points at lift off (and in 3 more legs); number of injections 38 to 12 at lift off (automatic drive) and 174 to 85 at tip in (and in 14 more legs).

**`0x637B` Rev Limit Cut (Low Cam)**

Fuel is cut above this engine speed while VTEC is off.

In the emulator: With its values raised by a quarter: injector time +229 % at cold lift off (cold drive).

**`0x637F` Rev Limit Resume (High Cam) (Whole Entry)**

Values: 3 little-endian words as the low-cam entry: threshold on 0B6h, crank period (0101h = 7296 rpm), slope. Values shown as stored.

Code: 3F3F selects it instead of 6373 when 21Fh.1 (high-cam maps in use) is set; result in 182h. Wiki: 6381 High Cam Rev Limit Reset.

In the emulator: With every byte raised by 2: idle valve duty -9.3 points at lift off and -6.1 points at coast 2 (second warm drive).

**`0x6381` Rev Limit Resume (High Cam)**

Fuel comes back below this engine speed while VTEC is on. Keep it below the cut.

In the emulator: With its values raised by a quarter: idle valve duty -0.7 points at lift off.

**`0x6385` Rev Limit Cut (High Cam) (Whole Entry)**

Values: 3 little-endian words as the low-cam entry: threshold on 0B6h, crank period (00FDh = 7411 rpm), slope. Values shown as stored.

Code: 3F42 selects it instead of 6379 when 21Fh.1 is set; result in 180h. Wiki: 6387 High Cam Rev Limit Set; README binds 6387 as the rev limiter period.

In the emulator: With every byte raised by 2: injector time -1 % at full throttle (second warm drive); idle valve duty -5.0 points at lift off and -0.7 points at coast 2 (second warm drive); number of injections 1533 to 995 at full throttle (second warm drive) and 1504 to 1023 at full throttle.

**`0x6387` Rev Limit Cut (High Cam)**

Fuel is cut above this engine speed while VTEC is on. The engine is on the high cam at the limiter, so this is the one that matters at full power.

In the emulator: With its values raised by a quarter: number of injections 1533 to 1174 at full throttle (second warm drive) and 1504 to 1185 at full throttle.

**`0x653A` Coolant Fuel Correction (Cylinder Cut Mode)**

Values: fuel factor byte on the scale of the other coolant corrections (40h = 1.0); stock all FFh. Breakpoints: coolant temperature (0C1h).

Code: 7 (breakpoint, value) pairs, not plain data: 4003..4008 VCAL 0 on 0C1h, stored in 15Eh; 5BBA..5BC2 puts it in the coolant fuel factor 153h in place of the 6034..605E curves when 11Dh.4 is set. 11Dh.4 is set at 1137 next to the mask table tbl\_65c6 (00,00,11,55,77,FF); calling that a cylinder-cut mode is my reading, the mode itself is not identified.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6548` Torque Reduction Fuel Factor vs MAP**

Values: fuel factor, byte / 256 (FFh = no reduction); 7 pairs for VCAL 0 in the first 14 bytes, the remaining 24 bytes are zero and not read. Breakpoints: MAP code 12Ch.

Code: 18D8-18E0 look it up with MAP 12Ch only while the torque-reduction cut is active (11Dh.4, set at 1137); the result goes to 154h at 194D and multiplies the fuel correction at 1D08-1D11. The feature is off in stock (116h.5 clear); the placeholder length of 38 bytes includes unused filler.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x65C6` Torque Reduction Fuel Cut Cylinder Pattern**

Values: 6 bytes, one per request level 2..7 (index = level - 2). Each byte is a mask over 8 consecutive injection events, bit set = that injection is skipped: 00h, 00h, 11h (1 in 4), 55h (1 in 2), 77h (3 in 4), FFh (all). Values shown as stored.

Code: 114D indexes it with r1-2 (request level from analog input ADCR5 in 0BFh and pin P4.6, 107C-1134) and stores the byte in 1CBh; the injection interrupt tests bit 1CCh of 1CBh at 05A2 and skips the injection at 0585. The whole block needs 116h.5, which is clear in stock (option bytes 600B/6016, 5624-5634). That the requester is a traction-control type unit is inferred, not shown.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x65CC` Cylinder Cut Recovery Fuel vs Coolant Temperature**

Values: 7 triplets (coolant byte, word); extra injection amount for a cylinder's first injection after it was cut, injector time units; all FFFFh in stock. Breakpoints: coolant temperature. Values shown as stored. Shown in milliseconds on the scale of the injector pulse (3.2 us per count, as the dead time table, which the emulator confirmed).

Code: 4592: LB A,0C1h, VCAL 1, result to 144h; 0590 (injection interrupt) loads 144h into the per-cylinder addition 3B6h[X1] when flag 11Dh.4 (cylinder-cut mode, set at 1137) is on and the cylinder's cut bit in 1CBh has just cleared. Not plain data: it is a (byte, word) curve. Sits right after the cut patterns tbl\_65c6.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x7A4D` Speed Limiter Always On**

Ticked: the road speed limiter runs even while flag 116h.2 is clear (0x7A3E to 0x7A47). On in the factory ROM, but the speed it cuts at is FFh, so it never acts. Among the instructions (0x7A4D) in the ROM with number 230; the P28 type has the same switch at 0x60EF.


## VTEC

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x11CA` | VTEC Minimum Coolant Temperature | one byte | °C (temperature byte) | Hand-named, read from the code |
| `0x6432` | VTEC Switch Points | grid, 2 x 4 bytes | RPM (low-cam rpm code) | Hand-named, read from the code |
| `0x643A` | VTEC Load Threshold (Copy 1) | curve, 7 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x6448` | VTEC Load Threshold (Copy 2) | curve, 7 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x6456` | VTEC MAP Threshold Altitude Offset | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) | kPa (shown = stored x 0.36105) | High |

**`0x11CA` VTEC Minimum Coolant Temperature**

VTEC comes on only when the coolant is warmer than this. This number is inside an instruction (CMPB 0C1h at 0x11C7) of the ROM with number 230; do not use it on another ROM without checking.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6432` VTEC Switch Points**

Engine speeds at which VTEC switches. Under load: VTEC comes on above On when the manifold pressure is over the VTEC Load Threshold. At any load: VTEC comes on above On whatever the load. It always goes off below the lowest Off. The ROM keeps two copies and a strap on the board chooses one, so change both rows.

In the emulator: With its values raised by a quarter: injector time -2 % at coast 2 (second warm drive) and -2 % at lift off (and in 2 more legs); output VTEC solenoid high 27 to 0 % of the time at lift off and 62 to 0 % of the time at full throttle (second warm drive) (and in 2 more legs).

**`0x643A` VTEC Load Threshold (Copy 1)**

The manifold pressure VTEC needs between the two On speeds, by engine speed. Goes with Copy 1 of VTEC Switch Points.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6448` VTEC Load Threshold (Copy 2)**

The manifold pressure VTEC needs between the two On speeds, by engine speed. Goes with Copy 2 of VTEC Switch Points.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6456` VTEC MAP Threshold Altitude Offset**

Values: MAP code subtracted from the threshold (0 at EEh, 65h at 88h). Breakpoints: barometric sample (0A4h), 2 points, clamped.

Code: 3FDA..3FE0 VCAL 2 on 0A4h, stored in 159h; 11EA..11F8 subtracts it from 158h (the VTEC load threshold from tbl\_643a, stored at 11A7) before the compare with MAP 12Ch that lets VTEC engage.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.


## Fuel Corrections

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x5B80` | MAP Rise Fuel Gain vs Coolant (Above 2000 rpm, Automatic) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | as stored | Hand-named, read from the code |
| `0x5B8E` | MAP Rise Fuel Gain vs Coolant (Above 2000 rpm) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | as stored | Hand-named, read from the code |
| `0x5C1D` | Coolant Fuel Correction (Open Loop, High Load, Settled) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 64) | Hand-named, read from the code |
| `0x601C` | Injection Timing Position by Coolant and Vacuum | grid, 2 x 3 bytes | as stored | Medium |
| `0x6022` | MAP Prediction Delta Dead Band and Limit | grid, 2 x 2 bytes | kPa per sample (shown = stored x 0.36105) | High |
| `0x6026` | MAP Prediction Gain (Rising, Falling) by MAP Band | grid, 3 x 2 bytes | (shown = stored / 16) | High |
| `0x602C` | Coolant Fuel Correction MAP Blend Points | grid, 2 x 4 bytes | kPa (shown = stored x 0.36105 + 11.43) | High |
| `0x6034` | Coolant Fuel Correction (Open Loop, Light Load) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 64) | Hand-named, read from the code |
| `0x6042` | Coolant Fuel Correction (Open Loop, High Load) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 64) | Hand-named, read from the code |
| `0x6050` | Coolant Fuel Correction (Closed Loop, Light Load) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 64) | Hand-named, read from the code |
| `0x605E` | Coolant Fuel Correction (Closed Loop, High Load) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 64) | Hand-named, read from the code |
| `0x606C` | Transient Fuel Coolant Multiplier | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 64) | Hand-named, read from the code |
| `0x607A` | Intake Air Temperature Fuel Correction | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) | (shown = stored / 32768) | Hand-named, read from the code |
| `0x608F` | After-Start Enrichment Decay Rates (Manual) | grid, 1 x 4 words | per firing (shown = stored / 2097152) | High |
| `0x6097` | After-Start Enrichment Decay Rates (Auto, Park/Neutral) | grid, 1 x 4 words | per firing (shown = stored / 2097152) | Medium |
| `0x60A7` | After-Start Fuel vs Coolant Temperature | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) | (shown = stored / 1024) | Hand-named, read from the code |
| `0x6122` | Open Loop MAP Threshold vs RPM | curve, 8 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | kPa (shown = stored x 0.36105 + 11.43) | High |
| `0x6132` | Open Loop MAP Threshold Altitude Offset | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) | kPa (shown = stored x 0.36105) | Medium |
| `0x6136` | Open Loop MAP Threshold vs RPM (High RPM, Delayed) | curve, 8 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | kPa (shown = stored x 0.36105 + 11.43) | Medium |
| `0x6146` | Open Loop Enrichment Coolant Multiplier | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 128) | Medium |
| `0x6152` | Full Throttle TPS Threshold vs RPM (Exit) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | V (shown = stored x 5 / 256) | High |
| `0x615E` | Full Throttle TPS Threshold vs RPM (Enter) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | V (shown = stored x 5 / 256) | High |
| `0x616A` | Open Loop Enrichment Knock Multiplier vs RPM (Low Cam) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | (shown = stored / 128) | High |
| `0x6176` | Open Loop Enrichment Knock Multiplier vs RPM (High Cam) | curve, 6 points of breakpoint byte + byte (breakpoints: linear rpm code, RPM) | (shown = stored / 128) | High |
| `0x6182` | Decel Lean-Out Entry RPM vs Coolant Temp | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | Medium |
| `0x6190` | Decel Lean-Out Exit RPM vs Coolant Temp | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | Medium |
| `0x619E` | Decel Lean-Out Entry RPM vs Coolant Temp (Automatic) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | Medium |
| `0x61AC` | Decel Lean-Out Exit RPM vs Coolant Temp (Automatic) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | Medium |
| `0x61BA` | Individual Cylinder Fuel Trim | grid, 1 x 4 bytes | (shown = stored / 128) | Hand-named, read from the code |
| `0x61BE` | Barometric Fuel Correction Gain | curve, 6 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) | as stored | High |
| `0x61CA` | Barometric Fuel Correction Gain vs MAP | curve, 6 points of breakpoint byte + byte (breakpoints: MAP code, kPa) | x (shown = 1 + stored / 512) | High |
| `0x61D6` | Injector Dead Time vs Battery Voltage | curve, 7 points of breakpoint byte + word (breakpoints: battery voltage, V) | ms (shown = stored x 0.0032) | High |
| `0x61EB` | Acceleration Enrichment vs Throttle Opening Rate (Pulling Away) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High |
| `0x61F1` | Acceleration Enrichment vs Throttle Opening Rate (Below 1600 rpm) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High |
| `0x61F7` | Acceleration Enrichment vs Throttle Opening Rate (Below 1600 rpm, After Fuel Cut) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High |
| `0x61FD` | Acceleration Enrichment vs Throttle Opening Rate (1600 to 2400 rpm) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High |
| `0x6203` | Acceleration Enrichment vs Throttle Opening Rate (1600 to 2400 rpm, After Fuel Cut) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High |
| `0x6209` | Acceleration Enrichment vs Throttle Opening Rate (2400 to 3600 rpm) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High |
| `0x620F` | Acceleration Enrichment vs Throttle Opening Rate (2400 to 3600 rpm, After Fuel Cut) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High |
| `0x6215` | Acceleration Enrichment vs Throttle Opening Rate (Above 3600 rpm) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High |
| `0x621B` | Acceleration Enrichment vs Throttle Opening Rate (Above 3600 rpm, After Fuel Cut) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High |
| `0x6221` | Acceleration Enrichment Decay Thresholds and Rate | grid, 9 x 3 words | as stored | High |
| `0x6257` | Tip-In Fuel Decay Rate vs Coolant Temperature | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) | x (shown = stored / 256) | Medium |
| `0x6269` | Tip-In Fuel Decay Rate vs Coolant Temp (Mid Band) | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) | x (shown = stored / 256) | Medium |
| `0x627B` | Throttle Closing Fuel Reduction vs Closing Rate (Gear 3 and Up, Below 2400 rpm) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | as stored | High |
| `0x6281` | Throttle Closing Fuel Reduction vs Closing Rate (Gear 1-2, Below 2400 rpm) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | as stored | High |
| `0x6287` | Throttle Closing Fuel Reduction vs Closing Rate (Gear 3 and Up, From 2400 rpm) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | as stored | High |
| `0x628D` | Throttle Closing Fuel Reduction vs Closing Rate (Gear 1-2, From 2400 rpm) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | as stored | High |
| `0x6293` | Tip-In Fuel Barometric Factor | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) | (shown = stored / 128) | Medium |
| `0x6297` | Tip-In Fuel Multiplier vs Coolant Temperature | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 128) | Medium |
| `0x62A3` | Fuel Resume Enrichment RPM Drop Threshold vs RPM | curve, 7 points of breakpoint byte + word (breakpoints: low-cam rpm code, RPM) | as stored (period counts over 3 samples) | High |
| `0x62C7` | MAP Rise Fuel Gain vs Coolant Temp | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | as stored | Medium |
| `0x62D5` | MAP Rise Fuel Gain vs Coolant Temp (Automatic) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | as stored | Medium |
| `0x62E3` | MAP Fall Fuel Gain vs Coolant Temp | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | as stored | Medium |
| `0x62F1` | MAP Fall Fuel Gain vs Coolant Temp (Automatic) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | as stored | Medium |
| `0x62FF` | Cranking Fuel vs Coolant Temperature | curve, 8 points of breakpoint byte + word (breakpoints: temperature byte, °C) | ms (shown = stored x 0.0032) | Hand-named, read from the code |
| `0x6317` | Cranking Fuel Factor vs Cranking Speed | curve, 2 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | (shown = stored / 128) | High |
| `0x631B` | Cranking Fuel Factor vs Barometric Pressure | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) | (shown = stored / 128) | High |
| `0x638B` | Fuel Trim by Adjustment Input | grid, 2 x 6 words | (shown = stored / 32768) | Medium |
| `0x6B1B` | MAP Sensor Failure Substitute MAP vs Throttle | curve, 2 points of breakpoint byte + byte (breakpoints: throttle position, V) | kPa (shown = stored x 0.36105 + 11.43) | High |
| `0x6B1F` | Substitute Coolant Temperature While Cranking | grid, 1 x 5 bytes | °C (temperature byte) | High |

**`0x5B80` MAP Rise Fuel Gain vs Coolant (Above 2000 rpm, Automatic)**

Gain on the extra fuel for a rise in manifold pressure above about 2000 rpm, by coolant temperature, with the automatic gearbox (flag 216h.3 set; 0x5B6D to 0x5B77, kept in 1EEh). Among the instructions (0x5B80) in the ROM with number 230; the P28 type keeps it at 0x6400. Shown as stored.

**`0x5B8E` MAP Rise Fuel Gain vs Coolant (Above 2000 rpm)**

The same with the manual gearbox (0x5B73). Among the instructions (0x5B8E) in the ROM with number 230; the P28 type keeps it at 0x640E. Shown as stored.

**`0x5C1D` Coolant Fuel Correction (Open Loop, High Load, Settled)**

The level the high-load open-loop coolant correction fades to after the start (0x5C08 to 0x5C0E, kept in 1ECh): the difference between the two is cut by FAh/256 on each pass (0x5BF3 to 0x5BFF, 0x5C13). 1.00 changes nothing. Among the instructions (0x5C1D) in the ROM with number 230; the P28 type keeps it at 0x6164 with the same bytes.

**`0x601C` Injection Timing Position by Coolant and Vacuum**

Values: 6 bytes: crank position count (0..11, the units of position table 6CEA) at which injection is timed to end. Bytes 0-2 for cold coolant (0C1h &gt;= AEh), 3-5 warmer; within each: high manifold vacuum, medium, low (0A6h against 70h/77h and 30h/38h). Values shown as stored.

Code: 200D-2039 build the index from coolant 0C1h and vacuum 0A6h; 203A reads the byte into r6; 2050-2069 divide the pulse width (3ACh x 5/4) by the crank interval 12Eh and 5C59 subtracts that from the table value to get the injection start position 133h, which the injection interrupt compares with tbl\_6CEA at 055E-0562. That the value is the end of injection is inferred from that subtraction.

In the emulator: With its values raised by a quarter: injector time +231 % at cold lift off (cold drive) and +11 % at cool idle (cold drive) (and in 1 more leg); fuel cut - became stop 1300 resume 1300 rpm at cool idle (cold drive) and stop 3880 resume 2519 became stop 3880 resume 2519 stop 1595 rpm at cold lift off (cold drive); number of injections 239 to 143 at cold lift off (cold drive).

**`0x6022` MAP Prediction Delta Dead Band and Limit**

Values: 2 words: word 0 for rising MAP, word 1 for falling MAP. Low byte = smallest MAP delta (0A8h, MAP code steps per sample) that is predicted at all, high byte = largest delta used. Stock 04h and 20h for both. Values shown as stored.

Code: 0962..0984: X1 = tbl\_6022 (+2 when 21Bh.4 is clear, MAP falling); LC A,[X1] ; CMPB A,r0 with r0 = 0A8h: at or below the low byte 0A7h is the unpredicted MAP (097C); LB A,ACCH then caps r0 at the high byte before the gain from tbl\_6026 is applied.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6026` MAP Prediction Gain (Rising, Falling) by MAP Band**

Values: 3 pairs of gain bytes (rising, falling), gain = byte / 16: pair 0 for previous MAP 0A5h &gt;= B0h, pair 1 for 40h..AFh, pair 2 below 40h. Stock 40h (x4) rising, 30h (x3) falling in all bands.

Code: 095D..098E: DP = tbl\_6026 advanced by 2 per band on 0A5h (CMPB #0B0h, #040h) and by 1 when MAP is falling (21Bh.4 clear); LCB A,[DP] ; MULB with the limited MAP delta r0 ; four SRL. 0993..09A9 adds (rising) or subtracts (falling) the product to the current MAP 235h and stores it in 0A7h, the MAP code used for the fuel column. Skipped below the start rpm (21Ah.2 clear), with SCS on or MAP faults.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x602C` Coolant Fuel Correction MAP Blend Points**

Values: 8 bytes of MAP codes: [0] high point automatic, [1] high point manual, [2] low point automatic, [3] low point manual for open loop; [4]..[7] the same for closed loop. Stock D0h high, 64h/51h low.

Code: 1C77-1C89 pick the 4-byte half by the closed-loop flag 11Dh.0 and the column by 116h.3; CAL 4E4E at 1C94 clamps MAP 12Ch between the two points and interpolates between the two coolant-table factors 15Ah/15Bh (or 15Ch/15Dh, tables 6034/6042/6050 read at 3FE6-4001); result is the correction factor 153h (40h = 1.0) at 1C97.

In the emulator: With its values raised by a quarter: injector time -1 % at cold pull (cold drive).

**`0x6034` Coolant Fuel Correction (Open Loop, Light Load)**

Fuel multiplier by coolant temperature. 1.00 changes nothing; more is richer. Which case each of these curves serves was read from the code that builds the coolant fuel factor (0x1C6F to 0x1C97 and 0x5BC5 to 0x5C02): it blends a light-load and a high-load curve by manifold pressure, with one pair for open loop and one for closed loop. CROME calls this one Open Loop.

In the emulator: With its values raised by a quarter: injector time +22 % at cold idle (cold drive) and +22 % at after start (cold drive) (and in 8 more legs).

**`0x6042` Coolant Fuel Correction (Open Loop, High Load)**

Fuel multiplier by coolant temperature at high manifold pressure in open loop. 1.00 changes nothing; more is richer. It also decides whether the Open Loop Enrichment Map is used: at 0x16FF the map's enrichment is dropped whenever it is smaller than this correction, so the engine gets the larger of the two, not both. That is why raising this curve can take fuel away at full throttle on a warm engine: once it passes the map's enrichment (1.18 in the factory ROM) the enrichment is dropped. CROME calls this one Max Bounds, with a question mark.

In the emulator: With its values raised by a quarter: injector time -13 % at lift off and -13 % at coast 2 (second warm drive) (and in 8 more legs).

**`0x6050` Coolant Fuel Correction (Closed Loop, Light Load)**

Fuel multiplier by coolant temperature at light load in closed loop. 1.00 changes nothing; more is richer. Flat in the factory ROM. CROME calls this one Closed Loop.

In the emulator: With its values raised by a quarter: injector time +22 % at cruise 100 (automatic drive) and +22 % at cruise 60 (automatic drive) (and in 24 more legs).

**`0x605E` Coolant Fuel Correction (Closed Loop, High Load)**

Fuel multiplier by coolant temperature at high manifold pressure in closed loop. 1.00 changes nothing; more is richer. CROME calls this one Auto Tranny, which the code does not bear out.

In the emulator: With its values raised by a quarter: injector time +19 % at load and +18 % at tip in (and in 5 more legs).

**`0x606C` Transient Fuel Coolant Multiplier**

Multiplier by coolant temperature on the extra fuel given when the throttle opens (read at 0x400B, used at 0x129F). 1.00 changes nothing. It is not part of the coolant fuel correction itself.

In the emulator: With its values raised by a quarter: injector time +8 % at cold tip in (cold drive) and +5 % at cold cruise (cold drive) (and in 1 more leg); idle valve duty +4.4 points at cold lift off (cold drive).

**`0x607A` Intake Air Temperature Fuel Correction**

Fuel multiplier by intake air temperature. 1.00 changes nothing; more is richer.

In the emulator: With its values raised by a quarter: injector time +27 % at cold tip in (cold drive) and +25 % at cold cruise (cold drive) (and in 39 more legs).

**`0x608F` After-Start Enrichment Decay Rates (Manual)**

Values: 4 little-endian words, each an 8.8 fixed-point amount subtracted per pass from the after-start factor 160h (2000h = 1.0): word 0 while above the first level 162h, word 1 while above the second level 164h, word 2 below that when intake air is cool (0C0h &gt;= 48h), word 3 below that when intake air is hot. Values shown as stored. Shown as the step taken off the after-start factor (160h, 2000h = 1.00) on each pass of the engine calculation, which runs once per firing; the word is 256 times finer than the factor, its low byte coming off the fraction byte 15Fh (0x1540 to 0x154C).

Code: 1513 selects it when the automatic flag 116h.3 is clear; 1522-153F pick the word by 160h against 162h/164h and by IAT 0C0h; 1540-1552 subtract it from 160h:15Fh until 2000h, and 1575 stores the factor in 14Ah, multiplied into the pulse at 1D66. The start value comes from the coolant table 60A7 at 149F (eCtune PostfuelTable).

In the emulator: With its values raised by a quarter: injector time -7 % at cold tip in (cold drive) and -6 % at cold cruise (cold drive) (and in 5 more legs).

**`0x6097` After-Start Enrichment Decay Rates (Auto, Park/Neutral)**

Values: 4 little-endian 8.8 fixed-point words, same layout as the manual table. Values shown as stored. Shown as the step taken off the after-start factor on each firing, as in the manual table.

Code: 1519 selects it when 116h.3 (automatic) is set and input flag 111h.5 is set; used by 1522-1552 exactly as the manual table. That 111h.5 set means park/neutral comes from the pgmfi.org wiki (A/T gear position input), not from this code. Identical to the manual table in stock.

In the emulator: With its values raised by a quarter: injector time -1 % at after start (automatic drive) and -1 % at idle neutral (automatic drive). The code read this table only with the automatic gearbox.

**`0x60A7` After-Start Fuel vs Coolant Temperature**

Extra fuel just after the engine starts, by coolant temperature. A bigger number is more fuel; the scale is CROME's (stored value / 1024).

In the emulator: With its values raised by a quarter: injector time +20 % at after start (cold drive) and +15 % at cold tip in (cold drive) (and in 13 more legs).

**`0x6122` Open Loop MAP Threshold vs RPM**

Values: MAP code threshold (kPa = code x 0.36105 + 11.43); the code lowers it by the barometric offset 16Eh, or by 20h when the coolant is very hot. Breakpoints: engine speed (low-cam rpm code 12Dh).

Code: 15BD-15C7 looks it up with 12Dh (15C0 also compares the rpm with its 1000 rpm breakpoint byte at +0Ch for flag 127h.3); 15CC-15EF subtract the offsets, 1619-1623 compare with MAP 12Ch into 128h.3 with 8 counts of hysteresis; 16AC-16FF use that flag to leave closed loop and apply the enrichment factor 152h.

In the emulator: With its values raised by a quarter: idle valve duty +4.5 points at cold lift off (cold drive).

**`0x6132` Open Loop MAP Threshold Altitude Offset**

Values: MAP code subtracted from the threshold (0 at EEh, 30h at A0h). Breakpoints: barometric sample (0A4h), 2 points, clamped.

Code: 3FD2..3FD8 VCAL 2 on 0A4h, stored in 16Eh; 15E6 and 15FA subtract it from the rpm curves tbl\_6122 and tbl\_6136, whose result is compared with MAP 12Ch at 1605 (flag 128h.5, feeding the 16A3..16C7 choice of the open-loop fuel factor).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6136` Open Loop MAP Threshold vs RPM (High RPM, Delayed)**

Values: MAP code threshold (kPa = code x 0.36105 + 11.43), lowered by the barometric offset 16Eh. Breakpoints: engine speed (low-cam rpm code 12Dh).

Code: 15F6 uses it instead of the main threshold only when option flag 116h.1 is set, rpm is above about 3900 (127h.0), coolant is not hot (127h.2) and 118h.6 is clear; 1600-1616 compare it with MAP 12Ch into 128h.4/128h.5, which run the delay counters 185h-187h at 162D-1670 and gate enrichment at 16BE. Identical to the main table in stock; what 118h.6 stands for was not traced.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6146` Open Loop Enrichment Coolant Multiplier**

Values: factor byte / 128 (80h = 1.0 cold, 8Bh = 1.086 hot), multiplied into the Open Loop Enrichment Map value (16Dh, used at 0x170B). Breakpoints: coolant temperature (0C1h).

Code: 3FAA..3FB7 VCAL 0, stored in 16Dh; 170B..170E multiplies the halved cell of tbl\_744c/tbl\_7514 (looked up at 169D) by 16Dh / 128 through 50A5 on the way to fuel factor 152h. 3FAF also compares 0C1h with the byte at 6148 (1Fh) to set the hot flag 219h.5 tested at 16FC. What the 744C map is rests on the wiki ('target lambda').

In the emulator: With its values raised by a quarter: injector time +14 % at full throttle (second warm drive) and +14 % at lift off (and in 6 more legs).

**`0x6152` Full Throttle TPS Threshold vs RPM (Exit)**

Values: throttle position threshold, same units as throttle byte 0B9h. Breakpoints: engine speed (low-cam rpm code 12Dh).

Code: 15AB selects it while the full-throttle flag 127h.6 is set; VCAL 0 at 15B4, compared with throttle 0B9h at 15B5, result back to 127h.6. That flag forces the open-loop enrichment path at 16A9-16C9. The base ROM of eCtune has the same pair at 161C-1628 (CloseLoopParamB).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x615E` Full Throttle TPS Threshold vs RPM (Enter)**

Values: throttle position threshold, same units as throttle byte 0B9h. Breakpoints: engine speed (low-cam rpm code 12Dh).

Code: 15B1 selects it while the full-throttle flag 127h.6 is clear (higher values than the exit table, so the pair is a hysteresis); VCAL 0 at 15B4, compared with 0B9h at 15B5, result to 127h.6, used at 16A9. eCtune CloseLoopParamA is the same table (read at its 1622).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x616A` Open Loop Enrichment Knock Multiplier vs RPM (Low Cam)**

Values: fuel factor, byte / 128 (stock all 80h = 1.0), multiplied into the open-loop enrichment only while the knock retard 243h is 0Ch (3 degrees) or more (0x1712 to 0x173A). Breakpoints: engine speed (low-cam rpm code 12Dh).

Code: 172C selects it when the high-cam flag 11Fh.1 is clear; VCAL 0 at 1737, multiplied at 173A (CAL 50A5, /128) with the enrichment from the 744C/7514 map and the coolant factor 16Dh, clamped at 173D-174E and stored as open-loop fuel factor 152h (40h = 1.0) at 1758.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x6176` Open Loop Enrichment Knock Multiplier vs RPM (High Cam)**

Values: fuel factor, byte / 128 (stock all 80h = 1.0), multiplied into the open-loop enrichment only while the knock retard 243h is 0Ch (3 degrees) or more (0x1712 to 0x173A). Breakpoints: engine speed (linear rpm code 0AAh, 35.21 rpm per step).

Code: 1732-1734 select it and the linear rpm code 0AAh when the high-cam flag 11Fh.1 is set; same use as the low-cam table (VCAL 0 at 1737, 173A, result in 152h). The placeholder's engine speed is right but the breakpoints are linear codes, not low-cam codes.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x6182` Decel Lean-Out Entry RPM vs Coolant Temp**

Values: low-cam rpm code (A0h cold, 5Bh hot). Breakpoints: coolant temperature (0C1h).

Code: 3F0E/3F20 VCAL 0, high byte of 1EAh (1EBh); 18FC loads it while 123h.5 is clear, compared with 12Dh at 5A5E. Manual (216h.3 clear). Bytes identical to 631F.

In the emulator: With its values raised by a quarter: injector time +12 % at cold lift off (cold drive).

**`0x6190` Decel Lean-Out Exit RPM vs Coolant Temp**

Values: low-cam rpm code (8Eh cold, 3Eh hot). Breakpoints: coolant temperature (0C1h).

Code: 3F0B/3F1A VCAL 0, low byte of word 1EAh (5FBC); 18F5 loads it when flag 123h.5 (reduction active) is set, 5A5E compares it with 12Dh; above it 1919 sets fuel factor 154h to F3h (DAh automatic), applied as x 154h / 256 at 1D08. Manual (216h.3 clear). Calling the reduction a decel lean-out is my reading.

In the emulator: With its values raised by a quarter: injector time +1 % at cold lift off (cold drive).

**`0x619E` Decel Lean-Out Entry RPM vs Coolant Temp (Automatic)**

Values: low-cam rpm code. Breakpoints: coolant temperature (0C1h).

Code: Same use as 6182 (1EBh, 18FC); 3F17 selects it when 216h.3 is set.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

**`0x61AC` Decel Lean-Out Exit RPM vs Coolant Temp (Automatic)**

Values: low-cam rpm code. Breakpoints: coolant temperature (0C1h).

Code: Same use as 6190 (1EAh, 18F5); 3F14 selects it when 216h.3 is set.

In the emulator: With its values raised by a quarter: injector time +1 % at stop in gear (automatic drive). The code read this table only with the automatic gearbox.

**`0x61BA` Individual Cylinder Fuel Trim**

Fuel multiplier for each injector: the injector time is multiplied by byte / 128 (0x1FC9), so 1.000 changes nothing and more is richer. CROME shows these bytes the other way round (2 - byte / 128), which the code does not bear out.

In the emulator: With its values raised by a quarter: injector time +23 % at load and +23 % at tip in (and in 25 more legs).

**`0x61BE` Barometric Fuel Correction Gain**

Values: gain byte (0 at F8h and above, 32h at 90h and below). Breakpoints: barometric sample (0A4h). Values shown as stored.

Code: 3FC2..3FC8 VCAL 0 on 0A4h, stored in 156h; 1C99..1CB6 multiplies it by the MAP curve tbl\_61ca and adds 200h to form the fuel multiplier word 14Eh used at 1D31. eCtune has a BaroFuelTable (stride 2). Placeholder input is right.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x61CA` Barometric Fuel Correction Gain vs MAP**

Values: gain on the barometric correction, gain = 1 + byte / 512 (stock DAh below code 10h falling to 00h from code 70h). Breakpoints: MAP code 12Ch. Values shown as stored. Shown as the gain itself, 1 + byte / 512.

Code: 1C99-1C9E look it up with 12Ch; 1C9F-1CB6 multiply (200h + value) by the barometric factor 156h (table 61BE read with 0A4h at 3FC2), divide by 512, add 200h and store the fuel factor 14Eh, multiplied into the pulse at 1D31. The placeholder's manifold pressure input is right.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x61D6` Injector Dead Time vs Battery Voltage**

Values: word added to the injector pulse width, timer ticks (64h at FFh, 280h at 54h and below). Breakpoints: battery voltage (0C3h).

Code: 414C..4152 VCAL 1 on 0C3h, word stored in 13Ch; added to the computed pulse width at 140E, 1EFD and 1F9B. eCtune InjectorBatteryOffsetTable (3 bytes per entry) is the same shape. Placeholder input is right.

In the emulator: With its values raised by a quarter: injector time +8 % at lift off (automatic drive) and +8 % at low battery (and in 41 more legs).

**`0x61EB` Acceleration Enrichment vs Throttle Opening Rate (Pulling Away)**

Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh).

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

In the emulator: With its values raised by a quarter: injector time +5 % at cold cruise (cold drive); idle valve duty +4.4 points at cold lift off (cold drive).

**`0x61F1` Acceleration Enrichment vs Throttle Opening Rate (Below 1600 rpm)**

Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh).

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x61F7` Acceleration Enrichment vs Throttle Opening Rate (Below 1600 rpm, After Fuel Cut)**

Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh).

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x61FD` Acceleration Enrichment vs Throttle Opening Rate (1600 to 2400 rpm)**

Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh).

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6203` Acceleration Enrichment vs Throttle Opening Rate (1600 to 2400 rpm, After Fuel Cut)**

Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh).

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6209` Acceleration Enrichment vs Throttle Opening Rate (2400 to 3600 rpm)**

Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh).

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

In the emulator: With its values raised by a quarter: injector time +8 % at cold tip in (cold drive) and +2 % at cold pull (cold drive).

**`0x620F` Acceleration Enrichment vs Throttle Opening Rate (2400 to 3600 rpm, After Fuel Cut)**

Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh).

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6215` Acceleration Enrichment vs Throttle Opening Rate (Above 3600 rpm)**

Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh).

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x621B` Acceleration Enrichment vs Throttle Opening Rate (Above 3600 rpm, After Fuel Cut)**

Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh).

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6221` Acceleration Enrichment Decay Thresholds and Rate**

Values: 9 entries of 3 little-endian words, same entry selection as the acceleration enrichment table: word 0 = level above which the enrichment drops 100 per pass, word 1 = level above which it drops 75 x coolant factor 1E6h, word 2 = final decay rate, multiplied by coolant factor 1E8h. Units are those of the enrichment word 13Ah. Values shown as stored.

Code: 1377-13B7: when no new tip-in, 13Ah is compared with word 0 (1387) and word 1 (1392) of the entry at 6221 + 172h and reduced by 100, by 75 x 1E6h (13A4) or by word 2 x 1E8h (1395-139C), never below the threshold just crossed; result back to 13Ah at 13CA.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6257` Tip-In Fuel Decay Rate vs Coolant Temperature**

Values: 6 triplets (coolant byte, word): decay step factor, 004Dh cold to 0100h hot; step = 4Bh x value (via CAL 50be). Breakpoints: coolant temperature. Values shown as stored. Shown as a factor on the decay step, 1.00 when hot.

Code: 5B7A -&gt; 403A: LB A,0C1h, VCAL 1, stored to 1E6h; 13A4: er0 = 1E6h, A = 4Bh, CAL 50be, result subtracted from the decaying throttle-opening enrichment 13Ah (13AD-13B5) in the middle band of the thresholds from tbl\_6221; tbl\_6269 (-&gt; 1E8h, 5C05) does the same for the last band. The placeholder gives no input; it is coolant temperature.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6269` Tip-In Fuel Decay Rate vs Coolant Temp (Mid Band)**

Values: word multiplier of the decay step (4Dh cold, 100h hot). Breakpoints: coolant temperature (0C1h). Values shown as stored.

Code: 403D..4042 and 5C05..5C06 VCAL 1, word stored in 1E8h; 1395..139C multiplies it by word [4] of the tbl\_6221 entry and subtracts the result from the transient fuel 13Ah when 13Ah is between the two tbl\_6221 thresholds. Below the lower one, tbl\_6257 (1E6h, same bytes) x 4Bh is used at 13A4. 3-byte entries.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x627B` Throttle Closing Fuel Reduction vs Closing Rate (Gear 3 and Up, Below 2400 rpm)**

Values: 4 entries of 6 bytes (VCAL 3 two-point: rate high, word at high, rate low, word at low). Low byte of the result = fuel factor / 256, 00 (from word 0100h) = no reduction. Entry 0: gear 3 and up, rpm code below 8Dh; 1: gear 1-2, below 8Dh; 2: gear 3 and up, 8Dh and above; 3: gear 1-2, 8Dh and above. Breakpoints: throttle closing rate (TPS change 0BDh/0BEh). Values shown as stored.

Code: 1346-1365 needs rpm code 12Dh &gt;= 66h, closing flag 124h.1 and 11Bh.3, picks the entry by current gear 24Fh (&lt; 3 adds 6) and rpm (&gt;= 8Dh adds 12); VCAL 3 at 136A, low byte to 155h at 13BA, which multiplies the correction factor at 1D13-1D1C and recovers by 3 per pass at 1373. The base ROM of eCtune reads its tip-out table the same way at 1357-136F.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6281` Throttle Closing Fuel Reduction vs Closing Rate (Gear 1-2, Below 2400 rpm)**

Values: 4 entries of 6 bytes (VCAL 3 two-point: rate high, word at high, rate low, word at low). Low byte of the result = fuel factor / 256, 00 (from word 0100h) = no reduction. Entry 0: gear 3 and up, rpm code below 8Dh; 1: gear 1-2, below 8Dh; 2: gear 3 and up, 8Dh and above; 3: gear 1-2, 8Dh and above. Breakpoints: throttle closing rate (TPS change 0BDh/0BEh). Values shown as stored.

Code: 1346-1365 needs rpm code 12Dh &gt;= 66h, closing flag 124h.1 and 11Bh.3, picks the entry by current gear 24Fh (&lt; 3 adds 6) and rpm (&gt;= 8Dh adds 12); VCAL 3 at 136A, low byte to 155h at 13BA, which multiplies the correction factor at 1D13-1D1C and recovers by 3 per pass at 1373. The base ROM of eCtune reads its tip-out table the same way at 1357-136F.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6287` Throttle Closing Fuel Reduction vs Closing Rate (Gear 3 and Up, From 2400 rpm)**

Values: 4 entries of 6 bytes (VCAL 3 two-point: rate high, word at high, rate low, word at low). Low byte of the result = fuel factor / 256, 00 (from word 0100h) = no reduction. Entry 0: gear 3 and up, rpm code below 8Dh; 1: gear 1-2, below 8Dh; 2: gear 3 and up, 8Dh and above; 3: gear 1-2, 8Dh and above. Breakpoints: throttle closing rate (TPS change 0BDh/0BEh). Values shown as stored.

Code: 1346-1365 needs rpm code 12Dh &gt;= 66h, closing flag 124h.1 and 11Bh.3, picks the entry by current gear 24Fh (&lt; 3 adds 6) and rpm (&gt;= 8Dh adds 12); VCAL 3 at 136A, low byte to 155h at 13BA, which multiplies the correction factor at 1D13-1D1C and recovers by 3 per pass at 1373. The base ROM of eCtune reads its tip-out table the same way at 1357-136F.

In the emulator: With its values raised by a quarter: injector time -45 % at coast (second warm drive) and -37 % at lift off (automatic drive) (and in 1 more leg).

**`0x628D` Throttle Closing Fuel Reduction vs Closing Rate (Gear 1-2, From 2400 rpm)**

Values: 4 entries of 6 bytes (VCAL 3 two-point: rate high, word at high, rate low, word at low). Low byte of the result = fuel factor / 256, 00 (from word 0100h) = no reduction. Entry 0: gear 3 and up, rpm code below 8Dh; 1: gear 1-2, below 8Dh; 2: gear 3 and up, 8Dh and above; 3: gear 1-2, 8Dh and above. Breakpoints: throttle closing rate (TPS change 0BDh/0BEh). Values shown as stored.

Code: 1346-1365 needs rpm code 12Dh &gt;= 66h, closing flag 124h.1 and 11Bh.3, picks the entry by current gear 24Fh (&lt; 3 adds 6) and rpm (&gt;= 8Dh adds 12); VCAL 3 at 136A, low byte to 155h at 13BA, which multiplies the correction factor at 1D13-1D1C and recovers by 3 per pass at 1373. The base ROM of eCtune reads its tip-out table the same way at 1357-136F.

In the emulator: With its values raised by a quarter: injector time -23 % at cold lift off (cold drive).

**`0x6293` Tip-In Fuel Barometric Factor**

Values: factor byte (80h at E3h and above, 40h at BDh and below). Breakpoints: barometric sample (0A4h), 2 points, clamped.

Code: 3FCA..3FD0 VCAL 2 on 0A4h, stored in 171h; 129A multiplies 170h by it, then by 16Fh (coolant curve 606C) and 14Ch (intake air curve 607A), giving 1E4h, the scale used by 50B1 for transient fuel (1EA2). Layout: x high, y, x low, y.

In the emulator: With its values raised by a quarter: injector time +8 % at cold tip in (cold drive) and +5 % at cold cruise (cold drive) (and in 1 more leg).

**`0x6297` Tip-In Fuel Multiplier vs Coolant Temperature**

Values: fuel factor, byte / 128 (8Ah = 1.08 cold, 20h = 0.25 hot). Breakpoints: coolant temperature.

Code: 5765 (from 4014): LB A,0C1h, VCAL 0 at 4017, stored to 175h; 1EC6: 176h = 1E2h x 175h / 128 (MUL, SLL, ROL), where 1E2h is the throttle-opening enrichment from tbl\_61eb (1338); 176h is a lower bound on the injection amount at 1F88. The placeholder gives no input; it is coolant temperature.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x62A3` Fuel Resume Enrichment RPM Drop Threshold vs RPM**

Values: word: change of crank period over three samples (0B0h, timer counts) above which extra fuel is added after a decel fuel cut. Breakpoints: engine speed (low-cam rpm code 12Dh). Values shown as stored.

Code: For 4 passes after a fuel cut ends (counter 17Dh, 1E53-1E87) 1E7C-1E7F look it up with 12Dh (VCAL 1) and 1E80 compares it with 0B0h (computed at 0789-0791); if rpm is falling (11Bh.7 clear) faster than the threshold, 1E8D-1EA2 add 250/1024 or 125/1024 of the base pulse as 142h, added to the pulse at 1F01.

In the emulator: With its values raised by a quarter: injector time +3 % at idle again (second warm drive).

**`0x62C7` MAP Rise Fuel Gain vs Coolant Temp**

Values: gain byte multiplying the MAP change 0A9h. Breakpoints: coolant temperature (0C1h). Values shown as stored.

Code: Same use as 62D5 (173h, 5B5D, 1DBA); 4021 selects it when the automatic flag 216h.3 is clear.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x62D5` MAP Rise Fuel Gain vs Coolant Temp (Automatic)**

Values: gain byte multiplying the MAP change 0A9h. Breakpoints: coolant temperature (0C1h). Values shown as stored.

Code: 401B..4025 VCAL 0, stored in 173h; 5B5D loads it below rpm code 80h (2000 rpm) when MAP is rising (11Bh.5), 1DB4..1DC6 multiplies it by min(0A9h, 18h) and stores 13Eh. Kept when 216h.3 is set (401E). Above 2000 rpm the curve in code at 5B80/5B8E (1EEh) is used instead.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x62E3` MAP Fall Fuel Gain vs Coolant Temp**

Values: gain byte multiplying the MAP change 0A9h. Breakpoints: coolant temperature (0C1h). Values shown as stored.

Code: Same use as 62F1 (174h, 1DAF); 402E selects it when 216h.3 is clear. Input is coolant temperature (r2 = 0C1h).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x62F1` MAP Fall Fuel Gain vs Coolant Temp (Automatic)**

Values: gain byte multiplying the MAP change 0A9h. Breakpoints: coolant temperature (0C1h). Values shown as stored.

Code: 4028..4032 VCAL 0 (input is r2 = 0C1h, which the placeholder lacked), stored in 174h; 1DAF loads it when MAP is falling (11Bh.5 clear), x min(0A9h, 10h), then VCAL 7 at 1DC2 (taken to be a negation), stored in 13Eh. Kept when 216h.3 is set (402B).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x62FF` Cranking Fuel vs Coolant Temperature**

Injector time while the starter turns the engine, by coolant temperature.

In the emulator: With its values raised by a quarter: injector time +23 % at cranking (cold drive) and +22 % at cranking (second warm drive) (and in 6 more legs).

**`0x6317` Cranking Fuel Factor vs Cranking Speed**

Values: two-point curve (VCAL 2: period high, factor, period low, factor), factor = byte / 128. Stock: 80h at 153 rpm and slower, 5Ah at 407 rpm and faster. Breakpoints: crank period high byte 0ADh (rpm = 1875000 / (256 x byte)).

Code: While cranking (117h.5) 13DA-13E0 looks it up with 0ADh and stores 153h; 13EA-13F2 multiplies it with the barometric factor 152h and the coolant cranking pulse 138h (table 62FF) to give the cranking injection pulse written at 1418-142E.

In the emulator: With its values raised by a quarter: injector time +23 % at cranking (cold drive) and +22 % at cranking (second warm drive) (and in 6 more legs).

**`0x631B` Cranking Fuel Factor vs Barometric Pressure**

Values: two-point curve (VCAL 2: baro high, factor, baro low, factor), factor = byte / 128. Stock: 80h at E3h and above, 5Ah at A7h and below. Breakpoints: barometric sample 0A4h.

Code: 13E2-13E8 looks it up with 0A4h while cranking and stores 152h; 13EA-13F2 multiplies it into the cranking pulse together with 153h and 138h.

In the emulator: With its values raised by a quarter: injector time +23 % at cranking (cold drive) and +22 % at cranking (second warm drive) (and in 6 more legs).

**`0x638B` Fuel Trim by Adjustment Input**

Values: 12 words, factor / 32768 (7852h = 0.94 .. 87AEh = 1.06): words 0..5 indexed by input / 48 above the rpm gate, words 6..11 by the folded remainder (input mod 48, mirrored on odd steps, / 9) below it.

Code: 4079..40A8: analog input 3C2h (wiki 'unused analog input'; F0h and above read as 76h) is split by DIVB 30h; 223h.1 (rpm code above AAh/B0h, about 3400 rpm) picks the half; the word goes to 150h and multiplies the fuel at 1D2B. Bypassed (8000h, input used as ignition trim 241h instead) when bit 1 of option 6000 is set; stock 6000 = 0.

In the emulator: With its values raised by a quarter: injector time +24 % at coast 2 (second warm drive) and +24 % at lift off (and in 39 more legs).

**`0x6B1B` MAP Sensor Failure Substitute MAP vs Throttle**

Values: MAP code (same scale as 235h/0A7h, kPa = code x 0.36105 + 11.43): F0h at throttle 60h, 70h at throttle 20h, clamped outside (VCAL 2 layout: x high, y, x low, y). Breakpoints: throttle position (0B9h, high byte of the throttle sample), two points: 60h and 20h.

Code: 0843..084F: when 212h.2 (code 3 stored) or 212h.4 (code 5 stored) is set the MAP sample is skipped and LB A,0B9h ; MOV X1,#tbl\_6b1b ; VCAL 2 supplies the MAP value that goes to 12Ch/235h (0869..086B) and the delta 0A8h. Not a general curve: 4 bytes, 2 points.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6B1F` Substitute Coolant Temperature While Cranking**

Values: 5 coolant temperature sensor bytes, indexed by countdown timer 2BAh / 20 (index 4 first, 28h hot, down to index 0, DFh cold).

Code: 3BA3..3BB4: with the coolant sensor fault stored (212h.5) and the engine cranking (217h.5) 2BAh (loaded with 63h at 3A42) is divided by 14h, the byte is read and written to 0C1h; when running the fixed value 3Bh is used instead (3BB8).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.


## Ignition Corrections

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x5869` | Torque Reduction Ignition Retard vs RPM (Stage 2, Flag 223h.4 Clear) | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x5895` | Torque Reduction Ignition Retard vs RPM (Stage 2, Flag 223h.4 Set) | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x58E6` | Minimum Ignition Advance (Low Cam) | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x700A) | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x58FA` | Minimum Ignition Advance (Low Cam, Torque Reduction) | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x700A) | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x5B2E` | Tip-In Ignition Retard Hold Count by Gear | grid, 1 x 6 bytes | as stored (firings) | Hand-named, read from the code |
| `0x5B34` | Tip-In Ignition Retard Throttle Factor | curve, 6 points of breakpoint byte + byte (breakpoints: throttle position, V) | (shown = stored / 128) | Hand-named, read from the code |
| `0x656E` | Torque Reduction Ignition Retard vs RPM (Flag 223h.4 Clear) | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° (shown = stored / 4) | Medium |
| `0x659A` | Torque Reduction Ignition Retard vs RPM (Flag 223h.4 Set) | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° (shown = stored / 4) | Medium |
| `0x65E1` | Torque Reduction Base Ignition vs RPM (High Cam) | curve, 22 points of breakpoint byte + byte (breakpoints: linear rpm code, RPM) | ° BTDC (shown = stored x 0.25 - 6) | Medium |
| `0x660D` | Torque Reduction Base Ignition vs RPM (Low Cam) | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° BTDC (shown = stored x 0.25 - 6) | Medium |
| `0x69E6` | Ignition Dwell vs RPM | curve, 8 points of breakpoint byte + byte (breakpoints: linear rpm code, RPM) | ° crank (shown = stored x 45 / 64) | High |
| `0x69F6` | Ignition Dwell Battery Voltage Factor | curve, 9 points of breakpoint byte + byte (breakpoints: battery voltage, V) | x (shown = stored / 64) | High |
| `0x6A1A` | Ignition Delay Compensation Advance vs RPM | curve, 7 points of breakpoint byte + byte (breakpoints: linear rpm code, RPM) | ° (shown = stored / 4) | High |
| `0x6A28` | Part Load Ignition Retard vs Coolant Temperature | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6A34` | Part Load Ignition Retard MAP Fade Points | grid, 1 x 3 bytes | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x6A37` | Cold Engine Ignition Advance (Light Load) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6A45` | Cold Engine Ignition Advance (High Load) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6A53` | Ignition Temperature Correction MAP Blend Points | grid, 1 x 4 bytes | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x6A57` | Hot Engine Ignition Retard (Light Load) | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6A63` | Hot Engine Ignition Retard (High Load) | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6A6F` | Hot Intake Air Ignition Retard | curve, 5 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6A99` | Minimum Ignition Advance (High Cam) | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x701E) | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x6AAD` | Minimum Ignition Advance (High Cam, Torque Reduction) | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x701E) | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x6AC1` | Open-Loop Ignition Advance vs RPM | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° (shown = stored / 4) | Medium |
| `0x6ACD` | Open-Loop Ignition Advance vs RPM (Sustained Load) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° (shown = stored / 4) | Medium |
| `0x6AD9` | Tip-In Ignition Retard Throttle Limit vs Engine Speed | curve, 7 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | V (shown = stored x 5 / 256) | Medium |
| `0x6AE7` | Tip-In Ignition Retard vs Engine Speed | curve, 7 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° (shown = stored / 4) | Medium |
| `0x6AF5` | High Vacuum Ignition Retard vs RPM | curve, 9 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° (shown = stored / 4) | Medium |
| `0x6B34` | Knock Control Failsafe Retard (High Cam) | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x701E) | ° (shown = cell x 0.25) | Hand-named, read from the code |
| `0x6B48` | Knock Control Failsafe Retard (Low Cam) | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x700A) | ° (shown = cell x 0.25) | Hand-named, read from the code |

**`0x5869` Torque Reduction Ignition Retard vs RPM (Stage 2, Flag 223h.4 Clear)**

Ignition retard during torque reduction once the request is above the first threshold row (flag 0A0h.1 set, 0x5810 to 0x5822), in place of Torque Reduction Ignition Retard vs RPM. All FFh in the factory ROM. Among the instructions (0x5869) in the ROM with number 230; the P28 type keeps it at 0x675E.

**`0x5895` Torque Reduction Ignition Retard vs RPM (Stage 2, Flag 223h.4 Set)**

The same while flag 223h.4 is set (0x581B adds 2Ch to the table address). Among the instructions (0x5895) in the ROM with number 230.

**`0x58E6` Minimum Ignition Advance (Low Cam)**

The lowest ignition angle the engine computer will give after all corrections, for each row of the low-cam maps. This table is among the instructions (0x58E6), not in the calibration area, in the ROM with number 230; do not use it on another ROM without checking.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x58FA` Minimum Ignition Advance (Low Cam, Torque Reduction)**

Used in place of Minimum Ignition Advance (Low Cam) while flag 21Dh.4 is set (0x58C1). Among the instructions (0x58FA) in the ROM with number 230; do not use it on another ROM without checking.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x5B2E` Tip-In Ignition Retard Hold Count by Gear**

Number of passes the tip-in ignition retard is held before it decays, by the gear index 24Fh (read at 0x5ADC). Among the instructions (0x5B2E) in the ROM with number 230; the P28 type keeps it at 0x6D9F. Loaded into 24Eh, which the engine calculation counts down at 0x0E12.

**`0x5B34` Tip-In Ignition Retard Throttle Factor**

Multiplier on the tip-in ignition retard by throttle position (0x5B18 to 0x5B25, multiplied with 237h): 1.00 keeps it whole, 0 removes it. Among the instructions (0x5B34) in the ROM with number 230; the P28 type keeps it at 0x6DA5.

**`0x656E` Torque Reduction Ignition Retard vs RPM (Flag 223h.4 Clear)**

Values: ignition retard, byte / 4 deg, stored in 23Bh; stock all FFh (unused). The second curve (659Ah) is taken when 223h.4 is set. Breakpoints: engine speed, low-cam rpm code 236h; two 22-point curves of 44 bytes each.

Code: 597A..0C92..5825: when the request level 1CAh is 1, MOV X1,#tbl\_656e (tbl\_5869 instead when 0A0h.1 is set, +2Ch when 223h.4 = knock retard 243h above 7Fh) ; LB A,236h ; VCAL 0 ; STB A,23Bh (0C9D), one of the retard terms summed at 0EE1 and negated at 5CF3. Level 3 forces FFh (0C95). Level comes from ADCR5H (0BFh) / P4.6 at 107C..1164; who sends it is not shown by the code. Placeholder shape is wrong: these are curves.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x659A` Torque Reduction Ignition Retard vs RPM (Flag 223h.4 Set)**

Values: ignition retard, byte / 4 deg, stored in 23Bh; stock all FFh (unused). The second curve (659Ah) is taken when 223h.4 is set. Breakpoints: engine speed, low-cam rpm code 236h; two 22-point curves of 44 bytes each.

Code: 597A..0C92..5825: when the request level 1CAh is 1, MOV X1,#tbl\_656e (tbl\_5869 instead when 0A0h.1 is set, +2Ch when 223h.4 = knock retard 243h above 7Fh) ; LB A,236h ; VCAL 0 ; STB A,23Bh (0C9D), one of the retard terms summed at 0EE1 and negated at 5CF3. Level 3 forces FFh (0C95). Level comes from ADCR5H (0BFh) / P4.6 at 107C..1164; who sends it is not shown by the code. Placeholder shape is wrong: these are curves.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x65E1` Torque Reduction Base Ignition vs RPM (High Cam)**

Values: base ignition byte that replaces the map value in 244h (map scale, byte x 0.25 - 6 deg); stock all FFh (unused). Breakpoints: engine speed, linear rpm code 0AAh (35.21 rpm per step), 22 points.

Code: 0B36 JBS 21Dh.4 -&gt; 0B7E: LB A,0AAh ; MOV X1,#tbl\_65e1 ; (21Fh.1 set) VCAL 0 ; STB A,244h instead of the 2-D lookup at 0B78. 21Dh.4 is the copy of 11Dh.4, set at 1137 when the request level 1CAh from analog input ADCR5H (0BFh) / P4.6 is 2 or more (107C..1164); the same state cuts cylinders with the masks at 65C6h (1143..1154, 0594..05A5). What sends the request (traction control or similar) is not shown by the code; the whole block needs option flag 116h.5 and inline thresholds that are FFh here. Placeholder shape is wrong: it is a 22-pair curve.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x660D` Torque Reduction Base Ignition vs RPM (Low Cam)**

Values: base ignition byte that replaces the map value in 244h (map scale, byte x 0.25 - 6 deg); stock all FFh (unused). Breakpoints: engine speed, low-cam rpm code 236h, 22 points.

Code: 0B83..0B8C: with 21Dh.4 set and 21Fh.1 clear (low cam) LB A,236h ; MOV X1,#tbl\_660d ; VCAL 0 ; STB A,244h. Same feature and same limits of evidence as 65E1; 21Fh.1 selects between the two. Placeholder shape is wrong: it is a 22-pair curve.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x69E6` Ignition Dwell vs RPM**

Values: dwell angle factor, unknown units: 10h up to 387 rpm rising to B8h at 8976 rpm; multiplied by the battery voltage factor 24Bh (from 69F6h, 3EE2) to give the dwell angle 24Ch/24Dh. Breakpoints: engine speed, linear rpm code 0AAh (35.21 rpm per step), 8 points. Values shown as stored. Shown as crank degrees of coil charge with the battery factor at 1.00: the dwell angle is this value x the battery factor. Measured in the emulator from 800 to 3500 rpm, the coil charged for table x battery factor x 45/4096 degrees to within 0.4% (the battery factor is 40h, 1.00, at 14 V); at 5400 rpm it came out 7% shorter.

Code: 0E87..0EB0: LB A,0AAh ; MOV X1,#tbl\_69e6 ; VCAL 0 ; STB A,24Ah ; MULB with 24Bh ; CAL 532d ; ST A,24Ch (and half of it to 24Dh), which CAL 4e2f at 0FB9/0FD9/0FF9 turns into the coil-on timer values next to the spark angle. eCtune names the same table DwellRpm2Table (6A56h, read at 0DC4 of base273) and the battery one DwellBatteryTable. Placeholder input is right.

In the emulator: With its values raised by a quarter: spark +0.5° at stall test (automatic drive); dwell +27 % at stop in gear (automatic drive) and +27 % at idle in gear (automatic drive) (and in 39 more legs).

**`0x69F6` Ignition Dwell Battery Voltage Factor**

Values: dwell multiplier byte; 8 real pairs (FF..3F), the remaining 10 pairs are padding repeating 00,D9. Breakpoints: battery voltage (0C3h). Shown as a factor, 40h = 1.00 (about 14 V).

Code: 3EDC..3EE2 VCAL 0 on 0C3h, stored in 24Bh; 0E8F..0E9A multiplies it by the rpm dwell curve tbl\_69e6 (24Ah) and stores the dwell word 24Ch. eCtune DwellBatteryTable follows DwellRpm2Table in the same order.

In the emulator: With its values raised by a quarter: spark +0.5° at stall test (automatic drive); dwell +25 % at cold cruise (cold drive) and +25 % at steady load (second warm drive) (and in 39 more legs).

**`0x6A1A` Ignition Delay Compensation Advance vs RPM**

Values: ignition advance, byte / 4 deg, added after all limits: 0 up to 669 rpm, 02h at 986, 09h at 1972, 17h at 3979, 25h at 5986, 3Bh (14.75 deg) at 8976; close to a constant 0.25 ms. Breakpoints: engine speed, linear rpm code 0AAh (35.21 rpm per step), 7 points.

Code: 0E7F..0E85: LB A,0AAh ; MOV X1,#tbl\_6a1a ; VCAL 0 ; STB A,245h; 0F9E and 0FAB add 245h to the final advance to give 246h/247h, the angles passed to the timer set-up (CAL 4e2f). CROME lists 0x6A1A for rtP30 as 'Base Ignition Table ... added ALL THE TIME'; eCtune reads its counterpart (6A7Ah, DwellRpmTable) at 0DBA of base273. 'Delay compensation' is my reading of the linear-in-rpm values. Placeholder input is right.

In the emulator: With its values raised by a quarter: spark +2.0° at full throttle (second warm drive) and +2.0° at full throttle (and in 37 more legs); dwell -1 % at tepid idle (cold drive).

**`0x6A28` Part Load Ignition Retard vs Coolant Temperature**

Degrees of ignition taken out by coolant temperature at part load. It applies only with the option byte 6007 on, above about 1900 rpm, with the intake air warmer than about 12 °C and the flags 21Ah.3 set and 21Ah.4, 21Dh.5 and 213h.1 clear; it comes in a degree at a time and fades out between the two manifold pressures of Part Load Ignition Retard MAP Fade Points (0x0BF6 to 0x0C25). CROME calls this one retard when the intake air is cold.

In the emulator: With its values raised by a quarter: spark -0.4° at cruise rich and -0.4° at cruise lean (and in 2 more legs).

**`0x6A34` Part Load Ignition Retard MAP Fade Points**

The Part Load Ignition Retard is whole at the lower manifold pressure and below, and gone at the upper one and above. The byte between the two is not used.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6A37` Cold Engine Ignition Advance (Light Load)**

Degrees of ignition advance added while the engine is not hot (coolant under about 86 °C), by coolant temperature, at light load. Between the two manifold pressures of Ignition Temperature Correction MAP Blend Points the code blends this curve with the High Load one (0x3DEC, 0x0BD0). It is added only while flag 221h.3 is set. CROME calls this one advance 2.

In the emulator: With its values raised by a quarter: spark +3.3° at cool idle (cold drive) and +3.1° at cold idle (cold drive) (and in 28 more legs); dwell +2 % at cold idle (cold drive) and +1 % at after start (cold drive); idle valve duty +4.5 points at cold lift off (cold drive).

**`0x6A45` Cold Engine Ignition Advance (High Load)**

Degrees of ignition advance added while the engine is not hot, by coolant temperature, at high load; blended with the Light Load curve by manifold pressure. CROME calls this one advance 1.

In the emulator: With its values raised by a quarter: spark +4.4° at cold tip in (cold drive) and +1.6° at cold pull (cold drive) (and in 4 more legs).

**`0x6A53` Ignition Temperature Correction MAP Blend Points**

The manifold pressures between which the Light Load and High Load curves of the cold advance and of the hot retard are blended: at the high point and above the High Load curve is used alone, at the low point and below the Light Load one (0x0BD0, 0x4E4E).

In the emulator: With its values raised by a quarter: spark +2.1° at cold tip in (cold drive).

**`0x6A57` Hot Engine Ignition Retard (Light Load)**

Degrees of ignition taken out while the engine is hot (coolant over about 86 °C), by coolant temperature, at light load; blended with the High Load curve by manifold pressure. All zero in the factory ROM. Read from the code only (0x3DEE, 0x0BE4): the emulator's drives never got the engine that hot. CROME calls this one retard 2.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6A63` Hot Engine Ignition Retard (High Load)**

Degrees of ignition taken out while the engine is hot (coolant over about 86 °C), by coolant temperature, at high load. Read from the code only: the emulator's drives never got the engine that hot. CROME calls this one retard 1.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6A6F` Hot Intake Air Ignition Retard**

Degrees of ignition taken out by intake air temperature. It applies above about 1800 rpm with the manifold pressure over about 68 kPa (0x3E14 to 0x3E3C). CROME calls this one retard by intake air temperature.

In the emulator: With its values raised by a quarter: spark -0.5° at tip in and -0.5° at steady load (second warm drive) (and in 6 more legs); dwell -3 % at steady load (second warm drive).

**`0x6A99` Minimum Ignition Advance (High Cam)**

The lowest ignition angle the engine computer will give after all corrections, for each row of the high-cam maps (read at 0x0EB2, interpolated by row at 0x5079, kept in 249h). -6.00 is the bottom of the scale, so it limits nothing.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6AAD` Minimum Ignition Advance (High Cam, Torque Reduction)**

Used in place of Minimum Ignition Advance (High Cam) while flag 21Dh.4 is set (0x58C1), which the names of the neighbouring tables tie to torque reduction. The same numbers in the factory ROM.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6AC1` Open-Loop Ignition Advance vs RPM**

Values: ignition advance, byte / 4 deg: 0 up to 1500 rpm, 04h at 2000, 0Ch (3 deg) from 2500. Breakpoints: engine speed, low-cam rpm code 236h, 6 points.

Code: 0D08..0D31: when 21Dh.5 is set and rpm code is above 3Ah/40h (93h/97h when the barometric sample 0A4h &lt; DBh), MOV X1,#tbl\_6ac1 ; LB A,236h ; VCAL 0 ; STB A,23Eh, added unsigned at 0EF1. 21Dh.5 copies 11Dh.5, set at 1703/174F where the fuel routine leaves closed loop for the enrichment target (tables 744Ch/7514h); that reading of the flag is the inferred part. Placeholder input is right.

In the emulator: With its values raised by a quarter: spark +0.7° at kick down (automatic drive) and +0.7° at full throttle.

**`0x6ACD` Open-Loop Ignition Advance vs RPM (Sustained Load)**

Values: ignition advance, byte / 4 deg; stock identical to 6AC1. Breakpoints: engine speed, low-cam rpm code 236h, 6 points.

Code: 0D28..0D31: same code as 6AC1; JBR 21Eh.3 keeps tbl\_6ac1, otherwise tbl\_6acd. 21Eh.3 copies 11Eh.3, set at 1673 once MAP has stayed above the lower open-loop threshold for the delay counted in 185h/187h (162D..1670), or always when option flag 116h.1 is clear.

In the emulator: With its values raised by a quarter: spark +0.7° at steady load (second warm drive) and +0.7° at full throttle (second warm drive).

**`0x6AD9` Tip-In Ignition Retard Throttle Limit vs Engine Speed**

Values: throttle position, raw 8-bit sample 0BBh (5Ah to 40h); above it no new retard is started. Breakpoints: engine speed (low-cam rpm code).

Code: 5AC5: LB A,236h, VCAL 0, CMPB A,0BBh, carry to 231h.6. 0DD0: with 231h.6 set a new retard is not triggered (only the running value 237h continues); clear, a rising throttle (21Bh.1, 0BDh &gt;= 10h) starts it at 0DE3. 231h.6 also gates 5CC5. Manual gearbox only (0DA9), 5-120 km/h, coolant warm.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6AE7` Tip-In Ignition Retard vs Engine Speed**

Values: ignition retard before gear scaling, byte / 4 degrees (15h to 40h); result = value x gear factor 250h / 128. Breakpoints: engine speed (low-cam rpm code).

Code: 5AE4 -&gt; 0DF3: LB A,236h, VCAL 0, MULB with r0 = 250h (gear correction), SLL, high byte to 237h (0E30); hold count 24Eh from tbl\_5b2e[gear]. 237h is scaled by a throttle curve (tbl\_5b34, 5B18) into er3 before the terms that are negated at 5CF3, so it retards. The placeholder gives no input; it is engine speed.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6AF5` High Vacuum Ignition Retard vs RPM**

Values: ignition retard, byte / 4 deg: 0 up to 2500 rpm, 0Dh at 2750..2906, 11h (4.25 deg) at 3000..3406, 0 from 3719 rpm. Breakpoints: engine speed, low-cam rpm code 236h, 9 points.

Code: 0D7B..0D9A: when manifold vacuum 0A6h (barometric minus MAP) is at or above 49h/51h (222h.3), coolant 0C1h &lt; 2Eh and 21Dh.5 clear: LB A,236h ; MOV X1,#tbl\_6af5 ; VCAL 0 ; STB A,23Dh, a retard term summed at 0EE9. Why Honda retards in this band at light load is not shown. Placeholder input is right.

In the emulator: With its values raised by a quarter: spark -0.9° at cruise 100 (automatic drive) and -0.6° at lift off (automatic drive) (and in 20 more legs).

**`0x6B34` Knock Control Failsafe Retard (High Cam)**

Degrees of ignition taken out for each row of the high-cam maps when knock control falls back on a fixed retard (read at 0x0CF5, kept in 243h and subtracted from the ignition at 0x0F0A).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x6B48` Knock Control Failsafe Retard (Low Cam)**

Degrees of ignition taken out for each row of the low-cam maps when knock control falls back on a fixed retard (read at 0x0D00).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.


## Idle

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x5D4C` | Idle Feedback Small Error Limit vs Target (Below Target) | grid, 7 x 2 words | per column: Idle target (RPM): RPM; Error limit (period counts): as stored | Hand-named, read from the code |
| `0x5D68` | Idle Feedback Small Error Limit vs Target (Above Target) | grid, 7 x 2 words | per column: Idle target (RPM): RPM; Error limit (period counts): as stored | Hand-named, read from the code |
| `0x5D8F` | Idle Feedback High Speed Error Threshold vs Idle Target | grid, 7 x 2 words | per column: Idle target (RPM): RPM; Error threshold (period counts): as stored | Hand-named, read from the code |
| `0x5DFC` | Idle Valve Open-Loop Air Addition vs Intake Air Temp | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | Hand-named, read from the code |
| `0x5E3E` | Idle Valve Alternator Load Addition Coolant Factor | curve, 5 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 128) | Hand-named, read from the code |
| `0x6639` | Idle Control Switch Thresholds | grid, 5 x 2 bytes | as stored | High |
| `0x6643` | Idle Valve Base Opening vs Coolant Temp (Manual) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | High |
| `0x665E` | Idle Valve Base Opening vs Coolant Temp (Automatic) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | High |
| `0x6679` | Idle Valve Opening While Cranking vs Coolant (Manual) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | High |
| `0x6694` | Idle Valve Opening While Cranking vs Coolant (Automatic) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | High |
| `0x66AF` | After-Start Idle Valve Base Opening vs Coolant (Manual) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | Medium |
| `0x66CA` | After-Start Idle Valve Base Opening vs Coolant (Automatic) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | Medium |
| `0x66E5` | Idle Speed vs Coolant Temperature | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x66FA` | Idle Speed vs Coolant Temperature (After Start) | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x672B` | Off-Idle Engine Speed vs Coolant, Lower (After Start) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | Medium |
| `0x6739` | Off-Idle Engine Speed vs Coolant, Upper (After Start) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | Medium |
| `0x6747` | Idle Feedback Gains (Small RPM Error) | grid, 1 x 3 words | valve counts per period count (shown = stored / 65536) | High |
| `0x674D` | Idle Feedback Gains (Large RPM Error) | grid, 1 x 3 words | valve counts per period count (shown = stored / 65536) | High |
| `0x6753` | Idle Feedback Gains (After Start, RPM Above Target) | grid, 1 x 3 words | valve counts per period count (shown = stored / 65536) | Medium |
| `0x6759` | Idle Feedback Gains (Vehicle Moving or RPM High) | grid, 1 x 3 words | valve counts per period count (shown = stored / 65536) | Medium |
| `0x675F` | Idle Feedback Gains (Default) | grid, 1 x 3 words | valve counts per period count (shown = stored / 65536) | Medium |
| `0x6765` | Idle Feedback Gains (After Brake Release) | grid, 1 x 3 words | valve counts per period count (shown = stored / 65536) | Medium |
| `0x676B` | Idle Learning Vacuum Threshold Offset vs Barometer | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) | kPa (shown = stored x 0.36105) | Medium |
| `0x676F` | Idle Speed Drop Catch Speed vs Coolant Temperature | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | High |
| `0x677D` | Idle Speed Drop Catch Minimum Drop Rate vs Coolant Temp | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) | as stored (period counts over 3 samples) | High |
| `0x6792` | Idle Speed Drop Catch Window vs Coolant Temperature | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | ms (shown = stored x 10.24) | Medium |
| `0x67A0` | Idle Speed Drop Catch Gain vs Coolant Temperature | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | as stored (valve counts per period count) | High |
| `0x67AE` | Alternator Load Speed Factor (ELD, Idle Target Low) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | (shown = stored / 128) | High |
| `0x67BA` | Alternator Load Speed Factor (ELD, Idle Target Mid) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | (shown = stored / 128) | High |
| `0x67C6` | Alternator Load Speed Factor (ELD, Idle Target High) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | (shown = stored / 128) | High |
| `0x67D2` | Alternator Load Speed Factor (No ELD, Idle Target Low) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | (shown = stored / 128) | High |
| `0x67DE` | Alternator Load Speed Factor (No ELD, Idle Target High) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | (shown = stored / 128) | High |
| `0x67EA` | Idle Valve Alternator Load Addition (ELD, Target Low) | curve, 6 points of breakpoint byte + word (breakpoints: as stored) | % (shown = stored / 163.83) | High |
| `0x67FC` | Idle Valve Alternator Load Addition (ELD, Target Mid) | curve, 6 points of breakpoint byte + word (breakpoints: as stored) | % (shown = stored / 163.83) | High |
| `0x680E` | Idle Valve Alternator Load Addition (ELD, Target High) | curve, 6 points of breakpoint byte + word (breakpoints: as stored) | % (shown = stored / 163.83) | High |
| `0x6820` | Idle Valve Alternator Load Addition (No ELD, Target Low) | curve, 6 points of breakpoint byte + word (breakpoints: as stored) | % (shown = stored / 163.83) | High |
| `0x6832` | Idle Valve Alternator Load Addition (No ELD, Target High) | curve, 6 points of breakpoint byte + word (breakpoints: as stored) | % (shown = stored / 163.83) | High |
| `0x6844` | Idle Valve A/C Addition vs Intake Air Temp (Automatic) | curve, 5 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | High |
| `0x6853` | Idle Valve A/C Addition vs Intake Air Temp (Manual) | curve, 5 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | High |
| `0x6862` | Idle Valve A/C Addition Speed Factor | curve, 5 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | (shown = stored / 128) | High |
| `0x689B` | Dashpot Step vs Throttle Closing Rate (Automatic) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | % (shown = stored / 163.83) | Medium |
| `0x68A1` | Dashpot Step vs Throttle Closing Rate (Manual) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | % (shown = stored / 163.83) | Medium |
| `0x68A7` | Dashpot Maximum Opening vs Engine Speed | curve, 5 points of breakpoint byte + word (breakpoints: low-cam rpm code, RPM) | % (shown = stored / 163.83) | High |
| `0x68B6` | Idle Valve Opening on Deceleration vs Speed (High Cam) | curve, 8 points of breakpoint byte + word (breakpoints: linear rpm code, RPM) | % (shown = stored / 163.83) | Medium |
| `0x68CE` | Idle Valve Opening on Deceleration vs Speed (Low Cam) | curve, 8 points of breakpoint byte + word (breakpoints: low-cam rpm code, RPM) | % (shown = stored / 163.83) | Medium |
| `0x68E6` | Idle Valve After-Start Air vs Coolant Temperature | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | High |
| `0x68F8` | Idle Valve After-Start Air Decay Step (Fast) | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % per firing (shown = stored / 163.83) | High |
| `0x690A` | Idle Valve After-Start Air Decay Step (Slow) | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % per firing (shown = stored / 163.83) | High |
| `0x691C` | Idle Valve Air Addition vs Intake Air Temperature | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | Medium |
| `0x692E` | Idle Valve Barometric Correction Factor | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) | (shown = stored / 128) | High |
| `0x6932` | Idle Valve Altitude Air Reference vs Coolant (Manual) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | Medium |
| `0x694D` | Idle Valve Altitude Air Reference vs Coolant (Automatic) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | Medium |
| `0x6968` | Idle Valve Target Current vs Valve Command | grid, 8 x 2 words | per column: Valve command (%): %; Target current (counts): as stored | High |
| `0x6988` | Idle Valve Current Sense Scale vs PWM On-Time | grid, 8 x 2 words | per column: On-time (counts): as stored; Factor: stored/32768 | High |
| `0x6A79` | Idle Ignition Correction vs Speed Error (Below Target) | grid, 4 x 2 words | per column: Speed error (period counts): as stored; Correction (degrees): ° | High |
| `0x6A89` | Idle Ignition Correction vs Speed Error (Above Target) | grid, 4 x 2 words | per column: Speed error (period counts): as stored; Correction (degrees): ° | High |

**`0x5D4C` Idle Feedback Small Error Limit vs Target (Below Target)**

Seven points of two words (0x2F60 to 0x2F69, lookup at 0x4EFE): the idle target as a crank period (rpm = 1875000 / word), falling from FFFFh, and the speed error at or below which the small-error gains are used. Among the instructions (0x5D4C) in the ROM with number 230; the P28 type keeps it at 0x692D.

**`0x5D68` Idle Feedback Small Error Limit vs Target (Above Target)**

The same while the engine speed is above the target (flag 21Ah.5, 0x2F63). Among the instructions (0x5D68) in the ROM with number 230; the P28 type keeps it at 0x6949.

**`0x5D8F` Idle Feedback High Speed Error Threshold vs Idle Target**

Seven points of two words (0x5D84 to 0x5D8C): the idle target as a crank period and the speed error above which the gain set for a moving car or high engine speed is used. Among the instructions (0x5D8F) in the ROM with number 230; the P28 type keeps it at 0x6965.

**`0x5DFC` Idle Valve Open-Loop Air Addition vs Intake Air Temp**

Idle valve opening added to the base opening by intake air temperature, while the idle valve runs without feedback (0x5DEF to 0x5DF9). Among the instructions (0x5DFC) in the ROM with number 230; the P28 type keeps it at 0x69A5 with the same bytes.

**`0x5E3E` Idle Valve Alternator Load Addition Coolant Factor**

Multiplier by coolant temperature on the idle valve opening added for alternator load (0x5E23 to 0x5E35): 1.00 keeps it whole. Among the instructions (0x5E3E) in the ROM with number 230; the P28 type keeps it at 0x6AB0.

**`0x6639` Idle Control Switch Thresholds**

Values: 5 byte pairs (level used while the flag is set, level used while clear): [0-1] alternator FR signal 0C5h, flag 22Ah.0 set above F0h, cleared at or below E0h; [2-3] low-cam rpm code, 22Ah.1 set above 73h, cleared at 66h; [4-5] low-cam rpm code, 22Ah.2 set above E0h, cleared at DDh; [6-7] filtered ELD signal 0F7h, 22Ah.3 set below 30h, cleared at 38h; [8-9] ELD signal, 22Ah.4 set below 70h, cleared at 78h. Values shown as stored.

Code: 2AB1..56E9 run the comparator array CAL 5277 three times with inputs 0C5h (ADCR2H), 236h and 0F7h. 22Ah.0 blocks the alternator step at 2C4A, 22Ah.1 enables the deceleration valve opening (2EA4), 22Ah.2 forces the fixed command 11EBh (2E6F), 22Ah.3 and 22Ah.4 raise the idle target to 810 and 750 rpm (5E7F, 5E97).

In the emulator: With its values raised by a quarter: spark +1.9° at stop in gear (automatic drive) and +1.8° at idle in gear (automatic drive) (and in 6 more legs); idle valve duty +5.3 points at full throttle (second warm drive) and +5.2 points at full throttle (and in 26 more legs).

**`0x6643` Idle Valve Base Opening vs Coolant Temp (Manual)**

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature.

Code: 2B30 selects it when 216h.3 is clear (manual); same use as 665Eh: VCAL 1 with 0C1h at 2B38 stores 276h.

In the emulator: With its values raised by a quarter: idle valve duty +1.0 points at tepid idle (cold drive) and +1.0 points at cold cruise (cold drive) (and in 4 more legs).

**`0x665E` Idle Valve Base Opening vs Coolant Temp (Automatic)**

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature.

Code: 2B27 keeps it when 216h.3 (automatic) is set; VCAL 1 with 0C1h at 2B38 stores 276h, the base term of the valve command once the after-start phase is over (21Ah.0 set: 2EE7, 2FC2, 2E8D).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6679` Idle Valve Opening While Cranking vs Coolant (Manual)**

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature.

Code: 2E62 selects it when 216h.3 is clear (manual); same use as 6694h (27Ah at 2E68).

In the emulator: With its values raised by a quarter: idle valve duty +3.6 points at cranking (cold drive) and +3.1 points at after start (cold drive) (and in 5 more legs).

**`0x6694` Idle Valve Opening While Cranking vs Coolant (Automatic)**

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature.

Code: 2E56: while 217h.5 (cranking or stalled) is set; 2E5C when 216h.3 is set, VCAL 1 with 0C1h at 2E67 into 27Ah, plus 700h/500h from CAL 516b, stored as the command 25Eh (2EC1). 27Ah also seeds the feedback term after the start (2FAA).

In the emulator: With its values raised by a quarter: idle valve duty +1.0 points at idle neutral (automatic drive) and +0.7 points at after start (automatic drive) (and in 1 more leg).

**`0x66AF` After-Start Idle Valve Base Opening vs Coolant (Manual)**

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature.

Code: 2B33 selects it when 216h.3 is clear (manual); same use as 66CAh: VCAL 1 with 0C1h at 2B3F stores 278h, the base term while 21Ah.0 is clear.

In the emulator: With its values raised by a quarter: idle valve duty +0.4 points at idle ac.

**`0x66CA` After-Start Idle Valve Base Opening vs Coolant (Automatic)**

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature.

Code: 2B2A/2B3F: VCAL 1 with 0C1h stores 278h, the base term instead of 276h while 21Ah.0 is clear (2EDB, 2FBD). 21Ah.0 is cleared while cranking (2AFF) and set at 2B23 by road speed, 2000 rpm, an automatic out of park/neutral, a fault, or a warm engine once counter 0E9h is full; calling that phase 'after start' is my reading. Automatic by 216h.3.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x66E5` Idle Speed vs Coolant Temperature**

The idle speed the engine computer aims for at each coolant temperature in normal running. From the code, it is used only while the engine is cold; warm, the target is one of four numbers inside the instructions at 0x2B5C to 0x2BAB (810, 750, 700 and 665 rpm).

In the emulator: With its values raised by a quarter: spark -1.3° at tepid idle (cold drive); idle valve duty -6.6 points at tepid idle (cold drive) and -2.0 points at cool idle (cold drive).

**`0x66FA` Idle Speed vs Coolant Temperature (After Start)**

The idle speed the engine computer aims for at each coolant temperature in the phase after starting, before a flag (21Ah.0) is set; road speed is one of the things that sets it. CROME calls this table idle speed while moving, which the code does not bear out.

In the emulator: With its values raised by a quarter: spark +0.9° at after start (second warm drive) and +0.9° at after start (automatic drive) (and in 1 more leg); idle valve duty -4.2 points at cold idle (cold drive) and -2.4 points at after start (cold drive) (and in 5 more legs).

**`0x672B` Off-Idle Engine Speed vs Coolant, Lower (After Start)**

Values: engine speed, low-cam rpm code (92h cold to 4Dh hot, about 2560 to 1200 rpm); threshold used while flag 21Ah.2 is set. Breakpoints: coolant temperature.

Code: 59C5: X2 = table when 21Ah.0 is clear (cleared while cranking at 2AF5-2B00, set again at 2B23); 2BDE LB A,0C1h, VCAL 0 -&gt; low byte of 292h. 08F9-0903: 21Ah.2 = rpm code 236h above 292h low byte (set) or high byte (clear); the wiki describes 21Ah.2 as ECT v RPM, 1 = RPM above threshold. Also 1B4F, 30DB. tbl\_670f is the same pair for 21Ah.0 set.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6739` Off-Idle Engine Speed vs Coolant, Upper (After Start)**

Values: engine speed, low-cam rpm code (9Ah cold to 5Ah hot, about 2810 to 1400 rpm); threshold used while flag 21Ah.2 is clear. Breakpoints: coolant temperature.

Code: 2BE4: X1 = X2 + 0Eh (second half of tbl\_672b), LB A,0C1h, VCAL 0 -&gt; high byte of 292h (2BEB-2BEE); 08FC: taken as the threshold when 21Ah.2 is clear, so it is the upper point of the hysteresis whose lower point is 672B. Selected with 672B when 21Ah.0 is clear (59BC).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6747` Idle Feedback Gains (Small RPM Error)**

Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Values shown as stored. Shown as word / 65536: valve command counts per count of crank period error (or change, for the derivative).

Code: Selected at 2F6E when period error 0B2h is within the 5D4C/5D68 threshold (5D41..2F6C), the steady idle case; consumed by 2FED..300D into integrator 284h and command 25Ch.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x674D` Idle Feedback Gains (Large RPM Error)**

Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Values shown as stored.

Code: Selected at 2F5D and kept by 2F6C when period error 0B2h exceeds the threshold curve 5D4C/5D68 looked up from target period 258h (5D41); consumed by 2FED..300D into integrator 284h and command 25Ch.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6753` Idle Feedback Gains (After Start, RPM Above Target)**

Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Values shown as stored.

Code: Selected at 2F4F when the car is stationary (21Ah.3 clear), 21Ah.0 clear, run timer 0E9h &lt; 14h and crank period below target 258h (21Ah.5); consumed by 2FED..300D like the other gain sets.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6759` Idle Feedback Gains (Vehicle Moving or RPM High)**

Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Values shown as stored.

Code: Selected at 2F83 when 21Ah.3 is set (road speed above 5 km/h, 2AAB/5E0E), when the throttle is open with rpm above target (2F3B), or when rpm is above target by more than curve 5D8F with countdown 296h running (2F74..2F82); consumed by 2FED..300D.

In the emulator: With its values raised by a quarter: idle valve duty +4.4 points at cold lift off (cold drive).

**`0x675F` Idle Feedback Gains (Default)**

Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Values shown as stored.

Code: DP is preset to it at 2F29 and kept when the throttle is open with rpm below target (5D33, 218h.2 set, 21Ah.5 clear) or just after start with rpm below target (2F4C); 2FED..300D multiply the words by 0B0h/0B2h and 3012..3040 add them to the idle integrator 284h, which ends in valve command 25Ch.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6765` Idle Feedback Gains (After Brake Release)**

Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Values shown as stored.

Code: Selected at 2F58 while timer 2D6h is non-zero; 2D6h is loaded with 8 at 295F when input 211h.4 (brake switch per the wiki) drops; consumed by 2FED..300D.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

**`0x676B` Idle Learning Vacuum Threshold Offset vs Barometer**

Values: counts subtracted from the manifold-vacuum (0A6h) threshold A8h (automatic) or B8h (manual). Breakpoints: barometric sample 0A4h (2 points, clamped). Values shown as stored. Shown in kPa: the manifold vacuum 0A6h is a difference of two readings on the MAP code's scale.

Code: 5A11 loads 0A4h, VCAL 2 at 308F leaves the result in r6, 3090..309F subtract it from A8h/B8h and compare with 0A6h to pick the step (40h or 10h) with which 4F51 at 30BC moves the learned idle valve position 30Ch; the purpose of the vacuum test is inferred.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in the cold drive, with the automatic gearbox.

**`0x676F` Idle Speed Drop Catch Speed vs Coolant Temperature**

Values: pairs (temperature byte, low-cam rpm code): speed the engine must fall through. Breakpoints: coolant temperature.

Code: 2DDA/2DDF: VCAL 0 with 0C1h, compared with 236h at 2DE0 into 22Bh.6 (previous state in 22Bh.7); the catch at 2DF0 starts when the speed drops below it with 21Ah.0 set. Stock bytes equal 670Fh.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x677D` Idle Speed Drop Catch Minimum Drop Rate vs Coolant Temp**

Values: triplets (temperature byte, little-endian word): crank period increase over 3 samples (0B0h) that triggers the catch. Breakpoints: coolant temperature. Values shown as stored.

Code: 2DF0/2DF5: VCAL 1 with 0C1h, compared with 0B0h at 2DF6 (only while speed is falling, 21Bh.7 clear); a faster drop goes to 2E0A, which opens the valve.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6792` Idle Speed Drop Catch Window vs Coolant Temperature**

Values: pairs (temperature byte, timer byte): reload of countdown 2E0h, timer ticks. Breakpoints: coolant temperature. Values shown as stored. Shown in milliseconds: the value is loaded into 2E0h (0x2DFB), which the 10.24 ms timer task counts down.

Code: 2DCC/2DD1: VCAL 0 with 0C1h into 294h, copied to 2E0h at 2DFB whenever the catch is not active; the catch term 260h is kept only while 2E0h is not zero (2E25). The tick length of 2E0h was not traced.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x67A0` Idle Speed Drop Catch Gain vs Coolant Temperature**

Values: pairs (temperature byte, gain byte): valve opening per count of crank period increase 0B0h, result limited to 2000h. Breakpoints: coolant temperature. Values shown as stored.

Code: 2E0A/2E0F: VCAL 0 with 0C1h, multiplied by 0B0h at 2E15, clamped to 2000h and stored in 260h (2E2C), which is added to the valve command at 3044 and 2E8A.

In the emulator: With its values raised by a quarter: idle valve duty +2.1 points at idle neutral 2 (automatic drive).

**`0x67AE` Alternator Load Speed Factor (ELD, Idle Target Low)**

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code).

Code: 2C09: chosen when 258h is A08h or more (target 730 rpm or less) and 217h.6 is set; same use as 67C6h (2C25, 2C29).

In the emulator: With its values raised by a quarter: idle valve duty +0.8 points at low battery and +0.7 points at stall test (automatic drive) (and in 11 more legs).

**`0x67BA` Alternator Load Speed Factor (ELD, Idle Target Mid)**

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code).

Code: 2BFE: chosen when 258h is 964h..A07h (target 731..780 rpm) and 217h.6 is set; same use as 67C6h (2C25, 2C29). The placeholder input (coolant temperature) is wrong.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x67C6` Alternator Load Speed Factor (ELD, Idle Target High)**

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code).

Code: 2BF3: chosen when the idle target period 258h is below 964h (target above 780 rpm) and 217h.6 (ELD in use, option 6015h; see 3CE5) is set; VCAL 0 with 236h at 2C25, MULB by 0C5h at 2C29, the product indexes 680Eh. The placeholder input (coolant temperature) is wrong.

In the emulator: With its values raised by a quarter: idle valve duty +1.4 points at after start (cold drive) and +0.9 points at cold lift off (cold drive) (and in 21 more legs).

**`0x67D2` Alternator Load Speed Factor (No ELD, Idle Target Low)**

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code).

Code: 2C1D: used when 217h.6 is clear and 258h is 964h or more (target 780 rpm or less); same use as 67C6h. Stock bytes equal 67BAh.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x67DE` Alternator Load Speed Factor (No ELD, Idle Target High)**

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code).

Code: 2C12: replaces the ELD set when 217h.6 is clear (2C0F) and 258h is below 964h; same use as 67C6h (2C25, 2C29). Stock bytes equal 67C6h.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x67EA` Idle Valve Alternator Load Addition (ELD, Target Low)**

Values: triplets (load byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: alternator load = FR signal x speed factor / 128.

Code: 2C0C/2C36: VCAL 1 on the product from 67AEh, then as 680Eh (5E23, 2C3A, 268h).

In the emulator: With its values raised by a quarter: idle valve duty +0.5 points at idle brake (second warm drive) and +0.5 points at idle again (second warm drive) (and in 1 more leg).

**`0x67FC` Idle Valve Alternator Load Addition (ELD, Target Mid)**

Values: triplets (load byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: alternator load = FR signal x speed factor / 128.

Code: 2C01/2C36: VCAL 1 on the product from 67BAh, then as 680Eh (5E23, 2C3A, 268h).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x680E` Idle Valve Alternator Load Addition (ELD, Target High)**

Values: triplets (load byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: alternator load = FR signal x speed factor / 128.

Code: 2BF6/2C36: VCAL 1 on the product from 67C6h; the result is scaled by the coolant curve 5E3Eh (5E23), halved when P0.2 is set (2C3A) and slewed into 268h, which is added to the valve command (315A). Paired with 67C6h. The placeholder input (coolant temperature) is wrong.

In the emulator: With its values raised by a quarter: idle valve duty +0.8 points at after start (cold drive) and +0.6 points at cold idle (cold drive) (and in 5 more legs).

**`0x6820` Idle Valve Alternator Load Addition (No ELD, Target Low)**

Values: triplets (load byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: alternator load = FR signal x speed factor / 128.

Code: 2C20/2C36: VCAL 1 on the product from 67D2h, then as 680Eh. The placeholder input (engine speed) is wrong.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x6832` Idle Valve Alternator Load Addition (No ELD, Target High)**

Values: triplets (load byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: alternator load = FR signal x speed factor / 128.

Code: 2C15/2C36: VCAL 1 on the product from 67DEh, then as 680Eh. The placeholder input (engine speed) is wrong: the breakpoints are the FR signal times the speed factor.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x6844` Idle Valve A/C Addition vs Intake Air Temp (Automatic)**

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh), before the speed factor 6862h. Breakpoints: intake air temperature.

Code: 2CBA: only while 226h.4 is set (A/C switch 211h.2 on, set at 4309 beside the A/C clutch output P0.0); 2CBD when 216h.3 is set, VCAL 1 with 0C0h at 2CC8, times 6862h, plus the switch-on step [3D0h], stored in 266h and added to the command at 3107.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6853` Idle Valve A/C Addition vs Intake Air Temp (Manual)**

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh), before the speed factor 6862h. Breakpoints: intake air temperature.

Code: 2CC3 selects it when 216h.3 is clear (manual); same use as 6844h. Stock bytes equal 6844h.

In the emulator: With its values raised by a quarter: idle valve duty +0.6 points at idle ac.

**`0x6862` Idle Valve A/C Addition Speed Factor**

Values: pairs (rpm code, factor byte); factor / 128 multiplies the A/C addition. Breakpoints: engine speed (low-cam rpm code).

Code: 2CCB/2CD0: VCAL 0 with 236h, multiplied at 2CD7 by twice the value from 6844h/6853h; the high word goes into 266h (2D0E), the A/C term of the valve command.

In the emulator: With its values raised by a quarter: idle valve duty +0.6 points at idle ac.

**`0x689B` Dashpot Step vs Throttle Closing Rate (Automatic)**

Values: 2 triplets (rate byte, little-endian word), input clamped to 08h..40h: step added to the dashpot term, idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: throttle movement per sample, 0BDh.

Code: 2D88 when 216h.3 is set; VCAL 3 with 0BDh at 2D93 gives er3, which 2DA5 adds to 262h every 3 ticks (2E1h) while the car moves (21Ah.3) and the throttle is not opening (21Bh.1 clear), and 2DAA subtracts while it opens.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x68A1` Dashpot Step vs Throttle Closing Rate (Manual)**

Values: 2 triplets (rate byte, little-endian word), input clamped to 08h..40h: step added to the dashpot term, idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: throttle movement per sample, 0BDh.

Code: 2D8E when 216h.3 is clear (manual); same use as 689Bh (VCAL 3 at 2D93, 262h at 2DA5/2DAA).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x68A7` Dashpot Maximum Opening vs Engine Speed**

Values: triplets (rpm code, little-endian word): upper limit of the dashpot term, idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: engine speed (low-cam rpm code).

Code: 2D81/2D86: VCAL 1 with 236h into DP; 2DA6/2DC9 and 5D29 clamp the dashpot term 262h to it. 262h is added to the valve command at 3049 when idle feedback is off (228h.5 clear).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x68B6` Idle Valve Opening on Deceleration vs Speed (High Cam)**

Values: triplets (rpm code, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh), 0 = no deceleration opening. Breakpoints: engine speed (linear rpm code 0AAh, 35.21 rpm per step).

Code: 2E95..2EA7: with the high-speed flag 21Ah.2 set, 21Ch.4 set, coolant below 2Eh, road speed 5 km/h or more and 22Ah.1 set; used when 21Fh.1 (high cam) is set, VCAL 1 with 0AAh at 2EB4 into 274h, added to the learned value [30Ch] as command 25Eh. What sets 21Ch.4 was not traced.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x68CE` Idle Valve Opening on Deceleration vs Speed (Low Cam)**

Values: 8 triplets (rpm code, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh), 0 = no deceleration opening. Breakpoints: engine speed (low-cam rpm code).

Code: 2EAF selects it when 21Fh.1 is clear, with 236h as input (2EB2); same use as 68B6h (274h at 2EB5; 228h.6 at 2EB9 makes 3151 use it as the command).

In the emulator: With its values raised by a quarter: idle valve duty +1.5 points at lift off (automatic drive) and +1.3 points at coast 2 (second warm drive) (and in 2 more legs).

**`0x68E6` Idle Valve After-Start Air vs Coolant Temperature**

Values: word added to the idle valve command (same units as 25Ch, 3FFFh = full scale). Breakpoints: coolant temperature.

Code: 30C2..30CA: while cranking/stalled (217h.5) VCAL 1 with 0C1h loads the word into 27Ch, which 3104 adds to the valve command sum 280h; after start it is decayed by the two step tables.

In the emulator: With its values raised by a quarter: idle valve duty +1.9 points at cranking (cold drive) and +1.7 points at after start (cold drive) (and in 13 more legs).

**`0x68F8` Idle Valve After-Start Air Decay Step (Fast)**

Values: word subtracted from the after-start air 27Ch per pass. Breakpoints: coolant temperature. Values shown as stored. Shown on the idle valve opening's scale, taken off the after-start air 27Ch on each pass of the engine calculation (0x30D3, twice per revolution).

Code: 30D3..30E8: with run timer 0E8h &lt; 0Ch, VCAL 1 with 0C1h gives the step subtracted from 27Ch; this table is used when feedback is active (228h.5) and rpm code 236h &gt;= 292h. The placeholder input is wrong: 236h only selects the table, the breakpoints are coolant temperature (30E2).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x690A` Idle Valve After-Start Air Decay Step (Slow)**

Values: word subtracted from the after-start air 27Ch per pass. Breakpoints: coolant temperature. Values shown as stored.

Code: 30DF..30E8: same lookup as the fast table (0C1h, VCAL 1, subtracted from 27Ch), chosen when idle feedback is off (228h.5 clear) or rpm code 236h is below 292h.

In the emulator: With its values raised by a quarter: idle valve duty +4.5 points at cold lift off (cold drive) and -1.2 points at idle in gear (automatic drive) (and in 10 more legs).

**`0x691C` Idle Valve Air Addition vs Intake Air Temperature**

Values: word added to the idle valve command (all zero in this ROM). Breakpoints: intake air temperature.

Code: 30ED..30F3: VCAL 1 with 0C0h stores 27Eh, which 3101 adds to the valve command sum 280h; every value is 0000h so the effect cannot be observed.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x692E` Idle Valve Barometric Correction Factor**

Values: multiplier byte / 128 (80h = 1.00 at F2h, 96h = 1.17 at 91h). Breakpoints: barometric sample 0A4h (2 points, clamped).

Code: 3165..316B: VCAL 2 with 0A4h stores 290h; 318F..319F multiply the valve command by 290h / 128 and 3183..318D use its low 7 bits to weight the altitude term 272h before the sum goes to 25Ch.

In the emulator: With its values raised by a quarter: idle valve duty +13.2 points at cold tip in (cold drive) and +13.2 points at cold lift off (cold drive) (and in 42 more legs).

**`0x6932` Idle Valve Altitude Air Reference vs Coolant (Manual)**

Values: valve-command word; (value - learned position 30Ch) x 2 x (baro factor - 80h) / 256 is added to the command. Breakpoints: coolant temperature.

Code: 3173..318D: same computation as the automatic table, chosen when 216h.3 is clear; result 272h is added to command 25Ch at 31A0.

In the emulator: With its values raised by a quarter: idle valve duty +0.7 points at cranking (cold drive) and +0.7 points at after start (cold drive) (and in 5 more legs).

**`0x694D` Idle Valve Altitude Air Reference vs Coolant (Automatic)**

Values: valve-command word; (value - learned position 30Ch) x 2 x (baro factor - 80h) / 256 is added to the command. Breakpoints: coolant temperature.

Code: 316D..318D: chosen when 216h.3 (automatic) is set; VCAL 1 with 0C1h, minus [30Ch], doubled, scaled by the low 7 bits of 290h into 272h, which 31A0 adds to command 25Ch. Reading as an altitude term rests on the 290h weighting (zero at sea level).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6968` Idle Valve Target Current vs Valve Command**

Values: target coil current word 25Ah; 8 entries of (command word, current word), low byte first. Breakpoints: idle valve command word 25Ch (0..3FFFh). Values shown as stored.

Code: 31C0..31C8: command 25Ch is interpolated by 4EFE (word/word curve) and stored in 25Ah, the target that the current loop at 2889 compares with the scaled AI4 sample (table 6988) and that the valve fault check at 3C5E reads.

In the emulator: With its values raised by a quarter: idle valve duty +6.9 points at cold lift off (cold drive) and +3.8 points at low battery (and in 43 more legs).

**`0x6988` Idle Valve Current Sense Scale vs PWM On-Time**

Values: 8 pairs of little-endian words (on-time descending, factor); factor / 32768 multiplies the coil-current sample 0CCh (ADCR4). Breakpoints: idle valve PWM on-time, word 0C8h (timer counts, period A00h). Values shown as stored.

Code: 286D loads 0C8h, CAL 4efe interpolates the word pairs, 2875 multiplies by 0CCh and stores the measured valve current in 3CEh; 2889 compares it with the target current 25Ah to move the on-time 0C8h (added to TMR1 at 0148). The wiki lists 6988h as 'something to do with IACV pulse'.

In the emulator: With its values raised by a quarter: idle valve duty -4.8 points at lift off and -4.6 points at after start (cold drive) (and in 42 more legs).

**`0x6A79` Idle Ignition Correction vs Speed Error (Below Target)**

Values: ignition advance, byte / 4 deg, limited to 8 (2 deg) by the code: 0 at error 0, 0Ch at 0136h, 0 from 0200h up. Breakpoints: idle speed error 0B2h: crank period word, actual 0ACh minus target period 258h, limited to 0300h; 4 points of (word x, word y). Values shown as stored.

Code: 0BA0..0BB4: X1 = tbl\_6a79 when 21Ah.5 is clear (engine slower than the target idle period 258h) ; CAL 4efe ; min(r6,8) ; stored unnegated in 240h and added at 0EFA. eCtune IdleIgnCorrectionTable (6AECh in its ROM) is read at the same point.

In the emulator: With its values raised by a quarter: spark +0.4° at tepid idle (cold drive); dwell -1 % at tepid idle (cold drive).

**`0x6A89` Idle Ignition Correction vs Speed Error (Above Target)**

Values: ignition retard, byte / 4 deg, limited to 8 (2 deg) by the code: 0 at error 0, 0Ch at 0100h, 0 from 0200h up. Breakpoints: idle speed error 0B2h: crank period word, target period 258h minus actual 0ACh, limited to 0300h; 4 points of (word x, word y). Values shown as stored.

Code: 0B8F..0BB4: with coolant 0C1h &lt; 5Ch, idle flag 218h.0 set and SCS off, L A,0B2h ; X1 = tbl\_6a89 when 21Ah.5 is set (0ACh &lt; 258h, engine faster than target, 09AB..09AF) ; CAL 4efe ; min(r6,8) ; VCAL 7 negates ; STB A,240h, a signed term of the ignition sum (0EFA). Same routine and table shape as eCtune IdleIgnCorrectionTable (its 6AFCh/6AECh pair at 0B80..0B97 of base273).

In the emulator: With its values raised by a quarter: spark -1.4° at low battery and -1.4° at idle brake (second warm drive) (and in 6 more legs).


## Closed Loop

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x60BC` | Long Term Fuel Trim Learning Rates | grid, 3 x 2 words | as stored (gain (word)) | Medium |
| `0x60C8` | Closed Loop Min Coolant Temp vs Intake Temp (Stopped) | curve, 2 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | °C (temperature byte) | Medium |
| `0x60CC` | Closed Loop Min Coolant Temp vs Intake Temp (Moving) | curve, 2 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | °C (temperature byte) | Medium |
| `0x60D0` | Closed Loop Integral Update Interval (Lean, Rich) | grid, 1 x 2 bytes | as stored (firings) | High |
| `0x60D2` | Closed Loop Integral Step | grid, 2 x 6 words | % (shown = stored / 327.68) | High |
| `0x60EA` | Closed Loop Proportional Step | grid, 2 x 6 words | % (shown = stored / 327.68) | High |
| `0x63A3` | Closed Loop Step by Adjustment Input | grid, 4 x 6 words | % (shown = stored / 327.68) | Medium |
| `0x63D3` | Closed Loop Step by Adjustment Input (Automatic) | grid, 4 x 6 words | % (shown = stored / 327.68) | Medium |

**`0x60BC` Long Term Fuel Trim Learning Rates**

Values: 6 little-endian words: gain applied to (short-term correction - stored trim) when updating a long-term trim cell. Pairs for the cells at RAM 300h (idle), 304h (off idle) and 308h (just after idle); first word of each pair for cold coolant, second for coolant code below 2Eh (hot). Stock 0001h cold, 0100h/0200h/0400h hot. Values shown as stored.

Code: 1C28-1C53 choose the cell (X1 = 300h/304h/308h by idle flag 118h.0 and timer 18Eh) and add 2 when coolant 0C1h &lt; 2Eh; 1C55 reads the word, CAL 4F51 at 1C5F multiplies it with the difference to the cell and CAL 50D5 at 1C62 stores the cell limited to 7133h..9862h. The cell roles are read from the flags, not confirmed.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x60C8` Closed Loop Min Coolant Temp vs Intake Temp (Stopped)**

Values: coolant sensor byte the coolant must be below, i.e. warmer than (28h at AEh, 5Ch at A1h). Breakpoints: intake air temperature (0C0h), 2 points, clamped.

Code: 4046..4058: VCAL 2 on 0C0h, then CMPB 0C1h, A sets 219h.2; 1A73 holds the feedback at 8000h (open loop) while 119h.2 is clear, and 41C6 uses it in the oxygen-sensor heater logic. Selected when road speed 0B4h is below 15 km/h (4049).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x60CC` Closed Loop Min Coolant Temp vs Intake Temp (Moving)**

Values: coolant sensor byte the coolant must be below (2Eh at B5h, 87h at A9h). Breakpoints: intake air temperature (0C0h), 2 points, clamped.

Code: Same use as 60C8 (219h.2, 1A73, 41C6); 404F selects it when 0B4h is 15 km/h or more.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x60D0` Closed Loop Integral Update Interval (Lean, Rich)**

Values: 2 bytes: number of passes between integral steps while the oxygen sensor reads lean (byte 0, counter 16Ah) and rich (byte 1, counter 16Bh). Values shown as stored. Counted on each pass of the engine calculation (0x1AD2, which ran twice per revolution in every leg of the emulator's drives).

Code: 1AD2 loads both bytes into the counters 16Ah/16Bh when closed loop starts; 1B36-1B4B decrement the counter for the current sensor state (125h.2, rich picks byte 1 at 7815) and allow an integral step only when it reaches zero, then reload it.

In the emulator: With its values raised by a quarter: injector time +15 % at hot air and -7 % at coast (second warm drive) (and in 16 more legs).

**`0x60D2` Closed Loop Integral Step**

Values: 12 little-endian words, 6 for manual then 6 for automatic (116h.3): step added to (lean) or subtracted from (rich) the short-term correction 148h (8000h = 1.0) per update. Index 0: above about 3900 rpm; 1: rpm code 86h and above; 2: 40h and above; 3: below 40h; 4: idle; 5: correction at its limit (11Eh.4 clear).

Code: 1B5A-1B6C and 781F-782E build the index, 1B7F selects this table when the sensor has not just switched, 1B93-1BA2 add the automatic offset and read the word, 1BF5/1BFF add or subtract it from er1, limited at 1C07-5F58 and stored in 148h at 1C68. With 116h.0 clear the code reads a second copy 1713h bytes higher (1B9D). The base ROM of eCtune has the same step logic at 1BC0-1C20.

In the emulator: With its values raised by a quarter: injector time -6 % at hot air and -6 % at tip in (and in 12 more legs).

**`0x60EA` Closed Loop Proportional Step**

Values: 12 little-endian words, 6 for manual then 6 for automatic, same index as the integral step table: jump applied to the short-term correction 148h (8000h = 1.0) when the oxygen sensor switches. Only the first 24 bytes are read; the remaining 32 are zero filler.

Code: 1B89 selects it when the sensor state has just changed (125h.1 set, 1B86) and PSWL.5 is clear; same index, offset and read at 1B93-1BA2, added or subtracted at 1BF5/1BFF, result in 148h at 1C68.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x63A3` Closed Loop Step by Adjustment Input**

Values: two 12-word sets (the first when 216h.0 is set, the second, at +18h, when clear); in each, words 0..5 indexed by input / 48 and words 6..11 by the folded remainder; step added to the feedback word, / 32768 (0400h = 3.1 %).

Code: 40CF..4144: analog input 3CBh split by DIVB 30h; the two words go to 166h and 168h. 1BEB..1BF5 adds 168h (166h when MAP 12Ch is below 64h) to the oxygen feedback er1 (stored in 148h at 1C68) on the timed step at 1BA9 when MAP is under AEh/A3h. Manual: 216h.3 clear (411F). Which hardware input 3CBh is, is not established.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x63D3` Closed Loop Step by Adjustment Input (Automatic)**

Values: same layout as the manual table: two 12-word sets by 216h.0, each 6 words by input / 48 and 6 by folded remainder; step / 32768.

Code: 4122 selects it instead of 63A3 when the automatic flag 216h.3 is set; same path to 166h/168h and 1BEB..1BF5. Bytes identical to 63A3.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.


## Outputs

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x6417` | EGR Command Scaling by Analog Input | grid, 1 x 5 bytes | (shown = stored / 128) | Low |
| `0x641C` | EGR Map Switch-On Delay vs MAP | curve, 2 points of breakpoint byte + byte (breakpoints: MAP code, kPa) | as stored (firings) | Medium |
| `0x6420` | EGR Map Switch-Off Delay vs MAP | curve, 2 points of breakpoint byte + byte (breakpoints: MAP code, kPa) | as stored (firings) | Medium |
| `0x6424` | Fan and Alternator Control Thresholds | grid, 7 x 2 bytes | as stored | Medium |
| `0x75DC` | EGR Valve Lift Target Map | map, 11 rows x 10 columns (rows: RPM at 0x700A; columns: MAP kPa at 0x7000) | (shown = cell x 1) | Hand-named, read from the code |

**`0x6417` EGR Command Scaling by Analog Input**

Values: 5 bytes, factor = byte / 128, indexed by (analog sample 3C4h + 1Fh) / 64, with index 4 when that sum overflows. Stock FFh x4, 80h.

Code: 2190-21A3 build the index from the multiplexed analog sample 3C4h and read the byte; 21A8-21B1 multiply it with the EGR lift target from map 75DC plus trim 2F1h (2158-218F) and 21B7 stores the command 2F3h. Runs only with the EGR option 116h.7 (off in stock). Which sensor 3C4h is was not found; it is read nowhere else.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x641C` EGR Map Switch-On Delay vs MAP**

Values: delay in passes of the engine calculation (counted down once per pass at 0A8A), loaded into 386h; stock FFh at both points (VCAL 2 layout: x high, y, x low, y). Breakpoints: MAP code 235h, two points (FFh and 00h). Values shown as stored.

Code: 0A72..0A83: on a change of 226h.5 (EGR lift 2F2h above the inline threshold at 0A48, FFh in this calibration) with 226h.5 now set, LB A,235h ; VCAL 2 loads timer 386h; while it runs 219h.6 keeps its old state (0A84..0A8F). 219h.6 selects the 11-row alternative fuel and ignition maps 71D6h/73DEh (1259, 0B61). Only runs with 216h.7 (option 6009h, 00 here) and 216h.3 set. EGR is inferred from ADCR3H -&gt; 2F5h/2F2h (29A1..29E6), code 12 and the wiki's name for 6009h. Placeholder input is right.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x6420` EGR Map Switch-Off Delay vs MAP**

Values: delay in passes of the engine calculation, loaded into 387h; stock FFh at both points (VCAL 2 layout). Breakpoints: MAP code 235h, two points (FFh and 00h). Values shown as stored.

Code: 0A75..0A83: same code as 641C; selected when 226h.5 has just cleared (JBS 226h.5 skips INC DP / MOV X1,#tbl\_6420), timer 387h, during which 219h.6 stays set so the alternative maps stay in use. Same conditions and same inference as 641C.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x6424` Fan and Alternator Control Thresholds**

Values: 7 hysteresis pairs (release byte, set byte) into flags 224h.1-.7: bytes 0-1 engine speed low-cam rpm code (98/A8, about 2750/3250 rpm); 2-3, 4-5, 6-7 road speed km/h (10/30, 60/64, 60/64); 8-9, 10-11 filtered electrical load 0F7h (set below 80h / 60h, released at 88h / 70h); 12-13 coolant sensor byte (set below 26h = hotter, released at 29h). Values shown as stored.

Code: 436E: X1 = table, CAL 5277 (comparator array) with r2 = 236h, then 0B4h x3, then 0F7h x2 and 0C1h x1 inverted (PSWL.4); flags 224h.1-.7 are tested only at 43A9-4440, the code that drives P0.3 (wiki: fan) and P0.2 (wiki: alternator control). Which output each pair gates was not fully traced.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x75DC` EGR Valve Lift Target Map**

Eleven rows read at 0x215E, next to the EGR test-mode curve; all zero in the factory ROM. Named from the P28 type, where the map in the same place is stored as the EGR valve command. The rows and columns shown are those of the main maps, which was not checked for this map. Shown as stored.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.


## Automatic Gearbox

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x609F` | After-Start Enrichment Decay Rates (Auto, In Gear) | grid, 1 x 4 words | per firing (shown = stored / 2097152) | Medium |
| `0x6403` | Gear Detection Thresholds | grid, 1 x 4 words | km/h per 1000 rpm (shown = stored x 256000 / 1875000) | High |
| `0x645A` | Lock-Up Speed, RPM and Throttle Switch Points | grid, 19 x 2 bytes | as stored | Medium |
| `0x6480` | Lock-Up Throttle Line Margin vs Road Speed | curve, 7 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | Medium |
| `0x648E` | Lock-Up Release Throttle vs Road Speed (D3) | curve, 12 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | High |
| `0x64A6` | Lock-Up Re-Engage Throttle vs Road Speed (D3) | curve, 12 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | High |
| `0x64BE` | Lock-Up Release Throttle vs Road Speed (D4) | curve, 12 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | High |
| `0x64D6` | Lock-Up Re-Engage Throttle vs Road Speed (D4) | curve, 12 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | High |
| `0x64EE` | Lock-Up Throttle Open Threshold vs Road Speed (Clear) | curve, 5 points of breakpoint byte + byte (breakpoints: road speed, km/h) | as stored (throttle counts above closed) | High |
| `0x64F8` | Lock-Up Throttle Open Threshold vs Road Speed (Set) | curve, 5 points of breakpoint byte + byte (breakpoints: road speed, km/h) | as stored (throttle counts above closed) | High |
| `0x6502` | Lock-Up Slip Control Throttle Low Limit (3rd Gear) | curve, 7 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | Medium |
| `0x6510` | Lock-Up Slip Control Throttle High Limit (3rd Gear) | curve, 7 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | Medium |
| `0x651E` | Lock-Up Slip Control Throttle Low Limit (4th Gear) | curve, 7 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | Medium |
| `0x652C` | Lock-Up Slip Control Throttle High Limit (4th Gear) | curve, 7 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | Medium |
| `0x686C` | Idle Valve In-Gear Addition vs Coolant Temp (Automatic) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | High |
| `0x6887` | Idle Valve In-Gear Addition vs Idle Target (Automatic) | grid, 5 x 2 words | per column: Idle target (RPM): RPM; Opening (%): % | High |
| `0x69A8` | Shift-Up Indicator Condition Thresholds | grid, 11 x 2 bytes | as stored | Medium |
| `0x69BE` | Shift-Up Indicator Road Speed by Gear and Condition | grid, 10 x 4 bytes | km/h (shown = stored) | Medium |
| `0x6B07` | A/T Brake Stall Ignition Retard vs Throttle | curve, 6 points of breakpoint byte + byte (breakpoints: throttle position, V) | ° (shown = stored / 4) | High |
| `0x6B13` | Tip-In Ignition Retard Gear Factor | grid, 1 x 5 bytes | (shown = stored / 128) | High |

**`0x609F` After-Start Enrichment Decay Rates (Auto, In Gear)**

Values: 4 little-endian 8.8 fixed-point words, same layout as the manual table. Values shown as stored. Shown as the step taken off the after-start factor on each firing, as in the manual table.

Code: 151F selects it when 116h.3 (automatic) is set and input flag 111h.5 is clear; used by 1522-1552 exactly as the manual table. The meaning of 111h.5 (gear position input) is taken from the pgmfi.org wiki.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

**`0x6403` Gear Detection Thresholds**

Values: 4 words, ascending: road speed km/h x crank period / 256 (about 7324 x km/h per rpm); upper limits of gears 1 to 4, above the last = gear 5. Values shown as stored. Shown as road speed per 1000 rpm: the stored word is km/h x crank period / 256, and rpm = 1875000 / period.

Code: 3EB6..3ECB multiplies 0B4h by crank period 0ACh and counts the words it exceeds; 3ED4 stores gear number 1..5 in 24Fh (wiki 'Current gear'). eCtune GearRatioTable (4 words) agrees. Skipped (gear 1) on speed-sensor fault flags 217h.5/214h.0; automatic (216h.3) forces 5.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x645A` Lock-Up Speed, RPM and Throttle Switch Points**

Values: 19 pairs (clear threshold, set threshold): pairs 0-7 road speed km/h for flags 22Ch.0-7, pairs 8-15 road speed for 22Dh.0-7, pair 16 road speed for 22Eh.0, pair 17 low-cam rpm code 236h for 22Eh.1, pair 18 throttle byte 0B9h for 22Eh.2. Values shown as stored.

Code: 3272..32A1 walk it with helper 5277 (flag set when the value exceeds the second byte, cleared below the first) against 0B4h, 236h and 0B9h; the flags gate the lock-up routine 32A8..3384 (P0.4). The role of each individual flag was not traced.

In the emulator: With its values raised by a quarter: output lock-up high 48 to 61 % of the time at lift off (automatic drive). The code read this table only with the automatic gearbox.

**`0x6480` Lock-Up Throttle Line Margin vs Road Speed**

Values: throttle sensor counts (0B9h) subtracted from the lock-up throttle lines. Breakpoints: road speed km/h.

Code: 31DE..31E4 look it up with 0B4h into r4; 3200/3220 subtract it from the D3/D4 throttle lines before comparing with 0B9h to set 22Eh.4/22Eh.6, which reload hold timer 2CEh at 33BB..33C6 in the lock-up solenoid routine (P0.4 at 3387).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

**`0x648E` Lock-Up Release Throttle vs Road Speed (D3)**

Values: throttle sensor byte 0B9h above which lock-up is released (FAh = never). Breakpoints: road speed km/h.

Code: 31E5..31F8: looked up with 0B4h, compared with 0B9h while 22Eh.5 is clear, sets 22Eh.5; with selector input 211h.6 (D3) 22Eh.5 reloads timer 2CDh at 336B, which blocks lock-up solenoid A (P0.4, 3387).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

**`0x64A6` Lock-Up Re-Engage Throttle vs Road Speed (D3)**

Values: throttle sensor byte 0B9h below which lock-up is allowed again. Breakpoints: road speed km/h.

Code: 31EC..31F8: looked up with 0B4h, compared with 0B9h while 22Eh.5 is set (hysteresis partner of the D3 release line), clears 22Eh.5 used at 336B for P0.4.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

**`0x64BE` Lock-Up Release Throttle vs Road Speed (D4)**

Values: throttle sensor byte 0B9h above which lock-up is released (FAh = never). Breakpoints: road speed km/h.

Code: 3205..3218: looked up with 0B4h, compared with 0B9h while 22Eh.7 is clear, sets 22Eh.7; with 211h.6 clear (D4) 22Eh.7 reloads timer 2CDh at 335C..335F, which blocks lock-up solenoid A (P0.4, 3387).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

**`0x64D6` Lock-Up Re-Engage Throttle vs Road Speed (D4)**

Values: throttle sensor byte 0B9h below which lock-up is allowed again. Breakpoints: road speed km/h.

Code: 320C..3218: looked up with 0B4h, compared with 0B9h while 22Eh.7 is set (hysteresis partner of the D4 release line), clears 22Eh.7 used at 335C for P0.4.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

**`0x64EE` Lock-Up Throttle Open Threshold vs Road Speed (Clear)**

Values: scaled throttle counts (0BCh) above the learned closed position [311h]. Breakpoints: road speed km/h. Values shown as stored.

Code: 325B..326F: used while 22Eh.3 is set; value + [311h] is compared with 0BCh and the result written to 22Eh.3 (throttle open), which selects the powered or coasting lock-up conditions at 3335 for P0.4.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

**`0x64F8` Lock-Up Throttle Open Threshold vs Road Speed (Set)**

Values: scaled throttle counts (0BCh) above the learned closed position [311h]. Breakpoints: road speed km/h. Values shown as stored.

Code: 3263..326F: used while 22Eh.3 is clear (the higher, switch-on side of the hysteresis); value + [311h] compared with 0BCh sets 22Eh.3, tested at 3335.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

**`0x6502` Lock-Up Slip Control Throttle Low Limit (3rd Gear)**

Values: throttle sensor byte 0B9h, lower edge of the slip-control window. Breakpoints: road speed km/h.

Code: 3228..322C store it in 29Fh; 3235..323E set 22Fh.3 when 29Fh &lt; 0B9h &lt;= 2A0h, and 3413/342E use 29Fh - 0B9h to shape the slip target for lock-up solenoid B duty (298h -&gt; 0DFh at 35A0). Used when 22Fh.7 is set, whose speed ratio constant 397Eh against 57D6h (34E4) gives 1.53 = 3rd/4th; the gear label is inferred from that.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

**`0x6510` Lock-Up Slip Control Throttle High Limit (3rd Gear)**

Values: throttle sensor byte 0B9h, upper edge of the slip-control window. Breakpoints: road speed km/h.

Code: 322E..3233 store it in 2A0h; 3235..323E use it as the upper bound of 22Fh.3 and 3539/3549 use 2A0h - 0B9h for the solenoid B duty when 22Fh.7 is set.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

**`0x651E` Lock-Up Slip Control Throttle Low Limit (4th Gear)**

Values: throttle sensor byte 0B9h, lower edge of the slip-control window. Breakpoints: road speed km/h.

Code: 3241..3246: input is road speed (r4 = 0B4h saved at 3227), stored in 2A1h; 324F..3258 set 22Fh.4 when 2A1h &lt; 0B9h &lt;= 2A2h, and 3422 uses 2A1h when 22Fh.7 is clear (ratio constant 57D6h).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

**`0x652C` Lock-Up Slip Control Throttle High Limit (4th Gear)**

Values: throttle sensor byte 0B9h, upper edge of the slip-control window. Breakpoints: road speed km/h.

Code: 3248..324D: input is road speed (r4 = 0B4h), stored in 2A2h; upper bound of 22Fh.4 at 324F and read at 3543 for the solenoid B duty when 22Fh.7 is clear.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

**`0x686C` Idle Valve In-Gear Addition vs Coolant Temp (Automatic)**

Values: 9 triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature.

Code: 2D39: reached only for an automatic (2D12) with the park/neutral input 211h.5 clear (5CF8); VCAL 1 with 0C1h; the result, or the larger value from 6887h when warm, is stored in 264h and added to the command at 30F5.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the automatic gearbox.

**`0x6887` Idle Valve In-Gear Addition vs Idle Target (Automatic)**

Values: 5 pairs of little-endian words (target period descending, value): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: idle target crank period, word 258h (rpm = 1875000 / value). Values shown as stored.

Code: 2D44: when coolant 0C1h is below 34h (warm), CAL 4efe interpolates the word pairs with 258h; 2D4C keeps the larger of this and the 686Ch value, stored in 264h (2D51).

In the emulator: With its values raised by a quarter: idle valve duty +1.9 points at kick down (automatic drive) and +1.8 points at cruise 100 (automatic drive) (and in 6 more legs). The code read this table only with the automatic gearbox.

**`0x69A8` Shift-Up Indicator Condition Thresholds**

Values: 11 hysteresis pairs (release byte, set byte): 4 x manifold vacuum 0A6h (PA-MAP, set when below) -&gt; 22Dh.0-.3; 1 x MAP code 235h -&gt; 22Dh.4; 1 x throttle 0B9h -&gt; 22Dh.5; 2 x engine speed low-cam rpm code 236h -&gt; 22Dh.6-.7; 3 x road speed km/h 0B4h -&gt; 22Eh.0-.2; all FFh in stock (function unused). Values shown as stored.

Code: 45EC: X1 = table, DP = 22Dh, CAL 5277 with r2 = 0A6h (inverted) x4, 574F r2 = 235h, 5755 r2 = 0B9h, 4608 r2 = 236h x2, 4610 DP = 22Eh r2 = 0B4h x3. Reached only when 227h.3 is set and 216h.3 (automatic) is clear; the flags feed the gear/speed logic 4649-47E8 that ends in MB P0.5,C. 'Shift-up indicator' is inferred from that logic (gear, speed per gear, neutral and brake switches).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the shift-up indicator switched on.

**`0x69BE` Shift-Up Indicator Road Speed by Gear and Condition**

Values: 40 road-speed bytes (km/h): index = condition offset (0, 4, 8, 0Ch, 10h, 14h, 18h, 1Ch or 22h, chosen from coolant/intake temperature, vacuum flags and 216h.0) + gear - 1 (+2 in two cases); all FFh in stock.

Code: 4768: ADD A,#tbl\_69be with A = X1 offset + gear 24Fh - 1 (4740-4763), byte stored in 3A9h and compared with road speed 0B4h at 4795 (flag 22Fh.6), which with neutral switch 211h.5 and brake 211h.4 timers decides P0.5 at 47E8.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only with the shift-up indicator switched on.

**`0x6B07` A/T Brake Stall Ignition Retard vs Throttle**

Values: ignition retard, byte / 4 deg: 0 at 00h, 15h at 26h, 2Ah at 33h, 40h (16 deg) at 4Dh, 0Ch at 9Ah, 0 at FFh. Breakpoints: throttle position (0B9h, high byte of the throttle sample), 6 points.

Code: 0D55..0D79: automatic (216h.3), not in park/neutral (211h.5 clear), brake switch on (211h.4), vehicle stopped (21Ah.3 clear), coolant 0C1h &lt; 2Eh, rpm code above 5Ah/60h (222h.1) and throttle inside 24h/26h..9Ah/97h (222h.2): LB A,0B9h ; MOV X1,#tbl\_6b07 ; VCAL 0 ; STB A,23Ch, a retard term summed at 0EE5. Placeholder gave no input: it is throttle, not engine speed.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x6B13` Tip-In Ignition Retard Gear Factor**

Values: one byte per gear 1..5 (factor / 128: 0, 1.0, 0.8, 0.5, 0.25), then 3 unused FF bytes.

Code: 3ED6 reads it with the gear index and stores 250h; 0DF3..0E03 multiplies the rpm curve tbl\_6ae7 (VCAL 0 on 236h) by 250h / 128 inside the tip-in retard block 0DA1..0E2E (manual only, warm, 5..120 km/h, 1000..4000 rpm). Matched mechanically to eCtune TpsRetardParamC.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.


## Switches

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x6001` | VTEC Enabled | switch (00 off, FF on) | on / off | Hand-named, read from the code |
| `0x6002` | Knock Sensor Enabled | switch (00 off, FF on) | on / off | Hand-named, read from the code |
| `0x6003` | Oxygen Sensor Heater Enabled | switch (00 off, FF on) | on / off | Hand-named, read from the code |
| `0x6004` | Barometric Sensor Enabled | switch (00 off, FF on) | on / off | Hand-named, read from the code |
| `0x6005` | Oxygen Sensor Enabled (Option 6005) | switch (00 off, FF on) | on / off | Hand-named, read from the code |
| `0x6006` | Injector Test Disabled | switch (00 off, FF on) | on / off | Hand-named, read from the code |
| `0x6009` | EGR Enabled | switch (00 off, FF on) | on / off | Hand-named, read from the code |
| `0x600B` | Speed Limiter Disabled | switch (00 off, FF on) | on / off | Hand-named, read from the code |
| `0x6010` | VTEC Speed Check Disabled | switch (00 off, FF on) | on / off | Hand-named, read from the code |
| `0x6011` | Test Mode (Option 6011) | switch (00 off, FF on) | on / off | Hand-named, read from the code |

**`0x6001` VTEC Enabled**

Ticked: the engine computer uses VTEC.

In the emulator: With the switch the other way: injector time -2 % at lift off and -2 % at coast 2 (second warm drive) (and in 2 more legs); output VTEC series high 100 to 0 % of the time at tip in and 100 to 0 % of the time at tepid idle (cold drive) (and in 43 more legs); output VTEC solenoid high 27 to 0 % of the time at lift off and 62 to 0 % of the time at full throttle (second warm drive) (and in 2 more legs).

**`0x6002` Knock Sensor Enabled**

Ticked: the engine computer uses a knock sensor. Off in ROMs for engines without one.

In the emulator: With the switch the other way: injector time -12 % at cool idle (cold drive) and -10 % at cold lift off (cold drive) (and in 2 more legs); output MIL high 0 to 100 % of the time at tip in and 0 to 100 % of the time at tepid idle (cold drive) (and in 24 more legs).

**`0x6003` Oxygen Sensor Heater Enabled**

Ticked: the engine computer drives and checks the oxygen sensor heater.

In the emulator: With the switch the other way: output O2 heater off high 0 to 100 % of the time at tip in and 0 to 100 % of the time at tepid idle (cold drive) (and in 36 more legs).

**`0x6004` Barometric Sensor Enabled**

Ticked: the engine computer uses its barometric pressure sensor.

In the emulator: With the switch the other way: injector time +8 % at cranking (cold drive) and +8 % at cranking (second warm drive) (and in 42 more legs); spark +1.6° at stall test (automatic drive); idle valve duty -2.6 points at cranking (cold drive) and -2.6 points at after start (cold drive) (and in 8 more legs).

**`0x6005` Oxygen Sensor Enabled (Option 6005)**

The wiki lists this byte as the oxygen sensor switch in one place and as an electrical load detector switch in another. Clearing it switches the oxygen sensor heater off and takes the closed-loop correction out of the fuel, and no alternator output changes, so it belongs to the oxygen sensor.

In the emulator: With the switch the other way: injector time -29 % at load and -28 % at cruise 100 (automatic drive) (and in 28 more legs); spark +3.5° at stop in gear (automatic drive) and +3.4° at idle in gear (automatic drive) (and in 7 more legs); idle valve duty +6.1 points at low battery and +5.0 points at hot air (and in 32 more legs); 3 more kinds of output changed.

**`0x6006` Injector Test Disabled**

Ticked: the injector circuit test is off (wiki).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6009` EGR Enabled**

Ticked: the engine computer runs exhaust gas recirculation (wiki). Off in ROMs for engines without it.

In the emulator: With the switch the other way: output lock-up high 48 to 0 % of the time at lift off (automatic drive).

**`0x600B` Speed Limiter Disabled**

Ticked: the board strap that marks the variant with a road speed limiter (flag 216h.2, 0x55DF) is ignored, so there is no speed limiter in normal running, and the straps for the electrical load detector and the torque reduction input are read differently (0x562C, 0x48EC). The limiter itself works above about 4500 rpm on the Speed Limit value (0x7A3E, 0x1828). The name is the wiki's. The Speed Limit of the factory ROM is 255 km/h, which never cuts, so ticking this changes nothing there.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6010` VTEC Speed Check Disabled**

Ticked: VTEC does not wait for the car to be moving (wiki).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6011` Test Mode (Option 6011)**

Leave off unless you know what it does. Ticked, the ROM ignores a wrong checksum and takes its configuration from the Debug Mode switches (6012 to 601B) and not from the straps on the board (0x55C5 to 0x56A0, 0x76CA); the same byte is read in four more places whose effect was not worked out.

In the emulator: With the switch the other way: injector time +6 % at lift off (automatic drive) and +1 % at stop in gear (automatic drive); spark +3.4° at idle in gear (automatic drive) and +1.6° at idle neutral 2 (automatic drive) (and in 1 more leg); idle valve duty -2.7 points at stall test (automatic drive) and -2.7 points at stop in gear (automatic drive) (and in 9 more legs); 2 more kinds of output changed.


## Firmware and Options

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x5EEE` | Data Link Specification Bit (Automatic) | switch (00 off, FF on) | on / off | Hand-named, read from the code |
| `0x6000` | Adjuster Input Option Bits | 1 bytes | as stored | Medium |
| `0x6007` | Load Ignition Retard Enable (Moving, Above 1750 rpm) | switch (00 off, FF on) | on / off | Medium |
| `0x6008` | Part-Load Fuel Map Extended Region Enable | switch (00 off, FF on) | on / off | Low |
| `0x600A` | Brake-Switch Alternator Control and P1.6 Output Enable | switch (00 off, FF on) | on / off | Medium |
| `0x600C` | Shift-Up Indicator by Variant Strap Enable | switch (00 off, FF on) | on / off | Medium |
| `0x600D` | O2 Feedback Inhibit Strap Enable | switch (00 off, FF on) | on / off | Medium |
| `0x600E` | O2 Feedback Inhibit Strap Enable (Variant Strap Set) | switch (00 off, FF on) | on / off | Medium |
| `0x600F` | Ignore Gearbox Variant Strap (Use Alternate Strap Bit) | switch (00 off, FF on) | on / off | Medium |
| `0x6012` | Debug Mode: Automatic Gearbox | switch (00 off, FF on) | on / off | High |
| `0x6014` | Debug Mode: Calibration Set Select (O2/Idle Tables) | switch (00 off, FF on) | on / off | Medium |
| `0x6015` | Debug Mode: Electrical Load Detector Fitted | switch (00 off, FF on) | on / off | High |
| `0x6016` | Debug Mode: Torque Reduction Input Fitted (A/D Channel 5) | switch (00 off, FF on) | on / off | Low |
| `0x6017` | Debug Mode: Unused Strap Substitute (No Effect) | switch (00 off, FF on) | on / off | Medium |
| `0x6018` | Debug Mode: Shift-Up Indicator Enable | switch (00 off, FF on) | on / off | Medium |
| `0x6019` | Debug Mode: No A/T Lock-Up Control | switch (00 off, FF on) | on / off | Medium |
| `0x601A` | Debug Mode: O2 Feedback Inhibit | switch (00 off, FF on) | on / off | Medium |
| `0x601B` | Debug Mode: Serial Data Link Enable | switch (00 off, FF on) | on / off | Medium |
| `0x640B` | EGR Valve Command vs RPM (Test Mode) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | as stored | Medium |
| `0x6B24` | Idle Valve Fault Check Upper Current vs Battery | curve, 2 points of breakpoint byte + word (breakpoints: battery voltage, V) | as stored (current counts) | High |
| `0x6B2A` | Idle Valve Fault Check Lower Current vs Battery | curve, 2 points of breakpoint byte + word (breakpoints: battery voltage, V) | as stored (current counts) | High |
| `0x6B30` | Idle Valve Fault Fuel Cut RPM vs Throttle | curve, 2 points of breakpoint byte + byte (breakpoints: throttle position, V) | RPM (low-cam rpm code) | Medium |
| `0x6B5C` | Serial Link RAM Address List | grid, 16 x 8 words | as stored | High |
| `0x6C5C` | RAM Start-Up Values (1A9h to 1B4h) | grid, 1 x 12 bytes | as stored | High |
| `0x6C68` | Fault Confirmation Delay per Fault Index | 49 bytes | as stored | High |
| `0x6C99` | Fault Code Numbers by Fault Index | 49 bytes | as stored | High |
| `0x6CCA` | Data Link Identification Bytes | 3 bytes | as stored | Low |
| `0x6CCD` | Fault Recovery Counter Limits (Fault Bits 39-43) | 5 bytes | as stored | High |
| `0x6CD2` | Injection Done Flag Reset Mask by Crank Position | 24 bytes | as stored | Medium |
| `0x6CEA` | Injection Phase by Crank Position Counter | 30 bytes | as stored | High |
| `0x6D08` | RPM Code Octave Crank Period Thresholds | grid, 1 x 5 words | per column: 1000 rpm: RPM; 2000 rpm: RPM; 4000 rpm: RPM; 8000 rpm: RPM; End: as stored | High |
| `0x6D12` | Injector Output Sequence Check Table | grid, 1 x 16 words | as stored | Medium |

**`0x5EEE` Data Link Specification Bit (Automatic)**

With the automatic gearbox (flag 216h.3), bit 7 of this byte goes into the specification byte 398h that the diagnostic serial link reports (0x5ED1 to 0x5EE0); it changes nothing else. Among the instructions (0x5EEE) in the ROM with number 230.

**`0x6000` Adjuster Input Option Bits**

Values: one byte of flag bits (stock 00): bit 1 = use analog input 3C2h directly as trim 241h instead of the resistor-coded lookup in 638Bh; bit 0 = with option 6011h, take adjuster 137h from input 3CCh; bit 2 = trim 2F1h from input 3CBh; bit 3 = idle valve offset 282h from input 3CBh. Values shown as stored.

Code: 4071, 40BF and 40D2 load the byte and shift bits 1, 0, 2 and 3 into carry to pick the source of 150h/241h, 137h, 2F1h and 282h (282h is added to the idle valve command at 31A3). The listed first reference, 2996, is not a table read: MOV er0,#6000h is the filter coefficient (0.375) of the ELD average 0F6h.

In the emulator: With every byte raised by 2: spark +29.8° at stop in gear (automatic drive) and +29.8° at low battery (and in 38 more legs); dwell +5 % at cruise (second warm drive) and +3 % at full throttle (second warm drive) (and in 21 more legs).

**`0x6007` Load Ignition Retard Enable (Moving, Above 1750 rpm)**

Values: option byte, FF = on (stock), 00 = off; sets flag 227h.7.

Code: 5591: SLLB A, MB 227h.7,C. Only test at 0BF7: when clear the ignition term 238h is forced to 0; when set, with rpm code 236h above 70h/78h, intake temperature byte below B5h, road speed flag 21Ah.3 set and no 213h.1/21Dh.5/21Ah.4, 238h ramps to the MAP lookup of tbl\_6a34 scaled by 254h (tbl\_6a28 by coolant). 238h is summed at 0ED5 into the group that is negated at 5CF3, so it is a retard.

In the emulator: With the switch the other way: idle valve duty +4.5 points at cold lift off (cold drive).

**`0x6008` Part-Load Fuel Map Extended Region Enable**

Values: option byte, FF = on (stock), 00 = off; sets flag 216h.1 (copied to 116h.1).

Code: 5599: SLLB A, MB 216h.1,C. Tests at 15D4, 1627, 16B5, all in the routine that reads the 20 x 10 maps tbl\_744c/tbl\_7514: when set, the MAP threshold from tbl\_6122 is lowered by 40h (or tbl\_6136 is used) and a delayed flag 11Eh.3 (timers 185h-187h) lets the map value be used in that extra region; when clear the factor is the neutral 40h there. The purpose of those maps is not established, so the name is by mechanism only.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x600A` Brake-Switch Alternator Control and P1.6 Output Enable**

Values: option byte, 00 = off (stock), non-zero = on; sets flag 227h.1.

Code: 55AE: SLLB A, MB 227h.1,C. Tests: 43F3 (alternator output P0.2 logic: when set, brake switch 211h.4 reloads timer 2C7h and the 4401-443B path can run; when clear it goes straight to 4440), 44D0 (when clear P1.6 is held at 1 and timer 2B1h cleared), 5E77 (idle target selection uses 226h.4 instead of 22Ah.3).

In the emulator: With the switch the other way: idle valve duty +0.8 points at idle ac.

**`0x600C` Shift-Up Indicator by Variant Strap Enable**

Values: option byte, 00 = off (stock); non-zero makes 227h.3 follow variant flag 216h.0 and halves the scale of two data-block bytes.

Code: 5655: with 6011 = 0, JEQ leaves 227h.3 = 0, otherwise MB C,216h.0 -&gt; 227h.3 (565E; uses of 227h.3 as for 6018). 57DA: the byte is also kept in r0 and at 57E6/57F4 decides whether the words 25Ch and 30Ch are shifted once more (when 0) before their high byte goes to 399h/39Ah.

In the emulator: With the switch the other way: output interlock high 0 to 100 % of the time at tip in and 0 to 100 % of the time at tepid idle (cold drive) (and in 36 more legs).

**`0x600D` O2 Feedback Inhibit Strap Enable**

Values: option byte, 00 = off (stock), non-zero = on.

Code: 5957 (from 567E, only when 6011 = 0 and ELD flag 217h.6 is clear): non-zero makes 219h.4 = (ELD input 3C6h &lt; 9Ah) at 5694-569A. 219h.4 is tested at 19C8 (skips the O2 sensor check, same exit as O2 option 119h.1 clear) and 4183 (clears the closed-loop ready flag 219h.0). Also 48E6: non-zero sets specification code 397h = 20h.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x600E` O2 Feedback Inhibit Strap Enable (Variant Strap Set)**

Values: option byte, 00 = off (stock), non-zero = on.

Code: 568B: used when 600D = 0 and 600B is non-zero: non-zero and 216h.0 set makes 219h.4 = (3C6h &lt; 9Ah), the same strap read as 600D (5694). 48F2/4908: with 600B it also selects the specification code in 397h (20h when 216h.0 is set, 02h when clear, instead of 01h/08h/10h/04h).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x600F` Ignore Gearbox Variant Strap (Use Alternate Strap Bit)**

Values: option byte, 00 = off (stock); non-zero (with 6011 = 0) replaces the strap bytes read from 3BFh/3C7h by fixed values.

Code: 76D1: non-zero puts bit 6 of 3BFh into 227h.5 and forces r1 = 80h (so 217h.6 = 0, 216h.5 = 1 if 600B = 0, 227h.2 = 0); 76E6: non-zero keeps only bit 7 of 3C7h (automatic flag 216h.3) and forces bit 6 = 1, so 216h.0 and 216h.2 are 0. 76BD: non-zero also clears the 3BFh bit-6 flag reported in the option byte 398h. 227h.5 selects the rpm index of the high-cam ignition lookup (76A4).

In the emulator: With the switch the other way: injector time +1 % at idle brake (second warm drive) and -1 % at coast 2 (second warm drive); spark +3.4° at idle in gear (automatic drive) and +1.9° at stop in gear (automatic drive) (and in 7 more legs); idle valve duty +3.8 points at idle in gear (automatic drive) and +2.4 points at stop in gear (automatic drive) (and in 23 more legs); 2 more kinds of output changed.

**`0x6012` Debug Mode: Automatic Gearbox**

Values: option byte used only when 6011 is non-zero; bit 7 becomes flag 216h.3 (automatic gearbox); with 6011 = 0 the flag is bit 7 of the gearbox strap input.

Code: 0x55C5 to 0x55D0: LB A, r2 (the strap sample); when r0 (byte 6011) is not zero, LCB A, tbl\_6012; SLLB A; MB 216h.3, C

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

**`0x6014` Debug Mode: Calibration Set Select (O2/Idle Tables)**

Values: option byte used only when 6011 is non-zero; FF (stock) sets flag 216h.0, 00 clears it; with 6011 = 0 the flag is the inverted bit 6 of strap input 3C7h.

Code: 55F4 -&gt; 5601 MB 216h.0,C. 216h.0 (116h.0) is tested at 19A9 (O2 switch threshold 1Fh or baro-dependent 21h/1Fh), 1B9A (offset into the closed-loop table at 60EA), 1BE2 (640h or 6E0h period limit), 4125 (idle table tbl\_63a3/63d3 or +18h), 46DB-4739 (shift-up table offset), 48F8-4913 (specification code), 565B (copied to 227h.3 when 600C is set), 5691.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

**`0x6015` Debug Mode: Electrical Load Detector Fitted**

Values: option byte used only when 6011 is non-zero; FF (stock) sets flag 217h.6; with 6011 = 0 the flag is 216h.2 if 600B = 0, else the inverted bit 7 of strap input 3BFh.

Code: 5609 -&gt; 561C MB 217h.6,C (strap path 5EE4/5615). 217h.6 gates the ELD fault check (3CE5, code 20, value to 0C4h), the ELD-based idle tables (2C0F, 2C77-2CA9), the 0C4h compare at 178E, alternator control at 439A (clear = P0.2 never driven) and 5733, 5A49, 5E48, 77D2; set, it also blocks the O2 inhibit strap (5954).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

**`0x6016` Debug Mode: Torque Reduction Input Fitted (A/D Channel 5)**

Values: option byte used only when 6011 is non-zero; 00 (stock) clears flag 216h.5; with 6011 = 0 the flag is bit 7 of strap input 3BFh if 600B = 0, else 0.

Code: 5624 -&gt; 5634 MB 216h.5,C. 216h.5 (116h.5) gates: 104F sampling ADCR5H into 0BFh and the stepped cylinder-cut logic 107C-1156 (levels from tbl\_584d, patterns tbl\_65c6, feedback P4.6); 271E toggling output P0.6; 3D68/3D88 the two faults 9Bh.1 and 9Bh.0 (fault indexes 26 and 25). That this is a traction-control style torque request is inferred from the cut patterns, not shown; thresholds are FFh/00h in this ROM.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

**`0x6017` Debug Mode: Unused Strap Substitute (No Effect)**

Values: option byte used only when 6011 is non-zero; copied to the scratch flag PSWL.4 and never used.

Code: 563C -&gt; 5646 MB PSWL.4,C. PSWL.4 is read only at 566D, on the 6011 = 0 path (where it holds bit 6 of strap input 3BFh and becomes 227h.2); with 6011 non-zero 227h.2 comes from 6019 instead, and neither caller (24C4, 3947) reads PSWL.4 after the return.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

**`0x6018` Debug Mode: Shift-Up Indicator Enable**

Values: option byte used only when 6011 is non-zero; 00 (stock) clears flag 227h.3; with 6011 = 0 the flag is 216h.0 if 600C is non-zero, else 0.

Code: 564D -&gt; 565E MB 227h.3,C. 227h.3 is tested at 45C5 (clear = skip the whole P0.5 gear/speed routine that uses tbl\_69a8/tbl\_69be), 3EA8 (neutral-switch change holds gear detection, timer 2D2h), 4855 (neutral switch 211h.5 reported in status byte 39Dh) and 5FCB (skips the automatic's P0.5 code at 4468).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

**`0x6019` Debug Mode: No A/T Lock-Up Control**

Values: option byte used only when 6011 is non-zero; 00 (stock) clears flag 227h.2; with 6011 = 0 the flag is bit 6 of strap input 3BFh.

Code: 5666 -&gt; 566F MB 227h.2,C. 227h.2 set skips, on automatics (216h.3), the 09Eh.3 branch to 31DB (26B8), the lock-up feedback check 99h.6 (3C8F) and the lock-up solenoid B routine and its fault 9Ch.7 (3CA9); CHECK.md lists the same gate.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

**`0x601A` Debug Mode: O2 Feedback Inhibit**

Values: option byte used only when 6011 is non-zero; 00 (stock) clears flag 219h.4; with 6011 = 0 the flag comes from the ELD-pin strap under 600D/600E.

Code: 5677 -&gt; 569A MB 219h.4,C. 219h.4 is tested at 19C8 (119h.4: O2 sensor check skipped, exit 1A34 shared with O2 option 119h.1 clear) and 4183 (closed-loop ready flag 219h.0 cleared, 223h.3 set, as at 4174 for no O2 sensor).

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

**`0x601B` Debug Mode: Serial Data Link Enable**

Values: option byte used only when 6011 is non-zero; FF (stock) sets flag 354h.1; with 6011 = 0 the flag is set when strap input 3C3h is 80h or more.

Code: 56A2 -&gt; 56B5 MB [354h].1,C (strap path 56A9-56AF). 354h.1 is tested once, at 0209 in the serial receive interrupt: clear jumps to 0287, which only clears the receiver status bits and discards the byte. CPU\_CORE.md ties 3C3h to R50/J11.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in test mode.

**`0x640B` EGR Valve Command vs RPM (Test Mode)**

Values: EGR lift command byte (stock all FFh); 6 pairs for VCAL 0. Breakpoints: engine speed (low-cam rpm code 12Dh). Values shown as stored.

Code: Inside the block gated by 116h.7 (option byte 6009, EGR system, off in stock) and 116h.3: when the serial tester command byte 39Bh is 32h, 210E-2113 look the table up with 12Dh and 21B7 stores the result as the EGR command 2F3h, which the lift control at 29C7-2A40 follows. The placeholder calls it data; it is a curve by engine speed.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x6B24` Idle Valve Fault Check Upper Current vs Battery**

Values: target current word (25Ah units), low byte first: FA00h and 4700h. Breakpoints: battery voltage (2 points, clamped; C2h and 3Eh). Values shown as stored.

Code: 3C58..3C60: VCAL 3 with 0C3h; no fault if this limit is below target current 25Ah. With the lower table it bounds the window in which a stuck valve current raises 99h.3 (code 14) at 3C71; the emulator notes describe the same check.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6B2A` Idle Valve Fault Check Lower Current vs Battery**

Values: target current word (25Ah units), low byte first: 5100h and 1900h. Breakpoints: battery voltage (2 points, clamped; E5h and 3Eh). Values shown as stored.

Code: 3C62..3C6A: VCAL 3 with 0C3h; no fault if this limit is at or above target current 25Ah; otherwise, with timer 2BDh expired, 99h.3 (code 14) is set at 3C71.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6B30` Idle Valve Fault Fuel Cut RPM vs Throttle**

Values: low-cam rpm code above which fuel is cut; two-point curve (VCAL 2: throttle high 6Bh, code A9h, throttle low 2Bh, code 62h = 1531 rpm). Breakpoints: throttle position 0B9h.

Code: 17D7-17E3 enter this path on fault flag 113h.5, pending flag 099h.3 (the idle valve fault, set at 3C71) or 0CDh &lt; 10h; 17ED uses the table only when throttle 0B9h &lt; 2Bh, 17F8 VCAL 2, 17FD compares with rpm 12Dh and 1846 sets the fuel cut flag 11Ch.5. Because the input is already below the low breakpoint the result is always the low value; the high point is never reached.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only in the cold drive.

**`0x6B5C` Serial Link RAM Address List**

128 words, each the RAM address of one byte the diagnostic serial link can send (0400h: not available); entry n is at 0x6B5C + 2n (read at 0x021E as tbl\_6b56 plus an offset). Values: Three parts. 6B56..6B5B: last 6 bytes (08 0A 0B 0C 0D 00) of the 20-byte low-cam knock failsafe table that starts at 6B48. 6B5C..6C5B: 128 little-endian words, each the RAM address of one byte the diagnostic serial link can send (0400h = not available); entry n is at 6B5C + 2n. 6C5C..6C67: 12 of the 13 timer reload bytes copied to RAM 1A9h..1B5h at start-up and on fault clear (read as tbl\_6ab3[DP] at 2511 and 262B, the 13th is 6C68).. Values shown as stored.

Code: int\_serial\_rx 0211..0225: index = tx byte counter r5 (37Dh, 3 for the first data byte, 266E..2673) + request offset r3 (37Bh), doubled and added to 6B56, LC A,[DP] gives the address and LB A,[DP] the byte sent to STBUF (0228). First real entry is therefore 6B5C. Entries 20h.. are 320h..34Fh, the stored faults and freeze frame.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x6C5C` RAM Start-Up Values (1A9h to 1B4h)**

Timer reload bytes copied to RAM 1A9h to 1B4h at start-up and when faults are cleared (0x2511, 0x262B, read as tbl\_6ab3 plus the RAM address). The thirteenth byte copied, for 1B5h, is the first byte of the fault confirmation delays that follow. Values: Three parts. 6B56..6B5B: last 6 bytes (08 0A 0B 0C 0D 00) of the 20-byte low-cam knock failsafe table that starts at 6B48. 6B5C..6C5B: 128 little-endian words, each the RAM address of one byte the diagnostic serial link can send (0400h = not available); entry n is at 6B5C + 2n. 6C5C..6C67: 12 of the 13 timer reload bytes copied to RAM 1A9h..1B5h at start-up and on fault clear (read as tbl\_6ab3[DP] at 2511 and 262B, the 13th is 6C68).. Values shown as stored.

Code: int\_serial\_rx 0211..0225: index = tx byte counter r5 (37Dh, 3 for the first data byte, 266E..2673) + request offset r3 (37Bh), doubled and added to 6B56, LC A,[DP] gives the address and LB A,[DP] the byte sent to STBUF (0228). First real entry is therefore 6B5C. Entries 20h.. are 320h..34Fh, the stored faults and freeze frame.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x6C68` Fault Confirmation Delay per Fault Index**

Values: 49 bytes, one per fault index (index 0 unused); countdown ticks a fault bit must persist before it is stored, FFh on unused indexes; the fault code table 6C99h follows. Values shown as stored.

Code: 49D3: LCB A,tbl\_6c68[ACC] with ACC = fault index r7 (bit number in 98h..9Bh + 1, loop 49A5-49BF), stored to the debounce timer [DP] = 2C1h; when the timer runs out (49CA) the fault is taken at 4A39. Emulator notes (CPU\_CORE.md, CHECK.md) describe the same table.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6C99` Fault Code Numbers by Fault Index**

Values: 49 bytes, one per internal fault index (r7): the Honda code number stored for that fault (03 MAP, 06 ECT, 07 TPS, 0Eh = 14 idle valve, 14h = 20 ELD ...), 00 = no code. Values shown as stored.

Code: LCB A,tbl\_6c99[ACC] with A = fault index r7 at 4A62 gives r6, the number passed to the fault store CAL 5341; 23B2 and 4A8A re-read it to verify r6 (BRK 43h on mismatch). Firmware plumbing, companion of 6C68h.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code read this table only without an electrical load detector.

**`0x6CCA` Data Link Identification Bytes**

Values: 3 fixed bytes (20 92 05) copied to the status block 394h..396h. Values shown as stored.

Code: 48CD-48DD: loop LCB A,[X1] / MOVB [DP],A from 6CCA to 6CCC into 394h-396h, the start of the block 394h-3A9h that the same routine fills with a specification code (397h), option flags (398h) and live values. What the three bytes mean (date or part code) is not shown by the code.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6CCD` Fault Recovery Counter Limits (Fault Bits 39-43)**

Values: 5 count limits, one byte each, for debounce counters 1AFh..1B3h (same values as the debounce table 6C68h entries 27h..2Bh). Values shown as stored.

Code: 36E8..3711: every 2 ticks of timer 2AEh each counter 1AFh..1B3h is incremented up to its limit and the pending fault index 0EAh (27h..2Bh) is released; the fault pass at 49EE..4A16 counts the same bytes down. Fault-system plumbing, not a tuning value.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6CD2` Injection Done Flag Reset Mask by Crank Position**

Values: 24 AND-mask bytes, one per crank position count 0..23 (12Ah): FEh at counts 5 and 17 clears 120h.0, FDh at counts 11 and 23 clears 120h.1, FFh elsewhere. Values shown as stored.

Code: Crank position interrupt 0503..050B: LB A,12Ah ; LCB A,tbl\_6cd2[X1] ; ANDB 120h,A. Bits 120h.0/.1 are set at 0621..0623 (SBR with cylinder index 134h AND 1) once an injection has been started and tested at 0550 (TBR) to skip a second one; that they mean 'injection done' is read from that use. Firmware sequencing, not a tuning value.

In the emulator: With every byte raised by 2: injector time +2305 % at cold lift off (cold drive) and +2281 % at tepid idle (cold drive) (and in 42 more legs); fuel cut - became stop 2600 rpm at tip in and - became stop 1000 rpm at tepid idle (cold drive) (and in 42 more legs); number of injections 174 to 0 at tip in and 200 to 0 at tepid idle (cold drive) (and in 41 more legs).

**`0x6CEA` Injection Phase by Crank Position Counter**

Values: 30 bytes: phase 0..11 within one crank revolution for crank position count 0..23 (index = 12Ah, plus 6 when cylinder index 134h is odd); value = (index + 7) mod 12. Values shown as stored.

Code: 0555..0564: LB A,12Ah ; +6 if 134h.0 ; LCB A,tbl\_6cea[X1] ; CMPB A,133h ; JGE 0569 starts the injector pulse (3AEh/3B6h pulse words, CAL 4ce5). 133h is the start position computed at 2050..206D and 5C59 from pulse width 3ACh divided by tooth period 12Eh and the end position (6/7 or tbl\_601c). Firmware sequencing.

In the emulator: With every byte raised by 2: fuel cut stop 4872 resume 905 became stop 4872 rpm at coast 2 (second warm drive) and stop 3880 resume 2519 became stop 3798 resume 2523 rpm at cold lift off (cold drive).

**`0x6D08` RPM Code Octave Crank Period Thresholds**

Values: 5 little-endian crank period words, rpm = 1875000 / value: 0753h (1000 rpm), 03A9h (2000), 01D4h (4000), 00EAh (8000), 0000h terminator. Values shown as stored. Shown as engine speed (rpm = 1875000 / word); the last word is the 0000h end mark.

Code: 07B5..07C8: the crank period 0ACh (er2) is compared with each word in turn (LC A,[DP] ; CMP er2,A); each step halves the divisor (SRL er0 / ROR X1) and adds 40h to the code in er3, giving the low-cam rpm code stored in 12Dh/236h at 07F8..07FA. Agrees with the README encoding table.

In the emulator: With its values raised by a quarter: injector time +3 % at idle again (second warm drive) and +3 % at lift off (automatic drive) (and in 3 more legs); spark +2.5° at idle neutral 2 (automatic drive) and +2.3° at idle brake (second warm drive) (and in 10 more legs); idle valve duty +4.4 points at cold lift off (cold drive) and +0.8 points at coast 2 (second warm drive) (and in 3 more legs); 2 more kinds of output changed.

**`0x6D12` Injector Output Sequence Check Table**

Values: 16 words indexed by the injector output image 1BFh (low nibble): low byte = expected rotating mask 1B6h, high byte = expected 1BEh; 0000h/FFFFh = no check. Only the first 32 bytes are table, the rest up to 6FFFh is FFh fill. Values shown as stored.

Code: 3AE1..3B05: 1B6h, 1BEh, 1BFh and cylinder counter 134h are read with interrupts off, the word at 6D12h + 2 x 1BFh is compared with 1BEh:1B6h and on a mismatch 3B07..3B38 switch the outputs off (ORB P2, #0Fh) and rebuild the sequence. Cylinder-sequencing plumbing; that the P2 low nibble drives the injectors was not traced here.

In the emulator: With its values raised by a quarter: injector time -92 % at coast 2 (second warm drive) and -60 % at cranking (cold drive) (and in 39 more legs).


## Other Tables

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x670F` | High Engine Speed Flag Clear Speed vs Coolant Temperature | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | Medium |
| `0x671D` | High Engine Speed Flag Set Speed vs Coolant Temperature | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | Medium |

**`0x670F` High Engine Speed Flag Clear Speed vs Coolant Temperature**

Values: pairs (temperature byte, low-cam rpm code): speed below which flag 21Ah.2 is cleared. Breakpoints: coolant temperature.

Code: 59CA/2BE0: VCAL 0 with 0C1h, low byte of 292h; 08F9..0903 uses it as the threshold while 21Ah.2 is set. 21Ah.2 gates the MAP handling at 094F and the deceleration valve opening at 2E78; 30DB also compares 236h with it to pick a decay table. Used when 21Ah.0 is set; 672Bh replaces it otherwise (59C5).

In the emulator: With its values raised by a quarter: injector time -3 % at idle again; idle valve duty -0.6 points at stop in gear (automatic drive) and -0.6 points at idle brake (second warm drive) (and in 4 more legs).

**`0x671D` High Engine Speed Flag Set Speed vs Coolant Temperature**

Values: pairs (temperature byte, low-cam rpm code): speed above which flag 21Ah.2 is set. Breakpoints: coolant temperature.

Code: 2BE4 adds 0Eh to the table pointer (670Fh + 0Eh), VCAL 0 with 0C1h at 2BEA, stored as the high byte 293h at 2BEE; 08FC..0903 uses it as the threshold while 21Ah.2 is clear. The placeholder 'part 2' is this second curve.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.


## Breakpoints

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x7000` | MAP kPa Breakpoints | 10 bytes, rising | MAP kPa, byte x 0.36105 + 11.43 | Main map of the maps file |
| `0x700A` | RPM Breakpoints (Low Cam) | 20 bytes, rising | as stored, low-cam rpm code (0 = 500 rpm, 64 = 1000, 128 = 2000, 192 = 4000) | Main map of the maps file |
| `0x701E` | RPM Breakpoints (High Cam) | 20 bytes, rising | RPM, byte x 35.2126 | Main map of the maps file |

**`0x7000` MAP kPa Breakpoints**

The 10 steps of the MAP kPa axis of the main maps.

**`0x700A` RPM Breakpoints (Low Cam)**

The 20 steps of the RPM axis of the main maps.

**`0x701E` RPM Breakpoints (High Cam)**

The 20 steps of the RPM axis of the main maps.


## Unmapped Data

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x6A08` | Ignition Dwell Battery Voltage Factor: Bytes 6A08 to 6A19 | 18 bytes | as stored | Leftover bytes of a named table |

**`0x6A08` Ignition Dwell Battery Voltage Factor: Bytes 6A08 to 6A19**

The part of this table that its layout does not account for, as stored.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.


## Unused Bytes

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x6102` | Unused Bytes 6102 to 6121 | 32 bytes | as stored | Filler |
| `0x6556` | Unused Bytes 6556 to 656D | 24 bytes | as stored | Filler |
| `0x6B18` | Unused Bytes 6B18 to 6B1A | 3 bytes | as stored | Filler |
| `0x6D32` | Unused Bytes 6D32 to 6FF1 | 704 bytes | as stored | Filler |
| `0x6FF2` | Unused Bytes 6FF2 to 6FFF | 14 bytes | as stored | Filler |

**`0x6102` Unused Bytes 6102 to 6121**

Filler, all 00h: the layout found for the table at 0x60EA does not read these bytes.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives.

**`0x6556` Unused Bytes 6556 to 656D**

Filler, all 00h: the layout found for the table at 0x6548 does not read these bytes.

In the emulator: Changing it changed no output in the warm, cold, automatic and second warm drives. The code never read this table in any of the 10 configurations tried.

**`0x6B18` Unused Bytes 6B18 to 6B1A**

Filler, all FFh: the layout found for the table at 0x6B13 does not read these bytes.

**`0x6D32` Unused Bytes 6D32 to 6FF1**

Filler, all FFh: the layout found for the table at 0x6D12 does not read these bytes.

**`0x6FF2` Unused Bytes 6FF2 to 6FFF**

Filler, all FFh: the layout found for the table at 0x6D12 does not read these bytes.


Back to [[Home]]. The other type: [[P28-type-tables]].
