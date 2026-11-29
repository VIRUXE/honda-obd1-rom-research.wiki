# P28-type tables

Every item of `obd1-p28.xdf`, grouped as TunerPro shows them. The ROM studied is `304stock.bin (ROM number 304)`; its calibration area is `0x60E5` to `0x77A7`. This page is made by a script from `obd1-p28.maps.toml`, `obd1-p28.extra.toml`, `obd1-p28.auto.toml` and `obd1-p28.names.tsv`, so it says what those files say and nothing more.

How to read an entry:

- **Address**: where the item starts in the ROM image. Words (two bytes) are stored low byte first.
- **Shape**: how the bytes are laid out. A curve is a list of entries, each a breakpoint byte followed by its value; the breakpoints fall from `FF` to `00`.
- **Units**: what TunerPro shows. "As stored" means the raw number; see [[Encodings]] for what the stored numbers mean.
- **Confidence**: for the tables named from the names file, High (identified from the code), Medium (part of the reading is inferred) or Low (the evidence is weak). "Hand-named" items were each read from the code. "Carried from the P30 type" means the name was carried over from the paired table of the other ROM; see [[Status-and-limits]].
- **Code**: the trace in the code that the name rests on, from the names file. Addresses there with an `h` are RAM; four-digit addresses are instructions of the listing. For a carried name the trace is that of the P30-type code it was read from.
- No emulator notes yet: the P28-type surveys were started on 2026-11-29 and are not yet read. See [[Status-and-limits]].

299 entries (the multiplier rows and the breakpoint tables of the main maps are listed as entries of their own). Confidence: 117 High, 102 Medium, 59 Hand-named, 11 Main map of the maps file, 5 Low, 4 Filler, 1 Leftover bytes of a named table.

## Contents

