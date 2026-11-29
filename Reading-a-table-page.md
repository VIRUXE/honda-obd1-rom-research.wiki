Each table of the two definitions has a page of its own, named after the firmware type and the table ("P30 Fuel Map (Low Cam)"). The pages are made by `wiki_tables.py` in the repository from the definition files, so they say what those files say and nothing more; do not edit them here, change the definition files and run the script again.

- **Address**: where the table starts in the ROM image. Words (two bytes) are stored low byte first.
- **Shape**: how the bytes are laid out. A curve is a list of entries, each a breakpoint byte followed by its value; the breakpoints fall from `FF` to `00`.
- **Units**: what TunerPro shows, and the equation from the stored number. [[Encodings]] and [[Units and clocks|Units-and-clocks]] explain the scales.
- **How sure**: High (identified from the code), Medium (part of the reading is inferred) or Low (the evidence is weak), from the names file. "Hand-named" tables were each read from the code. "Carried from the P30 type" means the name was carried over from the paired table of the other ROM; see [[Status and limits|Status-and-limits]].
- **In the code**: the trace in the code that the name rests on. Addresses with an `h` are RAM; four-digit addresses are instructions of the listing. For a name carried to the P28 type, the trace is that of the P30-type code it was read from.
- **In the emulator** (P30 type): what changed when the table was changed in the emulator survey, or that the code never read it. See [[Emulator method|Emulator-method]].
- **The same table in the other firmware type**: a link when the other definition has a table of the same name.
