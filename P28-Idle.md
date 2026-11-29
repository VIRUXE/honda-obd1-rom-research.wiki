The 61 tables of the category "Idle" in `obd1-p28.xdf`. All categories: [[P28 type tables|P28-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x6829` | [[P28 Idle Valve Base Opening vs Coolant Temp (Manual)|P28-Idle-Valve-Base-Opening-vs-Coolant-Temp-(Manual)]] | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6844` | [[P28 Idle Valve Base Opening vs Coolant Temp (Automatic)|P28-Idle-Valve-Base-Opening-vs-Coolant-Temp-(Automatic)]] | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x685F` | [[P28 Idle Valve Opening While Cranking vs Coolant (Manual)|P28-Idle-Valve-Opening-While-Cranking-vs-Coolant-(Manual)]] | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x687A` | [[P28 Idle Valve Opening While Cranking vs Coolant (Automatic)|P28-Idle-Valve-Opening-While-Cranking-vs-Coolant-(Automatic)]] | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6895` | [[P28 After-Start Idle Valve Base Opening vs Coolant (Manual)|P28-After-Start-Idle-Valve-Base-Opening-vs-Coolant-(Manual)]] | % (shown = stored / 163.83) | Medium, carried from the P30 type |
| `0x68B0` | [[P28 After-Start Idle Valve Base Opening vs Coolant (Automatic)|P28-After-Start-Idle-Valve-Base-Opening-vs-Coolant-(Automatic)]] | % (shown = stored / 163.83) | Medium, carried from the P30 type |
| `0x68CB` | [[P28 Idle Speed vs Coolant Temperature|P28-Idle-Speed-vs-Coolant-Temperature]] | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x68E0` | [[P28 Idle Speed vs Coolant Temperature (After Start)|P28-Idle-Speed-vs-Coolant-Temperature-(After-Start)]] | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x6911` | [[P28 Off-Idle Engine Speed vs Coolant, Lower (After Start)|P28-Off-Idle-Engine-Speed-vs-Coolant,-Lower-(After-Start)]] | RPM (low-cam rpm code) | Medium, carried from the P30 type |
| `0x691F` | [[P28 Off-Idle Engine Speed vs Coolant, Upper (After Start)|P28-Off-Idle-Engine-Speed-vs-Coolant,-Upper-(After-Start)]] | RPM (low-cam rpm code) | Medium, carried from the P30 type |
| `0x692D` | [[P28 Idle Feedback Small Error Limit vs Target (Below Target)|P28-Idle-Feedback-Small-Error-Limit-vs-Target-(Below-Target)]] | per column: Idle target (RPM): RPM; Error limit (µs per rev): µs per rev | High |
| `0x6949` | [[P28 Idle Feedback Small Error Limit vs Target (Above Target)|P28-Idle-Feedback-Small-Error-Limit-vs-Target-(Above-Target)]] | per column: Idle target (RPM): RPM; Error limit (µs per rev): µs per rev | High |
| `0x6965` | [[P28 Idle Feedback High Speed Error Threshold vs Idle Target|P28-Idle-Feedback-High-Speed-Error-Threshold-vs-Idle-Target]] | per column: Idle target (RPM): RPM; Error threshold (µs per rev): µs per rev | High |
| `0x6981` | [[P28 Idle Feedback Gains (Small RPM Error)|P28-Idle-Feedback-Gains-(Small-RPM-Error)]] | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) | High, carried from the P30 type |
| `0x6987` | [[P28 Idle Feedback Gains (Large RPM Error)|P28-Idle-Feedback-Gains-(Large-RPM-Error)]] | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) | High, carried from the P30 type |
| `0x698D` | [[P28 Idle Feedback Gains (After Start, RPM Above Target)|P28-Idle-Feedback-Gains-(After-Start,-RPM-Above-Target)]] | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) | Medium, carried from the P30 type |
| `0x6993` | [[P28 Idle Feedback Gains (Vehicle Moving or RPM High)|P28-Idle-Feedback-Gains-(Vehicle-Moving-or-RPM-High)]] | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) | Medium, carried from the P30 type |
| `0x6999` | [[P28 Idle Feedback Gains (Default)|P28-Idle-Feedback-Gains-(Default)]] | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) | Medium, carried from the P30 type |
| `0x699F` | [[P28 Idle Feedback Gains (After Brake Release)|P28-Idle-Feedback-Gains-(After-Brake-Release)]] | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) | Medium, carried from the P30 type |
| `0x69A5` | [[P28 Idle Valve Open-Loop Air Addition vs Intake Air Temp|P28-Idle-Valve-Open-Loop-Air-Addition-vs-Intake-Air-Temp]] | % (shown = stored / 163.83) | Medium |
| `0x69B7` | [[P28 Idle Valve Open-Loop Air Addition vs Intake Temp (A/C On)|P28-Idle-Valve-Open-Loop-Air-Addition-vs-Intake-Temp-(A-C-On)]] | % (shown = stored / 163.83) | Medium |
| `0x69C9` | [[P28 Idle Learning Vacuum Threshold Offset vs Barometer|P28-Idle-Learning-Vacuum-Threshold-Offset-vs-Barometer]] | kPa (shown = stored x 0.36105) | Medium, carried from the P30 type |
| `0x69CD` | [[P28 Idle Speed Drop Catch Speed vs Coolant Temperature|P28-Idle-Speed-Drop-Catch-Speed-vs-Coolant-Temperature]] | RPM (low-cam rpm code) | High, carried from the P30 type |
| `0x69DB` | [[P28 Idle Speed Drop Catch Minimum Drop Rate vs Coolant Temp|P28-Idle-Speed-Drop-Catch-Minimum-Drop-Rate-vs-Coolant-Temp]] | µs per rev over 3 samples (shown = stored x 32) | High, carried from the P30 type |
| `0x69F0` | [[P28 Idle Speed Drop Catch Window vs Coolant Temperature|P28-Idle-Speed-Drop-Catch-Window-vs-Coolant-Temperature]] | ms (shown = stored x 10.24) | Medium |
| `0x69FE` | [[P28 Idle Speed Drop Catch Gain vs Coolant Temperature|P28-Idle-Speed-Drop-Catch-Gain-vs-Coolant-Temperature]] | % per ms (shown = stored x 100 / 16383 / 0.032) | High |
| `0x6A0C` | [[P28 Idle Speed Drop Catch Gain vs Coolant Temp (A/C On)|P28-Idle-Speed-Drop-Catch-Gain-vs-Coolant-Temp-(A-C-On)]] | % per ms (shown = stored x 100 / 16383 / 0.032) | High |
| `0x6A1A` | [[P28 Alternator Load Speed Factor (ELD, Idle Target Low)|P28-Alternator-Load-Speed-Factor-(ELD,-Idle-Target-Low)]] | (shown = stored / 128) | High, carried from the P30 type |
| `0x6A26` | [[P28 Alternator Load Speed Factor (ELD, Idle Target Mid)|P28-Alternator-Load-Speed-Factor-(ELD,-Idle-Target-Mid)]] | (shown = stored / 128) | High, carried from the P30 type |
| `0x6A32` | [[P28 Alternator Load Speed Factor (ELD, Idle Target High)|P28-Alternator-Load-Speed-Factor-(ELD,-Idle-Target-High)]] | (shown = stored / 128) | High, carried from the P30 type |
| `0x6A3E` | [[P28 Alternator Load Speed Factor (No ELD, Idle Target Low)|P28-Alternator-Load-Speed-Factor-(No-ELD,-Idle-Target-Low)]] | (shown = stored / 128) | High, carried from the P30 type |
| `0x6A4A` | [[P28 Alternator Load Speed Factor (No ELD, Idle Target High)|P28-Alternator-Load-Speed-Factor-(No-ELD,-Idle-Target-High)]] | (shown = stored / 128) | High, carried from the P30 type |
| `0x6A56` | [[P28 Idle Valve Alternator Load Addition (ELD, Target Low)|P28-Idle-Valve-Alternator-Load-Addition-(ELD,-Target-Low)]] | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6A68` | [[P28 Idle Valve Alternator Load Addition (ELD, Target Mid)|P28-Idle-Valve-Alternator-Load-Addition-(ELD,-Target-Mid)]] | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6A7A` | [[P28 Idle Valve Alternator Load Addition (ELD, Target High)|P28-Idle-Valve-Alternator-Load-Addition-(ELD,-Target-High)]] | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6A8C` | [[P28 Idle Valve Alternator Load Addition (No ELD, Target Low)|P28-Idle-Valve-Alternator-Load-Addition-(No-ELD,-Target-Low)]] | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6A9E` | [[P28 Idle Valve Alternator Load Addition (No ELD, Target High)|P28-Idle-Valve-Alternator-Load-Addition-(No-ELD,-Target-High)]] | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6AB0` | [[P28 Idle Valve Alternator Load Addition Coolant Factor|P28-Idle-Valve-Alternator-Load-Addition-Coolant-Factor]] | (shown = stored / 128) | High |
| `0x6ABA` | [[P28 Idle Valve A/C Addition vs Intake Air Temp (Automatic)|P28-Idle-Valve-A-C-Addition-vs-Intake-Air-Temp-(Automatic)]] | % (shown = stored / 163.83) | High |
| `0x6AC9` | [[P28 Idle Valve A/C Addition vs Intake Air Temp (Manual)|P28-Idle-Valve-A-C-Addition-vs-Intake-Air-Temp-(Manual)]] | % (shown = stored / 163.83) | High |
| `0x6AD8` | [[P28 Idle Valve A/C Addition Speed Factor|P28-Idle-Valve-A-C-Addition-Speed-Factor]] | (shown = stored / 128) | High |
| `0x6B11` | [[P28 Dashpot Step vs Throttle Closing Rate (Automatic)|P28-Dashpot-Step-vs-Throttle-Closing-Rate-(Automatic)]] | % (shown = stored / 163.83) | Medium, carried from the P30 type |
| `0x6B17` | [[P28 Dashpot Step vs Throttle Closing Rate (Manual)|P28-Dashpot-Step-vs-Throttle-Closing-Rate-(Manual)]] | % (shown = stored / 163.83) | Medium, carried from the P30 type |
| `0x6B1D` | [[P28 Dashpot Maximum Opening vs Engine Speed|P28-Dashpot-Maximum-Opening-vs-Engine-Speed]] | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6B2C` | [[P28 Dashpot Minimum Opening vs Engine Speed (Manual)|P28-Dashpot-Minimum-Opening-vs-Engine-Speed-(Manual)]] | % (shown = stored / 163.83) | High |
| `0x6B3B` | [[P28 Dashpot Minimum Opening vs Engine Speed (Manual, A/C On)|P28-Dashpot-Minimum-Opening-vs-Engine-Speed-(Manual,-A-C-On)]] | % (shown = stored / 163.83) | High |
| `0x6B4A` | [[P28 Idle Valve Opening on Deceleration vs Speed (High Cam)|P28-Idle-Valve-Opening-on-Deceleration-vs-Speed-(High-Cam)]] | % (shown = stored / 163.83) | Medium |
| `0x6B62` | [[P28 Idle Valve Opening on Deceleration vs Speed (Low Cam)|P28-Idle-Valve-Opening-on-Deceleration-vs-Speed-(Low-Cam)]] | % (shown = stored / 163.83) | Medium, carried from the P30 type |
| `0x6B7A` | [[P28 Idle Valve After-Start Air vs Coolant Temperature|P28-Idle-Valve-After-Start-Air-vs-Coolant-Temperature]] | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6B8C` | [[P28 Idle Valve After-Start Air Decay Step (Fast)|P28-Idle-Valve-After-Start-Air-Decay-Step-(Fast)]] | % per firing (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6B9E` | [[P28 Idle Valve After-Start Air Decay Step (Slow)|P28-Idle-Valve-After-Start-Air-Decay-Step-(Slow)]] | % per firing (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6BB0` | [[P28 Idle Valve Air Addition vs Intake Air Temperature|P28-Idle-Valve-Air-Addition-vs-Intake-Air-Temperature]] | % (shown = stored / 163.83) | Medium |
| `0x6BC2` | [[P28 Idle Valve Barometric Correction Factor|P28-Idle-Valve-Barometric-Correction-Factor]] | (shown = stored / 128) | High, carried from the P30 type |
| `0x6BC6` | [[P28 Idle Valve Altitude Air Reference vs Coolant (Manual)|P28-Idle-Valve-Altitude-Air-Reference-vs-Coolant-(Manual)]] | % (shown = stored / 163.83) | Medium, carried from the P30 type |
| `0x6BE1` | [[P28 Idle Valve Altitude Air Reference vs Coolant (Automatic)|P28-Idle-Valve-Altitude-Air-Reference-vs-Coolant-(Automatic)]] | % (shown = stored / 163.83) | Medium, carried from the P30 type |
| `0x6BFC` | [[P28 Idle Valve Target Current vs Valve Command|P28-Idle-Valve-Target-Current-vs-Valve-Command]] | per column: Valve command (%): %; Target current (V at the sense input): V | High, carried from the P30 type |
| `0x6C1C` | [[P28 Idle Valve Current Sense Scale vs PWM On-Time|P28-Idle-Valve-Current-Sense-Scale-vs-PWM-On-Time]] | per column: On-time (µs): µs; Factor: stored/32768 | High, carried from the P30 type |
| `0x6CFC` | [[P28 Idle Ignition Correction vs Speed Error (Below Target)|P28-Idle-Ignition-Correction-vs-Speed-Error-(Below-Target)]] | per column: Speed error (µs per rev): µs per rev; Correction (degrees): ° | High, carried from the P30 type |
| `0x6D0C` | [[P28 Idle Ignition Correction vs Speed Error (Above Target)|P28-Idle-Ignition-Correction-vs-Speed-Error-(Above-Target)]] | per column: Speed error (µs per rev): µs per rev; Correction (degrees): ° | High, carried from the P30 type |
| `0x794D` | [[P28 Dashpot Step Gear Factor (Manual)|P28-Dashpot-Step-Gear-Factor-(Manual)]] | (shown = stored / 128) | Hand-named, read from the code |
| `0x7E11` | [[P28 Idle Valve Base Opening Addition vs Coolant|P28-Idle-Valve-Base-Opening-Addition-vs-Coolant]] | % (shown = stored / 163.83) | Hand-named, read from the code |