- [Fuel](#fuel) (10)
- [Ignition](#ignition) (4)
- [Limits](#limits) (25)
- [VTEC](#vtec) (5)
- [Fuel Corrections](#fuel-corrections) (64)
- [Ignition Corrections](#ignition-corrections) (31)
- [Idle](#idle) (61)
- [Closed Loop](#closed-loop) (11)
- [Outputs](#outputs) (5)
- [Automatic Gearbox](#automatic-gearbox) (32)
- [Switches](#switches) (6)
- [Firmware and Options](#firmware-and-options) (33)
- [Other Tables](#other-tables) (2)
- [Breakpoints](#breakpoints) (5)
- [Unmapped Data](#unmapped-data) (1)
- [Unused Bytes](#unused-bytes) (4)

## Fuel

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x7050` | Fuel Map (Low Cam) | map, 20 rows x 10 columns (rows: RPM at 0x7014; columns: MAP kPa at 0x7000) | (shown = cell x column multiplier x 0.25) | Main map of the maps file |
| `0x7118` | Fuel Map (Low Cam) Column Multipliers | 1 row x 10 bytes | as stored | Main map of the maps file |
| `0x7122` | Fuel Map (High Cam) | map, 20 rows x 10 columns (rows: RPM at 0x7028; columns: MAP kPa at 0x7000) | (shown = cell x column multiplier x 0.25) | Main map of the maps file |
| `0x71EA` | Fuel Map (High Cam) Column Multipliers | 1 row x 10 bytes | as stored | Main map of the maps file |
| `0x71F4` | Fuel Map (Low Cam, EGR On) | map, 11 rows x 10 columns (rows: RPM at 0x7014; columns: MAP kPa at 0x7000) | (shown = cell x column multiplier x 0.25) | Hand-named, read from the code |
| `0x7262` | Fuel Map (Low Cam, EGR On) Column Multipliers | 1 row x 10 bytes | as stored | Hand-named, read from the code |
| `0x726C` | Fuel Map (High Cam, EGR On) | map, 11 rows x 10 columns (rows: RPM at 0x7028; columns: MAP kPa at 0x7000) | (shown = cell x column multiplier x 0.25) | Hand-named, read from the code |
| `0x72DA` | Fuel Map (High Cam, EGR On) Column Multipliers | 1 row x 10 bytes | as stored | Hand-named, read from the code |
| `0x7550` | Open Loop Enrichment Map (Low Cam) | map, 20 rows x 10 columns (rows: RPM at 0x7014; columns: MAP kPa at 0x7000) | (shown = cell x 0.0078125) | Hand-named, read from the code |
| `0x7618` | Open Loop Enrichment Map (High Cam) | map, 20 rows x 10 columns (rows: RPM at 0x7028; columns: MAP kPa at 0x7000) | (shown = cell x 0.0078125) | Hand-named, read from the code |

**`0x7050` Fuel Map (Low Cam)**

How much fuel the engine gets at each engine speed (rows) and engine load (columns) while VTEC is off. A bigger number means more fuel.

**`0x7118` Fuel Map (Low Cam) Column Multipliers**

One multiplier for each column of "Fuel Map (Low Cam)": every cell of the column is multiplied by it.

**`0x7122` Fuel Map (High Cam)**

How much fuel the engine gets at each engine speed (rows) and engine load (columns) while VTEC is on. A bigger number means more fuel.

**`0x71EA` Fuel Map (High Cam) Column Multipliers**

One multiplier for each column of "Fuel Map (High Cam)": every cell of the column is multiplied by it.

**`0x71F4` Fuel Map (Low Cam, EGR On)**

Eleven rows the ROM uses in place of the first rows of the low-cam fuel map while exhaust gas recirculation is flowing. In the factory ROM EGR is switched off.

**`0x7262` Fuel Map (Low Cam, EGR On) Column Multipliers**

One multiplier for each column of "Fuel Map (Low Cam, EGR On)": every cell of the column is multiplied by it.

**`0x726C` Fuel Map (High Cam, EGR On)**

Eleven rows the ROM uses in place of the first rows of the high-cam fuel map while exhaust gas recirculation is flowing. In the factory ROM EGR is switched off.

**`0x72DA` Fuel Map (High Cam, EGR On) Column Multipliers**

One multiplier for each column of "Fuel Map (High Cam, EGR On)": every cell of the column is multiplied by it.

**`0x7550` Open Loop Enrichment Map (Low Cam)**

Fuel multiplier for full load, with the rows and columns of the low-cam fuel map (read at 0x17B7, used from 0x17BD to 0x1892). When the engine computer enriches under load it takes the place of the coolant fuel correction: the fuel is multiplied by one or the other, never both. 1.00 changes nothing. Before it is used it is multiplied by the Open Loop Enrichment Coolant Multiplier and limited to 1.34, and it is dropped when the Coolant Fuel Correction (Open Loop, High Load) is the larger of the two (0x7BF1). Above 6000 rpm a countdown of 52 ticks starts, and once it has run out, or at once while the coolant is under 75 °C, the multiplier is 1.34 whatever the map says (0x187A to 0x1888).

**`0x7618` Open Loop Enrichment Map (High Cam)**

The high-cam partner of the Open Loop Enrichment Map (Low Cam), read at 0x17A3 while VTEC is on. 1.00 changes nothing.


## Ignition

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x72E4` | Ignition Map (Low Cam) | map, 20 rows x 10 columns (rows: RPM at 0x7014; columns: MAP kPa at 0x7000) | ° BTDC (shown = cell x 0.25 - 6) | Main map of the maps file |
| `0x73AC` | Ignition Map (High Cam) | map, 20 rows x 10 columns (rows: RPM at 0x7028; columns: MAP kPa at 0x7000) | ° BTDC (shown = cell x 0.25 - 6) | Main map of the maps file |
| `0x7474` | Ignition Map (Low Cam, EGR On) | map, 11 rows x 10 columns (rows: RPM at 0x7014; columns: MAP kPa at 0x7000) | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x74E2` | Ignition Map (High Cam, EGR On) | map, 11 rows x 10 columns (rows: RPM at 0x7028; columns: MAP kPa at 0x7000) | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |

**`0x72E4` Ignition Map (Low Cam)**

When the spark fires at each engine speed (rows) and engine load (columns) while VTEC is off, in degrees before the piston reaches the top. A bigger number means an earlier spark.

**`0x73AC` Ignition Map (High Cam)**

When the spark fires at each engine speed (rows) and engine load (columns) while VTEC is on, in degrees before the piston reaches the top. A bigger number means an earlier spark.

**`0x7474` Ignition Map (Low Cam, EGR On)**

Eleven rows the ROM uses in place of the first rows of the low-cam ignition map while exhaust gas recirculation is flowing. In the factory ROM EGR is switched off.

**`0x74E2` Ignition Map (High Cam, EGR On)**

Eleven rows the ROM uses in place of the first rows of the high-cam ignition map while exhaust gas recirculation is flowing. In the factory ROM EGR is switched off.


## Limits

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x60EF` | Speed Limiter Always On | switch (00 off, FF on) | on / off | Medium |
| `0x60F2` | Speed Limiter Disabled | switch (00 off, FF on) | on / off | Medium |
| `0x60FD` | Speed Limiter in Test Mode | switch (00 off, FF on) | on / off | Medium |
| `0x63B9` | Fuel Cut Recovery Fuel Decay Step vs Coolant | curve, 5 points of breakpoint byte + word (breakpoints: temperature byte, °C) | as stored | Medium, carried from the P30 type |
| `0x643F` | Decel Fuel Cut Entry RPM vs Coolant Temp | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | High |
| `0x644D` | Decel Fuel Cut Resume RPM vs Coolant Temp | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | High, carried from the P30 type |
| `0x645B` | Decel Fuel Cut Entry RPM vs Coolant Temp (Automatic) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | High |
| `0x6469` | Decel Fuel Cut Resume RPM vs Coolant Temp (Automatic) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | High, carried from the P30 type |
| `0x6477` | Decel Fuel Cut MAP Threshold vs RPM (Cut Active) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | kPa (shown = stored x 0.36105 + 11.43) | High, carried from the P30 type |
| `0x6483` | Decel Fuel Cut MAP Threshold vs RPM | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | kPa (shown = stored x 0.36105 + 11.43) | High, carried from the P30 type |
| `0x648F` | Decel Fuel Cut MAP Threshold Altitude Offset | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) | kPa (shown = stored x 0.36105) | High, carried from the P30 type |
| `0x6493` | Rev Limit Resume (Low Cam) (Whole Entry) | 6 bytes | as stored | High, carried from the P30 type |
| `0x6495` | Rev Limit Resume (Low Cam) | one word | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x6499` | Rev Limit Cut (Low Cam) (Whole Entry) | 6 bytes | as stored | High, carried from the P30 type |
| `0x649B` | Rev Limit Cut (Low Cam) | one word | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x649F` | Rev Limit Resume (High Cam) (Whole Entry) | 6 bytes | as stored | High, carried from the P30 type |
| `0x64A1` | Rev Limit Resume (High Cam) | one word | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x64A5` | Rev Limit Cut (High Cam) (Whole Entry) | 4 bytes | as stored | High, carried from the P30 type |
| `0x64A7` | Rev Limit Cut (High Cam) | one word | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x64A9` | Speed Limiter RPM Thresholds by Gear | grid, 6 x 2 bytes | RPM (low-cam rpm code) | Medium |
| `0x66CE` | Coolant Fuel Correction (Cylinder Cut Mode) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 64) | Medium |
| `0x66DC` | Torque Reduction Fuel Factor vs MAP | curve, 7 points of breakpoint byte + byte (breakpoints: MAP code, kPa) | (shown = stored / 256) | Medium |
| `0x66EA` | Torque Reduction Request Level Thresholds | grid, 7 x 4 bytes | V (shown = stored x 5 / 256) | Medium |
| `0x67B6` | Torque Reduction Fuel Cut Cylinder Pattern | grid, 1 x 6 bytes | as stored | Medium, carried from the P30 type |
| `0x67BC` | Cylinder Cut Recovery Fuel vs Coolant Temperature | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) | ms (shown = stored x 0.0032) | Medium, carried from the P30 type |

**`0x60EF` Speed Limiter Always On**

Values: option byte, 00 = off (stock); non-zero runs the road speed limiter even when the speed limiter flag is clear.

Code: Not in the P30 type. 1985-198C in the fuel cut routine: JBS 11Eh.2 -&gt; 198E, else LCB A,tbl\_60ef ; JEQ 19B0 skips the limiter. 198E-19AC is the limiter of the P30 type (its 1828-1846): rpm code 133h above C8h and road speed 0CCh at or above the inline FFh (1994) sets the fuel cut PSWL.5 at 19AC. 11Eh.2 is taken to be the copy of 216h.2 (as 116h.2 is in the P30 type), the flag set from 60FDh or the strap.

**`0x60F2` Speed Limiter Disabled**

Values: option byte, FF = disabled (stock), 00 = speed limiter allowed.

Code: Same table as the P30 type's 600B (the align file has it as sure; the hint 600D is wrong). Same four reads as 600B: 7B5D (non-zero forces the limiter flag 216h.2 to 0 on the strap path, P30 55E0), 600E (217h.6 from the inverted bit 7 of strap 3C7h instead of 216h.2, P30 5EE7), 6049 (non-zero keeps 216h.5 at 0, P30 562C), 5238 (zero gives specification code 02h, P30 4902). New here: 47DC non-zero skips the per-gear limiter block 47E2-4863 (table 64A9h) and 5161 the strap bit 3C9h.7 in status byte 3ACh.

**`0x60FD` Speed Limiter in Test Mode**

Values: option byte used only when test mode 60FBh is non-zero; 00 (stock) clears the speed limiter flag 216h.2, FF sets it; with 60FBh = 0 the flag comes from 7BA4h, 60F2h, 7BA5h and the inverted bit 6 of strap 3CFh.

Code: Same table as the P30 type's 6013 (the align file paired 6013 with 6100h, which is wrong: 6100h is 6016). 5FCE-5FE7: r0 non-zero -&gt; LCB A,tbl\_60fd ; SLLB A ; MB 216h.2,C (P30 55D3-55EC). 216h.2 gives specification code 01h at 5233 and, as 11Eh.2, runs the speed limiter at 1985-19AC. The P30 name carries its own address (6013).

**`0x63B9` Fuel Cut Recovery Fuel Decay Step vs Coolant**

Values: word, amount subtracted per step from the added fuel 1DEh (4Bh cold, 7Dh warm). Breakpoints: coolant temperature (0C1h). Carried from the table at 0x62B8 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 3FB9..3FBF VCAL 1 (word result, stored at 1E0h); 1E6F..1E77 subtracts 1E0h from 1DEh every fourth pass (counter 17Eh); 1DEh is loaded at 1E8D..1EAD after a fuel cut (counter 17Dh, set from 11Ch.2) and copied to 142h. 3-byte entries: breakpoint, word.

**`0x643F` Decel Fuel Cut Entry RPM vs Coolant Temp**

Values: low-cam rpm code (A0h = 3000 rpm cold, 5Bh = 1422 rpm hot). Breakpoints: coolant temperature (0D9h).

Code: Same table as the P30 type's 631F (same bytes; the align file paired 631F with 645Bh, which is the automatic one). 45E7-4606: MOV X1,#tbl\_644d (resume, already named) ; MOV X2,#tbl\_643f, kept when 216h.3 is clear (manual) ; CAL 5839 on 0D9h for X1 (low byte) then X2 (high byte) of the stored threshold word (P30 3EED-3F08, word 17Ah used by the decel fuel cut compare). Placeholder input is right.

**`0x644D` Decel Fuel Cut Resume RPM vs Coolant Temp**

Values: low-cam rpm code (90h = 2500 rpm cold, 40h = 1000 rpm hot). Breakpoints: coolant temperature (0C1h). Carried from the table at 0x632D of the P30 type, whose code this was read from (the tables were paired by order, bytes 93%); the RAM addresses named are that ROM's.

Code: 3EED/3EFC VCAL 0 on 0C1h, low byte of word 17Ah (5FB5); 1783 loads it when cut flag 11Ch.2 is set and 17BF compares it with rpm 12Dh. Manual gearbox: selected when 216h.3 is clear (3EF3).

**`0x645B` Decel Fuel Cut Entry RPM vs Coolant Temp (Automatic)**

Values: low-cam rpm code (A0h cold, 83h/80h mid, 5Bh hot). Breakpoints: coolant temperature (0D9h).

Code: Same table as the P30 type's 633B (the align file also paired 6182 and 631F with it; those are 628Fh and 643Fh). 45ED-45F3: with 216h.3 (automatic) set MOV X1,#tbl\_6469 ; MOV X2,#tbl\_645b, then the same two CAL 5839 lookups as 643Fh (45F8, 4600). Placeholder input is right.

**`0x6469` Decel Fuel Cut Resume RPM vs Coolant Temp (Automatic)**

Values: low-cam rpm code. Breakpoints: coolant temperature (0C1h). Carried from the table at 0x6349 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: Same use as 632D (17Ah, read at 1783); 3EF6 selects it when the automatic flag 216h.3 is set.

**`0x6477` Decel Fuel Cut MAP Threshold vs RPM (Cut Active)**

Values: MAP code threshold (kPa = code x 0.36105 + 11.43), lowered by the barometric offset 17Ch. Breakpoints: engine speed (low-cam rpm code 12Dh). Carried from the table at 0x6357 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's.

Code: 176D selects it while the decel fuel cut is active (11Ch.2 set); 8 counts higher than the entry table, so fuel resumes at a higher manifold pressure. Same compare at 1772-5984 into 126h.0. Also read at 1930 while the decel lean-out flag 123h.5 is set.

**`0x6483` Decel Fuel Cut MAP Threshold vs RPM**

Values: MAP code threshold (kPa = code x 0.36105 + 11.43), lowered by the barometric offset 17Ch. Breakpoints: engine speed (low-cam rpm code 12Dh). Carried from the table at 0x6363 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's.

Code: 1767 selects it while no cut is active (11Ch.2 clear); VCAL 0 at 1772, minus 17Ch, compared with MAP 12Ch at 5984 into 126h.0, which blocks the decel fuel cut at 1856. Also read at 1928 (plus 2) for the 5 percent decel lean-out 154h = F3h, and at 5A9E (plus 10h).

**`0x648F` Decel Fuel Cut MAP Threshold Altitude Offset**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: MAP code subtracted from the cut threshold (0 at F9h, 30h at 00h). Breakpoints: barometric sample (0A4h), 2 points, clamped. Carried from the table at 0x636F of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 3EE5..3EEB VCAL 2 on 0A4h, stored in 17Ch; subtracted at 1773 and 1940 from the fuel-cut MAP threshold curves tbl\_6363/tbl\_6357 before the compare with MAP 12Ch. Layout: x high, y, x low, y.

**`0x6493` Rev Limit Resume (Low Cam) (Whole Entry)**

Values: 3 little-endian words: [0] threshold on word 0B6h (2B1Eh), [2] crank period, rpm = 1875000 / value (0101h = 7296), [4] slope raising the period per unit of 0B6h above [0]. Carried from the table at 0x6373 of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's. Values shown as stored.

Code: 3F36/3F45 loads word [2]; 3F51..3FA2 ramps 182h (wiki 'Actual Rev Resume') toward it, through 511D (period = [2] + (0B6h - [0]) x [4] / 65536) when warm and above the rpm gate 223h.2; 181A compares with 0ACh. Low cam = 21Fh.1 clear (3F3C). Wiki: 6375 Low Cam Rev Limit Reset. 0B6h looks like the road-speed pulse period (not proven here).

**`0x6495` Rev Limit Resume (Low Cam)**

Fuel comes back below this engine speed while VTEC is off. Keep it below the cut.

**`0x6499` Rev Limit Cut (Low Cam) (Whole Entry)**

Values: 3 little-endian words: [0] threshold on 0B6h, [2] crank period, rpm = 1875000 / value (00FDh = 7411), [4] slope. Carried from the table at 0x6379 of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 3F39/3F4A loads word [2] of X2; 3F51..3F9F ramps 180h (wiki 'Actual Rev Cut') toward it, same 511D formula; compared with 0ACh at 181A. Low cam (21Fh.1 clear). Wiki: 637B Low Cam Rev Limit Set.

**`0x649B` Rev Limit Cut (Low Cam)**

Fuel is cut above this engine speed while VTEC is off.

**`0x649F` Rev Limit Resume (High Cam) (Whole Entry)**

Values: 3 little-endian words as the low-cam entry: threshold on 0B6h, crank period (0101h = 7296 rpm), slope. Carried from the table at 0x637F of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's. Values shown as stored.

Code: 3F3F selects it instead of 6373 when 21Fh.1 (high-cam maps in use) is set; result in 182h. Wiki: 6381 High Cam Rev Limit Reset.

**`0x64A1` Rev Limit Resume (High Cam)**

Fuel comes back below this engine speed while VTEC is on. Keep it below the cut.

**`0x64A5` Rev Limit Cut (High Cam) (Whole Entry)**

Values: 3 little-endian words as the low-cam entry: threshold on 0B6h, crank period (00FDh = 7411 rpm), slope. Carried from the table at 0x6385 of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's. Values shown as stored.

Code: 3F42 selects it instead of 6379 when 21Fh.1 is set; result in 180h. Wiki: 6387 High Cam Rev Limit Set; README binds 6387 as the rev limiter period.

**`0x64A7` Rev Limit Cut (High Cam)**

Fuel is cut above this engine speed while VTEC is on. The engine is on the high cam at the limiter, so this is the one that matters at full power.

**`0x64A9` Speed Limiter RPM Thresholds by Gear**

Values: 6 byte pairs indexed by the detected gear 251h (0..5): byte 0 = low-cam rpm code used while flag 234h.3 is set, byte 1 = code used while it is clear; the flag is set when the code is below the engine speed 238h. Stock 02h/01h for gear 0, FFh/FFh (never) for the rest.

Code: Not in the P30 type. 4813-4827: LB A,251h ; SLLB ; LC A,tbl\_64a9[ACC] ; CMPB ACC (or ACCH),238h ; MB 234h.3,C. Block 47DC-486C runs only with 60F2h = 0 and strap bit 3C9h.7 set and no faults: with 234h.1 (speed word 0CEh against the inline FFFFh at 47F1/47F7) and 234h.2 (0D4h against [311h] + FFh) set it sets 234h.4, which adds FFh to the ignition retard sum at 0FBF, and with 234h.3 as well it sets 12Dh.4, which cuts fuel at 1937 -&gt; 19AC. All inline thresholds are FFh in stock, so the feature is off; calling it a speed limiter rests on the 60F2h gate.

**`0x66CE` Coolant Fuel Correction (Cylinder Cut Mode)**

Values: fuel factor byte on the scale of the other coolant corrections (40h = 1.0); 7 pairs; stock all FFh. Breakpoints: coolant temperature (0D9h).

Code: Same table as the P30 type's 653Ah. 4670..4677: LB A,r2 (0D9h) ; MOV X1,#66CEh ; CAL 5839 ; stored in 16Eh, between the lookups of 6148h and 6156h; 1E6C..1E6E use 16Eh as the coolant fuel factor only when 125h.4 is set (torque reduction active, set at 11FB next to the cylinder mask table 67B6h). Placeholder shape is wrong: it is a curve by coolant temperature.

**`0x66DC` Torque Reduction Fuel Factor vs MAP**

Values: fuel factor, byte / 256 (FFh = no reduction); 7 pairs; stock all FFh. Breakpoints: MAP code 132h.

Code: Same table as the P30 type's 6548h. 1A4C JBS 125h.4 -&gt; 1AA8: LB A,132h ; MOV X1,#66DCh ; CAL 5839 ; stored in 166h (1ADD), which multiplies the fuel term at 1F4F..1F58. 125h.4 is the torque-reduction state set at 11FB; the feature is off in stock (inline thresholds FFh at 10FB..115F).

**`0x66EA` Torque Reduction Request Level Thresholds**

Values: 7 rows of 4 bytes: thresholds for the analog request 0D7h (ADCR5H); the request level is 1 plus the number of rows whose threshold it exceeds. Column = 0, +2 when 131h.6 is set (rpm code 133h above an inline limit), +1 when 131h.7 is set (MAP 132h above an inline limit). Stock all FFh. Values shown as stored. Shown as the voltage of the torque reduction request input 0D7h (A/D channel 5, top eight bits of 5 V).

Code: 1152..11A2: r0 = column, ADD A,#66EAh ; MOV DP,A ; LB A,0D7h ; CMPCB A,[DP] ; ADD DP,#4 repeated up to 7 rows with r1 counting; above row 0 sets 0B8h.6 (1175), rows 2 on need 11Ah.3 and 11Ah.7 clear, row 4 is skipped by the coolant test at 1199. The level goes to 19Ch (11F9) and selects the cylinder pattern 67B6h (1211) and the retard curves 6706h/675Eh. The P30 type keeps these thresholds in its code area (584Dh). The inline CMPB 0D7h,#FFh at 115F makes the table unreachable in stock.

**`0x67B6` Torque Reduction Fuel Cut Cylinder Pattern**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 6 bytes, one per request level 2..7 (index = level - 2). Each byte is a mask over 8 consecutive injection events, bit set = that injection is skipped: 00h, 00h, 11h (1 in 4), 55h (1 in 2), 77h (3 in 4), FFh (all). Carried from the table at 0x65C6 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 114D indexes it with r1-2 (request level from analog input ADCR5 in 0BFh and pin P4.6, 107C-1134) and stores the byte in 1CBh; the injection interrupt tests bit 1CCh of 1CBh at 05A2 and skips the injection at 0585. The whole block needs 116h.5, which is clear in stock (option bytes 600B/6016, 5624-5634). That the requester is a traction-control type unit is inferred, not shown.

**`0x67BC` Cylinder Cut Recovery Fuel vs Coolant Temperature**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 7 triplets (coolant byte, word); extra injection amount for a cylinder's first injection after it was cut, injector time units; all FFFFh in stock. Breakpoints: coolant temperature. Carried from the table at 0x65CC of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Shown in milliseconds on the scale of the injector pulse (3.2 us per count, as the dead time table).

Code: 4592: LB A,0C1h, VCAL 1, result to 144h; 0590 (injection interrupt) loads 144h into the per-cylinder addition 3B6h[X1] when flag 11Dh.4 (cylinder-cut mode, set at 1137) is on and the cylinder's cut bit in 1CBh has just cleared. Not plain data: it is a (byte, word) curve. Sits right after the cut patterns tbl\_65c6.


## VTEC

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x60FA` | VTEC Speed Check Disabled | switch (00 off, FF on) | on / off | High |
| `0x6542` | VTEC Switch Points | grid, 2 x 4 bytes | RPM (low-cam rpm code) | Hand-named, read from the code |
| `0x654A` | VTEC Load Threshold (Copy 1) | curve, 7 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x6558` | VTEC Load Threshold (Copy 2) | curve, 7 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x6566` | VTEC MAP Threshold Altitude Offset | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) | kPa (shown = stored x 0.36105) | High, carried from the P30 type |

**`0x60FA` VTEC Speed Check Disabled**

Values: option byte, 00 = off (stock): VTEC waits for the road speed flag; non-zero = no road speed condition.

Code: Same table as the P30 type's 6010 (align: sure). 1295-129B in the VTEC routine: LCB A,tbl\_60fa ; JNE 129E ; JBR 131h.0 -&gt; 12AA (RB P1.0, VTEC off). Reached with coolant 0D9h below 44h and 0F3h at or above 32h; 129E-12A7 go on to the load test (131h.1) and the switch (127h.1, P1.0).

**`0x6542` VTEC Switch Points**

Engine speeds at which VTEC switches. Under load: VTEC comes on above On when the manifold pressure is over the VTEC Load Threshold. At any load: VTEC comes on above On whatever the load. It always goes off below the lowest Off. The ROM keeps two copies and a strap on the board chooses one, so change both rows.

**`0x654A` VTEC Load Threshold (Copy 1)**

The manifold pressure VTEC needs between the two On speeds, by engine speed. Goes with Copy 1 of VTEC Switch Points.

**`0x6558` VTEC Load Threshold (Copy 2)**

The manifold pressure VTEC needs between the two On speeds, by engine speed. Goes with Copy 2 of VTEC Switch Points.

**`0x6566` VTEC MAP Threshold Altitude Offset**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: MAP code subtracted from the threshold (0 at EEh, 65h at 88h). Breakpoints: barometric sample (0A4h), 2 points, clamped. Carried from the table at 0x6456 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 3FDA..3FE0 VCAL 2 on 0A4h, stored in 159h; 11EA..11F8 subtracts it from 158h (the VTEC load threshold from tbl\_643a, stored at 11A7) before the compare with MAP 12Ch that lets VTEC engage.


## Fuel Corrections

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x6106` | Injection Timing Position by Coolant and Vacuum | grid, 2 x 3 bytes | as stored | Medium, carried from the P30 type |
| `0x610C` | MAP Prediction Delta Dead Band and Limit | grid, 2 x 2 bytes | kPa per sample (shown = stored x 0.36105) | High, carried from the P30 type |
| `0x6110` | MAP Prediction Gain (Rising, Falling) by MAP Band | grid, 3 x 2 bytes | (shown = stored / 16) | High, carried from the P30 type |
| `0x611E` | Coolant Fuel Correction (Open Loop, Light Load) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 64) | Hand-named, read from the code |
| `0x612C` | Coolant Fuel Correction (Open Loop, High Load) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 64) | Hand-named, read from the code |
| `0x613A` | Coolant Fuel Correction (Closed Loop, Light Load) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 64) | Hand-named, read from the code |
| `0x6148` | Coolant Fuel Correction (Closed Loop, High Load) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 64) | Hand-named, read from the code |
| `0x6156` | Transient Fuel Coolant Multiplier | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 64) | Hand-named, read from the code |
| `0x6164` | Coolant Fuel Correction (Open Loop, High Load, Settled) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 64) | Hand-named, read from the code |
| `0x6172` | Intake Air Temperature Fuel Correction | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) | (shown = stored / 32768) | Hand-named, read from the code |
| `0x6187` | After-Start Enrichment Decay Rates (Manual) | grid, 1 x 4 words | per firing (shown = stored / 2097152) | High, carried from the P30 type |
| `0x618F` | After-Start Enrichment Decay Rates (Auto, Park/Neutral) | grid, 1 x 4 words | per firing (shown = stored / 2097152) | Medium, carried from the P30 type |
| `0x619F` | After-Start Fuel vs Coolant Temperature | curve, 8 points of breakpoint byte + word (breakpoints: temperature byte, °C) | (shown = stored / 1024) | Hand-named, read from the code |
| `0x622F` | Open Loop MAP Threshold vs RPM | curve, 8 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | kPa (shown = stored x 0.36105 + 11.43) | High, carried from the P30 type |
| `0x623F` | Open Loop MAP Threshold Altitude Offset | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) | kPa (shown = stored x 0.36105) | Medium, carried from the P30 type |
| `0x6243` | Open Loop MAP Threshold vs RPM (High RPM, Delayed) | curve, 8 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | kPa (shown = stored x 0.36105 + 11.43) | Medium, carried from the P30 type |
| `0x6253` | Open Loop Enrichment Coolant Multiplier | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 128) | Medium |
| `0x625F` | Full Throttle TPS Threshold vs RPM (Exit) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | V (shown = stored x 5 / 256) | High, carried from the P30 type |
| `0x626B` | Full Throttle TPS Threshold vs RPM (Enter) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | V (shown = stored x 5 / 256) | High, carried from the P30 type |
| `0x6277` | Open Loop Enrichment Knock Multiplier vs RPM (Low Cam) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | (shown = stored / 128) | High |
| `0x6283` | Open Loop Enrichment Knock Multiplier vs RPM (High Cam) | curve, 6 points of breakpoint byte + byte (breakpoints: linear rpm code, RPM) | (shown = stored / 128) | High |
| `0x628F` | Decel Lean-Out Entry RPM vs Coolant Temp | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | Medium |
| `0x629D` | Decel Lean-Out Exit RPM vs Coolant Temp | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | Medium, carried from the P30 type |
| `0x62AB` | Decel Lean-Out Entry RPM vs Coolant Temp (Automatic) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | Medium, carried from the P30 type |
| `0x62B9` | Decel Lean-Out Exit RPM vs Coolant Temp (Automatic) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | Medium, carried from the P30 type |
| `0x62C7` | Individual Cylinder Fuel Trim | grid, 1 x 4 bytes | (shown = stored / 128) | Hand-named, read from the code |
| `0x62CB` | Barometric Fuel Correction Gain | curve, 6 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) | as stored | High, carried from the P30 type |
| `0x62D7` | Barometric Fuel Correction Gain vs MAP | curve, 6 points of breakpoint byte + byte (breakpoints: MAP code, kPa) | x (shown = 1 + stored / 128) | High |
| `0x62E3` | Injector Dead Time vs Battery Voltage | curve, 7 points of breakpoint byte + word (breakpoints: battery voltage, V) | ms (shown = stored x 0.0032) | High, carried from the P30 type |
| `0x62F8` | Acceleration Enrichment vs Throttle Opening Rate (Pulling Away) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High, carried from the P30 type |
| `0x62FE` | Acceleration Enrichment vs Throttle Opening Rate (Below 1600 rpm) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High, carried from the P30 type |
| `0x6304` | Acceleration Enrichment vs Throttle Opening Rate (Below 1600 rpm, After Fuel Cut) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High, carried from the P30 type |
| `0x630A` | Acceleration Enrichment vs Throttle Opening Rate (1600 to 2400 rpm) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High, carried from the P30 type |
| `0x6310` | Acceleration Enrichment vs Throttle Opening Rate (1600 to 2400 rpm, After Fuel Cut) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High, carried from the P30 type |
| `0x6316` | Acceleration Enrichment vs Throttle Opening Rate (2400 to 3600 rpm) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High, carried from the P30 type |
| `0x631C` | Acceleration Enrichment vs Throttle Opening Rate (2400 to 3600 rpm, After Fuel Cut) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High, carried from the P30 type |
| `0x6322` | Acceleration Enrichment vs Throttle Opening Rate (Above 3600 rpm) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High, carried from the P30 type |
| `0x6328` | Acceleration Enrichment vs Throttle Opening Rate (Above 3600 rpm, After Fuel Cut) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | (shown = stored / 1024) | High, carried from the P30 type |
| `0x632E` | Acceleration Enrichment Decay Thresholds and Rate | grid, 9 x 3 words | as stored | High, carried from the P30 type |
| `0x6364` | Tip-In Fuel Decay Rate vs Coolant Temperature | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) | x (shown = stored / 256) | Medium |
| `0x6376` | Tip-In Fuel Decay Rate vs Coolant Temp (Mid Band) | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) | x (shown = stored / 256) | Medium |
| `0x6388` | Throttle Closing Fuel Reduction vs Closing Rate (Gear 3 and Up, Below 2400 rpm) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | as stored | High, carried from the P30 type |
| `0x638E` | Throttle Closing Fuel Reduction vs Closing Rate (Gear 1-2, Below 2400 rpm) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | as stored | High, carried from the P30 type |
| `0x6394` | Throttle Closing Fuel Reduction vs Closing Rate (Gear 3 and Up, From 2400 rpm) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | as stored | High, carried from the P30 type |
| `0x639A` | Throttle Closing Fuel Reduction vs Closing Rate (Gear 1-2, From 2400 rpm) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | as stored | High, carried from the P30 type |
| `0x63A0` | Tip-In Fuel Barometric Factor | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) | (shown = stored / 128) | Medium, carried from the P30 type |
| `0x63A4` | Fuel Resume Enrichment RPM Drop Threshold vs RPM | curve, 7 points of breakpoint byte + word (breakpoints: low-cam rpm code, RPM) | as stored (period counts over 3 samples) | High, carried from the P30 type |
| `0x63C8` | MAP Rise Fuel Gain vs Coolant Temp | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | as stored | Medium, carried from the P30 type |
| `0x63D6` | MAP Rise Fuel Gain vs Coolant Temp (Automatic) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | as stored | Medium, carried from the P30 type |
| `0x63E4` | MAP Fall Fuel Gain vs Coolant Temp | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | as stored | Medium, carried from the P30 type |
| `0x63F2` | MAP Fall Fuel Gain vs Coolant Temp (Automatic) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | as stored | Medium, carried from the P30 type |
| `0x6400` | MAP Rise Fuel Gain vs Coolant (Above 2000 rpm, Automatic) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | as stored | Medium |
| `0x640E` | MAP Rise Fuel Gain vs Coolant (Above 2000 rpm) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | as stored | Medium |
| `0x641C` | Cranking Fuel vs Coolant Temperature | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | ms (shown = stored x 0.0032) | Hand-named, read from the code |
| `0x643B` | Cranking Fuel Factor vs Barometric Pressure | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) | (shown = stored / 128) | High, carried from the P30 type |
| `0x64B5` | Fuel Trim by Adjustment Input | grid, 2 x 6 words | (shown = stored / 32768) | Medium, carried from the P30 type |
| `0x6DD7` | MAP Sensor Failure Substitute MAP vs Throttle | curve, 2 points of breakpoint byte + byte (breakpoints: throttle position, V) | kPa (shown = stored x 0.36105 + 11.43) | High, carried from the P30 type |
| `0x6DDB` | Substitute Coolant Temperature While Cranking | grid, 1 x 5 bytes | °C (temperature byte) | High, carried from the P30 type |
| `0x78B1` | Coolant Fuel Correction MAP Blend Points | grid, 4 x 3 bytes | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x78BD` | Coolant Fuel Correction (Open Loop, Mid Load) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 64) | Hand-named, read from the code |
| `0x78CB` | Coolant Fuel Correction (Closed Loop, Mid Load) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 64) | Hand-named, read from the code |
| `0x791F` | Cranking Fuel Fast-Cranking Factor vs Coolant | curve, 2 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 128) | Hand-named, read from the code |
| `0x7923` | Cranking Fuel Fast-Cranking Point vs Coolant | curve, 2 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | as stored | Hand-named, read from the code |
| `0x7DE3` | Cranking Coolant Fuel Correction Multiplier | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 128) | Hand-named, read from the code |

**`0x6106` Injection Timing Position by Coolant and Vacuum**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 6 bytes: crank position count (0..11, the units of position table 6CEA) at which injection is timed to end. Bytes 0-2 for cold coolant (0C1h &gt;= AEh), 3-5 warmer; within each: high manifold vacuum, medium, low (0A6h against 70h/77h and 30h/38h). Carried from the table at 0x601C of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's. Values shown as stored.

Code: 200D-2039 build the index from coolant 0C1h and vacuum 0A6h; 203A reads the byte into r6; 2050-2069 divide the pulse width (3ACh x 5/4) by the crank interval 12Eh and 5C59 subtracts that from the table value to get the injection start position 133h, which the injection interrupt compares with tbl\_6CEA at 055E-0562. That the value is the end of injection is inferred from that subtraction.

**`0x610C` MAP Prediction Delta Dead Band and Limit**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 2 words: word 0 for rising MAP, word 1 for falling MAP. Low byte = smallest MAP delta (0A8h, MAP code steps per sample) that is predicted at all, high byte = largest delta used. Stock 04h and 20h for both. Carried from the table at 0x6022 of the P30 type, whose code this was read from (the tables were paired by code 10, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 0962..0984: X1 = tbl\_6022 (+2 when 21Bh.4 is clear, MAP falling); LC A,[X1] ; CMPB A,r0 with r0 = 0A8h: at or below the low byte 0A7h is the unpredicted MAP (097C); LB A,ACCH then caps r0 at the high byte before the gain from tbl\_6026 is applied.

**`0x6110` MAP Prediction Gain (Rising, Falling) by MAP Band**

Read at 0x0990: two bytes per band of the MAP code 0BDh (B0h and up, 40h and up, below), the second while the pressure falls. Values: 3 pairs of gain bytes (rising, falling), gain = byte / 16: pair 0 for previous MAP 0A5h &gt;= B0h, pair 1 for 40h..AFh, pair 2 below 40h. Stock 40h (x4) rising, 30h (x3) falling in all bands. Carried from the table at 0x6026 of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's.

Code: 095D..098E: DP = tbl\_6026 advanced by 2 per band on 0A5h (CMPB #0B0h, #040h) and by 1 when MAP is falling (21Bh.4 clear); LCB A,[DP] ; MULB with the limited MAP delta r0 ; four SRL. 0993..09A9 adds (rising) or subtracts (falling) the product to the current MAP 235h and stores it in 0A7h, the MAP code used for the fuel column. Skipped below the start rpm (21Ah.2 clear), with SCS on or MAP faults.

**`0x611E` Coolant Fuel Correction (Open Loop, Light Load)**

Fuel multiplier by coolant temperature. 1.00 changes nothing; more is richer. This ROM blends three curves by manifold pressure, in open loop and again in closed loop: a light-load, a mid-load and a high-load one, between the three pressures of Coolant Fuel Correction MAP Blend Points (0x1E6C to 0x1ED6, 0x7843 to 0x7882). This is the light-load curve of open loop (kept in 16Ah).

**`0x612C` Coolant Fuel Correction (Open Loop, High Load)**

Fuel multiplier by coolant temperature at high manifold pressure in open loop (kept in 16Bh). It also decides whether the Open Loop Enrichment Map is used: at 0x7BF1 the map's enrichment is dropped whenever it is smaller than this correction, so the engine gets the larger of the two, not both. After the start this value fades towards the Coolant Fuel Correction (Open Loop, High Load, Settled) curve (0x1EB9 to 0x1ECC).

**`0x613A` Coolant Fuel Correction (Closed Loop, Light Load)**

Fuel multiplier by coolant temperature at light load in closed loop (kept in 16Ch).

**`0x6148` Coolant Fuel Correction (Closed Loop, High Load)**

Fuel multiplier by coolant temperature at high manifold pressure in closed loop (kept in 16Dh).

**`0x6156` Transient Fuel Coolant Multiplier**

Multiplier by coolant temperature on the extra fuel given when the throttle opens (kept in 181h, used at 0x1377). 1.00 changes nothing. It is not part of the coolant fuel correction itself.

**`0x6164` Coolant Fuel Correction (Open Loop, High Load, Settled)**

The level the high-load open-loop coolant correction fades to: the difference between that curve and this one is cut by a fortieth on each pass once the conditions at 0x1E94 to 0x1EB7 hold (kept in 16Fh; 0x1EB9 to 0x1ECC, 0x7863).

**`0x6172` Intake Air Temperature Fuel Correction**

Fuel multiplier by intake air temperature. 1.00 changes nothing; more is richer.

**`0x6187` After-Start Enrichment Decay Rates (Manual)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 4 little-endian words, each an 8.8 fixed-point amount subtracted per pass from the after-start factor 160h (2000h = 1.0): word 0 while above the first level 162h, word 1 while above the second level 164h, word 2 below that when intake air is cool (0C0h &gt;= 48h), word 3 below that when intake air is hot. Carried from the table at 0x608F of the P30 type, whose code this was read from (the tables were paired by code 4, order); the RAM addresses named are that ROM's. Values shown as stored. Shown as the step taken off the after-start factor (172h, 2000h = 1.00) on each pass of the engine calculation, once per firing; the word is 256 times finer than the factor, its low byte coming off the fraction byte 171h (0x1655 to 0x165A).

Code: 1513 selects it when the automatic flag 116h.3 is clear; 1522-153F pick the word by 160h against 162h/164h and by IAT 0C0h; 1540-1552 subtract it from 160h:15Fh until 2000h, and 1575 stores the factor in 14Ah, multiplied into the pulse at 1D66. The start value comes from the coolant table 60A7 at 149F (eCtune PostfuelTable).

**`0x618F` After-Start Enrichment Decay Rates (Auto, Park/Neutral)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 4 little-endian 8.8 fixed-point words, same layout as the manual table. Carried from the table at 0x6097 of the P30 type, whose code this was read from (the tables were paired by code 4, order); the RAM addresses named are that ROM's. Values shown as stored.

Code: 1519 selects it when 116h.3 (automatic) is set and input flag 111h.5 is set; used by 1522-1552 exactly as the manual table. That 111h.5 set means park/neutral comes from the pgmfi.org wiki (A/T gear position input), not from this code. Identical to the manual table in stock.

**`0x619F` After-Start Fuel vs Coolant Temperature**

Extra fuel just after the engine starts, by coolant temperature. A bigger number is more fuel; the scale is CROME's (stored value / 1024).

**`0x622F` Open Loop MAP Threshold vs RPM**

Values: MAP code threshold (kPa = code x 0.36105 + 11.43); the code lowers it by the barometric offset 16Eh, or by 20h when the coolant is very hot. Breakpoints: engine speed (low-cam rpm code 12Dh). Carried from the table at 0x6122 of the P30 type, whose code this was read from (the tables were paired by code 4, order); the RAM addresses named are that ROM's.

Code: 15BD-15C7 looks it up with 12Dh (15C0 also compares the rpm with its 1000 rpm breakpoint byte at +0Ch for flag 127h.3); 15CC-15EF subtract the offsets, 1619-1623 compare with MAP 12Ch into 128h.3 with 8 counts of hysteresis; 16AC-16FF use that flag to leave closed loop and apply the enrichment factor 152h.

**`0x623F` Open Loop MAP Threshold Altitude Offset**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: MAP code subtracted from the threshold (0 at EEh, 30h at A0h). Breakpoints: barometric sample (0A4h), 2 points, clamped. Carried from the table at 0x6132 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 3FD2..3FD8 VCAL 2 on 0A4h, stored in 16Eh; 15E6 and 15FA subtract it from the rpm curves tbl\_6122 and tbl\_6136, whose result is compared with MAP 12Ch at 1605 (flag 128h.5, feeding the 16A3..16C7 choice of the open-loop fuel factor).

**`0x6243` Open Loop MAP Threshold vs RPM (High RPM, Delayed)**

Values: MAP code threshold (kPa = code x 0.36105 + 11.43), lowered by the barometric offset 16Eh. Breakpoints: engine speed (low-cam rpm code 12Dh). Carried from the table at 0x6136 of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's.

Code: 15F6 uses it instead of the main threshold only when option flag 116h.1 is set, rpm is above about 3900 (127h.0), coolant is not hot (127h.2) and 118h.6 is clear; 1600-1616 compare it with MAP 12Ch into 128h.4/128h.5, which run the delay counters 185h-187h at 162D-1670 and gate enrichment at 16BE. Identical to the main table in stock; what 118h.6 stands for was not traced.

**`0x6253` Open Loop Enrichment Coolant Multiplier**

Values: factor byte / 128 (80h = 1.0 cold, 8Bh = 1.086 hot), multiplied into the Open Loop Enrichment Map value (17Fh, used at 0x1832). Breakpoints: coolant temperature (0D9h), 6 points.

Code: Same table as the P30 type's 6146 (same bytes; the align file's pairing of 6146 with 625Fh is wrong). 462D-463C: LB A,0D9h ; MOV X1,#tbl\_6253 ; CMPCB A,2[X1] ; MB 219h.5,C (hot flag from the breakpoint 1Fh at 6255h) ; CAL 5839 (pair interpolation) ; STB A,17Fh. 1832-183F multiplies the map-derived factor by 17Fh / 128 (MULB, SLLB, ROLB) on the way to the open-loop fuel factor. A 6-pair curve, not plain data.

**`0x625F` Full Throttle TPS Threshold vs RPM (Exit)**

Values: throttle position threshold, same units as throttle byte 0B9h. Breakpoints: engine speed (low-cam rpm code 12Dh). Carried from the table at 0x6152 of the P30 type, whose code this was read from (the tables were paired by code 8, bytes 100%); the RAM addresses named are that ROM's.

Code: 15AB selects it while the full-throttle flag 127h.6 is set; VCAL 0 at 15B4, compared with throttle 0B9h at 15B5, result back to 127h.6. That flag forces the open-loop enrichment path at 16A9-16C9. The base ROM of eCtune has the same pair at 161C-1628 (CloseLoopParamB).

**`0x626B` Full Throttle TPS Threshold vs RPM (Enter)**

Values: throttle position threshold, same units as throttle byte 0B9h. Breakpoints: engine speed (low-cam rpm code 12Dh). Carried from the table at 0x615E of the P30 type, whose code this was read from (the tables were paired by code 8, bytes 100%); the RAM addresses named are that ROM's.

Code: 15B1 selects it while the full-throttle flag 127h.6 is clear (higher values than the exit table, so the pair is a hysteresis); VCAL 0 at 15B4, compared with 0B9h at 15B5, result to 127h.6, used at 16A9. eCtune CloseLoopParamA is the same table (read at its 1622).

**`0x6277` Open Loop Enrichment Knock Multiplier vs RPM (Low Cam)**

Read at 0x185A by low-cam rpm code 133h while flag 127h.1 is clear. Values: fuel factor, byte / 128 (stock all 80h = 1.0), multiplied into the open-loop enrichment only while the knock retard 246h is 0Ch (3 degrees) or more (0x1840 to 0x186A). Breakpoints: engine speed (low-cam rpm code 133h), 6 points.

Code: Same table as the P30 type's 616A (hint confirmed). 1858-1872: LB A,133h ; MOV X1,#tbl\_6277 kept when the high-cam flag 127h.1 is clear ; CAL 5839 ; MOVB r0,r2 ; MULB ; SLLB ; ROLB multiplies the factor r2 (map value x coolant multiplier 17Fh, 1832-183F) by it / 128, clamped to FFh and limited to 56h at 1874. A 6-pair curve, not plain data.

**`0x6283` Open Loop Enrichment Knock Multiplier vs RPM (High Cam)**

Read at 0x1862 by the linear rpm code 0C2h while flag 127h.1 is set. Values: fuel factor, byte / 128 (stock all 80h = 1.0), multiplied into the open-loop enrichment only while the knock retard 246h is 0Ch (3 degrees) or more (0x1840 to 0x186A). Breakpoints: engine speed (linear rpm code 0C2h, 35.21 rpm per step), 6 points.

Code: Same table as the P30 type's 6176 (hint confirmed). 185D-1862: with the high-cam flag 127h.1 set, LB A,0C2h ; MOV X1,#tbl\_6283 ; then the same CAL 5839 and multiply at 1865-1872 as 6277h. A 6-pair curve, not plain data.

**`0x628F` Decel Lean-Out Entry RPM vs Coolant Temp**

Values: low-cam rpm code (A0h cold, 5Bh hot). Breakpoints: coolant temperature (0D9h).

Code: Same table as the P30 type's 6182 (same bytes; the align file paired 6182 with 645Bh, which is wrong). 460A-4623: MOV X1,#tbl\_629d (exit, already named) ; MOV X2,#tbl\_628f, kept when 216h.3 is clear (manual) ; CAL 5839 on 0D9h for X1 then X2 (461B, 4623); the pair is stored as the word 1A8h, entry in the high byte (P30 3F0B-3F20). The lean-out reading is carried from the P30 type. Placeholder input is right.

**`0x629D` Decel Lean-Out Exit RPM vs Coolant Temp**

Values: low-cam rpm code (8Eh cold, 3Eh hot). Breakpoints: coolant temperature (0C1h). Carried from the table at 0x6190 of the P30 type, whose code this was read from (the tables were paired by order, bytes 93%); the RAM addresses named are that ROM's.

Code: 3F0B/3F1A VCAL 0, low byte of word 1EAh (5FBC); 18F5 loads it when flag 123h.5 (reduction active) is set, 5A5E compares it with 12Dh; above it 1919 sets fuel factor 154h to F3h (DAh automatic), applied as x 154h / 256 at 1D08. Manual (216h.3 clear). Calling the reduction a decel lean-out is my reading.

**`0x62AB` Decel Lean-Out Entry RPM vs Coolant Temp (Automatic)**

Values: low-cam rpm code. Breakpoints: coolant temperature (0C1h). Carried from the table at 0x619E of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: Same use as 6182 (1EBh, 18FC); 3F17 selects it when 216h.3 is set.

**`0x62B9` Decel Lean-Out Exit RPM vs Coolant Temp (Automatic)**

Values: low-cam rpm code. Breakpoints: coolant temperature (0C1h). Carried from the table at 0x61AC of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: Same use as 6190 (1EAh, 18F5); 3F14 selects it when 216h.3 is set.

**`0x62C7` Individual Cylinder Fuel Trim**

Fuel multiplier for each injector: the injector time is multiplied by byte / 128 (0x2280), so 1.000 changes nothing and more is richer. Used only while the switch Individual Cylinder Fuel Trim Enable (60F8) is on; the factory ROM has it off. CROME shows these bytes the other way round (2 - byte / 128), which the code does not bear out.

**`0x62CB` Barometric Fuel Correction Gain**

Values: gain byte (0 at F8h and above, 32h at 90h and below). Breakpoints: barometric sample (0A4h). Carried from the table at 0x61BE of the P30 type, whose code this was read from (the tables were paired by order, bytes 92%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 3FC2..3FC8 VCAL 0 on 0A4h, stored in 156h; 1C99..1CB6 multiplies it by the MAP curve tbl\_61ca and adds 200h to form the fuel multiplier word 14Eh used at 1D31. eCtune has a BaroFuelTable (stride 2). Placeholder input is right.

**`0x62D7` Barometric Fuel Correction Gain vs MAP**

Values: gain on the barometric correction, gain = (128 + byte) / 128 (stock 00h from code 70h up, 15h at 50h, 26h at 30h, E0h at 10h, FFh at 00h). Breakpoints: MAP code 132h, 6 points. Values shown as stored. Shown as the gain itself, (128 + byte) / 128.

Code: Same table as the P30 type's 61CA (by order, between 62CBh and 62E3h; similar bytes). 1ED8-1EF7: LB A,132h ; MOV X1,#tbl\_62d7 ; CAL 5839 ; ADD A,#80h ; multiplied by the barometric factor 169h (table 62CBh) ; SLL / ROL ; ADD A,#200h ; ST A,160h, a fuel factor of the pulse calculation. The scaling differs from the P30 type (there 1 + byte / 512). Placeholder gave no input: it is MAP.

**`0x62E3` Injector Dead Time vs Battery Voltage**

Values: word added to the injector pulse width, timer ticks (64h at FFh, 280h at 54h and below). Breakpoints: battery voltage (0C3h). Carried from the table at 0x61D6 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 414C..4152 VCAL 1 on 0C3h, word stored in 13Ch; added to the computed pulse width at 140E, 1EFD and 1F9B. eCtune InjectorBatteryOffsetTable (3 bytes per entry) is the same shape. Placeholder input is right.

**`0x62F8` Acceleration Enrichment vs Throttle Opening Rate (Pulling Away)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh). Carried from the table at 0x61EB of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 94%); the RAM addresses named are that ROM's.

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

**`0x62FE` Acceleration Enrichment vs Throttle Opening Rate (Below 1600 rpm)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh). Carried from the table at 0x61EB of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 94%); the RAM addresses named are that ROM's.

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

**`0x6304` Acceleration Enrichment vs Throttle Opening Rate (Below 1600 rpm, After Fuel Cut)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh). Carried from the table at 0x61EB of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 94%); the RAM addresses named are that ROM's.

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

**`0x630A` Acceleration Enrichment vs Throttle Opening Rate (1600 to 2400 rpm)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh). Carried from the table at 0x61EB of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 94%); the RAM addresses named are that ROM's.

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

**`0x6310` Acceleration Enrichment vs Throttle Opening Rate (1600 to 2400 rpm, After Fuel Cut)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh). Carried from the table at 0x61EB of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 94%); the RAM addresses named are that ROM's.

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

**`0x6316` Acceleration Enrichment vs Throttle Opening Rate (2400 to 3600 rpm)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh). Carried from the table at 0x61EB of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 94%); the RAM addresses named are that ROM's.

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

**`0x631C` Acceleration Enrichment vs Throttle Opening Rate (2400 to 3600 rpm, After Fuel Cut)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh). Carried from the table at 0x61EB of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 94%); the RAM addresses named are that ROM's.

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

**`0x6322` Acceleration Enrichment vs Throttle Opening Rate (Above 3600 rpm)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh). Carried from the table at 0x61EB of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 94%); the RAM addresses named are that ROM's.

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

**`0x6328` Acceleration Enrichment vs Throttle Opening Rate (Above 3600 rpm, After Fuel Cut)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 9 entries of 6 bytes, each a two-point curve for VCAL 3: rate high, amount word at high, rate low, amount word at low. Amount x base pulse 1E4h / 1024 = added fuel. Entry 0: pulling away from idle below 5 km/h; entries 1/2: below rpm code 66h; 3/4: 66h..8Ch; 5/6: 8Dh..B3h; 7/8: B4h and above; the second of each pair applies just after a decel fuel cut (126h.4). Breakpoints: throttle opening rate (TPS change 0BDh, or long-term change 0BEh). Carried from the table at 0x61EB of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 94%); the RAM addresses named are that ROM's.

Code: 1303-132C builds the entry offset in 172h from 118h.1, road speed 0B4h, 126h.4 and rpm code 12Dh; 1332 adds it to the table, VCAL 3 at 1337 with the TPS rate in r0 (set 12B5/12BD), CAL 50B1 scales by 1E4h and 13CA stores the enrichment in 13Ah, added to the pulse at 1EEC-1F01. The tip-in code of eCtune's base ROM (13xx) has the same shape.

**`0x632E` Acceleration Enrichment Decay Thresholds and Rate**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 9 entries of 3 little-endian words, same entry selection as the acceleration enrichment table: word 0 = level above which the enrichment drops 100 per pass, word 1 = level above which it drops 75 x coolant factor 1E6h, word 2 = final decay rate, multiplied by coolant factor 1E8h. Units are those of the enrichment word 13Ah. Carried from the table at 0x6221 of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 1377-13B7: when no new tip-in, 13Ah is compared with word 0 (1387) and word 1 (1392) of the entry at 6221 + 172h and reduced by 100, by 75 x 1E6h (13A4) or by word 2 x 1E8h (1395-139C), never below the threshold just crossed; result back to 13Ah at 13CA.

**`0x6364` Tip-In Fuel Decay Rate vs Coolant Temperature**

Values: 6 triplets (coolant byte, word): decay step factor, 004Dh cold to 0100h hot. Breakpoints: coolant temperature (0D9h). Values shown as stored. Shown as a factor on the decay step, 1.00 when hot.

Code: Same table as the P30 type's 6257 (same bytes; the hints 6050 and 653A are wrong). 46B5-46BA: LB A,r2 (0D9h) ; MOV X1,#tbl\_6364 ; VCAL 0 (the triplet lookup of this ROM) ; stored to 186h, which 1499 loads into er0 for the decay of the throttle-opening enrichment 142h (P30 1E6h at 13A4). Placeholder input is right.

**`0x6376` Tip-In Fuel Decay Rate vs Coolant Temp (Mid Band)**

Values: bytes 0-17: 6 triplets (coolant byte, word), word multiplier of the decay step (4Dh cold, 100h hot). Bytes 18-29 (6388h-6393h) are not part of it: they are the first two 6-byte entries (rpm code below 8Dh; gear 3 and up, then gear 1-2) of the Throttle Closing Fuel Reduction table named at 6394h. Breakpoints: coolant temperature (0D9h). Values shown as stored.

Code: Same table as the P30 type's 6269 (same bytes). 46BD-46C3: LB A,0D9h ; MOV X1,#tbl\_6376 ; VCAL 0 ; stored to 188h, loaded at 147F and multiplied with the entry of table 632Eh (P30 1E8h at 1395). Tail: 143C-1454 MOV X1,#tbl\_6394 ; +6 when gear 251h is below 3 ; SUB X1,#0Ch when rpm code 133h is below 8Dh ; VCAL 2, so that table really starts at 6388h and the item at 6394h holds only its last two entries.

**`0x6388` Throttle Closing Fuel Reduction vs Closing Rate (Gear 3 and Up, Below 2400 rpm)**

The entry for low-cam rpm code under 8Dh in gear 3 and up (0x143C to 0x1454: the table address less 0Ch, plus 6 below gear 3). Values: 4 entries of 6 bytes (VCAL 3 two-point: rate high, word at high, rate low, word at low). Low byte of the result = fuel factor / 256, 00 (from word 0100h) = no reduction. Entry 0: gear 3 and up, rpm code below 8Dh; 1: gear 1-2, below 8Dh; 2: gear 3 and up, 8Dh and above; 3: gear 1-2, 8Dh and above. Breakpoints: throttle closing rate (TPS change 0BDh/0BEh). Carried from the table at 0x627B of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's. Values shown as stored.

Code: 1346-1365 needs rpm code 12Dh &gt;= 66h, closing flag 124h.1 and 11Bh.3, picks the entry by current gear 24Fh (&lt; 3 adds 6) and rpm (&gt;= 8Dh adds 12); VCAL 3 at 136A, low byte to 155h at 13BA, which multiplies the correction factor at 1D13-1D1C and recovers by 3 per pass at 1373. The base ROM of eCtune reads its tip-out table the same way at 1357-136F.

**`0x638E` Throttle Closing Fuel Reduction vs Closing Rate (Gear 1-2, Below 2400 rpm)**

Values: 4 entries of 6 bytes (VCAL 3 two-point: rate high, word at high, rate low, word at low). Low byte of the result = fuel factor / 256, 00 (from word 0100h) = no reduction. Entry 0: gear 3 and up, rpm code below 8Dh; 1: gear 1-2, below 8Dh; 2: gear 3 and up, 8Dh and above; 3: gear 1-2, 8Dh and above. Breakpoints: throttle closing rate (TPS change 0BDh/0BEh). Carried from the table at 0x627B of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's. Values shown as stored.

Code: 1346-1365 needs rpm code 12Dh &gt;= 66h, closing flag 124h.1 and 11Bh.3, picks the entry by current gear 24Fh (&lt; 3 adds 6) and rpm (&gt;= 8Dh adds 12); VCAL 3 at 136A, low byte to 155h at 13BA, which multiplies the correction factor at 1D13-1D1C and recovers by 3 per pass at 1373. The base ROM of eCtune reads its tip-out table the same way at 1357-136F.

**`0x6394` Throttle Closing Fuel Reduction vs Closing Rate (Gear 3 and Up, From 2400 rpm)**

Values: 4 entries of 6 bytes (VCAL 3 two-point: rate high, word at high, rate low, word at low). Low byte of the result = fuel factor / 256, 00 (from word 0100h) = no reduction. Entry 0: gear 3 and up, rpm code below 8Dh; 1: gear 1-2, below 8Dh; 2: gear 3 and up, 8Dh and above; 3: gear 1-2, 8Dh and above. Breakpoints: throttle closing rate (TPS change 0BDh/0BEh). Carried from the table at 0x627B of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's. Values shown as stored.

Code: 1346-1365 needs rpm code 12Dh &gt;= 66h, closing flag 124h.1 and 11Bh.3, picks the entry by current gear 24Fh (&lt; 3 adds 6) and rpm (&gt;= 8Dh adds 12); VCAL 3 at 136A, low byte to 155h at 13BA, which multiplies the correction factor at 1D13-1D1C and recovers by 3 per pass at 1373. The base ROM of eCtune reads its tip-out table the same way at 1357-136F.

**`0x639A` Throttle Closing Fuel Reduction vs Closing Rate (Gear 1-2, From 2400 rpm)**

Values: 4 entries of 6 bytes (VCAL 3 two-point: rate high, word at high, rate low, word at low). Low byte of the result = fuel factor / 256, 00 (from word 0100h) = no reduction. Entry 0: gear 3 and up, rpm code below 8Dh; 1: gear 1-2, below 8Dh; 2: gear 3 and up, 8Dh and above; 3: gear 1-2, 8Dh and above. Breakpoints: throttle closing rate (TPS change 0BDh/0BEh). Carried from the table at 0x627B of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's. Values shown as stored.

Code: 1346-1365 needs rpm code 12Dh &gt;= 66h, closing flag 124h.1 and 11Bh.3, picks the entry by current gear 24Fh (&lt; 3 adds 6) and rpm (&gt;= 8Dh adds 12); VCAL 3 at 136A, low byte to 155h at 13BA, which multiplies the correction factor at 1D13-1D1C and recovers by 3 per pass at 1373. The base ROM of eCtune reads its tip-out table the same way at 1357-136F.

**`0x63A0` Tip-In Fuel Barometric Factor**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: factor byte (80h at E3h and above, 40h at BDh and below). Breakpoints: barometric sample (0A4h), 2 points, clamped. Carried from the table at 0x6293 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 3FCA..3FD0 VCAL 2 on 0A4h, stored in 171h; 129A multiplies 170h by it, then by 16Fh (coolant curve 606C) and 14Ch (intake air curve 607A), giving 1E4h, the scale used by 50B1 for transient fuel (1EA2). Layout: x high, y, x low, y.

**`0x63A4` Fuel Resume Enrichment RPM Drop Threshold vs RPM**

Values: word: change of crank period over three samples (0B0h, timer counts) above which extra fuel is added after a decel fuel cut. Breakpoints: engine speed (low-cam rpm code 12Dh). Carried from the table at 0x62A3 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: For 4 passes after a fuel cut ends (counter 17Dh, 1E53-1E87) 1E7C-1E7F look it up with 12Dh (VCAL 1) and 1E80 compares it with 0B0h (computed at 0789-0791); if rpm is falling (11Bh.7 clear) faster than the threshold, 1E8D-1EA2 add 250/1024 or 125/1024 of the base pulse as 142h, added to the pulse at 1F01.

**`0x63C8` MAP Rise Fuel Gain vs Coolant Temp**

Values: gain byte multiplying the MAP change 0A9h. Breakpoints: coolant temperature (0C1h). Carried from the table at 0x62C7 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: Same use as 62D5 (173h, 5B5D, 1DBA); 4021 selects it when the automatic flag 216h.3 is clear.

**`0x63D6` MAP Rise Fuel Gain vs Coolant Temp (Automatic)**

Values: gain byte multiplying the MAP change 0A9h. Breakpoints: coolant temperature (0C1h). Carried from the table at 0x62D5 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 401B..4025 VCAL 0, stored in 173h; 5B5D loads it below rpm code 80h (2000 rpm) when MAP is rising (11Bh.5), 1DB4..1DC6 multiplies it by min(0A9h, 18h) and stores 13Eh. Kept when 216h.3 is set (401E). Above 2000 rpm the curve in code at 5B80/5B8E (1EEh) is used instead.

**`0x63E4` MAP Fall Fuel Gain vs Coolant Temp**

Values: gain byte multiplying the MAP change 0A9h. Breakpoints: coolant temperature (0C1h). Carried from the table at 0x62E3 of the P30 type, whose code this was read from (the tables were paired by code 4, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: Same use as 62F1 (174h, 1DAF); 402E selects it when 216h.3 is clear. Input is coolant temperature (r2 = 0C1h).

**`0x63F2` MAP Fall Fuel Gain vs Coolant Temp (Automatic)**

Values: gain byte multiplying the MAP change 0A9h. Breakpoints: coolant temperature (0C1h). Carried from the table at 0x62F1 of the P30 type, whose code this was read from (the tables were paired by code 4, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 4028..4032 VCAL 0 (input is r2 = 0C1h, which the placeholder lacked), stored in 174h; 1DAF loads it when MAP is falling (11Bh.5 clear), x min(0A9h, 10h), then VCAL 7 at 1DC2 (taken to be a negation), stored in 13Eh. Kept when 216h.3 is set (402B).

**`0x6400` MAP Rise Fuel Gain vs Coolant (Above 2000 rpm, Automatic)**

Values: gain byte multiplying the MAP change 0C1h (limited to 18h): 80h cold to 10h hot. Breakpoints: coolant temperature (0D9h), 7 points. Values shown as stored.

Code: Not a table of the P30 type (there the gain above 2000 rpm is a curve inside the code at 5B80). 46A7-46B3: MOV X1,#tbl\_6400 kept when 216h.3 (automatic) is set ; CAL 5839 on 0D9h ; STB A,18Dh. 1FE2-2006: with MAP rising (123h.5) r0 = 18Dh when rpm code 133h is 80h or more (18Bh from 63C8h/63D6h below that) ; MULB with min(0C1h,18h) ; SRL ; ST A,146h, the transient fuel term. Placeholder input is right.

**`0x640E` MAP Rise Fuel Gain vs Coolant (Above 2000 rpm)**

Values: gain byte multiplying the MAP change 0C1h (limited to 18h): 80h cold to 08h hot. Breakpoints: coolant temperature (0D9h), 7 points. Values shown as stored.

Code: Manual partner of 6400h: 46AA-46AD select it when 216h.3 is clear; same use (CAL 5839 at 46B0, 18Dh, 1FE2-2006, 146h). Not a table of the P30 type.

**`0x641C` Cranking Fuel vs Coolant Temperature**

Injector time while the starter turns the engine, by coolant temperature.

**`0x643B` Cranking Fuel Factor vs Barometric Pressure**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: two-point curve (VCAL 2: baro high, factor, baro low, factor), factor = byte / 128. Stock: 80h at E3h and above, 5Ah at A7h and below. Breakpoints: barometric sample 0A4h. Carried from the table at 0x631B of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 13E2-13E8 looks it up with 0A4h while cranking and stores 152h; 13EA-13F2 multiplies it into the cranking pulse together with 153h and 138h.

**`0x64B5` Fuel Trim by Adjustment Input**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 12 words, factor / 32768 (7852h = 0.94 .. 87AEh = 1.06): words 0..5 indexed by input / 48 above the rpm gate, words 6..11 by the folded remainder (input mod 48, mirrored on odd steps, / 9) below it. Carried from the table at 0x638B of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's.

Code: 4079..40A8: analog input 3C2h (wiki 'unused analog input'; F0h and above read as 76h) is split by DIVB 30h; 223h.1 (rpm code above AAh/B0h, about 3400 rpm) picks the half; the word goes to 150h and multiplies the fuel at 1D2B. Bypassed (8000h, input used as ignition trim 241h instead) when bit 1 of option 6000 is set; stock 6000 = 0.

**`0x6DD7` MAP Sensor Failure Substitute MAP vs Throttle**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: MAP code (same scale as 235h/0A7h, kPa = code x 0.36105 + 11.43): F0h at throttle 60h, 70h at throttle 20h, clamped outside (VCAL 2 layout: x high, y, x low, y). Breakpoints: throttle position (0B9h, high byte of the throttle sample), two points: 60h and 20h. Carried from the table at 0x6B1B of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's.

Code: 0843..084F: when 212h.2 (code 3 stored) or 212h.4 (code 5 stored) is set the MAP sample is skipped and LB A,0B9h ; MOV X1,#tbl\_6b1b ; VCAL 2 supplies the MAP value that goes to 12Ch/235h (0869..086B) and the delta 0A8h. Not a general curve: 4 bytes, 2 points.

**`0x6DDB` Substitute Coolant Temperature While Cranking**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 5 coolant temperature sensor bytes, indexed by countdown timer 2BAh / 20 (index 4 first, 28h hot, down to index 0, DFh cold). Carried from the table at 0x6B1F of the P30 type, whose code this was read from (the tables were paired by code 4, order, bytes 100%); the RAM addresses named are that ROM's.

Code: 3BA3..3BB4: with the coolant sensor fault stored (212h.5) and the engine cranking (217h.5) 2BAh (loaded with 63h at 3A42) is divided by 14h, the byte is read and written to 0C1h; when running the fixed value 3Bh is used instead (3BB8).

**`0x78B1` Coolant Fuel Correction MAP Blend Points**

The three manifold pressures (MAP code 132h) between which the light-load, mid-load and high-load coolant fuel curves are blended (0x1E79 to 0x1E8E, 0x7843 to 0x7882): at the high point and above the High Load curve is used alone, between the high and mid points it is blended with the Mid Load curve, between the mid and low points the Mid Load curve with the Light Load one. While the high-load correction is still fading to its settled level, only the high and low points are used (0x7863). Among the instructions (0x78B1) in the ROM with number 304.

**`0x78BD` Coolant Fuel Correction (Open Loop, Mid Load)**

Fuel multiplier by coolant temperature at mid load in open loop, blended with the light-load and high-load curves by manifold pressure (0x7884 to 0x788D, kept in 1FEh). 1.00 changes nothing. Among the instructions (0x78BD) in the ROM with number 304.

**`0x78CB` Coolant Fuel Correction (Closed Loop, Mid Load)**

Fuel multiplier by coolant temperature at mid load in closed loop (0x788F to 0x7896, kept in 1FFh). 1.00 changes nothing. Among the instructions (0x78CB) in the ROM with number 304.

**`0x791F` Cranking Fuel Fast-Cranking Factor vs Coolant**

Multiplier on the cranking fuel when the engine cranks fast, by coolant temperature (two points, 0x790B to 0x7910). The multiplier runs from this value, with the crank period's high byte (0C5h) at or below Cranking Fuel Fast-Cranking Point vs Coolant, up to 1.00 at 30h (about 150 rpm) and slower (0x7911 to 0x791C, kept in 164h and applied to the cranking fuel at 0x14E8). Among the instructions (0x791F) in the ROM with number 304.

**`0x7923` Cranking Fuel Fast-Cranking Point vs Coolant**

The crank period high byte (0C5h; rpm = 1875000 / (value x 256), so 12h is about 400 rpm) at and below which Cranking Fuel Fast-Cranking Factor applies in full, by coolant temperature (two points, 0x7904 to 0x790A). Shown as stored. Among the instructions (0x7923) in the ROM with number 304.

**`0x7DE3` Cranking Coolant Fuel Correction Multiplier**

While the engine is cranking or stalled (flag 217h.5), the fuel factor 182h is the high-load open-loop coolant correction (16Bh) multiplied by this value / 128, and never less than 1.00 (0x1352, 0x7DD5 to 0x7DE0, 0x135F to 0x1370). Among the instructions (0x7DE3) in the ROM with number 304.


## Ignition Corrections

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x6706` | Torque Reduction Ignition Retard vs RPM (Knock Retard up to 7Fh) | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° (shown = stored / 4) | Medium |
| `0x6732` | Torque Reduction Ignition Retard vs RPM (Knock Retard Above 7Fh) | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° (shown = stored / 4) | Medium |
| `0x675E` | Torque Reduction Ignition Retard vs RPM (Stage 2) (Knock Retard up to 7Fh) | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° (shown = stored / 4) | Medium |
| `0x678A` | Torque Reduction Ignition Retard vs RPM (Stage 2) (Knock Retard Above 7Fh) | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° (shown = stored / 4) | Medium |
| `0x67D1` | Torque Reduction Base Ignition vs RPM (High Cam) | curve, 22 points of breakpoint byte + byte (breakpoints: linear rpm code, RPM) | ° BTDC (shown = stored x 0.25 - 6) | Medium, carried from the P30 type |
| `0x67FD` | Torque Reduction Base Ignition vs RPM (Low Cam) | curve, 22 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° BTDC (shown = stored x 0.25 - 6) | Medium, carried from the P30 type |
| `0x6C7A` | Ignition Dwell vs RPM | curve, 8 points of breakpoint byte + byte (breakpoints: linear rpm code, RPM) | ° crank (shown = stored x 45 / 64) | High, carried from the P30 type |
| `0x6C8A` | Ignition Dwell Battery Voltage Factor | curve, 9 points of breakpoint byte + byte (breakpoints: battery voltage, V) | x (shown = stored / 64) | High, carried from the P30 type |
| `0x6C9E` | Ignition Delay Compensation Advance vs RPM | curve, 7 points of breakpoint byte + byte (breakpoints: linear rpm code, RPM) | ° (shown = stored / 4) | High, carried from the P30 type |
| `0x6CAC` | Part Load Ignition Retard vs Coolant Temperature | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6CB8` | Part Load Ignition Retard MAP Fade Points | grid, 1 x 2 bytes | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x6CBA` | Cold Engine Ignition Advance (Light Load) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6CC8` | Cold Engine Ignition Advance (High Load) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6CD6` | Ignition Temperature Correction MAP Blend Points | grid, 2 x 2 bytes | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x6CDA` | Hot Engine Ignition Retard (Light Load) | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6CE6` | Hot Engine Ignition Retard (High Load) | curve, 6 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6CF2` | Hot Intake Air Ignition Retard | curve, 5 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6D1C` | Minimum Ignition Advance (High Cam) | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x7028) | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x6D30` | Minimum Ignition Advance (High Cam, Torque Reduction) | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x7028) | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x6D44` | Minimum Ignition Advance (Low Cam) | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x7014) | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x6D58` | Minimum Ignition Advance (Low Cam, Torque Reduction) | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x7014) | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x6D6C` | Open-Loop Ignition Advance vs RPM | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° (shown = stored / 4) | Medium, carried from the P30 type |
| `0x6D78` | Open-Loop Ignition Advance vs RPM (Sustained Load) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° (shown = stored / 4) | Medium, carried from the P30 type |
| `0x6D84` | Tip-In Ignition Retard Throttle Limit vs Engine Speed | curve, 7 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | V (shown = stored x 5 / 256) | Medium, carried from the P30 type |
| `0x6D92` | Tip-In Ignition Retard vs Engine Speed | curve, 7 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° (shown = stored / 4) | Medium |
| `0x6DA5` | Tip-In Ignition Retard Throttle Factor | curve, 6 points of breakpoint byte + byte (breakpoints: throttle position, V) | (shown = stored / 128) | High |
| `0x6DB1` | High Vacuum Ignition Retard vs RPM | curve, 9 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | ° (shown = stored / 4) | Medium, carried from the P30 type |
| `0x6DF0` | Knock Control Failsafe Retard (High Cam) | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x7028) | ° (shown = cell x 0.25) | Hand-named, read from the code |
| `0x6E04` | Knock Control Failsafe Retard (Low Cam) | map, 1 rows x 20 columns (rows: , fixed labels (not stored); columns: RPM at 0x7014) | ° (shown = cell x 0.25) | Hand-named, read from the code |
| `0x7CB8` | A/T Throttle Ignition Advance Enable | switch (00 off, FF on) | on / off | Hand-named, read from the code |
| `0x7CB9` | A/T Throttle Ignition Advance vs Throttle Position | curve, 6 points of breakpoint byte + byte (breakpoints: throttle position, V) | ° (shown = stored / 4) | Hand-named, read from the code |

