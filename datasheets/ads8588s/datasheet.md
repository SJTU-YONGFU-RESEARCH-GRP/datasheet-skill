# ADS8588S — 16-Bit, High-Speed, 8-Channel, Simultaneous-Sampling ADC with Bipolar Inputs on a Single Supply

> **Source:** [datasheet.pdf](./datasheet.pdf) | **Vendor:** Texas Instruments | **Doc ID:** `SBAS642A` | **Rev:** `A` | **Status:** `PRODUCTION DATA` | **Skill:** `v1.3.0`
>
> **Sibling Files:** [README.md](./README.md) · [summary.md](./summary.md) · [application.md](./application.md) · [functional.md](./functional.md) · [timing.md](./timing.md) · [layout.md](./layout.md) · [specs.csv](./specs.csv) · [pins.csv](./pins.csv) · [package.csv](./package.csv) · [bom.csv](./bom.csv) · [plot_data/](./plot_data/)

---

## Applications

- Monitoring and Control for Power Grids
- Protection Relays
- Multi-Phase Motor Controls
- Industrial Automation and Controls
- Multichannel Data Acquisition Systems

## Overview & Block Diagram

![Simplified Block Diagram](./figures/figure_00_simplified_block.png)

## Revision History

| revision | page | change_summary |
| --- | --- | --- |
| A | 1 | Deleted ADS8586S and ADS8584S from document |
| A | 1 | Changed document title |
| A | 1 | Changed first two sentences of Description section |
| A | 1 | Changed Simplified Block Diagram figure: changed 2nd-order to 3rd-order and RANGE/SDI to RANGE in figure, added title |
| A | 4 | Changed Device Family Comparison Table to compare device family members |
| A | 6 | Changed AGND to DGND in DVDD to DGND row of Absolute Maximum Ratings table |
| A | 8 | Changed minimum specification from –96 to –64 in last row of external reference for EG parameter |
| A | 18 | Changed x-axis of DC Histogram of Codes (±10 V), DC Histogram of Codes (±5 V), and DNL for All Codes curves |
| A | 19 | Changed x-axis of INL vs All Codes (±10 V) and INL vs All Codes (±5 V) curves |
| A | 25 | Changed second-order to third-order in first paragraph of Overview section |
| A | 25 | Changed 2nd-order to 3rd-order and RANGE/SDI to RANGE in functional block diagram |
| A | 26 | Changed 2nd-order to 3rd-order in Front-End Circuit Schematic for Each Analog Input Channel figure |
| A | 26 | Changed multiple to two in first sentence of second paragraph of Analog Inputs section |
| A | 28 | Changed second to third in title and description of Third-Order, Low-Pass Filter (LPF) section |
| A | 28 | Added Butterworth to LPF description in Third-Order, Low-Pass Filter (LPF) section |
| A | 28 | Changed second to third in titles of Third-Order LPF Magnitude Response and Third-Order LPF Phase Response figures |
| A | 33 | Changed 16-Bit ADC Transfer Function (Twos Complement Binary Format) figure for more accurate representation |
| A | 42 | Changed conversion to conversion results in first sentence of third paragraph in Serial Data Read section |
| A | 45 | Changed x-axis of curves DC Histogram for OSR2 to DC Histogram for OSR64 |
| A | 47 | Changed 2nd-order to 3rd-order in 8-Channel DAQ for Power Automation Using the ADS8588S figure |
| A | 48 | Changed 2nd-order to 3rd-order in Input RC Low-Pass Filter figure |
| A | 51 | Deleted PSRR Across Frequency (Without Decapacitor) figure from Power Supply Recommendations section |
| A | 51 | Changed PSRR Across Frequency (With Decapacitor) figure |

## Device Family Comparison

| product | resolution_bits | channels | input_type | max_sample_rate_ksps | page |
| --- | --- | --- | --- | --- | --- |
| ADS8588S | 16 | 8 | single-ended | 200 | 4 |
| ADS8586S | 16 | 6 | single-ended | 250 | 4 |
| ADS8584S | 16 | 4 | single-ended | 330 | 4 |
| ADS8578S | 14 | 8 | single-ended | 200 | 4 |

## Pin Configuration and Functions

![Pinout](./figures/figure_pinout.png)

