The 35 tables of the category "Firmware and Options" in `obd1-p30.xdf`. All categories: [[P30 type tables|P30-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x5EEE` | [[P30 Data Link Specification Bit (Automatic)|P30-Data-Link-Specification-Bit-(Automatic)]] | on / off | Hand-named, read from the code |
| `0x6000` | [[P30 Adjuster Option: Trim from Analog Input 3C2h|P30-Adjuster-Option-Trim-from-Analog-Input-3C2h]] | on / off | Hand-named, read from the code |
| `0x6000` | [[P30 Adjuster Option: Adjuster from Input 3CCh|P30-Adjuster-Option-Adjuster-from-Input-3CCh]] | on / off | Hand-named, read from the code |
| `0x6000` | [[P30 Adjuster Option: Trim 2F1h from Input 3CBh|P30-Adjuster-Option-Trim-2F1h-from-Input-3CBh]] | on / off | Hand-named, read from the code |
| `0x6000` | [[P30 Adjuster Option: Idle Valve Offset from Input 3CBh|P30-Adjuster-Option-Idle-Valve-Offset-from-Input-3CBh]] | on / off | Hand-named, read from the code |
| `0x6007` | [[P30 Load Ignition Retard Enable (Moving, Above 1750 rpm)|P30-Load-Ignition-Retard-Enable-(Moving,-Above-1750-rpm)]] | on / off | Medium |
| `0x6008` | [[P30 Part-Load Fuel Map Extended Region Enable|P30-Part-Load-Fuel-Map-Extended-Region-Enable]] | on / off | Low |
| `0x600A` | [[P30 Brake-Switch Alternator Control and P1.6 Output Enable|P30-Brake-Switch-Alternator-Control-and-P1.6-Output-Enable]] | on / off | Medium |
| `0x600C` | [[P30 Shift-Up Indicator by Variant Strap Enable|P30-Shift-Up-Indicator-by-Variant-Strap-Enable]] | on / off | Medium |
| `0x600D` | [[P30 O2 Feedback Inhibit Strap Enable|P30-O2-Feedback-Inhibit-Strap-Enable]] | on / off | Medium |
| `0x600E` | [[P30 O2 Feedback Inhibit Strap Enable (Variant Strap Set)|P30-O2-Feedback-Inhibit-Strap-Enable-(Variant-Strap-Set)]] | on / off | Medium |
| `0x600F` | [[P30 Ignore Gearbox Variant Strap (Use Alternate Strap Bit)|P30-Ignore-Gearbox-Variant-Strap-(Use-Alternate-Strap-Bit)]] | on / off | Medium |
| `0x6012` | [[P30 Debug Mode: Automatic Gearbox|P30-Debug-Mode-Automatic-Gearbox]] | on / off | High |
| `0x6014` | [[P30 Debug Mode: Calibration Set Select (O2/Idle Tables)|P30-Debug-Mode-Calibration-Set-Select-(O2-Idle-Tables)]] | on / off | Medium |
| `0x6015` | [[P30 Debug Mode: Electrical Load Detector Fitted|P30-Debug-Mode-Electrical-Load-Detector-Fitted]] | on / off | High |
| `0x6016` | [[P30 Debug Mode: Torque Reduction Input Fitted (A/D Channel 5)|P30-Debug-Mode-Torque-Reduction-Input-Fitted-(A-D-Channel-5)]] | on / off | Low |
| `0x6017` | [[P30 Debug Mode: Unused Strap Substitute (No Effect)|P30-Debug-Mode-Unused-Strap-Substitute-(No-Effect)]] | on / off | Medium |
| `0x6018` | [[P30 Debug Mode: Shift-Up Indicator Enable|P30-Debug-Mode-Shift-Up-Indicator-Enable]] | on / off | Medium |
| `0x6019` | [[P30 Debug Mode: No A/T Lock-Up Control|P30-Debug-Mode-No-A-T-Lock-Up-Control]] | on / off | Medium |
| `0x601A` | [[P30 Debug Mode: O2 Feedback Inhibit|P30-Debug-Mode-O2-Feedback-Inhibit]] | on / off | Medium |
| `0x601B` | [[P30 Debug Mode: Serial Data Link Enable|P30-Debug-Mode-Serial-Data-Link-Enable]] | on / off | Medium |
| `0x640B` | [[P30 EGR Valve Command vs RPM (Test Mode)|P30-EGR-Valve-Command-vs-RPM-(Test-Mode)]] | V of lift above closed (shown = stored x 5 / 256) | Medium |
| `0x6B24` | [[P30 Idle Valve Fault Check Upper Current vs Battery|P30-Idle-Valve-Fault-Check-Upper-Current-vs-Battery]] | V at the sense input (shown = stored x 5 / 65536) | High |
| `0x6B2A` | [[P30 Idle Valve Fault Check Lower Current vs Battery|P30-Idle-Valve-Fault-Check-Lower-Current-vs-Battery]] | V at the sense input (shown = stored x 5 / 65536) | High |
| `0x6B30` | [[P30 Idle Valve Fault Fuel Cut RPM vs Throttle|P30-Idle-Valve-Fault-Fuel-Cut-RPM-vs-Throttle]] | RPM (low-cam rpm code) | Medium |
| `0x6B5C` | [[P30 Serial Link RAM Address List|P30-Serial-Link-RAM-Address-List]] | as stored | High |
| `0x6C5C` | [[P30 RAM Start-Up Values (1A9h to 1B4h)|P30-RAM-Start-Up-Values-(1A9h-to-1B4h)]] | as stored | High |
| `0x6C68` | [[P30 Fault Confirmation Delay per Fault Index|P30-Fault-Confirmation-Delay-per-Fault-Index]] | as stored | High |
| `0x6C99` | [[P30 Fault Code Numbers by Fault Index|P30-Fault-Code-Numbers-by-Fault-Index]] | as stored | High |
| `0x6CCA` | [[P30 Data Link Identification Bytes|P30-Data-Link-Identification-Bytes]] | as stored | Low |
| `0x6CCD` | [[P30 Fault Recovery Counter Limits (Fault Bits 39-43)|P30-Fault-Recovery-Counter-Limits-(Fault-Bits-39-43)]] | as stored | High |
| `0x6CD2` | [[P30 Injection Done Flag Reset Mask by Crank Position|P30-Injection-Done-Flag-Reset-Mask-by-Crank-Position]] | as stored | Medium |
| `0x6CEA` | [[P30 Injection Phase by Crank Position Counter|P30-Injection-Phase-by-Crank-Position-Counter]] | ° crank (shown = stored x 30) | High |
| `0x6D08` | [[P30 RPM Code Octave Crank Period Thresholds|P30-RPM-Code-Octave-Crank-Period-Thresholds]] | per column: 1000 rpm: RPM; 2000 rpm: RPM; 4000 rpm: RPM; 8000 rpm: RPM; End: as stored | High |
| `0x6D12` | [[P30 Injector Output Sequence Check Table|P30-Injector-Output-Sequence-Check-Table]] | as stored | Medium |