**`0x6706` Torque Reduction Ignition Retard vs RPM (Knock Retard up to 7Fh)**

Used while flag 221h.6 is clear, that is while the knock retard 246h is 7Fh or less (0x0D3A to 0x0D5B). Values: ignition retard, byte / 4 deg, stored in 23Dh; stock all FFh (unused). The second curve (6732h) is taken when 221h.6 is set (knock retard 246h above 7Fh). Breakpoints: engine speed, low-cam rpm code 238h; two 22-point curves of 44 bytes each.

Code: Same table as the P30 type's 656Eh (the default of the pair there too). 0D47..0D64: when the request level 19Ch is 1, MOV X1,#6706h (675Eh instead when 0B8h.6 is set) ; ADD X1,#2Ch if 221h.6 ; LB A,238h ; CAL 5839 ; STB A,23Dh (0D76), one of the retard terms summed at 0FAF. Level 3 forces FFh while the coolant byte is below FFh (0D66..0D74). Placeholder shape is wrong: these are curves.

**`0x6732` Torque Reduction Ignition Retard vs RPM (Knock Retard Above 7Fh)**

Used while flag 221h.6 is set (0x0D5B adds 2Ch to the table address). Values: ignition retard, byte / 4 deg, stored in 23Dh; stock all FFh (unused). The second curve (6732h) is taken when 221h.6 is set (knock retard 246h above 7Fh). Breakpoints: engine speed, low-cam rpm code 238h; two 22-point curves of 44 bytes each.

Code: Same table as the P30 type's 656Eh (the default of the pair there too). 0D47..0D64: when the request level 19Ch is 1, MOV X1,#6706h (675Eh instead when 0B8h.6 is set) ; ADD X1,#2Ch if 221h.6 ; LB A,238h ; CAL 5839 ; STB A,23Dh (0D76), one of the retard terms summed at 0FAF. Level 3 forces FFh while the coolant byte is below FFh (0D66..0D74). Placeholder shape is wrong: these are curves.

**`0x675E` Torque Reduction Ignition Retard vs RPM (Stage 2) (Knock Retard up to 7Fh)**

Values: ignition retard, byte / 4 deg, stored in 23Dh; stock all FFh (unused). The second curve (678Ah) is taken when 221h.6 is set. Breakpoints: engine speed, low-cam rpm code 238h; two 22-point curves of 44 bytes each.

Code: 0D50..0D55: MB C,0B8h.6 ; MOV X1,#675Eh replaces 6706h when 0B8h.6 is set, i.e. the request 0D7h is above the first threshold row of 66EAh (1175) while the level is still 1; same use as 6706h. The hint is wrong: the P30 type's 656Eh is the partner 6706h; this one corresponds to the P30 type's code-area table 5869h (taken there when 0A0h.1 is set).