| pin_no | pin_name | type | domain | is_multifunction | description |
| --- | --- | --- | --- | --- | --- |
| 1 | AVDD | P | AVDD | False | Analog supply pin. Decouple to closest AGND pin. |
| 2 | AGND | P | AGND | False | Analog ground pin. |
| 3 | OS0 | DI | DVDD | False | Oversampling mode control pin (LSB). |
| 4 | OS1 | DI | DVDD | False | Oversampling mode control pin. |
| 5 | OS2 | DI | DVDD | False | Oversampling mode control pin (MSB). |
| 6 | PAR/SER/BYTE SEL | DI | DVDD | False | Logic input pin to select between parallel, serial, or parallel byte interface mode. |
| 7 | STBY | DI | DVDD | False | Active low logic input to enter standby or shutdown mode. |
| 8 | RANGE | DI | DVDD | True | When STBY is high selects ±10 V or ±5 V range; when STBY is low selects standby vs shutdown. |
| 9 | CONVSTA | DI | DVDD | False | Active high logic input to control start of conversion for first half of input channels (ch 1–4). |
| 10 | CONVSTB | DI | DVDD | False | Active high logic input to control start of conversion for second half of input channels (ch 5–8). |
| 11 | RESET | DI | DVDD | False | Active high logic input to reset device digital logic. |
| 12 | RD/SCLK | DI | DVDD | True | Active-low read input in parallel/byte modes; clock input in serial mode. |
| 13 | CS | DI | DVDD | False | Active low logic input chip-select signal. |
| 14 | BUSY | DO | DVDD | False | Active high digital output indicating ongoing conversion. |
| 15 | FRSTDATA | DO | DVDD | False | Active high digital output indicating data read back from channel 1. |
| 16 | DB0 | DO | DVDD | False | Data output DB0 (LSB) in parallel/byte interface mode. |
| 17 | DB1 | DO | DVDD | False | Data output DB1 in parallel/byte interface mode. |
| 18 | DB2 | DO | DVDD | False | Data output DB2 in parallel/byte interface mode. |
| 19 | DB3 | DO | DVDD | False | Data output DB3 in parallel/byte interface mode. |
| 20 | DB4 | DO | DVDD | False | Data output DB4 in parallel/byte interface mode. |
| 21 | DB5 | DO | DVDD | False | Data output DB5 in parallel/byte interface mode. |
| 22 | DB6 | DO | DVDD | False | Data output DB6 in parallel/byte interface mode. |
| 23 | DVDD | P | DVDD | False | Digital supply pin; decouple with AGND on pin 26. |
| 24 | DB7/DOUTA | DO | DVDD | True | Data output DB7 in parallel/byte mode; serial data output A in serial mode. |
| 25 | DB8/DOUTB | DO | DVDD | True | Data output DB8 in parallel mode; serial data output B in serial mode. |
| 26 | AGND | P | AGND | False | Analog ground pin (decoupling return for DVDD pin 23). |
| 27 | DB9 | DO | DVDD | False | Data output DB9 in parallel interface mode. |
| 28 | DB10 | DO | DVDD | False | Data output DB10 in parallel interface mode. |
| 29 | DB11 | DO | DVDD | False | Data output DB11 in parallel interface mode. |
| 30 | DB12 | DO | DVDD | False | Data output DB12 in parallel interface mode. |
| 31 | DB13 | DO | DVDD | False | Data output DB13 in parallel interface mode. |
| 32 | DB14/HBEN | DIO | DVDD | True | Data output DB14 in parallel mode; byte order control input in byte mode. |
| 33 | DB15/BYTE SEL | DIO | DVDD | True | Data output DB15 (MSB) in parallel mode; active-high control input to enable byte mode. |
| 34 | REFSEL | DI | DVDD | False | Active high logic input to enable the internal 2.5-V reference. |
| 35 | AGND | P | AGND | False | Analog ground pin. |
| 36 | REGCAP1 | AO | AVDD | False | Output pin 1 for internal voltage regulator; decouple separately to AGND using 1-µF capacitor. |
| 37 | AVDD | P | AVDD | False | Analog supply pin. Decouple to closest AGND pin. |
| 38 | AVDD | P | AVDD | False | Analog supply pin. Decouple to closest AGND pin. |
| 39 | REGCAP2 | AO | AVDD | False | Output pin 2 for internal voltage regulator; decouple separately to AGND using 1-µF capacitor. |
| 40 | AGND | P | AGND | False | Analog ground pin. |
| 41 | AGND | P | AGND | False | Analog ground pin. |
| 42 | REFIN/REFOUT | AIO | REFGND | True | Internal 2.5-V ref output when REFSEL=1; external ref input when REFSEL=0; decouple with 10-µF to REFGND pin 43. |
| 43 | REFGND | P | REFGND | False | Reference GND pin. Short to analog GND plane; decouple with REFIN/REFOUT pin 42 using 10-µF cap. |
| 44 | REFCAPA | AO | REFGND | False | Short to REFCAPB and decouple to REFGND/AGND using low-ESR 10-µF ceramic capacitor. |
| 45 | REFCAPB | AO | REFGND | False | Short to REFCAPA and decouple to REFGND/AGND using low-ESR 10-µF ceramic capacitor. |
| 46 | REFGND | P | REFGND | False | Reference GND pin. Short to analog GND plane. |
| 47 | AGND | P | AGND | False | Analog ground pin. |
| 48 | AVDD | P | AVDD | False | Analog supply pin. Decouple to closest AGND pin. |
| 49 | AIN_1P | AI | AVDD | False | Analog input channel 1: positive input. |
| 50 | AIN_1GND | AI | AGND | False | Analog input channel 1: negative input. |
| 51 | AIN_2P | AI | AVDD | False | Analog input channel 2: positive input. |
| 52 | AIN_2GND | AI | AGND | False | Analog input channel 2: negative input. |
| 53 | AIN_3P | AI | AVDD | False | Analog input channel 3: positive input. |
| 54 | AIN_3GND | AI | AGND | False | Analog input channel 3: negative input. |
| 55 | AIN_4P | AI | AVDD | False | Analog input channel 4: positive input. |
| 56 | AIN_4GND | AI | AGND | False | Analog input channel 4: negative input. |
| 57 | AIN_5P | AI | AVDD | False | Analog input channel 5: positive input. |
| 58 | AIN_5GND | AI | AGND | False | Analog input channel 5: negative input. |
| 59 | AIN_6P | AI | AVDD | False | Analog input channel 6: positive input. |
| 60 | AIN_6GND | AI | AGND | False | Analog input channel 6: negative input. |
| 61 | AIN_7P | AI | AVDD | False | Analog input channel 7: positive input. |
| 62 | AIN_7GND | AI | AGND | False | Analog input channel 7: negative input. |
| 63 | AIN_8P | AI | AVDD | False | Analog input channel 8: positive input. |
| 64 | AIN_8GND | AI | AGND | False | Analog input channel 8: negative input. |

## Specifications

