The 58 tables of the category "Idle" in `obd1-p30.xdf`. All categories: [[P30 type tables|P30-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x5D4C` | [[P30 Idle Feedback Small Error Limit vs Target (Below Target)|P30-Idle-Feedback-Small-Error-Limit-vs-Target-(Below-Target)]] | per column: Idle target (RPM): RPM; Error limit (µs per rev): µs per rev | Hand-named, read from the code |
| `0x5D68` | [[P30 Idle Feedback Small Error Limit vs Target (Above Target)|P30-Idle-Feedback-Small-Error-Limit-vs-Target-(Above-Target)]] | per column: Idle target (RPM): RPM; Error limit (µs per rev): µs per rev | Hand-named, read from the code |
| `0x5D8F` | [[P30 Idle Feedback High Speed Error Threshold vs Idle Target|P30-Idle-Feedback-High-Speed-Error-Threshold-vs-Idle-Target]] | per column: Idle target (RPM): RPM; Error threshold (µs per rev): µs per rev | Hand-named, read from the code |
| `0x5DFC` | [[P30 Idle Valve Open-Loop Air Addition vs Intake Air Temp|P30-Idle-Valve-Open-Loop-Air-Addition-vs-Intake-Air-Temp]] | % (shown = stored / 163.83) | Hand-named, read from the code |
| `0x5E3E` | [[P30 Idle Valve Alternator Load Addition Coolant Factor|P30-Idle-Valve-Alternator-Load-Addition-Coolant-Factor]] | (shown = stored / 128) | Hand-named, read from the code |
| `0x6639` | [[P30 Idle Control Switch Thresholds (Alternator FR Signal)|P30-Idle-Control-Switch-Thresholds-(Alternator-FR-Signal)]] | V (shown = stored x 5 / 256) | High |
| `0x663B` | [[P30 Idle Control Switch Thresholds (Engine Speed)|P30-Idle-Control-Switch-Thresholds-(Engine-Speed)]] | RPM (low-cam rpm code) | High |
| `0x663F` | [[P30 Idle Control Switch Thresholds (Electrical Load)|P30-Idle-Control-Switch-Thresholds-(Electrical-Load)]] | V (shown = stored x 5 / 256) | High |
| `0x6643` | [[P30 Idle Valve Base Opening vs Coolant Temp (Manual)|P30-Idle-Valve-Base-Opening-vs-Coolant-Temp-(Manual)]] | % (shown = stored / 163.83) | High |
| `0x665E` | [[P30 Idle Valve Base Opening vs Coolant Temp (Automatic)|P30-Idle-Valve-Base-Opening-vs-Coolant-Temp-(Automatic)]] | % (shown = stored / 163.83) | High |
| `0x6679` | [[P30 Idle Valve Opening While Cranking vs Coolant (Manual)|P30-Idle-Valve-Opening-While-Cranking-vs-Coolant-(Manual)]] | % (shown = stored / 163.83) | High |
| `0x6694` | [[P30 Idle Valve Opening While Cranking vs Coolant (Automatic)|P30-Idle-Valve-Opening-While-Cranking-vs-Coolant-(Automatic)]] | % (shown = stored / 163.83) | High |
| `0x66AF` | [[P30 After-Start Idle Valve Base Opening vs Coolant (Manual)|P30-After-Start-Idle-Valve-Base-Opening-vs-Coolant-(Manual)]] | % (shown = stored / 163.83) | Medium |
| `0x66CA` | [[P30 After-Start Idle Valve Base Opening vs Coolant (Automatic)|P30-After-Start-Idle-Valve-Base-Opening-vs-Coolant-(Automatic)]] | % (shown = stored / 163.83) | Medium |
| `0x66E5` | [[P30 Idle Speed vs Coolant Temperature|P30-Idle-Speed-vs-Coolant-Temperature]] | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x66FA` | [[P30 Idle Speed vs Coolant Temperature (After Start)|P30-Idle-Speed-vs-Coolant-Temperature-(After-Start)]] | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x672B` | [[P30 Off-Idle Engine Speed vs Coolant, Lower (After Start)|P30-Off-Idle-Engine-Speed-vs-Coolant,-Lower-(After-Start)]] | RPM (low-cam rpm code) | Medium |
| `0x6739` | [[P30 Off-Idle Engine Speed vs Coolant, Upper (After Start)|P30-Off-Idle-Engine-Speed-vs-Coolant,-Upper-(After-Start)]] | RPM (low-cam rpm code) | Medium |
| `0x6747` | [[P30 Idle Feedback Gains (Small RPM Error)|P30-Idle-Feedback-Gains-(Small-RPM-Error)]] | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) | High |
| `0x674D` | [[P30 Idle Feedback Gains (Large RPM Error)|P30-Idle-Feedback-Gains-(Large-RPM-Error)]] | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) | High |
| `0x6753` | [[P30 Idle Feedback Gains (After Start, RPM Above Target)|P30-Idle-Feedback-Gains-(After-Start,-RPM-Above-Target)]] | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) | Medium |
| `0x6759` | [[P30 Idle Feedback Gains (Vehicle Moving or RPM High)|P30-Idle-Feedback-Gains-(Vehicle-Moving-or-RPM-High)]] | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) | Medium |
| `0x675F` | [[P30 Idle Feedback Gains (Default)|P30-Idle-Feedback-Gains-(Default)]] | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) | Medium |
| `0x6765` | [[P30 Idle Feedback Gains (After Brake Release)|P30-Idle-Feedback-Gains-(After-Brake-Release)]] | % per ms (shown = stored x 100 / 65536 / 16383 / 0.032) | Medium |
| `0x676B` | [[P30 Idle Learning Vacuum Threshold Offset vs Barometer|P30-Idle-Learning-Vacuum-Threshold-Offset-vs-Barometer]] | kPa (shown = stored x 0.36105) | Medium |
| `0x676F` | [[P30 Idle Speed Drop Catch Speed vs Coolant Temperature|P30-Idle-Speed-Drop-Catch-Speed-vs-Coolant-Temperature]] | RPM (low-cam rpm code) | High |
| `0x677D` | [[P30 Idle Speed Drop Catch Minimum Drop Rate vs Coolant Temp|P30-Idle-Speed-Drop-Catch-Minimum-Drop-Rate-vs-Coolant-Temp]] | µs per rev over 3 samples (shown = stored x 32) | High |
| `0x6792` | [[P30 Idle Speed Drop Catch Window vs Coolant Temperature|P30-Idle-Speed-Drop-Catch-Window-vs-Coolant-Temperature]] | ms (shown = stored x 10.24) | Medium |
| `0x67A0` | [[P30 Idle Speed Drop Catch Gain vs Coolant Temperature|P30-Idle-Speed-Drop-Catch-Gain-vs-Coolant-Temperature]] | % per ms (shown = stored x 100 / 16383 / 0.032) | High |
| `0x67AE` | [[P30 Alternator Load Speed Factor (ELD, Idle Target Low)|P30-Alternator-Load-Speed-Factor-(ELD,-Idle-Target-Low)]] | (shown = stored / 128) | High |
| `0x67BA` | [[P30 Alternator Load Speed Factor (ELD, Idle Target Mid)|P30-Alternator-Load-Speed-Factor-(ELD,-Idle-Target-Mid)]] | (shown = stored / 128) | High |
| `0x67C6` | [[P30 Alternator Load Speed Factor (ELD, Idle Target High)|P30-Alternator-Load-Speed-Factor-(ELD,-Idle-Target-High)]] | (shown = stored / 128) | High |
| `0x67D2` | [[P30 Alternator Load Speed Factor (No ELD, Idle Target Low)|P30-Alternator-Load-Speed-Factor-(No-ELD,-Idle-Target-Low)]] | (shown = stored / 128) | High |
| `0x67DE` | [[P30 Alternator Load Speed Factor (No ELD, Idle Target High)|P30-Alternator-Load-Speed-Factor-(No-ELD,-Idle-Target-High)]] | (shown = stored / 128) | High |
| `0x67EA` | [[P30 Idle Valve Alternator Load Addition (ELD, Target Low)|P30-Idle-Valve-Alternator-Load-Addition-(ELD,-Target-Low)]] | % (shown = stored / 163.83) | High |
| `0x67FC` | [[P30 Idle Valve Alternator Load Addition (ELD, Target Mid)|P30-Idle-Valve-Alternator-Load-Addition-(ELD,-Target-Mid)]] | % (shown = stored / 163.83) | High |
| `0x680E` | [[P30 Idle Valve Alternator Load Addition (ELD, Target High)|P30-Idle-Valve-Alternator-Load-Addition-(ELD,-Target-High)]] | % (shown = stored / 163.83) | High |
| `0x6820` | [[P30 Idle Valve Alternator Load Addition (No ELD, Target Low)|P30-Idle-Valve-Alternator-Load-Addition-(No-ELD,-Target-Low)]] | % (shown = stored / 163.83) | High |
| `0x6832` | [[P30 Idle Valve Alternator Load Addition (No ELD, Target High)|P30-Idle-Valve-Alternator-Load-Addition-(No-ELD,-Target-High)]] | % (shown = stored / 163.83) | High |
| `0x6844` | [[P30 Idle Valve A/C Addition vs Intake Air Temp (Automatic)|P30-Idle-Valve-A-C-Addition-vs-Intake-Air-Temp-(Automatic)]] | % (shown = stored / 163.83) | High |
| `0x6853` | [[P30 Idle Valve A/C Addition vs Intake Air Temp (Manual)|P30-Idle-Valve-A-C-Addition-vs-Intake-Air-Temp-(Manual)]] | % (shown = stored / 163.83) | High |
| `0x6862` | [[P30 Idle Valve A/C Addition Speed Factor|P30-Idle-Valve-A-C-Addition-Speed-Factor]] | (shown = stored / 128) | High |
| `0x689B` | [[P30 Dashpot Step vs Throttle Closing Rate (Automatic)|P30-Dashpot-Step-vs-Throttle-Closing-Rate-(Automatic)]] | % (shown = stored / 163.83) | Medium |
| `0x68A1` | [[P30 Dashpot Step vs Throttle Closing Rate (Manual)|P30-Dashpot-Step-vs-Throttle-Closing-Rate-(Manual)]] | % (shown = stored / 163.83) | Medium |
| `0x68A7` | [[P30 Dashpot Maximum Opening vs Engine Speed|P30-Dashpot-Maximum-Opening-vs-Engine-Speed]] | % (shown = stored / 163.83) | High |
| `0x68B6` | [[P30 Idle Valve Opening on Deceleration vs Speed (High Cam)|P30-Idle-Valve-Opening-on-Deceleration-vs-Speed-(High-Cam)]] | % (shown = stored / 163.83) | Medium |
| `0x68CE` | [[P30 Idle Valve Opening on Deceleration vs Speed (Low Cam)|P30-Idle-Valve-Opening-on-Deceleration-vs-Speed-(Low-Cam)]] | % (shown = stored / 163.83) | Medium |
| `0x68E6` | [[P30 Idle Valve After-Start Air vs Coolant Temperature|P30-Idle-Valve-After-Start-Air-vs-Coolant-Temperature]] | % (shown = stored / 163.83) | High |
| `0x68F8` | [[P30 Idle Valve After-Start Air Decay Step (Fast)|P30-Idle-Valve-After-Start-Air-Decay-Step-(Fast)]] | % per firing (shown = stored / 163.83) | High |
| `0x690A` | [[P30 Idle Valve After-Start Air Decay Step (Slow)|P30-Idle-Valve-After-Start-Air-Decay-Step-(Slow)]] | % per firing (shown = stored / 163.83) | High |
| `0x691C` | [[P30 Idle Valve Air Addition vs Intake Air Temperature|P30-Idle-Valve-Air-Addition-vs-Intake-Air-Temperature]] | % (shown = stored / 163.83) | Medium |
| `0x692E` | [[P30 Idle Valve Barometric Correction Factor|P30-Idle-Valve-Barometric-Correction-Factor]] | (shown = stored / 128) | High |
| `0x6932` | [[P30 Idle Valve Altitude Air Reference vs Coolant (Manual)|P30-Idle-Valve-Altitude-Air-Reference-vs-Coolant-(Manual)]] | % (shown = stored / 163.83) | Medium |
| `0x694D` | [[P30 Idle Valve Altitude Air Reference vs Coolant (Automatic)|P30-Idle-Valve-Altitude-Air-Reference-vs-Coolant-(Automatic)]] | % (shown = stored / 163.83) | Medium |
| `0x6968` | [[P30 Idle Valve Target Current vs Valve Command|P30-Idle-Valve-Target-Current-vs-Valve-Command]] | per column: Valve command (%): %; Target current (V at the sense input): V | High |
| `0x6988` | [[P30 Idle Valve Current Sense Scale vs PWM On-Time|P30-Idle-Valve-Current-Sense-Scale-vs-PWM-On-Time]] | per column: On-time (µs): µs; Factor: stored/32768 | High |
| `0x6A79` | [[P30 Idle Ignition Correction vs Speed Error (Below Target)|P30-Idle-Ignition-Correction-vs-Speed-Error-(Below-Target)]] | per column: Speed error (µs per rev): µs per rev; Correction (degrees): ° | High |
| `0x6A89` | [[P30 Idle Ignition Correction vs Speed Error (Above Target)|P30-Idle-Ignition-Correction-vs-Speed-Error-(Above-Target)]] | per column: Speed error (µs per rev): µs per rev; Correction (degrees): ° | High |
