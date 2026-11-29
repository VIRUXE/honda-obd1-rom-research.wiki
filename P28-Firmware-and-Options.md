The 36 tables of the category "Firmware and Options" in `obd1-p28.xdf`. All categories: [[P28 type tables|P28-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x60E5` | [[P28 Adjuster Option: Trim from Analog Input 3C2h|P28-Adjuster-Option-Trim-from-Analog-Input-3C2h]] | on / off | Hand-named, read from the code |
| `0x60E5` | [[P28 Adjuster Option: Adjuster from Input 3CCh|P28-Adjuster-Option-Adjuster-from-Input-3CCh]] | on / off | Hand-named, read from the code |
| `0x60E5` | [[P28 Adjuster Option: Trim 2F1h from Input 3CBh|P28-Adjuster-Option-Trim-2F1h-from-Input-3CBh]] | on / off | Hand-named, read from the code |
| `0x60E5` | [[P28 Adjuster Option: Idle Valve Offset from Input 3CBh|P28-Adjuster-Option-Idle-Valve-Offset-from-Input-3CBh]] | on / off | Hand-named, read from the code |
| `0x60EA` | [[P28 Ignore Gearbox Variant Strap (Use Alternate Strap Bit)|P28-Ignore-Gearbox-Variant-Strap-(Use-Alternate-Strap-Bit)]] | on / off | Medium |
| `0x60ED` | [[P28 Load Ignition Retard Enable (Moving, Above 1750 rpm)|P28-Load-Ignition-Retard-Enable-(Moving,-Above-1750-rpm)]] | on / off | Medium, carried from the P30 type |
| `0x60EE` | [[P28 Part-Load Fuel Map Extended Region Enable|P28-Part-Load-Fuel-Map-Extended-Region-Enable]] | on / off | Low, carried from the P30 type |
| `0x60F1` | [[P28 Brake-Switch Alternator Control and P1.6 Output Enable|P28-Brake-Switch-Alternator-Control-and-P1.6-Output-Enable]] | on / off | Medium, carried from the P30 type |
| `0x60F3` | [[P28 Shift-Up Indicator by Variant Strap Enable|P28-Shift-Up-Indicator-by-Variant-Strap-Enable]] | on / off | Medium, carried from the P30 type |
| `0x60F4` | [[P28 Specification Code 20h Select|P28-Specification-Code-20h-Select]] | on / off | Medium |
| `0x60F5` | [[P28 Specification Code 02h Select|P28-Specification-Code-02h-Select]] | on / off | Medium |
| `0x60F6` | [[P28 Serial Data Idle Valve Byte Half Scale|P28-Serial-Data-Idle-Valve-Byte-Half-Scale]] | on / off | Hand-named, read from the code |
| `0x60F8` | [[P28 Individual Cylinder Fuel Trim Enable|P28-Individual-Cylinder-Fuel-Trim-Enable]] | on / off | High |
| `0x60FB` | [[P28 Test Mode|P28-Test-Mode]] | on / off | Medium |
| `0x60FE` | [[P28 Debug Mode: Calibration Set Select (O2/Idle Tables)|P28-Debug-Mode-Calibration-Set-Select-(O2-Idle-Tables)]] | on / off | Medium |
| `0x60FF` | [[P28 Debug Mode: Electrical Load Detector Fitted|P28-Debug-Mode-Electrical-Load-Detector-Fitted]] | on / off | High |
| `0x6100` | [[P28 Debug Mode: Torque Reduction Input Fitted (A/D Channel 5)|P28-Debug-Mode-Torque-Reduction-Input-Fitted-(A-D-Channel-5)]] | on / off | Low |
| `0x6101` | [[P28 Debug Mode: Unused Strap Substitute (No Effect)|P28-Debug-Mode-Unused-Strap-Substitute-(No-Effect)]] | on / off | Medium |
| `0x6102` | [[P28 Debug Mode: Shift-Up Indicator Enable|P28-Debug-Mode-Shift-Up-Indicator-Enable]] | on / off | Medium |
| `0x6103` | [[P28 Debug Mode: No A/T Lock-Up Control|P28-Debug-Mode-No-A-T-Lock-Up-Control]] | on / off | Medium |
| `0x6104` | [[P28 O2 Feedback Inhibit (Debug Mode) or Strap Enable|P28-O2-Feedback-Inhibit-(Debug-Mode)-or-Strap-Enable]] | on / off | Medium |
| `0x6105` | [[P28 Debug Mode: Serial Data Link Enable|P28-Debug-Mode-Serial-Data-Link-Enable]] | on / off | Medium |
| `0x6DE0` | [[P28 Idle Valve Fault Check Upper Current vs Battery|P28-Idle-Valve-Fault-Check-Upper-Current-vs-Battery]] | V at the sense input (shown = stored x 5 / 65536) | High, carried from the P30 type |
| `0x6DE6` | [[P28 Idle Valve Fault Check Lower Current vs Battery|P28-Idle-Valve-Fault-Check-Lower-Current-vs-Battery]] | V at the sense input (shown = stored x 5 / 65536) | High, carried from the P30 type |
| `0x6DEC` | [[P28 Idle Valve Fault Fuel Cut RPM vs Throttle|P28-Idle-Valve-Fault-Fuel-Cut-RPM-vs-Throttle]] | RPM (low-cam rpm code) | Medium |
| `0x6E18` | [[P28 Serial Link RAM Address List|P28-Serial-Link-RAM-Address-List]] | as stored | High, carried from the P30 type |
| `0x6F18` | [[P28 RAM Start-Up Values (1ADh to 1B8h)|P28-RAM-Start-Up-Values-(1ADh-to-1B8h)]] | as stored | High, carried from the P30 type |
| `0x6F24` | [[P28 Fault Confirmation Delay per Fault Index|P28-Fault-Confirmation-Delay-per-Fault-Index]] | as stored | High, carried from the P30 type |
| `0x6F55` | [[P28 Fault Code Numbers by Fault Index|P28-Fault-Code-Numbers-by-Fault-Index]] | as stored | High |
| `0x6F86` | [[P28 Data Link Identification Bytes|P28-Data-Link-Identification-Bytes]] | as stored | Low |
| `0x6F89` | [[P28 EGR Valve Command vs RPM (Test Mode)|P28-EGR-Valve-Command-vs-RPM-(Test-Mode)]] | V of lift above closed (shown = stored x 5 / 256) | Medium, carried from the P30 type |
| `0x6F95` | [[P28 Fault Recovery Counter Limits (Fault Bits 39-43)|P28-Fault-Recovery-Counter-Limits-(Fault-Bits-39-43)]] | as stored | High, carried from the P30 type |
| `0x6F9A` | [[P28 Injection Done Flag Reset Mask by Crank Position|P28-Injection-Done-Flag-Reset-Mask-by-Crank-Position]] | as stored | Medium, carried from the P30 type |
| `0x6FB2` | [[P28 Injection Phase by Crank Position Counter|P28-Injection-Phase-by-Crank-Position-Counter]] | ° crank (shown = stored x 30) | High, carried from the P30 type |
| `0x6FD0` | [[P28 Injector Output Sequence Check Table|P28-Injector-Output-Sequence-Check-Table]] | as stored | Medium, carried from the P30 type |
| `0x7E02` | [[P28 Debug Mode: High-Cam Ignition Map Always (Flag 227h.5)|P28-Debug-Mode-High-Cam-Ignition-Map-Always-(Flag-227h.5)]] | on / off | Hand-named, read from the code |