| Section | Group | Symbol | Parameter | Test Conditions | Min | Typ | Max | Unit | Level |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 7.1 | VOLTAGES | `AVDD-AGND` | AVDD to AGND |  | -0.3 |  | 7.0 | V |  |
| 7.1 | VOLTAGES | `DVDD-DGND` | DVDD to DGND |  | -0.3 |  | 7.0 | V |  |
| 7.1 | VOLTAGES | `AGND-DGND` | AGND to DGND |  | -0.3 |  | 0.3 | V |  |
| 7.1 | VOLTAGES | `VIN` | Analog input voltage to AGND |  | -15 |  | 15 | V |  |
| 7.1 | VOLTAGES | `VDIG` | Digital input to DGND |  | -0.3 |  | DVDD + 0.3 | V |  |
| 7.1 | VOLTAGES | `REFIN` | REFIN to AGND |  | -0.3 |  | AVDD + 0.3 | V |  |
| 7.1 | CURRENTS | `IIN` | Input current to any pin except supplies |  | -10 |  | 10 | mA |  |
| 7.1 | TEMPERATURE | `TA_abs` | Operating temperature |  | -40 |  | 125 | °C |  |
| 7.1 | TEMPERATURE | `TJ` | Junction temperature |  |  |  | 150 | °C |  |
| 7.1 | TEMPERATURE | `Tstg` | Storage temperature |  | -65 |  | 150 | °C |  |
| 7.2 | HBM | `V(ESD)_HBM` | Human-body model (ANSI/ESDA/JEDEC JS-001) | All pins except analog inputs |  | ±2000 |  | V |  |
| 7.2 | HBM | `V(ESD)_HBM_AIN` | Human-body model (ANSI/ESDA/JEDEC JS-001) | Analog input pins only |  | ±7000 |  | V |  |
| 7.2 | CDM | `V(ESD)_CDM` | Charged-device model (JESD22-C101) | All pins |  | ±500 |  | V |  |
| 7.3 | SUPPLY | `AVDD` | Analog supply voltage |  | 4.75 | 5 | 5.25 | V |  |
| 7.3 | SUPPLY | `DVDD` | Digital supply voltage |  | 2.3 | 3.3 | AVDD | V |  |
| 7.4 | PM_LQFP_64 | `RθJA` | Junction-to-ambient thermal resistance | 64-pin PM (LQFP) |  | 46.0 |  | °C/W |  |
| 7.4 | PM_LQFP_64 | `RθJC(top)` | Junction-to-case (top) thermal resistance | 64-pin PM (LQFP) |  | 7.8 |  | °C/W |  |
| 7.4 | PM_LQFP_64 | `RθJB` | Junction-to-board thermal resistance | 64-pin PM (LQFP) |  | 20.1 |  | °C/W |  |
| 7.4 | PM_LQFP_64 | `ψJT` | Junction-to-top characterization parameter | 64-pin PM (LQFP) |  | 0.3 |  | °C/W |  |
| 7.4 | PM_LQFP_64 | `ψJB` | Junction-to-board characterization parameter | 64-pin PM (LQFP) |  | 19.6 |  | °C/W |  |
| 7.4 | PM_LQFP_64 | `RθJC(bot)` | Junction-to-case (bottom) thermal resistance | 64-pin PM (LQFP) |  | N/A |  | °C/W |  |
| 7.5 | ANALOG INPUTS | `FSR` | Full-scale input span (AIN_nP to AIN_nGND) | RANGE = 1 | -10 |  | 10 | V | A |
| 7.5 | ANALOG INPUTS | `FSR` | Full-scale input span (AIN_nP to AIN_nGND) | RANGE = 0 | -5 |  | 5 | V | A |
| 7.5 | ANALOG INPUTS | `AIN_nGND` | Operating input range, negative input | All input ranges | -0.3 | 0 | 0.3 | V | B |
| 7.5 | ANALOG INPUTS | `RIN` | Input impedance | TA = 25°C | 0.85 | 1 | 1.15 | MΩ | B |
| 7.5 | ANALOG INPUTS | `RIN_drift` | Input impedance drift | All input ranges | -25 | ±7 | 25 | ppm/°C | B |
| 7.5 | ANALOG INPUTS | `IIkg(in)` | Input leakage current | AIN_nP = VIN, all input ranges |  | (VIN - 2)/RIN |  | µA | A |
| 7.5 | SYSTEM PERFORMANCE | `N` | Resolution |  | 16 |  |  | Bits | A |
| 7.5 | SYSTEM PERFORMANCE | `NMC` | No missing codes |  | 16 |  |  | Bits | A |
| 7.5 | SYSTEM PERFORMANCE | `DNL` | Differential nonlinearity | All input ranges | -0.5 | ±0.35 | 0.5 | LSB | A |
| 7.5 | SYSTEM PERFORMANCE | `INL` | Integral nonlinearity (endpoint) | All input ranges | -1.5 | ±0.45 | 1.5 | LSB | A |
| 7.5 | SYSTEM PERFORMANCE | `EG` | Gain error | External ref, TA = -40°C to +85°C | -64 | ±4 | 64 | LSB | A |
| 7.5 | SYSTEM PERFORMANCE | `EG` | Gain error | External ref, TA = -40°C to +125°C | -64 | ±4 | 96 | LSB | A |
| 7.5 | SYSTEM PERFORMANCE | `EG` | Gain error | Internal ref, all input ranges |  | ±4 |  | LSB | A |
| 7.5 | SYSTEM PERFORMANCE | `EG_match` | Gain error matching (ch-to-ch) | ±10 V |  | 10 | 60 | LSB | A |
| 7.5 | SYSTEM PERFORMANCE | `EG_match` | Gain error matching (ch-to-ch) | ±5 V |  | 12 | 60 | LSB | A |
| 7.5 | SYSTEM PERFORMANCE | `EG_drift` | Gain error temperature drift | External ref, all ranges | -14 | ±6 | 14 | ppm/°C | B |
| 7.5 | SYSTEM PERFORMANCE | `EG_drift` | Gain error temperature drift | Internal ref, all ranges |  | ±10 |  | ppm/°C | B |
| 7.5 | SYSTEM PERFORMANCE | `EO` | Offset error | ±10 V / ±5 V | -1.8 | ±0.15 | 1.8 | mV | B |
| 7.5 | SYSTEM PERFORMANCE | `EO_match` | Offset error matching (ch-to-ch) | All input ranges |  | 0.3 | 2.4 | mV | B |
| 7.5 | SYSTEM PERFORMANCE | `EO_drift` | Offset error temperature drift | All input ranges | -3 | ±0.3 | 3 | ppm/°C | B |
| 7.5 | SAMPLING DYNAMICS | `tACQ` | Acquisition time |  | 1 |  |  | µs | A |
| 7.5 | SAMPLING DYNAMICS | `fS` | Max throughput rate per channel without latency | All 8 channels included |  |  | 200 | kSPS | A |
| 7.5 | DYNAMIC CHARACTERISTICS | `SNR` | SNR, no oversampling (1 kHz, -0.5 dBFS) | ±10 V | 91 | 92.7 |  | dB | A |
| 7.5 | DYNAMIC CHARACTERISTICS | `SNR` | SNR, no oversampling (1 kHz, -0.5 dBFS) | ±5 V | 90.4 | 92.2 |  | dB | A |
| 7.5 | DYNAMIC CHARACTERISTICS | `SNROSR` | SNR, OSR=16x (130 Hz, -0.5 dBFS) | ±10 V | 95.5 | 96.4 |  | dB | A |
| 7.5 | DYNAMIC CHARACTERISTICS | `SNROSR` | SNR, OSR=16x (130 Hz, -0.5 dBFS) | ±5 V | 94.4 | 95.5 |  | dB | A |
| 7.5 | DYNAMIC CHARACTERISTICS | `THD` | Total harmonic distortion (1 kHz, -0.5 dBFS) | All input ranges |  | -114 | -95 | dB | B |
| 7.5 | DYNAMIC CHARACTERISTICS | `SINAD` | SINAD, no oversampling (1 kHz, -0.5 dBFS) | ±10 V | 90.7 | 92.7 |  | dB | A |
| 7.5 | DYNAMIC CHARACTERISTICS | `SINAD` | SINAD, no oversampling (1 kHz, -0.5 dBFS) | ±5 V | 90.2 | 92.1 |  | dB | A |
| 7.5 | DYNAMIC CHARACTERISTICS | `SINADOSR` | SINAD, OSR=16x (130 Hz, -0.5 dBFS) | ±10 V | 95 | 96.4 |  | dB | A |
| 7.5 | DYNAMIC CHARACTERISTICS | `SINADOSR` | SINAD, OSR=16x (130 Hz, -0.5 dBFS) | ±5 V | 94 | 95.4 |  | dB | A |
| 7.5 | DYNAMIC CHARACTERISTICS | `SFDR` | Spurious-free dynamic range (1 kHz, -0.5 dBFS) | All input ranges |  | -118 |  | dB | B |
| 7.5 | DYNAMIC CHARACTERISTICS | `XTALK` | Crosstalk isolation | Up to 160 kHz full-scale |  | -95 |  | dB | A |
| 7.5 | DYNAMIC CHARACTERISTICS | `BW(-3dB)` | Small-signal bandwidth (-3 dB) | TA = 25°C, ±10 V |  | 24 |  | kHz | B |
| 7.5 | DYNAMIC CHARACTERISTICS | `BW(-3dB)` | Small-signal bandwidth (-3 dB) | TA = 25°C, ±5 V |  | 16 |  | kHz | B |
| 7.5 | DYNAMIC CHARACTERISTICS | `BW(-0.1dB)` | Small-signal bandwidth (-0.1 dB) | TA = 25°C, ±10 V |  | 14 |  | kHz | B |
| 7.5 | DYNAMIC CHARACTERISTICS | `BW(-0.1dB)` | Small-signal bandwidth (-0.1 dB) | TA = 25°C, ±5 V |  | 9.5 |  | kHz | B |
| 7.5 | DYNAMIC CHARACTERISTICS | `tGROUP` | Group delay | ±10 V |  | 13 |  | µs | C |
| 7.5 | DYNAMIC CHARACTERISTICS | `tGROUP` | Group delay | ±5 V |  | 19 |  | µs | C |
| 7.5 | INTERNAL REFERENCE OUTPUT | `VREF` | Voltage on REFIN/REFOUT | TA = 25°C, REFSEL = 1 | 2.4975 | 2.5 | 2.5025 | V | A |
| 7.5 | INTERNAL REFERENCE OUTPUT | `VREF_drift` | Internal ref temp drift | REFSEL = 1 |  | 7.5 |  | ppm/°C | B |
| 7.5 | INTERNAL REFERENCE OUTPUT | `C(REFIN_REFOUT)` | Decoupling cap on REFIN/REFOUT | REFSEL = 1 | 10 |  |  | µF | B |
| 7.5 | INTERNAL REFERENCE OUTPUT | `V(REFCAP)` | Ref voltage to ADC (REFCAPA/B) | TA = 25°C | 3.996 | 4.0 | 4.004 | V | A |
| 7.5 | INTERNAL REFERENCE OUTPUT | `Z_REFBUF` | Ref buffer output impedance |  |  | 0.5 | 1 | Ω | C |
| 7.5 | INTERNAL REFERENCE OUTPUT | `VREFCAP_drift` | Ref buffer output temp drift |  |  | 5 |  | ppm/°C | B |
| 7.5 | INTERNAL REFERENCE OUTPUT | `C(REFCAP)` | Decoupling cap on REFCAPA/B |  | 10 |  |  | µF | B |
| 7.5 | INTERNAL REFERENCE OUTPUT | `tON_REF` | Turn-on time | C(REFCAP)=10 µF, C(REFIN)=10 µF |  | 25 |  | ms | B |
| 7.5 | EXTERNAL REFERENCE INPUT | `VREFIO_EXT` | External ref voltage on REFIO | REFSEL = 0 | 2.475 | 2.5 | 2.525 | V | B |
| 7.5 | EXTERNAL REFERENCE INPUT | `Z_REF_IN` | Reference input impedance | REFSEL = 0 |  | 100 |  | MΩ | C |
| 7.5 | EXTERNAL REFERENCE INPUT | `C_REF_IN` | Reference input capacitance | REFSEL = 0 |  | 10 |  | pF | C |
| 7.5 | POWER SUPPLY | `IAVDD_DYN` | Analog supply current (operational) | Internal ref, 200 kSPS |  | 17.7 | 24.0 | mA | A |
| 7.5 | POWER SUPPLY | `IAVDD_DYN` | Analog supply current (operational) | External ref, 200 kSPS |  | 17.1 | 24.0 | mA | A |
| 7.5 | POWER SUPPLY | `IAVDD_STC` | Analog supply current (static) | Internal ref, not converting |  | 12.4 | 17.0 | mA | A |
| 7.5 | POWER SUPPLY | `IAVDD_STC` | Analog supply current (static) | External ref, not converting |  | 12.0 | 17.0 | mA | A |
| 7.5 | POWER SUPPLY | `IAVDD_STDBY` | AVDD standby current | Internal ref, STBY mode |  | 4.2 | 5.5 | mA | A |
| 7.5 | POWER SUPPLY | `IAVDD_STDBY` | AVDD standby current | External ref, STBY mode |  | 3.8 | 5.5 | mA | A |
| 7.5 | POWER SUPPLY | `IAVDD_PWR_DN` | AVDD power-down current | PWR_DN, TA = -40°C to +85°C |  | 0.2 | 6 | µA | A |
| 7.5 | POWER SUPPLY | `IDVDD_DYN` | Digital supply current (operational) | DVDD = 3.3 V, 200 kSPS |  | 0.15 | 0.3 | mA | A |
| 7.5 | POWER SUPPLY | `IDVDD_STDBY` | DVDD standby current | STBY mode |  | 0.05 | 1.5 | µA | A |
| 7.5 | POWER SUPPLY | `IDVDD_PWR-DN` | DVDD power-down current | PWR_DN mode |  | 0.05 | 1.5 | µA | A |
| 7.5 | DIGITAL INPUTS (CMOS) | `VIH` | Digital high input voltage | DVDD > 2.3 V | 0.7 × DVDD |  | DVDD + 0.3 | V | A |
| 7.5 | DIGITAL INPUTS (CMOS) | `VIL` | Digital low input voltage | DVDD > 2.3 V | -0.3 |  | 0.3 × DVDD | V | A |
| 7.5 | DIGITAL INPUTS (CMOS) | `ILKG_DI` | Input leakage current |  |  |  | 100 | nA | A |
| 7.5 | DIGITAL INPUTS (CMOS) | `CIN_DI` | Input pin capacitance |  |  | 5 |  | pF | A |
| 7.5 | DIGITAL OUTPUTS (CMOS) | `VOH` | Digital high output voltage | IO = 100-µA source | 0.8 × DVDD |  | DVDD | V | A |
| 7.5 | DIGITAL OUTPUTS (CMOS) | `VOL` | Digital low output voltage | IO = 100-µA sink | 0 |  | 0.2 × DVDD | V | A |
| 7.5 | DIGITAL OUTPUTS (CMOS) | `ILKG_DOZ` | Floating state leakage (SDO) |  |  |  | 1 | µA | A |
| 7.5 | DIGITAL OUTPUTS (CMOS) | `COUT_DO` | Internal pin capacitance |  |  | 5 |  | pF | A |
| 7.5 | TEMPERATURE RANGE | `TA` | Operating free-air temperature |  | -40 |  | 125 | °C | A |
| 7.6 | CONVST | `tACQ` | Acquisition time | BUSY falling to trailing CONVST rising | 1 |  |  | µs |  |
| 7.6 | CONVST | `tPH_CN` | CONVSTA/B pulse high time |  | 25 |  |  | ns |  |
| 7.6 | CONVST | `tPL_CN` | CONVSTA/B pulse low time |  | 25 |  |  | ns |  |
| 7.6 | CONVST | `tSU_BSYCS` | Setup: BUSY falling to CS falling |  | 0 |  |  | ns |  |
| 7.6 | CONVST | `tSU_RSTCN` | Setup: RESET falling to first CONVST rising |  | 25 |  |  | ns |  |
| 7.6 | CONVST | `tPH_RST` | RESET pulse high time |  | 50 |  |  | ns |  |
| 7.6 | CONVST | `tD_CNAB` | Delay between rising edges of CONVSTA and CONVSTB |  |  |  | 500 | µs |  |
| 7.7 | READ | `tDZ_CNCS` | Delay: CONVST rising to CS falling (read during conv) |  | 10 |  |  | ns |  |
| 7.7 | READ | `tDZ_CSBSY` | Delay: CS rising to BUSY falling (end read during conv) |  | 40 |  |  | ns |  |
| 7.7 | READ | `tSU_BSYCS` | Setup: BUSY falling to CS falling (read after conv) |  | 0 |  |  | ns |  |
| 7.7 | READ | `tD_CSCN` | Delay: CS rising to CONVST rising (end read after conv) |  | 10 |  |  | ns |  |
| 7.8 | PAR_TIED | `tPH_CS/RD` | CS and RD high time |  | 15 |  |  | ns |  |
| 7.8 | PAR_TIED | `tPL_CS/RD` | CS and RD low time |  | 15 |  |  | ns |  |
| 7.8 | PAR_TIED | `tHT_RDDB/CSDB` | Hold: RD/CS rising to DB[15:0] invalid |  | 2.5 |  |  | ns |  |
| 7.9 | PAR_SEP | `tSU_CSRD` | Setup: CS falling to RD falling |  | 0 |  |  | ns |  |
| 7.9 | PAR_SEP | `tHT_RDCS` | Hold: RD rising to CS rising |  | 0 |  |  | ns |  |
| 7.9 | PAR_SEP | `tPL_RD` | RD low time |  | 15 |  |  | ns |  |
| 7.9 | PAR_SEP | `tPH_RD` | RD high time |  | 15 |  |  | ns |  |
| 7.9 | PAR_SEP | `tHT_CSDB` | Hold: CS rising to DB[15:0] invalid |  | 6 |  |  | ns |  |
| 7.9 | PAR_SEP | `tHT_RDDB` | Hold: RD rising to DB[15:0] invalid |  | 2.5 |  |  | ns |  |
| 7.10 | SERIAL | `tSCLK` | SCLK period |  | 50 |  |  | ns |  |
| 7.10 | SERIAL | `tPH_SCLK` | SCLK high time |  | 0.45 |  | 0.55 | tSCLK |  |
| 7.10 | SERIAL | `tPL_SCLK` | SCLK low time |  | 0.45 |  | 0.55 | tSCLK |  |
| 7.10 | SERIAL | `tHT_CKDO` | Hold: SCLK rising to DOUTA/B invalid |  | 7 |  |  | ns |  |
| 7.10 | SERIAL | `tSU_CSCK` | Setup: CS falling to first SCLK edge |  | 8 |  |  | ns |  |
| 7.10 | SERIAL | `tHT_CKCS` | Hold: last SCLK edge to CS high |  | 10 |  |  | ns |  |
| 7.12 | OSR | `tHT_OS` | Hold: BUSY falling to OSx |  | 20 |  |  | ns |  |
| 7.12 | OSR | `tSU_OS` | Setup: BUSY falling to OSx |  | 20 |  |  | ns |  |
| 7.13 | STBY | `tD_STBYCN` | Delay: STBY rising to CONVST rising |  | 100 |  |  | µs |  |
| 7.14 | SHUTDOWN | `tD_SDRST` | Delay: STBY rising to RESET rising (Internal ref) |  | 50 |  |  | ms |  |
| 7.14 | SHUTDOWN | `tD_SDRST` | Delay: STBY rising to RESET rising (External ref) |  | 13 |  |  | ms |  |
| 7.14 | SHUTDOWN | `tPH_RST` | RESET high time |  | 50 |  |  | ns |  |
| 7.14 | SHUTDOWN | `tD_RSTCN` | Delay: RESET falling to CONVST rising |  | 25 |  |  | µs |  |
| 7.15 | CYCLE | `tCYC` | ADC cycle time (par / dual-serial during conv) | No OS | 5 |  |  | µs |  |
| 7.15 | CYCLE | `tCYC` | ADC cycle time (dual-serial after conv) | No OS | 9.7 |  |  | µs |  |
| 7.15 | CYCLE | `tCYC` | ADC cycle time (single-serial after conv) | No OS | 15 |  |  | µs |  |
| 7.15 | CONV_TIME | `tCONV` | Conversion time: BUSY high | No OS | 3.7 | 3.8 | 3.9 | µs |  |
| 7.15 | CONV_TIME | `tCONV` | Conversion time: BUSY high | OS = 2 | 8.4 |  | 8.8 | µs |  |
| 7.15 | CONV_TIME | `tCONV` | Conversion time: BUSY high | OS = 4 | 17.5 |  | 18.5 | µs |  |
| 7.15 | CONV_TIME | `tCONV` | Conversion time: BUSY high | OS = 8 | 36 |  | 38 | µs |  |
| 7.15 | CONV_TIME | `tCONV` | Conversion time: BUSY high | OS = 16 | 73 |  | 77 | µs |  |
| 7.15 | CONV_TIME | `tCONV` | Conversion time: BUSY high | OS = 32 | 148 |  | 155 | µs |  |
| 7.15 | CONV_TIME | `tCONV` | Conversion time: BUSY high | OS = 64 | 298 |  | 311 | µs |  |
| 7.15 | DELAY | `tD_CNBSY` | Delay: trailing CONVST rising to BUSY rising |  |  |  | 15 | ns |  |
| 7.16 | PAR_TIED | `tD_CSDB/RDDB` | Delay: CS/RD falling to DB[15:0] valid |  |  |  | 12 | ns |  |
| 7.16 | PAR_TIED | `tDHZ_CSDB/RDDB` | Delay: CS/RD rising to DB[15:0] tri-state |  |  |  | 12 | ns |  |
| 7.17 | PAR_SEP | `tD_CSDB` | Delay: CS falling to DB[15:0] valid |  |  |  | 12 | ns |  |
| 7.17 | PAR_SEP | `tD_RDDB` | Delay: RD falling to new data on DB[15:0] |  |  |  | 17 | ns |  |
| 7.18 | SERIAL | `tD_CSDO` | Delay: CS falling to DOUTA/B enable |  |  |  | 12 | ns |  |
| 7.18 | SERIAL | `tD_CKDO` | Delay: SCLK rising to valid DOUTA/B |  |  |  | 15 | ns |  |
| 7.18 | SERIAL | `tDZ_CSDO` | Delay: CS rising to DOUTA/B tri-state |  |  |  | 12 | ns |  |
| 7.18 | SERIAL | `tDZ_CKFD` | Delay: 16th SCLK falling to FRSTDATA falling |  |  |  | 15 | ns |  |
| 7.19 | BYTE | `tD_CSDB` | Delay: CS falling to DB[7:0] valid |  |  |  | 12 | ns |  |
| 7.19 | BYTE | `tD_RDDB` | Delay: RD falling to new data on DB[7:0] |  |  |  | 17 | ns |  |

