The 5 tables of the category "Breakpoints" in `obd1-p28.xdf`. All categories: [[P28 type tables|P28-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x7000` | [[P28 MAP kPa Breakpoints|P28-MAP-kPa-Breakpoints]] | MAP kPa, byte x 0.36105 + 11.43 | Main map of the maps file |
| `0x700A` | [[P28 MAP kPa Breakpoints (Low Cam)|P28-MAP-kPa-Breakpoints-(Low-Cam)]] | MAP kPa, byte x 0.36105 + 11.43 | Main map of the maps file |
| `0x7014` | [[P28 RPM Breakpoints (Low Cam)|P28-RPM-Breakpoints-(Low-Cam)]] | as stored, low-cam rpm code (0 = 500 rpm, 64 = 1000, 128 = 2000, 192 = 4000) | Main map of the maps file |
| `0x7028` | [[P28 RPM Breakpoints (High Cam)|P28-RPM-Breakpoints-(High-Cam)]] | RPM, byte x 35.2126 | Main map of the maps file |
| `0x703C` | [[P28 EGR Valve Lift Target Map RPM Breakpoints|P28-EGR-Valve-Lift-Target-Map-RPM-Breakpoints]] | as stored, low-cam rpm code (0 = 500 rpm, 64 = 1000, 128 = 2000, 192 = 4000) | Main map of the maps file |
