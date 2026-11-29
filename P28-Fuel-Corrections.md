The 64 tables of the category "Fuel Corrections" in `obd1-p28.xdf`. All categories: [[P28 type tables|P28-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x6106` | [[P28 Injection Timing Position by Coolant and Vacuum|P28-Injection-Timing-Position-by-Coolant-and-Vacuum]] | ° crank (shown = stored x 30) | Medium, carried from the P30 type |
| `0x610C` | [[P28 MAP Prediction Delta Dead Band and Limit|P28-MAP-Prediction-Delta-Dead-Band-and-Limit]] | kPa per sample (shown = stored x 0.36105) | High, carried from the P30 type |
| `0x6110` | [[P28 MAP Prediction Gain (Rising, Falling) by MAP Band|P28-MAP-Prediction-Gain-(Rising,-Falling)-by-MAP-Band]] | (shown = stored / 16) | High, carried from the P30 type |
| `0x611E` | [[P28 Coolant Fuel Correction (Open Loop, Light Load)|P28-Coolant-Fuel-Correction-(Open-Loop,-Light-Load)]] | (shown = stored / 64) | Hand-named, read from the code |
| `0x612C` | [[P28 Coolant Fuel Correction (Open Loop, High Load)|P28-Coolant-Fuel-Correction-(Open-Loop,-High-Load)]] | (shown = stored / 64) | Hand-named, read from the code |
| `0x613A` | [[P28 Coolant Fuel Correction (Closed Loop, Light Load)|P28-Coolant-Fuel-Correction-(Closed-Loop,-Light-Load)]] | (shown = stored / 64) | Hand-named, read from the code |
| `0x6148` | [[P28 Coolant Fuel Correction (Closed Loop, High Load)|P28-Coolant-Fuel-Correction-(Closed-Loop,-High-Load)]] | (shown = stored / 64) | Hand-named, read from the code |
| `0x6156` | [[P28 Transient Fuel Coolant Multiplier|P28-Transient-Fuel-Coolant-Multiplier]] | (shown = stored / 64) | Hand-named, read from the code |
| `0x6164` | [[P28 Coolant Fuel Correction (Open Loop, High Load, Settled)|P28-Coolant-Fuel-Correction-(Open-Loop,-High-Load,-Settled)]] | (shown = stored / 64) | Hand-named, read from the code |
| `0x6172` | [[P28 Intake Air Temperature Fuel Correction|P28-Intake-Air-Temperature-Fuel-Correction]] | (shown = stored / 32768) | Hand-named, read from the code |
| `0x6187` | [[P28 After-Start Enrichment Decay Rates (Manual)|P28-After-Start-Enrichment-Decay-Rates-(Manual)]] | per firing (shown = stored / 2097152) | High, carried from the P30 type |
| `0x618F` | [[P28 After-Start Enrichment Decay Rates (Auto, Park/Neutral)|P28-After-Start-Enrichment-Decay-Rates-(Auto,-Park-Neutral)]] | per firing (shown = stored / 2097152) | Medium, carried from the P30 type |
| `0x619F` | [[P28 After-Start Fuel vs Coolant Temperature|P28-After-Start-Fuel-vs-Coolant-Temperature]] | (shown = stored / 1024) | Hand-named, read from the code |
| `0x622F` | [[P28 Open Loop MAP Threshold vs RPM|P28-Open-Loop-MAP-Threshold-vs-RPM]] | kPa (shown = stored x 0.36105 + 11.43) | High, carried from the P30 type |
| `0x623F` | [[P28 Open Loop MAP Threshold Altitude Offset|P28-Open-Loop-MAP-Threshold-Altitude-Offset]] | kPa (shown = stored x 0.36105) | Medium, carried from the P30 type |
| `0x6243` | [[P28 Open Loop MAP Threshold vs RPM (High RPM, Delayed)|P28-Open-Loop-MAP-Threshold-vs-RPM-(High-RPM,-Delayed)]] | kPa (shown = stored x 0.36105 + 11.43) | Medium, carried from the P30 type |
| `0x6253` | [[P28 Open Loop Enrichment Coolant Multiplier|P28-Open-Loop-Enrichment-Coolant-Multiplier]] | (shown = stored / 128) | Medium |
| `0x625F` | [[P28 Full Throttle TPS Threshold vs RPM (Exit)|P28-Full-Throttle-TPS-Threshold-vs-RPM-(Exit)]] | V (shown = stored x 5 / 256) | High, carried from the P30 type |
| `0x626B` | [[P28 Full Throttle TPS Threshold vs RPM (Enter)|P28-Full-Throttle-TPS-Threshold-vs-RPM-(Enter)]] | V (shown = stored x 5 / 256) | High, carried from the P30 type |
| `0x6277` | [[P28 Open Loop Enrichment Knock Multiplier vs RPM (Low Cam)|P28-Open-Loop-Enrichment-Knock-Multiplier-vs-RPM-(Low-Cam)]] | (shown = stored / 128) | High |
| `0x6283` | [[P28 Open Loop Enrichment Knock Multiplier vs RPM (High Cam)|P28-Open-Loop-Enrichment-Knock-Multiplier-vs-RPM-(High-Cam)]] | (shown = stored / 128) | High |
| `0x628F` | [[P28 Decel Lean-Out Entry RPM vs Coolant Temp|P28-Decel-Lean-Out-Entry-RPM-vs-Coolant-Temp]] | RPM (low-cam rpm code) | Medium |
| `0x629D` | [[P28 Decel Lean-Out Exit RPM vs Coolant Temp|P28-Decel-Lean-Out-Exit-RPM-vs-Coolant-Temp]] | RPM (low-cam rpm code) | Medium, carried from the P30 type |
| `0x62AB` | [[P28 Decel Lean-Out Entry RPM vs Coolant Temp (Automatic)|P28-Decel-Lean-Out-Entry-RPM-vs-Coolant-Temp-(Automatic)]] | RPM (low-cam rpm code) | Medium, carried from the P30 type |
| `0x62B9` | [[P28 Decel Lean-Out Exit RPM vs Coolant Temp (Automatic)|P28-Decel-Lean-Out-Exit-RPM-vs-Coolant-Temp-(Automatic)]] | RPM (low-cam rpm code) | Medium, carried from the P30 type |
| `0x62C7` | [[P28 Individual Cylinder Fuel Trim|P28-Individual-Cylinder-Fuel-Trim]] | (shown = stored / 128) | Hand-named, read from the code |
| `0x62CB` | [[P28 Barometric Fuel Correction Gain|P28-Barometric-Fuel-Correction-Gain]] | % (shown = stored / 5.12) | High, carried from the P30 type |
| `0x62D7` | [[P28 Barometric Fuel Correction Gain vs MAP|P28-Barometric-Fuel-Correction-Gain-vs-MAP]] | x (shown = 1 + stored / 128) | High |
| `0x62E3` | [[P28 Injector Dead Time vs Battery Voltage|P28-Injector-Dead-Time-vs-Battery-Voltage]] | ms (shown = stored x 0.0032) | High, carried from the P30 type |
| `0x62F8` | [[P28 Acceleration Enrichment vs Throttle Opening Rate (Pulling Away)|P28-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(Pulling-Away)]] | (shown = stored / 1024) | High, carried from the P30 type |
| `0x62FE` | [[P28 Acceleration Enrichment vs Throttle Opening Rate (Below 1600 rpm)|P28-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(Below-1600-rpm)]] | (shown = stored / 1024) | High, carried from the P30 type |
| `0x6304` | [[P28 Acceleration Enrichment vs Throttle Opening Rate (Below 1600 rpm, After Fuel Cut)|P28-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(Below-1600-rpm,-After-Fuel-Cut)]] | (shown = stored / 1024) | High, carried from the P30 type |
| `0x630A` | [[P28 Acceleration Enrichment vs Throttle Opening Rate (1600 to 2400 rpm)|P28-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(1600-to-2400-rpm)]] | (shown = stored / 1024) | High, carried from the P30 type |
| `0x6310` | [[P28 Acceleration Enrichment vs Throttle Opening Rate (1600 to 2400 rpm, After Fuel Cut)|P28-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(1600-to-2400-rpm,-After-Fuel-Cut)]] | (shown = stored / 1024) | High, carried from the P30 type |
| `0x6316` | [[P28 Acceleration Enrichment vs Throttle Opening Rate (2400 to 3600 rpm)|P28-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(2400-to-3600-rpm)]] | (shown = stored / 1024) | High, carried from the P30 type |
| `0x631C` | [[P28 Acceleration Enrichment vs Throttle Opening Rate (2400 to 3600 rpm, After Fuel Cut)|P28-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(2400-to-3600-rpm,-After-Fuel-Cut)]] | (shown = stored / 1024) | High, carried from the P30 type |
| `0x6322` | [[P28 Acceleration Enrichment vs Throttle Opening Rate (Above 3600 rpm)|P28-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(Above-3600-rpm)]] | (shown = stored / 1024) | High, carried from the P30 type |
| `0x6328` | [[P28 Acceleration Enrichment vs Throttle Opening Rate (Above 3600 rpm, After Fuel Cut)|P28-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(Above-3600-rpm,-After-Fuel-Cut)]] | (shown = stored / 1024) | High, carried from the P30 type |
| `0x632E` | [[P28 Acceleration Enrichment Decay Thresholds and Rate|P28-Acceleration-Enrichment-Decay-Thresholds-and-Rate]] | per column: Fast decay above (ms): ms; Medium decay above (ms): ms; Final decay (ms per firing): ms | High, carried from the P30 type |
| `0x6364` | [[P28 Tip-In Fuel Decay Rate vs Coolant Temperature (Middle Band)|P28-Tip-In-Fuel-Decay-Rate-vs-Coolant-Temperature-(Middle-Band)]] | ms per firing (shown = stored x 75 / 256 x 0.0032) | Medium |
| `0x6376` | [[P28 Tip-In Fuel Decay Rate vs Coolant Temp (Lowest Band)|P28-Tip-In-Fuel-Decay-Rate-vs-Coolant-Temp-(Lowest-Band)]] | x (shown = stored / 256) | Medium |
| `0x6388` | [[P28 Throttle Closing Fuel Reduction vs Closing Rate (Gear 3 and Up, Below 2400 rpm)|P28-Throttle-Closing-Fuel-Reduction-vs-Closing-Rate-(Gear-3-and-Up,-Below-2400-rpm)]] | x (shown = stored / 256) | High, carried from the P30 type |
| `0x638E` | [[P28 Throttle Closing Fuel Reduction vs Closing Rate (Gear 1-2, Below 2400 rpm)|P28-Throttle-Closing-Fuel-Reduction-vs-Closing-Rate-(Gear-1-2,-Below-2400-rpm)]] | x (shown = stored / 256) | High, carried from the P30 type |
| `0x6394` | [[P28 Throttle Closing Fuel Reduction vs Closing Rate (Gear 3 and Up, From 2400 rpm)|P28-Throttle-Closing-Fuel-Reduction-vs-Closing-Rate-(Gear-3-and-Up,-From-2400-rpm)]] | x (shown = stored / 256) | High, carried from the P30 type |
| `0x639A` | [[P28 Throttle Closing Fuel Reduction vs Closing Rate (Gear 1-2, From 2400 rpm)|P28-Throttle-Closing-Fuel-Reduction-vs-Closing-Rate-(Gear-1-2,-From-2400-rpm)]] | x (shown = stored / 256) | High, carried from the P30 type |
| `0x63A0` | [[P28 Tip-In Fuel Barometric Factor|P28-Tip-In-Fuel-Barometric-Factor]] | (shown = stored / 128) | Medium, carried from the P30 type |
| `0x63A4` | [[P28 Fuel Resume Enrichment RPM Drop Threshold vs RPM|P28-Fuel-Resume-Enrichment-RPM-Drop-Threshold-vs-RPM]] | µs per rev over 3 samples (shown = stored x 32) | High, carried from the P30 type |
| `0x63C8` | [[P28 MAP Rise Fuel Gain vs Coolant Temp|P28-MAP-Rise-Fuel-Gain-vs-Coolant-Temp]] | µs per kPa (shown = stored x 1.6 / 0.36105) | Medium, carried from the P30 type |
| `0x63D6` | [[P28 MAP Rise Fuel Gain vs Coolant Temp (Automatic)|P28-MAP-Rise-Fuel-Gain-vs-Coolant-Temp-(Automatic)]] | µs per kPa (shown = stored x 1.6 / 0.36105) | Medium, carried from the P30 type |
| `0x63E4` | [[P28 MAP Fall Fuel Gain vs Coolant Temp|P28-MAP-Fall-Fuel-Gain-vs-Coolant-Temp]] | µs per kPa (shown = stored x 1.6 / 0.36105) | Medium, carried from the P30 type |
| `0x63F2` | [[P28 MAP Fall Fuel Gain vs Coolant Temp (Automatic)|P28-MAP-Fall-Fuel-Gain-vs-Coolant-Temp-(Automatic)]] | µs per kPa (shown = stored x 1.6 / 0.36105) | Medium, carried from the P30 type |
| `0x6400` | [[P28 MAP Rise Fuel Gain vs Coolant (Above 2000 rpm, Automatic)|P28-MAP-Rise-Fuel-Gain-vs-Coolant-(Above-2000-rpm,-Automatic)]] | µs per kPa (shown = stored x 1.6 / 0.36105) | Medium |
| `0x640E` | [[P28 MAP Rise Fuel Gain vs Coolant (Above 2000 rpm)|P28-MAP-Rise-Fuel-Gain-vs-Coolant-(Above-2000-rpm)]] | µs per kPa (shown = stored x 1.6 / 0.36105) | Medium |
| `0x641C` | [[P28 Cranking Fuel vs Coolant Temperature|P28-Cranking-Fuel-vs-Coolant-Temperature]] | ms (shown = stored x 0.0032) | Hand-named, read from the code |
| `0x643B` | [[P28 Cranking Fuel Factor vs Barometric Pressure|P28-Cranking-Fuel-Factor-vs-Barometric-Pressure]] | (shown = stored / 128) | High, carried from the P30 type |
| `0x64B5` | [[P28 Fuel Trim by Adjustment Input|P28-Fuel-Trim-by-Adjustment-Input]] | (shown = stored / 32768) | Medium, carried from the P30 type |
| `0x6DD7` | [[P28 MAP Sensor Failure Substitute MAP vs Throttle|P28-MAP-Sensor-Failure-Substitute-MAP-vs-Throttle]] | kPa (shown = stored x 0.36105 + 11.43) | High, carried from the P30 type |
| `0x6DDB` | [[P28 Substitute Coolant Temperature While Cranking|P28-Substitute-Coolant-Temperature-While-Cranking]] | °C (temperature byte) | High, carried from the P30 type |
| `0x78B1` | [[P28 Coolant Fuel Correction MAP Blend Points|P28-Coolant-Fuel-Correction-MAP-Blend-Points]] | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x78BD` | [[P28 Coolant Fuel Correction (Open Loop, Mid Load)|P28-Coolant-Fuel-Correction-(Open-Loop,-Mid-Load)]] | (shown = stored / 64) | Hand-named, read from the code |
| `0x78CB` | [[P28 Coolant Fuel Correction (Closed Loop, Mid Load)|P28-Coolant-Fuel-Correction-(Closed-Loop,-Mid-Load)]] | (shown = stored / 64) | Hand-named, read from the code |
| `0x791F` | [[P28 Cranking Fuel Fast-Cranking Factor vs Coolant|P28-Cranking-Fuel-Fast-Cranking-Factor-vs-Coolant]] | (shown = stored / 128) | Hand-named, read from the code |
| `0x7923` | [[P28 Cranking Fuel Fast-Cranking Point vs Coolant|P28-Cranking-Fuel-Fast-Cranking-Point-vs-Coolant]] | RPM (shown = 7324.22 / stored) | Hand-named, read from the code |
| `0x7DE3` | [[P28 Cranking Coolant Fuel Correction Multiplier|P28-Cranking-Coolant-Fuel-Correction-Multiplier]] | (shown = stored / 128) | Hand-named, read from the code |