## Equations

### Input Leakage Current (p. 8)

$$
I_{\text{lkg(in)}} = \frac{V_{\text{IN}} - 2}{R_{\text{IN}}}
$$

### ADC LSB Size (p. 33)

$$
\text{LSB} = \frac{\text{FSR}}{2^{16}} = \frac{\text{FSR}}{65536}
$$

### Equation 1 — Minimum Required Front-End Bandwidth (p. 49)

$$
f_{\text{MIN}} = (20 + 1) \times 60\text{ Hz} = 1260\text{ Hz}
$$

### Equation 2 — Balanced Input RC Low-Pass Filter Cutoff (p. 49)

$$
f_{-3\text{dB}} = \frac{1}{2\pi \times (R_1 + R_2) \times C_1} = \frac{1}{2\pi \times (4.3\text{ k}\Omega + 4.3\text{ k}\Omega) \times 5.6\text{ nF}} = 3.3\text{ kHz}
$$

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

## Plot Summary Statistics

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

## Recommended External Components (BOM)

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

## Digitized Curve Data

- **Input Impedance vs Temperature** (`figure_12`, 129 pts): [CSV](./plot_data/figure_12_data.csv) · [verify overlay](./plot_data/figure_12_verify.png)
- **DNL for All Codes** (`figure_15`, 144 pts): [CSV](./plot_data/figure_15_data.csv) · [verify overlay](./plot_data/figure_15_verify.png)
- **INL vs All Codes (±10 V)** (`figure_17`, 144 pts): [CSV](./plot_data/figure_17_data.csv) · [verify overlay](./plot_data/figure_17_verify.png)

