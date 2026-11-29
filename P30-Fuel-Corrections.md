The 61 tables of the category "Fuel Corrections" in `obd1-p30.xdf`. All categories: [[P30 type tables|P30-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x5B80` | [[P30 MAP Rise Fuel Gain vs Coolant (Above 2000 rpm, Automatic)|P30-MAP-Rise-Fuel-Gain-vs-Coolant-(Above-2000-rpm,-Automatic)]] | µs per kPa (shown = stored x 1.6 / 0.36105) | Hand-named, read from the code |
| `0x5B8E` | [[P30 MAP Rise Fuel Gain vs Coolant (Above 2000 rpm)|P30-MAP-Rise-Fuel-Gain-vs-Coolant-(Above-2000-rpm)]] | µs per kPa (shown = stored x 1.6 / 0.36105) | Hand-named, read from the code |
| `0x5C1D` | [[P30 Coolant Fuel Correction (Open Loop, High Load, Settled)|P30-Coolant-Fuel-Correction-(Open-Loop,-High-Load,-Settled)]] | (shown = stored / 64) | Hand-named, read from the code |
| `0x601C` | [[P30 Injection Timing Position by Coolant and Vacuum|P30-Injection-Timing-Position-by-Coolant-and-Vacuum]] | ° crank (shown = stored x 30) | Medium |
| `0x6022` | [[P30 MAP Prediction Delta Dead Band and Limit|P30-MAP-Prediction-Delta-Dead-Band-and-Limit]] | kPa per sample (shown = stored x 0.36105) | High |
| `0x6026` | [[P30 MAP Prediction Gain (Rising, Falling) by MAP Band|P30-MAP-Prediction-Gain-(Rising,-Falling)-by-MAP-Band]] | (shown = stored / 16) | High |
| `0x602C` | [[P30 Coolant Fuel Correction MAP Blend Points|P30-Coolant-Fuel-Correction-MAP-Blend-Points]] | kPa (shown = stored x 0.36105 + 11.43) | High |
| `0x6034` | [[P30 Coolant Fuel Correction (Open Loop, Light Load)|P30-Coolant-Fuel-Correction-(Open-Loop,-Light-Load)]] | (shown = stored / 64) | Hand-named, read from the code |
| `0x6042` | [[P30 Coolant Fuel Correction (Open Loop, High Load)|P30-Coolant-Fuel-Correction-(Open-Loop,-High-Load)]] | (shown = stored / 64) | Hand-named, read from the code |
| `0x6050` | [[P30 Coolant Fuel Correction (Closed Loop, Light Load)|P30-Coolant-Fuel-Correction-(Closed-Loop,-Light-Load)]] | (shown = stored / 64) | Hand-named, read from the code |
| `0x605E` | [[P30 Coolant Fuel Correction (Closed Loop, High Load)|P30-Coolant-Fuel-Correction-(Closed-Loop,-High-Load)]] | (shown = stored / 64) | Hand-named, read from the code |
| `0x606C` | [[P30 Transient Fuel Coolant Multiplier|P30-Transient-Fuel-Coolant-Multiplier]] | (shown = stored / 64) | Hand-named, read from the code |
| `0x607A` | [[P30 Intake Air Temperature Fuel Correction|P30-Intake-Air-Temperature-Fuel-Correction]] | (shown = stored / 32768) | Hand-named, read from the code |
| `0x608F` | [[P30 After-Start Enrichment Decay Rates (Manual)|P30-After-Start-Enrichment-Decay-Rates-(Manual)]] | per firing (shown = stored / 2097152) | High |
| `0x6097` | [[P30 After-Start Enrichment Decay Rates (Auto, Park/Neutral)|P30-After-Start-Enrichment-Decay-Rates-(Auto,-Park-Neutral)]] | per firing (shown = stored / 2097152) | Medium |
| `0x60A7` | [[P30 After-Start Fuel vs Coolant Temperature|P30-After-Start-Fuel-vs-Coolant-Temperature]] | (shown = stored / 1024) | Hand-named, read from the code |
| `0x6122` | [[P30 Open Loop MAP Threshold vs RPM|P30-Open-Loop-MAP-Threshold-vs-RPM]] | kPa (shown = stored x 0.36105 + 11.43) | High |
| `0x6132` | [[P30 Open Loop MAP Threshold Altitude Offset|P30-Open-Loop-MAP-Threshold-Altitude-Offset]] | kPa (shown = stored x 0.36105) | Medium |
| `0x6136` | [[P30 Open Loop MAP Threshold vs RPM (High RPM, Delayed)|P30-Open-Loop-MAP-Threshold-vs-RPM-(High-RPM,-Delayed)]] | kPa (shown = stored x 0.36105 + 11.43) | Medium |
| `0x6146` | [[P30 Open Loop Enrichment Coolant Multiplier|P30-Open-Loop-Enrichment-Coolant-Multiplier]] | (shown = stored / 128) | Medium |
| `0x6152` | [[P30 Full Throttle TPS Threshold vs RPM (Exit)|P30-Full-Throttle-TPS-Threshold-vs-RPM-(Exit)]] | V (shown = stored x 5 / 256) | High |
| `0x615E` | [[P30 Full Throttle TPS Threshold vs RPM (Enter)|P30-Full-Throttle-TPS-Threshold-vs-RPM-(Enter)]] | V (shown = stored x 5 / 256) | High |
| `0x616A` | [[P30 Open Loop Enrichment Knock Multiplier vs RPM (Low Cam)|P30-Open-Loop-Enrichment-Knock-Multiplier-vs-RPM-(Low-Cam)]] | (shown = stored / 128) | High |
| `0x6176` | [[P30 Open Loop Enrichment Knock Multiplier vs RPM (High Cam)|P30-Open-Loop-Enrichment-Knock-Multiplier-vs-RPM-(High-Cam)]] | (shown = stored / 128) | High |
| `0x6182` | [[P30 Decel Lean-Out Entry RPM vs Coolant Temp|P30-Decel-Lean-Out-Entry-RPM-vs-Coolant-Temp]] | RPM (low-cam rpm code) | Medium |
| `0x6190` | [[P30 Decel Lean-Out Exit RPM vs Coolant Temp|P30-Decel-Lean-Out-Exit-RPM-vs-Coolant-Temp]] | RPM (low-cam rpm code) | Medium |
| `0x619E` | [[P30 Decel Lean-Out Entry RPM vs Coolant Temp (Automatic)|P30-Decel-Lean-Out-Entry-RPM-vs-Coolant-Temp-(Automatic)]] | RPM (low-cam rpm code) | Medium |
| `0x61AC` | [[P30 Decel Lean-Out Exit RPM vs Coolant Temp (Automatic)|P30-Decel-Lean-Out-Exit-RPM-vs-Coolant-Temp-(Automatic)]] | RPM (low-cam rpm code) | Medium |
| `0x61BA` | [[P30 Individual Cylinder Fuel Trim|P30-Individual-Cylinder-Fuel-Trim]] | (shown = stored / 128) | Hand-named, read from the code |
| `0x61BE` | [[P30 Barometric Fuel Correction Gain|P30-Barometric-Fuel-Correction-Gain]] | % (shown = stored / 5.12) | High |
| `0x61CA` | [[P30 Barometric Fuel Correction Gain vs MAP|P30-Barometric-Fuel-Correction-Gain-vs-MAP]] | x (shown = 1 + stored / 512) | High |
| `0x61D6` | [[P30 Injector Dead Time vs Battery Voltage|P30-Injector-Dead-Time-vs-Battery-Voltage]] | ms (shown = stored x 0.0032) | High |
| `0x61EB` | [[P30 Acceleration Enrichment vs Throttle Opening Rate (Pulling Away)|P30-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(Pulling-Away)]] | (shown = stored / 1024) | High |
| `0x61F1` | [[P30 Acceleration Enrichment vs Throttle Opening Rate (Below 1600 rpm)|P30-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(Below-1600-rpm)]] | (shown = stored / 1024) | High |
| `0x61F7` | [[P30 Acceleration Enrichment vs Throttle Opening Rate (Below 1600 rpm, After Fuel Cut)|P30-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(Below-1600-rpm,-After-Fuel-Cut)]] | (shown = stored / 1024) | High |
| `0x61FD` | [[P30 Acceleration Enrichment vs Throttle Opening Rate (1600 to 2400 rpm)|P30-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(1600-to-2400-rpm)]] | (shown = stored / 1024) | High |
| `0x6203` | [[P30 Acceleration Enrichment vs Throttle Opening Rate (1600 to 2400 rpm, After Fuel Cut)|P30-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(1600-to-2400-rpm,-After-Fuel-Cut)]] | (shown = stored / 1024) | High |
| `0x6209` | [[P30 Acceleration Enrichment vs Throttle Opening Rate (2400 to 3600 rpm)|P30-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(2400-to-3600-rpm)]] | (shown = stored / 1024) | High |
| `0x620F` | [[P30 Acceleration Enrichment vs Throttle Opening Rate (2400 to 3600 rpm, After Fuel Cut)|P30-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(2400-to-3600-rpm,-After-Fuel-Cut)]] | (shown = stored / 1024) | High |
| `0x6215` | [[P30 Acceleration Enrichment vs Throttle Opening Rate (Above 3600 rpm)|P30-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(Above-3600-rpm)]] | (shown = stored / 1024) | High |
| `0x621B` | [[P30 Acceleration Enrichment vs Throttle Opening Rate (Above 3600 rpm, After Fuel Cut)|P30-Acceleration-Enrichment-vs-Throttle-Opening-Rate-(Above-3600-rpm,-After-Fuel-Cut)]] | (shown = stored / 1024) | High |
| `0x6221` | [[P30 Acceleration Enrichment Decay Thresholds and Rate|P30-Acceleration-Enrichment-Decay-Thresholds-and-Rate]] | per column: Fast decay above (ms): ms; Medium decay above (ms): ms; Final decay (ms per firing): ms | High |
| `0x6257` | [[P30 Tip-In Fuel Decay Rate vs Coolant Temperature (Middle Band)|P30-Tip-In-Fuel-Decay-Rate-vs-Coolant-Temperature-(Middle-Band)]] | ms per firing (shown = stored x 75 / 256 x 0.0032) | Medium |
| `0x6269` | [[P30 Tip-In Fuel Decay Rate vs Coolant Temp (Lowest Band)|P30-Tip-In-Fuel-Decay-Rate-vs-Coolant-Temp-(Lowest-Band)]] | x (shown = stored / 256) | Medium |
| `0x627B` | [[P30 Throttle Closing Fuel Reduction vs Closing Rate (Gear 3 and Up, Below 2400 rpm)|P30-Throttle-Closing-Fuel-Reduction-vs-Closing-Rate-(Gear-3-and-Up,-Below-2400-rpm)]] | x (shown = stored / 256) | High |
| `0x6281` | [[P30 Throttle Closing Fuel Reduction vs Closing Rate (Gear 1-2, Below 2400 rpm)|P30-Throttle-Closing-Fuel-Reduction-vs-Closing-Rate-(Gear-1-2,-Below-2400-rpm)]] | x (shown = stored / 256) | High |
| `0x6287` | [[P30 Throttle Closing Fuel Reduction vs Closing Rate (Gear 3 and Up, From 2400 rpm)|P30-Throttle-Closing-Fuel-Reduction-vs-Closing-Rate-(Gear-3-and-Up,-From-2400-rpm)]] | x (shown = stored / 256) | High |
| `0x628D` | [[P30 Throttle Closing Fuel Reduction vs Closing Rate (Gear 1-2, From 2400 rpm)|P30-Throttle-Closing-Fuel-Reduction-vs-Closing-Rate-(Gear-1-2,-From-2400-rpm)]] | x (shown = stored / 256) | High |
| `0x6293` | [[P30 Tip-In Fuel Barometric Factor|P30-Tip-In-Fuel-Barometric-Factor]] | (shown = stored / 128) | Medium |
| `0x6297` | [[P30 Tip-In Fuel Multiplier vs Coolant Temperature|P30-Tip-In-Fuel-Multiplier-vs-Coolant-Temperature]] | (shown = stored / 128) | Medium |
| `0x62A3` | [[P30 Fuel Resume Enrichment RPM Drop Threshold vs RPM|P30-Fuel-Resume-Enrichment-RPM-Drop-Threshold-vs-RPM]] | µs per rev over 3 samples (shown = stored x 32) | High |
| `0x62C7` | [[P30 MAP Rise Fuel Gain vs Coolant Temp|P30-MAP-Rise-Fuel-Gain-vs-Coolant-Temp]] | µs per kPa (shown = stored x 1.6 / 0.36105) | Medium |
| `0x62D5` | [[P30 MAP Rise Fuel Gain vs Coolant Temp (Automatic)|P30-MAP-Rise-Fuel-Gain-vs-Coolant-Temp-(Automatic)]] | µs per kPa (shown = stored x 1.6 / 0.36105) | Medium |
| `0x62E3` | [[P30 MAP Fall Fuel Gain vs Coolant Temp|P30-MAP-Fall-Fuel-Gain-vs-Coolant-Temp]] | µs per kPa (shown = stored x 1.6 / 0.36105) | Medium |
| `0x62F1` | [[P30 MAP Fall Fuel Gain vs Coolant Temp (Automatic)|P30-MAP-Fall-Fuel-Gain-vs-Coolant-Temp-(Automatic)]] | µs per kPa (shown = stored x 1.6 / 0.36105) | Medium |
| `0x62FF` | [[P30 Cranking Fuel vs Coolant Temperature|P30-Cranking-Fuel-vs-Coolant-Temperature]] | ms (shown = stored x 0.0032) | Hand-named, read from the code |
| `0x6317` | [[P30 Cranking Fuel Factor vs Cranking Speed|P30-Cranking-Fuel-Factor-vs-Cranking-Speed]] | (shown = stored / 128) | High |
| `0x631B` | [[P30 Cranking Fuel Factor vs Barometric Pressure|P30-Cranking-Fuel-Factor-vs-Barometric-Pressure]] | (shown = stored / 128) | High |
| `0x638B` | [[P30 Fuel Trim by Adjustment Input|P30-Fuel-Trim-by-Adjustment-Input]] | (shown = stored / 32768) | Medium |
| `0x6B1B` | [[P30 MAP Sensor Failure Substitute MAP vs Throttle|P30-MAP-Sensor-Failure-Substitute-MAP-vs-Throttle]] | kPa (shown = stored x 0.36105 + 11.43) | High |
| `0x6B1F` | [[P30 Substitute Coolant Temperature While Cranking|P30-Substitute-Coolant-Temperature-While-Cranking]] | °C (temperature byte) | High |
