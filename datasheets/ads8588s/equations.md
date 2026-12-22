# ADS8588S — Equations & Formulas

> Machine-readable JSON version: [equations.json](./equations.json).

## Spec Formula — Input Leakage Current (p. 8)

$$
I_{\text{lkg(in)}} = \frac{V_{\text{IN}} - 2}{R_{\text{IN}}}
$$

## Section 8.3.9 — ADC LSB Size (p. 33)

$$
\text{LSB} = \frac{\text{FSR}}{2^{16}} = \frac{\text{FSR}}{65536}
$$

## Section 9.2.1.2 — Equation 1: Minimum Front-End Bandwidth (p. 49)

$$
f_{\text{MIN}} = (20 + 1) \times 60\text{ Hz} = 1260\text{ Hz}
$$

## Section 9.2.1.2 — Equation 2: Balanced RC Low-Pass Filter Cutoff (p. 49)

$$
f_{-3\text{dB}} = \frac{1}{2\pi \times (R_1 + R_2) \times C_1} = \frac{1}{2\pi \times (4.3\text{ k}\Omega + 4.3\text{ k}\Omega) \times 5.6\text{ nF}} = 3.3\text{ kHz}
$$
