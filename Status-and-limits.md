# Status and limits

This page says what is done, how sure each part is, and what has not been checked. The state is that of 2026-11-29.

## What is done

**Every byte of both calibration areas is shown under a name.**

| | P30 type (230) | P28 type (304) |
|---|---|---|
| Calibration area | `0x6000` to `0x7649` | `0x60E5` to `0x77A7` |
| Items in the definition | 273 | 299 |
| Of which among the instructions, outside the calibration area | 17 | 11 |
| Lines in the names file | 186 | 226 |

`make_xdf.py` checks that no address of the calibration area is left out (`covered`). What is still shown as plain bytes is named too: code-side data (fault tables, injection phase tables, the data link's identification bytes), the whole 6-byte rev limit entries, and filler.

## How sure the names are

Each line of a names file is graded by how much of it rests on the code:

| Confidence | Means | P30 type | P28 type |
|---|---|---|---|
| High | identified from the code | 97 | 119 |
| Medium | part of the reading is inferred | 84 | 102 |
| Low | the evidence is weak | 5 | 5 |

These counts are of the names files. The hand-named items of the extra files (rev limits, VTEC, the main corrections, switches, the extra maps) are not in these counts. Each of them was read from the code. In TunerPro, each description says "Identified", "Probable" or "Uncertain". The reference pages ([[P30-type-tables]], [[P28-type-tables]]) show the grade of every entry.

### How the P28-type names were made

The P28 type's names came in two steps:

1. **Carried over from the P30 type.** Each table was paired with a table of the 230 ROM by code, order and bytes. A name was carried only over a sure pairing that no other sure pairing claimed: 145 names. In the current names file, 143 lines carry the remark "Carried from the table at ... of the P30 type". For these, the evidence text is that of the P30-type code, and the RAM addresses in it are that ROM's.
2. **Read from the 304's own code:** the other 81.

A carried name is only as good as its pairing. Some pairings have already been found wrong from the code and corrected:

- three sure pairings that pointed at one table;
- several doubtful ones (`0x600D`, `0x6050`, `0x6146`, `0x6013`);
- the "zero filler" that is really the second closed-loop set;
- the ignition temperature curves;
- the idle curves.

## What the emulator has and has not checked

**P30 type.** Every item was changed in turn over four drives, and ten set-ups were profiled ([[Emulator method|Emulator-method]]). Those left 27 entries (24 tables, with parts and filler) that the code never read. A second round of set-ups (`build/emu/cover` in the repository) reached 25 of them: several of this ROM's features are switched off not only by option bytes but by thresholds written into the code, so each set-up changes those too.

| Set-up | What it switches on | Tables now read |
|---|---|---|
| EGR | option 6009h, the automatic gearbox strap (216h.3), and the EGR thresholds in the code opened | `0x641C`, `0x6420`, `0x6417`, `0x71D6`, `0x73DE`, `0x75DC` |
| EGR test command | the same, with the test command forced in the code | `0x640B` |
| Torque reduction | the request input (216h.5), level 1 and level 2, and with the knock failsafe | `0x656E`, `0x659A`, `0x6548`, `0x65C6`, `0x65E1`, `0x660D` |
| Knock failsafe | knock control on with no knock board (fault code 24), above about 7320 rpm | `0x6B34`, `0x6B48`, `0x616A`, `0x6176` |
| No-ELD strap | option 600Fh, so 217h.6 is clear | `0x67D2`, `0x67DE`, `0x6820`, `0x6832` |
| Stall test | automatic, brake on, in gear, part throttle | `0x6B07` |
| Coolant fault | the coolant sensor reading out of range while cranking | `0x6B1F` |
| Plain start-up | (read by the copy loop at `0x2511` through another label) | `0x6C5C` |

What this corrected: the knock enrichment multipliers switch on at a retard of 15h (5.25 degrees) and off below 0Ch, not at 0Ch; the knock failsafe tables act only above about 7320 rpm; the EGR fuel map has its own multiplier row, all 00, so it gives no fuel until that row is set; the EGR ignition map is also used while fault 213h.3 is stored; the EGR lift target map is in volts above the closed position.

The serial link's address list (`0x6B56`, `0x6B5C`) is read only when a tester asks for data. Since hondaecu-cli models the serial port, a drive can send that request: [20h, 05h, first entry, count, checksum] at 9470 bps, and ROM 230 answers with exactly the RAM bytes the list names. With that, no P30 table is unread; only `0x6556`, filler that nothing addresses, is never touched.

A table that is reached only through another table's address (an index added to a base) can look "never read" in the profiles even when it is read ([[Emulator-method]]).

Other tables were read only in some set-ups, for example only in test mode. Their emulator sentences on [[P30-type-tables]] say so.

**P28 type.** Every item was changed in turn over the same four drives as the P30 type's, and the drives were profiled. That left 52 items unread; coverage set-ups (`build/emu/cover-p28`) reach all 52: test mode for the option bytes, EGR, lock-up slip, the A/C, no ELD, the shift-up indicator, the knock failsafe, a stall test, coolant and idle valve faults, cylinder trim, the speed limiter and a serial tester request for the address list. Torque reduction needs port pin P4.6 low at `0x4E29`, and the P28 board holds it high (pull-up R93), so no stock board reaches it; set-ups that bypass that one check in the code (named so in the notes) show what its nine tables do. The two A/T torque reduction tables (`0x66BE`, `0x66C6`) belong to an automatic gearbox controller that signals shifts on the D4 and D3 lines; with hondaecu-cli's gearbox model (the `shift` drive setting), the option byte at `0x7BA6` on and the closed arming test opened in the code, they are read in every shift. So every P28 item is now reached. Compared table by table with the P30 type, no name carried from it is contradicted.

## Items still shown as stored

Some items have no conversion yet, so TunerPro shows the stored number. About 27 per type have no physical unit at all: fault tables, bit masks, filler, identification bytes, the serial link's address list, RAM start-up values, the crank-position tables, and the whole six-byte rev limit entries. Most of the rest are steps per pass, delays counted in passes, gains and thresholds. They stay "per pass" until it is known which part of the code makes the pass and how often it runs ([[Encodings]], "Clocks").

- At first 86 such items in the P30 type and 89 in the P28 type had no unit. Units traced through the code and measured in the emulator leave 22 and 23, all of which have no physical unit (fault tables, bit masks, filler, identification bytes, address lists, start-up values, whole rev-limit entries) or must stay as stored (the low-cam rpm breakpoints, which TunerPro cannot store through their scale). See [[Units and clocks|Units-and-clocks]].
- `unit_hints.py` gives a clock for each read of the P30-type items without a unit: 17 per firing, 27 background loop, 2 per crank tooth, 3 fixed timer, 19 not run in any profiled set-up, 14 unclear. The clock of the read is not always the clock of the use, so these are hints.

## Other limits

- **Other ROMs.** The fingerprint of the maps files covers the code of the main maps only. Every other address was found and checked on `P28-230.bin` and `304stock.bin` alone. Other ROMs of the same type may differ.
- **Leftover bytes.** One run of bytes in each type belongs to a named table but is not explained by the table's layout. It is shown as stored under "Unmapped Data": `0x6A08` to `0x6A19` (18 bytes, P30 type) and `0x6C9C` to `0x6C9D` (2 bytes, P28 type), both part of the table "Ignition Dwell Battery Voltage Factor".
- **Option bytes.** The pgmfi.org wiki names 12 of the P30 type's 28 option bytes. The rest are shown as bytes.
- **Code changes.** The pgmfi.org wiki lists some code changes (the checksum jump at `0x2855`, error removals). They are not in the definition.
- **Low-cam rpm breakpoints** are shown as stored (0 to 255), because their scale is not a straight line ([[Encodings]]).
- **The emulator's inputs.** Its MAP sensor is a 2.5 bar one, and the ROM's coolant value does not follow its 3-second "cold idle" stage. Clock rates come from its model of the processor's timing, not from a car.
- **Uncertain readings** are marked in the names files: for example the RAM byte `0B6h` used by the rev limit entries "looks like the road-speed pulse period (not proven here)".