## Figures

### Figure 1 — CONVST Control Timing Diagram (p. 15)

![Figure 1](./figures/figure_01.png)

### Figure 2 — Data Read Operation Timing Diagram (p. 15)

![Figure 2](./figures/figure_02.png)

### Figure 3 — Parallel Data Read Operation, CS and RD Tied Together (p. 15)

![Figure 3](./figures/figure_03.png)

### Figure 4 — Parallel Data Read Operation, CS and RD Separate (p. 16)

![Figure 4](./figures/figure_04.png)

### Figure 5 — Serial Data Read Operation Timing Diagram (p. 16)

![Figure 5](./figures/figure_05.png)

### Figure 6 — Byte Mode Data Read Operation Timing Diagram (p. 16)

![Figure 6](./figures/figure_06.png)

### Figure 7 — Oversampling Mode Timing Diagram (p. 17)

![Figure 7](./figures/figure_07.png)

### Figure 8 — Exit Standby Mode Timing Diagram (p. 17)

![Figure 8](./figures/figure_08.png)

### Figure 9 — Exit Shutdown Mode Timing Diagram (p. 17)

![Figure 9](./figures/figure_09.png)

### Figure 10 — Analog Input Current vs Input Voltage Over Temperature (±10 V) (p. 18)

![Figure 10](./figures/figure_10.png)

