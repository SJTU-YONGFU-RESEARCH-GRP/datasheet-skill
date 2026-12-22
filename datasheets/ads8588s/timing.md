# ADS8588S — Timing Specifications & Diagrams

> Extracted from [datasheet.pdf](./datasheet.pdf) (Sections 7.6–7.19, Figures 1–9). Machine-readable rows: [specs.csv](./specs.csv) and [specs.json](./specs.json).

## Global Timing Test Conditions

Min/max at `TA = –40°C to +125°C`, typ at `TA = 25°C`, `AVDD = 5 V`, `2.3 V ≤ DVDD ≤ 5.25 V`, `VREF = 2.5 V` (internal), load capacitance = `20 pF`, `fSAMPLE = 200 kSPS` (unless otherwise noted).

## Timing Diagrams

### Figure 1 — CONVST Control
![CONVST Control Timing](./figures/figure_01.png)

### Figure 2 — Data Read Operation
![Data Read Operation Timing](./figures/figure_02.png)

### Figure 3 — Parallel Data Read (`CS` and `RD` Tied)
![Parallel Tied Timing](./figures/figure_03.png)

### Figure 4 — Parallel Data Read (`CS` and `RD` Separate)
![Parallel Separate Timing](./figures/figure_04.png)

### Figure 5 — Serial Data Read
![Serial Data Read Timing](./figures/figure_05.png)

### Figure 6 — Byte Mode Data Read
![Byte Mode Data Read Timing](./figures/figure_06.png)

### Figure 7 — Oversampling Mode
![Oversampling Mode Timing](./figures/figure_07.png)

### Figure 8 — Exit Standby Mode
![Exit Standby Mode Timing](./figures/figure_08.png)

### Figure 9 — Exit Shutdown Mode
![Exit Shutdown Mode Timing](./figures/figure_09.png)

## Key Timing Summary

| Mode | Symbol | Parameter | Min | Typ | Max | Unit |
| --- | --- | --- | --- | --- | --- | --- |
| CONVST | `tACQ` | Acquisition time | 1 | — | — | µs |
| CONVST | `tPH_CN` / `tPL_CN` | CONVST high / low pulse | 25 | — | — | ns |
| CONVST | `tPH_RST` | RESET pulse high time | 50 | — | — | ns |
| CONVST | `tD_CNAB` | Delay between CONVSTA & CONVSTB | — | — | 500 | µs |
| Read | `tDZ_CNCS` | CONVST rising to CS falling (during conv) | 10 | — | — | ns |
| Read | `tDZ_CSBSY` | CS rising to BUSY falling (during conv) | 40 | — | — | ns |
| Read | `tSU_BSYCS` | BUSY falling to CS falling (after conv) | 0 | — | — | ns |
| Parallel | `tPL_RD` / `tPH_RD` | RD low / high time | 15 | — | — | ns |
| Parallel | `tD_RDDB` | RD falling to new data on DB | — | — | 17 | ns |
| Serial | `tSCLK` | SCLK period (20 MHz max) | 50 | — | — | ns |
| Serial | `tD_CKDO` | SCLK rising to valid DOUTA/B | — | — | 15 | ns |
| OSR | `tSU_OS` / `tHT_OS` | OSx setup / hold to BUSY falling | 20 | — | — | ns |
| Standby | `tD_STBYCN` | STBY rising to CONVST rising | 100 | — | — | µs |
| Shutdown | `tD_SDRST` | STBY rising to RESET (int / ext ref) | 50 / 13 | — | — | ms |
| Shutdown | `tD_RSTCN` | RESET falling to CONVST rising | 25 | — | — | µs |
| Cycle | `tCYC` | ADC cycle (par / dual-ser during conv) | 5 | — | — | µs |
| Conv Time | `tCONV` | BUSY high (No OS / OSR16 / OSR64) | 3.7 / 73 / 298 | 3.8 / — / — | 3.9 / 77 / 311 | µs |
