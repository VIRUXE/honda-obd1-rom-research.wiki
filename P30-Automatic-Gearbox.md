The 27 tables of the category "Automatic Gearbox" in `obd1-p30.xdf`. All categories: [[P30 type tables|P30-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x609F` | [[P30 After-Start Enrichment Decay Rates (Auto, In Gear)|P30-After-Start-Enrichment-Decay-Rates-(Auto,-In-Gear)]] | per firing (shown = stored / 2097152) | Medium |
| `0x6403` | [[P30 Gear Detection Thresholds|P30-Gear-Detection-Thresholds]] | km/h per 1000 rpm (shown = stored x 256000 / 1875000) | High |
| `0x645A` | [[P30 Lock-Up Speed, RPM and Throttle Switch Points (Road Speed)|P30-Lock-Up-Speed,-RPM-and-Throttle-Switch-Points-(Road-Speed)]] | km/h (shown = stored) | Medium |
| `0x647C` | [[P30 Lock-Up Speed, RPM and Throttle Switch Points (Engine Speed)|P30-Lock-Up-Speed,-RPM-and-Throttle-Switch-Points-(Engine-Speed)]] | RPM (low-cam rpm code) | Medium |
| `0x647E` | [[P30 Lock-Up Speed, RPM and Throttle Switch Points (Throttle)|P30-Lock-Up-Speed,-RPM-and-Throttle-Switch-Points-(Throttle)]] | V (shown = stored x 5 / 256) | Medium |
| `0x6480` | [[P30 Lock-Up Throttle Line Margin vs Road Speed|P30-Lock-Up-Throttle-Line-Margin-vs-Road-Speed]] | V (shown = stored x 5 / 256) | Medium |
| `0x648E` | [[P30 Lock-Up Release Throttle vs Road Speed (D3)|P30-Lock-Up-Release-Throttle-vs-Road-Speed-(D3)]] | V (shown = stored x 5 / 256) | High |
| `0x64A6` | [[P30 Lock-Up Re-Engage Throttle vs Road Speed (D3)|P30-Lock-Up-Re-Engage-Throttle-vs-Road-Speed-(D3)]] | V (shown = stored x 5 / 256) | High |
| `0x64BE` | [[P30 Lock-Up Release Throttle vs Road Speed (D4)|P30-Lock-Up-Release-Throttle-vs-Road-Speed-(D4)]] | V (shown = stored x 5 / 256) | High |
| `0x64D6` | [[P30 Lock-Up Re-Engage Throttle vs Road Speed (D4)|P30-Lock-Up-Re-Engage-Throttle-vs-Road-Speed-(D4)]] | V (shown = stored x 5 / 256) | High |
| `0x64EE` | [[P30 Lock-Up Throttle Open Threshold vs Road Speed (Clear)|P30-Lock-Up-Throttle-Open-Threshold-vs-Road-Speed-(Clear)]] | V above closed (shown = stored x 5 / 1024) | High |
| `0x64F8` | [[P30 Lock-Up Throttle Open Threshold vs Road Speed (Set)|P30-Lock-Up-Throttle-Open-Threshold-vs-Road-Speed-(Set)]] | V above closed (shown = stored x 5 / 1024) | High |
| `0x6502` | [[P30 Lock-Up Slip Control Throttle Low Limit (3rd Gear)|P30-Lock-Up-Slip-Control-Throttle-Low-Limit-(3rd-Gear)]] | V (shown = stored x 5 / 256) | Medium |
| `0x6510` | [[P30 Lock-Up Slip Control Throttle High Limit (3rd Gear)|P30-Lock-Up-Slip-Control-Throttle-High-Limit-(3rd-Gear)]] | V (shown = stored x 5 / 256) | Medium |
| `0x651E` | [[P30 Lock-Up Slip Control Throttle Low Limit (4th Gear)|P30-Lock-Up-Slip-Control-Throttle-Low-Limit-(4th-Gear)]] | V (shown = stored x 5 / 256) | Medium |
| `0x652C` | [[P30 Lock-Up Slip Control Throttle High Limit (4th Gear)|P30-Lock-Up-Slip-Control-Throttle-High-Limit-(4th-Gear)]] | V (shown = stored x 5 / 256) | Medium |
| `0x686C` | [[P30 Idle Valve In-Gear Addition vs Coolant Temp (Automatic)|P30-Idle-Valve-In-Gear-Addition-vs-Coolant-Temp-(Automatic)]] | % (shown = stored / 163.83) | High |
| `0x6887` | [[P30 Idle Valve In-Gear Addition vs Idle Target (Automatic)|P30-Idle-Valve-In-Gear-Addition-vs-Idle-Target-(Automatic)]] | % (shown = stored / 163.83) | High |
| `0x69A8` | [[P30 Shift-Up Indicator Condition Thresholds (Vacuum)|P30-Shift-Up-Indicator-Condition-Thresholds-(Vacuum)]] | kPa (shown = stored x 0.36105) | Medium |
| `0x69B0` | [[P30 Shift-Up Indicator Condition Thresholds (Manifold Pressure)|P30-Shift-Up-Indicator-Condition-Thresholds-(Manifold-Pressure)]] | kPa (shown = stored x 0.36105 + 11.43) | Medium |
| `0x69B2` | [[P30 Shift-Up Indicator Condition Thresholds (Throttle)|P30-Shift-Up-Indicator-Condition-Thresholds-(Throttle)]] | V (shown = stored x 5 / 256) | Medium |
| `0x69B4` | [[P30 Shift-Up Indicator Condition Thresholds (Engine Speed)|P30-Shift-Up-Indicator-Condition-Thresholds-(Engine-Speed)]] | RPM (low-cam rpm code) | Medium |
| `0x69B8` | [[P30 Shift-Up Indicator Condition Thresholds (Road Speed)|P30-Shift-Up-Indicator-Condition-Thresholds-(Road-Speed)]] | km/h (shown = stored) | Medium |
| `0x69BE` | [[P30 Shift-Up Indicator Road Speed by Gear and Condition|P30-Shift-Up-Indicator-Road-Speed-by-Gear-and-Condition]] | km/h (shown = stored) | High |
| `0x69DA` | [[P30 Shift-Up Indicator Road Speed (Cruise)|P30-Shift-Up-Indicator-Road-Speed-(Cruise)]] | km/h (shown = stored) | High |
| `0x6B07` | [[P30 A/T Brake Stall Ignition Retard vs Throttle|P30-A-T-Brake-Stall-Ignition-Retard-vs-Throttle]] | ° (shown = stored / 4) | High |
| `0x6B13` | [[P30 Tip-In Ignition Retard Gear Factor|P30-Tip-In-Ignition-Retard-Gear-Factor]] | (shown = stored / 128) | High |
