The 31 tables of the category "Ignition Corrections" in `obd1-p28.xdf`. All categories: [[P28 type tables|P28-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x6706` | [[P28 Torque Reduction Ignition Retard vs RPM (Knock Retard up to 7Fh)|P28-Torque-Reduction-Ignition-Retard-vs-RPM-(Knock-Retard-up-to-7Fh)]] | ° (shown = stored / 4) | Medium |
| `0x6732` | [[P28 Torque Reduction Ignition Retard vs RPM (Knock Retard Above 7Fh)|P28-Torque-Reduction-Ignition-Retard-vs-RPM-(Knock-Retard-Above-7Fh)]] | ° (shown = stored / 4) | Medium |
| `0x675E` | [[P28 Torque Reduction Ignition Retard vs RPM (Stage 2) (Knock Retard up to 7Fh)|P28-Torque-Reduction-Ignition-Retard-vs-RPM-(Stage-2)-(Knock-Retard-up-to-7Fh)]] | ° (shown = stored / 4) | Medium |
| `0x678A` | [[P28 Torque Reduction Ignition Retard vs RPM (Stage 2) (Knock Retard Above 7Fh)|P28-Torque-Reduction-Ignition-Retard-vs-RPM-(Stage-2)-(Knock-Retard-Above-7Fh)]] | ° (shown = stored / 4) | Medium |
| `0x67D1` | [[P28 Torque Reduction Base Ignition vs RPM (High Cam)|P28-Torque-Reduction-Base-Ignition-vs-RPM-(High-Cam)]] | ° BTDC (shown = stored x 0.25 - 6) | Medium, carried from the P30 type |
| `0x67FD` | [[P28 Torque Reduction Base Ignition vs RPM (Low Cam)|P28-Torque-Reduction-Base-Ignition-vs-RPM-(Low-Cam)]] | ° BTDC (shown = stored x 0.25 - 6) | Medium, carried from the P30 type |
| `0x6C7A` | [[P28 Ignition Dwell vs RPM|P28-Ignition-Dwell-vs-RPM]] | ° crank (shown = stored x 45 / 64) | High, carried from the P30 type |
| `0x6C8A` | [[P28 Ignition Dwell Battery Voltage Factor|P28-Ignition-Dwell-Battery-Voltage-Factor]] | x (shown = stored / 64) | High, carried from the P30 type |
| `0x6C9E` | [[P28 Ignition Delay Compensation Advance vs RPM|P28-Ignition-Delay-Compensation-Advance-vs-RPM]] | ° (shown = stored / 4) | High, carried from the P30 type |
| `0x6CAC` | [[P28 Part Load Ignition Retard vs Coolant Temperature|P28-Part-Load-Ignition-Retard-vs-Coolant-Temperature]] | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6CB8` | [[P28 Part Load Ignition Retard MAP Fade Points|P28-Part-Load-Ignition-Retard-MAP-Fade-Points]] | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x6CBA` | [[P28 Cold Engine Ignition Advance (Light Load)|P28-Cold-Engine-Ignition-Advance-(Light-Load)]] | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6CC8` | [[P28 Cold Engine Ignition Advance (High Load)|P28-Cold-Engine-Ignition-Advance-(High-Load)]] | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6CD6` | [[P28 Ignition Temperature Correction MAP Blend Points|P28-Ignition-Temperature-Correction-MAP-Blend-Points]] | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x6CDA` | [[P28 Hot Engine Ignition Retard (Light Load)|P28-Hot-Engine-Ignition-Retard-(Light-Load)]] | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6CE6` | [[P28 Hot Engine Ignition Retard (High Load)|P28-Hot-Engine-Ignition-Retard-(High-Load)]] | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6CF2` | [[P28 Hot Intake Air Ignition Retard|P28-Hot-Intake-Air-Ignition-Retard]] | ° (shown = stored / 4) | Hand-named, read from the code |
| `0x6D1C` | [[P28 Minimum Ignition Advance (High Cam)|P28-Minimum-Ignition-Advance-(High-Cam)]] | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x6D30` | [[P28 Minimum Ignition Advance (High Cam, Torque Reduction)|P28-Minimum-Ignition-Advance-(High-Cam,-Torque-Reduction)]] | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x6D44` | [[P28 Minimum Ignition Advance (Low Cam)|P28-Minimum-Ignition-Advance-(Low-Cam)]] | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x6D58` | [[P28 Minimum Ignition Advance (Low Cam, Torque Reduction)|P28-Minimum-Ignition-Advance-(Low-Cam,-Torque-Reduction)]] | ° BTDC (shown = cell x 0.25 - 6) | Hand-named, read from the code |
| `0x6D6C` | [[P28 Open-Loop Ignition Advance vs RPM|P28-Open-Loop-Ignition-Advance-vs-RPM]] | ° (shown = stored / 4) | Medium, carried from the P30 type |
| `0x6D78` | [[P28 Open-Loop Ignition Advance vs RPM (Sustained Load)|P28-Open-Loop-Ignition-Advance-vs-RPM-(Sustained-Load)]] | ° (shown = stored / 4) | Medium, carried from the P30 type |
| `0x6D84` | [[P28 Tip-In Ignition Retard Throttle Limit vs Engine Speed|P28-Tip-In-Ignition-Retard-Throttle-Limit-vs-Engine-Speed]] | V (shown = stored x 5 / 256) | Medium, carried from the P30 type |
| `0x6D92` | [[P28 Tip-In Ignition Retard vs Engine Speed|P28-Tip-In-Ignition-Retard-vs-Engine-Speed]] | ° (shown = stored / 4) | Medium |
| `0x6DA5` | [[P28 Tip-In Ignition Retard Throttle Factor|P28-Tip-In-Ignition-Retard-Throttle-Factor]] | (shown = stored / 128) | High |
| `0x6DB1` | [[P28 High Vacuum Ignition Retard vs RPM|P28-High-Vacuum-Ignition-Retard-vs-RPM]] | ° (shown = stored / 4) | Medium, carried from the P30 type |
| `0x6DF0` | [[P28 Knock Control Failsafe Retard (High Cam)|P28-Knock-Control-Failsafe-Retard-(High-Cam)]] | ° (shown = cell x 0.25) | Hand-named, read from the code |
| `0x6E04` | [[P28 Knock Control Failsafe Retard (Low Cam)|P28-Knock-Control-Failsafe-Retard-(Low-Cam)]] | ° (shown = cell x 0.25) | Hand-named, read from the code |
| `0x7CB8` | [[P28 A/T Throttle Ignition Advance Enable|P28-A-T-Throttle-Ignition-Advance-Enable]] | on / off | Hand-named, read from the code |
| `0x7CB9` | [[P28 A/T Throttle Ignition Advance vs Throttle Position|P28-A-T-Throttle-Ignition-Advance-vs-Throttle-Position]] | ° (shown = stored / 4) | Hand-named, read from the code |
