# ADS8588S — Application & Design Guide

> Extracted from [datasheet.pdf](./datasheet.pdf) (Sections 9–10). See also [datasheet.md](./datasheet.md), [bom.csv](./bom.csv), [equations.md](./equations.md), and [layout.md](./layout.md).

## 1 Application Overview

The ADS8588S enables high-precision simultaneous measurement of up to 8 analog signals in power-grid monitoring, protection relays, multi-phase motor control, and industrial DAQ systems without external high-voltage bipolar supplies or op-amp ADC drivers.

## 2 Typical Application Circuits

### Figure 84 — 8-Channel DAQ for Power Automation

![8-Channel DAQ for Power Automation](./figures/figure_84.png)

### Figure 85 — Balanced Input RC Low-Pass Filter

![Input RC Low-Pass Filter](./figures/figure_85.png)

### Figure 86 — External Reference Circuit (`REF5025`)

![External Reference Circuit](./figures/figure_86.png)

## 3 Design Requirements

- Output range of potential transformers (`PT`, ±10 V) and current transformers (`CT`, ±10 V)
- High input impedance (1 MΩ constant)
- Fundamental line frequency (50 Hz / 60 Hz)
- Number of harmonics to acquire (20 harmonics in worked example)
- Protection against surges/ESD/EFT beyond ±15 V clamp ratings

## 4 Detailed Design Procedure & Equations

1. **Minimum required bandwidth** for 20 harmonics on a 60-Hz power network:

$$
f_{\text{MIN}} = (20 + 1) \times 60\text{ Hz} = 1260\text{ Hz}
$$

   → Sample all 8 channels simultaneously at **20 kSPS**.

2. **Balanced input RC low-pass filter** (`R1 = R2 = 4.3 kΩ`, `C1 = 5.6 nF C0G/NP0 0603`):

$$
f_{-3\text{dB}} = \frac{1}{2\pi \times (R_1 + R_2) \times C_1} = \frac{1}{2\pi \times (4.3\text{ k}\Omega + 4.3\text{ k}\Omega) \times 5.6\text{ nF}} = 3.3\text{ kHz}
$$

   Matched source resistance on `AIN_nP` and `AIN_nGND` improves common-mode rejection and cancels offset error caused by input resistance; series resistors limit clamp current to within ±10 mA when inputs exceed ±15 V.

3. **Measured 50-Hz Spectrum (`Figure 87`):**

![Frequency Spectrum for 50 Hz](./figures/figure_87.png)

## 5 External Component / BOM Summary

Full machine-readable list: [bom.csv](./bom.csv).

| Pin / Block | Type | Value | Dielectric / Part | Quantity Rule | Purpose |
| --- | --- | --- | --- | --- | --- |
| `AVDD` (1, 37, 38, 48) | cap | 1 µF | X7R, 0603 | 1 per pin (4) | Analog supply decoupling |
| `DVDD` (23) | cap | 1 µF | X7R, 0603 | 1 | Digital supply decoupling |
| `REFCAPA/B` (44, 45) | cap | 10 µF | X7R, 0603 (low ESR) | 1 shared | Reference buffer decoupling |
| `REFIN/REFOUT` (42) | cap | 10 µF | X7R, 0603 | 1 (int ref) | Bandgap noise filter |
| `REGCAP1/2` (36, 39) | cap | 1 µF | X7R, 0603 | 1 each (2) | Internal regulator decoupling |
| `AIN_nP/GND` | R + C | 4.3 kΩ ×2, 5.6 nF | C0G/NP0, 0603 | per channel | Current limit & balanced RC LPF |
| External Ref | IC + RC | `REF5025`, 0.220 Ω, 100 Ω, 10 µF ×2, 1 µF | ceramic | optional | Lower-drift external 2.5-V ref |
