# ADS8588S — Functional Architecture & Operating Modes

> Extracted from [datasheet.pdf](./datasheet.pdf) (Section 8). Structured truth tables live in [modes.csv](./modes.csv), [transfer_function.json](./transfer_function.json), and [design_rules.json](./design_rules.json).

## 1 Functional Block Diagram

![Functional Block Diagram](./figures/figure_functional_block.png)

Each channel includes: input clamp (±15 V, 7-kV HBM ESD) → constant 1-MΩ resistive input → PGA → 3rd-order Butterworth anti-aliasing LPF (24 kHz for ±10 V, 16 kHz for ±5 V) → ADC driver → 16-bit SAR ADC.

![Front-End Circuit Schematic](./figures/figure_52.png)

## 2 ADC Transfer Function (Binary Twos Complement)

| Input Range (V) | PFS (V) | NFS (V) | FSR (V) | LSB (µV) |
| --- | --- | --- | --- | --- |
| ±10 | +10 | −10 | 20 | 305.18 |
| ±5 | +5 | −5 | 10 | 152.59 |

$$
\text{LSB} = \frac{\text{FSR}}{2^{16}} = \frac{\text{FSR}}{65536}
$$

## 3 Oversampling Mode (`OS[2:0]` — Table 1)

| `OS[2:0]` | OS Ratio | SNR ±10 V (dB) | SNR ±5 V (dB) | −3 dB BW ±10 V (kHz) | −3 dB BW ±5 V (kHz) | Max Throughput (kSPS/ch) |
| --- | --- | --- | --- | --- | --- | --- |
| `000` | No OS | 92.7 | 92.2 | 24 | 16 | 200 |
| `001` | 2 | 93.5 | 92.5 | 23 | 15.7 | 100 |
| `010` | 4 | 94.5 | 93.4 | 19.2 | 14.5 | 50 |
| `011` | 8 | 95.6 | 94.3 | 11.2 | 10.6 | 25 |
| `100` | 16 | 96.4 | 95.5 | 5.6 | 5.6 | 12.5 |
| `101` | 32 | 96.8 | 96.4 | 2.8 | 2.8 | 6.25 |
| `110` | 64 | 97.1 | 96.9 | 1.4 | 1.4 | 3.125 |
| `111` | Invalid | — | — | — | — | — |

> **Mandatory rule:** Tie `CONVSTA` and `CONVSTB` together in oversampling mode. Printed DC histogram stats across OSR2–OSR64 are recorded in [plot_stats.csv](./plot_stats.csv).

## 4 Power-Down & Range Control (`STBY` / `RANGE`)

| Mode | `STBY` | `RANGE` | Typical Power | Wake-Up Recovery |
| --- | --- | --- | --- | --- |
| Normal (±10 V) | `1` | `1` | ~88.5 mW (200 kSPS, int ref) | — |
| Normal (±5 V) | `1` | `0` | ~88.5 mW (200 kSPS, int ref) | — |
| Standby | `0` | `1` | ~19 mW (ref/reg stay on) | ≥ 100 µs (`tD_STBYCN`) |
| Shutdown | `0` | `0` | ~1 µW (all off) | ≥ 50 ms (int ref) / 13 ms (ext ref) + `RESET` |

## 5 Digital Interface Modes

| Mode | `PAR/SER/BYTE SEL` | `DB15/BYTE SEL` | `RD/SCLK` Function | Active Data Pins |
| --- | --- | --- | --- | --- |
| Parallel (16-bit) | `0` | Output (`DB15`) | Active-low `RD` | `DB[15:0]` |
| Parallel Byte (8-bit) | `1` | `1` | Active-low `RD` | `DB[7:0]` (`DB14/HBEN` selects byte order) |
| Serial | `1` | `0` | `SCLK` input | `DOUTA` (ch 1–4), `DOUTB` (ch 5–8); tie unused `DB` low |
