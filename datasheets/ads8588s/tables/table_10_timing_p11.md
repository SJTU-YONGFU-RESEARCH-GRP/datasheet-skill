### 7.6–7.19 Timing & Switching Summary

> **Conditions:** TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS

| symbol | parameter | test_conditions | global_conditions | min | typ | max | unit |
| --- | --- | --- | --- | --- | --- | --- | --- |
| tACQ | Acquisition time | BUSY falling to trailing CONVST rising | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 1 |  |  | µs |
| tPH_CN | CONVSTA/B pulse high time |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 25 |  |  | ns |
| tPL_CN | CONVSTA/B pulse low time |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 25 |  |  | ns |
| tSU_BSYCS | Setup: BUSY falling to CS falling |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 0 |  |  | ns |
| tSU_RSTCN | Setup: RESET falling to first CONVST rising |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 25 |  |  | ns |
| tPH_RST | RESET pulse high time |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 50 |  |  | ns |
| tD_CNAB | Delay between rising edges of CONVSTA and CONVSTB |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS |  |  | 500 | µs |
| tDZ_CNCS | Delay: CONVST rising to CS falling (read during conv) |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 10 |  |  | ns |
| tDZ_CSBSY | Delay: CS rising to BUSY falling (end read during conv) |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 40 |  |  | ns |
| tSU_BSYCS | Setup: BUSY falling to CS falling (read after conv) |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 0 |  |  | ns |
| tD_CSCN | Delay: CS rising to CONVST rising (end read after conv) |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 10 |  |  | ns |
| tPH_CS/RD | CS and RD high time |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 15 |  |  | ns |
| tPL_CS/RD | CS and RD low time |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 15 |  |  | ns |
| tHT_RDDB/CSDB | Hold: RD/CS rising to DB[15:0] invalid |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 2.5 |  |  | ns |
| tSU_CSRD | Setup: CS falling to RD falling |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 0 |  |  | ns |
| tHT_RDCS | Hold: RD rising to CS rising |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 0 |  |  | ns |
| tPL_RD | RD low time |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 15 |  |  | ns |
| tPH_RD | RD high time |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 15 |  |  | ns |
| tHT_CSDB | Hold: CS rising to DB[15:0] invalid |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 6 |  |  | ns |
| tHT_RDDB | Hold: RD rising to DB[15:0] invalid |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 2.5 |  |  | ns |
| tSCLK | SCLK period |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 50 |  |  | ns |
| tPH_SCLK | SCLK high time |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 0.45 |  | 0.55 | tSCLK |
| tPL_SCLK | SCLK low time |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 0.45 |  | 0.55 | tSCLK |
| tHT_CKDO | Hold: SCLK rising to DOUTA/B invalid |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 7 |  |  | ns |
| tSU_CSCK | Setup: CS falling to first SCLK edge |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 8 |  |  | ns |
| tHT_CKCS | Hold: last SCLK edge to CS high |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 10 |  |  | ns |
| tHT_OS | Hold: BUSY falling to OSx |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 20 |  |  | ns |
| tSU_OS | Setup: BUSY falling to OSx |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 20 |  |  | ns |
| tD_STBYCN | Delay: STBY rising to CONVST rising |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 100 |  |  | µs |
| tD_SDRST | Delay: STBY rising to RESET rising (Internal ref) |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 50 |  |  | ms |
| tD_SDRST | Delay: STBY rising to RESET rising (External ref) |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 13 |  |  | ms |
| tPH_RST | RESET high time |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 50 |  |  | ns |
| tD_RSTCN | Delay: RESET falling to CONVST rising |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 25 |  |  | µs |
| tCYC | ADC cycle time (par / dual-serial during conv) | No OS | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 5 |  |  | µs |
| tCYC | ADC cycle time (dual-serial after conv) | No OS | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 9.7 |  |  | µs |
| tCYC | ADC cycle time (single-serial after conv) | No OS | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 15 |  |  | µs |
| tCONV | Conversion time: BUSY high | No OS | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 3.7 | 3.8 | 3.9 | µs |
| tCONV | Conversion time: BUSY high | OS = 2 | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 8.4 |  | 8.8 | µs |
| tCONV | Conversion time: BUSY high | OS = 4 | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 17.5 |  | 18.5 | µs |
| tCONV | Conversion time: BUSY high | OS = 8 | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 36 |  | 38 | µs |
| tCONV | Conversion time: BUSY high | OS = 16 | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 73 |  | 77 | µs |
| tCONV | Conversion time: BUSY high | OS = 32 | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 148 |  | 155 | µs |
| tCONV | Conversion time: BUSY high | OS = 64 | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS | 298 |  | 311 | µs |
| tD_CNBSY | Delay: trailing CONVST rising to BUSY rising |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS |  |  | 15 | ns |
| tD_CSDB/RDDB | Delay: CS/RD falling to DB[15:0] valid |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS |  |  | 12 | ns |
| tDHZ_CSDB/RDDB | Delay: CS/RD rising to DB[15:0] tri-state |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS |  |  | 12 | ns |
| tD_CSDB | Delay: CS falling to DB[15:0] valid |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS |  |  | 12 | ns |
| tD_RDDB | Delay: RD falling to new data on DB[15:0] |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS |  |  | 17 | ns |
| tD_CSDO | Delay: CS falling to DOUTA/B enable |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS |  |  | 12 | ns |
| tD_CKDO | Delay: SCLK rising to valid DOUTA/B |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS |  |  | 15 | ns |
| tDZ_CSDO | Delay: CS rising to DOUTA/B tri-state |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS |  |  | 12 | ns |
| tDZ_CKFD | Delay: 16th SCLK falling to FRSTDATA falling |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS |  |  | 15 | ns |
| tD_CSDB | Delay: CS falling to DB[7:0] valid |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS |  |  | 12 | ns |
| tD_RDDB | Delay: RD falling to new data on DB[7:0] |  | TA = –40°C to +125°C, typ TA = 25°C, AVDD = 5 V, 2.3 V ≤ DVDD ≤ 5.25 V, VREF = 2.5 V (internal), load = 20 pF, fSAMPLE = 200 kSPS |  |  | 17 | ns |
