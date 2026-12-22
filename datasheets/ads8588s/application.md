# ADS8588S — Application & Design Guide

> See also [datasheet.md](./datasheet.md), [bom.csv](./bom.csv), [equations.md](./equations.md), and [layout.md](./layout.md).

## Design Equations

**Input Leakage Current** (p. 8):

$$
I_{\text{lkg(in)}} = \frac{V_{\text{IN}} - 2}{R_{\text{IN}}}
$$

**ADC LSB Size** (p. 33):

$$
\text{LSB} = \frac{\text{FSR}}{2^{16}} = \frac{\text{FSR}}{65536}
$$

**Equation 1 — Minimum Required Front-End Bandwidth** (p. 49):

$$
f_{\text{MIN}} = (20 + 1) \times 60\text{ Hz} = 1260\text{ Hz}
$$

**Equation 2 — Balanced Input RC Low-Pass Filter Cutoff** (p. 49):

$$
f_{-3\text{dB}} = \frac{1}{2\pi \times (R_1 + R_2) \times C_1} = \frac{1}{2\pi \times (4.3\text{ k}\Omega + 4.3\text{ k}\Omega) \times 5.6\text{ nF}} = 3.3\text{ kHz}
$$

## External Component / BOM Summary

| ref_pin_or_block | component_type | recommended_value | dielectric_or_part | quantity_rule | purpose | source_section | page |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AVDD (pins 1, 37, 38, 48) | capacitor | 1 µF | X7R ceramic, 0603 | 1 per AVDD pin (4 total) | Analog supply decoupling to AGND | 11.1 | 52 |
| DVDD (pin 23) | capacitor | 1 µF | X7R ceramic, 0603 | 1 | Digital supply decoupling to AGND pin 26 | 11.1 | 52 |
| REFCAPA/REFCAPB (pins 44, 45) | capacitor | 10 µF | X7R ceramic, 0603 (low ESR) | 1 shared (pins shorted) | Internal reference buffer decoupling to REFGND (no vias) | 11.1 | 52 |
| REFIN/REFOUT (pin 42) | capacitor | 10 µF | X7R ceramic, 0603 | 1 (internal ref mode) | Internal bandgap noise band-limiting cap to REFGND (no vias) | 11.1 | 52 |
| REFIN/REFOUT (pin 42) | capacitor | 100 nF | ceramic | 1 per slave device | Bypass cap when sharing single reference across multiple ADCs | 8.3.8.3 | 32 |
| REGCAP1 (pin 36) | capacitor | 1 µF | X7R ceramic, 0603 | 1 | Internal regulator 1 decoupling to AGND | 11.1 | 52 |
| REGCAP2 (pin 39) | capacitor | 1 µF | X7R ceramic, 0603 | 1 | Internal regulator 2 decoupling to AGND | 11.1 | 52 |
| AIN_nP / AIN_nGND (optional RC) | resistor | 4.3 kΩ | matched pair | 2 per channel | Current limiting (±10 mA) and balanced RC anti-aliasing filter | 9.2.1.2 | 48 |
| AIN_nP to AIN_nGND (optional RC) | capacitor | 5.6 nF | C0G (NP0), 0603 | 1 per channel | Differential input low-pass filter (f_-3dB = 3.3 kHz) | 9.2.1.2 | 49 |
| External Ref (Fig. 86) | ic | 2.5 V | REF5025 | 1 (optional) | Low-drift external precision reference | 9.2.1.2 | 49 |
| External Ref VIN | capacitor | 1 µF | ceramic | 1 | REF5025 input decoupling | 9.2.1.2 | 49 |
| External Ref VOUT | resistor | 0.220 Ω | series ESR | 1 | REF5025 output compensation with 10 µF | 9.2.1.2 | 49 |
| External Ref VOUT | capacitor | 10 µF | ceramic | 1 | REF5025 output decoupling | 9.2.1.2 | 49 |
| External Ref RFILT | resistor | 100 Ω | series | 1 | External reference broadband noise filter | 9.2.1.2 | 49 |
| External Ref CFILT | capacitor | 10 µF | ceramic | 1 | External reference noise filter cap to REFGND | 9.2.1.2 | 49 |

## Typical Application Figures

### Figure 84 — 8-Channel DAQ for Power Automation Using the ADS8588S

![Figure 84](./figures/figure_84.png)

### Figure 85 — Input RC Low-Pass Filter

![Figure 85](./figures/figure_85.png)

### Figure 86 — External Reference Circuit for the ADS8588S

![Figure 86](./figures/figure_86.png)

### Figure 87 — Frequency Spectrum for a Sinusoidal ±10-V Signal at 50 Hz

![Figure 87](./figures/figure_87.png)
