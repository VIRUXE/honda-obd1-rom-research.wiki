The 5 tables of the category "VTEC" in `obd1-p28.xdf`. All categories: [[P28 type tables|P28-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x60FA` | [[P28 VTEC Speed Check Disabled|P28-VTEC-Speed-Check-Disabled]] | on / off | High |
| `0x6542` | [[P28 VTEC Switch Points|P28-VTEC-Switch-Points]] | RPM (low-cam rpm code) | Hand-named, read from the code |
| `0x654A` | [[P28 VTEC Load Threshold (Copy 1)|P28-VTEC-Load-Threshold-(Copy-1)]] | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x6558` | [[P28 VTEC Load Threshold (Copy 2)|P28-VTEC-Load-Threshold-(Copy-2)]] | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x6566` | [[P28 VTEC MAP Threshold Altitude Offset|P28-VTEC-MAP-Threshold-Altitude-Offset]] | kPa (shown = stored x 0.36105) | High, carried from the P30 type |