**`0x678A` Torque Reduction Ignition Retard vs RPM (Stage 2) (Knock Retard Above 7Fh)**

Values: ignition retard, byte / 4 deg, stored in 23Dh; stock all FFh (unused). The second curve (678Ah) is taken when 221h.6 is set. Breakpoints: engine speed, low-cam rpm code 238h; two 22-point curves of 44 bytes each.

Code: 0D50..0D55: MB C,0B8h.6 ; MOV X1,#675Eh replaces 6706h when 0B8h.6 is set, i.e. the request 0D7h is above the first threshold row of 66EAh (1175) while the level is still 1; same use as 6706h. The hint is wrong: the P30 type's 656Eh is the partner 6706h; this one corresponds to the P30 type's code-area table 5869h (taken there when 0A0h.1 is set).

**`0x67D1` Torque Reduction Base Ignition vs RPM (High Cam)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: base ignition byte that replaces the map value in 244h (map scale, byte x 0.25 - 6 deg); stock all FFh (unused). Breakpoints: engine speed, linear rpm code 0AAh (35.21 rpm per step), 22 points. Carried from the table at 0x65E1 of the P30 type, whose code this was read from (the tables were paired by code 4, order); the RAM addresses named are that ROM's.

Code: 0B36 JBS 21Dh.4 -&gt; 0B7E: LB A,0AAh ; MOV X1,#tbl\_65e1 ; (21Fh.1 set) VCAL 0 ; STB A,244h instead of the 2-D lookup at 0B78. 21Dh.4 is the copy of 11Dh.4, set at 1137 when the request level 1CAh from analog input ADCR5H (0BFh) / P4.6 is 2 or more (107C..1164); the same state cuts cylinders with the masks at 65C6h (1143..1154, 0594..05A5). What sends the request (traction control or similar) is not shown by the code; the whole block needs option flag 116h.5 and inline thresholds that are FFh here. Placeholder shape is wrong: it is a 22-pair curve.

**`0x67FD` Torque Reduction Base Ignition vs RPM (Low Cam)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: base ignition byte that replaces the map value in 244h (map scale, byte x 0.25 - 6 deg); stock all FFh (unused). Breakpoints: engine speed, low-cam rpm code 236h, 22 points. Carried from the table at 0x660D of the P30 type, whose code this was read from (the tables were paired by code 5, order); the RAM addresses named are that ROM's.

Code: 0B83..0B8C: with 21Dh.4 set and 21Fh.1 clear (low cam) LB A,236h ; MOV X1,#tbl\_660d ; VCAL 0 ; STB A,244h. Same feature and same limits of evidence as 65E1; 21Fh.1 selects between the two. Placeholder shape is wrong: it is a 22-pair curve.

**`0x6C7A` Ignition Dwell vs RPM**

Values: dwell angle factor, unknown units: 10h up to 387 rpm rising to B8h at 8976 rpm; multiplied by the battery voltage factor 24Bh (from 69F6h, 3EE2) to give the dwell angle 24Ch/24Dh. Breakpoints: engine speed, linear rpm code 0AAh (35.21 rpm per step), 8 points. Carried from the table at 0x69E6 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Shown as crank degrees of coil charge with the battery factor at 1.00: the dwell angle is this value x the battery factor. Measured in the emulator from 800 to 3500 rpm, the coil charged for table x battery factor x 45/4096 degrees to within 0.4% (the battery factor is 40h, 1.00, at 14 V); at 5400 rpm it came out 7% shorter.

Code: 0E87..0EB0: LB A,0AAh ; MOV X1,#tbl\_69e6 ; VCAL 0 ; STB A,24Ah ; MULB with 24Bh ; CAL 532d ; ST A,24Ch (and half of it to 24Dh), which CAL 4e2f at 0FB9/0FD9/0FF9 turns into the coil-on timer values next to the spark angle. eCtune names the same table DwellRpm2Table (6A56h, read at 0DC4 of base273) and the battery one DwellBatteryTable. Placeholder input is right.

**`0x6C8A` Ignition Dwell Battery Voltage Factor**

Values: dwell multiplier byte; 8 real pairs (FF..3F), the remaining 10 pairs are padding repeating 00,D9. Breakpoints: battery voltage (0C3h). Carried from the table at 0x69F6 of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's. Shown as a factor, 40h = 1.00 (about 14 V).

Code: 3EDC..3EE2 VCAL 0 on 0C3h, stored in 24Bh; 0E8F..0E9A multiplies it by the rpm dwell curve tbl\_69e6 (24Ah) and stores the dwell word 24Ch. eCtune DwellBatteryTable follows DwellRpm2Table in the same order.

**`0x6C9E` Ignition Delay Compensation Advance vs RPM**

Values: ignition advance, byte / 4 deg, added after all limits: 0 up to 669 rpm, 02h at 986, 09h at 1972, 17h at 3979, 25h at 5986, 3Bh (14.75 deg) at 8976; close to a constant 0.25 ms. Breakpoints: engine speed, linear rpm code 0AAh (35.21 rpm per step), 7 points. Carried from the table at 0x6A1A of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 0E7F..0E85: LB A,0AAh ; MOV X1,#tbl\_6a1a ; VCAL 0 ; STB A,245h; 0F9E and 0FAB add 245h to the final advance to give 246h/247h, the angles passed to the timer set-up (CAL 4e2f). CROME lists 0x6A1A for rtP30 as 'Base Ignition Table ... added ALL THE TIME'; eCtune reads its counterpart (6A7Ah, DwellRpmTable) at 0DBA of base273. 'Delay compensation' is my reading of the linear-in-rpm values. Placeholder input is right.

**`0x6CAC` Part Load Ignition Retard vs Coolant Temperature**

Degrees of ignition taken out by coolant temperature at part load (0x45DE, kept in 256h). It applies only with option flag 227h.7 on, above low-cam rpm code 70h (78h to start), with the intake air byte under B5h, flag 21Ah.2 set and 21Ah.3, 21Dh.5 and 213h.1 clear; it comes in a degree at a time (0x0C62 to 0x0C6C, kept in 23Ah) and fades out between the two manifold pressures of Part Load Ignition Retard MAP Fade Points. CROME calls the matching P30 curve retard when the intake air is cold.

**`0x6CB8` Part Load Ignition Retard MAP Fade Points**

The Part Load Ignition Retard is whole at the lower manifold pressure and below, and gone at the upper one and above (0x0C5C, blend at 0x5821). Unlike the P30 type, the two bytes are next to each other.

**`0x6CBA` Cold Engine Ignition Advance (Light Load)**

Degrees of ignition advance added while the engine is not hot, by coolant temperature, at light load; blended with the High Load curve by manifold pressure (0x45C7). CROME calls the matching P30 curve advance 2.

**`0x6CC8` Cold Engine Ignition Advance (High Load)**

Degrees of ignition advance added while the engine is not hot (coolant byte 23h or more), by coolant temperature, at high load; blended with the Light Load curve by manifold pressure between the cold pair of Ignition Temperature Correction MAP Blend Points (0x45C4, 0x0C16 to 0x0C2F, kept in 242h). It is added only while flag 221h.3 is set. CROME calls the matching P30 curve advance 1.

**`0x6CD6` Ignition Temperature Correction MAP Blend Points**

The manifold pressures between which the Light Load and High Load curves of the hot retard and of the cold advance are blended: at the high point and above the High Load curve is used alone, at the low point and below the Light Load one (0x0C16 to 0x0C28 with the blend at 0x5821, which reads the two bytes of a row together). The first row is used while the engine is hot (221h.2 set), the second otherwise.

**`0x6CDA` Hot Engine Ignition Retard (Light Load)**

Degrees of ignition taken out while the engine is hot (coolant byte under 23h), by coolant temperature, at light load; blended with the High Load curve by manifold pressure (0x45BD, kept in 254h). CROME calls the matching P30 curve retard 2.

**`0x6CE6` Hot Engine Ignition Retard (High Load)**

Degrees of ignition taken out while the engine is hot (coolant byte under 23h, about 86 °C), by coolant temperature, at high load; blended with the Light Load curve by manifold pressure between the hot pair of Ignition Temperature Correction MAP Blend Points, then negated (0x45BA to 0x45D9, 0x0C16 to 0x0C2F, kept in 242h). All zero in the factory ROM. CROME calls the matching P30 curve retard 1.

**`0x6CF2` Hot Intake Air Ignition Retard**

Degrees of ignition taken out by intake air temperature (0x470B to 0x4713, kept in 23Ch). It applies only with flags 221h.0 and 221h.1 set (manifold pressure code 237h over a limit near 9Ch) and 213h.1 clear. CROME calls the matching P30 curve retard by intake air temperature.

**`0x6D1C` Minimum Ignition Advance (High Cam)**

The lowest ignition angle the engine computer will give after all corrections, for each row of the high-cam maps (read at 0x0F66 with row index 1C7h and fraction 1C4h, interpolated at 0x5A46, kept in 24Ch). -6.00 is the bottom of the scale, so it limits nothing.

**`0x6D30` Minimum Ignition Advance (High Cam, Torque Reduction)**

Used in place of Minimum Ignition Advance (High Cam) while flag 21Dh.4 is set (0x0F79 adds 14h to the table address). The same numbers in the factory ROM.

**`0x6D44` Minimum Ignition Advance (Low Cam)**

The lowest ignition angle the engine computer will give after all corrections, for each row of the low-cam maps (read at 0x0F71 with row index 1C6h and fraction 1C2h, kept in 24Ch). In the P30 type this table lies among the instructions.

**`0x6D58` Minimum Ignition Advance (Low Cam, Torque Reduction)**

Used in place of Minimum Ignition Advance (Low Cam) while flag 21Dh.4 is set (0x0F79). Its last byte, 0x6D6B, is also the address the start-up code adds a RAM address to (0x2817, 0x2939), which is why the listing puts a label there.

**`0x6D6C` Open-Loop Ignition Advance vs RPM**

Values: ignition advance, byte / 4 deg: 0 up to 1500 rpm, 04h at 2000, 0Ch (3 deg) from 2500. Breakpoints: engine speed, low-cam rpm code 236h, 6 points. Carried from the table at 0x6AC1 of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's.

Code: 0D08..0D31: when 21Dh.5 is set and rpm code is above 3Ah/40h (93h/97h when the barometric sample 0A4h &lt; DBh), MOV X1,#tbl\_6ac1 ; LB A,236h ; VCAL 0 ; STB A,23Eh, added unsigned at 0EF1. 21Dh.5 copies 11Dh.5, set at 1703/174F where the fuel routine leaves closed loop for the enrichment target (tables 744Ch/7514h); that reading of the flag is the inferred part. Placeholder input is right.

**`0x6D78` Open-Loop Ignition Advance vs RPM (Sustained Load)**

Values: ignition advance, byte / 4 deg; stock identical to 6AC1. Breakpoints: engine speed, low-cam rpm code 236h, 6 points. Carried from the table at 0x6ACD of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's.

Code: 0D28..0D31: same code as 6AC1; JBR 21Eh.3 keeps tbl\_6ac1, otherwise tbl\_6acd. 21Eh.3 copies 11Eh.3, set at 1673 once MAP has stayed above the lower open-loop threshold for the delay counted in 185h/187h (162D..1670), or always when option flag 116h.1 is clear.

**`0x6D84` Tip-In Ignition Retard Throttle Limit vs Engine Speed**

Values: throttle position, raw 8-bit sample 0BBh (5Ah to 40h); above it no new retard is started. Breakpoints: engine speed (low-cam rpm code). Carried from the table at 0x6AD9 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 5AC5: LB A,236h, VCAL 0, CMPB A,0BBh, carry to 231h.6. 0DD0: with 231h.6 set a new retard is not triggered (only the running value 237h continues); clear, a rising throttle (21Bh.1, 0BDh &gt;= 10h) starts it at 0DE3. 231h.6 also gates 5CC5. Manual gearbox only (0DA9), 5-120 km/h, coolant warm.

**`0x6D92` Tip-In Ignition Retard vs Engine Speed**

Its last byte, 0x6D9F, is also the hold count for gear index 0 of Tip-In Ignition Retard Hold Count by Gear. Values: 7 pairs (rpm code, retard byte): ignition retard before gear scaling, byte / 4 degrees (15h to 40h); result = value x gear factor 252h / 128. The 14th byte of the curve is 6D9Fh, shared with the first entry of the hold-count table. Breakpoints: engine speed (low-cam rpm code 238h).

Code: Same table as the P30 type's 6AE7h (hint confirmed). 0E7D..0E92: MOV X1,#6D92h ; LB A,238h ; CAL 5839 ; MOVB r0,252h (gear factor from 6DCFh, 47B6) ; MULB ; SLL ; high byte to 239h (0ED3). Manual only (0E2D), coolant warm, 5..120 km/h, rpm code 40h..C0h. Placeholder length 13 is one short: the pair lookup reads 14 bytes.

**`0x6DA5` Tip-In Ignition Retard Throttle Factor**

Values: 6 pairs (throttle byte, factor byte): factor / 128 scales the tip-in retard 239h. Stock 80h (1.0) from A0h up, 60h at 67h, 40h at 4Dh, 0 from 40h down. Breakpoints: throttle position (0D1h).

Code: 0F8A..0FA0: when 220h.1 is set (retard running, 0ED5), LB A,0D1h ; MOV X1,#6DA5h ; CAL 5839 ; MOVB r0,239h ; MULB ; SLL ; high byte into r6 (er3), the start of the retard sum that 0FA3..0FAF add to. The P30 type keeps this curve in its code area (5B34h). Placeholder gives no input; it is throttle position.

**`0x6DB1` High Vacuum Ignition Retard vs RPM**

Values: ignition retard, byte / 4 deg: 0 up to 2500 rpm, 0Dh at 2750..2906, 11h (4.25 deg) at 3000..3406, 0 from 3719 rpm. Breakpoints: engine speed, low-cam rpm code 236h, 9 points. Carried from the table at 0x6AF5 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's.

Code: 0D7B..0D9A: when manifold vacuum 0A6h (barometric minus MAP) is at or above 49h/51h (222h.3), coolant 0C1h &lt; 2Eh and 21Dh.5 clear: LB A,236h ; MOV X1,#tbl\_6af5 ; VCAL 0 ; STB A,23Dh, a retard term summed at 0EE9. Why Honda retards in this band at light load is not shown. Placeholder input is right.

**`0x6DF0` Knock Control Failsafe Retard (High Cam)**

Degrees of ignition taken out for each row of the high-cam maps when knock control falls back on a fixed retard (0x0D22 to 0x0D38, kept in 246h): only with knock control switched on (flag 227h.6) and the knock input faulty (0EAh low nibble 0Fh, or 214h.7 set).

**`0x6E04` Knock Control Failsafe Retard (Low Cam)**

Degrees of ignition taken out for each row of the low-cam maps when knock control falls back on a fixed retard (0x0D32). Its last 6 bytes lie past the label the listing puts at 0x6E12.

**`0x7CB8` A/T Throttle Ignition Advance Enable**

Ticked: with the automatic gearbox, the advance of A/T Throttle Ignition Advance vs Throttle Position can be added (0x7C14 to 0x7C8A). Its other conditions (engine speed and throttle above FEh, coolant byte under 01h) can hardly be met with the factory numbers in the code. Off in the factory ROM. Among the instructions (0x7CB8) in the ROM with number 304.

**`0x7CB9` A/T Throttle Ignition Advance vs Throttle Position**

Ignition advance by throttle position added to the ignition sum (0x7C83 to 0x7C8A, kept in 2FFh, added at 0x7C94) while A/T Throttle Ignition Advance Enable is on and its conditions hold. All zero in the factory ROM. Among the instructions (0x7CB9) in the ROM with number 304.


