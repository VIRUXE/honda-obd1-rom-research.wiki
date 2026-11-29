The 30 tables of the category "Ignition Corrections" in `obd1-p30.xdf`. All categories: [[P30 type tables|P30-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x5869` | [[P30 Torque Reduction Ignition Retard vs RPM (Stage 2, Flag 223h.4 Clear)|P30-Torque-Reduction-Ignition-Retard-vs-RPM-(Stage-2,-Flag-223h.4-Clear)]] | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x5895` | [[P30 Torque Reduction Ignition Retard vs RPM (Stage 2, Flag 223h.4 Set)|P30-Torque-Reduction-Ignition-Retard-vs-RPM-(Stage-2,-Flag-223h.4-Set)]] | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x58E6` | [[P30 Minimum Ignition Advance (Low Cam)|P30-Minimum-Ignition-Advance-(Low-Cam)]] | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x58FA` | [[P30 Minimum Ignition Advance (Low Cam, Torque Reduction)|P30-Minimum-Ignition-Advance-(Low-Cam,-Torque-Reduction)]] | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x5B2E` | [[P30 Tip-In Ignition Retard Hold Count by Gear|P30-Tip-In-Ignition-Retard-Hold-Count-by-Gear]] | as stored (firings) | Hand-named, read from the code |
| `0x5B34` | [[P30 Tip-In Ignition Retard Throttle Factor|P30-Tip-In-Ignition-Retard-Throttle-Factor]] | (shown = stored / 128) | Hand-named, read from the code |
| `0x656E` | [[P30 Torque Reduction Ignition Retard vs RPM (Flag 223h.4 Clear)|P30-Torque-Reduction-Ignition-Retard-vs-RPM-(Flag-223h.4-Clear)]] | ° (shown = stored / 4) | Medium |
| `0x659A` | [[P30 Torque Reduction Ignition Retard vs RPM (Flag 223h.4 Set)|P30-Torque-Reduction-Ignition-Retard-vs-RPM-(Flag-223h.4-Set)]] | ° (shown = stored / 4) | Medium |
| `0x65E1` | [[P30 Torque Reduction Base Ignition vs RPM (High Cam)|P30-Torque-Reduction-Base-Ignition-vs-RPM-(High-Cam)]] | ° BTDC (shown = stored x 0.25 - 6) | Medium |
| `0x660D` | [[P30 Torque Reduction Base Ignition vs RPM (Low Cam)|P30-Torque-Reduction-Base-Ignition-vs-RPM-(Low-Cam)]] | ° BTDC (shown = stored x 0.25 - 6) | Medium |
| `0x69E6` | [[P30 Ignition Dwell vs RPM|P30-Ignition-Dwell-vs-RPM]] | ° crank (shown = stored x 45 / 64) | High |
| `0x69F6` | [[P30 Ignition Dwell Battery Voltage Factor|P30-Ignition-Dwell-Battery-Voltage-Factor]] | x (shown = stored / 64) | High |
| `0x6A1A` | [[P30 Ignition Delay Compensation Advance vs RPM|P30-Ignition-Delay-Compensation-Advance-vs-RPM]] | ° (shown = stored / 4) | High |
| `0x6A28` | [[P30 Part Load Ignition Retard vs Coolant Temperature|P30-Part-Load-Ignition-Retard-vs-Coolant-Temperature]] | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6A34` | [[P30 Part Load Ignition Retard MAP Fade Points|P30-Part-Load-Ignition-Retard-MAP-Fade-Points]] | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x6A37` | [[P30 Cold Engine Ignition Advance (Light Load)|P30-Cold-Engine-Ignition-Advance-(Light-Load)]] | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6A45` | [[P30 Cold Engine Ignition Advance (High Load)|P30-Cold-Engine-Ignition-Advance-(High-Load)]] | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6A53` | [[P30 Ignition Temperature Correction MAP Blend Points|P30-Ignition-Temperature-Correction-MAP-Blend-Points]] | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x6A57` | [[P30 Hot Engine Ignition Retard (Light Load)|P30-Hot-Engine-Ignition-Retard-(Light-Load)]] | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6A63` | [[P30 Hot Engine Ignition Retard (High Load)|P30-Hot-Engine-Ignition-Retard-(High-Load)]] | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6A6F` | [[P30 Hot Intake Air Ignition Retard|P30-Hot-Intake-Air-Ignition-Retard]] | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6A99` | [[P30 Minimum Ignition Advance (High Cam)|P30-Minimum-Ignition-Advance-(High-Cam)]] | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x6AAD` | [[P30 Minimum Ignition Advance (High Cam, Torque Reduction)|P30-Minimum-Ignition-Advance-(High-Cam,-Torque-Reduction)]] | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x6AC1` | [[P30 Open-Loop Ignition Advance vs RPM|P30-Open-Loop-Ignition-Advance-vs-RPM]] | ° (shown = stored / 4) | Medium |
| `0x6ACD` | [[P30 Open-Loop Ignition Advance vs RPM (Sustained Load)|P30-Open-Loop-Ignition-Advance-vs-RPM-(Sustained-Load)]] | ° (shown = stored / 4) | Medium |
| `0x6AD9` | [[P30 Tip-In Ignition Retard Throttle Limit vs Engine Speed|P30-Tip-In-Ignition-Retard-Throttle-Limit-vs-Engine-Speed]] | V (shown = stored x 5 / 256) | Medium |
| `0x6AE7` | [[P30 Tip-In Ignition Retard vs Engine Speed|P30-Tip-In-Ignition-Retard-vs-Engine-Speed]] | ° (shown = stored / 4) | Medium |
| `0x6AF5` | [[P30 High Vacuum Ignition Retard vs RPM|P30-High-Vacuum-Ignition-Retard-vs-RPM]] | ° (shown = stored / 4) | Medium |
| `0x6B34` | [[P30 Knock Control Failsafe Retard (High Cam)|P30-Knock-Control-Failsafe-Retard-(High-Cam)]] | ° (shown = cell x 0.25) | Hand-named, read from the code |
| `0x6B48` | [[P30 Knock Control Failsafe Retard (Low Cam)|P30-Knock-Control-Failsafe-Retard-(Low-Cam)]] | ° (shown = cell x 0.25) | Hand-named, read from the code |
