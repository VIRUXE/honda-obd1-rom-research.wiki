The 11 tables of the category "Closed Loop" in `obd1-p28.xdf`. All categories: [[P28 type tables|P28-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x60EB` | [[P28 Oxygen Sensor Enabled|P28-Oxygen-Sensor-Enabled]] | on / off | Medium |
| `0x61B7` | [[P28 Long Term Fuel Trim Learning Rates|P28-Long-Term-Fuel-Trim-Learning-Rates]] | of the gap per step (shown = stored / 65536) | Medium, carried from the P30 type |
| `0x61C3` | [[P28 Closed Loop Min Coolant Temp vs Intake Temp (Stopped)|P28-Closed-Loop-Min-Coolant-Temp-vs-Intake-Temp-(Stopped)]] | °C (temperature byte) | Medium |
| `0x61C7` | [[P28 Closed Loop Min Coolant Temp vs Intake Temp (Moving)|P28-Closed-Loop-Min-Coolant-Temp-vs-Intake-Temp-(Moving)]] | °C (temperature byte) | Medium |
| `0x61CB` | [[P28 Closed Loop Min Coolant Temp vs Intake Temp (Above 56 km/h)|P28-Closed-Loop-Min-Coolant-Temp-vs-Intake-Temp-(Above-56-km-h)]] | °C (temperature byte) | Medium |
| `0x61CF` | [[P28 Closed Loop Integral Step|P28-Closed-Loop-Integral-Step]] | % (shown = stored / 327.68) | High |
| `0x61E7` | [[P28 Closed Loop Proportional Step|P28-Closed-Loop-Proportional-Step]] | % (shown = stored / 327.68) | High |
| `0x61FF` | [[P28 Closed Loop Integral Step (Second Set)|P28-Closed-Loop-Integral-Step-(Second-Set)]] | % (shown = stored / 327.68) | High |
| `0x6217` | [[P28 Closed Loop Proportional Step (Second Set)|P28-Closed-Loop-Proportional-Step-(Second-Set)]] | % (shown = stored / 327.68) | High |
| `0x64CD` | [[P28 Closed Loop Step by Adjustment Input|P28-Closed-Loop-Step-by-Adjustment-Input]] | % (shown = stored / 327.68) | Medium, carried from the P30 type |
| `0x64FD` | [[P28 Closed Loop Step by Adjustment Input (Automatic)|P28-Closed-Loop-Step-by-Adjustment-Input-(Automatic)]] | % (shown = stored / 327.68) | Medium, carried from the P30 type |
