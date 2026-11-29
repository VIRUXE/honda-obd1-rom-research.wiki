The 5 tables of the category "VTEC" in `obd1-p30.xdf`. All categories: [[P30 type tables|P30-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x11CA` | [[P30 VTEC Minimum Coolant Temperature|P30-VTEC-Minimum-Coolant-Temperature]] | °C (temperature byte) | Hand-named, read from the code |
| `0x6432` | [[P30 VTEC Switch Points|P30-VTEC-Switch-Points]] | RPM (low-cam rpm code) | Hand-named, read from the code |
| `0x643A` | [[P30 VTEC Load Threshold (Copy 1)|P30-VTEC-Load-Threshold-(Copy-1)]] | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x6448` | [[P30 VTEC Load Threshold (Copy 2)|P30-VTEC-Load-Threshold-(Copy-2)]] | kPa (shown = stored x 0.36105 + 11.43) | Hand-named, read from the code |
| `0x6456` | [[P30 VTEC MAP Threshold Altitude Offset|P30-VTEC-MAP-Threshold-Altitude-Offset]] | kPa (shown = stored x 0.36105) | High |
