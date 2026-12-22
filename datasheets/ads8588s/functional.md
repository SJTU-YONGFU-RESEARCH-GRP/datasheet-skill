# ADS8588S — Functional Architecture & Modes

> See also [modes.csv](./modes.csv), [transfer_function.json](./transfer_function.json), and [design_rules.json](./design_rules.json).

![Functional Block Diagram](./figures/figure_functional_block.png)

![Figure 52](./figures/figure_52.png)

## Operating Modes & Truth Tables

| mode_category | pin_config | mode_name | os_ratio | snr_10v_db | snr_5v_db | bw_3db_10v_khz | bw_3db_5v_khz | max_throughput_ksps | notes | page |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OSR | OS[2:0]=000 | No OS | 1 | 92.7 | 92.2 | 24 | 16 | 200 | Default, zero latency | 28 |
| OSR | OS[2:0]=001 | OSR 2 | 2 | 93.5 | 92.5 | 23 | 15.7 | 100 | tCONV 8.4-8.8 µs | 28 |
| OSR | OS[2:0]=010 | OSR 4 | 4 | 94.5 | 93.4 | 19.2 | 14.5 | 50 | tCONV 17.5-18.5 µs | 28 |
| OSR | OS[2:0]=011 | OSR 8 | 8 | 95.6 | 94.3 | 11.2 | 10.6 | 25 | tCONV 36-38 µs | 28 |
| OSR | OS[2:0]=100 | OSR 16 | 16 | 96.4 | 95.5 | 5.6 | 5.6 | 12.5 | tCONV 73-77 µs | 28 |
| OSR | OS[2:0]=101 | OSR 32 | 32 | 96.8 | 96.4 | 2.8 | 2.8 | 6.25 | tCONV 148-155 µs | 28 |
| OSR | OS[2:0]=110 | OSR 64 | 64 | 97.1 | 96.9 | 1.4 | 1.4 | 3.125 | tCONV 298-311 µs | 28 |
| OSR | OS[2:0]=111 | Invalid |  |  |  |  |  |  | Do not use | 28 |
| POWER | STBY=1, RANGE=1 | Normal (±10 V) |  |  |  |  |  | 200 | Active conversion, ±10 V input | 34 |
| POWER | STBY=1, RANGE=0 | Normal (±5 V) |  |  |  |  |  | 200 | Active conversion, ±5 V input | 34 |
| POWER | STBY=0, RANGE=1 | Standby |  |  |  |  |  |  | ~19 mW typ, ref/reg stay on, 100 µs wake | 38 |
| POWER | STBY=0, RANGE=0 | Shutdown |  |  |  |  |  |  | ~1 µW typ, full power-down, 50/13 ms + RESET wake | 38 |
| INTERFACE | PAR/SER/BYTE SEL=0, DB15=out | Parallel (16-bit) |  |  |  |  |  | 200 | DB[15:0] output bus | 35 |
| INTERFACE | PAR/SER/BYTE SEL=1, DB15/BYTE SEL=1 | Parallel Byte (8-bit) |  |  |  |  |  | 200 | DB[7:0], DB14/HBEN selects MSB/LSB first | 35 |
| INTERFACE | PAR/SER/BYTE SEL=1, DB15/BYTE SEL=0 | Serial (SPI-like) |  |  |  |  |  | 200 | DOUTA (ch1-4) & DOUTB (ch5-8), tie DB[14:9,6:0] low | 35 |

## DC Histogram Statistics

| figure_id | title | condition | mean_lsb | sigma_lsb | num_hits | page |
| --- | --- | --- | --- | --- | --- | --- |
| figure_13 | DC Histogram of Codes (±10 V) | VIN = 0 V, No OS | -0.14 | 0.51 | 4096 | 18 |
| figure_14 | DC Histogram of Codes (±5 V) | VIN = 0 V, No OS | -0.02 | 0.54 | 4096 | 18 |
| figure_72 | DC Histogram for OSR2 | OSR = 2 | -0.52 | 0.47 |  | 45 |
| figure_73 | DC Histogram for OSR4 | OSR = 4 | -0.33 | 0.41 |  | 45 |
| figure_74 | DC Histogram for OSR8 | OSR = 8 | -0.49 | 0.36 |  | 45 |
| figure_75 | DC Histogram for OSR16 | OSR = 16 | -0.16 | 0.33 |  | 45 |
| figure_76 | DC Histogram for OSR32 | OSR = 32 | -0.11 | 0.32 |  | 45 |
| figure_77 | DC Histogram for OSR64 | OSR = 64 | -0.03 | 0.31 |  | 45 |
