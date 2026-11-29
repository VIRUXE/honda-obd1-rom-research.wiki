The 29 tables of the category "Limits" in `obd1-p28.xdf`. All categories: [[P28 type tables|P28-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x60EF` | [[P28 Speed Limiter Always On|P28-Speed-Limiter-Always-On]] | on / off | Medium |
| `0x60F2` | [[P28 Speed Limiter Disabled|P28-Speed-Limiter-Disabled]] | on / off | Medium |
| `0x60FD` | [[P28 Speed Limiter in Test Mode|P28-Speed-Limiter-in-Test-Mode]] | on / off | Medium |
| `0x63B9` | [[P28 Fuel Cut Recovery Fuel Decay Step vs Coolant|P28-Fuel-Cut-Recovery-Fuel-Decay-Step-vs-Coolant]] | ms per 4 firings (shown = stored x 0.0032) | Medium, carried from the P30 type |
| `0x643F` | [[P28 Decel Fuel Cut Entry RPM vs Coolant Temp|P28-Decel-Fuel-Cut-Entry-RPM-vs-Coolant-Temp]] | RPM (low-cam rpm code) | High |
| `0x644D` | [[P28 Decel Fuel Cut Resume RPM vs Coolant Temp|P28-Decel-Fuel-Cut-Resume-RPM-vs-Coolant-Temp]] | RPM (low-cam rpm code) | High, carried from the P30 type |
| `0x645B` | [[P28 Decel Fuel Cut Entry RPM vs Coolant Temp (Automatic)|P28-Decel-Fuel-Cut-Entry-RPM-vs-Coolant-Temp-(Automatic)]] | RPM (low-cam rpm code) | High |
| `0x6469` | [[P28 Decel Fuel Cut Resume RPM vs Coolant Temp (Automatic)|P28-Decel-Fuel-Cut-Resume-RPM-vs-Coolant-Temp-(Automatic)]] | RPM (low-cam rpm code) | High, carried from the P30 type |
| `0x6477` | [[P28 Decel Fuel Cut MAP Threshold vs RPM (Cut Active)|P28-Decel-Fuel-Cut-MAP-Threshold-vs-RPM-(Cut-Active)]] | kPa (shown = stored x 0.36105 + 11.43) | High, carried from the P30 type |
| `0x6483` | [[P28 Decel Fuel Cut MAP Threshold vs RPM|P28-Decel-Fuel-Cut-MAP-Threshold-vs-RPM]] | kPa (shown = stored x 0.36105 + 11.43) | High, carried from the P30 type |
| `0x648F` | [[P28 Decel Fuel Cut MAP Threshold Altitude Offset|P28-Decel-Fuel-Cut-MAP-Threshold-Altitude-Offset]] | kPa (shown = stored x 0.36105) | High, carried from the P30 type |
| `0x6493` | [[P28 Rev Limit Resume (Low Cam): Ramp Start|P28-Rev-Limit-Resume-(Low-Cam)-Ramp-Start]] | as stored | Hand-named, read from the code |
| `0x6495` | [[P28 Rev Limit Resume (Low Cam)|P28-Rev-Limit-Resume-(Low-Cam)]] | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x6497` | [[P28 Rev Limit Resume (Low Cam): Ramp Slope|P28-Rev-Limit-Resume-(Low-Cam)-Ramp-Slope]] | as stored | Hand-named, read from the code |
| `0x6499` | [[P28 Rev Limit Cut (Low Cam): Ramp Start|P28-Rev-Limit-Cut-(Low-Cam)-Ramp-Start]] | as stored | Hand-named, read from the code |
| `0x649B` | [[P28 Rev Limit Cut (Low Cam)|P28-Rev-Limit-Cut-(Low-Cam)]] | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x649D` | [[P28 Rev Limit Cut (Low Cam): Ramp Slope|P28-Rev-Limit-Cut-(Low-Cam)-Ramp-Slope]] | as stored | Hand-named, read from the code |
| `0x649F` | [[P28 Rev Limit Resume (High Cam): Ramp Start|P28-Rev-Limit-Resume-(High-Cam)-Ramp-Start]] | as stored | Hand-named, read from the code |
| `0x64A1` | [[P28 Rev Limit Resume (High Cam)|P28-Rev-Limit-Resume-(High-Cam)]] | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x64A3` | [[P28 Rev Limit Resume (High Cam): Ramp Slope|P28-Rev-Limit-Resume-(High-Cam)-Ramp-Slope]] | as stored | Hand-named, read from the code |
| `0x64A5` | [[P28 Rev Limit Cut (High Cam): Ramp Start|P28-Rev-Limit-Cut-(High-Cam)-Ramp-Start]] | as stored | Hand-named, read from the code |
| `0x64A7` | [[P28 Rev Limit Cut (High Cam)|P28-Rev-Limit-Cut-(High-Cam)]] | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x64A9` | [[P28 Rev Limit Cut (High Cam): Ramp Slope|P28-Rev-Limit-Cut-(High-Cam)-Ramp-Slope]] | as stored | Hand-named, read from the code |
| `0x64AB` | [[P28 Speed Limiter RPM Thresholds by Gear|P28-Speed-Limiter-RPM-Thresholds-by-Gear]] | RPM (low-cam rpm code) | Medium |
| `0x66CE` | [[P28 Coolant Fuel Correction (Cylinder Cut Mode)|P28-Coolant-Fuel-Correction-(Cylinder-Cut-Mode)]] | (shown = stored / 64) | Medium |
| `0x66DC` | [[P28 Torque Reduction Fuel Factor vs MAP|P28-Torque-Reduction-Fuel-Factor-vs-MAP]] | (shown = stored / 256) | Medium |
| `0x66EA` | [[P28 Torque Reduction Request Level Thresholds|P28-Torque-Reduction-Request-Level-Thresholds]] | V (shown = stored x 5 / 256) | Medium |
| `0x67B6` | [[P28 Torque Reduction Fuel Cut Cylinder Pattern|P28-Torque-Reduction-Fuel-Cut-Cylinder-Pattern]] | as stored | Medium |
| `0x67BC` | [[P28 Cylinder Cut Recovery Fuel vs Coolant Temperature|P28-Cylinder-Cut-Recovery-Fuel-vs-Coolant-Temperature]] | ms (shown = stored x 0.0032) | Medium, carried from the P30 type |