## Idle

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x6829` | Idle Valve Base Opening vs Coolant Temp (Manual) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6844` | Idle Valve Base Opening vs Coolant Temp (Automatic) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x685F` | Idle Valve Opening While Cranking vs Coolant (Manual) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x687A` | Idle Valve Opening While Cranking vs Coolant (Automatic) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6895` | After-Start Idle Valve Base Opening vs Coolant (Manual) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | Medium, carried from the P30 type |
| `0x68B0` | After-Start Idle Valve Base Opening vs Coolant (Automatic) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | Medium, carried from the P30 type |
| `0x68CB` | Idle Speed vs Coolant Temperature | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x68E0` | Idle Speed vs Coolant Temperature (After Start) | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x6911` | Off-Idle Engine Speed vs Coolant, Lower (After Start) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | Medium, carried from the P30 type |
| `0x691F` | Off-Idle Engine Speed vs Coolant, Upper (After Start) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | Medium, carried from the P30 type |
| `0x692D` | Idle Feedback Small Error Limit vs Target (Below Target) | grid, 7 x 2 words | per column: Idle target (RPM): RPM; Error limit (period counts): as stored | High |
| `0x6949` | Idle Feedback Small Error Limit vs Target (Above Target) | grid, 7 x 2 words | per column: Idle target (RPM): RPM; Error limit (period counts): as stored | High |
| `0x6965` | Idle Feedback High Speed Error Threshold vs Idle Target | grid, 7 x 2 words | per column: Idle target (RPM): RPM; Error threshold (period counts): as stored | High |
| `0x6981` | Idle Feedback Gains (Small RPM Error) | grid, 1 x 3 words | valve counts per period count (shown = stored / 65536) | High, carried from the P30 type |
| `0x6987` | Idle Feedback Gains (Large RPM Error) | grid, 1 x 3 words | valve counts per period count (shown = stored / 65536) | High, carried from the P30 type |
| `0x698D` | Idle Feedback Gains (After Start, RPM Above Target) | grid, 1 x 3 words | valve counts per period count (shown = stored / 65536) | Medium, carried from the P30 type |
| `0x6993` | Idle Feedback Gains (Vehicle Moving or RPM High) | grid, 1 x 3 words | valve counts per period count (shown = stored / 65536) | Medium, carried from the P30 type |
| `0x6999` | Idle Feedback Gains (Default) | grid, 1 x 3 words | valve counts per period count (shown = stored / 65536) | Medium, carried from the P30 type |
| `0x699F` | Idle Feedback Gains (After Brake Release) | grid, 1 x 3 words | valve counts per period count (shown = stored / 65536) | Medium, carried from the P30 type |
| `0x69A5` | Idle Valve Open-Loop Air Addition vs Intake Air Temp | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | Medium |
| `0x69B7` | Idle Valve Open-Loop Air Addition vs Intake Temp (A/C On) | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | Medium |
| `0x69C9` | Idle Learning Vacuum Threshold Offset vs Barometer | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) | kPa (shown = stored x 0.36105) | Medium, carried from the P30 type |
| `0x69CD` | Idle Speed Drop Catch Speed vs Coolant Temperature | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | High, carried from the P30 type |
| `0x69DB` | Idle Speed Drop Catch Minimum Drop Rate vs Coolant Temp | curve, 7 points of breakpoint byte + word (breakpoints: temperature byte, °C) | as stored (period counts over 3 samples) | High, carried from the P30 type |
| `0x69F0` | Idle Speed Drop Catch Window vs Coolant Temperature | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | ms (shown = stored x 10.24) | Medium |
| `0x69FE` | Idle Speed Drop Catch Gain vs Coolant Temperature | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | as stored (valve counts per period count) | High |
| `0x6A0C` | Idle Speed Drop Catch Gain vs Coolant Temp (A/C On) | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | as stored | High |
| `0x6A1A` | Alternator Load Speed Factor (ELD, Idle Target Low) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | (shown = stored / 128) | High, carried from the P30 type |
| `0x6A26` | Alternator Load Speed Factor (ELD, Idle Target Mid) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | (shown = stored / 128) | High, carried from the P30 type |
| `0x6A32` | Alternator Load Speed Factor (ELD, Idle Target High) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | (shown = stored / 128) | High, carried from the P30 type |
| `0x6A3E` | Alternator Load Speed Factor (No ELD, Idle Target Low) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | (shown = stored / 128) | High, carried from the P30 type |
| `0x6A4A` | Alternator Load Speed Factor (No ELD, Idle Target High) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | (shown = stored / 128) | High, carried from the P30 type |
| `0x6A56` | Idle Valve Alternator Load Addition (ELD, Target Low) | curve, 6 points of breakpoint byte + word (breakpoints: as stored) | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6A68` | Idle Valve Alternator Load Addition (ELD, Target Mid) | curve, 6 points of breakpoint byte + word (breakpoints: as stored) | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6A7A` | Idle Valve Alternator Load Addition (ELD, Target High) | curve, 6 points of breakpoint byte + word (breakpoints: as stored) | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6A8C` | Idle Valve Alternator Load Addition (No ELD, Target Low) | curve, 6 points of breakpoint byte + word (breakpoints: as stored) | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6A9E` | Idle Valve Alternator Load Addition (No ELD, Target High) | curve, 6 points of breakpoint byte + word (breakpoints: as stored) | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6AB0` | Idle Valve Alternator Load Addition Coolant Factor | curve, 5 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | (shown = stored / 128) | High |
| `0x6ABA` | Idle Valve A/C Addition vs Intake Air Temp (Automatic) | curve, 5 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | High |
| `0x6AC9` | Idle Valve A/C Addition vs Intake Air Temp (Manual) | curve, 5 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | High |
| `0x6AD8` | Idle Valve A/C Addition Speed Factor | curve, 5 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | (shown = stored / 128) | High |
| `0x6B11` | Dashpot Step vs Throttle Closing Rate (Automatic) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | % (shown = stored / 163.83) | Medium, carried from the P30 type |
| `0x6B17` | Dashpot Step vs Throttle Closing Rate (Manual) | curve, 2 points of breakpoint byte + word (breakpoints: as stored) | % (shown = stored / 163.83) | Medium, carried from the P30 type |
| `0x6B1D` | Dashpot Maximum Opening vs Engine Speed | curve, 5 points of breakpoint byte + word (breakpoints: low-cam rpm code, RPM) | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6B2C` | Dashpot Minimum Opening vs Engine Speed (Manual) | curve, 5 points of breakpoint byte + word (breakpoints: low-cam rpm code, RPM) | % (shown = stored / 163.83) | High |
| `0x6B3B` | Dashpot Minimum Opening vs Engine Speed (Manual, A/C On) | curve, 5 points of breakpoint byte + word (breakpoints: low-cam rpm code, RPM) | % (shown = stored / 163.83) | High |
| `0x6B4A` | Idle Valve Opening on Deceleration vs Speed (High Cam) | curve, 8 points of breakpoint byte + word (breakpoints: linear rpm code, RPM) | % (shown = stored / 163.83) | Medium |
| `0x6B62` | Idle Valve Opening on Deceleration vs Speed (Low Cam) | curve, 8 points of breakpoint byte + word (breakpoints: low-cam rpm code, RPM) | % (shown = stored / 163.83) | Medium, carried from the P30 type |
| `0x6B7A` | Idle Valve After-Start Air vs Coolant Temperature | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6B8C` | Idle Valve After-Start Air Decay Step (Fast) | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % per firing (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6B9E` | Idle Valve After-Start Air Decay Step (Slow) | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % per firing (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6BB0` | Idle Valve Air Addition vs Intake Air Temperature | curve, 6 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | Medium |
| `0x6BC2` | Idle Valve Barometric Correction Factor | curve, 2 points of breakpoint byte + byte (breakpoints: barometric pressure (MAP code scale), kPa) | (shown = stored / 128) | High, carried from the P30 type |
| `0x6BC6` | Idle Valve Altitude Air Reference vs Coolant (Manual) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | Medium, carried from the P30 type |
| `0x6BE1` | Idle Valve Altitude Air Reference vs Coolant (Automatic) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | Medium, carried from the P30 type |
| `0x6BFC` | Idle Valve Target Current vs Valve Command | grid, 8 x 2 words | per column: Valve command (%): %; Target current (counts): as stored | High, carried from the P30 type |
| `0x6C1C` | Idle Valve Current Sense Scale vs PWM On-Time | grid, 8 x 2 words | per column: On-time (counts): as stored; Factor: stored/32768 | High, carried from the P30 type |
| `0x6CFC` | Idle Ignition Correction vs Speed Error (Below Target) | grid, 4 x 2 words | per column: Speed error (period counts): as stored; Correction (degrees): ° | High, carried from the P30 type |
| `0x6D0C` | Idle Ignition Correction vs Speed Error (Above Target) | grid, 4 x 2 words | per column: Speed error (period counts): as stored; Correction (degrees): ° | High, carried from the P30 type |
| `0x794D` | Dashpot Step Gear Factor (Manual) | grid, 1 x 6 bytes | (shown = stored / 128) | Hand-named, read from the code |
| `0x7E11` | Idle Valve Base Opening Addition vs Coolant | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | Hand-named, read from the code |

**`0x6829` Idle Valve Base Opening vs Coolant Temp (Manual)**

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature. Carried from the table at 0x6643 of the P30 type, whose code this was read from (the tables were paired by code 4, order, bytes 100%); the RAM addresses named are that ROM's.

Code: 2B30 selects it when 216h.3 is clear (manual); same use as 665Eh: VCAL 1 with 0C1h at 2B38 stores 276h.

**`0x6844` Idle Valve Base Opening vs Coolant Temp (Automatic)**

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature. Carried from the table at 0x665E of the P30 type, whose code this was read from (the tables were paired by code 5, order); the RAM addresses named are that ROM's.

Code: 2B27 keeps it when 216h.3 (automatic) is set; VCAL 1 with 0C1h at 2B38 stores 276h, the base term of the valve command once the after-start phase is over (21Ah.0 set: 2EE7, 2FC2, 2E8D).

**`0x685F` Idle Valve Opening While Cranking vs Coolant (Manual)**

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature. Carried from the table at 0x6679 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's.

Code: 2E62 selects it when 216h.3 is clear (manual); same use as 6694h (27Ah at 2E68).

**`0x687A` Idle Valve Opening While Cranking vs Coolant (Automatic)**

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature. Carried from the table at 0x6694 of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's.

Code: 2E56: while 217h.5 (cranking or stalled) is set; 2E5C when 216h.3 is set, VCAL 1 with 0C1h at 2E67 into 27Ah, plus 700h/500h from CAL 516b, stored as the command 25Eh (2EC1). 27Ah also seeds the feedback term after the start (2FAA).

**`0x6895` After-Start Idle Valve Base Opening vs Coolant (Manual)**

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature. Carried from the table at 0x66AF of the P30 type, whose code this was read from (the tables were paired by code 4, order, bytes 100%); the RAM addresses named are that ROM's.

Code: 2B33 selects it when 216h.3 is clear (manual); same use as 66CAh: VCAL 1 with 0C1h at 2B3F stores 278h, the base term while 21Ah.0 is clear.

**`0x68B0` After-Start Idle Valve Base Opening vs Coolant (Automatic)**

Values: triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature. Carried from the table at 0x66CA of the P30 type, whose code this was read from (the tables were paired by code 4, order); the RAM addresses named are that ROM's.

Code: 2B2A/2B3F: VCAL 1 with 0C1h stores 278h, the base term instead of 276h while 21Ah.0 is clear (2EDB, 2FBD). 21Ah.0 is cleared while cranking (2AFF) and set at 2B23 by road speed, 2000 rpm, an automatic out of park/neutral, a fault, or a warm engine once counter 0E9h is full; calling that phase 'after start' is my reading. Automatic by 216h.3.

**`0x68CB` Idle Speed vs Coolant Temperature**

The idle speed the engine computer aims for at each coolant temperature in normal running (0x2FD1 to 0x2FD7, 0x3076). From the code, it is used only while the engine is cold; warm, the target is one of the numbers inside the instructions from 0x2FDA (the first is 090Bh, 810 rpm), as in the P30 type.

**`0x68E0` Idle Speed vs Coolant Temperature (After Start)**

The idle speed the engine computer aims for at each coolant temperature in the phase after starting, before flag 21Ah.0 is set (0x309D to 0x30A9, the flag set at 0x2F94 to 0x2FCE); road speed is one of the things that sets it. CROME calls this table idle speed while moving, which the code does not bear out.

**`0x6911` Off-Idle Engine Speed vs Coolant, Lower (After Start)**

Values: engine speed, low-cam rpm code (92h cold to 4Dh hot, about 2560 to 1200 rpm); threshold used while flag 21Ah.2 is set. Breakpoints: coolant temperature. Carried from the table at 0x672B of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 59C5: X2 = table when 21Ah.0 is clear (cleared while cranking at 2AF5-2B00, set again at 2B23); 2BDE LB A,0C1h, VCAL 0 -&gt; low byte of 292h. 08F9-0903: 21Ah.2 = rpm code 236h above 292h low byte (set) or high byte (clear); the wiki describes 21Ah.2 as ECT v RPM, 1 = RPM above threshold. Also 1B4F, 30DB. tbl\_670f is the same pair for 21Ah.0 set.

**`0x691F` Off-Idle Engine Speed vs Coolant, Upper (After Start)**

Values: engine speed, low-cam rpm code (9Ah cold to 5Ah hot, about 2810 to 1400 rpm); threshold used while flag 21Ah.2 is clear. Breakpoints: coolant temperature. Carried from the table at 0x6739 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 2BE4: X1 = X2 + 0Eh (second half of tbl\_672b), LB A,0C1h, VCAL 0 -&gt; high byte of 292h (2BEB-2BEE); 08FC: taken as the threshold when 21Ah.2 is clear, so it is the upper point of the hysteresis whose lower point is 672B. Selected with 672B when 21Ah.0 is clear (59BC).

**`0x692D` Idle Feedback Small Error Limit vs Target (Below Target)**

Seven points of two words (read at 0x34C9 with the word-pair lookup at 0x58D3): the idle target as a crank period (rpm = 1875000 / word), falling from FFFFh, and the limit at that target. Values: crank period error word (same units as the speed error 0CAh): at or below it the small-error gains 6981h are used, above it the large-error gains 6987h. Stock 4Bh at 620 rpm and below, 33h at 750, 22h at 810, 1Ch at 1000, 0Ah at 1500 and above. Breakpoints: idle target crank period, word 25Ch (rpm = 1875000 / value); 7 points of (word x, word y). Values shown as stored.

Code: 34BB..34D1: MOV DP,#6987h ; MOV X1,#692Dh (6949h when 21Ah.4 is set) ; L A,25Ch ; CAL 58D3 (word-pair lookup) ; CMP A,0CAh ; JLT ; MOV DP,#6981h. The P30 type does the same with a curve in its code area (5D4Ch). 21Ah.4 clear = engine speed below target (as for 6CFCh/6D0Ch at 0BE6). Placeholder shape is wrong: it is a curve.

**`0x6949` Idle Feedback Small Error Limit vs Target (Above Target)**

Values: crank period error word (units of 0CAh): limit between the small-error gains 6981h and the large-error gains 6987h. Stock 48h, 48h, 32h, 2Bh, 1Ch, 0Dh, 0Dh. Breakpoints: idle target crank period, word 25Ch (rpm = 1875000 / value); 7 points of (word x, word y). Values shown as stored.

Code: 34C1..34C4: JBR 21Ah.4 ; MOV X1,#6949h selects it when the engine speed is above target; same use as 692Dh (CAL 58D3 at 34C9, CMP A,0CAh at 34CC). P30 type: code-area curve 5D68h.

**`0x6965` Idle Feedback High Speed Error Threshold vs Idle Target**

Values: crank period error word (units of 0CAh): with the speed above target by more than this and countdown 29Ah running, the gain set 6993h (Vehicle Moving or RPM High) is used. Stock 01EDh at 620 rpm and below, 0159h at 750, 012Bh at 810, C9h at 1000, 48h at 1700 and above. Breakpoints: idle target crank period, word 25Ch (rpm = 1875000 / value); 7 points of (word x, word y). Values shown as stored.

Code: 34D4..34EB: MOV X1,#6965h ; L A,25Ch ; CAL 58D3 ; JBR 21Ah.4 ; CMP A,0CAh ; JGE ; LB A,29Ah ; JEQ ; SUBB A,#1 ; MOV DP,#6993h with 29Ah counted down. P30 type: code-area curve 5D8Fh (2F74..2F82 there).

**`0x6981` Idle Feedback Gains (Small RPM Error)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Carried from the table at 0x6747 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Shown as word / 65536: valve command counts per count of crank period error (or change, for the derivative).

Code: Selected at 2F6E when period error 0B2h is within the 5D4C/5D68 threshold (5D41..2F6C), the steady idle case; consumed by 2FED..300D into integrator 284h and command 25Ch.

**`0x6987` Idle Feedback Gains (Large RPM Error)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Carried from the table at 0x674D of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: Selected at 2F5D and kept by 2F6C when period error 0B2h exceeds the threshold curve 5D4C/5D68 looked up from target period 258h (5D41); consumed by 2FED..300D into integrator 284h and command 25Ch.

**`0x698D` Idle Feedback Gains (After Start, RPM Above Target)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Carried from the table at 0x6753 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: Selected at 2F4F when the car is stationary (21Ah.3 clear), 21Ah.0 clear, run timer 0E9h &lt; 14h and crank period below target 258h (21Ah.5); consumed by 2FED..300D like the other gain sets.

**`0x6993` Idle Feedback Gains (Vehicle Moving or RPM High)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Carried from the table at 0x6759 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: Selected at 2F83 when 21Ah.3 is set (road speed above 5 km/h, 2AAB/5E0E), when the throttle is open with rpm above target (2F3B), or when rpm is above target by more than curve 5D8F with countdown 296h running (2F74..2F82); consumed by 2FED..300D.

**`0x6999` Idle Feedback Gains (Default)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Carried from the table at 0x675F of the P30 type, whose code this was read from (the tables were paired by code 5, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: DP is preset to it at 2F29 and kept when the throttle is open with rpm below target (5D33, 218h.2 set, 21Ah.5 clear) or just after start with rpm below target (2F4C); 2FED..300D multiply the words by 0B0h/0B2h and 3012..3040 add them to the idle integrator 284h, which ends in valve command 25Ch.

**`0x699F` Idle Feedback Gains (After Brake Release)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 3 words, low byte first: derivative gain (x crank-period change 0B0h), proportional gain (x crank-period error 0B2h), integral gain (x 0B2h, summed into 284h:288h); each word / 65536 valve-command counts per period count. Carried from the table at 0x6765 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: Selected at 2F58 while timer 2D6h is non-zero; 2D6h is loaded with 8 at 295F when input 211h.4 (brake switch per the wiki) drops; consumed by 2FED..300D.

**`0x69A5` Idle Valve Open-Loop Air Addition vs Intake Air Temp**

Values: 6 triplets (temperature byte, little-endian word): idle valve opening word added to the base opening 264h (same units as the valve command). Stock 0180h cold to 0200h hot. Breakpoints: intake air temperature (0D8h).

Code: 3554..3577: on the path that presets the feedback integrator 288h (228h.5 set, 21Ah.3 clear, 21Ah.0 set), when timer 2E7h is zero: 2E7h = 14h ; MOV X1,#69A5h ; LB A,0D8h ; VCAL 0 ; L A,X2 (264h) ; VCAL 5 adds; 3578..3582 add the learned value [30Ch] and the alternator term 268h and store 288h/28Ah. Used when 21Bh.0 is clear (A/C clutch off, P0.0 at 4C4E). What 228h.5 and 21Ah.0 stand for was not traced, so the open-loop label is a reading. Placeholder input is right.

**`0x69B7` Idle Valve Open-Loop Air Addition vs Intake Temp (A/C On)**

Values: 6 triplets (temperature byte, little-endian word): idle valve opening word added to the base opening 264h. Stock 0180h cold, 0200h at 3Ch, 0300h at 2Eh, 0600h at 28h, 0900h hot. Breakpoints: intake air temperature (0D8h).

Code: 3569..356E: JBR 21Bh.0 ; LB A,#32h ; MOV X1,#69B7h: taken with timer value 32h instead of 14h when 21Bh.0 is set (A/C clutch on, set at 4C33 where P0.0 is driven); same use as 69A5h.

**`0x69C9` Idle Learning Vacuum Threshold Offset vs Barometer**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: counts subtracted from the manifold-vacuum (0A6h) threshold A8h (automatic) or B8h (manual). Breakpoints: barometric sample 0A4h (2 points, clamped). Carried from the table at 0x676B of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Shown in kPa: the manifold vacuum 0A6h is a difference of two readings on the MAP code's scale.

Code: 5A11 loads 0A4h, VCAL 2 at 308F leaves the result in r6, 3090..309F subtract it from A8h/B8h and compare with 0A6h to pick the step (40h or 10h) with which 4F51 at 30BC moves the learned idle valve position 30Ch; the purpose of the vacuum test is inferred.

**`0x69CD` Idle Speed Drop Catch Speed vs Coolant Temperature**

Values: pairs (temperature byte, low-cam rpm code): speed the engine must fall through. Breakpoints: coolant temperature. Carried from the table at 0x676F of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 2DDA/2DDF: VCAL 0 with 0C1h, compared with 236h at 2DE0 into 22Bh.6 (previous state in 22Bh.7); the catch at 2DF0 starts when the speed drops below it with 21Ah.0 set. Stock bytes equal 670Fh.

**`0x69DB` Idle Speed Drop Catch Minimum Drop Rate vs Coolant Temp**

Values: triplets (temperature byte, little-endian word): crank period increase over 3 samples (0B0h) that triggers the catch. Breakpoints: coolant temperature. Carried from the table at 0x677D of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 2DF0/2DF5: VCAL 1 with 0C1h, compared with 0B0h at 2DF6 (only while speed is falling, 21Bh.7 clear); a faster drop goes to 2E0A, which opens the valve.

**`0x69F0` Idle Speed Drop Catch Window vs Coolant Temperature**

Values: 7 pairs (temperature byte, timer byte): reload of countdown 2C2h, timer ticks; stock FFh throughout. Breakpoints: coolant temperature (0D9h). Values shown as stored. Shown in milliseconds: the value reloads countdown 2C2h, which the 10.24 ms timer task counts down.

Code: Same table as the P30 type's 6792h, which the hint gave to 69FEh. 4584..458C: MOV X1,#69F0h ; LB A,0D9h ; CAL 5839 ; STB A,298h, next to the catch speed 69CDh (458E); 333F copies 298h to 2C2h whenever the catch is not active. Tick length not traced. Placeholder shape is wrong: it is a curve.

**`0x69FE` Idle Speed Drop Catch Gain vs Coolant Temperature**

Values: 7 pairs (temperature byte, gain byte): valve opening per count of crank period increase 0C8h, result limited to 2000h. Stock 0Ah cold to 02h hot. Breakpoints: coolant temperature (0D9h). Values shown as stored.

Code: Same table as the P30 type's 67A0h (the hint said 6792h; the code says otherwise). 3315 MOV X2,#69FEh, kept when 21Bh.0 is clear (A/C clutch off); 334E..335C: MOV X1,X2 ; LB A,0D9h ; CAL 5839 ; r0 x 0C8h (MUL), clamped to 2000h, after the drop-rate test against 69DBh at 3334..333D.

**`0x6A0C` Idle Speed Drop Catch Gain vs Coolant Temp (A/C On)**

Values: 7 pairs (temperature byte, gain byte): valve opening per count of crank period increase 0C8h, result limited to 2000h. Stock bytes equal 69FEh. Breakpoints: coolant temperature (0D9h). Values shown as stored.

Code: 3318..331B: JBR 21Bh.0 ; MOV X2,#6A0Ch replaces 69FEh while the A/C clutch is on (21Bh.0, set at 4C33); the catch speed [37Bh] is then also held at 53h or more (331E..3322). Same use as 69FEh at 334E. The hint (catch gain, 67A0h of the P30 type) names the right job; the P30 type has no A/C variant.

**`0x6A1A` Alternator Load Speed Factor (ELD, Idle Target Low)**

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code). Carried from the table at 0x67AE of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's.

Code: 2C09: chosen when 258h is A08h or more (target 730 rpm or less) and 217h.6 is set; same use as 67C6h (2C25, 2C29).

**`0x6A26` Alternator Load Speed Factor (ELD, Idle Target Mid)**

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code). Carried from the table at 0x67BA of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's.

Code: 2BFE: chosen when 258h is 964h..A07h (target 731..780 rpm) and 217h.6 is set; same use as 67C6h (2C25, 2C29). The placeholder input (coolant temperature) is wrong.

**`0x6A32` Alternator Load Speed Factor (ELD, Idle Target High)**

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code). Carried from the table at 0x67C6 of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's.

Code: 2BF3: chosen when the idle target period 258h is below 964h (target above 780 rpm) and 217h.6 (ELD in use, option 6015h; see 3CE5) is set; VCAL 0 with 236h at 2C25, MULB by 0C5h at 2C29, the product indexes 680Eh. The placeholder input (coolant temperature) is wrong.

**`0x6A3E` Alternator Load Speed Factor (No ELD, Idle Target Low)**

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code). Carried from the table at 0x67D2 of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's.

Code: 2C1D: used when 217h.6 is clear and 258h is 964h or more (target 780 rpm or less); same use as 67C6h. Stock bytes equal 67BAh.

**`0x6A4A` Alternator Load Speed Factor (No ELD, Idle Target High)**

Values: pairs (rpm code, factor byte); factor / 128 multiplies the alternator FR signal 0C5h. Breakpoints: engine speed (low-cam rpm code). Carried from the table at 0x67DE of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's.

Code: 2C12: replaces the ELD set when 217h.6 is clear (2C0F) and 258h is below 964h; same use as 67C6h (2C25, 2C29). Stock bytes equal 67C6h.

**`0x6A56` Idle Valve Alternator Load Addition (ELD, Target Low)**

