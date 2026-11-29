The 28 tables of the category "Limits" in `obd1-p30.xdf`. All categories: [[P30 type tables|P30-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x1831` | [[P30 Speed Limit|P30-Speed-Limit]] | km/h (shown = stored) | Hand-named, read from the code |
| `0x584D` | [[P30 Torque Reduction Request Level Thresholds|P30-Torque-Reduction-Request-Level-Thresholds]] | V (shown = stored x 5 / 256) | Hand-named, read from the code |
| `0x6013` | [[P30 Debug Mode: Speed Limiter Variant|P30-Debug-Mode-Speed-Limiter-Variant]] | on / off | High |
| `0x62B8` | [[P30 Fuel Cut Recovery Fuel Decay Step vs Coolant|P30-Fuel-Cut-Recovery-Fuel-Decay-Step-vs-Coolant]] | ms per 4 firings (shown = stored x 0.0032) | Medium |
| `0x631F` | [[P30 Decel Fuel Cut Entry RPM vs Coolant Temp|P30-Decel-Fuel-Cut-Entry-RPM-vs-Coolant-Temp]] | RPM (low-cam rpm code) | High |
| `0x632D` | [[P30 Decel Fuel Cut Resume RPM vs Coolant Temp|P30-Decel-Fuel-Cut-Resume-RPM-vs-Coolant-Temp]] | RPM (low-cam rpm code) | High |
| `0x633B` | [[P30 Decel Fuel Cut Entry RPM vs Coolant Temp (Automatic)|P30-Decel-Fuel-Cut-Entry-RPM-vs-Coolant-Temp-(Automatic)]] | RPM (low-cam rpm code) | High |
| `0x6349` | [[P30 Decel Fuel Cut Resume RPM vs Coolant Temp (Automatic)|P30-Decel-Fuel-Cut-Resume-RPM-vs-Coolant-Temp-(Automatic)]] | RPM (low-cam rpm code) | High |
| `0x6357` | [[P30 Decel Fuel Cut MAP Threshold vs RPM (Cut Active)|P30-Decel-Fuel-Cut-MAP-Threshold-vs-RPM-(Cut-Active)]] | kPa (shown = stored x 0.36105 + 11.43) | High |
| `0x6363` | [[P30 Decel Fuel Cut MAP Threshold vs RPM|P30-Decel-Fuel-Cut-MAP-Threshold-vs-RPM]] | kPa (shown = stored x 0.36105 + 11.43) | High |
| `0x636F` | [[P30 Decel Fuel Cut MAP Threshold Altitude Offset|P30-Decel-Fuel-Cut-MAP-Threshold-Altitude-Offset]] | kPa (shown = stored x 0.36105) | High |
| `0x6373` | [[P30 Rev Limit Resume (Low Cam): Ramp Start|P30-Rev-Limit-Resume-(Low-Cam)-Ramp-Start]] | as stored | Hand-named, read from the code |
| `0x6375` | [[P30 Rev Limit Resume (Low Cam)|P30-Rev-Limit-Resume-(Low-Cam)]] | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x6377` | [[P30 Rev Limit Resume (Low Cam): Ramp Slope|P30-Rev-Limit-Resume-(Low-Cam)-Ramp-Slope]] | as stored | Hand-named, read from the code |
| `0x6379` | [[P30 Rev Limit Cut (Low Cam): Ramp Start|P30-Rev-Limit-Cut-(Low-Cam)-Ramp-Start]] | as stored | Hand-named, read from the code |
| `0x637B` | [[P30 Rev Limit Cut (Low Cam)|P30-Rev-Limit-Cut-(Low-Cam)]] | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x637D` | [[P30 Rev Limit Cut (Low Cam): Ramp Slope|P30-Rev-Limit-Cut-(Low-Cam)-Ramp-Slope]] | as stored | Hand-named, read from the code |
| `0x637F` | [[P30 Rev Limit Resume (High Cam): Ramp Start|P30-Rev-Limit-Resume-(High-Cam)-Ramp-Start]] | as stored | Hand-named, read from the code |
| `0x6381` | [[P30 Rev Limit Resume (High Cam)|P30-Rev-Limit-Resume-(High-Cam)]] | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x6383` | [[P30 Rev Limit Resume (High Cam): Ramp Slope|P30-Rev-Limit-Resume-(High-Cam)-Ramp-Slope]] | as stored | Hand-named, read from the code |
| `0x6385` | [[P30 Rev Limit Cut (High Cam): Ramp Start|P30-Rev-Limit-Cut-(High-Cam)-Ramp-Start]] | as stored | Hand-named, read from the code |
| `0x6387` | [[P30 Rev Limit Cut (High Cam)|P30-Rev-Limit-Cut-(High-Cam)]] | RPM (shown = 1875000 / stored) | Hand-named, read from the code |
| `0x6389` | [[P30 Rev Limit Cut (High Cam): Ramp Slope|P30-Rev-Limit-Cut-(High-Cam)-Ramp-Slope]] | as stored | Hand-named, read from the code |
| `0x653A` | [[P30 Coolant Fuel Correction (Cylinder Cut Mode)|P30-Coolant-Fuel-Correction-(Cylinder-Cut-Mode)]] | (shown = stored / 64) | Low |
| `0x6548` | [[P30 Torque Reduction Fuel Factor vs MAP|P30-Torque-Reduction-Fuel-Factor-vs-MAP]] | (shown = stored / 256) | Medium |
| `0x65C6` | [[P30 Torque Reduction Fuel Cut Cylinder Pattern|P30-Torque-Reduction-Fuel-Cut-Cylinder-Pattern]] | as stored | Medium |
| `0x65CC` | [[P30 Cylinder Cut Recovery Fuel vs Coolant Temperature|P30-Cylinder-Cut-Recovery-Fuel-vs-Coolant-Temperature]] | ms (shown = stored x 0.0032) | Medium |
| `0x7A4D` | [[P30 Speed Limiter Always On|P30-Speed-Limiter-Always-On]] | on / off | Hand-named, read from the code |
