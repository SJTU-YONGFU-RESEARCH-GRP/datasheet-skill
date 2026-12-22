# ADS8588S — Application & Design Guide

> Extracted from [datasheet.pdf](./datasheet.pdf) (Sections 9–10). See also [datasheet.md](./datasheet.md), [bom.csv](./bom.csv), [equations.md](./equations.md), and [layout.md](./layout.md).

## Typical Application Circuits

![8-Channel DAQ for Power Automation](./figures/figure_84.png)
![Input RC Low-Pass Filter](./figures/figure_85.png)
![External Reference Circuit](./figures/figure_86.png)

## Design Equations

$$
f_{\text{MIN}} = (20 + 1) \times 60\text{ Hz} = 1260\text{ Hz}
$$

$$
f_{-3\text{dB}} = \frac{1}{2\pi \times (R_1 + R_2) \times C_1} = \frac{1}{2\pi \times (4.3\text{ k}\Omega + 4.3\text{ k}\Omega) \times 5.6\text{ nF}} = 3.3\text{ kHz}
$$

![Frequency Spectrum for 50 Hz](./figures/figure_87.png)
