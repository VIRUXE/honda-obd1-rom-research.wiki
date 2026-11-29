The 8 tables of the category "Outputs" in `obd1-p30.xdf`. All categories: [[P30 type tables|P30-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x6417` | [[P30 EGR Command Scaling by Analog Input|P30-EGR-Command-Scaling-by-Analog-Input]] | (shown = stored / 128) | Low |
| `0x641C` | [[P30 EGR Map Switch-On Delay vs MAP|P30-EGR-Map-Switch-On-Delay-vs-MAP]] | as stored (firings) | Medium |
| `0x6420` | [[P30 EGR Map Switch-Off Delay vs MAP|P30-EGR-Map-Switch-Off-Delay-vs-MAP]] | as stored (firings) | Medium |
| `0x6424` | [[P30 Fan and Alternator Control Thresholds (Engine Speed)|P30-Fan-and-Alternator-Control-Thresholds-(Engine-Speed)]] | RPM (low-cam rpm code) | Medium |
| `0x6426` | [[P30 Fan and Alternator Control Thresholds (Road Speed)|P30-Fan-and-Alternator-Control-Thresholds-(Road-Speed)]] | km/h (shown = stored) | Medium |
| `0x642C` | [[P30 Fan and Alternator Control Thresholds (Electrical Load)|P30-Fan-and-Alternator-Control-Thresholds-(Electrical-Load)]] | V (shown = stored x 5 / 256) | Medium |
| `0x6430` | [[P30 Fan and Alternator Control Thresholds (Coolant)|P30-Fan-and-Alternator-Control-Thresholds-(Coolant)]] | °C (temperature byte) | Medium |
| `0x75DC` | [[P30 EGR Valve Lift Target Map|P30-EGR-Valve-Lift-Target-Map]] | V above closed (shown = cell x 0.01953125) | Hand-named, read from the code |