### Figure 11 — Analog Input Current vs Input Voltage Over Temperature (±5 V) (p. 18)

![Figure 11](./figures/figure_11.png)

### Figure 12 — Input Impedance vs Temperature (p. 18)

![Figure 12](./figures/figure_12.png)

### Figure 13 — DC Histogram of Codes (±10 V) (p. 18)

![Figure 13](./figures/figure_13.png)

### Figure 14 — DC Histogram of Codes (±5 V) (p. 18)

![Figure 14](./figures/figure_14.png)

### Figure 15 — DNL for All Codes (p. 18)

![Figure 15](./figures/figure_15.png)

### Figure 16 — DNL vs Temperature (p. 19)

![Figure 16](./figures/figure_16.png)

### Figure 17 — INL vs All Codes (±10 V) (p. 19)

![Figure 17](./figures/figure_17.png)

### Figure 18 — INL vs All Codes (±5 V) (p. 19)

![Figure 18](./figures/figure_18.png)

### Figure 19 — INL vs Temperature (±10 V) (p. 19)

![Figure 19](./figures/figure_19.png)

### Figure 20 — INL vs Temperature (±5 V) (p. 19)

![Figure 20](./figures/figure_20.png)

### Figure 21 — Offset Error vs Temperature (p. 19)

![Figure 21](./figures/figure_21.png)

### Figure 22 — Offset Drift Histogram Distribution (±10 V) (p. 20)

![Figure 22](./figures/figure_22.png)

### Figure 23 — Offset Error Across Channels vs Temperature (±10 V) (p. 20)

![Figure 23](./figures/figure_23.png)

### Figure 24 — Offset Drift Histogram Distribution (±5 V) (p. 20)

![Figure 24](./figures/figure_24.png)

### Figure 25 — Offset Error Across Channels vs Temperature (±5 V) (p. 20)

![Figure 25](./figures/figure_25.png)

### Figure 26 — Gain Error vs Temperature (p. 20)

![Figure 26](./figures/figure_26.png)

### Figure 27 — Gain Error Drift Histogram Distribution (±10 V) (p. 20)

![Figure 27](./figures/figure_27.png)

### Figure 28 — Gain Error Across Channels vs Temperature (±10 V) (p. 21)

![Figure 28](./figures/figure_28.png)

### Figure 29 — Gain Error Drift Histogram Distribution (±5 V) (p. 21)

![Figure 29](./figures/figure_29.png)

### Figure 30 — Gain Error Across Channels vs Temperature (±5 V) (p. 21)

![Figure 30](./figures/figure_30.png)

### Figure 31 — Gain Error as a Function of External Source Resistance (p. 21)

![Figure 31](./figures/figure_31.png)

### Figure 32 — Typical FFT Plot (±10 V) (p. 21)

![Figure 32](./figures/figure_32.png)

### Figure 33 — Typical FFT Plot (±5 V) (p. 21)

![Figure 33](./figures/figure_33.png)

### Figure 34 — Typical FFT Plot for OSR 16x (±10 V) (p. 22)

![Figure 34](./figures/figure_34.png)

### Figure 35 — Typical FFT Plot for OSR 16x (±5 V) (p. 22)

![Figure 35](./figures/figure_35.png)

### Figure 36 — SNR vs Input Frequency for Different Input Ranges (p. 22)

![Figure 36](./figures/figure_36.png)

### Figure 37 — SNR vs Temperature for Different Input Ranges (p. 22)

![Figure 37](./figures/figure_37.png)

### Figure 38 — SNR vs Input Frequency for Different OSR (±10 V) (p. 22)

![Figure 38](./figures/figure_38.png)

### Figure 39 — SNR vs Input Frequency for Different OSR (±5 V) (p. 22)

![Figure 39](./figures/figure_39.png)

### Figure 40 — SINAD vs Input Frequency for Different Input Ranges (p. 23)

![Figure 40](./figures/figure_40.png)

### Figure 41 — SINAD vs Temperature for Different Input Ranges (p. 23)

![Figure 41](./figures/figure_41.png)

### Figure 42 — THD vs Input Frequency for Different Input Ranges (p. 23)

![Figure 42](./figures/figure_42.png)

### Figure 43 — THD vs Temperature for Different Input Ranges (p. 23)

![Figure 43](./figures/figure_43.png)

### Figure 44 — THD vs Input Frequency for Different Source Impedances (±10 V) (p. 23)

![Figure 44](./figures/figure_44.png)

### Figure 45 — THD vs Input Frequency for Different Source Impedances (±5 V) (p. 23)

![Figure 45](./figures/figure_45.png)

### Figure 46 — Isolation Crosstalk vs Noise Frequency (Inputs Within Range) (p. 24)

![Figure 46](./figures/figure_46.png)

### Figure 47 — Isolation Crosstalk vs Noise Frequency (Saturated Inputs) (p. 24)

![Figure 47](./figures/figure_47.png)

### Figure 48 — Analog Supply Current (Operational) vs Temperature (p. 24)

