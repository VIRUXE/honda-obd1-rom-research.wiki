The 8 tables of the category "Closed Loop" in `obd1-p30.xdf`. All categories: [[P30 type tables|P30-type-tables]].

| Address | Table | Units | How sure |
|---|---|---|---|
| `0x60BC` | [[P30 Long Term Fuel Trim Learning Rates|P30-Long-Term-Fuel-Trim-Learning-Rates]] | of the gap per step (shown = stored / 65536) | Medium |
| `0x60C8` | [[P30 Closed Loop Min Coolant Temp vs Intake Temp (Stopped)|P30-Closed-Loop-Min-Coolant-Temp-vs-Intake-Temp-(Stopped)]] | °C (temperature byte) | Medium |
| `0x60CC` | [[P30 Closed Loop Min Coolant Temp vs Intake Temp (Moving)|P30-Closed-Loop-Min-Coolant-Temp-vs-Intake-Temp-(Moving)]] | °C (temperature byte) | Medium |
| `0x60D0` | [[P30 Closed Loop Integral Update Interval (Lean, Rich)|P30-Closed-Loop-Integral-Update-Interval-(Lean,-Rich)]] | as stored (firings) | High |
| `0x60D2` | [[P30 Closed Loop Integral Step|P30-Closed-Loop-Integral-Step]] | % (shown = stored / 327.68) | High |
| `0x60EA` | [[P30 Closed Loop Proportional Step|P30-Closed-Loop-Proportional-Step]] | % (shown = stored / 327.68) | High |
| `0x63A3` | [[P30 Closed Loop Step by Adjustment Input|P30-Closed-Loop-Step-by-Adjustment-Input]] | % (shown = stored / 327.68) | Medium |
| `0x63D3` | [[P30 Closed Loop Step by Adjustment Input (Automatic)|P30-Closed-Loop-Step-by-Adjustment-Input-(Automatic)]] | % (shown = stored / 327.68) | Medium |
