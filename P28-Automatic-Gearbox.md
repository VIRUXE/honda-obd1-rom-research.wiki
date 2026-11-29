The 36 tables of the category "Automatic Gearbox" in `obd1-p28.xdf`. All categories: [[P28 type tables|P28-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x60FC` | [[P28 Automatic Gearbox|P28-Automatic-Gearbox]] | on / off | High |
| `0x6197` | [[P28 After-Start Enrichment Decay Rates (Auto, In Gear)|P28-After-Start-Enrichment-Decay-Rates-(Auto,-In-Gear)]] | per firing (shown = stored / 2097152) | Medium, carried from the P30 type |
| `0x652D` | [[P28 Gear Detection Thresholds|P28-Gear-Detection-Thresholds]] | km/h per 1000 rpm (shown = stored x 256000 / 1875000) | High, carried from the P30 type |
| `0x656A` | [[P28 Lock-Up Throttle Line Margin vs Road Speed|P28-Lock-Up-Throttle-Line-Margin-vs-Road-Speed]] | V (shown = stored x 5 / 256) | Medium, carried from the P30 type |
| `0x6578` | [[P28 A/T Gear Estimate 4-3 Downshift Speed vs Throttle|P28-A-T-Gear-Estimate-4-3-Downshift-Speed-vs-Throttle]] | km/h (shown = stored) | High |
| `0x658A` | [[P28 A/T Gear Estimate 3-4 Upshift Speed vs Throttle|P28-A-T-Gear-Estimate-3-4-Upshift-Speed-vs-Throttle]] | km/h (shown = stored) | High |
| `0x659C` | [[P28 A/T Gear Estimate 3-2 Downshift Speed vs Throttle|P28-A-T-Gear-Estimate-3-2-Downshift-Speed-vs-Throttle]] | km/h (shown = stored) | High |
| `0x65AE` | [[P28 A/T Gear Estimate 2-3 Upshift Speed vs Throttle|P28-A-T-Gear-Estimate-2-3-Upshift-Speed-vs-Throttle]] | km/h (shown = stored) | High |
| `0x65C0` | [[P28 A/T Gear Estimate 2-1 Downshift Speed vs Throttle|P28-A-T-Gear-Estimate-2-1-Downshift-Speed-vs-Throttle]] | km/h (shown = stored) | High |
| `0x65D2` | [[P28 A/T Gear Estimate 1-2 Upshift Speed vs Throttle|P28-A-T-Gear-Estimate-1-2-Upshift-Speed-vs-Throttle]] | km/h (shown = stored) | High |
| `0x65E4` | [[P28 A/T Gear Estimate Ratio Limits by Gear|P28-A-T-Gear-Estimate-Ratio-Limits-by-Gear]] | km/h per 1000 rpm (shown = 30141.4 / stored) | Medium |
| `0x65F4` | [[P28 Lock-Up Release Throttle vs Road Speed (D3)|P28-Lock-Up-Release-Throttle-vs-Road-Speed-(D3)]] | V (shown = stored x 5 / 256) | High, carried from the P30 type |
| `0x660C` | [[P28 Lock-Up Re-Engage Throttle vs Road Speed (D3)|P28-Lock-Up-Re-Engage-Throttle-vs-Road-Speed-(D3)]] | V (shown = stored x 5 / 256) | High, carried from the P30 type |
| `0x6624` | [[P28 Lock-Up Release Throttle vs Road Speed (D4)|P28-Lock-Up-Release-Throttle-vs-Road-Speed-(D4)]] | V (shown = stored x 5 / 256) | High |
| `0x663C` | [[P28 Lock-Up Re-Engage Throttle vs Road Speed (D4)|P28-Lock-Up-Re-Engage-Throttle-vs-Road-Speed-(D4)]] | V (shown = stored x 5 / 256) | High |
| `0x6654` | [[P28 Lock-Up Throttle Open Threshold vs Road Speed (Clear)|P28-Lock-Up-Throttle-Open-Threshold-vs-Road-Speed-(Clear)]] | V above closed (shown = stored x 5 / 1024) | High, carried from the P30 type |
| `0x665E` | [[P28 Lock-Up Throttle Open Threshold vs Road Speed (Set)|P28-Lock-Up-Throttle-Open-Threshold-vs-Road-Speed-(Set)]] | V above closed (shown = stored x 5 / 1024) | High, carried from the P30 type |
| `0x6668` | [[P28 Lock-Up Slip Duty Addition vs Throttle (3rd Gear)|P28-Lock-Up-Slip-Duty-Addition-vs-Throttle-(3rd-Gear)]] | % (shown = stored x 100 / 1023) | Medium |
| `0x6677` | [[P28 Lock-Up Slip Duty Addition vs Throttle (4th Gear)|P28-Lock-Up-Slip-Duty-Addition-vs-Throttle-(4th-Gear)]] | % (shown = stored x 100 / 1023) | Medium |
| `0x6686` | [[P28 Lock-Up Slip Control Throttle Low Limit (3rd Gear)|P28-Lock-Up-Slip-Control-Throttle-Low-Limit-(3rd-Gear)]] | V (shown = stored x 5 / 256) | Medium, carried from the P30 type |
| `0x6694` | [[P28 Lock-Up Slip Control Throttle High Limit (3rd Gear)|P28-Lock-Up-Slip-Control-Throttle-High-Limit-(3rd-Gear)]] | V (shown = stored x 5 / 256) | Medium, carried from the P30 type |
| `0x66A2` | [[P28 Lock-Up Slip Control Throttle Low Limit (4th Gear)|P28-Lock-Up-Slip-Control-Throttle-Low-Limit-(4th-Gear)]] | V (shown = stored x 5 / 256) | Medium, carried from the P30 type |
| `0x66B0` | [[P28 Lock-Up Slip Control Throttle High Limit (4th Gear)|P28-Lock-Up-Slip-Control-Throttle-High-Limit-(4th-Gear)]] | V (shown = stored x 5 / 256) | Medium, carried from the P30 type |
| `0x66BE` | [[P28 A/T Torque Reduction Ignition Factor vs Road Speed|P28-A-T-Torque-Reduction-Ignition-Factor-vs-Road-Speed]] | (shown = stored / 256) | Medium |
| `0x66C6` | [[P28 A/T Torque Reduction Ignition Recovery Step vs Speed|P28-A-T-Torque-Reduction-Ignition-Recovery-Step-vs-Speed]] | per 10.24 ms (shown = stored / 256) | Medium |
| `0x6AE2` | [[P28 Idle Valve In-Gear Addition vs Coolant Temp (Automatic)|P28-Idle-Valve-In-Gear-Addition-vs-Coolant-Temp-(Automatic)]] | % (shown = stored / 163.83) | High, carried from the P30 type |
| `0x6AFD` | [[P28 Idle Valve In-Gear Addition vs Idle Target (Automatic)|P28-Idle-Valve-In-Gear-Addition-vs-Idle-Target-(Automatic)]] | per column: Idle target (RPM): RPM; Opening (%): % | High, carried from the P30 type |
| `0x6C3C` | [[P28 Shift-Up Indicator Condition Thresholds (Vacuum)|P28-Shift-Up-Indicator-Condition-Thresholds-(Vacuum)]] | kPa (shown = stored x 0.36105) | Medium, carried from the P30 type |
| `0x6C44` | [[P28 Shift-Up Indicator Condition Thresholds (Manifold Pressure)|P28-Shift-Up-Indicator-Condition-Thresholds-(Manifold-Pressure)]] | kPa (shown = stored x 0.36105 + 11.43) | Medium, carried from the P30 type |
| `0x6C46` | [[P28 Shift-Up Indicator Condition Thresholds (Throttle)|P28-Shift-Up-Indicator-Condition-Thresholds-(Throttle)]] | V (shown = stored x 5 / 256) | Medium, carried from the P30 type |
| `0x6C48` | [[P28 Shift-Up Indicator Condition Thresholds (Engine Speed)|P28-Shift-Up-Indicator-Condition-Thresholds-(Engine-Speed)]] | RPM (low-cam rpm code) | Medium, carried from the P30 type |
| `0x6C4C` | [[P28 Shift-Up Indicator Condition Thresholds (Road Speed)|P28-Shift-Up-Indicator-Condition-Thresholds-(Road-Speed)]] | km/h (shown = stored) | Medium, carried from the P30 type |
| `0x6C52` | [[P28 Shift-Up Indicator Road Speed by Gear and Condition|P28-Shift-Up-Indicator-Road-Speed-by-Gear-and-Condition]] | km/h (shown = stored) | Medium, carried from the P30 type |
| `0x6DA0` | [[P28 Tip-In Ignition Retard Hold Count by Gear (Gear Index 1 to 5)|P28-Tip-In-Ignition-Retard-Hold-Count-by-Gear-(Gear-Index-1-to-5)]] | as stored (firings) | High |
| `0x6DC3` | [[P28 A/T Brake Stall Ignition Retard vs Throttle|P28-A-T-Brake-Stall-Ignition-Retard-vs-Throttle]] | ° (shown = stored / 4) | High, carried from the P30 type |
| `0x6DCF` | [[P28 Tip-In Ignition Retard Gear Factor|P28-Tip-In-Ignition-Retard-Gear-Factor]] | (shown = stored / 128) | High, carried from the P30 type |
