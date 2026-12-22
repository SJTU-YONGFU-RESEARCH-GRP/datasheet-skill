# ADS8588S — Power Supply & PCB Layout Guide

> Extracted from [datasheet.pdf](./datasheet.pdf) (Sections 10–11, Figures 88–90). Component list mirrored in [bom.csv](./bom.csv).

## 1 Power Supply Recommendations

- `AVDD`: **4.75 V to 5.25 V** (5 V nom), clean and well-bypassed with 1-µF X7R 0603 ceramic capacitor per pin.
- `DVDD`: **2.3 V to `AVDD`** (3.3 V nom), decoupled with 1-µF X7R 0603 to `AGND` (pin 26).

![PSRR Across Frequency](./figures/figure_88.png)

## 2 Decoupling Matrix

| Pin(s) | Cap Value | Dielectric / Size | Placement / Via Rule | Return Plane |
| --- | --- | --- | --- | --- |
| `AVDD` (1, 48) | 1 µF each | X7R, 0603 | Top layer, close to pin | `AGND` |
| `AVDD` (37, 38) | 1 µF each | X7R, 0603 | Bottom layer via isolated via | `AGND` |
| `DVDD` (23) | 1 µF | X7R, 0603 | Bottom layer | `AGND` (pin 26) |
| `REFCAPA`/`REFCAPB` (44, 45) | 10 µF shared | X7R, 0603 (low ESR) | Top layer, **no vias** between pins & cap | `REFGND` |
| `REFIN/REFOUT` (42) | 10 µF (int ref) | X7R, 0603 | Top layer, **no vias** between pin & cap | `REFGND` |
| `REGCAP1` (36), `REGCAP2` (39) | 1 µF each | X7R, 0603 | Separate cap per pin | `AGND` |
| Optional input RC filter | 5.6 nF | C0G (NP0), 0603 | Close to `AIN_nP`/`AIN_nGND` | Balanced |

## 3 Grounding & Partitioning Guidelines

- Partition PCB into **analog** (left: `AIN`, reference) and **digital** (right: `DB`, control) sections.
- Use a **single common ground plane** (strongly recommended). If split, join analog and digital planes at the same potential close to the device.
- Connect all `AGND` pins via short, low-impedance traces and independent vias; connect `REFGND` to the common `GND` plane.

## 4 Layout Examples

### Figure 89 — Top Layer Layout
![Top Layer Layout](./figures/figure_89.png)

### Figure 90 — Bottom Layer Layout
![Bottom Layer Layout](./figures/figure_90.png)