![Figure 48](./figures/figure_48.png)

### Figure 49 — Analog Supply Current (Static) vs Temperature (Sampling) (p. 24)

![Figure 49](./figures/figure_49.png)

### Figure 50 — Analog Supply Current vs Temperature (Standby) (p. 24)

![Figure 50](./figures/figure_50.png)

### Figure 51 — Analog Supply Current vs Temperature (Shutdown) (p. 24)

![Figure 51](./figures/figure_51.png)

### Figure 52 — Front-End Circuit Schematic for Each Analog Input Channel (p. 26)

![Figure 52](./figures/figure_52.png)

### Figure 53 — I-V Curve for an Input Clamp Protection Circuit (AVDD = 5 V) (p. 27)

![Figure 53](./figures/figure_53.png)

### Figure 54 — Matching Input Resistors on the Analog Inputs of Devices (p. 27)

![Figure 54](./figures/figure_54.png)

### Figure 55 — Third-Order LPF Magnitude Response (p. 28)

![Figure 55](./figures/figure_55.png)

### Figure 56 — Third-Order LPF Phase Response (p. 28)

![Figure 56](./figures/figure_56.png)

### Figure 57 — Device Connections for Using an Internal 2.5-V Reference (p. 29)

![Figure 57](./figures/figure_57.png)

### Figure 58 — Internal Reference Accuracy at Room Temperature Histogram (p. 30)

![Figure 58](./figures/figure_58.png)

### Figure 59 — Solder Heat Shift Distribution Histogram (p. 30)

![Figure 59](./figures/figure_59.png)

### Figure 60 — Variation of Internal Reference Output (REFIN/REFOUT) vs Supply and Temperature (p. 31)

![Figure 60](./figures/figure_60.png)

### Figure 61 — Device Connections for Using an External 2.5-V Reference (p. 31)

![Figure 61](./figures/figure_61.png)

### Figure 62 — Variation of Reference Buffer Output (REFCAPA, REFCAPB) Across Supply and Temperature (p. 32)

![Figure 62](./figures/figure_62.png)

### Figure 63 — Reference Buffer Temperature Drift Histogram (p. 32)

![Figure 63](./figures/figure_63.png)

### Figure 64 — Multiple Devices Connected With an Internal Reference From One Device (p. 32)

![Figure 64](./figures/figure_64.png)

### Figure 65 — Multiple Devices Connected Using an External Reference (p. 33)

![Figure 65](./figures/figure_65.png)

### Figure 66 — 16-Bit ADC Transfer Function (Twos Complement Binary Format) (p. 33)

![Figure 66](./figures/figure_66.png)

### Figure 67 — Simultaneous Sampling of All Input Channels in Parallel Interface Timing Diagram (p. 39)

![Figure 67](./figures/figure_67.png)

### Figure 68 — Simultaneous Sampling of All Input Channels in Parallel Interface Timing Diagram (p. 40)

![Figure 68](./figures/figure_68.png)

### Figure 69 — Data Read Back in the Serial Interface Using Either DOUTA or DOUTB Timing Diagram (p. 43)

![Figure 69](./figures/figure_69.png)

### Figure 70 — Data Read Back in the Serial Interface Using Both DOUTA and DOUTB Timing Diagram (p. 43)

![Figure 70](./figures/figure_70.png)

### Figure 71 — OSR Mode Operation Timing Diagram (p. 44)

![Figure 71](./figures/figure_71.png)

### Figure 72 — DC Histogram for OSR2 (p. 45)

![Figure 72](./figures/figure_72.png)

### Figure 73 — DC Histogram for OSR4 (p. 45)

![Figure 73](./figures/figure_73.png)

### Figure 74 — DC Histogram for OSR8 (p. 45)

![Figure 74](./figures/figure_74.png)

### Figure 75 — DC Histogram for OSR16 (p. 45)

![Figure 75](./figures/figure_75.png)

### Figure 76 — DC Histogram for OSR32 (p. 45)

![Figure 76](./figures/figure_76.png)

### Figure 77 — DC Histogram for OSR64 (p. 45)

![Figure 77](./figures/figure_77.png)

### Figure 78 — Digital Filter Response for OSR = 2 (p. 46)

![Figure 78](./figures/figure_78.png)

### Figure 79 — Digital Filter Response for OSR = 4 (p. 46)

![Figure 79](./figures/figure_79.png)

### Figure 80 — Digital Filter Response for OSR = 8 (p. 46)

![Figure 80](./figures/figure_80.png)

### Figure 81 — Digital Filter Response for OSR = 16 (p. 46)

![Figure 81](./figures/figure_81.png)

### Figure 82 — Digital Filter Response for OSR = 32 (p. 46)

![Figure 82](./figures/figure_82.png)

### Figure 83 — Digital Filter Response for OSR = 64 (p. 46)

![Figure 83](./figures/figure_83.png)

### Figure 84 — 8-Channel DAQ for Power Automation Using the ADS8588S (p. 47)

![Figure 84](./figures/figure_84.png)

### Figure 85 — Input RC Low-Pass Filter (p. 48)

![Figure 85](./figures/figure_85.png)

### Figure 86 — External Reference Circuit for the ADS8588S (p. 49)

![Figure 86](./figures/figure_86.png)

### Figure 87 — Frequency Spectrum for a Sinusoidal ±10-V Signal at 50 Hz (p. 50)

![Figure 87](./figures/figure_87.png)

### Figure 88 — PSRR Across Frequency (With Decapacitor) (p. 51)

![Figure 88](./figures/figure_88.png)

### Figure 89 — Top Layer Layout (p. 53)

![Figure 89](./figures/figure_89.png)

### Figure 90 — Bottom Layer Layout (p. 53)

![Figure 90](./figures/figure_90.png)

### Functional Block Diagram — Functional Block Diagram (p. 25)

![Functional Block Diagram](./figures/figure_functional_block.png)

### Package Outline — Package Mechanical Outline (p. 59)

![Package Outline](./figures/figure_mechanical_outline.png)

### Example Board Layout — Recommended PCB Land Pattern (p. 60)

![Example Board Layout](./figures/figure_land_pattern.png)

### Example Stencil Design — Example Stencil Design (p. 61)

![Example Stencil Design](./figures/figure_stencil_design.png)

## Orderable Part Numbers

| orderable_part_number | status | material_type | package_type | package_drawing | pin_count | body_size_mm | temp_range_c | pack_type | pack_qty | rohs | lead_finish | msl_rating | part_marking |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ADS8588SIPM | Active | Production | LQFP | PM | 64 | 10.00 x 10.00 | -40 to 125 | JEDEC TRAY (10+1) | 160 | Yes | NIPDAU | Level-3-260C-168 HR | ADS8588S |
| ADS8588SIPM.A | Active | Production | LQFP | PM | 64 | 10.00 x 10.00 | -40 to 125 | JEDEC TRAY (10+1) | 160 | Yes | NIPDAU | Level-3-260C-168 HR | ADS8588S |
| ADS8588SIPMR | Active | Production | LQFP | PM | 64 | 10.00 x 10.00 | -40 to 125 | LARGE T&R | 1000 | Yes | NIPDAU | Level-3-260C-168 HR | ADS8588S |
| ADS8588SIPMR.A | Active | Production | LQFP | PM | 64 | 10.00 x 10.00 | -40 to 125 | LARGE T&R | 1000 | Yes | NIPDAU | Level-3-260C-168 HR | ADS8588S |

