# ADS8588S — Engineering Summary

> **Source:** [datasheet.pdf](./datasheet.pdf) (`SBAS642A`, Dec 2016 / Rev A Apr 2017, Production Data, Texas Instruments)
> **Bundle:** [README.md](./README.md) · [datasheet.md](./datasheet.md) · [application.md](./application.md) · [functional.md](./functional.md) · [timing.md](./timing.md) · [layout.md](./layout.md) · [equations.md](./equations.md) · [specs.csv](./specs.csv) · [pins.csv](./pins.csv) · [package.csv](./package.csv) · [bom.csv](./bom.csv) · [modes.csv](./modes.csv) · [plot_stats.csv](./plot_stats.csv) · [design_rules.json](./design_rules.json) · [fidelity_report.json](./fidelity_report.json) · [plot_data/](./plot_data/)

## Overview

The **ADS8588S** is an 8-channel, simultaneous-sampling, 16-bit SAR ADC data acquisition (DAQ) system operating up to **200 kSPS per channel** from a single **5-V analog supply** (`AVDD = 4.75–5.25 V`, `DVDD = 2.3 V to AVDD`).

## Headline Specifications

| Parameter | Spec | Conditions / Notes |
| --- | --- | --- |
| Resolution / NMC | 16 bits | No missing codes |
| Channels | 8 simultaneous | Single-ended (`AIN_nP` − `AIN_nGND`) |
| Input Ranges | ±10 V / ±5 V | Pin-programmable (`RANGE`) |
| Input Impedance | 1 MΩ (0.85–1.15 MΩ) | Independent of `fS` and range |
| Max Throughput | 200 kSPS/ch | Zero-latency conversion |
| DNL / INL (typ) | ±0.35 / ±0.45 LSB | Max ±0.5 / ±1.5 LSB |
| SNR (typ, ±10 V) | 92.7 dB (No OS) / 96.4 dB (OSR=16) | THD −114 dB typ |
| Offset / Gain Drift | ±0.3 ppm/°C typ (±3 max) / ±6 ppm/°C typ | External ref |
| Internal Reference | 2.5 V ± 2.5 mV | 7.5 ppm/°C typ drift (`REFCAP` = 4.0 V) |
| Temp Range / Package | −40°C to +125°C | 64-Pin LQFP (`PM`, 10 × 10 mm) |

![Simplified Block Diagram](./figures/figure_00_simplified_block.png)
