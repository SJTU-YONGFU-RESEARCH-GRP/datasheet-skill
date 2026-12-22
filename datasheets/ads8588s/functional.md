# ADS8588S — Functional Architecture & Operating Modes

> Extracted from [datasheet.pdf](./datasheet.pdf) (Section 8). Structured truth tables live in [modes.csv](./modes.csv), [transfer_function.json](./transfer_function.json), and [design_rules.json](./design_rules.json).

![Functional Block Diagram](./figures/figure_functional_block.png)
![Front-End Circuit Schematic](./figures/figure_52.png)

## Transfer Function (Binary Twos Complement)

| Input Range (V) | PFS (V) | NFS (V) | FSR (V) | LSB (µV) |
| --- | --- | --- | --- | --- |
| ±10 | +10 | −10 | 20 | 305.18 |
| ±5 | +5 | −5 | 10 | 152.59 |

## Oversampling Mode (`OS[2:0]`) & Power-Down / Interface Modes

See [modes.csv](./modes.csv) for all truth tables and [plot_stats.csv](./plot_stats.csv) for DC histogram statistics.