## Tape and Reel Information

| device | package_type | package_drawing | pins | spq | reel_diameter_mm | reel_width_w1_mm | a0_mm | b0_mm | k0_mm | p1_mm | w_mm | pin1_quadrant | box_l_mm | box_w_mm | box_h_mm |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ADS8588SIPMR | LQFP | PM | 64 | 1000 | 330.0 | 24.4 | 12.5 | 12.5 | 2.2 | 16.0 | 24.0 | Q2 | 336.6 | 336.6 | 41.3 |

## Tray Information

| device | package_name | package_type | pins | spq | unit_array_matrix | max_temp_c | l_mm | w_mm | k0_um | p1_mm | cl_mm | cw_mm |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ADS8588SIPM | PM | LQFP | 64 | 160 | 8 x 20 | 150 | 315 | 135.9 | 7620 | 15.2 | 13.1 | 13 |
| ADS8588SIPM.A | PM | LQFP | 64 | 160 | 8 x 20 | 150 | 315 | 135.9 | 7620 | 15.2 | 13.1 | 13 |

## Related Documentation

| title | category | source_section | page |
| --- | --- | --- | --- |
| OPAx320 Precision, 20MHz, 0.9pA, Low-Noise, RRIO, CMOS Operational Amplifier with Shutdown | Companion IC | 12.1.1 | 54 |
| AN-2029 Handling & Process Recommendations Application Report | Application Note | 12.1.1 | 54 |
| REF50xx Low-Noise, Very Low Drift, Precision Voltage Reference | Companion IC | 12.1.1 | 54 |
| SLYZ022 — TI Glossary | Glossary | 12.6 | 54 |

---

## Appendix — Per-Page Audit Summary

<details>
<summary>Pass 2 Audit Log (62 pages)</summary>

| Page | Chars | Images | Drawings | Fig Captions | Table Headers | Raw Glyph Warnings |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 3324 | 0 | 345 | 0 | 0 | colon_ohm |
| 2 | 6738 | 0 | 14 | 0 | 0 | none |
| 3 | 1161 | 0 | 5 | 0 | 0 | none |
| 4 | 1115 | 0 | 133 | 0 | 0 | none |
| 5 | 3970 | 0 | 389 | 0 | 0 | colon_ohm |
| 6 | 3217 | 0 | 266 | 0 | 0 | none |
| 7 | 1428 | 0 | 180 | 0 | 0 | none |
| 8 | 2583 | 0 | 360 | 0 | 0 | none |
| 9 | 2869 | 0 | 405 | 0 | 0 | none |
| 10 | 2222 | 0 | 322 | 0 | 0 | none |
| 11 | 2301 | 0 | 237 | 0 | 0 | colon_ohm |
| 12 | 2880 | 0 | 373 | 0 | 0 | colon_ohm |
| 13 | 2548 | 0 | 279 | 0 | 0 | colon_ohm |
| 14 | 2790 | 0 | 321 | 0 | 0 | colon_ohm |
| 15 | 797 | 0 | 327 | 3 | 0 | colon_ohm |
| 16 | 956 | 0 | 495 | 3 | 0 | colon_ohm |
| 17 | 512 | 0 | 83 | 3 | 0 | none |
| 18 | 1354 | 0 | 308 | 6 | 0 | q_degC |
| 19 | 1263 | 0 | 240 | 6 | 0 | q_degC |
| 20 | 1566 | 0 | 328 | 6 | 0 | q_degC |
| 21 | 1639 | 0 | 210 | 6 | 0 | q_degC |
| 22 | 1539 | 0 | 299 | 6 | 0 | q_degC |
| 23 | 1600 | 0 | 388 | 6 | 0 | colon_ohm, q_degC |
| 24 | 1395 | 0 | 311 | 6 | 0 | q_degC |
| 25 | 2644 | 0 | 440 | 0 | 0 | colon_ohm |
| 26 | 3500 | 0 | 42 | 1 | 0 | colon_ohm |
| 27 | 2450 | 0 | 66 | 3 | 0 | none |
| 28 | 2583 | 0 | 341 | 3 | 1 | colon_ohm |
| 29 | 3052 | 0 | 67 | 1 | 0 | split_uF |
| 30 | 2512 | 0 | 102 | 3 | 0 | none |
| 31 | 1572 | 0 | 150 | 2 | 0 | q_degC, split_uF |
| 32 | 2214 | 0 | 230 | 5 | 0 | q_degC, split_uF |
| 33 | 1930 | 0 | 168 | 4 | 1 | none |
| 34 | 3965 | 0 | 12 | 0 | 0 | none |
| 35 | 4498 | 0 | 54 | 0 | 1 | colon_ohm |
| 36 | 4170 | 0 | 54 | 0 | 1 | colon_ohm |
| 37 | 3188 | 0 | 29 | 0 | 0 | colon_ohm |
| 38 | 3520 | 0 | 44 | 0 | 1 | none |
| 39 | 3336 | 0 | 138 | 1 | 0 | colon_ohm |
| 40 | 2805 | 0 | 136 | 1 | 0 | colon_ohm |
| 41 | 4377 | 0 | 68 | 0 | 1 | colon_ohm |
| 42 | 4174 | 0 | 23 | 1 | 0 | colon_ohm |
| 43 | 2555 | 0 | 496 | 2 | 0 | none |
| 44 | 3123 | 0 | 97 | 1 | 0 | colon_ohm |
| 45 | 1300 | 0 | 224 | 6 | 0 | none |
| 46 | 1751 | 0 | 836 | 6 | 0 | none |
| 47 | 1973 | 0 | 328 | 1 | 0 | colon_ohm |
| 48 | 3637 | 0 | 72 | 1 | 0 | colon_ohm |
| 49 | 2149 | 0 | 96 | 1 | 0 | formfeed_math |
| 50 | 550 | 1 | 4 | 2 | 0 | none |
| 51 | 1631 | 0 | 88 | 1 | 0 | none |
| 52 | 3294 | 0 | 4 | 2 | 0 | none |
| 53 | 777 | 0 | 723 | 2 | 0 | split_uF |
| 54 | 2650 | 1 | 4 | 0 | 0 | none |
| 55 | 3504 | 0 | 139 | 0 | 0 | none |
| 56 | 807 | 0 | 411 | 0 | 0 | none |
| 57 | 281 | 0 | 172 | 0 | 0 | none |
| 58 | 709 | 0 | 352 | 0 | 0 | none |
| 59 | 809 | 1 | 1665 | 0 | 0 | none |
| 60 | 712 | 0 | 1759 | 0 | 0 | none |
| 61 | 522 | 0 | 1700 | 0 | 0 | none |
| 62 | 2049 | 0 | 0 | 0 | 0 | none |

</details>

