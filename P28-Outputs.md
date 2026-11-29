The 5 tables of the category "Outputs" in `obd1-p28.xdf`. All categories: [[P28 type tables|P28-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x60F9` | [[P28 Fan Output Coolant Temperature Control Disable|P28-Fan-Output-Coolant-Temperature-Control-Disable]] | on / off | Low |
| `0x6535` | [[P28 EGR Command Scaling by Analog Input|P28-EGR-Command-Scaling-by-Analog-Input]] | (shown = stored / 128) | Low, carried from the P30 type |
| `0x653A` | [[P28 EGR Map Switch-On Delay vs MAP|P28-EGR-Map-Switch-On-Delay-vs-MAP]] | as stored (firings) | Medium, carried from the P30 type |
| `0x653E` | [[P28 EGR Map Switch-Off Delay vs MAP|P28-EGR-Map-Switch-Off-Delay-vs-MAP]] | as stored (firings) | Medium, carried from the P30 type |
| `0x76E0` | [[P28 EGR Valve Lift Target Map|P28-EGR-Valve-Lift-Target-Map]] | (shown = cell x 1) | Hand-named, read from the code |
