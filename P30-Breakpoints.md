The 3 tables of the category "Breakpoints" in `obd1-p30.xdf`. All categories: [[P30 type tables|P30-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x7000` | [[P30 MAP kPa Breakpoints|P30-MAP-kPa-Breakpoints]] | MAP kPa, byte x 0.36105 + 11.43 | Main map of the maps file |
| `0x700A` | [[P30 RPM Breakpoints (Low Cam)|P30-RPM-Breakpoints-(Low-Cam)]] | as stored, low-cam rpm code (0 = 500 rpm, 64 = 1000, 128 = 2000, 192 = 4000) | Main map of the maps file |
| `0x701E` | [[P30 RPM Breakpoints (High Cam)|P30-RPM-Breakpoints-(High-Cam)]] | RPM, byte x 35.2126 | Main map of the maps file |