Values: triplets (load byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: alternator load = FR signal x speed factor / 128. Carried from the table at 0x67EA of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's.

Code: 2C0C/2C36: VCAL 1 on the product from 67AEh, then as 680Eh (5E23, 2C3A, 268h).

**`0x6A68` Idle Valve Alternator Load Addition (ELD, Target Mid)**

Values: triplets (load byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: alternator load = FR signal x speed factor / 128. Carried from the table at 0x67FC of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's.

Code: 2C01/2C36: VCAL 1 on the product from 67BAh, then as 680Eh (5E23, 2C3A, 268h).

**`0x6A7A` Idle Valve Alternator Load Addition (ELD, Target High)**

Values: triplets (load byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: alternator load = FR signal x speed factor / 128. Carried from the table at 0x680E of the P30 type, whose code this was read from (the tables were paired by code 10, order); the RAM addresses named are that ROM's.

Code: 2BF6/2C36: VCAL 1 on the product from 67C6h; the result is scaled by the coolant curve 5E3Eh (5E23), halved when P0.2 is set (2C3A) and slewed into 268h, which is added to the valve command (315A). Paired with 67C6h. The placeholder input (coolant temperature) is wrong.

**`0x6A8C` Idle Valve Alternator Load Addition (No ELD, Target Low)**

Values: triplets (load byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: alternator load = FR signal x speed factor / 128. Carried from the table at 0x6820 of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's.

Code: 2C20/2C36: VCAL 1 on the product from 67D2h, then as 680Eh. The placeholder input (engine speed) is wrong.

**`0x6A9E` Idle Valve Alternator Load Addition (No ELD, Target High)**

Values: triplets (load byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: alternator load = FR signal x speed factor / 128. Carried from the table at 0x6832 of the P30 type, whose code this was read from (the tables were paired by code 10, order); the RAM addresses named are that ROM's.

Code: 2C15/2C36: VCAL 1 on the product from 67DEh, then as 680Eh. The placeholder input (engine speed) is wrong: the breakpoints are the FR signal times the speed factor.

**`0x6AB0` Idle Valve Alternator Load Addition Coolant Factor**

Values: 5 pairs (temperature byte, factor byte): factor / 128 multiplies the alternator load addition. Stock FFh (2.0) cold, C0h at A1h, 8Fh at 2Eh, 80h (1.0) from 28h. Breakpoints: coolant temperature (0D9h).

Code: 459D..45A5: MOV X1,#6AB0h ; LB A,0D9h ; CAL 5839 ; STB A,[37Ah]. 3109..3117: after the triplet lookup of the alternator load addition (6A56h..6A9Eh via X2, VCAL 0), MOVB r1,[37Ah] ; MUL ; doubled high word = addition x factor / 128, which goes on to 268h. Placeholder input is right. No such table in the P30 type's data area.

**`0x6ABA` Idle Valve A/C Addition vs Intake Air Temp (Automatic)**

Values: 5 triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command), before the speed factor 6AD8h. Stock 0700h cold to 1180h hot. Breakpoints: intake air temperature (0D8h).

Code: Same table as the P30 type's 6844h (hint confirmed). 7D39: only while 226h.4 is set (A/C on, set at 4C28); 7DCC/31D5: used for an automatic (216h.3) with the park/neutral input 211h.5 clear; LB A,0D8h ; VCAL 0 at 31DB..31DD, times 6AD8h at 31ED, plus the switch-on step [37Eh], stored in 282h (3224).

**`0x6AC9` Idle Valve A/C Addition vs Intake Air Temp (Manual)**

Values: 5 triplets (temperature byte, little-endian word): idle valve opening word, before the speed factor 6AD8h. Stock bytes equal 6ABAh. Breakpoints: intake air temperature (0D8h).

Code: Same table as the P30 type's 6853h (hint confirmed). 7D3C MOV X1,#6AC9h is kept when 216h.3 is clear (manual, 7DCC -&gt; 31DB) and, in this firmware, also for an automatic in park/neutral (211h.5 set, 31D5); same use as 6ABAh. Placeholder gives no input; it is intake air temperature.

**`0x6AD8` Idle Valve A/C Addition Speed Factor**

Values: 5 pairs (rpm code, factor byte); factor / 128 multiplies the A/C addition. Stock FFh above 80h (2000 rpm), C0h at 66h, 80h from 53h down. Breakpoints: engine speed (low-cam rpm code 238h).

Code: Same table as the P30 type's 6862h (hint confirmed). 31E0..31ED: MOV X1,#6AD8h ; LB A,238h ; CAL 5839 ; multiplied by twice the value from 6ABAh/6AC9h (SLL at 31DE, MUL at 31ED); the high word plus [37Eh] goes into 282h (3224), the A/C term of the valve command.

**`0x6B11` Dashpot Step vs Throttle Closing Rate (Automatic)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 2 triplets (rate byte, little-endian word), input clamped to 08h..40h: step added to the dashpot term, idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: throttle movement per sample, 0BDh. Carried from the table at 0x689B of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 2D88 when 216h.3 is set; VCAL 3 with 0BDh at 2D93 gives er3, which 2DA5 adds to 262h every 3 ticks (2E1h) while the car moves (21Ah.3) and the throttle is not opening (21Bh.1 clear), and 2DAA subtracts while it opens.

**`0x6B17` Dashpot Step vs Throttle Closing Rate (Manual)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 2 triplets (rate byte, little-endian word), input clamped to 08h..40h: step added to the dashpot term, idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: throttle movement per sample, 0BDh. Carried from the table at 0x68A1 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 2D8E when 216h.3 is clear (manual); same use as 689Bh (VCAL 3 at 2D93, 262h at 2DA5/2DAA).

**`0x6B1D` Dashpot Maximum Opening vs Engine Speed**

Values: triplets (rpm code, little-endian word): upper limit of the dashpot term, idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: engine speed (low-cam rpm code). Carried from the table at 0x68A7 of the P30 type, whose code this was read from (the tables were paired by order, bytes 93%); the RAM addresses named are that ROM's.

Code: 2D81/2D86: VCAL 1 with 236h into DP; 2DA6/2DC9 and 5D29 clamp the dashpot term 262h to it. 262h is added to the valve command at 3049 when idle feedback is off (228h.5 clear).

**`0x6B2C` Dashpot Minimum Opening vs Engine Speed (Manual)**

Values: 5 triplets (rpm code, little-endian word): lowest value of the dashpot opening word 26Ch while the throttle is open. Stock 0A00h above C0h, 0800h at 80h, 0500h from 60h down. Breakpoints: engine speed (low-cam rpm code 238h).

Code: 32E9..3303: manual only (216h.3 clear), with 21Ah.2 (high engine speed flag) and 218h.2 set: MOV X1,#6B2Ch ; LB A,238h ; VCAL 0 ; the dashpot value is raised to the curve (CMP A,er3 ; L A,er3), then capped by the maximum from 6B1Dh (3304) and stored in 26Ch (3309). Used with the A/C switch 211h.2 off. Not in the P30 type's data area. Placeholder input is right.

**`0x6B3B` Dashpot Minimum Opening vs Engine Speed (Manual, A/C On)**

Values: 5 triplets (rpm code, little-endian word): lowest value of the dashpot opening word 26Ch. Stock 0B00h above C0h, 0900h at 80h, 0600h from 60h down. Breakpoints: engine speed (low-cam rpm code 238h).

Code: 32F6..32F9: JBR 211h.2 ; MOV X1,#6B3Bh replaces 6B2Ch when the A/C switch input 211h.2 is on; same use (VCAL 0 at 32FE, 26Ch at 3309).

**`0x6B4A` Idle Valve Opening on Deceleration vs Speed (High Cam)**

Values: 8 triplets (rpm code, little-endian word): idle valve opening word (same units as the valve command, limited to 3FFFh), 0 = no deceleration opening. Stock 3FFFh from 55h up, 0A00h at 39h, 0 from 2Dh down. Breakpoints: engine speed (linear rpm code 0C2h, 35.21 rpm per step).

Code: Same table as the P30 type's 68B6h (hint confirmed). 33BD..33E4: with 21Ah.1 set, 26Eh zero, 21Ch.4 set, coolant below 2Eh, road speed 5 km/h or more and 22Ah.2 set; MOV X1,#6B4Ah ; LB A,0C2h, kept when 21Fh.1 (high cam) is set, else 6B62h with 238h; VCAL 0 into 272h, 228h.6 set, added to the learned value [30Ch] as 262h (33EF). What sets 21Ch.4 was not traced. Placeholder shape is wrong: it is a curve.

**`0x6B62` Idle Valve Opening on Deceleration vs Speed (Low Cam)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 8 triplets (rpm code, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh), 0 = no deceleration opening. Breakpoints: engine speed (low-cam rpm code). Carried from the table at 0x68CE of the P30 type, whose code this was read from (the tables were paired by order, bytes 96%); the RAM addresses named are that ROM's.

Code: 2EAF selects it when 21Fh.1 is clear, with 236h as input (2EB2); same use as 68B6h (274h at 2EB5; 228h.6 at 2EB9 makes 3151 use it as the command).

**`0x6B7A` Idle Valve After-Start Air vs Coolant Temperature**

Values: word added to the idle valve command (same units as 25Ch, 3FFFh = full scale). Breakpoints: coolant temperature. Carried from the table at 0x68E6 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's.

Code: 30C2..30CA: while cranking/stalled (217h.5) VCAL 1 with 0C1h loads the word into 27Ch, which 3104 adds to the valve command sum 280h; after start it is decayed by the two step tables.

**`0x6B8C` Idle Valve After-Start Air Decay Step (Fast)**

Values: word subtracted from the after-start air 27Ch per pass. Breakpoints: coolant temperature. Carried from the table at 0x68F8 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Shown on the idle valve opening's scale, taken off the after-start air on each pass of the engine calculation (0x3688).

Code: 30D3..30E8: with run timer 0E8h &lt; 0Ch, VCAL 1 with 0C1h gives the step subtracted from 27Ch; this table is used when feedback is active (228h.5) and rpm code 236h &gt;= 292h. The placeholder input is wrong: 236h only selects the table, the breakpoints are coolant temperature (30E2).

**`0x6B9E` Idle Valve After-Start Air Decay Step (Slow)**

Values: word subtracted from the after-start air 27Ch per pass. Breakpoints: coolant temperature. Carried from the table at 0x690A of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 30DF..30E8: same lookup as the fast table (0C1h, VCAL 1, subtracted from 27Ch), chosen when idle feedback is off (228h.5 clear) or rpm code 236h is below 292h.

**`0x6BB0` Idle Valve Air Addition vs Intake Air Temperature**

Values: 6 triplets (temperature byte, little-endian word): word added to the idle valve command (all zero in this ROM). Breakpoints: intake air temperature (0D8h).

Code: Same table as the P30 type's 691Ch. 46D9..46DE and 7E2C..7E2D: LB A,0D8h ; MOV X1,#6BB0h ; VCAL 0 ; stored in 27Eh, the term the P30 type adds to the valve command sum; every value is 0000h so the effect cannot be observed. Placeholder shape is wrong: it is a curve by intake air temperature.

**`0x6BC2` Idle Valve Barometric Correction Factor**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: multiplier byte / 128 (80h = 1.00 at F2h, 96h = 1.17 at 91h). Breakpoints: barometric sample 0A4h (2 points, clamped). Carried from the table at 0x692E of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 3165..316B: VCAL 2 with 0A4h stores 290h; 318F..319F multiply the valve command by 290h / 128 and 3183..318D use its low 7 bits to weight the altitude term 272h before the sum goes to 25Ch.

**`0x6BC6` Idle Valve Altitude Air Reference vs Coolant (Manual)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: valve-command word; (value - learned position 30Ch) x 2 x (baro factor - 80h) / 256 is added to the command. Breakpoints: coolant temperature. Carried from the table at 0x6932 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 3173..318D: same computation as the automatic table, chosen when 216h.3 is clear; result 272h is added to command 25Ch at 31A0.

**`0x6BE1` Idle Valve Altitude Air Reference vs Coolant (Automatic)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: valve-command word; (value - learned position 30Ch) x 2 x (baro factor - 80h) / 256 is added to the command. Breakpoints: coolant temperature. Carried from the table at 0x694D of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 316D..318D: chosen when 216h.3 (automatic) is set; VCAL 1 with 0C1h, minus [30Ch], doubled, scaled by the low 7 bits of 290h into 272h, which 31A0 adds to command 25Ch. Reading as an altitude term rests on the 290h weighting (zero at sea level).

**`0x6BFC` Idle Valve Target Current vs Valve Command**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: target coil current word 25Ah; 8 entries of (command word, current word), low byte first. Breakpoints: idle valve command word 25Ch (0..3FFFh). Carried from the table at 0x6968 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 31C0..31C8: command 25Ch is interpolated by 4EFE (word/word curve) and stored in 25Ah, the target that the current loop at 2889 compares with the scaled AI4 sample (table 6988) and that the valve fault check at 3C5E reads.

**`0x6C1C` Idle Valve Current Sense Scale vs PWM On-Time**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 8 pairs of little-endian words (on-time descending, factor); factor / 32768 multiplies the coil-current sample 0CCh (ADCR4). Breakpoints: idle valve PWM on-time, word 0C8h (timer counts, period A00h). Carried from the table at 0x6988 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 286D loads 0C8h, CAL 4efe interpolates the word pairs, 2875 multiplies by 0CCh and stores the measured valve current in 3CEh; 2889 compares it with the target current 25Ah to move the on-time 0C8h (added to TMR1 at 0148). The wiki lists 6988h as 'something to do with IACV pulse'.

**`0x6CFC` Idle Ignition Correction vs Speed Error (Below Target)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: ignition advance, byte / 4 deg, limited to 8 (2 deg) by the code: 0 at error 0, 0Ch at 0136h, 0 from 0200h up. Breakpoints: idle speed error 0B2h: crank period word, actual 0ACh minus target period 258h, limited to 0300h; 4 points of (word x, word y). Carried from the table at 0x6A79 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 0BA0..0BB4: X1 = tbl\_6a79 when 21Ah.5 is clear (engine slower than the target idle period 258h) ; CAL 4efe ; min(r6,8) ; stored unnegated in 240h and added at 0EFA. eCtune IdleIgnCorrectionTable (6AECh in its ROM) is read at the same point.

**`0x6D0C` Idle Ignition Correction vs Speed Error (Above Target)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: ignition retard, byte / 4 deg, limited to 8 (2 deg) by the code: 0 at error 0, 0Ch at 0100h, 0 from 0200h up. Breakpoints: idle speed error 0B2h: crank period word, target period 258h minus actual 0ACh, limited to 0300h; 4 points of (word x, word y). Carried from the table at 0x6A89 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 0B8F..0BB4: with coolant 0C1h &lt; 5Ch, idle flag 218h.0 set and SCS off, L A,0B2h ; X1 = tbl\_6a89 when 21Ah.5 is set (0ACh &lt; 258h, engine faster than target, 09AB..09AF) ; CAL 4efe ; min(r6,8) ; VCAL 7 negates ; STB A,240h, a signed term of the ignition sum (0EFA). Same routine and table shape as eCtune IdleIgnCorrectionTable (its 6AFCh/6AECh pair at 0B80..0B97 of base273).

**`0x794D` Dashpot Step Gear Factor (Manual)**

Multiplier on the dashpot step by gear index 251h with the manual gearbox (0x7927 to 0x7943; the automatic uses 1.00): 1.00 changes nothing. Among the instructions (0x794D) in the ROM with number 304; the first byte, for gear index 0, is FFh in the factory ROM.

**`0x7E11` Idle Valve Base Opening Addition vs Coolant**

Idle valve opening added to both base openings (264h and 266h) by coolant temperature while flag 22Bh.2 is set (0x7E06 to 0x7E0C, kept in 2FCh, added at 0x7E34 and 0x7E42). All zero in the factory ROM. Among the instructions (0x7E11) in the ROM with number 304.


## Closed Loop

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x60EB` | Oxygen Sensor Enabled | switch (00 off, FF on) | on / off | Medium |
| `0x61B7` | Long Term Fuel Trim Learning Rates | grid, 3 x 2 words | as stored (gain (word)) | Medium, carried from the P30 type |
| `0x61C3` | Closed Loop Min Coolant Temp vs Intake Temp (Stopped) | curve, 2 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | °C (temperature byte) | Medium |
| `0x61C7` | Closed Loop Min Coolant Temp vs Intake Temp (Moving) | curve, 2 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | °C (temperature byte) | Medium |
| `0x61CB` | Closed Loop Min Coolant Temp vs Intake Temp (Above 56 km/h) | curve, 2 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | °C (temperature byte) | Medium |
| `0x61CF` | Closed Loop Integral Step | grid, 2 x 6 words | % (shown = stored / 327.68) | High |
| `0x61E7` | Closed Loop Proportional Step | grid, 2 x 6 words | % (shown = stored / 327.68) | High |
| `0x61FF` | Closed Loop Integral Step (Second Set) | grid, 2 x 6 words | % (shown = stored / 327.68) | High |
| `0x6217` | Closed Loop Proportional Step (Second Set) | grid, 2 x 6 words | % (shown = stored / 327.68) | High |
| `0x64CD` | Closed Loop Step by Adjustment Input | grid, 4 x 6 words | % (shown = stored / 327.68) | Medium, carried from the P30 type |
| `0x64FD` | Closed Loop Step by Adjustment Input (Automatic) | grid, 4 x 6 words | % (shown = stored / 327.68) | Medium, carried from the P30 type |

**`0x60EB` Oxygen Sensor Enabled**

Values: option byte, FF = on (stock), 00 = off; sets flag 219h.3 (copy 121h.3).

Code: Same table as the P30 type's 6005 (flag 219h.1 there, 219h.3 here). 5F5E: SLLB A, MB 219h.3,C, at the place of 6005 in the P30 routine (5581). 219h.3 clear gives specification code 40h at 5215-5217 (P30 48DF-48E1 with 219h.1), skips the closed-loop steps at 1B55/1BD1 and the block at 4A5C. The P30 name carries its own address (6005); here the byte is 60EBh.

**`0x61B7` Long Term Fuel Trim Learning Rates**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 6 little-endian words: gain applied to (short-term correction - stored trim) when updating a long-term trim cell. Pairs for the cells at RAM 300h (idle), 304h (off idle) and 308h (just after idle); first word of each pair for cold coolant, second for coolant code below 2Eh (hot). Stock 0001h cold, 0100h/0200h/0400h hot. Carried from the table at 0x60BC of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 1C28-1C53 choose the cell (X1 = 300h/304h/308h by idle flag 118h.0 and timer 18Eh) and add 2 when coolant 0C1h &lt; 2Eh; 1C55 reads the word, CAL 4F51 at 1C5F multiplies it with the difference to the cell and CAL 50D5 at 1C62 stores the cell limited to 7133h..9862h. The cell roles are read from the flags, not confirmed.

**`0x61C3` Closed Loop Min Coolant Temp vs Intake Temp (Stopped)**

Values: coolant sensor byte the coolant must be below, i.e. warmer than (3Ch at DDh, 5Ch at A9h); layout x high, y, x low, y. Breakpoints: intake air temperature (0D8h), 2 points, clamped.

Code: Same job as the P30 type's 60C8 (hint confirmed). 4921-493C: MOV X1,#tbl\_61c3 kept when road speed 0CCh is below 0Fh (15 km/h) ; LB A,0D8h ; VCAL 1 (the two-point lookup of this ROM) ; CMPB 0D9h,A ; MB 219h.1,C. 219h.1 (121h.1) is tested at 1C02 and 1E06 in the closed-loop routine and at 4AC7; that it is the closed-loop permission is carried from the P30 type's 219h.2.

**`0x61C7` Closed Loop Min Coolant Temp vs Intake Temp (Moving)**

Values: coolant sensor byte the coolant must be below (44h at DDh, A1h at A9h). Breakpoints: intake air temperature (0D8h), 2 points, clamped.

Code: Same job as the P30 type's 60CC (hint confirmed), but here it covers only 15 to 55 km/h: 4924-4931 select it when 0CCh is 0Fh or more and below 38h; same use as 61C3h (VCAL 1 on 0D8h at 4938, 219h.1 at 493C).

**`0x61CB` Closed Loop Min Coolant Temp vs Intake Temp (Above 56 km/h)**

Values: coolant sensor byte the coolant must be below (57h at DDh, 94h at A9h). Breakpoints: intake air temperature (0D8h), 2 points, clamped.

Code: Third curve of the set, not in the P30 type (it has two): 492D-4933 select it when road speed 0CCh is 38h (56 km/h) or more; same use as 61C3h (VCAL 1 on 0D8h at 4938, CMPB 0D9h,A, 219h.1 at 493C).

**`0x61CF` Closed Loop Integral Step**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 12 little-endian words, 6 for manual then 6 for automatic: step added to (lean) or subtracted from (rich) the short-term correction 148h (8000h = 1.0) per update. Index 0: above about 3900 rpm; 1: from about 2200 rpm; 2: from about 1000 rpm; 3: below; 4: idle; 5: correction at its limit. This set is used while flag 216h.0 is set; a second set of the same layout lies 30h bytes on (0x61FF), read while it is clear (0x1D3C to 0x1D5F: +0Ch for automatic with 11Eh.3, +30h with 11Eh.0 clear; 11Eh is a copy of 216h made at 0x0406). Name carried from the P30 type's table at 0x60D2 or 0x60EA; the layout and the two sets were read from this ROM's code.

Code: 1B5A-1B6C and 781F-782E build the index, 1B7F selects this table when the sensor has not just switched, 1B93-1BA2 add the automatic offset and read the word, 1BF5/1BFF add or subtract it from er1, limited at 1C07-5F58 and stored in 148h at 1C68. With 116h.0 clear the code reads a second copy 1713h bytes higher (1B9D). The base ROM of eCtune has the same step logic at 1BC0-1C20.

**`0x61E7` Closed Loop Proportional Step**

This ROM keeps two sets of the closed-loop steps: this one is used while flag 216h.0 is set (the strap or debug switch that the P30 type calls the calibration set select); 30h bytes further on is the second set (0x1D3C to 0x1D5F). Values: 12 little-endian words, 6 for manual then 6 for automatic, same index as the integral step table: jump applied to the short-term correction 148h (8000h = 1.0) when the oxygen sensor switches (0x1D46, selected when the sensor state has just changed). Used while flag 216h.0 is set; the second set at 0x6217 while it is clear. The 72 bytes from 0x61E7 hold this table, the second integral step set (0x61FF) and the second proportional step set (0x6217). Name carried from the P30 type's table at 0x60D2 or 0x60EA; the layout and the two sets were read from this ROM's code.

Code: 1B89 selects it when the sensor state has just changed (125h.1 set, 1B86) and PSWL.5 is clear; same index, offset and read at 1B93-1BA2, added or subtracted at 1BF5/1BFF, result in 148h at 1C68.

**`0x61FF` Closed Loop Integral Step (Second Set)**

Used in place of Closed Loop Integral Step while flag 216h.0 is clear (0x1D57 adds 30h to the table address). Flag 216h.0 comes from a strap input, or from a switch byte in debug mode (0x5FE7 to 0x5FFC, 0x7B80). The same numbers as the first set in the factory ROM. Values: 12 little-endian words, 6 for manual then 6 for automatic, same index as the integral step table: jump applied to the short-term correction 148h (8000h = 1.0) when the oxygen sensor switches (0x1D46, selected when the sensor state has just changed). Used while flag 216h.0 is set; the second set at 0x6217 while it is clear. The 72 bytes from 0x61E7 hold this table, the second integral step set (0x61FF) and the second proportional step set (0x6217). Name carried from the P30 type's table at 0x60D2 or 0x60EA; the layout and the two sets were read from this ROM's code.

Code: 1B89 selects it when the sensor state has just changed (125h.1 set, 1B86) and PSWL.5 is clear; same index, offset and read at 1B93-1BA2, added or subtracted at 1BF5/1BFF, result in 148h at 1C68.

**`0x6217` Closed Loop Proportional Step (Second Set)**

Used in place of Closed Loop Proportional Step while flag 216h.0 is clear (0x1D57). The same numbers as the first set in the factory ROM. Values: 12 little-endian words, 6 for manual then 6 for automatic, same index as the integral step table: jump applied to the short-term correction 148h (8000h = 1.0) when the oxygen sensor switches (0x1D46, selected when the sensor state has just changed). Used while flag 216h.0 is set; the second set at 0x6217 while it is clear. The 72 bytes from 0x61E7 hold this table, the second integral step set (0x61FF) and the second proportional step set (0x6217). Name carried from the P30 type's table at 0x60D2 or 0x60EA; the layout and the two sets were read from this ROM's code.

Code: 1B89 selects it when the sensor state has just changed (125h.1 set, 1B86) and PSWL.5 is clear; same index, offset and read at 1B93-1BA2, added or subtracted at 1BF5/1BFF, result in 148h at 1C68.

**`0x64CD` Closed Loop Step by Adjustment Input**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: two 12-word sets (the first when 216h.0 is set, the second, at +18h, when clear); in each, words 0..5 indexed by input / 48 and words 6..11 by the folded remainder; step added to the feedback word, / 32768 (0400h = 3.1 %). Carried from the table at 0x63A3 of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's.

Code: 40CF..4144: analog input 3CBh split by DIVB 30h; the two words go to 166h and 168h. 1BEB..1BF5 adds 168h (166h when MAP 12Ch is below 64h) to the oxygen feedback er1 (stored in 148h at 1C68) on the timed step at 1BA9 when MAP is under AEh/A3h. Manual: 216h.3 clear (411F). Which hardware input 3CBh is, is not established.

**`0x64FD` Closed Loop Step by Adjustment Input (Automatic)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: same layout as the manual table: two 12-word sets by 216h.0, each 6 words by input / 48 and 6 by folded remainder; step / 32768. Carried from the table at 0x63D3 of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's.

Code: 4122 selects it instead of 63A3 when the automatic flag 216h.3 is set; same path to 166h/168h and 1BEB..1BF5. Bytes identical to 63A3.


## Outputs

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x60F9` | Fan Output Coolant Temperature Control Disable | switch (00 off, FF on) | on / off | Low |
| `0x6535` | EGR Command Scaling by Analog Input | grid, 1 x 5 bytes | (shown = stored / 128) | Low, carried from the P30 type |
| `0x653A` | EGR Map Switch-On Delay vs MAP | curve, 2 points of breakpoint byte + byte (breakpoints: MAP code, kPa) | as stored (firings) | Medium, carried from the P30 type |
| `0x653E` | EGR Map Switch-Off Delay vs MAP | curve, 2 points of breakpoint byte + byte (breakpoints: MAP code, kPa) | as stored (firings) | Medium, carried from the P30 type |
| `0x76E0` | EGR Valve Lift Target Map | map, 20 rows x 10 columns (rows: RPM at 0x703C; columns: MAP kPa at 0x700A) | (shown = cell x 1) | Hand-named, read from the code |

**`0x60F9` Fan Output Coolant Temperature Control Disable**

Values: option byte, FF = disabled (stock); 00 = output P0.3 is also driven low on a stored coolant sensor fault or when the raw coolant sample 3D0h is below the inline threshold at 4CF0/4CFA (FFh in stock).

Code: Not in the P30 type (its 439A-43A9 has no such test). 4CDC-4D09: SB PSWL.4 ; needs 217h.6 set and 217h.4 clear ; LCB A,tbl\_60f9 ; JNE 4D09 skips ; else JBS 212h.5 (fault bit, code 6 by position) or [3D0h] below the threshold (latched in 2BDh) -&gt; RB PSWL.4. PSWL.4 is written to P0.3 at 4DB1-4DB3. That P0.3 is the radiator fan output is the wiki's name; 3D0h is the coolant A/D slot (3C8h in the P30 type) by the +8 shift. The same PSWL.4 is cleared by the electrical-load logic at 4D32/4D4B, so the output role is not certain.

**`0x6535` EGR Command Scaling by Analog Input**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 5 bytes, factor = byte / 128, indexed by (analog sample 3C4h + 1Fh) / 64, with index 4 when that sum overflows. Stock FFh x4, 80h. Carried from the table at 0x6417 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 2190-21A3 build the index from the multiplexed analog sample 3C4h and read the byte; 21A8-21B1 multiply it with the EGR lift target from map 75DC plus trim 2F1h (2158-218F) and 21B7 stores the command 2F3h. Runs only with the EGR option 116h.7 (off in stock). Which sensor 3C4h is was not found; it is read nowhere else.

**`0x653A` EGR Map Switch-On Delay vs MAP**

Values: delay in passes of the engine calculation (counted down once per pass at 0A8A), loaded into 386h; stock FFh at both points (VCAL 2 layout: x high, y, x low, y). Breakpoints: MAP code 235h, two points (FFh and 00h). Carried from the table at 0x641C of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's. Values shown as stored. Counted down at 0x0AB8, in the engine calculation (0x0A9A ran twice per revolution in the emulator).

Code: 0A72..0A83: on a change of 226h.5 (EGR lift 2F2h above the inline threshold at 0A48, FFh in this calibration) with 226h.5 now set, LB A,235h ; VCAL 2 loads timer 386h; while it runs 219h.6 keeps its old state (0A84..0A8F). 219h.6 selects the 11-row alternative fuel and ignition maps 71D6h/73DEh (1259, 0B61). Only runs with 216h.7 (option 6009h, 00 here) and 216h.3 set. EGR is inferred from ADCR3H -&gt; 2F5h/2F2h (29A1..29E6), code 12 and the wiki's name for 6009h. Placeholder input is right.

**`0x653E` EGR Map Switch-Off Delay vs MAP**

Values: delay in passes of the engine calculation, loaded into 387h; stock FFh at both points (VCAL 2 layout). Breakpoints: MAP code 235h, two points (FFh and 00h). Carried from the table at 0x6420 of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's. Values shown as stored.

Code: 0A75..0A83: same code as 641C; selected when 226h.5 has just cleared (JBS 226h.5 skips INC DP / MOV X1,#tbl\_6420), timer 387h, during which 219h.6 stays set so the alternative maps stay in use. Same conditions and same inference as 641C.

**`0x76E0` EGR Valve Lift Target Map**

How far the EGR valve is asked to open at each engine speed and load, with axes of its own. All zero in the factory ROM, which has EGR switched off. Shown as stored.


## Automatic Gearbox

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x60FC` | Automatic Gearbox | switch (00 off, FF on) | on / off | High |
| `0x6197` | After-Start Enrichment Decay Rates (Auto, In Gear) | grid, 1 x 4 words | per firing (shown = stored / 2097152) | Medium, carried from the P30 type |
| `0x652D` | Gear Detection Thresholds | grid, 1 x 4 words | km/h per 1000 rpm (shown = stored x 256000 / 1875000) | High, carried from the P30 type |
| `0x656A` | Lock-Up Throttle Line Margin vs Road Speed | curve, 7 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | Medium, carried from the P30 type |
| `0x6578` | A/T Gear Estimate 4-3 Downshift Speed vs Throttle | curve, 9 points of breakpoint byte + byte (breakpoints: throttle position, V) | km/h (shown = stored) | High |
| `0x658A` | A/T Gear Estimate 3-4 Upshift Speed vs Throttle | curve, 9 points of breakpoint byte + byte (breakpoints: throttle position, V) | km/h (shown = stored) | High |
| `0x659C` | A/T Gear Estimate 3-2 Downshift Speed vs Throttle | curve, 9 points of breakpoint byte + byte (breakpoints: throttle position, V) | km/h (shown = stored) | High |
| `0x65AE` | A/T Gear Estimate 2-3 Upshift Speed vs Throttle | curve, 9 points of breakpoint byte + byte (breakpoints: throttle position, V) | km/h (shown = stored) | High |
| `0x65C0` | A/T Gear Estimate 2-1 Downshift Speed vs Throttle | curve, 9 points of breakpoint byte + byte (breakpoints: throttle position, V) | km/h (shown = stored) | High |
| `0x65D2` | A/T Gear Estimate 1-2 Upshift Speed vs Throttle | curve, 9 points of breakpoint byte + byte (breakpoints: throttle position, V) | km/h (shown = stored) | High |
| `0x65E4` | A/T Gear Estimate Ratio Limits by Gear | grid, 2 x 4 words | as stored | Medium |
| `0x65F4` | Lock-Up Release Throttle vs Road Speed (D3) | curve, 12 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | High, carried from the P30 type |
| `0x660C` | Lock-Up Re-Engage Throttle vs Road Speed (D3) | curve, 12 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | High, carried from the P30 type |
| `0x6624` | Lock-Up Release Throttle vs Road Speed (D4) | curve, 12 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | High |
| `0x663C` | Lock-Up Re-Engage Throttle vs Road Speed (D4) | curve, 12 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | High |
| `0x6654` | Lock-Up Throttle Open Threshold vs Road Speed (Clear) | curve, 5 points of breakpoint byte + byte (breakpoints: road speed, km/h) | as stored (throttle counts above closed) | High, carried from the P30 type |
| `0x665E` | Lock-Up Throttle Open Threshold vs Road Speed (Set) | curve, 5 points of breakpoint byte + byte (breakpoints: road speed, km/h) | as stored (throttle counts above closed) | High, carried from the P30 type |
| `0x6668` | Lock-Up Slip Duty Addition vs Throttle (3rd Gear) | curve, 5 points of breakpoint byte + word (breakpoints: as stored) | as stored | Medium |
| `0x6677` | Lock-Up Slip Duty Addition vs Throttle (4th Gear) | curve, 5 points of breakpoint byte + word (breakpoints: as stored) | as stored | Medium |
| `0x6686` | Lock-Up Slip Control Throttle Low Limit (3rd Gear) | curve, 7 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | Medium, carried from the P30 type |
| `0x6694` | Lock-Up Slip Control Throttle High Limit (3rd Gear) | curve, 7 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | Medium, carried from the P30 type |
| `0x66A2` | Lock-Up Slip Control Throttle Low Limit (4th Gear) | curve, 7 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | Medium, carried from the P30 type |
| `0x66B0` | Lock-Up Slip Control Throttle High Limit (4th Gear) | curve, 7 points of breakpoint byte + byte (breakpoints: road speed, km/h) | V (shown = stored x 5 / 256) | Medium, carried from the P30 type |
| `0x66BE` | A/T Torque Reduction Ignition Factor vs Road Speed | curve, 4 points of breakpoint byte + byte (breakpoints: road speed, km/h) | (shown = stored / 256) | Medium |
| `0x66C6` | A/T Torque Reduction Ignition Recovery Step vs Speed | curve, 4 points of breakpoint byte + byte (breakpoints: road speed, km/h) | as stored | Medium |
| `0x6AE2` | Idle Valve In-Gear Addition vs Coolant Temp (Automatic) | curve, 9 points of breakpoint byte + word (breakpoints: temperature byte, °C) | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6AFD` | Idle Valve In-Gear Addition vs Idle Target (Automatic) | grid, 5 x 2 words | per column: Idle target (RPM): RPM; Opening (%): % | High, carried from the P30 type |
| `0x6C3C` | Shift-Up Indicator Condition Thresholds | grid, 11 x 2 bytes | as stored | Medium, carried from the P30 type |
| `0x6C52` | Shift-Up Indicator Road Speed by Gear and Condition | grid, 10 x 4 bytes | km/h (shown = stored) | Medium, carried from the P30 type |
| `0x6DA0` | Tip-In Ignition Retard Hold Count by Gear (Gear Index 1 to 5) | grid, 1 x 5 bytes | as stored | High |
| `0x6DC3` | A/T Brake Stall Ignition Retard vs Throttle | curve, 6 points of breakpoint byte + byte (breakpoints: throttle position, V) | ° (shown = stored / 4) | High, carried from the P30 type |
| `0x6DCF` | Tip-In Ignition Retard Gear Factor | grid, 1 x 5 bytes | (shown = stored / 128) | High, carried from the P30 type |

**`0x60FC` Automatic Gearbox**

Values: option byte used only when test mode 60FBh is non-zero; FF (stock) sets the automatic flag 216h.3; with 60FBh = 0 the flag is bit 7 of strap input 3CFh.

Code: Same table as the P30 type's 6012 (hint confirmed): 5FC0-5FCB LB A,r2 (strap 3CFh) ; r0 non-zero -&gt; LCB A,tbl\_60fc ; SLLB A ; 7B45 MB 216h.3,C (P30 55C5-55D0). 216h.3 selects every (Automatic) table, e.g. 4610, 4689, 46AA. New here: 7B48-7B4F, when the flag is set 227h.0 takes bit 7 of 7BA6h. The P30 name carries its own address (6012).

**`0x6197` After-Start Enrichment Decay Rates (Auto, In Gear)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 4 little-endian 8.8 fixed-point words, same layout as the manual table. Carried from the table at 0x609F of the P30 type, whose code this was read from (the tables were paired by code 4, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 151F selects it when 116h.3 (automatic) is set and input flag 111h.5 is clear; used by 1522-1552 exactly as the manual table. The meaning of 111h.5 (gear position input) is taken from the pgmfi.org wiki.

**`0x652D` Gear Detection Thresholds**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 4 words, ascending: road speed km/h x crank period / 256 (about 7324 x km/h per rpm); upper limits of gears 1 to 4, above the last = gear 5. Carried from the table at 0x6403 of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored. Shown as road speed per 1000 rpm: the stored word is km/h x crank period / 256, and rpm = 1875000 / period.

Code: 3EB6..3ECB multiplies 0B4h by crank period 0ACh and counts the words it exceeds; 3ED4 stores gear number 1..5 in 24Fh (wiki 'Current gear'). eCtune GearRatioTable (4 words) agrees. Skipped (gear 1) on speed-sensor fault flags 217h.5/214h.0; automatic (216h.3) forces 5.

**`0x656A` Lock-Up Throttle Line Margin vs Road Speed**

Values: throttle sensor counts (0B9h) subtracted from the lock-up throttle lines. Breakpoints: road speed km/h. Carried from the table at 0x6480 of the P30 type, whose code this was read from (the tables were paired by order, bytes 86%); the RAM addresses named are that ROM's.

Code: 31DE..31E4 look it up with 0B4h into r4; 3200/3220 subtract it from the D3/D4 throttle lines before comparing with 0B9h to set 22Eh.4/22Eh.6, which reload hold timer 2CEh at 33BB..33C6 in the lock-up solenoid routine (P0.4 at 3387).

**`0x6578` A/T Gear Estimate 4-3 Downshift Speed vs Throttle**

Values: road speed km/h; while the estimate is 4th gear, 4th is kept as long as road speed 0CCh is above this (89h at full throttle to 1Eh closed). Breakpoints: throttle position (0D1h), 9 points.

Code: Not in the P30 type (new block 38E3-39B5, D4 range 211h.7). 3902-3918: MOV X1,#tbl\_658a ; CMPB 2B1h,#4 ; JLT ; MOV X1,#tbl\_6578 ; LB A,0D1h ; CAL 5839 ; MOVB r6,#4 ; CMPB A,0CCh ; JLT 3952 takes 4th. r6 is stored as the estimated gear 2B1h (39B2) and, after the ratio check with 65E4h, as 2B2h, which the lock-up logic tests at 3A08. The gearbox shifts by itself; the ECU only follows it. Placeholder gave no input: it is throttle.

**`0x658A` A/T Gear Estimate 3-4 Upshift Speed vs Throttle**

Values: road speed km/h above which the estimate goes to 4th gear (9Eh at full throttle to 33h closed). Breakpoints: throttle position (0D1h), 9 points.

Code: 3902-3918: used when the estimated gear 2B1h is below 4 (JLT 390E keeps tbl\_658a) ; LB A,0D1h ; CAL 5839 ; CMPB A,0CCh ; JLT 3952 with r6 = 4. Higher than the 4-3 line 6578h, so the pair is a hysteresis. D4 range only (211h.7 set, 38FC). Not in the P30 type.

**`0x659C` A/T Gear Estimate 3-2 Downshift Speed vs Throttle**

Values: road speed km/h; while the estimate is 3rd or higher, 3rd is kept as long as road speed 0CCh is above this (61h to 1Eh). Breakpoints: throttle position (0D1h), 9 points.

Code: 391A-3932: MOV X1,#tbl\_65ae ; CMPB 2B1h,#3 ; JLT ; MOV X1,#tbl\_659c ; LB A,0D1h ; CAL 5839 ; MOVB r6,#3 ; CMPB A,0CCh ; JLT 3952 takes 3rd. Entered from the D4 path when 4th fails and directly in the D3 range (211h.6, 38F9). Not in the P30 type.

**`0x65AE` A/T Gear Estimate 2-3 Upshift Speed vs Throttle**

Values: road speed km/h above which the estimate goes to 3rd gear (6Dh at full throttle to 26h closed). Breakpoints: throttle position (0D1h), 9 points.

Code: 391A-3932: used when the estimated gear 2B1h is below 3 ; LB A,0D1h ; CAL 5839 ; CMPB A,0CCh ; JLT 3952 with r6 = 3. Hysteresis partner of 659Ch. Not in the P30 type.

**`0x65C0` A/T Gear Estimate 2-1 Downshift Speed vs Throttle**

Values: road speed km/h; while the estimate is 2nd or higher, 2nd is kept as long as road speed 0CCh is above this (29h to 0Bh). Breakpoints: throttle position (0D1h), 9 points.

Code: 3934-394C: MOV X1,#tbl\_65d2 ; CMPB 2B1h,#2 ; JLT ; MOV X1,#tbl\_65c0 ; LB A,0D1h ; CAL 5839 ; MOVB r6,#2 ; CMPB A,0CCh ; JLT 3952 takes 2nd, else r6 = 1 (394E). Not in the P30 type.

**`0x65D2` A/T Gear Estimate 1-2 Upshift Speed vs Throttle**

Values: road speed km/h above which the estimate goes to 2nd gear (3Ah at full throttle to 11h closed). Breakpoints: throttle position (0D1h), 9 points.

Code: 3934-394C: used when the estimated gear 2B1h is below 2 ; LB A,0D1h ; CAL 5839 ; CMPB A,0CCh ; JLT 3952 with r6 = 2. Hysteresis partner of 65C0h. Not in the P30 type.

**`0x65E4` A/T Gear Estimate Ratio Limits by Gear**

Values: 8 little-endian words. Words 0-3 for estimated gear 4, 3, 2, 1: the estimate is lowered by one when crank period 0C4h is below speed word 0CEh x 256 / value (engine too fast for the gear). Words 4-7 for gear 4, 3, 2, 1: raised by one (up to 4, or 3 in D3) when 0C4h is at or above 0CEh x 256 / value. Stock 0475h 06B0h 0C43h 3ADEh, 032Eh 0453h 0666h 0B51h. Values shown as stored.

Code: 38F3 MOV DP,#tbl\_65e4, INC DP twice per gear stepped down (392D, 3947, 3950). 3958-39B1, only with 218h.2 set, timer 2E2h run out and 22Eh.2 set: LC A,8[DP] ; DIV with 0CEh ; CMP 0C4h,A ; JGE 39A7 raises r7 ; else LC A,[DP] ; DIV ; CMP 0C4h,A ; JGE keeps ; DECB r7. r7 is stored as 2B2h (39B5), tested by the lock-up logic at 3A08. That 0CEh is the road speed pulse period is inferred from this use. Not in the P30 type.

**`0x65F4` Lock-Up Release Throttle vs Road Speed (D3)**

Values: throttle sensor byte 0B9h above which lock-up is released (FAh = never). Breakpoints: road speed km/h. Carried from the table at 0x648E of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 31E5..31F8: looked up with 0B4h, compared with 0B9h while 22Eh.5 is clear, sets 22Eh.5; with selector input 211h.6 (D3) 22Eh.5 reloads timer 2CDh at 336B, which blocks lock-up solenoid A (P0.4, 3387).

**`0x660C` Lock-Up Re-Engage Throttle vs Road Speed (D3)**

Values: throttle sensor byte 0B9h below which lock-up is allowed again. Breakpoints: road speed km/h. Carried from the table at 0x64A6 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 31EC..31F8: looked up with 0B4h, compared with 0B9h while 22Eh.5 is set (hysteresis partner of the D3 release line), clears 22Eh.5 used at 336B for P0.4.

**`0x6624` Lock-Up Release Throttle vs Road Speed (D4)**

Values: throttle sensor byte 0D1h above which lock-up is released (FAh = never). Breakpoints: road speed km/h (0CCh), 12 points.

Code: Same table as the P30 type's 64BE (hint confirmed). 37C1-37D8: LB A,0CCh ; MOV X1,#tbl\_6624 ; CAL 5839 ; STB A,r3, used while 22Eh.7 is clear (JBS 22Eh.7 skips LB A,r3) ; CMPB A,r5 with r5 = throttle 0D1h (378E) ; MB 22Eh.7,C, the same flag and order as P30 3205-3218. Placeholder input is right.

**`0x663C` Lock-Up Re-Engage Throttle vs Road Speed (D4)**

Values: throttle sensor byte 0D1h below which lock-up is allowed again. Breakpoints: road speed km/h (0CCh), 12 points.

Code: Same table as the P30 type's 64D6 (hint confirmed). 37CA-37D8: LB A,0CCh ; MOV X1,#tbl\_663c ; CAL 5839 ; STB A,r2, the value compared with throttle r5 while 22Eh.7 is set (hysteresis partner of 6624h) ; MB 22Eh.7,C. Placeholder input is right.

**`0x6654` Lock-Up Throttle Open Threshold vs Road Speed (Clear)**

Values: scaled throttle counts (0BCh) above the learned closed position [311h]. Breakpoints: road speed km/h. Carried from the table at 0x64EE of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 325B..326F: used while 22Eh.3 is set; value + [311h] is compared with 0BCh and the result written to 22Eh.3 (throttle open), which selects the powered or coasting lock-up conditions at 3335 for P0.4.

**`0x665E` Lock-Up Throttle Open Threshold vs Road Speed (Set)**

Values: scaled throttle counts (0BCh) above the learned closed position [311h]. Breakpoints: road speed km/h. Carried from the table at 0x64F8 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 3263..326F: used while 22Eh.3 is clear (the higher, switch-on side of the hysteresis); value + [311h] compared with 0BCh sets 22Eh.3, tested at 3335.

**`0x6668` Lock-Up Slip Duty Addition vs Throttle (3rd Gear)**

Values: 5 triplets (byte, little-endian word): word added to the learned lock-up duty [316h]; the sum is limited to 0300h and becomes the lock-up solenoid duty command 2A8h/2A6h. Stock 0200h at FFh, 0070h at 10h, 0050h at 08h, 0080h at 04h, 0 at 0. Breakpoints: throttle position 0D1h minus the slip-control high limit 2ADh (from 6694h). Values shown as stored.

Code: 3C42..3C7E: LB A,2ACh ; MOVB r0,2ADh ; MOV X1,#6668h ; DP = 316h; when the throttle 0D1h is above both limits, SUBB A,r0 ; VCAL 0 (triplet lookup at 5894 in this ROM) ; ADD A,[DP], clamp 0300h, CAL 5B75, stored in 2A8h (3C98) and 2A6h (3CBE). Used while gear byte 2B2h is 3 or less (3C51); the P30 type has no such table in its data area. That 2A6h is the solenoid duty is taken from the P30 notes on the slip-control block, not traced here.

**`0x6677` Lock-Up Slip Duty Addition vs Throttle (4th Gear)**

Values: 5 triplets (byte, little-endian word): word added to the learned lock-up duty [318h], sum limited to 0300h, lock-up solenoid duty command 2A8h/2A6h. Stock 0200h at FFh, 0008h at 20h, 0010h at 10h, 0080h at 04h, 0 at 0. Breakpoints: throttle position 0D1h minus the slip-control high limit 2AFh (from 66B0h). Values shown as stored.

Code: 3C55..3C64: when gear byte 2B2h is above 3, LB A,2AEh ; MOVB r0,2AFh ; MOV X1,#6677h and DP = 318h replace the 3rd-gear set; same use as 6668h (VCAL 0 at 3C71, ADD A,[DP], 2A8h at 3C98).

**`0x6686` Lock-Up Slip Control Throttle Low Limit (3rd Gear)**

Values: throttle sensor byte 0B9h, lower edge of the slip-control window. Breakpoints: road speed km/h. Carried from the table at 0x6502 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 3228..322C store it in 29Fh; 3235..323E set 22Fh.3 when 29Fh &lt; 0B9h &lt;= 2A0h, and 3413/342E use 29Fh - 0B9h to shape the slip target for lock-up solenoid B duty (298h -&gt; 0DFh at 35A0). Used when 22Fh.7 is set, whose speed ratio constant 397Eh against 57D6h (34E4) gives 1.53 = 3rd/4th; the gear label is inferred from that.

**`0x6694` Lock-Up Slip Control Throttle High Limit (3rd Gear)**

Values: throttle sensor byte 0B9h, upper edge of the slip-control window. Breakpoints: road speed km/h. Carried from the table at 0x6510 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 322E..3233 store it in 2A0h; 3235..323E use it as the upper bound of 22Fh.3 and 3539/3549 use 2A0h - 0B9h for the solenoid B duty when 22Fh.7 is set.

**`0x66A2` Lock-Up Slip Control Throttle Low Limit (4th Gear)**

Values: throttle sensor byte 0B9h, lower edge of the slip-control window. Breakpoints: road speed km/h. Carried from the table at 0x651E of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 3241..3246: input is road speed (r4 = 0B4h saved at 3227), stored in 2A1h; 324F..3258 set 22Fh.4 when 2A1h &lt; 0B9h &lt;= 2A2h, and 3422 uses 2A1h when 22Fh.7 is clear (ratio constant 57D6h).

**`0x66B0` Lock-Up Slip Control Throttle High Limit (4th Gear)**

Values: throttle sensor byte 0B9h, upper edge of the slip-control window. Breakpoints: road speed km/h. Carried from the table at 0x652C of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 3248..324D: input is road speed (r4 = 0B4h), stored in 2A2h; upper bound of 22Fh.4 at 324F and read at 3543 for the solenoid B duty when 22Fh.7 is clear.

**`0x66BE` A/T Torque Reduction Ignition Factor vs Road Speed**

Values: 4 pairs (speed, factor byte): the ignition map value is multiplied by factor / 256 while the request is active; stock all FFh (no reduction). Breakpoints: road speed km/h (0CCh).

Code: 2C57..2C5F: LB A,0CCh ; MOV X1,#66BEh ; CAL 5839 (pair lookup) ; r2 -&gt; 247h (2C91); 0BB6..0BBC multiply the 2-D ignition map result by 247h and keep the high byte when 247h is not 0. The block 2BBF..2C91 runs only with 227h.0 (automatic 216h.3 and the option byte at 7BA6h, 00 in stock, 7B45..7B4F) and follows two input lines read from the latch at 4700h bits 7 and 6 (5D0E..5D1C into 258h, then 22Ch.0/22Ch.2); it also drives P0.4 (2C7F). Who sends the request is not shown; torque reduction is my reading of an ignition cut asked for from outside. Placeholder shape is wrong: it is a curve by road speed.

**`0x66C6` A/T Torque Reduction Ignition Recovery Step vs Speed**

Values: 4 pairs (speed, step byte): amount added to the ignition factor 247h on each pass after the request ends, until it overflows and the reduction stops; stock all FFh (ends at once). Breakpoints: road speed km/h (0CCh). Values shown as stored.

Code: 2C60..2C65: LB A,0CCh ; MOV X1,#66C6h ; CAL 5839 ; STB A,2ACh (2C79). 2C3F..2C46: LB A,2ACh ; ADDB A,247h, on carry 22Ch.4 is cleared (2C4C), else the sum is the new 247h. Same gating as 66BEh (227h.0). In the listing 2ACh is also written by the lock-up code at 37F1.

**`0x6AE2` Idle Valve In-Gear Addition vs Coolant Temp (Automatic)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 9 triplets (temperature byte, little-endian word): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: coolant temperature. Carried from the table at 0x686C of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 96%); the RAM addresses named are that ROM's.

Code: 2D39: reached only for an automatic (2D12) with the park/neutral input 211h.5 clear (5CF8); VCAL 1 with 0C1h; the result, or the larger value from 6887h when warm, is stored in 264h and added to the command at 30F5.

**`0x6AFD` Idle Valve In-Gear Addition vs Idle Target (Automatic)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 5 pairs of little-endian words (target period descending, value): idle valve opening word (same units as the valve command 25Ch, which is limited to 3FFFh). Breakpoints: idle target crank period, word 258h (rpm = 1875000 / value). Carried from the table at 0x6887 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 2D44: when coolant 0C1h is below 34h (warm), CAL 4efe interpolates the word pairs with 258h; 2D4C keeps the larger of this and the 686Ch value, stored in 264h (2D51).

**`0x6C3C` Shift-Up Indicator Condition Thresholds**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 11 hysteresis pairs (release byte, set byte): 4 x manifold vacuum 0A6h (PA-MAP, set when below) -&gt; 22Dh.0-.3; 1 x MAP code 235h -&gt; 22Dh.4; 1 x throttle 0B9h -&gt; 22Dh.5; 2 x engine speed low-cam rpm code 236h -&gt; 22Dh.6-.7; 3 x road speed km/h 0B4h -&gt; 22Eh.0-.2; all FFh in stock (function unused). Carried from the table at 0x69A8 of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 45EC: X1 = table, DP = 22Dh, CAL 5277 with r2 = 0A6h (inverted) x4, 574F r2 = 235h, 5755 r2 = 0B9h, 4608 r2 = 236h x2, 4610 DP = 22Eh r2 = 0B4h x3. Reached only when 227h.3 is set and 216h.3 (automatic) is clear; the flags feed the gear/speed logic 4649-47E8 that ends in MB P0.5,C. 'Shift-up indicator' is inferred from that logic (gear, speed per gear, neutral and brake switches).

**`0x6C52` Shift-Up Indicator Road Speed by Gear and Condition**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: 40 road-speed bytes (km/h): index = condition offset (0, 4, 8, 0Ch, 10h, 14h, 18h, 1Ch or 22h, chosen from coolant/intake temperature, vacuum flags and 216h.0) + gear - 1 (+2 in two cases); all FFh in stock. Carried from the table at 0x69BE of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's.

Code: 4768: ADD A,#tbl\_69be with A = X1 offset + gear 24Fh - 1 (4740-4763), byte stored in 3A9h and compared with road speed 0B4h at 4795 (flag 22Fh.6), which with neutral switch 211h.5 and brake 211h.4 timers decides P0.5 at 47E8.

**`0x6DA0` Tip-In Ignition Retard Hold Count by Gear (Gear Index 1 to 5)**

The count for gear index 0 is the byte at 0x6D9F, the last value of Tip-In Ignition Retard vs Engine Speed (0x0E72 to 0x0E7A reads 0x6D9F plus the gear index 251h). Values: 6 bytes indexed by the gear byte 251h (0..5): number of passes the tip-in retard is held before it decays. Stock 15h 01h 06h 04h 01h 01h; byte 0 is also the last value of the curve at 6D92h. Values shown as stored.

Code: 0E72..0E7A: LB A,251h ; EXTND ; LCB A,6D9Fh[ACC] ; MOVB 250h,A when a retard is started; 0E97..0EA0: while 250h is not zero it is counted down and the retard 239h falls by 1 per pass, afterwards by 8 (0EC9). 251h is the gear index that also reads 6DCFh at 47B4..47B6. The P30 type keeps this table in its code area (5B2Eh).

**`0x6DC3` A/T Brake Stall Ignition Retard vs Throttle**

Values: ignition retard, byte / 4 deg: 0 at 00h, 15h at 26h, 2Ah at 33h, 40h (16 deg) at 4Dh, 0Ch at 9Ah, 0 at FFh. Breakpoints: throttle position (0B9h, high byte of the throttle sample), 6 points. Carried from the table at 0x6B07 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 0D55..0D79: automatic (216h.3), not in park/neutral (211h.5 clear), brake switch on (211h.4), vehicle stopped (21Ah.3 clear), coolant 0C1h &lt; 2Eh, rpm code above 5Ah/60h (222h.1) and throttle inside 24h/26h..9Ah/97h (222h.2): LB A,0B9h ; MOV X1,#tbl\_6b07 ; VCAL 0 ; STB A,23Ch, a retard term summed at 0EE5. Placeholder gave no input: it is throttle, not engine speed.

**`0x6DCF` Tip-In Ignition Retard Gear Factor**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: one byte per gear 1..5 (factor / 128: 0, 1.0, 0.8, 0.5, 0.25), then 3 unused FF bytes. Carried from the table at 0x6B13 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's.

Code: 3ED6 reads it with the gear index and stores 250h; 0DF3..0E03 multiplies the rpm curve tbl\_6ae7 (VCAL 0 on 236h) by 250h / 128 inside the tip-in retard block 0DA1..0E2E (manual only, warm, 5..120 km/h, 1000..4000 rpm). Matched mechanically to eCtune TpsRetardParamC.


## Switches

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x60E6` | VTEC Enabled | switch (00 off, FF on) | on / off | Hand-named, read from the code |
| `0x60E7` | Knock Sensor Enabled | switch (00 off, FF on) | on / off | Hand-named, read from the code |
| `0x60E8` | Oxygen Sensor Heater Enabled | switch (00 off, FF on) | on / off | Hand-named, read from the code |
| `0x60E9` | Barometric Sensor Enabled | switch (00 off, FF on) | on / off | Hand-named, read from the code |
| `0x60EC` | Injector Test Disabled | switch (00 off, FF on) | on / off | Hand-named, read from the code |
| `0x60F0` | EGR Enabled | switch (00 off, FF on) | on / off | Hand-named, read from the code |

**`0x60E6` VTEC Enabled**

Ticked: the engine computer uses VTEC.

**`0x60E7` Knock Sensor Enabled**

Ticked: the engine computer uses a knock sensor. Off in ROMs for engines without one.

**`0x60E8` Oxygen Sensor Heater Enabled**

Ticked: the engine computer drives and checks the oxygen sensor heater (flag 216h.6, set at 0x7B83 to 0x7B94 as in the P30 type). While the byte at 60F3 is not zero, the flag follows the inverse of the strap flag 216h.0 instead and this switch does nothing.

**`0x60E9` Barometric Sensor Enabled**

Ticked: the engine computer uses its barometric pressure sensor (flag 227h.4, set at 0x6026 to 0x6034 as in the P30 type). With the byte at 60EA not zero and debug mode off, a strap input decides instead.

**`0x60EC` Injector Test Disabled**

Ticked: the injector circuit test is off (wiki, for the P30 type).

**`0x60F0` EGR Enabled**

Ticked: the engine computer runs exhaust gas recirculation (wiki, for the P30 type). Off in ROMs for engines without it.


## Firmware and Options

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x60E5` | Adjuster Input Option Bits | 1 bytes | as stored | Medium, carried from the P30 type |
| `0x60EA` | Ignore Gearbox Variant Strap (Use Alternate Strap Bit) | switch (00 off, FF on) | on / off | Medium |
| `0x60ED` | Load Ignition Retard Enable (Moving, Above 1750 rpm) | switch (00 off, FF on) | on / off | Medium, carried from the P30 type |
| `0x60EE` | Part-Load Fuel Map Extended Region Enable | switch (00 off, FF on) | on / off | Low, carried from the P30 type |
| `0x60F1` | Brake-Switch Alternator Control and P1.6 Output Enable | switch (00 off, FF on) | on / off | Medium, carried from the P30 type |
| `0x60F3` | Shift-Up Indicator by Variant Strap Enable | switch (00 off, FF on) | on / off | Medium, carried from the P30 type |
| `0x60F4` | Specification Code 20h Select | switch (00 off, FF on) | on / off | Medium |
| `0x60F5` | Specification Code 02h Select | switch (00 off, FF on) | on / off | Medium |
| `0x60F6` | Serial Data Idle Valve Byte Half Scale | 2 bytes | as stored | Medium |
| `0x60F8` | Individual Cylinder Fuel Trim Enable | switch (00 off, FF on) | on / off | High |
| `0x60FB` | Test Mode | switch (00 off, FF on) | on / off | Medium |
| `0x60FE` | Debug Mode: Calibration Set Select (O2/Idle Tables) | switch (00 off, FF on) | on / off | Medium, carried from the P30 type |
| `0x60FF` | Debug Mode: Electrical Load Detector Fitted | switch (00 off, FF on) | on / off | High |
| `0x6100` | Debug Mode: Torque Reduction Input Fitted (A/D Channel 5) | switch (00 off, FF on) | on / off | Low, carried from the P30 type |
| `0x6101` | Debug Mode: Unused Strap Substitute (No Effect) | switch (00 off, FF on) | on / off | Medium, carried from the P30 type |
| `0x6102` | Debug Mode: Shift-Up Indicator Enable | switch (00 off, FF on) | on / off | Medium, carried from the P30 type |
| `0x6103` | Debug Mode: No A/T Lock-Up Control | switch (00 off, FF on) | on / off | Medium, carried from the P30 type |
| `0x6104` | O2 Feedback Inhibit (Debug Mode) or Strap Enable | switch (00 off, FF on) | on / off | Medium |
| `0x6105` | Debug Mode: Serial Data Link Enable | switch (00 off, FF on) | on / off | Medium, carried from the P30 type |
| `0x6DE0` | Idle Valve Fault Check Upper Current vs Battery | curve, 2 points of breakpoint byte + word (breakpoints: battery voltage, V) | as stored (current counts) | High, carried from the P30 type |
| `0x6DE6` | Idle Valve Fault Check Lower Current vs Battery | curve, 2 points of breakpoint byte + word (breakpoints: battery voltage, V) | as stored (current counts) | High, carried from the P30 type |
| `0x6DEC` | Idle Valve Fault Fuel Cut RPM vs Throttle | curve, 2 points of breakpoint byte + byte (breakpoints: throttle position, V) | RPM (low-cam rpm code) | Medium, carried from the P30 type |
| `0x6E18` | Serial Link RAM Address List | grid, 16 x 8 words | as stored | High, carried from the P30 type |
| `0x6F18` | RAM Start-Up Values (1ADh to 1B8h) | grid, 1 x 12 bytes | as stored | High, carried from the P30 type |
| `0x6F24` | Fault Confirmation Delay per Fault Index | 49 bytes | as stored | High, carried from the P30 type |
| `0x6F55` | Fault Code Numbers by Fault Index | 49 bytes | as stored | High, carried from the P30 type |
| `0x6F86` | Data Link Identification Bytes | 3 bytes | as stored | Low |
| `0x6F89` | EGR Valve Command vs RPM (Test Mode) | curve, 6 points of breakpoint byte + byte (breakpoints: low-cam rpm code, RPM) | as stored | Medium, carried from the P30 type |
| `0x6F95` | Fault Recovery Counter Limits (Fault Bits 39-43) | 5 bytes | as stored | High, carried from the P30 type |
| `0x6F9A` | Injection Done Flag Reset Mask by Crank Position | 24 bytes | as stored | Medium, carried from the P30 type |
| `0x6FB2` | Injection Phase by Crank Position Counter | 30 bytes | as stored | High, carried from the P30 type |
| `0x6FD0` | Injector Output Sequence Check Table | grid, 1 x 16 words | as stored | Medium, carried from the P30 type |
| `0x7E02` | Debug Mode: High-Cam Ignition Map Always (Flag 227h.5) | switch (00 off, FF on) | on / off | Hand-named, read from the code |

**`0x60E5` Adjuster Input Option Bits**

Values: one byte of flag bits (stock 00): bit 1 = use analog input 3C2h directly as trim 241h instead of the resistor-coded lookup in 638Bh; bit 0 = with option 6011h, take adjuster 137h from input 3CCh; bit 2 = trim 2F1h from input 3CBh; bit 3 = idle valve offset 282h from input 3CBh. Carried from the table at 0x6000 of the P30 type, whose code this was read from (the tables were paired by code 10, order); the RAM addresses named are that ROM's. Values shown as stored.

Code: 4071, 40BF and 40D2 load the byte and shift bits 1, 0, 2 and 3 into carry to pick the source of 150h/241h, 137h, 2F1h and 282h (282h is added to the idle valve command at 31A3). The listed first reference, 2996, is not a table read: MOV er0,#6000h is the filter coefficient (0.375) of the ELD average 0F6h.

**`0x60EA` Ignore Gearbox Variant Strap (Use Alternate Strap Bit)**

Values: option byte, 00 = off (stock); non-zero (with test mode 60FBh = 0) replaces the strap bytes read from 3C7h/3CFh by fixed values.

Code: Same table as the P30 type's 600F (hint confirmed). 5FA0 (from 7DF4, only when 60FBh = 0): non-zero puts bit 6 of strap byte 3C7h into 227h.5 and keeps only bit 7 of it (ANDB r1,#80h; the P30 type forces 80h); 5FB4: non-zero keeps bit 7 of 3CFh (automatic flag 216h.3) and forces bit 6 = 1, so 216h.0 and 216h.2 read 0 from the strap. New in this ROM: 6020 non-zero also clears PSWL.4 (ELD flag 217h.6 = 0) and makes 227h.4 the inverted bit 7 of 3C7h instead of option 60E9h; 5280 non-zero clears the 3C7h bit-6 flag in the reported option byte 3A8h.

**`0x60ED` Load Ignition Retard Enable (Moving, Above 1750 rpm)**

Values: option byte, FF = on (stock), 00 = off; sets flag 227h.7. Carried from the table at 0x6007 of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's.

Code: 5591: SLLB A, MB 227h.7,C. Only test at 0BF7: when clear the ignition term 238h is forced to 0; when set, with rpm code 236h above 70h/78h, intake temperature byte below B5h, road speed flag 21Ah.3 set and no 213h.1/21Dh.5/21Ah.4, 238h ramps to the MAP lookup of tbl\_6a34 scaled by 254h (tbl\_6a28 by coolant). 238h is summed at 0ED5 into the group that is negated at 5CF3, so it is a retard.

**`0x60EE` Part-Load Fuel Map Extended Region Enable**

Values: option byte, FF = on (stock), 00 = off; sets flag 216h.1 (copied to 116h.1). Carried from the table at 0x6008 of the P30 type, whose code this was read from (the tables were paired by code 12); the RAM addresses named are that ROM's.

Code: 5599: SLLB A, MB 216h.1,C. Tests at 15D4, 1627, 16B5, all in the routine that reads the 20 x 10 maps tbl\_744c/tbl\_7514: when set, the MAP threshold from tbl\_6122 is lowered by 40h (or tbl\_6136 is used) and a delayed flag 11Eh.3 (timers 185h-187h) lets the map value be used in that extra region; when clear the factor is the neutral 40h there. The purpose of those maps is not established, so the name is by mechanism only.

**`0x60F1` Brake-Switch Alternator Control and P1.6 Output Enable**

Values: option byte, 00 = off (stock), non-zero = on; sets flag 227h.1. Carried from the table at 0x600A of the P30 type, whose code this was read from (the tables were paired by code 10); the RAM addresses named are that ROM's.

Code: 55AE: SLLB A, MB 227h.1,C. Tests: 43F3 (alternator output P0.2 logic: when set, brake switch 211h.4 reloads timer 2C7h and the 4401-443B path can run; when clear it goes straight to 4440), 44D0 (when clear P1.6 is held at 1 and timer 2B1h cleared), 5E77 (idle target selection uses 226h.4 instead of 22Ah.3).

**`0x60F3` Shift-Up Indicator by Variant Strap Enable**

Values: option byte, 00 = off (stock); non-zero makes 227h.3 follow variant flag 216h.0 and halves the scale of two data-block bytes. Carried from the table at 0x600C of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's.

Code: 5655: with 6011 = 0, JEQ leaves 227h.3 = 0, otherwise MB C,216h.0 -&gt; 227h.3 (565E; uses of 227h.3 as for 6018). 57DA: the byte is also kept in r0 and at 57E6/57F4 decides whether the words 25Ch and 30Ch are shifted once more (when 0) before their high byte goes to 399h/39Ah.

**`0x60F4` Specification Code 20h Select**

Values: option byte, 00 = off (stock); non-zero makes the reported specification code 3A7h = 20h (when the oxygen sensor option 219h.3 is set).

Code: Position of the P30 type's 600D in the specification code routine (P30 48E6), but only that role is left: 521A-5220 MOVB r0,#20h ; LCB A,tbl\_60f4 ; JNE 5253 stores r0 in 3A7h (5253-5257). The O2 feedback inhibit strap enable that 600D also had is done by 6104h in this ROM (609F), and the code after 5220 is blanked with NOPs. Not read anywhere else.

**`0x60F5` Specification Code 02h Select**

Values: option byte, 00 = off (stock); with 60F2h non-zero: non-zero gives specification code 02h, zero lets the code be 08h, 10h or 04h by 216h.0 and 217h.6.

Code: Position of the P30 type's 600E in the specification code routine (P30 4908): 5236-5251 MOVB r0,#02h ; 60F2h = 0 -&gt; done ; LCB A,tbl\_60f5 ; JNE 5253 keeps 02h, else 08h / 10h / 04h. The hint (600E) is right for this read only: the strap-enable role of 600E (P30 568B) does not exist here and the 216h.0 tests around it are NOPs. Not read anywhere else.

**`0x60F6` Serial Data Idle Valve Byte Half Scale**

Values: 2 bytes: byte 0 = option, 00 (stock) = the idle valve command 260h and the stored idle value [30Ch] are reported as word x 4 / 256 (FFh on overflow), non-zero = word x 2 / 256; byte 1 (60F7h) is not read by any instruction. Values shown as stored.

Code: 5298-52C2 and on: LCB A,tbl\_60f6 ; MOVB r0,A ; L A,260h ; SLL A ; a second SLL only when r0 = 0 ; high byte to 3A9h, then the same for [30Ch] to the next data byte. In the P30 type this choice is made by 600C (57DA-57F4, bytes 399h/39Ah); here 600C's other role is at 60F3h and the scale has its own byte.

**`0x60F8` Individual Cylinder Fuel Trim Enable**

Values: option byte, 00 = off (stock): all injectors get the same pulse; non-zero = each pulse is multiplied by its byte of the Individual Cylinder Fuel Trim table 62C7h (80h = 1.0).

Code: 226F-229D: LCB A,tbl\_60f8 ; JEQ 229F (one pulse for all) ; else MOV X1,#tbl\_62c7 and for each injector word up to 3BCh: LCB A,[X1] ; SWAP ; MUL ; SLL ; ROL, limited to FFFFh, VCAL 4, CAL 5991, ST A,[DP]. The P30 type runs the same loop unconditionally (1FBE-1FE4 with tbl\_61ba), so the byte is new.

**`0x60FB` Test Mode**

Values: option byte, 00 = off (stock); non-zero = the option flags come from the debug bytes 60FCh-6105h instead of the strap inputs.

Code: Same table as the P30 type's 6011 (align: sure). 5F99 -&gt; 7DF4 STB A,r0: every CMPB r0,#0 in the option routine (5FC1, 5FCE, 5FEA, 5FFF, 601B, 603C, 6054, 6065, 607E, 608F, 60BD) picks the debug byte when it is non-zero, and 7DFA takes 227h.5 from 7E02h. Other reads: 2BA9 (non-zero suppresses the fault action at 2BAF), 3D22/3DA3/4B9A (test 0AFh first), 499D (with bit 1 of 60E5h zeroes a trim). Their purpose was not worked out. The P30 name carries its own address (6011); here the byte is 60FBh.

**`0x60FE` Debug Mode: Calibration Set Select (O2/Idle Tables)**

Values: option byte used only when 6011 is non-zero; FF (stock) sets flag 216h.0, 00 clears it; with 6011 = 0 the flag is the inverted bit 6 of strap input 3C7h. Carried from the table at 0x6014 of the P30 type, whose code this was read from (the tables were paired by code 6, order); the RAM addresses named are that ROM's.

Code: 55F4 -&gt; 5601 MB 216h.0,C. 216h.0 (116h.0) is tested at 19A9 (O2 switch threshold 1Fh or baro-dependent 21h/1Fh), 1B9A (offset into the closed-loop table at 60EA), 1BE2 (640h or 6E0h period limit), 4125 (idle table tbl\_63a3/63d3 or +18h), 46DB-4739 (shift-up table offset), 48F8-4913 (specification code), 565B (copied to 227h.3 when 600C is set), 5691.

**`0x60FF` Debug Mode: Electrical Load Detector Fitted**

Values: option byte used only when test mode 60FBh is non-zero; FF (stock) sets flag 217h.6; with 60FBh = 0 the flag is 216h.2 if 60F2h = 0, else the inverted bit 7 of strap input 3C7h, and 0 when 60EAh is non-zero.

Code: Same table as the P30 type's 6015 (hint confirmed): 5FFF-6019 r0 non-zero -&gt; LCB A,tbl\_60ff ; SLLB A ; MB PSWL.4,C, copied to 217h.6 at 6037-6039 (P30 5609-561C). 217h.6 gates the alternator and fan block at 4CDE, blocks the O2 inhibit strap at 609C and gives specification code 04h/10h at 524E.

**`0x6100` Debug Mode: Torque Reduction Input Fitted (A/D Channel 5)**

Values: option byte used only when 6011 is non-zero; 00 (stock) clears flag 216h.5; with 6011 = 0 the flag is bit 7 of strap input 3BFh if 600B = 0, else 0. Carried from the table at 0x6016 of the P30 type, whose code this was read from (the tables were paired by code 8, order); the RAM addresses named are that ROM's.

Code: 5624 -&gt; 5634 MB 216h.5,C. 216h.5 (116h.5) gates: 104F sampling ADCR5H into 0BFh and the stepped cylinder-cut logic 107C-1156 (levels from tbl\_584d, patterns tbl\_65c6, feedback P4.6); 271E toggling output P0.6; 3D68/3D88 the two faults 9Bh.1 and 9Bh.0 (fault indexes 26 and 25). That this is a traction-control style torque request is inferred from the cut patterns, not shown; thresholds are FFh/00h in this ROM.

**`0x6101` Debug Mode: Unused Strap Substitute (No Effect)**

Values: option byte used only when 6011 is non-zero; copied to the scratch flag PSWL.4 and never used. Carried from the table at 0x6017 of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's.

Code: 563C -&gt; 5646 MB PSWL.4,C. PSWL.4 is read only at 566D, on the 6011 = 0 path (where it holds bit 6 of strap input 3BFh and becomes 227h.2); with 6011 non-zero 227h.2 comes from 6019 instead, and neither caller (24C4, 3947) reads PSWL.4 after the return.

**`0x6102` Debug Mode: Shift-Up Indicator Enable**

Values: option byte used only when 6011 is non-zero; 00 (stock) clears flag 227h.3; with 6011 = 0 the flag is 216h.0 if 600C is non-zero, else 0. Carried from the table at 0x6018 of the P30 type, whose code this was read from (the tables were paired by code 10, order); the RAM addresses named are that ROM's.

Code: 564D -&gt; 565E MB 227h.3,C. 227h.3 is tested at 45C5 (clear = skip the whole P0.5 gear/speed routine that uses tbl\_69a8/tbl\_69be), 3EA8 (neutral-switch change holds gear detection, timer 2D2h), 4855 (neutral switch 211h.5 reported in status byte 39Dh) and 5FCB (skips the automatic's P0.5 code at 4468).

**`0x6103` Debug Mode: No A/T Lock-Up Control**

Values: option byte used only when 6011 is non-zero; 00 (stock) clears flag 227h.2; with 6011 = 0 the flag is bit 6 of strap input 3BFh. Carried from the table at 0x6019 of the P30 type, whose code this was read from (the tables were paired by code 6, order); the RAM addresses named are that ROM's.

Code: 5666 -&gt; 566F MB 227h.2,C. 227h.2 set skips, on automatics (216h.3), the 09Eh.3 branch to 31DB (26B8), the lock-up feedback check 99h.6 (3C8F) and the lock-up solenoid B routine and its fault 9Ch.7 (3CA9); CHECK.md lists the same gate.

**`0x6104` O2 Feedback Inhibit (Debug Mode) or Strap Enable**

Values: option byte, 00 = off (stock). Test mode (60FBh non-zero): bit 7 goes straight to the O2 feedback inhibit flag 219h.4. Normal mode: non-zero enables the strap, 219h.4 = (input 3CEh below 9Ah), unless the ELD flag 217h.6 is set.

Code: Combines the P30 type's 601A and 600D. 608F-6099: r0 non-zero -&gt; LCB A,tbl\_6104 ; SLLB A ; MB 219h.4,C (P30 5677, 601A). 609B-60BA: r0 = 0 -&gt; JBS 217h.6 leaves 0 ; LCB A,tbl\_6104 ; JEQ leaves 0 ; else MOV DP,#3CEh ; CMPB [DP],#9Ah ; MB 219h.4,C (P30 5953-569A, where the enable is 600D or 600B and 600E; that code is NOPs here). What 219h.4 does was read in the P30 type only (O2 check skipped, closed loop not ready).

**`0x6105` Debug Mode: Serial Data Link Enable**

Values: option byte used only when 6011 is non-zero; FF (stock) sets flag 354h.1; with 6011 = 0 the flag is set when strap input 3C3h is 80h or more. Carried from the table at 0x601B of the P30 type, whose code this was read from (the tables were paired by code 10, order); the RAM addresses named are that ROM's.

Code: 56A2 -&gt; 56B5 MB [354h].1,C (strap path 56A9-56AF). 354h.1 is tested once, at 0209 in the serial receive interrupt: clear jumps to 0287, which only clears the receiver status bits and discards the byte. CPU\_CORE.md ties 3C3h to R50/J11.

**`0x6DE0` Idle Valve Fault Check Upper Current vs Battery**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: target current word (25Ah units), low byte first: FA00h and 4700h. Breakpoints: battery voltage (2 points, clamped; C2h and 3Eh). Carried from the table at 0x6B24 of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 3C58..3C60: VCAL 3 with 0C3h; no fault if this limit is below target current 25Ah. With the lower table it bounds the window in which a stuck valve current raises 99h.3 (code 14) at 3C71; the emulator notes describe the same check.

**`0x6DE6` Idle Valve Fault Check Lower Current vs Battery**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: target current word (25Ah units), low byte first: 5100h and 1900h. Breakpoints: battery voltage (2 points, clamped; E5h and 3Eh). Carried from the table at 0x6B2A of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 3C62..3C6A: VCAL 3 with 0C3h; no fault if this limit is at or above target current 25Ah; otherwise, with timer 2BDh expired, 99h.3 (code 14) is set at 3C71.

**`0x6DEC` Idle Valve Fault Fuel Cut RPM vs Throttle**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: low-cam rpm code above which fuel is cut; two-point curve (VCAL 2: throttle high 6Bh, code A9h, throttle low 2Bh, code 62h = 1531 rpm). Breakpoints: throttle position 0B9h. Carried from the table at 0x6B30 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's.

Code: 17D7-17E3 enter this path on fault flag 113h.5, pending flag 099h.3 (the idle valve fault, set at 3C71) or 0CDh &lt; 10h; 17ED uses the table only when throttle 0B9h &lt; 2Bh, 17F8 VCAL 2, 17FD compares with rpm 12Dh and 1846 sets the fuel cut flag 11Ch.5. Because the input is already below the low breakpoint the result is always the low value; the high point is never reached.

**`0x6E18` Serial Link RAM Address List**

128 words, each the RAM address of one byte the diagnostic serial link can send (0400h: not available); entry n is at 0x6E18 + 2n (read at 0x0234 as tbl\_6e12 plus an offset). Values: Three parts. 6B56..6B5B: last 6 bytes (08 0A 0B 0C 0D 00) of the 20-byte low-cam knock failsafe table that starts at 6B48. 6B5C..6C5B: 128 little-endian words, each the RAM address of one byte the diagnostic serial link can send (0400h = not available); entry n is at 6B5C + 2n. 6C5C..6C67: 12 of the 13 timer reload bytes copied to RAM 1A9h..1B5h at start-up and on fault clear (read as tbl\_6ab3[DP] at 2511 and 262B, the 13th is 6C68).. Carried from the table at 0x6B56 of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's. Values shown as stored.

Code: int\_serial\_rx 0211..0225: index = tx byte counter r5 (37Dh, 3 for the first data byte, 266E..2673) + request offset r3 (37Bh), doubled and added to 6B56, LC A,[DP] gives the address and LB A,[DP] the byte sent to STBUF (0228). First real entry is therefore 6B5C. Entries 20h.. are 320h..34Fh, the stored faults and freeze frame.

**`0x6F18` RAM Start-Up Values (1ADh to 1B8h)**

Timer reload bytes copied to RAM 1ADh to 1B8h at start-up and when faults are cleared (0x2817, 0x2939, read as tbl\_6d6b plus the RAM address). The thirteenth byte copied, for 1B9h, is the first byte of the fault confirmation delays that follow. Values: Three parts. 6B56..6B5B: last 6 bytes (08 0A 0B 0C 0D 00) of the 20-byte low-cam knock failsafe table that starts at 6B48. 6B5C..6C5B: 128 little-endian words, each the RAM address of one byte the diagnostic serial link can send (0400h = not available); entry n is at 6B5C + 2n. 6C5C..6C67: 12 of the 13 timer reload bytes copied to RAM 1A9h..1B5h at start-up and on fault clear (read as tbl\_6ab3[DP] at 2511 and 262B, the 13th is 6C68).. Carried from the table at 0x6B56 of the P30 type, whose code this was read from (the tables were paired by code 12, order); the RAM addresses named are that ROM's. Values shown as stored.

Code: int\_serial\_rx 0211..0225: index = tx byte counter r5 (37Dh, 3 for the first data byte, 266E..2673) + request offset r3 (37Bh), doubled and added to 6B56, LC A,[DP] gives the address and LB A,[DP] the byte sent to STBUF (0228). First real entry is therefore 6B5C. Entries 20h.. are 320h..34Fh, the stored faults and freeze frame.

**`0x6F24` Fault Confirmation Delay per Fault Index**

Values: 49 bytes, one per fault index (index 0 unused); countdown ticks a fault bit must persist before it is stored, FFh on unused indexes; the fault code table 6C99h follows. Carried from the table at 0x6C68 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 98%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 49D3: LCB A,tbl\_6c68[ACC] with ACC = fault index r7 (bit number in 98h..9Bh + 1, loop 49A5-49BF), stored to the debounce timer [DP] = 2C1h; when the timer runs out (49CA) the fault is taken at 4A39. Emulator notes (CPU\_CORE.md, CHECK.md) describe the same table.

**`0x6F55` Fault Code Numbers by Fault Index**

Values: 49 bytes, one per internal fault index (r7): the Honda code number stored for that fault (03 MAP, 06 ECT, 07 TPS, 0Eh = 14 idle valve, 14h = 20 ELD ...), 00 = no code. Carried from the table at 0x6C99 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 92%); the RAM addresses named are that ROM's. Values shown as stored.

Code: LCB A,tbl\_6c99[ACC] with A = fault index r7 at 4A62 gives r6, the number passed to the fault store CAL 5341; 23B2 and 4A8A re-read it to verify r6 (BRK 43h on mismatch). Firmware plumbing, companion of 6C68h.

**`0x6F86` Data Link Identification Bytes**

Values: 3 fixed bytes (40 94 05) copied to the status block 3A4h..3A6h; 6 is added to the first byte when the option byte at 7BA5h is non-zero and bit 6 of [3CFh] is set. Values shown as stored.

Code: Same item as the P30 type's 6CCAh (hint confirmed). 7B36..7B42 and 5206..5213: MOV X1,#6F86h ; LCB A,[X1] ; (ADDB A,#6 on carry) ; DP = 3A4h ; STB A,[DP], then a loop LCB A,[X1] / MOVB [DP],A until X1 = 6F89h. What the bytes mean is not shown by the code.

**`0x6F89` EGR Valve Command vs RPM (Test Mode)**

The layout and the labels of the rows and columns are those found in the P30 type's code. Values: EGR lift command byte (stock all FFh); 6 pairs for VCAL 0. Breakpoints: engine speed (low-cam rpm code 12Dh). Carried from the table at 0x640B of the P30 type, whose code this was read from (the tables were paired by code 8); the RAM addresses named are that ROM's. Values shown as stored.

Code: Inside the block gated by 116h.7 (option byte 6009, EGR system, off in stock) and 116h.3: when the serial tester command byte 39Bh is 32h, 210E-2113 look the table up with 12Dh and 21B7 stores the result as the EGR command 2F3h, which the lift control at 29C7-2A40 follows. The placeholder calls it data; it is a curve by engine speed.

**`0x6F95` Fault Recovery Counter Limits (Fault Bits 39-43)**

Values: 5 count limits, one byte each, for debounce counters 1AFh..1B3h (same values as the debounce table 6C68h entries 27h..2Bh). Carried from the table at 0x6CCD of the P30 type, whose code this was read from (the tables were paired by code 6, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 36E8..3711: every 2 ticks of timer 2AEh each counter 1AFh..1B3h is incremented up to its limit and the pending fault index 0EAh (27h..2Bh) is released; the fault pass at 49EE..4A16 counts the same bytes down. Fault-system plumbing, not a tuning value.

**`0x6F9A` Injection Done Flag Reset Mask by Crank Position**

Values: 24 AND-mask bytes, one per crank position count 0..23 (12Ah): FEh at counts 5 and 17 clears 120h.0, FDh at counts 11 and 23 clears 120h.1, FFh elsewhere. Carried from the table at 0x6CD2 of the P30 type, whose code this was read from (the tables were paired by code 8, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: Crank position interrupt 0503..050B: LB A,12Ah ; LCB A,tbl\_6cd2[X1] ; ANDB 120h,A. Bits 120h.0/.1 are set at 0621..0623 (SBR with cylinder index 134h AND 1) once an injection has been started and tested at 0550 (TBR) to skip a second one; that they mean 'injection done' is read from that use. Firmware sequencing, not a tuning value.

**`0x6FB2` Injection Phase by Crank Position Counter**

Values: 30 bytes: phase 0..11 within one crank revolution for crank position count 0..23 (index = 12Ah, plus 6 when cylinder index 134h is odd); value = (index + 7) mod 12. Carried from the table at 0x6CEA of the P30 type, whose code this was read from (the tables were paired by code 12, order, bytes 100%); the RAM addresses named are that ROM's. Values shown as stored.

Code: 0555..0564: LB A,12Ah ; +6 if 134h.0 ; LCB A,tbl\_6cea[X1] ; CMPB A,133h ; JGE 0569 starts the injector pulse (3AEh/3B6h pulse words, CAL 4ce5). 133h is the start position computed at 2050..206D and 5C59 from pulse width 3ACh divided by tooth period 12Eh and the end position (6/7 or tbl\_601c). Firmware sequencing.

**`0x6FD0` Injector Output Sequence Check Table**

Values: 16 words indexed by the injector output image 1BFh (low nibble): low byte = expected rotating mask 1B6h, high byte = expected 1BEh; 0000h/FFFFh = no check. Only the first 32 bytes are table, the rest up to 6FFFh is FFh fill. Carried from the table at 0x6D12 of the P30 type, whose code this was read from (the tables were paired by code 10); the RAM addresses named are that ROM's. Values shown as stored.

Code: 3AE1..3B05: 1B6h, 1BEh, 1BFh and cylinder counter 134h are read with interrupts off, the word at 6D12h + 2 x 1BFh is compared with 1BEh:1B6h and on a mismatch 3B07..3B38 switch the outputs off (ORB P2, #0Fh) and rebuild the sequence. Cylinder-sequencing plumbing; that the P2 low nibble drives the injectors was not traced here.

**`0x7E02` Debug Mode: High-Cam Ignition Map Always (Flag 227h.5)**

Used only in test mode (60FB not zero): its bit 7 becomes flag 227h.5 (0x7DF4 to 0x7DFF), which otherwise comes from a strap input. With the flag set the high-cam ignition map is used at all engine speeds and the low-cam rows are taken from the low-cam rpm code (0x0A32, 0x0B71). Off in the factory ROM. Among the instructions (0x7E02) in the ROM with number 304.


## Other Tables

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x68F5` | High Engine Speed Flag Clear Speed vs Coolant Temperature | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | Medium, carried from the P30 type |
| `0x6903` | High Engine Speed Flag Set Speed vs Coolant Temperature | curve, 7 points of breakpoint byte + byte (breakpoints: temperature byte, °C) | RPM (low-cam rpm code) | Medium, carried from the P30 type |

**`0x68F5` High Engine Speed Flag Clear Speed vs Coolant Temperature**

Values: pairs (temperature byte, low-cam rpm code): speed below which flag 21Ah.2 is cleared. Breakpoints: coolant temperature. Carried from the table at 0x670F of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 59CA/2BE0: VCAL 0 with 0C1h, low byte of 292h; 08F9..0903 uses it as the threshold while 21Ah.2 is set. 21Ah.2 gates the MAP handling at 094F and the deceleration valve opening at 2E78; 30DB also compares 236h with it to pick a decay table. Used when 21Ah.0 is set; 672Bh replaces it otherwise (59C5).

**`0x6903` High Engine Speed Flag Set Speed vs Coolant Temperature**

Values: pairs (temperature byte, low-cam rpm code): speed above which flag 21Ah.2 is set. Breakpoints: coolant temperature. Carried from the table at 0x671D of the P30 type, whose code this was read from (the tables were paired by order, bytes 100%); the RAM addresses named are that ROM's.

Code: 2BE4 adds 0Eh to the table pointer (670Fh + 0Eh), VCAL 0 with 0C1h at 2BEA, stored as the high byte 293h at 2BEE; 08FC..0903 uses it as the threshold while 21Ah.2 is clear. The placeholder 'part 2' is this second curve.


## Breakpoints

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x7000` | MAP kPa Breakpoints | 10 bytes, rising | MAP kPa, byte x 0.36105 + 11.43 | Main map of the maps file |
| `0x700A` | MAP kPa Breakpoints (Low Cam) | 10 bytes, rising | MAP kPa, byte x 0.36105 + 11.43 | Main map of the maps file |
| `0x7014` | RPM Breakpoints (Low Cam) | 20 bytes, rising | as stored, low-cam rpm code (0 = 500 rpm, 64 = 1000, 128 = 2000, 192 = 4000) | Main map of the maps file |
| `0x7028` | RPM Breakpoints (High Cam) | 20 bytes, rising | RPM, byte x 35.2126 | Main map of the maps file |
| `0x703C` | EGR Valve Lift Target Map RPM Breakpoints | 20 bytes, rising | as stored, low-cam rpm code (0 = 500 rpm, 64 = 1000, 128 = 2000, 192 = 4000) | Main map of the maps file |

**`0x7000` MAP kPa Breakpoints**

The 10 steps of the MAP kPa axis of the main maps.

**`0x700A` MAP kPa Breakpoints (Low Cam)**

The 10 steps of the MAP kPa axis of the main maps.

**`0x7014` RPM Breakpoints (Low Cam)**

The 20 steps of the RPM axis of the main maps.

**`0x7028` RPM Breakpoints (High Cam)**

The 20 steps of the RPM axis of the main maps.

**`0x703C` EGR Valve Lift Target Map RPM Breakpoints**

The 20 steps of the RPM axis of the main maps.


## Unmapped Data

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x6C9C` | Ignition Dwell Battery Voltage Factor: Bytes 6C9C to 6C9D | 2 bytes | as stored | Leftover bytes of a named table |

**`0x6C9C` Ignition Dwell Battery Voltage Factor: Bytes 6C9C to 6C9D**

The part of this table that its layout does not account for, as stored.


## Unused Bytes

| Address | Item | Shape | Units | Confidence |
|---|---|---|---|---|
| `0x6116` | Unused Bytes 6116 to 611D | 8 bytes | as stored | Filler |
| `0x6437` | Unused Bytes 6437 to 643A | 4 bytes | as stored | Filler |
| `0x6DD4` | Unused Bytes 6DD4 to 6DD6 | 3 bytes | as stored | Filler |
| `0x6FF0` | Unused Bytes 6FF0 to 6FFF | 16 bytes | as stored | Filler |

**`0x6116` Unused Bytes 6116 to 611D**

Filler, all 00h: the layout found for the table at 0x6110 does not read these bytes.

**`0x6437` Unused Bytes 6437 to 643A**

Filler, all FFh, after what the named item at 0x641C shows.

**`0x6DD4` Unused Bytes 6DD4 to 6DD6**

Filler, all FFh: the layout found for the table at 0x6DCF does not read these bytes.

**`0x6FF0` Unused Bytes 6FF0 to 6FFF**

Filler, all FFh: the layout found for the table at 0x6FD0 does not read these bytes.


Back to [[Home]]. The other type: [[P30-type-tables]].
