# ADS8588S — Datasheet (Exact Extraction)

> **Source:** [datasheet.pdf](./datasheet.pdf) | **Document ID:** `SBAS642A` | **Revision:** `A` (Dec 2016 / Apr 2017) | **Status:** `PRODUCTION DATA` | **Vendor:** Texas Instruments
> **Sibling Artifacts:** [summary.md](./summary.md) · [application.md](./application.md) · [functional.md](./functional.md) · [timing.md](./timing.md) · [layout.md](./layout.md) · [equations.md](./equations.md) · [specs.csv](./specs.csv) · [specs.json](./specs.json) · [pins.csv](./pins.csv) · [package.csv](./package.csv) · [tape_reel.csv](./tape_reel.csv) · [tray.csv](./tray.csv) · [bom.csv](./bom.csv) · [family.csv](./family.csv) · [modes.csv](./modes.csv) · [plot_stats.csv](./plot_stats.csv) · [metadata.json](./metadata.json) · [revision_history.csv](./revision_history.csv) · [design_rules.json](./design_rules.json) · [transfer_function.json](./transfer_function.json) · [related_docs.csv](./related_docs.csv) · [chunks.jsonl](./chunks.jsonl) · [plot_data/](./plot_data/)

---

## Key Embedded Visuals

- **Simplified Block Diagram (p. 1):** ![Simplified Block Diagram](./figures/figure_00_simplified_block.png)
- **64-Pin LQFP Pinout (p. 4):** ![Pinout](./figures/figure_pinout.png)
- **Functional Block Diagram (p. 25):** ![Functional Block Diagram](./figures/figure_functional_block.png)
- **Digitized Curves:** [Figure 12 — RIN vs Temp](./plot_data/figure_12_data.csv) · [Figure 15 — DNL](./plot_data/figure_15_data.csv) · [Figure 17 — INL](./plot_data/figure_17_data.csv)

---

## Page-by-Page Verbatim Extraction (Glyph-Cleaned)

### Page 1

```text
AIN_1P
AIN_1GND
AIN_2P
AIN_2GND
AIN_7P
AIN_7GND
AIN_8P
AIN_8GND
16-Bit
SAR
ADC
2.5 VREF
REFGND
DGND
AGND
DVDD
AVDD
ADC
Driver
REFIN/REFOUT
REFCAPB
REFSEL
Digital Filter
OS2
OS0
OS1
SAR 
Logic 
and 
Digital Control
DB[15:0]
DOUTA
DOUTB
PAR/SER
RANGE
RD/SCLK
CS
RESET
CONVSTA, CONVSTB
FRSTDATA
STBY
REFCAPA
BUSY
1 MΩ
Clamp
1 MΩ
3rd-Order
LPF
Clamp
PGA
ADC
Driver
1 MΩ
Clamp
1 MΩ
3rd-Order
LPF
Clamp
PGA
ADC
Driver
1 MΩ
Clamp
1 MΩ
3rd-Order
LPF
Clamp
PGA
ADC
Driver
1 MΩ
Clamp
1 MΩ
3rd-Order
LPF
Clamp
PGA
16-Bit
SAR
ADC
16-Bit
SAR
ADC
16-Bit
SAR
ADC
SER/PAR 
Interface
Copyright © 2017, Texas Instruments Incorporated
NOTE: There are 8 channels for the ADS8588S.
Product
Folder
Order
Now
Technical
Documents
Tools &
Software
Support &
Community
Reference
Design
An IMPORTANT NOTICE at the end of this data sheet addresses availability, warranty, changes, use in safety-critical applications,
intellectual property matters and other important disclaimers. PRODUCTION DATA.
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
ADS8588S 16-Bit, High-Speed, 8-Channel, Simultaneous-Sampling ADC with
Bipolar Inputs on a Single Supply
1
1
Features
1•
16-Bit ADC with Integrated Analog Front-End
•
Simultaneous Sampling: 8-Channels
•
Pin-Programmable Bipolar Inputs: ±10 V and ±5 V
•
High Input Impedance: 1 MΩ
•
5-V Analog Supply: 2.3-V to 5-V I/O Supply
•
Overvoltage Input Clamp with 7-kV ESD
•
Low-Drift, On-Chip Reference (2.5 V) and Buffer
•
Excellent Performance:
–
200-kSPS Max Throughput on All Channels
–
DNL: ±0.35 LSB; INL: ±0.45 LSB
–
SNR: 96.4 dB; THD: −114 dB
•
Over Temperature Performance:
–
Max Offset Drift: 3 ppm/°C
–
Gain Drift: 6 ppm/°C
•
On-Chip Digital Filter for Oversampling
•
Flexible Parallel, Byte, and Serial Interface
•
Temperature Range: –40°C to +125°C
•
Package: 64-Pin LQFP
2
Applications
•
Monitoring and Control for Power Grids
•
Protection Relays
•
Multi-Phase Motor Controls
•
Industrial Automation and Controls
•
Multichannel Data Acquisition Systems
3
Description
The ADS8588S device is an 8-channel, integrated
data
acquisition
(DAQ)
system
based
on
a
simultaneous-sampling,
16-bit
successive
approximation
(SAR)
analog-to-digital
converter
(ADC) operating at a maximum of 200 kSPS per
channel. The device features a complete analog
front-end for each channel, including a programmable
gain amplifier (PGA) with high input impedance of
1 MΩ, input clamp, low-pass filter, and an ADC input
driver. The device also features a low-drift, precision
reference with a buffer to drive the ADC. A flexible
digital interface supporting serial, parallel, and parallel
byte communication enables the device to be used
with a variety of host controllers.
The ADS8588S can be configured to accept ±10-V or
±5-V true bipolar inputs using a single 5-V supply.
The high input impedance allows direct connection
with sensors and transformers, thus eliminating the
need
for
external
driver
circuits.
The
high
performance and accuracy, along with zero-latency
conversions offered by this device, also make the
a
great
choice
for
many
industrial
automation and control applications.
Device Information(1)
PART NUMBER
PACKAGE
BODY SIZE (NOM)
LQFP (64)
10.00 mm × 10.00 mm
(1) For all available packages, see the orderable addendum at
the end of the datasheet.
Simplified Block Diagram
```

### Page 2

```text
2
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Table of Contents
1
Features.................................................................. 1
2
Applications ........................................................... 1
3
Description ............................................................. 1
4
Revision History..................................................... 2
5
Device Family Comparison Table ........................ 4
6
Pin Configuration and Functions......................... 4
7
Specifications......................................................... 6
7.1
Absolute Maximum Ratings ...................................... 6
7.2
ESD Ratings.............................................................. 7
7.3
Recommended Operating Conditions....................... 7
7.4
Thermal Information.................................................. 7
7.5
Electrical Characteristics........................................... 8
7.6
Timing Requirements: CONVST Control ................ 11
7.7
Timing Requirements: Data Read Operation.......... 11
7.8
Timing Requirements: Parallel Data Read Operation,
CS and RD Tied Together ....................................... 11
7.9
Timing Requirements: Parallel Data Read Operation,
CS and RD Separate ............................................... 12
7.10
Timing Requirements: Serial Data Read
Operation ................................................................. 12
7.11
Timing Requirements: Byte Mode Data Read
Operation ................................................................. 12
7.12
Timing Requirements: Oversampling Mode.......... 12
7.13
Timing Requirements: Exit Standby Mode............ 12
7.14
Timing Requirements: Exit Shutdown Mode......... 13
7.15
Switching Characteristics: CONVST Control ........ 13
7.16
Switching Characteristics: Parallel Data Read
Operation, CS and RD Tied Together ..................... 13
7.17
Switching Characteristics: Parallel Data Read
Operation, CS and RD Separate ............................. 14
7.18
Switching Characteristics: Serial Data Read
Operation ................................................................. 14
7.19
Switching Characteristics: Byte Mode Data Read
Operation ................................................................. 14
7.20
Typical Characteristics.......................................... 18
8
Detailed Description ............................................ 25
8.1
Overview ................................................................. 25
8.2
Functional Block Diagram ....................................... 25
8.3
Feature Description................................................. 26
8.4
Device Functional Modes........................................ 34
9
Application and Implementation ........................ 47
9.1
Application Information............................................ 47
9.2
Typical Application .................................................. 47
10
Power Supply Recommendations ..................... 51
11
Layout................................................................... 52
11.1
Layout Guidelines ................................................. 52
11.2
Layout Example .................................................... 52
12
Device and Documentation Support ................. 54
12.1
Documentation Support ........................................ 54
12.2
Receiving Notification of Documentation Updates 54
12.3
Community Resources.......................................... 54
12.4
Trademarks........................................................... 54
12.5
Electrostatic Discharge Caution............................ 54
12.6
Glossary................................................................ 54
13
Mechanical, Packaging, and Orderable
Information ........................................................... 54
4
Revision History
NOTE: Page numbers for previous revisions may differ from page numbers in the current version.
Changes from Original (December 2016) to Revision A
Page
•
Deleted ADS8586S and ADS8584S from document ............................................................................................................. 1
•
Changed document title.......................................................................................................................................................... 1
•
Changed first two sentences of Description section .............................................................................................................. 1
•
Changed Simplified Block Diagram figure: changed 2nd-order to 3rd-order and RANGE/SDI to RANGE in figure,
added title ............................................................................................................................................................................... 1
•
Changed Device Family Comparison Table to compare device family members.................................................................. 4
•
Changed AGND to DGND in DVDD to DGND row of Absolute Maximum Ratings table ...................................................... 6
•
Changed minimum specification from –96 to –64 in last row of external reference for EG parameter ................................. 8
•
Changed x-axis of DC Histogram of Codes (±10 V), DC Histogram of Codes (±5 V), and DNL for All Codes curves ....... 18
•
Changed x-axis of INL vs All Codes (±10 V) and INL vs All Codes (±5 V) curves .............................................................. 19
•
Changed second-order to third-order in first paragraph of Overview section ..................................................................... 25
•
Changed 2nd-order to 3rd-order and RANGE/SDI to RANGE in functional block diagram................................................. 25
•
Changed 2nd-order to 3rd-order in Front-End Circuit Schematic for Each Analog Input Channel figure............................ 26
•
Changed multiple to two in first sentence of second paragraph of Analog Inputs section .................................................. 26
•
Changed second to third in title and description of Third-Order, Low-Pass Filter (LPF) section......................................... 28
•
Added Butterworth to LPF description in Third-Order, Low-Pass Filter (LPF) section......................................................... 28
•
Changed second to third in titles of Third-Order LPF Magnitude Response and Third-Order LPF Phase Response
figures................................................................................................................................................................................... 28
```

### Page 3

```text
3
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Revision History (continued)
•
Changed 16-Bit ADC Transfer Function (Twos Complement Binary Format) figure for more accurate representation...... 33
•
Changed conversion to conversion results in first sentence of third paragraph in Serial Data Read section ..................... 42
•
Changed x-axis of curves DC Histogram for OSR2 to DC Histogram for OSR64 ............................................................... 45
•
Changed 2nd-order to 3rd-order in 8-Channel DAQ for Power Automation Using the ADS8588S figure........................... 47
•
Changed 2nd-order to 3rd-order in Input RC Low-Pass Filter figure ................................................................................... 48
•
Deleted PSRR Across Frequency (Without Decapacitor) figure from Power Supply Recommendations section............... 51
•
Changed PSRR Across Frequency (With Decapacitor) figure ............................................................................................ 51
```

### Page 4

> Structured table sidecar: [tables/table_01_family.md](./tables/table_01_family.md)

```text
64
AIN_8GND
17
DB1
1
AVDD
48
 AVDD
63
AIN_8P
18
DB2
2
AGND
47
 AGND
62
AIN_7GND
19
DB3
3
OS0
46
 REFGND
61
AIN_7P
20
DB4
4
OS1
45
 REFCAPB
60
AIN_6GND
21
DB5
5
OS2
44
 REFCAPA
59
AIN_6P
22
DB6
6
PAR/SER/BYTE SEL
43
 REFGND
58
AIN_5GND
23
DVDD
7
STBY
42
 REFIN/REFOUT
57
AIN_5P
24
DB7/DOUTA
8
RANGE
41
 AGND
56
AIN_4GND
25
DB8/DOUTB
9
CONVSTA
40
 AGND
55
AIN_4P
26
AGND
10
CONVSTB
39
 REGCAP2
54
AIN_3GND
27
DB9
11
RESET
38
 AVDD
53
AIN_3P
28
DB10
12
RD/SCLK
37
 AVDD
52
AIN_2GND
29
DB11
13
CS
36
 REGCAP1
51
AIN_2P
30
DB12
14
BUSY
35
 AGND
50
AIN_1GND
31
DB13
15
FRSTDATA
34
 REFSEL
49
AIN_1P
32
DB14/HBEN
16
DB0
33
 DB15/BYTE SEL
Not to scale
4
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
5
Device Family Comparison Table
PRODUCT
RESOLUTION (Bits)
CHANNELS
SAMPLE RATE (kSPS)
16
8, single-ended
200
ADS8586S
16
6, single-ended
250
ADS8584S
16
4, single-ended
330
ADS8578S
14
8, single-ended
200
6
Pin Configuration and Functions
PM Package: ADS8588S
64-Pin LQFP
Top View
```

### Page 5

> Structured table sidecar: [tables/table_02_pins_p5.md](./tables/table_02_pins_p5.md)

```text
5
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
(1)
AI = analog input; AO = analog output; AIO = analog input/output; DI = digital input; DO = digital output; DIO = digital input/output; P =
power supply; and NC = no connect.
Pin Functions
PIN
TYPE(1)
DESCRIPTION
NAME
NO.
AGND
2, 26, 35, 40, 41, 47
P
Analog ground pins
AIN_1GND
50
AI
Analog input channel 1: negative input
AIN_1P
49
AI
Analog input channel 1: positive input
AIN_2GND
52
AI
Analog input channel 2: negative input
AIN_2P
51
AI
Analog input channel 2: positive input
AIN_3GND
54
AI
Analog input channel 3: negative input
AIN_3P
53
AI
Analog input channel 3: positive input
AIN_4GND
56
AI
Analog input channel 4: negative input
AIN_4P
55
AI
Analog input channel 4: positive input
AIN_5GND
58
AI
Analog input channel 5: negative input
AIN_5P
57
AI
Analog input channel 5: positive input
AIN_6GND
60
AI
Analog input channel 6: negative input
AIN_6P
59
AI
Analog input channel 6: positive input
AIN_7GND
62
AI
Analog input channel 7: negative input
AIN_7P
61
AI
Analog input channel 7: positive input
AIN_8GND
64
AI
Analog input channel 8: negative input
AIN_8P
63
AI
Analog input channel 8: positive input
AVDD
1, 37, 38, 48
P
Analog supply pins. Decouple these pins to the closest AGND pins
(see the Power Supply Recommendations section)
BUSY
14
DO
Active high digital output indicating ongoing conversion
(see the BUSY (Output) section)
CONVSTA
9
DI
Active high logic input to control start of conversion for first half count of device input
channels (see the CONVSTA, CONVSTB (Input) section)
CONVSTB
10
DI
Active high logic input to control start of conversion for second half count of device input
channels (see the CONVSTA, CONVSTB (Input) section)
CS
13
DI
Active low logic input chip-select signal (see the CS (Input) section)
DB0
16
DO
Data output DB0 (LSB) in parallel interface mode (see the DB[6:0] section)
DB1
17
DO
Data output DB1 in parallel interface mode (see the DB[6:0] section)
DB2
18
DO
Data output DB2 in parallel interface mode (see the DB[6:0] section)
DB3
19
DO
Data output DB3 in parallel interface mode (see the DB[6:0] section)
DB4
20
DO
Data output DB4 in parallel interface mode (see the DB[6:0] section)
DB5
21
DO
Data output DB5 in parallel interface mode (see the DB[6:0] section)
DB6
22
DO
Data output DB6 in parallel interface mode (see the DB[6:0] section)
DB7/DOUTA
24
DO
Multi-function logic output pin (see the DB7/DOUTA section):
this pin is data output DB7 in parallel and parallel byte interface mode;
this pin is a data output pin in serial interface mode.
DB8/DOUTB
25
DO
Multi-function logic output pin (see the DB8/DOUTB section):
this pin is data output DB8 in parallel interface mode;
this pin is a data output pin in serial interface mode.
DB9
27
DO
Data output DB9 in parallel interface mode (see the DB[13:9] section)
DB10
28
DO
Data output DB10 in parallel interface mode (see the DB[13:9] section)
DB11
29
DO
Data output DB11 in parallel interface mode (see the DB[13:9] section)
DB12
30
DO
Data output DB12 in parallel interface mode (see the DB[13:9] section)
DB13
31
DO
Data output DB13 in parallel interface mode (see the DB[13:9] section)
DB14/HBEN
32
DIO
Multi-function logic input or output pin (see the DB14/HBEN section):
this pin is data output DB14 in parallel interface mode;
this pin is a control input pin for byte selection (high or low) in parallel byte interface mode
DB15/BYTE SEL
33
DIO
Multi-function logic input or output pin (see the DB15/BYTE SEL section):
this pin is data output DB15 (MSB) in parallel interface mode;
this pin is an active high control input pin to enable parallel byte interface mode.
DVDD
23
P
Digital supply pin; decouple with AGND on pin 26.
FRSTDATA
15
DO
Active high digital output indicating data read back from channel 1 of the device (see the
FRSTDATA (Output) section)
```

### Page 6

> Structured table sidecar: [tables/table_03_abs_max.md](./tables/table_03_abs_max.md)

```text
6
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Pin Functions (continued)
PIN
TYPE(1)
DESCRIPTION
NAME
NO.
OS0
3
DI
Oversampling mode control pin
(see the Oversampling Mode of Operation section)
OS1
4
DI
Oversampling mode control pin
(see the Oversampling Mode of Operation section)
OS2
5
DI
Oversampling mode control pin
(see the Oversampling Mode of Operation section)
PAR/SER/BYTE SEL
6
DI
Logic input pin to select between parallel, serial, or parallel byte interface mode (see the
Data Read Operation section)
RANGE
8
DI
Multi-function logic input pin (see the RANGE (Input) section):
when STBY pin is high, this pin selects the input range of the device (±10 V or ±5 V); when
STBY pin is low, this pin selects between the standby and shutdown modes.
RD/SCLK
12
DI
Multi-function logic input pin (see the RD/SCLK (Input) section):
this pin is an active-low ready input pin in parallel and parallel byte interface;
this pin is a clock input pin in serial interface mode.
REFCAPA
44
AO
Reference amplifier output pins. This pin must be shorted to REFCAPB and decoupled to
AGND using a low ESR, 10-µF ceramic capacitor.
REFCAPB
45
AO
Reference amplifier output pins. This pin must be shorted to REFCAPA and decoupled to
AGND using a low ESR, 10-µF ceramic capacitor.
REFGND
43, 46
P
Reference GND pin. This pin must be shorted to the analog GND plane and decoupled with
REFIN/REFOUT on pin 42 using a 10-µF capacitor.
REFIN/REFOUT
42
AIO
This pin acts as an internal reference output when REFSEL is high;
this pin functions as input pin for the external reference when REFSEL is low;
decouple with REFGND on pin 43 using a 10-µF capacitor.
REFSEL
34
DI
Active high logic input to enable the internal reference
(see the REFSEL (Input) section)
REGCAP1
36
AO
Output pin 1 for the internal voltage regulator; decouple separately to AGND using a 1-µF
capacitor.
REGCAP2
39
AO
Output pin 2 for the internal voltage regulator; decouple separately to AGND using a 1-µF
capacitor.
RESET
11
DI
Active high logic input to reset the device digital logic
(see the RESET (Input) section)
STBY
7
DI
Active low logic input to enter the device into one of the two power-down modes: standby or
shutdown (see the Power-Down Modes section)
(1)
Stresses beyond those listed under Absolute Maximum Ratings may cause permanent damage to the device. These are stress ratings
only, which do not imply functional operation of the device at these or any other conditions beyond those indicated under Recommended
Operating Conditions. Exposure to absolute-maximum-rated conditions for extended periods may affect device reliability.
(2)
Transient currents of up to 100 mA do not cause SCR latch-up.
7
Specifications
7.1
Absolute Maximum Ratings
at TA = 25°C (unless otherwise noted)(1)
MIN
MAX
UNIT
AVDD to AGND
–0.3
7.0
V
DVDD to DGND
–0.3
7.0
V
AGND to DGND
–0.3
0.3
V
Analog input voltage to AGND(2)
–15
15
V
Digital input to DGND
–0.3
DVDD + 0.3
V
REFIN to AGND
–0.3
AVDD + 0.3
V
Input current to any pin except supplies(2)
–10
10
mA
Temperature
Operating
–40
125
°C
Junction, TJ
150
Storage, Tstg
–65
150
```

### Page 7

> Structured table sidecar: [tables/table_04_esd.md](./tables/table_04_esd.md)

```text
7
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
(1)
JEDEC document JEP155 states that 500-V HBM allows safe manufacturing with a standard ESD control process.
(2)
JEDEC document JEP157 states that 250-V CDM allows safe manufacturing with a standard ESD control process.
7.2
ESD Ratings
VALUE
UNIT
V(ESD)
Electrostatic discharge
Human-body model (HBM), per
ANSI/ESDA/JEDEC JS-001(1)
All pins except analog inputs
±2000
V
Analog input pins only
±7000
Charged-device model (CDM), per JEDEC
specification JESD22-C101(2)
All pins
±500
7.3
Recommended Operating Conditions
over operating free-air temperature range (unless otherwise noted)
MIN
NOM
MAX
UNIT
AVDD
Analog supply voltage
4.75
5
5.25
V
DVDD
Digital supply voltage
2.3
3.3
AVDD
V
(1)
For more information about traditional and new thermal metrics, see the Semiconductor and IC Package Thermal Metrics application
report.
7.4
Thermal Information
THERMAL METRIC(1)
UNIT
PM (LQFP)
64 PINS
RθJA
Junction-to-ambient thermal resistance
46.0
°C/W
RθJC(top)
Junction-to-case (top) thermal resistance
7.8
°C/W
RθJB
Junction-to-board thermal resistance
20.1
°C/W
ψJT
Junction-to-top characterization parameter
0.3
°C/W
ψJB
Junction-to-board characterization parameter
19.6
°C/W
RθJC(bot)
Junction-to-case (bottom) thermal resistance
N/A
°C/W
```

### Page 8

> Structured table sidecar: [tables/table_07_elec_p8.md](./tables/table_07_elec_p8.md)

```text
8
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
(1)
Test Levels: (A) Tested at final test. Overtemperature limits are set by characterization and simulation. (B) Limits set by characterization
and simulation, across temperature range. (C) Typical value only for information, provided by design simulation.
(2)
Ideal input span, does not include gain or offset error.
(3)
LSB = least significant bit.
(4)
This parameter is the endpoint INL, not best-fit INL.
(5)
Gain error is calculated after adjusting for offset error, which implies that positive full-scale error = negative full-scale error = gain error ÷
2.
7.5
Electrical Characteristics
minimum and maximum specifications are at TA = –40°C to +125°C, AVDD = 4.75 V to 5.25 V; typical specifications are at TA
= 25°C; AVDD = 5 V, DVDD = 3 V, VREF = 2.5 V (internal), and fSAMPLE = 200 kSPS (unless otherwise noted)
PARAMETER
TEST CONDITIONS
MIN
TYP
MAX
UNIT
TEST
LEVEL(1)
ANALOG INPUTS
Full-scale input span(2)
(AIN_nP to AIN_nGND)
RANGE pin = 1
–10
10
V
A
RANGE pin = 0
–5
5
A
AIN_nP
Operating input range,
positive input
RANGE pin = 1
–10
10
V
A
RANGE pin = 0
–5
5
A
AIN_nGND
Operating input range,
negative input
All input ranges
–0.3
0
0.3
V
B
RIN
Input impedance
At TA = 25°C
0.85
1
1.15
MΩ
B
Input impedance drift
All input ranges
–25
±7
25
ppm/°C
B
IIkg(in)
Input leakage current
With voltage at AIN_nP = VIN,
all input ranges
(VIN – 2) / RIN
µA
A
SYSTEM PERFORMANCE
Resolution
16
Bits
A
NMC
No missing codes
16
Bits
A
DNL
Differential nonlinearity
All input ranges
–0.5
±0.35
0.5
LSB(3)
A
INL
Integral nonlinearity(4)
All input ranges
–1.5
±0.45
1.5
LSB
A
EG
Gain error(5)
All input
ranges,
external
reference
TA = –40°C to
+85°C
–64
±4
64
LSB
A
TA = –40°C to
+125°C
–64
±4
96
A
All input ranges,
internal reference
±4
A
Gain error matching
(channel-to-channel)
Input range = ±10 V,
external and internal reference
10
60
LSB
A
Input range = ±5 V,
external and internal reference
12
60
A
Gain error temperature drift
All input ranges,
external reference
–14
±6
14
ppm/°C
B
All input ranges,
internal reference
±10
B
EO
Offset error
Input range = ±10 V
–1.8
±0.15
1.8
mV
B
Input range = ±5 V
–1.8
±0.15
1.8
B
Offset error matching
(channel-to-channel)
All input ranges
0.3
2.4
mV
B
Offset error temperature drift
All input ranges
–3
±0.3
3
ppm/°C
B
SAMPLING DYNAMICS
tACQ
Acquisition time
1
µs
A
fS
Maximum throughput rate per channel
without latency
All eight channels included
200
kSPS
A
```

### Page 9

> Structured table sidecar: [tables/table_08_elec_p9.md](./tables/table_08_elec_p9.md)

```text
9
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Electrical Characteristics (continued)
minimum and maximum specifications are at TA = –40°C to +125°C, AVDD = 4.75 V to 5.25 V; typical specifications are at TA
= 25°C; AVDD = 5 V, DVDD = 3 V, VREF = 2.5 V (internal), and fSAMPLE = 200 kSPS (unless otherwise noted)
PARAMETER
TEST CONDITIONS
MIN
TYP
MAX
UNIT
TEST
LEVEL(1)
(6)
Calculated on the first nine harmonics of the input frequency.
(7)
Isolation crosstalk is measured by applying a full-scale sinusoidal signal up to 160 kHz to a channel, not selected in the multiplexing
sequence, and measuring the effect on the output of any selected channel.
(8)
Does not include the variation in voltage resulting from solder shift effects.
(9)
Recommended to use an X7R-grade, 0603-size ceramic capacitor for optimum performance (see the Layout Guidelines section).
DYNAMIC CHARACTERISTICS
SNR
Signal-to-noise ratio,
no oversampling
(VIN – 0.5 dBFS at 1 kHz)
Input range = ±10 V
91
92.7
dB
A
Input range = ±5 V
90.4
92.2
A
SNROSR
Signal-to-noise ratio,
oversampling = 16x
(VIN – 0.5 dBFS at 130 Hz)
Input range = ±10 V
95.5
96.4
dB
A
Input range = ±5 V
94.4
95.5
A
THD
Total harmonic distortion(6)
(VIN – 0.5 dBFS at 1 kHz)
All input ranges
–114
–95
dB
B
SINAD
Signal-to-noise + distortion ratio,
no oversampling
(VIN – 0.5 dBFS at 1 kHz)
Input range = ±10 V
90.7
92.7
dB
A
Input range = ±5 V
90.2
92.1
A
SINADOSR
Signal-to-noise + distortion ratio,
oversampling = 16x
(VIN – 0.5 dBFS at 130 Hz)
Input range = ±10 V
95
96.4
dB
A
Input range = ±5 V
94
95.4
A
SFDR
Spurious-free dynamic range
(VIN – 0.5 dBFS at 1 kHz)
All input ranges
–118
dB
B
Crosstalk isolation(7)
–95
dB
A
BW(–3 dB)
Small-signal
bandwidth
–3 dB
At TA = 25°C,
input range = ±10 V
24
kHz
B
At TA = 25°C,
input range = ±5 V
16
B
BW(–0.1 dB)
–0.1 dB
At TA = 25°C,
input range = ±10 V
14
kHz
B
At TA = 25°C,
input range = ±5 V
9.5
B
tGROUP
Group delay
Input range = ±10 V
13
µs
C
Input range = ±5 V
19
C
INTERNAL REFERENCE OUTPUT (REFSEL = 1)
VREF
(8)
Voltage on the REFIN/REFOUT pin
(configured as output)
At TA = 25°C
2.4975
2.5
2.5025
V
A
Internal reference temperature drift
7.5
ppm/°C
B
C(REFIN_ REFOUT)
Decoupling capacitor on
REFIN/REFOUT(9)
10
µF
B
V(REFCAP)
Reference voltage to the ADC
(on the REFCAPA, REFCAPB pin)
At TA = 25°C
3.996
4.0
4.004
V
A
Reference buffer output impedance
0.5
1
Ω
C
Reference buffer output temperature
drift
5
ppm/°C
B
C(REFCAP)
Decoupling capacitor on REFCAPA,
REFCAPB
10
µF
B
Turn-on time
C(REFCAP) = 10 µF,
C(REFIN_REFOUT) = 10 µF
25
ms
B
EXTERNAL REFERENCE INPUT (REFSEL = 0)
VREFIO_EXT
External reference voltage on REFIO
(configured as input)
2.475
2.5
2.525
V
B
Reference input impedance
100
MΩ
C
Reference input capacitance
10
pF
C
```

### Page 10

> Structured table sidecar: [tables/table_09_elec_p10.md](./tables/table_09_elec_p10.md)

```text
10
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Electrical Characteristics (continued)
minimum and maximum specifications are at TA = –40°C to +125°C, AVDD = 4.75 V to 5.25 V; typical specifications are at TA
= 25°C; AVDD = 5 V, DVDD = 3 V, VREF = 2.5 V (internal), and fSAMPLE = 200 kSPS (unless otherwise noted)
PARAMETER
TEST CONDITIONS
MIN
TYP
MAX
UNIT
TEST
LEVEL(1)
POWER-SUPPLY REQUIREMENTS
AVDD
Analog power-supply voltage
Analog supply
4.75
5
5.25
V
A
DVDD
Digital power-supply voltage
Digital supply range
2.3
3.3
AVDD
V
A
IAVDD_DYN
Analog supply current
(operational)
For ADS8588S, AVDD = 5 V,
fS = 200 kSPS,
internal reference
17.7
24.0
mA
A
For ADS8588S, AVDD = 5 V,
fS = 200 kSPS,
external reference
17.1
24.0
A
IAVDD_STC
Analog supply current
(static)
For ADS8588S, AVDD = 5 V,
internal reference,
device not converting
12.4
17.0
mA
A
For ADS8588S, AVDD = 5 V,
external reference,
device not converting
12.0
17.0
A
IAVDD_STDBY
AVDD supply
STANDBY current
At AVDD = 5 V, device in STDBY
mode,
internal reference
4.2
5.5
mA
A
At AVDD = 5 V, device in STDBY
mode,
external reference
3.8
5.5
A
IAVDD_PWR_ DN
AVDD supply
power-down current
At AVDD = 5 V, device in
PWR_DN, internal or
external reference,
TA = –40°C to +85°C
0.2
6
µA
A
IDVDD_DYN
Digital supply current
For ADS8588S,
DVDD = 3.3 V,
fS = 200 kSPS
0.15
0.3
mA
A
IDVDD_STDBY
DVDD supply STANDBY current
At AVDD = 5 V, device in STDBY
mode
0.05
1.5
µA
A
IDVDD_PWR-DN
DVDD supply power-down current
At AVDD = 5 V, device in
PWR_DN mode
0.05
1.5
µA
A
DIGITAL INPUTS (CMOS)
VIH
Digital high input voltage logic level
DVDD > 2.3 V
0.7 × DVDD
DVDD + 0.3
V
A
VIL
Digital low input voltage logic level
DVDD > 2.3 V
–0.3
0.3 × DVDD
V
A
Input leakage current
100
nA
A
Input pin capacitance
5
pF
A
DIGITAL OUTPUTS (CMOS)
VOH
Digital high output voltage logic level
IO = 100-µA source
0.8 × DVDD
DVDD
V
A
VOL
Digital low output voltage logic level
IO = 100-µA sink
0
0.2 × DVDD
V
A
Floating state leakage current
Only for SDO
1
µA
A
Internal pin capacitance
5
pF
A
TEMPERATURE RANGE
TA
Operating free-air temperature
–40
125
°C
A
```

### Page 11

> Structured table sidecar: [tables/table_10_timing_p11.md](./tables/table_10_timing_p11.md)

```text
11
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
7.6
Timing Requirements: CONVST Control
minimum and maximum specifications are at TA = –40°C to +125°C, typical specifications are at TA = 25°C; AVDD = 5 V,
2.3 V ≤DVDD ≤5.25 V, VREF = 2.5 V (internal), BUSY load = 20 pF, VIL and VIH at datasheet limits, and fSAMPLE = 200 kSPS
(unless otherwise noted) (see Figure 1)
MIN
NOM
MAX
UNIT
tACQ
Acquisition time:
BUSY falling edge to rising edge of trailing CONVSTA or CONVSTB
1
µs
tPH_CN
CONVSTA, CONVSTB pulse high time
25
ns
tPL_CN
CONVSTA, CONVSTB pulse low time
25
ns
tSU_BSYCS
Setup time: BUSY falling to CS falling
0
ns
tSU_RSTCN
Setup time: RESET falling to first rising edge of CONVSTA or CONVSTB
25
ns
tPH_RST
RESET pulse high time
50
ns
tD_CNAB
Delay between rising edges of CONVSTA and CONVSTB
500
µs
7.7
Timing Requirements: Data Read Operation
minimum and maximum specifications are at TA = –40°C to +125°C, typical specifications are at TA = 25°C; AVDD = 5 V,
2.3 V ≤DVDD ≤5.25 V, VREF = 2.5 V (internal), BUSY load = 20 pF, VIL and VIH at datasheet limits, and fSAMPLE = 200 kSPS
(unless otherwise noted) (see Figure 2)
MIN
NOM
MAX
UNIT
tDZ_CNCS
Delay between CONVSTA, CONVSTB rising edge to CS falling edge, start of
data read operation during conversion
10
ns
tDZ_CSBSY
Delay between CS rising edge to BUSY falling edge, end of data read
operation during conversion
40
ns
tSU_BSYCS
Setup time: BUSY falling edge to CS falling edge, start of data read operation
after conversion
0
ns
tD_CSCN
Delay between CS rising edge to CONVSTA, CONVSTB rising edge, end of
data read operation after conversion
10
ns
7.8
Timing Requirements: Parallel Data Read Operation, CS and RD Tied Together
minimum and maximum specifications are at TA = –40°C to +125°C, typical specifications are at TA = 25°C; AVDD = 5 V,
2.3 V ≤DVDD ≤5.25 V, VREF = 2.5 V (internal), load on DB[15:0] and FRSTDATA = 20 pF, VIL and VIH at datasheet limits,
and fSAMPLE = 200 kSPS (unless otherwise noted) (see Figure 3)
MIN
NOM
MAX
UNIT
tPH_CS,
tPH_RD
CS and RD high time
15
ns
tPL_CS,
tPL_RD
CS and RD low time
15
ns
tHT_RDDB,
tHT_CSDB
Hold time: RD and CS rising edge to DB[15:0] invalid
2.5
ns
```

### Page 12

```text
12
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
7.9
Timing Requirements: Parallel Data Read Operation, CS and RD Separate
minimum and maximum specifications are at TA = –40°C to +125°C, typical specifications are at TA = 25°C; AVDD = 5 V,
2.3 V ≤DVDD ≤5.25 V, VREF = 2.5 V (internal), load on DB[15:0] and FRSTDATA = 20 pF, VIL and VIH at datasheet limits,
and fSAMPLE = 200 kSPS (unless otherwise noted) (see Figure 4)
MIN
NOM
MAX
UNIT
tSU_CSRD
Setup time: CS falling edge to RD falling edge
0
ns
tHT_RDCS
Hold time: RD rising edge to CS rising edge
0
ns
tPL_RD
RD low time
15
ns
tPH_RD
RD high time
15
ns
tHT_CSDB
Hold time: CS rising edge to DB[15:0] becoming invalid
6
ns
tHT_RDDB
Hold time: RD rising edge to DB[15:0] becoming invalid
2.5
ns
7.10
Timing Requirements: Serial Data Read Operation
minimum and maximum specifications are at TA = –40°C to +125°C, typical specifications are at TA = 25°C; AVDD = 5 V,
2.3 V ≤DVDD ≤5.25 V, VREF = 2.5 V (internal), load on DOUTA, DOUTB, and FRSTDATA = 20 pF, VIL and VIH at datasheet
limits, and fSAMPLE = 200 kSPS (unless otherwise noted) (see Figure 5)
MIN
NOM
MAX
UNIT
tSCLK
SCLK time period
50
ns
tPH_SCLK
SCLK high time
0.45
0.55
tSCLK
tPL_SCLK
SCLK low time
0.45
0.55
tSCLK
tHT_CKDO
Hold time: SCLK rising edge to DOUTA, DOUTB invalid
7
ns
tSU_CSCK
Setup time: CS falling to first SCLK edge
8
ns
tHT_CKCS
Hold time: last SCLK active edge to CS high
10
ns
7.11
Timing Requirements: Byte Mode Data Read Operation
minimum and maximum specifications are at TA = –40°C to +125°C, typical specifications are at TA = 25°C; AVDD = 5 V,
2.3 V ≤DVDD ≤5.25 V, VREF = 2.5 V (internal), load on DB[7:0] and FRSTDATA = 20 pF, VIL and VIH at datasheet limits, and
fSAMPLE = 200 kSPS (unless otherwise noted) (see Figure 6)
MIN
NOM
MAX
UNIT
tSU_CSRD
Setup time: CS falling edge to RD falling edge
0
ns
tHT_RDCS
Hold time: RD rising edge to CS rising edge
0
ns
tPL_RD
RD low time
15
ns
tPH_RD
RD high time
15
ns
tHT_CSDB
Hold time: CS rising edge to DB[15:0] becoming invalid
6
ns
tHT_RDDB
Hold time: RD rising edge to DB[15:0] becoming invalid
2.5
ns
7.12
Timing Requirements: Oversampling Mode
MIN
NOM
MAX
UNIT
tHT_OS
Hold time: BUSY falling to OSx
20
ns
tSU_OS
Setup time: BUSY falling to OSx
20
ns
(1)
First conversion data must be discarded or RESET must be issued if the maximum timing is exceeded.
7.13
Timing Requirements: Exit Standby Mode
minimum and maximum specifications are at TA = –40°C to +125°C, typical specifications are at TA = 25°C, AVDD = 5 V,
2.3 V ≤DVDD ≤5.25 V, VREF = 2.5 V (internal), VIL and VIH at datasheet limits, and fSAMPLE = 200 kSPS (unless otherwise
noted) (see Figure 8)
MIN
NOM
MAX
UNIT
tD_STBYCN
Delay between STBY rising edge to CONVSTA or CONVSTB rising edge(1)
100
µs
```

### Page 13

```text
13
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
(1)
Excludes wake-up time for external reference device.
7.14
Timing Requirements: Exit Shutdown Mode
minimum and maximum specifications are at TA = –40°C to +125°C, typical specifications are at TA = 25°C; AVDD = 5 V,
2.3 V ≤DVDD ≤5.25 V, VREF = 2.5 V (internal), VIL and VIH at datasheet limits, and fSAMPLE = 200 kSPS (unless otherwise
noted) (see Figure 9)
MIN
NOM
MAX
UNIT
tD_SDRST
Delay between STBY rising edge to RESET rising edge
Internal reference mode
50
ms
External reference mode(1)
13
tPH_RST
RESET high time
50
ns
tD_RSTCN
Delay between RESET falling edge to CONVSTA or CONVSTB rising edge
25
µs
7.15
Switching Characteristics: CONVST Control
minimum and maximum specifications are at TA = –40°C to +125°C, typical specifications are at TA = 25°C; AVDD = 5 V,
2.3 V ≤DVDD ≤5.25 V, VREF = 2.5 V (internal), BUSY load = 20 pF, VIL and VIH at datasheet limits, and fSAMPLE = 200 kSPS
(unless otherwise noted) (see Figure 1)
PARAMETER
TEST CONDITIONS
MIN
TYP
MAX
UNIT
tCYC
ADC cycle time period
No oversampling, parallel read, serial
read with both DOUTA and DOUTB
during conversion
5
µs
No oversampling, serial read after
conversion with both DOUTA and
DOUTB
9.7
No oversampling, serial read after
conversion with only DOUTA or
DOUTB
15
tCONV
Conversion time: BUSY high time
No oversampling
3.7
3.8
3.9
µs
Oversampling by 2
8.4
8.8
Oversampling by 4
17.5
18.5
Oversampling by 8
36
38
Oversampling by 16
73
77
Oversampling by 32
148
155
Oversampling by 64
298
311
tD_CNBSY
Delay between trailing rising edges of
CONVSTA or CONVSTB and BUSY
rising
15
ns
7.16
Switching Characteristics: Parallel Data Read Operation, CS and RD Tied Together
minimum and maximum specifications are at TA = –40°C to +125°C, typical specifications are at TA = 25°C; AVDD = 5 V,
2.3 V ≤DVDD ≤5.25 V, VREF = 2.5 V (internal), load on DB[15:0] and FRSTDATA = 20 pF, VIL and VIH at datasheet limits,
and fSAMPLE = 200 kSPS (unless otherwise noted) (see Figure 3)
PARAMETER
TEST CONDITIONS
MIN
TYP
MAX
UNIT
tD_CSDB,
tD_RDDB
Delay time: CS and RD falling edge to
DB[15:0] becoming valid
(out of tri-state)
12
ns
tD_CSFD,
tD_RDFD
Delay time: CS and RD falling edge to
FRSTDATA going high or low out of tri-
state
10
ns
tDHZ_CSDB,
tDHZ_RDDB
Delay time: CS and RD rising edge to
DB[15:0] tri-state
12
ns
tDHZ_CSFD,
tDHZ_RDFD
Delay time: CS and RD rising edge to
FRSTDATA tri-state
10
ns
```

### Page 14

```text
14
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
7.17
Switching Characteristics: Parallel Data Read Operation, CS and RD Separate
minimum and maximum specifications are at TA = –40°C to +125°C, typical specifications are at TA = 25°C; AVDD = 5 V,
2.3 V ≤DVDD ≤5.25 V, VREF = 2.5 V (internal), load on DB[15:0] and FRSTDATA = 20 pF, VIL and VIH at datasheet limits,
and fSAMPLE = 200 kSPS (unless otherwise noted) (see Figure 4)
PARAMETER
TEST CONDITIONS
MIN
TYP
MAX
UNIT
tD_CSDB
Delay time: CS falling edge to DB[15:0]
becoming valid
(out of tri-state)
12
ns
tD_RDDB
Delay time: RD falling edge to new data
on DB[15:0]
17
ns
tDHZ_CSDB
Delay time: CS rising edge to DB[15:0]
becoming tri-state
12
ns
tD_CSFD
Delay time: CS falling edge to
FRSTDATA going low out of tri-state
15
ns
tDHZ_CSFD
Delay time: CS rising edge to
FRSTDATA going to tri-state
10
ns
tD_RDFD
Delay time: RD falling edge to
FRSTDATA going high or low
15
ns
7.18
Switching Characteristics: Serial Data Read Operation
minimum and maximum specifications are at TA = –40°C to +125°C, typical specifications are at TA = 25°C; AVDD = 5 V,
2.3 V ≤DVDD ≤5.25 V, VREF = 2.5 V (internal), load on DOUTA, DOUTB, and FRSTDATA = 20 pF, VIL and VIH at datasheet
limits, and fSAMPLE = 200 kSPS (unless otherwise noted) (see Figure 5)
PARAMETER
TEST CONDITIONS
MIN
TYP
MAX
UNIT
tD_CSDO
Delay time: CS falling edge to DOUTA,
DOUTB enable
(out of tri-state)
12
ns
tD_CKDO
Delay time: SCLK rising edge to valid
data on DOUTA, DOUTB
15
ns
tDZ_CSDO
Delay time: CS rising edge to DOUTA,
DOUTB going to tri-state
12
ns
tD_CSFD
Delay time: CS falling edge to
FRSTDATA from tri-state to high or low
10
ns
tDZ_CKFD
Delay time: 16th SCLK falling edge to
FRSTDATA falling edge
15
ns
tDHZ_CSFD
Delay time: CS rising edge to
FRSTDATA going to tri-state
10
ns
7.19
Switching Characteristics: Byte Mode Data Read Operation
minimum and maximum specifications are at TA = –40°C to +125°C, typical specifications are at TA = 25°C; AVDD = 5 V,
2.3 V ≤DVDD ≤5.25 V, VREF = 2.5 V (internal), load on DB[7:0] and FRSTDATA = 20 pF, VIL and VIH at datasheet limits, and
fSAMPLE = 200 kSPS (unless otherwise noted) (see Figure 6)
PARAMETER
TEST CONDITIONS
MIN
TYP
MAX
UNIT
tD_CSDB
Delay time: CS falling edge to DB[7:0]
becoming valid
(out of tri-state)
12
ns
tD_RDDB
Delay time: RD falling edge to new data
on DB[7:0]
17
ns
tDHZ_CSDB
Delay time: CS rising edge to DB[7:0]
becoming tri-state
12
ns
tD_CSFD
Delay time: CS falling edge to
FRSTDATA going low out of tri-state
10
ns
tD_RDFD
Delay time: RD falling edge to
FRSTDATA going low or high state
15
ns
tDHZ_CSFD
Delay time: CS rising edge to
FRSTDATA going to tri-state
10
ns
```

### Page 15

```text
CS
DB[15:0]
FRSTDATA
RD
,
tD_CSDB
tD_CSFD
AIN_1
Data
AIN_2
Data
tPH_RD
tDHZ_CSDB
tDHZ_CSFD
AIN_3
Data
AIN_4
Data
AIN_5
Data
AIN_6
Data
AIN_7
Data
AIN_8
Data
tD_RDDB
tPH_CS
tD_RDFD
tDHZ_RDDB
tDHZ_RDFD
tPL_RD
tPL_CS
tHT_RDDB
tHT_CSDB
CONVSTA
CONVSTB
BUSY
tDZ_CNCS
CS
tDZ_CSBSY
tSU_BSYCS
tD_CSCN
Read During Conversion
Read After Conversion
RESET
tPH_RST
tSU_RSTCN
CONVSTA
CONVSTB
BUSY
tCONV
tD_CNAB
tD_CNBSY
tACQ
tCYC
tPH_CN
tPL_CN
CS
tSU_BSYCS
RESET
tSU_RSTCN
tPH_RST
15
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Figure 1. CONVST Control Timing Diagram
Figure 2. Data Read Operation Timing Diagram
Figure 3. Parallel Data Read Operation, CS and RD Tied Together
```

### Page 16

```text
CS
DB[7:0]
FRSTDATA
RD
tD_CSDB
tD_CSFD
High Byte 
AIN_1
Low Byte 
AIN_1
High Byte 
AIN_2
Low Byte 
AIN_2
High Byte 
AIN_8
Low Byte 
AIN_8
tPH_RD
tHT_CSDB
tDHZ_CSDB
tDHZ_CSFD
tSU_CSRD
tPL_RD
Invalid
tD_RDFD
tHT_RDDB
tD_RDDB
tHT_RDCS
FRSTDATA
tDHZ_CSFD
CS
SCLK
DB15
DB14
DB13
DB1
DB0
DOUTA
DOUTB
tPH_SCLK
tPL_SCLK
tSCLK
tSU_CSCK
tD_CSDO
tHT_CKDO
tD_CKDO
tDZ_CKFD
tDZ_CSDO
tHT_CKCS
tD_CSFD
CS
DB[15:0]
FRSTDATA
RD
tD_CSDB
tD_CSFD
tD_RDFD
AIN_1
Data
AIN_2
Data
AIN_3
Data
AIN_4
Data
AIN_5
Data
AIN_6
Data
AIN_7
Data
AIN_8
Data
tPH_RD
tHT_CSDB
tDHZ_CSDB
tDHZ_CSFD
tSU_CSRD
tPL_RD
Invalid
tHT_RDDB
tD_RDDB
tHT_RDCS
16
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Figure 4. Parallel Data Read Operation, CS and RD Separate
Figure 5. Serial Data Read Operation Timing Diagram
Figure 6. Byte Mode Data Read Operation Timing Diagram
```

### Page 17

```text
STBY
tD_SDRST
RANGE
RESET
CONVSTA
CONVSTB
tPH_RST
tD_RSTCN
STBY
tD_STBYCN
RANGE
CONVSTA
CONVSTB
CONVSTA
CONVSTB
BUSY
OSR x
OSR latched for 
Conversion (N+1)
tHT_OS
Conversion 
N
Conversion 
N+1
tSU_OS
17
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Figure 7. Oversampling Mode Timing Diagram
Figure 8. Exit Standby Mode Timing Diagram
Figure 9. Exit Shutdown Mode Timing Diagram
```

### Page 18

```text
Output Codes
Number of Hits
0
300
600
900
1200
1500
1800
2100
-3
-2
-1
0
1
2
3
D009
Codes (LSB) 2's Complement
Differential Nonlinearity (LSB)
-32768
-16384
0
16384
32767
-0.5
-0.3
-0.1
0.1
0.3
0.5
D011
Free-Air Temperature (°C)
Input Impedance (MΩ)
-40
-7
26
59
92
125
0.95
0.97
0.99
1.01
1.03
1.05
D004
± 10 V
± 5 V
Output Codes
Number of Hits
0
500
1000
1500
2000
2500
3000
-3
-2
-1
0
1
2
3
D010
Input Voltage (V)
Analog Input Current (uA)
-10
-6
-2
2
6
10
-15
-9
-3
3
9
15
D002
25 C
-40 C
125 C
Input Voltage (V)
Analog Input Current (uA)
-5
-3
-1
1
3
5
-9
-6
-3
0
3
6
9
D003
25 C
-40 C
125 C
18
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
7.20
Typical Characteristics
at TA = 25°C, AVDD = 5 V, DVDD = 3 V, internal reference VREF = 2.5 V, and fS = 200 kSPS per channel (unless otherwise
noted)
Figure 10. Analog Input Current vs Input Voltage Over
Temperature (±10 V)
Figure 11. Analog Input Current vs Input Voltage Over
Temperature (±5 V)
Figure 12. Input Impedance vs Temperature
Mean = –0.14, sigma = 0.51, number of hits = 4096, VIN = 0 V
Figure 13. DC Histogram of Codes (±10 V)
Mean = –0.02, sigma = 0.54, number of hits = 4096, VIN = 0 V
Figure 14. DC Histogram of Codes (±5 V)
Figure 15. DNL for All Codes
```

### Page 19

```text
Free-Air Temperature (°C)
Integral Nonlinearity (LSB)
-40
-7
26
59
92
125
-1.5
-1
-0.5
0
0.5
1
1.5
D016
Maximum
Minimum
Free-Air Temperature (°C)
Offset Error (mV)
-40
-7
26
59
92
125
-1.8
-1.08
-0.36
0.36
1.08
1.8
D017
± 10 V
± 5 V
Codes (LSB) 2's Complement
Integral Nonlinearity (LSB)
-32768
-16384
0
16384
32767
-1.5
-1
-0.5
0
0.5
1
1.5
D014
Free-Air Temperature (°C)
Integral Nonlinearity (LSB)
-40
-7
26
59
92
125
-1.5
-1
-0.5
0
0.5
1
1.5
D015
Maximum
Minimum
Free-Air Temperature (°C)
Differential Nonlinearity (LSB)
-40
-7
26
59
92
125
-0.5
-0.3
-0.1
0.1
0.3
0.5
D012
Maximum
Minimum
Codes (LSB) 2's Complement
Integral Nonlinearity (LSB)
-32768
-16384
0
16384
32767
-1.5
-1
-0.5
0
0.5
1
1.5
D013
19
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Typical Characteristics (continued)
at TA = 25°C, AVDD = 5 V, DVDD = 3 V, internal reference VREF = 2.5 V, and fS = 200 kSPS per channel (unless otherwise
noted)
Figure 16. DNL vs Temperature
Figure 17. INL vs All Codes (±10 V)
Figure 18. INL vs All Codes (±5 V)
Figure 19. INL vs Temperature (±10 V)
Figure 20. INL vs Temperature (±5 V)
Figure 21. Offset Error vs Temperature
```

### Page 20

```text
Free-Air Temperature (°C)
Gain Error (LSB)
-40
-7
26
59
92
125
-64
-38.4
-12.8
12.8
38.4
64
D022
± 10 V
± 5 V
Gain Drift (ppm/qC)
Number of Hits
0
10
20
30
40
50
60
70
80
0
1.76 4.21 5.595 6.98 8.365 9.75 11.13512.52
14
D023
Free-Air Temperature (°C)
Offset Error (mV)
-40
-7
26
59
92
125
-1.8
-1.08
-0.36
0.36
1.08
1.8
D021
Channel 1
Channel 2
Channel 3
Channel 4
Channel 5
Channel 6
Channel 7
Channel 8
Offset Drift (ppm/qC)
Number of Hits
0
10
20
30
40
50
60
70
80
90
100
110
120
130
0
0.22 0.49 0.76 1.03 1.3 1.57 1.84 2.11 2.38 2.65
3
D020
Free-Air Temperature (°C)
Offset Error (mV)
-40
-7
26
59
92
125
-1.8
-1.08
-0.36
0.36
1.08
1.8
D019
Channel 1
Channel 2
Channel 3
Channel 4
Channel 5
Channel 6
Channel 7
Channel 8
Offset Drift (ppm/qC)
Number of Hits
0
10
20
30
40
50
60
70
80
90
100
110
120
130
0
0.355
0.76
1.165
1.57
1.975
2.38
2.785 3
D018
20
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Typical Characteristics (continued)
at TA = 25°C, AVDD = 5 V, DVDD = 3 V, internal reference VREF = 2.5 V, and fS = 200 kSPS per channel (unless otherwise
noted)
Figure 22. Offset Drift Histogram Distribution (±10 V)
Figure 23. Offset Error Across Channels vs Temperature
(±10 V)
Figure 24. Offset Drift Histogram Distribution (±5 V)
Figure 25. Offset Error Across Channels vs Temperature
(±5 V)
External reference
Figure 26. Gain Error vs Temperature
External reference
Figure 27. Gain Error Drift Histogram Distribution (±10 V)
```

### Page 21

```text
Frequency (kHz)
Amplitude (dB)
0
10
20
30
40
50
60
70
80
90
100
-200
-150
-100
-50
0
D028
Frequency (kHz)
Amplitude (dB)
0
10
20
30
40
50
60
70
80
90
100
-200
-150
-100
-50
0
D029
Source Resistance (k:)
Gain Error (%FS)
0
50
100
150
200
-5
0
5
10
15
20
25
D027
± 5 V
± 10 V
Free-Air Temperature (°C)
Gain Error (LSB)
-40
-7
26
59
92
125
-60
-40
-20
0
20
40
60
80
D026
Channel 1
Channel 2
Channel 3
Channel 4
Channel 5
Channel 6
Channel 7
Channel 8
Free-Air Temperature (°C)
Gain Error (LSB)
-40
-7
26
59
92
125
-60
-40
-20
0
20
40
60
80
D024
Channel 1
Channel 2
Channel 3
Channel 4
Channel 5
Channel 6
Channel 7
Channel 8
Gain Drift (ppm/qC)
Number of Hits
0
10
20
30
40
50
60
70
80
0
1.76 4.21 5.595 6.98 8.365 9.75 11.13512.52
14
D025
21
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Typical Characteristics (continued)
at TA = 25°C, AVDD = 5 V, DVDD = 3 V, internal reference VREF = 2.5 V, and fS = 200 kSPS per channel (unless otherwise
noted)
External reference
Figure 28. Gain Error Across Channels vs Temperature
(±10 V)
External reference
Figure 29. Gain Error Drift Histogram Distribution (±5 V)
External reference
Figure 30. Gain Error Across Channels vs Temperature
(±5 V)
Figure 31. Gain Error as a Function of External Source
Resistance
Number of points = 32k, SNR = 92.74 dB,
SINAD = 92.72 dB, THD = –116.32 dB, SFDR = 120.22 dB
Figure 32. Typical FFT Plot (±10 V)
Number of points = 32k, SNR = 92.18 dB,
SINAD = 92.16 dB, THD = –116.17 dB, SFDR = 120.53 dB
Figure 33. Typical FFT Plot (±5 V)
```

### Page 22

```text
Input Frequency (Hz)
Signal-to-Noise Ratio (dB)
82
84
86
88
90
92
94
96
98
100
10
100
1k
10k
100k
D034
OSR-0
OSR-2
OSR-4
OSR-8
OSR-16
OSR-32
OSR-64
Input Frequency (Hz)
Signal-to-Noise Ratio (dB)
86
88
90
92
94
96
98
10
100
1k
10k
100k
D035
OSR-0
OSR-2
OSR-4
OSR-8
OSR-16
OSR-32
OSR-64
Input Frequency (Hz)
Signal-to-Noise Ratio (dB)
87
88
89
90
91
92
93
94
10
100
1k
10k
100k
D032
± 10 V
± 5 V
Free-Air Temperature (°C)
Signal-to-Noise Ratio (dB)
-40
-7
26
59
92
125
90
91
92
93
94
95
D033
± 10 V
± 5 V
Frequency (kHz)
Amplitude (dB)
0
1.25
2.5
3.75
5
6.25
-200
-150
-100
-50
0
D030
Frequency (kHz)
Amplitude (dB)
0
1.25
2.5
3.75
5
6.25
-200
-150
-100
-50
0
D031
22
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Typical Characteristics (continued)
at TA = 25°C, AVDD = 5 V, DVDD = 3 V, internal reference VREF = 2.5 V, and fS = 200 kSPS per channel (unless otherwise
noted)
Number of points = 32k, SNR = 96.17 dB,
SINAD = 96.16 dB, THD = –120.92 dB, SFDR = 125.7 dB
Figure 34. Typical FFT Plot for OSR 16x (±10 V)
Number of points = 32k, SNR = 94.81 dB,
SINAD = 94.8 dB, THD = –121.32 dB, SFDR = 126.19 dB
Figure 35. Typical FFT Plot for OSR 16x (±5 V)
OSR = 0
Figure 36. SNR vs Input Frequency for Different Input
Ranges
OSR = 0
Figure 37. SNR vs Temperature for Different Input Ranges
Figure 38. SNR vs Input Frequency for Different OSR
(±10 V)
Figure 39. SNR vs Input Frequency for Different OSR
(±5 V)
```

### Page 23

```text
Input Frequency (Hz)
Total Harmonic Distortion (dB)
-120
-110
-100
-90
-80
-70
-60
1k
10k
100k
D040
0 k:
10 k:
20 k:
30 k:
40 k:
50 k:
61 k:
68.1 k:
82.5 k:
90.9 k:
100 k:
Input Frequency (Hz)
Total Harmonic Distortion (dB)
-120
-110
-100
-90
-80
-70
-60
1k
10k
100k
D041
0 k:
10 k:
20 k:
30 k:
40 k:
50 k:
61 k:
68.1 k:
82.5 k:
90.9 k:
100 k:
Input Frequency (Hz)
Total Harmonic Distortion (dB)
-130
-125
-120
-115
-110
-105
-100
-95
-90
-85
-80
10
100
1k
10k
100k
D038
± 10 V
± 5 V
Free-Air Temperature (°C)
Total Harmonic Distortion (dB)
-40
-7
26
59
92
125
-130
-125
-120
-115
-110
-105
-100
D039
± 10 V
± 5 V
Input Frequency (Hz)
Signal-to-Noise + Distortion Ratio (dB)
87
88
89
90
91
92
93
10
100
1k
10k
100k
D036
± 10 V
± 5 V
Free-AirTemperature (°C)
Signal-to-Noise + Distortion Ratio (dB)
-40
-7
26
59
92
125
90
91
92
93
94
95
D037
± 10 V
± 5 V
23
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Typical Characteristics (continued)
at TA = 25°C, AVDD = 5 V, DVDD = 3 V, internal reference VREF = 2.5 V, and fS = 200 kSPS per channel (unless otherwise
noted)
OSR = 0
Figure 40. SINAD vs Input Frequency for Different Input
Ranges
OSR = 0
Figure 41. SINAD vs Temperature for Different Input Ranges
Figure 42. THD vs Input Frequency for Different Input
Ranges
Figure 43. THD vs Temperature for Different Input Ranges
Figure 44. THD vs Input Frequency for Different Source
Impedances (±10 V)
Figure 45. THD vs Input Frequency for Different Source
Impedances (±5 V)
```

### Page 24

```text
Free-Air Temperature (°C)
Analog Supply Current (PA)
-40
-7
26
59
92
125
-1
0
1
2
3
4
5
6
D057
Free-Air Temperature (°C)
Analog Supply Current (mA)
-40
-7
26
59
92
125
4.12
4.14
4.16
4.18
4.2
4.22
4.24
4.26
D056
Free-Air Temperature (°C)
Analog Supply Current (mA)
-40
-7
26
59
92
125
16.5
17
17.5
18
18.5
19
19.5
D053
± 10 V
± 5 V
Free-Air Temperature (°C)
Analog Supply Current (mA)
-40
-7
26
59
92
125
11
11.5
12
12.5
13
13.5
14
14.5
D055
± 10 V
± 5 V
Frequency (kHz)
Isolation Cross Talk (dB)
-140
-130
-120
-110
-100
-90
100m
1
10
100
D042
±5 V
±10 V
Frequency (kHz)
Isolation Cross Talk (dB)
-150
-140
-130
-120
-110
-100
-90
100m
1
10
100
D043
± 5 V
± 10 V
24
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Typical Characteristics (continued)
at TA = 25°C, AVDD = 5 V, DVDD = 3 V, internal reference VREF = 2.5 V, and fS = 200 kSPS per channel (unless otherwise
noted)
Figure 46. Isolation Crosstalk vs Noise Frequency
(Inputs Within Range)
Figure 47. Isolation Crosstalk vs Noise Frequency
(Saturated Inputs)
Figure 48. Analog Supply Current (Operational) vs
Temperature
Figure 49. Analog Supply Current (Static) vs Temperature
(Sampling)
Figure 50. Analog Supply Current vs Temperature
(Standby)
Figure 51. Analog Supply Current vs Temperature
(Shutdown)
```

### Page 25

```text
16-Bit
SAR 
ADC
2.5-V VREF
REFGND
DGND
AGND
DVDD
AVDD
ADC
Driver
REFIN/REFOUT
REFCAPB
REFSEL
Digital Filter
OS1
OS0
OS2
SAR
Logic and
Digital Control  
DB[15:0] 
DOUTA
DOUTB
RANGE
CS
RESET
CONVSTA, CONVSTB
FRSTDATA
REFCAPA
BUSY
1 M

Clamp
3rd-Order
LPF
Clamp
PGA
ADC
Driver
Clamp
Clamp
PGA
ADC
Driver
Clamp
Clamp
PGA
Clamp
Clamp
PGA
Clamp
Clamp
PGA
Clamp
Clamp
PGA
Clamp
Clamp
PGA
Clamp
Clamp
PGA
AIN_1P
AIN_1GND
AIN_2P
AIN_2GND
AIN_3P
AIN_3GND
AIN_4P
AIN_4GND
AIN_5P
AIN_5GND
AIN_6P
AIN_6GND
AIN_7P
AIN_7GND
AIN_8P
AIN_8GND
PAR/SER
RD/SCLK
STBY
SER/PAR
Interface
ADC
Driver
ADC
Driver
ADC
Driver
ADC
Driver
ADC
Driver
16-Bit
SAR 
ADC
16-Bit
SAR 
ADC
16-Bit
SAR 
ADC
16-Bit
SAR 
ADC
16-Bit
SAR 
ADC
16-Bit
SAR 
ADC
16-Bit
SAR 
ADC
1 M

1 M

1 M

1 M

1 M

1 M

1 M

1 M

1 M

1 M

1 M

1 M

1 M

1 M

1 M

3rd-Order
LPF
3rd-Order
LPF
3rd-Order
LPF
3rd-Order
LPF
3rd-Order
LPF
3rd-Order
LPF
3rd-Order
LPF
Copyright © 2017, Texas Instruments Incorporated
25
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
8
Detailed Description
8.1
Overview
The ADS8588S is a 16-bit data acquisition (DAQ) system with 8-channel analog inputs. Each analog input
channel consists of an input clamp protection circuit, a programmable gain amplifier (PGA), a third-order, low-
pass filter, and a track-and-hold circuit that facilitates simultaneous sampling of the signals on all input channels.
The sampled signal is digitized using a 16-bit analog-to-digital converter (ADC), based on the successive
approximation register (SAR) architecture. This overall system can achieve a maximum throughput of 200 kSPS
for all channels. The device features a 2.5-V internal reference with a fast-settling buffer, a programmable digital
averaging filter to improve noise performance, and high speed serial and parallel interfaces for communication
with a wide variety of digital hosts.
The device operates from a single 5-V analog supply and can accommodate true bipolar input signals of ±10 V
and ±5 V. The input clamp protection circuitry can tolerate voltages up to ±15 V. The device offers a constant
1-MΩ resistive input impedance irrespective of the sampling frequency or the selected input range. The
integration of multiple, simultaneously sampling precision ADC inputs and analog front-end circuits with high
input impedance operating from a single 5-V supply offers a simplified end solution without requiring external
high-voltage bipolar supplies and complicated driver circuits.
8.2
Functional Block Diagram
```

### Page 26

```text
AIN_nP
AIN_nGND
    ADC
   Driver
1 MΩ
Clamp
1 MΩ
Clamp
PGA
16-Bit
SAR
ADC
3rd-Order
LPF
26
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
8.3
Feature Description
8.3.1
Analog Inputs
The ADS8588S has 8 analog input channels, such that the positive inputs AIN_nP (n = 1 to 8) are the single-
ended analog inputs and the negative inputs AIN_nGND are tied to GND. Figure 52 shows the simplified circuit
schematic for each analog input channel, including the input clamp protection circuit, PGA, low-pass filter, high-
speed ADC driver, and a precision 16-bit SAR ADC.
Figure 52. Front-End Circuit Schematic for Each Analog Input Channel
The device can support two bipolar, single-ended input voltage ranges based on the logic level of the RANGE
input pin. As explained in the RANGE (Input) section, the input voltage range for all analog channels can be
configured to bipolar ±10 V or ±5 V. The device samples the voltage difference (AIN_nP – AIN_nGND) between
the selected analog input channel and the AIN_nGND pin. The device allows a ±0.3-V range on the AIN_nGND
pin for all analog input channels. Use this feature in modular systems where the sensor or signal conditioning
block is further away from the ADC on the board and when a difference in the ground potential of the sensor or
signal conditioner from the ADC ground is possible. In such cases, running separate wires from the AIN_nGND
pin of the device to the sensor or signal conditioning ground is recommended.
8.3.2
Analog Input Impedance
Each analog input channel in the device presents a constant resistive impedance of 1 MΩ. The input impedance
for each channel is independent of either the input signal frequency, the configured range of the ADC, or the
oversampling mode. The primary advantage of such high-impedance inputs is the ease of driving the ADC inputs
without requiring driving amplifiers with low output impedance. Bipolar, high-voltage power supplies are not
required in the system because this ADC does not require any high-voltage, front-end drivers. In most
applications, the signal sources or sensor outputs can be directly connected to the ADC input, thus significantly
simplifying the design of the signal chain.
In order to maintain the dc accuracy of the system, matching the external source impedance on the AIN_nP input
pin with an equivalent resistance on the AIN_nGND pin is recommended (see Figure 54). This matching helps to
cancel any additional offset error contributed by the external resistance.
8.3.3
Input Clamp Protection Circuit
As shown in Figure 52, the ADS8588S features an internal clamp protection circuit on each of the 8 analog input
channels. Use of external protection circuits is recommended as a secondary protection scheme to protect the
device. Using external protection devices helps with protection against surges, electrostatic discharge (ESD), and
electrical fast transient (EFT) conditions.
The input clamp protection circuit on the ADS8588S allows each analog input to swing up to a maximum voltage
of ±15 V. Beyond an input voltage of ±15 V, the input clamp circuit turns on, still operating off the single 5-V
supply. Figure 53 illustrates a typical current versus voltage characteristic curve for the input clamp. There is no
current flow in the clamp circuit for input voltages up to ±15 V. Beyond this voltage, the input clamp circuit turns
on.
```

### Page 27

```text
REXT
AIN_nP
AIN_nGND
REXT
Input 
Signal
C
1 M
Clamp
1 M
Clamp
PGA
Input Voltage (V)
Input Clamp Current (mA)
-20
-15
-10
-5
0
5
10
15
20
-50
-40
-30
-20
-10
0
10
20
30
40
50
D007
27
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Feature Description (continued)
Figure 53. I-V Curve for an Input Clamp Protection Circuit (AVDD = 5 V)
For input voltages above the clamp threshold, make sure that input current never exceeds the absolute
maximum rating (see the Absolute Maximum Ratings table) of ±10 mA to prevent any damage to the device.
Figure 54 shows that a small series resistor placed in series with the analog inputs is an effective way to limit the
input current. In addition to limiting the input current, this resistor can also provide an antialiasing, low-pass filter
when coupled with a capacitor. In order to maintain the dc accuracy of the system, matching the external source
impedance on the AIN_nP input pin with an equivalent resistance on the AIN_nGND pin is recommended. This
matching helps to cancel any additional offset error contributed by the external resistance.
Figure 54. Matching Input Resistors on the Analog Inputs of Devices
The input overvoltage protection clamp on the ADS8588S is intended to control transient excursions on the input
pins. Leaving the device in a state such that the clamp circuit is activated for extended periods of time in normal
or power-down mode is not recommended because this fault condition can degrade device performance and
reliability.
8.3.4
Programmable Gain Amplifier (PGA)
The device offers a programmable gain amplifier (PGA) at each individual analog input channel that converts the
original single-ended input signal into a fully-differential signal to drive the internal 16-bit ADC. The PGA also
adjusts the common-mode level of the input signal before being fed into the ADC to ensure maximum usage of
the ADC input dynamic range. Depending on the range of the input signal, the PGA gain can be accordingly
adjusted by configuring the RANGE pin of the ADC (see the RANGE (Input) section).
The PGA uses a very highly matched network of resistors for multiple gain configurations. Matching between
these resistors and the amplifiers across all channels is accurately trimmed to keep the overall gain error low
across all channels and input ranges.
```

### Page 28

```text
Input Frequency (Hz)
Magnitude (dB)
-10
-8
-6
-4
-2
0
100
1k
10k
100k
D046
± 5 V
± 10 V
Input Frequency (Hz)
Phase Delay (µs)
0
5
10
15
20
25
30
1
10
100
1k
10k
100k
D047
± 5 V
± 10 V
28
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Feature Description (continued)
8.3.5
Third-Order, Low-Pass Filter (LPF)
In order to mitigate the noise of the front-end amplifiers and gain resistors of the PGA, each analog input channel
of the ADS8588S features a third-order, Butterworth, antialiasing, low-pass filter (LPF) at the output of the PGA.
Figure 55 and Figure 56, respectively, show the magnitude and phase response of the analog antialiasing filter.
For maximum performance, the –3-dB cutoff frequency for the antialiasing filter is designed to be equal to 24 kHz
for ±10-V range and 16 kHz for ±5-V range.
Figure 55. Third-Order LPF Magnitude Response
Figure 56. Third-Order LPF Phase Response
8.3.6
ADC Driver
In order to meet the performance of a 16-bit, SAR ADC at the maximum sampling rate (200 kSPS per channel),
the capacitors at the input of the ADC must be successfully charged and discharged during the acquisition time
window. The inputs of the ADC must settle to better than 16-bit accuracy before any sampled analog voltage
gets converted. This drive requirement at the inputs of the ADC necessitates the use of a high-bandwidth, low-
noise, and stable amplifier buffer. The ADS8588S features an integrated input driver as part of the signal chain
for each analog input. This integrated input driver eliminates the need for any external amplifier, thus simplifying
the signal chain design for the user.
8.3.7
Digital Filter and Noise
The ADS8588S features an optional digital averaging filter that can be used in slower throughput applications
requiring lower noise and higher dynamic range. As explained in Table 1, the oversampling ratio of the digital
filter is determined by the configuration of the OS[2:0] pins. The overall throughput of the ADC decreases
proportionally with increase in the oversampling ratio.
Table 1. Oversampling Bit Decoding
OS[2:0]
OS
RATIO
SNR
±10-V INPUT
(dB)
SNR
±5-V INPUT
(dB)
3-dB BANDWIDTH
±10-V INPUT
(kHz)
3-dB BANDWIDTH
±5-V INPUT
(kHz)
MAX THROUGHPUT
PER CHANNEL
(kSPS)
000
No OS
92.7
92.2
24
16
200
001
2
93.5
92.5
23
15.7
100
010
4
94.5
93.4
19.2
14.5
50
011
8
95.6
94.3
11.2
10.6
25
100
16
96.4
95.5
5.6
5.6
12.5
101
32
96.8
96.4
2.8
2.8
6.25
110
64
97.1
96.9
1.4
1.4
3.125
111
Invalid
—
—
—
—
—
```

### Page 29

```text
ADC
2.5-V VREF
REFCAPB
REFIN/REFOUT
AGND
10 PF
REFGND
10 PF
REFSEL
AVDD
REFCAPA
DVDD
29
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
In oversampling mode (see the Oversampling Mode of Operation section), the ADC takes the first sample for
each channel at the rising edge of the CONVSTA, CONVSTB signals. After converting the first sample, the
subsequent samples are taken by an internally generated sampling control signal. The samples are then
averaged to reduce the noise of the signal chain as well as to improve the SNR of the ADC. The final output is
also decimated to provide a 16-bit output for each channel. Table 1 lists the typical SNR performance for both
the ±10-V and ±5-V input ranges, including the –3-dB bandwidth and proportional maximum throughput per
channel. When the oversampling ratio increases, there is a proportional improvement in the SNR performance
and decrease in the bandwidth of the input filter.
8.3.8
Reference
The ADS8588S can operate with either an internal voltage reference or an external voltage reference using an
internal gain amplifier. The internal or external reference selection is determined by an external REFSEL pin, as
explained in the REFSEL (Input) section. The REFIN/REFOUT pin outputs the internal band-gap voltage (in
internal reference mode) or functions as an input to the external reference voltage (in external reference mode).
In both cases, the on-chip amplifier is always enabled. Use this internal amplifier to gain the reference voltage
and drive the actual reference input of the internal ADC core for maximizing performance. The REFCAPA (pin
45) and REFCAPB (pin 44) pins must be shorted together externally and a ceramic capacitor of 10 µF (minimum)
must be connected between this node and REFGND (pin 43) to ensure that the internal reference buffer is
operating as closed loop.
8.3.8.1
Internal Reference
The device has an internal 2.5-V (nominal value) band-gap reference. In order to select the internal reference,
the REFSEL pin must be tied high or connected to DVDD. When the internal reference is used, REFIN/REFOUT
(pin 42) becomes an output pin with the internal reference value. A 10-μF (minimum) decoupling capacitor, as
shown in Figure 57, is recommended to be placed between the REFIN/REFOUT pin and REFGND (pin 43). The
capacitor must be placed as close to the REFIN/REFOUT pin as possible. The output impedance of the internal
band-gap creates a low-pass filter with this capacitor to band-limit the noise of the band-gap output. The use of a
smaller capacitor increases the reference noise in the system, thus degrading SNR and SINAD performance. Do
not use the REFIN/REFOUT pin to drive external ac or dc loads because of the limited current output capability
of the pin. The REFIN/REFOUT pin can be used as a reference source if followed by a suitable op amp buffer.
Figure 57. Device Connections for Using an Internal 2.5-V Reference
```

### Page 30

```text
0
5
10
15
20
25
30
-4
-3
-2
-1
0
1
Number of Devices 
Error in REFIO Voltage (mV) 
C065 
REFIO Initial Acuuracy (mV)
Number of Hits
0
50
100
150
200
250
300
350
400
450
500
550
600
650
700
-2.5
-2.2
-1.6
-1
-0.4
0.2
0.8
1.4
2
2.5
D048
30
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
The device internal reference is factory trimmed to a maximum initial accuracy of ±2.5 mV. The histogram in
Figure 58 shows the distribution of the internal voltage reference output taken from more than 2100 production
devices.
Figure 58. Internal Reference Accuracy at Room Temperature Histogram
The initial accuracy specification for the internal reference can be degraded if the die is exposed to any
mechanical, thermal, or environmental stress (such as humidity). Heating the device when being soldered to a
printed circuit board (PCB) and any subsequent solder reflow is a primary cause for shifts in the VREF value. The
main cause of thermal hysteresis is a change in die stress and therefore is a function of the package, die-attach
material, and molding compound, as well as the layout of the device itself.
In order to illustrate this effect, 80 devices were soldered using lead-free solder paste with the suggested
manufacturer reflow profile, as explained in the AN-2029 Handling & Process Recommendations application
report. The internal voltage reference output is measured before and after the reflow process and Figure 59
shows the typical shift in value. Although all tested units exhibit a positive shift in the output voltages, negative
shifts are also possible. The histogram in Figure 59 shows the typical shift for exposure to a single reflow profile.
Exposure to multiple reflows, which is common on PCBs with surface-mount components on both sides, causes
additional shifts in the output voltage. If the PCB is to be exposed to multiple reflows, solder the ADS8588S in
the second pass to minimize device exposure to thermal stress.
Figure 59. Solder Heat Shift Distribution Histogram
The internal reference is also temperature compensated to provide excellent temperature drift over an extended
industrial temperature range of –40°C to 125°C. Figure 60 illustrates the variation of the internal reference
voltage across temperature for different values of the AVDD supply voltage. The typical specified value of the
reference voltage drift over temperature is 7.5 ppm/°C.
```

### Page 31

```text
ADC
2.5-V VREF
REFCAPB
REFIN/REFOUT
AGND
10 PF
REFGND
CREF
REFSEL
AVDD
REF5025
(Refer to Device 
Datasheet for Detailed Pin 
Configuration)
AVDD
OUT
REFCAPA
Copyright © 2017, Texas Instruments Incorporated
Free-Air Temperature (°C)
REFIO Voltage (V)
-40
-7
26
59
92
125
2.495
2.497
2.499
2.501
2.503
2.505
D049
AVDD = 4.75 V
AVDD = 5 V
AVDD = 5.25 V
31
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Figure 60. Variation of Internal Reference Output (REFIN/REFOUT) vs Supply and Temperature
8.3.8.2
External Reference
For applications that require a reference voltage with lower temperature drift or a common reference voltage for
multiple devices, the ADS8588S offers a provision to use an external reference, using the internal buffer to drive
the ADC reference pin. In order to select the external reference mode, either tie the REFSEL pin low or connect
this pin to AGND. In this mode, an external 2.5-V reference must be applied at REFIN/REFOUT (pin 42), which
becomes a high-impedance input pin. Any low-drift, small-size external reference can be used in this mode
because the internal buffer is optimally designed to handle the dynamic loading on the ADC reference input. The
output of the external reference must be filtered to minimize the resulting effect of the reference noise on system
performance. Figure 61 shows a typical connection diagram for this mode.
Figure 61. Device Connections for Using an External 2.5-V Reference
```

### Page 32

```text
REFSEL
DVDD
REFIN/REFOUT
10 PF
TI Device
REFSEL
REFIN/REFOUT
100 nF
TI Device
REFSEL
REFIN/REFOUT
100 nF
TI Device
REFGND
REFGND
REFGND
DGND
DGND
Configured as Output
Configured as Input
Configured as Input
Copyright © 2017, Texas Instruments Incorporated
Free-Air Temperature (°C)
REFCAP Voltage (V)
-40
-7
26
59
92
125
3.99
3.995
4
4.005
4.01
D051
AVDD = 4.75 V
AVDD = 5 V
AVDD = 5.25 V
REFCAP Drift (ppm/qC)
Number of hits
0
1
2
3
4
5
6
7
8
0
0.665
1.325
1.985
2.645
3.305
4
D052
32
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
For closed-loop operation of the internal reference buffer, the REFCAPA and REFCAPB pins must be externally
shorted together. The output of the internal reference buffer appears at the REFCAP pin. A minimum
capacitance of 10 μF must be placed between the REFCAPA, REFCAPB pins and REFGND (pin 43). Do not use
this internal reference buffer to drive external ac or dc loads due to it's limited current output capability.
Figure 62 shows that the performance of the internal buffer output is very stable across the entire operating
temperature range of –40°C to +125°C. Figure 63 shows that the typical specified value of the reference buffer
drift over temperature is 5 ppm/°C.
Figure 62. Variation of Reference Buffer Output
(REFCAPA, REFCAPB) Across Supply and Temperature
Number of samples = 30
Figure 63. Reference Buffer Temperature Drift Histogram
8.3.8.3
Supplying One VREF to Multiple Devices
For applications that require multiple ADS8588S devices, using the same reference voltage source for all the
ADCs helps eliminate any potential errors in the system resulting from mismatch between multiple reference
sources.
Figure 64 shows the recommended connection diagram for an application that uses one device in internal
reference mode and provides the reference source for other devices. The device used as source of the voltage
reference is bypassed by a 10-μF capacitor on the REFIN/REFOUT pin, whereas the other devices are bypassed
with a 100-nF capacitor.
Figure 64. Multiple Devices Connected With an Internal Reference From One Device
```

### Page 33

```text
1000 ««0000
(8000h)
0111 ««1111
(7FFFh)
0000 ««0000
(0000h)
PFS ± 1.5 LSB
0 V ± 0.5 LSB
NFS + 0.5 LSB
ADC Output Code
Analog Input (AIN_nP t AIN_nGND)
NFS
PFS
FSR = PFS ± NFS
REFSEL
REFIN/REFOUT
100 nF
TI Device
REFSEL
REFIN/REFOUT
100 nF
TI Device
REFSEL
REFIN/REFOUT
100 nF
TI Device
REFGND
REFGND
REFGND
DGND
DGND
DGND
CREF
REF5025
(Refer to Device 
Datasheet for Detailed 
Pin Configuration)
AVDD
OUT
Copyright © 2017, Texas Instruments Incorporated
33
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Figure 65 shows the recommended connection diagram for an application that uses an external voltage
reference (such as the REF5025) to provide the reference source for multiple devices.
Figure 65. Multiple Devices Connected Using an External Reference
8.3.9
ADC Transfer Function
The ADS8588S is a multichannel device that supports two single-ended, bipolar input ranges of ±10 V and ±5 V
on all input channels. The device outputs 16 bits of conversion data in binary twos complement format for both
bipolar input ranges. The format for the output codes is the same across all analog channels.
Figure 66 shows the ideal transfer characteristic for each ADC channel for all input ranges. The full-scale range
(FSR) for each input signal is equal to the difference between the positive full-scale (PFS) input voltage and the
negative full-scale (NFS) input voltage. The LSB size is equal to FSR / 216 = FSR / 65536 because the resolution
of the ADC is 16 bits. Table 2 lists the LSB values corresponding to the different input ranges.
Figure 66. 16-Bit ADC Transfer Function (Twos Complement Binary Format)
Table 2. ADC LSB Values for Different Input Ranges
INPUT RANGE (V)
POSITIVE FULL-SCALE (V)
NEGATIVE FULL-SCALE (V)
FULL-SCALE RANGE (V)
LSB (µV)
±10
10
–10
20
305.18
±5
5
–5
10
152.59
```

### Page 34

```text
34
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
8.4
Device Functional Modes
8.4.1
Device Interface: Pin Description
8.4.1.1
REFSEL (Input)
The REFSEL pin is a digital input pin that enables selection between the internal and external reference mode of
operation for the device. If the REFSEL pin is set to logic high, then the internal reference is enabled and
selected. If this pin is set to logic low, then the internal band-gap reference circuit is disabled and powered down.
In this mode, an external reference voltage must be provided to the REFIN/REFOUT pin. Under both conditions,
the internal reference buffer is always enabled.
The REFSEL pin is an asynchronous logic input. The device output on the REFIN/REFOUT pin starts changing
immediately with a change in state of the REFSEL input pin. During power-up, the device wakes up in internal or
external reference mode depending on the state of the REFSEL input pin.
8.4.1.2
RANGE (Input)
The RANGE pin is a digital input pin that allows the input range to be selected for all analog input channels. If
this pin is set to logic high, the device is configured to operate in the ±10-V input range for all input channels. If
this pin is set to logic low, then all input channels operate in the ±5-V input range.
In applications where the input range remains the same for all input channels, the RANGE pin is recommended
to be hardwired to the appropriate signal. However, some applications can require an on-the-fly change in the
input range by the digital host. For such cases, the RANGE pin functions as an asynchronous input, meaning
that any change in the logic input results in an immediate change in the input range configuration of the device.
An additional 80 µs must typically be allowed in addition to the device acquisition time for the internal active
circuitry to settle to the required accuracy before initiating the next conversion.
The RANGE pin is also used to put the device in standby or shutdown mode depending on the state of the STBY
input pin, as explained in the Power-Down Modes section.
8.4.1.3
STBY (Input)
The STBY pin is a digital input pin used to put the device into one of the two power-down modes: standby and
shut down. Set the STBY pin to logic high for normal device operation. If this pin is set to logic low, the device
enters either standby mode or shutdown mode depending on the state of the RANGE input pin. Both of these
modes are low-power modes supported by the device. In shutdown mode, all internal circuitry is powered down,
but in standby mode the internal reference and regulators remain powered to enable a relatively quicker recovery
to normal operation.
The STBY pin functions as an asynchronous input, meaning that this pin can be pulled low at anytime during
device operation to put the device into one of the two power-down modes. However, if the STBY input is set high
to bring the device out of power-down mode, then wait for the specified recovery time, as specified in the Timing
Requirements: Exit Standby Mode table for proper operation. See the Power-Down Modes section for more
details on device operation in the two power-down modes.
8.4.1.4
PAR/SER/BYTE SEL (Input)
The PAR/SER/BYTE SEL pin is a digital input pin that selects between the parallel, serial, or parallel byte
interface for reading the data output from the device. If this pin is tied to logic low, then the device operates in the
parallel interface mode (see the Parallel Data Read section). If this pin is tied to logic high, then the serial or
parallel byte interface mode is selected depending on the state of the DB15/BYTE SEL pin. If the DB15/BYTE
SEL is tied low, then serial mode is selected (see the Serial Data Read section) and the parallel byte interface is
selected if this pin is tied high (see the Parallel Byte Data Read section).
```

### Page 35

```text
35
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Device Functional Modes (continued)
8.4.1.5
CONVSTA, CONVSTB (Input)
Conversion start A (CONVSTA) and conversion start B (CONVSTB) are active-high, conversion control digital
input signals. CONVSTA can be used to simultaneously sample and initiate the conversion process for the first
half count of device input channels (channels 1-4 for the ADS8588S), whereas CONVSTB can be used to
simultaneously sample and initiate the conversion process for the latter half count of device input channels
(channels 5-8 for the ADS8588S). For simultaneous sampling of all input channels, both pins can be shorted
together and a single CONVST signal can be used to control the conversion on all input channels. However, in
the oversampling mode of operation (see the Oversampling Mode of Operation section), both the CONVSTA and
CONVSTB signals must be tied together.
On the rising edge of the CONVSTA, CONVSTB signals, the internal track-and-hold circuits for each analog input
channel are placed into hold mode and the sampled input signal is converted using an internal clock. The
CONVSTA, CONVSTB signals can be pulled low when the internal conversion is over, as indicated by the BUSY
signal (see the BUSY (Output) section). At this point, the front-end circuit for all analog input channels acquires
the respective input signals and the internal ADC is not converting. The output data can be read from the device
irrespective of the status of the CONVSTA, CONVSTB pins, as there is no degradation in device performance,
as explained in the Data Read Operation section.
8.4.1.6
RESET (Input)
The RESET pin is an active-high digital input. A dedicated reset pin allows the device to be reset at any time in
an asynchronous manner. All digital circuitry in the device is reset when the RESET pin is set to logic high and
this condition remains active until the pin returns low. The device must always be reset after power-up as well as
after recovery from shut-down mode when all the supplies and references have settled to the required accuracy.
If the RESET is issued during an ongoing conversion process, then the device aborts the conversion and output
data are invalid. If the reset signal is applied during a data read operation, then the output data registers are all
reset to zero.
In order to initiate the next conversion cycle after deactivating a reset condition, allow for a minimum time delay
between the falling edge of the RESET input and the rising edge of the CONVSTA, CONVSTB inputs (see the
Timing Requirements: CONVST Control table). Any violation in this timing requirement can result in corrupting
the results from the next conversion.
8.4.1.7
RD/SCLK (Input)
RD/SCLK is a dual-function pin. Table 3 explains the usage of this pin under different operating conditions of the
device.
Table 3. RD/SCLK Pin Functionality
DEVICE OPERATING CONDITION
FUNCTIONALITY OF THE RD/SCLK INPUT
Parallel interface
PAR/SER/BYTE SEL = 0
DB15/BYTE SEL = 0
Functions as an active-low digital input pin to read the output data from the device.
In parallel or parallel byte interface mode, the output bus is enabled when both the
CS and RD inputs are tied to a logic low input (see the Data Read Operation
section).
Parallel byte interface
PAR/SER/BYTE SEL = 1
DB15/BYTE SEL = 1
Serial interface
PAR/SER/BYTE SEL = 1
DB15/BYTE SEL = 0
Functions as an external clock input for the serial data interface. In serial mode, all
synchronous accesses to the device are timed with respect to the rising edge of
the SCLK signal (see the Serial Data Read section).
8.4.1.8
CS (Input)
The CS pin indicates an active-low, chip-select signal. A rising edge on the CS signal outputs all the data lines in
tri-state mode. This function allows multiple devices to share the same output data lines. The falling edge of the
CS signal marks the beginning of the output data transfer frame in any interface mode of operation for the
device. In the parallel and parallel byte interface modes, both the CS and RD input pins must be driven low to
enable the digital output bus for reading the conversion data (DB[15:0] for parallel and DB[7:0] for parallel byte
interface). In serial mode, the falling edge of the CS signal takes the DOUTA, DOUTB serial data output lines out
of tri-state mode and outputs the MSB of the previous conversion result.
```

### Page 36

```text
36
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
8.4.1.9
OS[2:0]
The OS[2:0] pins are active-high digital input pins used to configure the oversampling ratio for the internal digital
filter on the device. OS2 is the MSB control bit and OS0 is the LSB control bit. Table 1 provides the decoding of
the OS[2:0] bits for different oversampling rates. As described in Table 1, an increase in the OSR mode improves
the typical SNR performance for both input ranges and reduces the 3-dB input bandwidth as well as the
maximum-allowed throughput per channel.
8.4.1.10
BUSY (Output)
BUSY is an active-high digital output signal. This pin goes to logic high after the rising edges of both the
CONVSTA and CONVSTB signals, indicating that the front-end, track-and-hold circuits for all input channels are
in hold mode and that the ADC conversion has started. When the BUSY signal goes high, any activity on the
CONVSTA or CONVSTB inputs has no effect on the device. The BUSY output remains high until the conversion
process for all channels is completed and the conversion data are latched into the output data registers for read
out. If the conversion data is read for the previous conversion when BUSY is high, ensure that the data read
operation is complete before the falling edge of the BUSY output.
8.4.1.11
FRSTDATA (Output)
FRSTDATA is an active-high digital output signal that indicates if the conversion data output for the first analog
input channel of the ADC (AIN_1P and AIN_1GND) is being read out in either of the interface modes. The
FRSTDATA output pin comes out of tri-state when the CS input is pulled from a high to a low logic level. Table 4
indicates the functionality of the FRSTDATA output in different interface modes of the device.
Table 4. FRSTDATA Pin Functionality
DEVICE OPERATING CONDITION
FUNCTIONALITY OF THE FRSTDATA OUTPUT
Parallel mode
PAR/SER/BYTE SEL = 0,
DB15/BYTE SEL = 0
The first falling edge of the RD signal corresponding to the output result of channel
1 sets the FRSTDATA output to a logic high level. This setting indicates that the
data output from channel 1 is being read on the parallel output bus (DB[15:0]). The
FRSTDATA output goes low at the next falling edge of the RD signal and remains
low until the conversion data output from all other channels is read.
Parallel byte mode
PAR/SER/BYTE SEL = 1,
DB15/BYTE SEL = 1
The first falling edge of the RD signal corresponding to one byte of the output of
channel 1 sets the FRSTDATA output to a logic high level. This setting indicates
that one byte of the data output from channel 1 is being read on the parallel output
bus (DB[7:0]). The FRSTDATA output remains high at the next falling edge of the
RD signal to read the second byte of the channel 1 output. This pin goes low on
the third falling edge of the RD signal and remains low until the conversion data
output from all other channels is read.
Serial mode
PAR/SER/BYTE SEL = 1,
DB15/BYTE SEL = 0
The FRSTDATA output goes to a logic high state on the falling edge of the CS
signal when the MSB of the channel 1 conversion result is output on DOUTA at
this instant. The FRSTDATA pin goes low at the 16th falling edge of the SCLK
input, indicating that all 16 bits of the channel 1 output has been read. This pin
remains low until the conversion data output from all other channels is read.
8.4.1.12
DB15/BYTE SEL
DB15/BYTE SEL is a dual-function, digital input, output pin.
When the device operates in parallel interface mode (PAR/SER/BYTE SEL = 0), this pin functions as a digital
output. In this mode, this pin outputs the MSB of the conversion data when both the CS and RD signals are
pulled low.
When the device does not operate in parallel interface mode (PAR/SER/BYTE SEL = 1), this pin functions as a
digital control input pin to select between the serial and parallel byte interface modes. The device operates in the
serial interface mode when the DB15/BYTE SEL pin is tied low and the device operates in the parallel byte
interface mode when this pin is tied to a logic high input.
```

### Page 37

```text
37
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
8.4.1.13
DB14/HBEN
DB14/HBEN is a dual-function, digital input, output pin
When the device operates in parallel interface mode (PAR/SER/BYTE SEL = 0), this pin functions as a digital
output. In this mode, this pin outputs the (MSB-1) bit or bit 14 of the conversion data when both the CS and RD
signals are pulled low.
When the device operates in parallel byte interface mode (PAR/SER/BYTE SEL = 1 and DB15/BYTE SEL = 1),
this pin functions as a digital control input pin that selects if the MSB byte or the LSB byte is output first. If the
DB14/HBEN pin is tied to logic high, then the MSB byte is output first followed by the LSB byte and vice-versa if
this pin is tied to logic low.
When the device operates in serial interface mode (PAR/SER/BYTE SEL = 1 and DB15/BYTE SEL = 0), this pin
must be tied to DGND or to a logic low input.
8.4.1.14
DB[13:9]
DB[13:9] are digital output pins. In parallel interface mode (PAR/SER/BYTE SEL = 0), these pins output bit 13 to
bit 9 of the conversion result for each analog channel when both the CS and RD signals are pulled low. When
the device is not in parallel interface mode (PAR/SER/BYTE SEL = 1), these pins must be tied to DGND or to a
logic low input.
8.4.1.15
DB8/DOUTB
DB8/DOUTB is a dual-function digital output pin.
In parallel interface mode (PAR/SER/BYTE SEL = 0), use this pin to output bit 8 of the conversion result for each
analog channel when both the CS and RD signals are pulled low.
When the device operates in parallel byte interface mode (PAR/SER/BYTE SEL = 1 and DB15/BYTE SEL = 1),
this pin remains in a tri-state mode.
In serial interface mode (PAR/SER/BYTE SEL = 1 and DB15/BYTE SEL = 0), this pin outputs the conversion
data for the second half count of device input channels (channels 5-8 for the ADS8588S).
8.4.1.16
DB7/DOUTA
DB7/DOUTA is a dual-function digital output pin.
In parallel interface mode (PAR/SER/BYTE SEL = 0), use this pin to output bit 7 of the conversion result for each
analog channel when both the CS and RD signals are pulled low.
When the device operates in parallel byte interface mode (PAR/SER/BYTE SEL = 1 and DB15/BYTE SEL = 1),
this pin outputs the MSB of the output byte of the conversion data.
In serial interface mode (PAR/SER/BYTE SEL = 1 and DB15/BYTE SEL = 0), use this pin to output conversion
data for the first half count of device input channels (channels 1-4 for the ADS8588S).
8.4.1.17
DB[6:0]
DB[6:0] are digital output pins.
In parallel interface mode (PAR/SER/BYTE SEL = 0), these pins output bit 6 to bit 0 (LSB) of the conversion
result for each analog channel when both the CS and RD signals are pulled low.
When the device operates in parallel byte interface mode (PAR/SER/BYTE SEL = 1 and DB15/BYTE SEL = 1),
these pins along with the DB7 pin output the 16-bit conversion result in MSB-first fashion in two consecutive RD
operations.
When the device operates in serial interface mode (PAR/SER/BYTE SEL = 1 and DB15/BYTE SEL = 0), these
pins must be tied to DGND or to a logic low input.
```

### Page 38

```text
38
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
8.4.2
Device Modes of Operation
The ADS8588S supports multiple modes of operation that can be programmed using the hardware pins. This
functionality allows the device to be easily configured without any complicated software programming. This
section provides details about the normal, power-down (standby and shutdown), and oversampling modes of
operation of the device.
8.4.2.1
Power-Down Modes
For applications that are sensitive to power consumption, the ADS8588S offers a built-in, power-down feature.
The device supports two power-down modes: standby mode and shutdown mode. As shown in Table 5, the
device can enter either power-down mode by pulling the STBY pin to a logic level. Additionally, the selection
between these two power-down modes is done by the state of the RANGE pin.
Table 5. Power-Down Mode Selection
POWER-DOWN MODE
STBY
RANGE
Standby
0
1
Shutdown
0
0
8.4.2.1.1
Standby Mode
The device supports a low-power standby mode in which only part of the circuit is powered down. The analog
front-end, signal-conditioning circuit for each channel remains powered down in this mode, but the internal
reference and regulator are not powered down. In standby mode, the total power consumption of the device is
typically equal to 19 mW.
In order to enter standby mode, the STBY input pin must be set to logic low and the RANGE input pin must be
set to a logic high value. The device can be asynchronously put into this mode by configuring the STBY and
RANGE inputs at anytime during device operation.
The device exits standby mode when a logic high input is applied to the STBY pin. At this time, the internal
circuitry starts powering up and takes a minimum time of 100 µs to settle before the next conversion can be
initiated. See the Timing Requirements: Exit Standby Mode table and Figure 8 for timing details.
8.4.2.1.2
Shutdown Mode
The device supports a low-power shutdown mode in which the entire internal circuitry is powered down. In
shutdown mode, the total power consumption of the device is typically equal to 1 µW.
In order to enter shutdown mode, the STBY input pin must be set to logic low and the RANGE input pin must be
set to a logic low value. The device can be asynchronously put into this mode by configuring the STBY and
RANGE inputs at anytime during device operation.
The device exits shutdown mode when a logic high input is applied to the STBY pin. At this time, the internal
circuitry starts powering up and takes a minimum time of 13 ms to settle in external reference mode before the
next conversion can be initiated. After recovery from shutdown mode, a RESET signal must be applied before
the next conversion can be initiated. See the Timing Requirements: Exit Shutdown Mode table and Figure 9 for
timing details.
8.4.2.2
Conversion Control
The ADS8588S offers easy and precise control to simultaneously sample all analog input channels or pairs of
input channels. The sampling instant can be user-controlled through the digital pins, CONVSTA and CONVSTB.
Simultaneously capturing the input signal on all analog input channels is extremely useful in certain applications
that are sensitive to additional phase delay between input channels caused by sequential sampling. This section
describes the methodology to simultaneously sample all input channels or pairs of input channels for the device.
```

### Page 39

```text
CONVSTA
CONVSTB
BUSY
DB[15:0]
FRSTDATA
AIN_1
AIN_2
AIN_7
AIN_8
1
2
3
4
and RD
CS 
39
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
8.4.2.2.1
Simultaneous Sampling on All Input Channels
The ADS8588S allows all the analog input channels to be simultaneously sampled. In order to do so, the
CONVSTA and CONVSTB signals (as shown in Figure 67) must be tied together and a single CONVST signal
must be used to control the sampling of all analog input channels of the device. Figure 67 also shows the
sequence of events described in this section.
Figure 67. Simultaneous Sampling of All Input Channels in Parallel Interface Timing Diagram
There are four events that describe the internal operation of the device when all input channels are
simultaneously sampled and the data are read back. These events are:
•
Event 1: Simultaneous sampling of all analog input channels is initiated with the rising edge of the CONVST
signal. The input signals on all channels are sampled at this same instant because both the CONVSTA and
CONVSTB inputs are tied together. The sampled signals are then converted by the ADC using a precise on-
chip oscillator clock. At the beginning of the conversion phase of the ADC, the BUSY output goes high and
remains high through a maximum-specified conversion time of tCONV (see the Timing Requirements: CONVST
Control table).
•
Event 2: At this instant, the ADC has completed the conversion for all input channels and the BUSY output
goes to logic low. The falling edge of the BUSY signal indicates end of conversion and that the internal
registers are updated with the conversion data. At this instant, the device is ready to output the correct
conversion results for all channels on the parallel output bus (DB[15:0]), serial output lines (DOUTA, DOUTB),
or parallel byte bus (DB[7:0]).
•
Event 3: This example shows the data read operation in parallel interface mode with both CS and RD tied
together. After BUSY goes low, the first falling edges of CS and RD output the conversion result of channel 1
(AIN_1) on the parallel output bus. Similarly, the conversion results for the remaining channels are output on
the parallel bus on subsequent falling edges of the CS and RD signals in a sequential manner. If all channels
are not used in the conversion process, tie the unused channels to AGND or any known voltage within the
selected input range. The ADC always converts all analog input channels and the results for unused channels
are included in the output data stream, thus all unused channels must be tied. The FRSTDATA output goes
high on the first falling edges of the CS and RD signals, indicating that the parallel bus is carrying the output
result from channel 1. On the next falling edges of the CS and RD signals, FRSTDATA goes low and stays
low if the CS and RD inputs are low.
•
Event 4: After the conversion results for all analog channels are output from the device, the data frame can
be terminated by pulling the CS and RD signals to logic high. The parallel bus and FRSTDATA output go to
tri-state until the entire sequence is repeated beginning from event 1.
Events 1 and 2 are common to all interface modes of operation (parallel, serial, or parallel byte).
```

### Page 40

```text
CONVSTB
BUSY
DB[15:0]
FRSTDATA
AIN_1
AIN_2
AIN_7
AIN_8
1b
2
3
4
CONVSTA
1a
CS and RD
40
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
8.4.2.2.2
Simultaneous Sampling Two Sets of Input Channels
The ADS8588S allows two sets of analog input channels to be simultaneously sampled. In order to do so, the
CONVSTA and CONVSTB signals must be separate control inputs (as shown in Figure 68) and the device must
not operate in any oversampling mode. Electrical grid relay protection is an application that can benefit from
being able to sample the inputs in two groups. The delay of the signal through the voltage channels is often
different from the delay on the channels measuring current. The difference in delay created by the voltage and
current signal paths can be corrected by adjusting the sampling of the two groups of inputs (voltage and current)
to the device.
The timing diagram of Figure 68 shows the sequence of events described in this section.
Figure 68. Simultaneous Sampling of All Input Channels in Parallel Interface Timing Diagram
There are four events that describe the internal operation of the device when pairs of input channels are
simultaneously sampled and the data are read back. These events are:
•
Event 1(a): A rising edge on the CONVSTA signal initiates simultaneous sampling of the first set of analog
input channels (channels 1-4 for the ADS8588S). The sampling circuits on the first set of analog input
channels enter hold mode and the input signals on these channels are sampled at the same instant. The
ADC does not begin conversion until the input signals on the second set of channels are sampled.
•
Event 1(b): A rising edge on the CONVSTB signal initiates simultaneous sampling of the second set of
analog input channels (channels 5-8 for the ADS8588S). The sampling circuits for the second set of analog
input channels enter hold mode and the input signals on these channels are sampled at the same instant.
When the rising edges of both the CONVSTA and CONVSTB signals have occurred, the ADC converts all
sampled signals using a precise, on-chip oscillator clock. At the beginning of the conversion phase of the
ADC, the BUSY output goes high and remains high through a maximum-specified conversion time of tCONV
(see the Timing Requirements: CONVST Control table).
•
Event 2: Same as event 2 in the Simultaneous Sampling on All Input Channels section.
•
Event 3: Same as event 3 in the Simultaneous Sampling on All Input Channels section.
•
Event 4: Same as event 4 in the Simultaneous Sampling on All Input Channels section.
Events 1(a), 1(b), and 2 are common to all interface modes of operation (parallel, serial, or parallel byte).
```

### Page 41

```text
41
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
8.4.2.3
Data Read Operation
The ADS8588S updates the internal data registers with the conversion data for all analog channels at the end of
every conversion phase (when BUSY goes low). As described in the Timing Requirements: Data Read Operation
table, if the output data are read after BUSY goes low, then the device outputs the conversion results for the
current sample. However, if the output data are read when BUSY is high, then the device outputs conversion
results for the previous sample. Under both conditions, the device supports three interface options depending on
the status of the PAR/SER/BYTE SEL and DB15/BYTE SEL pins, as explained in Table 6.
Table 6. Data Read Back Interface Mode Selection
SELECTED INTERFACE MODE
PAR/SER/BYTE SEL
DB15/BYTE SEL
Parallel interface
0
0
Parallel byte interface
1
1
Serial interface
1
0
8.4.2.3.1
Parallel Data Read
The ADS8588S supports a parallel interface mode for reading the device output data using the control inputs (CS
and RD) the parallel output bus (DB[15:0]), and the BUSY indicator. This interface mode is selected by applying
a logic low input on the PAR/SER/BYTE SEL input pin. Depending on the application requirements, the CS and
RD control inputs can be tied together or used as separate control inputs in the parallel interface mode.
For applications that use only one device in the system and does not share the parallel output bus with any other
devices, the CS and RD input signals can be tied together. Alternatively, the CS signal can be permanently tied
low and the RD signal can be used to clock the data out of the device. The timing diagram for this mode of
operation is described in the Timing Requirements: Parallel Data Read Operation, CS and RD Tied Together
table. In this mode the parallel output bus, DB[15:0], is activated (comes out of tri-state) on the falling edge of the
CS/RD signal. At the first falling edge of the CS/RD signal, the output data of channel 1 becomes available on
the parallel bus to be read by the digital host. At this instant the FRSTDATA output also goes high, indicating
channel 1 data are ready to be read back. The output data for the remaining channels are clocked out on the
parallel bus on subsequent falling edges of the CS and RD signal in a sequential manner.
For applications that use multiple devices in the system, the CS and RD input signals must be driven separately.
The timing diagram for this mode of operation is described in the Timing Requirements: Parallel Data Read
Operation, CS and RD Separate table. A falling edge of the CS input can be used to activate the parallel bus for
a particular device in the system. The RD signal clocks the conversion data out of the device. At the first falling
edge of the RD signal, the output data of channel 1 become available on the parallel bus to be read by the digital
host. At this instant the FRSTDATA output also goes, high indicating channel 1 data are ready to be read back.
On subsequent falling edges of the RD signal, the output data for the remaining channels are clocked out on the
parallel bus in a sequential manner. At the second falling edge of the RD signal, the FRSTDATA output goes low
and remains low until going to tri-state at the next rising edge of the CS signal.
8.4.2.3.2
Parallel Byte Data Read
The ADS8588S supports a parallel byte interface mode for reading the device output data using the control
inputs (CS and RD) the parallel output bus (DB[15:0]), and the BUSY indicator. This interface mode is selected
by applying a logic high input on the PAR/SER/BYTE SEL input pin and a logic high input on the DB15/BYTE
SEL input pin. The parallel byte interface mode is very similar to the parallel interface mode, except that the
output data for each channel is read in two data transfers of 8-bit byte sizes.
The order of most significant byte (MSB byte) and least significant byte (LSB byte) is decided by the logic input
state of the DB14/HBEN pin. In parallel byte mode, the DB14/HBEN pin functions as a control input. When
DB14/HBEN pin is tied high, the MSB byte of the conversion results is output first followed by the LSB byte. This
order is reversed when DB14/HBEN is tied to logic low.
```

### Page 42

```text
42
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
The Timing Requirements: Byte Mode Data Read Operation table describes the data read back operation during
parallel byte mode when the DB14/HBEN pin is tied high. A falling edge of the CS input is used to activate the
parallel bus, DB[7:0] for the device. The RD signal is then used to clock the conversion data out of the device. In
this mode, two RD pulses are required to read the full data output for each analog channel. At the first falling
edge of the RD signal, the first byte of the channel 1 conversion result becomes available on DB[7:0]. This byte
is followed by the second byte of conversion data on the next falling edge of the RD signal. On subsequent
falling edges of the RD signal, the output data for the remaining channels are clocked out in chunks of 8-bit bytes
on DB[7:0] in a sequential manner. Thus, a total of 16 RD pulses are required to read the output from all input
channels of the ADS8588S.
In this mode, the FRSTDATA output goes high at the first falling of the RD signal. FRSTDATA remains high for
two RD pulses until both bytes of the channel 1 conversion result are output. At the third falling edge of the RD
signal, the FRSTDATA output goes low and remains low throughout the data read operation until going to tri-
state at the next rising edge of the CS signal.
8.4.2.3.3
Serial Data Read
The ADS8588S also supports a serial interface mode for reading the device output data. This interface mode is
selected by applying a logic high input on the PAR/SER/BYTE SEL input pin and a logic low input on the
DB15/BYTE SEL input pin. This interface mode uses a CS control input, a communication clock input (SCLK),
BUSY and FRSTDATA output indicators, and serial data output lines DOUTA and DOUTB.
Figure 5 illustrates the timing diagram for data read in serial mode for one channel of the ADC, framed by the CS
signal. When the CS input is high, the serial data output and FRSTDATA output lines are in tri-state and the
SCLK input is ignored. On the falling edge of the CS signal, the output lines become active and the MSB of the
conversion result comes out on DOUTA, DOUTB. The MSB can be read by the host processor on the next falling
edge of the SCLK signal. The remaining 15 bits of the conversion result are output on the subsequent rising
edges of the SCLK signal and can be read by the host processor on the corresponding falling edges. Thus, a
total of 16 SCLK cycles are required to clock out 16 bits of conversion result for each channel and the same
process can be repeated for the remaining channels in an ascending order. The CS input can be left at a logic
low level for the entire data retrieval process for all analog channels or used to frame the retrieval of the 16-bit
output data for each analog channel.
The ADS8588S can output the conversion results on one or both of the serial data output lines, DOUTA and
DOUTB. The conversion results from the first set of channels (channels 1-4 for the ADS8588S) appear first on
DOUTA, followed by the second set of channels (channels 5-8 for the ADS8588S) if only DOUTA is used for
reading data. This order is reversed for DOUTB, in which the second set of channels appear first followed by the
first set of channels. The use of both data output lines reduces the time needed for data retrieval and a higher
throughput can therefore be achieved in this mode.
The FRSTDATA output is in tri-state when the CS signal is high. As illustrated in Figure 5, FRSTDATA goes high
on the first falling edge of the CS signal when the MSB of channel 1 is output on DOUTA. The FRSTDATA
output remains high for the next 16 SCLK cycles until all data bits of channel 1 are read from the device. The
FRSTDATA output returns to a logic low level at the 16th falling edge of the SCLK signal. If data are also read on
DOUTB in the serial mode, then FRSTDATA remains high when the first channel of the second set of channels
is read from the device. The high state of FRSTDATA corresponds to channel 5 for the ADS8588S.
```

### Page 43

```text
FRSTDATA
SCLK
Channel 1
DOUTA
Channel 2
Channel 3
Channel 4
Channel 5
DOUTB
Channel 6
Channel 7
Channel 8
CS
FRSTDATA
SCLK
Channel 1
DOUTA
Channel 2
Channel 3
Channel 4
Channel 5
Channel 6
Channel 7
Channel 8
Channel 5
DOUTB
Channel 6
Channel 7
Channel 8
Channel 1
Channel 2
Channel 3
Channel 4
CS
43
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Based on the previous description of the different pins in serial interface mode, conversion data can be read out
of the device in several different ways. Some example recommendations are provided as follows:
•
The conversion data can be read out of the device using only one of the two serial output lines, DOUTA or
DOUTB. In this case, using DOUTA for output data read back is recommended because channel 1 data
appear first on DOUTA followed by the data for other channels in ascending order. To read the data for all
channels, provide a total of 16 × 8 = 128 SCLK cycles for the ADS8588S. This entire data frame can be
created within a single CS pulse or each group of 16 SCLK cycles can be individually framed by the CS
signal. The primary disadvantage of using just one data line for reading conversion data is that the throughput
is reduced if a data read operation is performed after conversion. Figure 69 shows this operation.
•
Alternatively, only DOUTB can be used for reading the conversion data from all channels. In this case,
everything else remains the same and the output bit stream contains data for all channels in the following
order: channels 5, 6, 7, 8, 1, 2, 3, and 4 for the ADS8588S. Figure 69 shows this operation.
Figure 69. Data Read Back in the Serial Interface Using Either DOUTA or DOUTB Timing Diagram
•
In order to minimize the time for the data read operation in serial mode, both DOUTA and DOUTB can be
used to read data out of the device. In this case, the conversion results from the first set of channels
(channels 1-4 for the ADS8588S) appear on DOUTA and the conversion results from the second set of
channels (channels 5-8 for the ADS8588S) appear first on DOUTB. To read the data for all channels, provide
a total of 16 × 4 = 64 SCLK cycles for the ADS8588S. This entire data frame can be created within a single
CS pulse or each group of 16 SCLK cycles can be individually framed by the CS signal. Figure 70 shows an
example timing diagram.
Figure 70. Data Read Back in the Serial Interface Using Both DOUTA and DOUTB Timing Diagram
```

### Page 44

```text
CONVSTA,
CONVSTB
BUSY
DB[15:0]
AIN_1
AIN_2
AIN_7
AIN_8
OS = 
0
OS = 
2
OS = 
4
3.8 µs
8.6 µs
18 µs
tCONV
CS, RD
44
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
8.4.2.3.4
Data Read During Conversion
The ADS8588S supports data read operation when the BUSY output is high and the internal ADC is converting.
The ADC outputs conversion results for previous samples if data read back is performed during an ongoing
conversion. Any of the three interface modes (parallel, parallel byte, or serial) in any combination of oversampling
modes can be used to read the device output during an ongoing conversion. The data read back during
conversion mode allows faster throughput to be achieved from the device. There is no degradation in
performance if the data is read from the device during the conversion process, using any of the three interface
modes.
The Timing Requirements: Data Read Operation table describes the timing diagram for data read back during
conversion. The timing specification tDZ_CSBSY (the delay between the rising edge of the CS signal and the falling
edge of the BUSY signal) must be met because the output data registers are updated with the current conversion
results just before the falling edge of the BUSY signal and any read operation during this time can corrupt the
register update.
8.4.2.4
Oversampling Mode of Operation
The ADS8588S supports the oversampling mode of operation using an on-chip averaging digital filter, as
explained in the Digital Filter and Noise section. The device can be configured in oversampling mode by the
OS[2:0] pins (see the OS[2:0] section). Figure 71 shows a typical timing diagram for the oversampling mode of
operation. The input on the OS pins is latched on the falling edge of the BUSY signal to configure the
oversampling rate for the next conversion.
Figure 71. OSR Mode Operation Timing Diagram
In the oversampling mode of operation, both the CONVST A and CONVST B signals must be tied together or
driven together. As shown in Figure 71, the BUSY signal duration varies with the OSR setting because the
conversion time increases with increases in OSR, The high time for the BUSY signal increases with the OSR
setting, as listed in the Timing Requirements: CONVST Control table.
For any particular OSR setting, the maximum achievable throughput per channel is specified in Table 1. If the
application is running at a lower throughput, then a higher OSR setting can be selected for further noise
reduction and SNR improvement. To maximize the throughput per channel, perform a data read when BUSY is
high and a conversion is ongoing in OSR mode. This process enables data read for the previous conversion (see
the Data Read During Conversion section). At the falling edge of the BUSY signal, the internal data registers are
updated with the new conversion data; thus the read operation must complete and CS must be pulled high for at
least tSU_CSBSY before BUSY goes low (see the Timing Requirements: Data Read Operation table).
```

### Page 45

```text
Output Codes
Number of Hits
0
250
500
750
1000
1250
1500
1750
2000
-3
-2
-1
0
1
2
3
D066
Output Codes
Number of Hits
0
250
500
750
1000
1250
1500
1750
2000
-3
-2
-1
0
1
2
3
D067
Output Codes
Number of Hits
0
200
400
600
800
1000
1200
-3
-2
-1
0
1
2
3
D064
Output Codes
Number of Hits
0
250
500
750
1000
1250
1500
1750
-3
-2
-1
0
1
2
3
D065
Output Codes
Number of Hits
0
200
400
600
800
1000
1200
-4
-3
-2
-1
0
1
2
D062
Output Codes
Number of Hits
0
200
400
600
800
1000
1200
1400
-3
-2
-1
0
1
2
3
D063
45
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Oversampling the input signal reduces noise during the conversion process, thus reducing the histogram code
spread for a dc input signal to the ADC. Figure 72 to Figure 77 show the effect of oversampling on the output
code spread in a dc histogram plot.
Mean = –0.52, sigma = 0.47
Figure 72. DC Histogram for OSR2
Mean = –0.33, sigma = 0.41
Figure 73. DC Histogram for OSR4
Mean = –0.49, sigma = 0.36
Figure 74. DC Histogram for OSR8
Mean = –0.16, sigma = 0.33
Figure 75. DC Histogram for OSR16
Mean = –0.11, sigma = 0.32
Figure 76. DC Histogram for OSR32
Mean = –0.03, sigma = 0.31
Figure 77. DC Histogram for OSR64
```

### Page 46

```text
Frequency (Hz)
Magnitude Response (dB)
-250
-200
-150
-100
-50
0
50
1
10
100
1k
10k
100k
1M
10M
D072
Frequency (Hz)
Magnitude Response (dB)
-250
-200
-150
-100
-50
0
50
1
10
100
1k
10k
100k
1M
10M
D073
Frequency (Hz)
Magnitude Response (dB)
-250
-200
-150
-100
-50
0
50
1
10
100
1k
10k
100k
1M
10M
D070
Frequency (Hz)
Magnitude Response (dB)
-250
-200
-150
-100
-50
0
50
1
10
100
1k
10k
100k
1M
10M
D071
Frequency (Hz)
Magnitude Response (dB)
-250
-200
-150
-100
-50
0
50
1
10
100
1k
10k
100k
1M
10M
D068
Frequency (Hz)
Magnitude Response (dB)
-250
-200
-150
-100
-50
0
50
1
10
100
1k
10k
100k
1M
10M
D069
46
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
In OSR modes, the device adds a digital filter at the output of the ADC. The digital filter affects the frequency
response of the entire data acquisition system including the internal low-pass analog filter and the oversampling
digital filter. Figure 78 to Figure 83 show the frequency response curves for different OSR settings in the ±10-V
range.
AVDD = 5 V, DVDD = 5 V, TA = 25°C, input range = ±10 V
Figure 78. Digital Filter Response for OSR = 2
AVDD = 5 V, DVDD = 5 V, TA = 25°C, input range = ±10 V
Figure 79. Digital Filter Response for OSR = 4
AVDD = 5 V, DVDD = 5 V, TA = 25°C, input range = ±10 V
Figure 80. Digital Filter Response for OSR = 8
AVDD = 5 V, DVDD = 5 V, TA = 25°C, input range = ±10 V
Figure 81. Digital Filter Response for OSR = 16
AVDD = 5 V, DVDD = 5 V, TA = 25°C, input range = ±10 V
Figure 82. Digital Filter Response for OSR = 32
AVDD = 5 V, DVDD = 5 V, TA = 25°C, input range = ±10 V
Figure 83. Digital Filter Response for OSR = 64
```

### Page 47

```text
1 MΩ
1 MΩ
AIN_1P
AIN_1GND
AVDD = 5 V(1)
16-Bit 
SAR
ADC
C1
R1P
R1M
AGND
PGA
Typical 50-Hz, 60-Hz 
Sine-Wave from PT, CT
Balanced RC Filter 
on Each Input
¨
CT Input
¨= Measured Phase Difference 
Between Signals 
1 MΩ
1 MΩ
AIN_8P
AIN_8GND
16-Bit 
SAR
ADC
C8
R8P
R8M
PGA
PT Input 
±10-V Amplitude
f = 50 Hz, 60 Hz
2.5-V 
VREF
REFCAPB
REFSEL
REFCAPA
REFIN/REFOUT
10 µF
DVDD
REFGND
10 µF
REFGND
0.1µF
DVDD = 3.3 V
0.1µF
AVDD
DVDD
1µF
REGCAP1, REGCAP2(2)
Copyright © 2017, Texas Instruments Incorporated
3rd-Order
LPF
3rd-Order
LPF
47
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
9
Application and Implementation
NOTE
Information in the following applications sections is not part of the TI component
specification, and TI does not warrant its accuracy or completeness. TI’s customers are
responsible for determining suitability of components for their purposes. Customers should
validate and test their design implementation to confirm system functionality.
9.1
Application Information
The ADS8588S enables high-precision measurement of up to eight analog signals simultaneously. The device is
a fully-integrated data acquisition system based on a 16-bit data acquisition (DAQ) system based on a 16-bit
successive approximation (SAR) analog-to-digital converter (ADC). The device includes an integrated analog
front-end for each input channel and an integrated voltage reference with a precision reference buffer. As such,
this device does not require any additional active circuits for driving the reference analog input pins of the ADC.
9.2
Typical Application
9.2.1
8-Channel, Data Acquisition System (DAQ) for Power Automation
(1)
Decoupling the AVDD capacitor applies to each AVDD pin.
(2)
REGCAP1 and REGCAP2: each pin requires separate decoupling capacitors.
Figure 84. 8-Channel DAQ for Power Automation Using the ADS8588S
```

### Page 48

```text
Signal from PT, CT
50 Hz, 60 Hz
Low-Pass Filter with 
Matched Source 
Resistance
1 MΩ
1 MΩ
AIN_nP
AIN_nGND
16-Bit 
SAR
ADC
PGA
3rd-Order
LPF
ESD
ESD
4.3 kŸ
4.3 kŸ
5.6 nF
COG
0 V
10 V
-10 V
Copyright © 2017, Texas Instruments Incorporated
48
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Typical Application (continued)
This application example involves the measurement of electrical variables in a power system. The accurate
measurement of electrical variables in a power grid is extremely critical because this measurement helps to
determine the operating status and running quality of the grid. Such accurate measurements also help to
diagnose potential problems with the power network so that these problems can be resolved quickly without
having any significant service impact. The key electrical parameters include amplitude, frequency, and phase
measurement of the voltage and current on the power lines. These parameters are important to enable metrology
in the power automation system to perform harmonic analysis, power factor calculation, power quality
assessment, and so forth.
9.2.1.1
Design Requirements
To begin the design process, a few parameters must be decided upon. The designer must know the following:
•
Output range of the potential transformers (elements labeled PT in Figure 84)
•
Output range of the current transformers (elements labeled CT in Figure 84)
•
Input impedance required from the analog front-end for each channel
•
Fundamental frequency of the power system
•
Number of harmonics that must be acquired
•
Type of signal conditioning required from the analog front end for each channel
9.2.1.2
Detailed Design Procedure
For the ADS8588S, each channel incorporates an analog front end composed of a programmable gain amplifier
(PGA), analog low-pass filter, and ADC input driver. The analog input for each channel presents a constant
resistive impedance of 1 MΩindependent of the ADC sampling frequency and range setting. The high input
impedance of the analog front end circuit allows direct connection to potential transformers (PT) and current
transformers (CT). The ADC inputs can support up to ±10-V or ± 5-V bipolar inputs and the integrated signal
conditioning eliminates the need for external amplifiers or ADC driver circuits.
The PT and CT used in the system, as illustrated in Figure 84, have a ±10-V output range. Although the PT and
CT provide isolation from the power system, a series resistor must be placed on the analog input channels. The
series resistor helps limit the input current to ±10 mA if the input voltages exceed ±15 V. For applications that
require protection against overvoltage or fast transient events beyond the specified absolute maximum ratings of
the device, an external protection clamp circuit using transient voltage suppressors (TVS) and ESD diodes is
recommended.
A low-pass filter is used on each analog input channel to eliminate high-frequency noise pickup and minimize
aliasing. Figure 85 shows an example of the recommended configuration for an input RC filter. A balanced RC
filter configuration matches the external source resistance on the positive path (AIN_nP) with an equal resistance
on the negative path (AIN_nGND). Matching the source impedance in the positive and negative path allows for
better common-mode noise rejection and helps in maintaining the DC accuracy of the system by canceling any
additional offset error contributed by the external series resistance.
Figure 85. Input RC Low-Pass Filter
```

### Page 49

> Verified LaTeX equations (see [equations.md](./equations.md)):
> - Eq. 1: $f_{\text{MIN}} = (20 + 1) \times 60\text{ Hz} = 1260\text{ Hz}$
> - Eq. 2: $f_{-3\text{dB}} = \frac{1}{2\pi \times (4.3\text{ k}\Omega + 4.3\text{ k}\Omega) \times 5.6\text{ nF}} = 3.3\text{ kHz}$

```text
AVDD = 5 V
 10 µF
VIN
GND
TRIM/NR
 REF5025
 100 

 1 µF
VREF
 0.220 
 10 µF
 10 µF
 
 RFILT
 CFILT
 
REFIN/REFOUT
REFCAPA
REFCAPB
REFGND
AGND
REFSEL
Copyright © 2017, Texas Instruments Incorporated


 


 
kHz
3
.
3
nF
6
.
5
k
3
.
4
k
3
.
4
2
1
C
2
R
1
R
2
1
f
f
dB
3
 
u
:

:
u
S
 
u

u
S
 



 
Hz
1260
Hz
60
1
20
fMIN
 
u

 
49
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Typical Application (continued)
The primary goal of the data acquisition system illustrated in Figure 84 is to measure up to 20 harmonics in a 60-
Hz power network. Thus, the analog front-end must have sufficient bandwidth to detect signals up to 1260 Hz, as
shown in Equation 1.
(1)
Based on the bandwidth calculated in Equation 1, the ADS8588S is set to simultaneously sample all eight
channels at 20 kSPS, which is sufficient throughput to clearly resolve the highest harmonic component of the
input signal. The pass band of the low-pass filter configuration shown in Figure 85 is determined by the –3-dB
frequency, calculated according to Equation 2.
(2)
The value of CF is selected as 5.6 nF, a standard capacitance value available in 0603-size surface-mount
components. In combination with the resistor RF, this low-pass filter provides sufficient bandwidth to
accommodate the required 20 harmonics for the input signal of 60 Hz.
The ADS8588S can operate with either the internal voltage reference or an external reference. The Internal
Reference section describes the electrical connections and recommended bypass capacitors when using the
internal reference. Alternatively for applications that require a higher precision voltage reference, Figure 86
shows an example of an external reference circuit. The REF5025 provides a very low drift, and very accurate
external 2.5-V reference. The resistor RFILT and capacitor CFILT form a low-pass filter to reduce the broadband
noise and minimize the resulting effect of the reference noise on the system performance.
Figure 86. External Reference Circuit for the ADS8588S
```

### Page 50

```text
50
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Typical Application (continued)
9.2.1.3
Application Curve
Figure 87 shows the frequency spectrum of the data acquired by the ADS8588S for a sinusoidal, ±10-V input at
60 Hz.
The ac performance parameters measured by this design are:
•
SNR = 92.75 dB; SINAD = 92.6 dB
•
THD = –107 dB; SFDR = 110.7 dB
Figure 87. Frequency Spectrum for a Sinusoidal ±10-V Signal at 50 Hz
```

### Page 51

```text
Input Frequency (kHz)
Power Supply Rejection Ratio (dB)
-150
-140
-130
-120
-110
-100
-90
-80
-70
1
10
100
D044
± 5 V
± 10 V
51
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
10
Power Supply Recommendations
The ADS8588S uses two separate power supplies: AVDD and DVDD. The AVDD supply provides power to the
ADC and internal circuits, and DVDD is used for the digital interface. AVDD and DVDD can be set independently
to voltages within the permissible range.
The AVDD supply can be set in the range of 4.75 V to 5.25 V. A low-noise, linear regulator is recommended to
generate the analog supply voltage. The device has four AVDD pins. Each AVDD pin must be decoupled with
respect to AGND using a 1-µF capacitor. Place the 1-µF capacitor as close to the supply pins as possible.
The DVDD supply is used to drive the digital I/O buffers and can be set in the range of 2.3 V to a maximum value
equal to the AVDD voltage. This range allows the device to interface with most state-of-the-art processors and
controllers. Place a 1-µF (minimum 100-nF) decoupling capacitor in close proximity to the DVDD supply to
provide the high-frequency digital switching current.
There are no specific requirements with regard to the power-supply sequencing of the device. However, issue a
reset after the supplies are powered and are stable to ensure the device is properly configured.
The typical PSRR curve with the decoupling capacitors is as shown in Figure 88.
Figure 88. PSRR Across Frequency (With Decapacitor)
```

### Page 52

```text
52
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
11
Layout
11.1
Layout Guidelines
Figure 89 and Figure 90 illustrate a PCB layout example for the ADS8588S.
•
Partition the PCB into analog and digital sections. Care must be taken to ensure that the analog signals are
kept away from the digital lines. This layout helps keep the analog input and reference input signals away
from the digital noise. In this layout example, the analog input and reference signals are routed on the left
side of the board and the digital connections are routed on the right side of the board.
•
Using a single common ground plane is strongly recommended. For designs requiring a split analog and
digital ground planes, the analog and digital ground planes must be at the same potential joined together in
close proximity to the device.
•
Power sources to the ADS8588S must be clean and well-bypassed. As a result of dynamic currents during
conversion, each AVDD must have a decoupling capacitor to keep the supply voltage stable. Use wide traces
or a dedicated analog supply plane to minimize trace inductance and reduce glitches. Using a 1-μF, X7R-
grade, 0603-size ceramic capacitor is recommended in close proximity to each analog (AVDD) supply pins.
Bypass capacitors for AVDD pins 1 and 48 are located on the top layer; see Figure 89. AVDD supply pins 37
and 38 are connected to bypass capacitors in the bottom layer using an isolated via (1); see Figure 90. A
separate via (2) is used to connect the bypass capacitor to the AVDD plane.
•
For decoupling the digital (DVDD) supply pin, a 1-μF, X7R-grade, 0603-size ceramic capacitor is
recommended. The DVDD bypass capacitor is located in the bottom layer; see Figure 90.
•
REFCAPA and REFCAPB must be shorted together and decoupled to REFGND using a 10-μF, X7R-grade,
0603-size ceramic capacitor placed in close proximity to the pins of the device. This capacitor is placed on
the top layer and directly connected to the pins of the device. Avoid placing vias between the REFCAPA,
REFCAPB pins and the decoupling capacitor.
•
The REFIN/REFOUT pin also must be decoupled to REFGND with a 10-μF, X7R-grade, 0603-size ceramic
capacitor if the internal reference of the device is used. The capacitor must be placed on the top layer in
close to the device pin. Avoid placing vias between the REFIN/REFOUT pin and the decoupling capacitor.
•
The REGCAP1 and REGCAP2 pins must be decoupled to GND using a separate 1-μF, X7R-grade, 0603-size
ceramic capacitor on each pin.
•
All ground pins (AGND) must be connected to the ground plane using short, low-impedance paths and
independent vias to the ground plane. Connect REFGND to the common GND plane.
•
For the optional channel input low-pass filters, ceramic surface-mount capacitors, COG (NPO) ceramic
capacitors provide the best capacitance precision. The type of dielectric used in COG (NPO) ceramic
capacitors provides the most stable electrical properties over voltage, frequency, and temperature changes.
11.2
Layout Example
Figure 89 and Figure 90 illustrate a recommended layout for the ADS8588S along with proper decoupling and
reference capacitor placement and connections.
```

### Page 53

```text
AVDD Plane
DVDD Plane
Isolated 
Via (1)
AVDD
GND
GND
GND
DVDD
GND
Isolated 
Via 
AVDD
AVDD
GND
GND
10 PF
10 PF
1 PF
1 PF
1 PF
1 PF
DVDD
Isolated 
Via (1)
DVDD
DVDD Plane
REFCAP
REFCAP
REFGND
REFGND
AVDD Plane
REFI/O
AVDD
Isolated 
Via (1)
AVDD
AGND
AGND
AGND
AGND
REGCAP2
REGCAP1
AGND
REFSEL
AVDD
AVDD
Digital 
Inputs and 
Outputs
GND
AIN_1P
AIN_1GND
AIN_2P
AIN_2GND
AIN_3P
AIN_3GND
AIN_4P
AIN_4GND
AIN_5P
AIN_5GND
AIN_6P
AIN_6GND
AIN_7P
AIN_7GND
AIN_8P
AIN_8GND
AVDD (2)
DVDD (2)
GND
GND
GND
GND
GND
AVDD
GND
53
www.ti.com
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
Layout Example (continued)
Figure 89. Top Layer Layout
Figure 90. Bottom Layer Layout
```

### Page 54

```text
54
SBAS642A –DECEMBER 2016–REVISED APRIL 2017
www.ti.com
Submit Documentation Feedback
Copyright © 2016–2017, Texas Instruments Incorporated
12
Device and Documentation Support
12.1
Documentation Support
12.1.1
Related Documentation
For related documentation see the following:
•
OPAx320 Precision, 20MHz, 0.9pA, Low-Noise, RRIO, CMOS Operational Amplifier with Shutdown
•
AN-2029 Handling & Process Recommendations Application Report
•
REF50xx Low-Noise, Very Low Drift, Precision Voltage Reference
12.2
Receiving Notification of Documentation Updates
To receive notification of documentation updates, navigate to the device product folder on ti.com. In the upper
right corner, click on Alert me to register and receive a weekly digest of any product information that has
changed. For change details, review the revision history included in any revised document.
12.3
Community Resources
The following links connect to TI community resources. Linked contents are provided "AS IS" by the respective
contributors. They do not constitute TI specifications and do not necessarily reflect TI's views; see TI's Terms of
Use.
TI E2E™Online Community TI's Engineer-to-Engineer (E2E) Community. Created to foster collaboration
among engineers. At e2e.ti.com, you can ask questions, share knowledge, explore ideas and help
solve problems with fellow engineers.
Design Support TI's Design Support Quickly find helpful E2E forums along with design support tools and
contact information for technical support.
12.4
Trademarks
E2E is a trademark of Texas Instruments.
All other trademarks are the property of their respective owners.
12.5
Electrostatic Discharge Caution
This integrated circuit can be damaged by ESD. Texas Instruments recommends that all integrated circuits be handled with
appropriate precautions. Failure to observe proper handling and installation procedures can cause damage.
ESD damage can range from subtle performance degradation to complete device failure. Precision integrated circuits may be more
susceptible to damage because very small parametric changes could cause the device not to meet its published specifications.
12.6
Glossary
SLYZ022 — TI Glossary.
This glossary lists and explains terms, acronyms, and definitions.
13
Mechanical, Packaging, and Orderable Information
The following pages include mechanical, packaging, and orderable information. This information is the most
current data available for the designated devices. This data is subject to change without notice and revision of
this document. For browser-based versions of this data sheet, refer to the left-hand navigation.
```

### Page 55

> Structured table sidecar: [tables/table_11_addendum.md](./tables/table_11_addendum.md)

```text
PACKAGE OPTION ADDENDUM
www.ti.com
18-Aug-2026
PACKAGING INFORMATION
Orderable part number
Status
(1)
Material type
(2)
Package | Pins
Package qty | Carrier
RoHS
(3)
Lead finish/
Ball material
(4)
MSL rating/
Peak reflow
(5)
Op temp (°C)
Part marking
(6)
ADS8588SIPM
Active
Production
LQFP (PM) | 64
160 | JEDEC
TRAY (10+1)
Yes
NIPDAU
Level-3-260C-168 HR
-40 to 125
ADS8588SIPM.A
Active
Production
LQFP (PM) | 64
160 | JEDEC
TRAY (10+1)
Yes
NIPDAU
Level-3-260C-168 HR
-40 to 125
ADS8588SIPMR
Active
Production
LQFP (PM) | 64
1000 | LARGE T&R
Yes
NIPDAU
Level-3-260C-168 HR
-40 to 125
ADS8588SIPMR.A
Active
Production
LQFP (PM) | 64
1000 | LARGE T&R
Yes
NIPDAU
Level-3-260C-168 HR
-40 to 125
 
(1) Status:  For more details on status, see our product life cycle.
 
(2) Material type:  When designated, preproduction parts are prototypes/experimental devices, and are not yet approved or released for full production. Testing and final process, including without limitation quality assurance,
reliability performance testing, and/or process qualification, may not yet be complete, and this item is subject to further changes or possible discontinuation. If available for ordering, purchases will be subject to an additional
waiver at checkout, and are intended for early internal evaluation purposes only. These items are sold without warranties of any kind.
 
(3) RoHS values:  Yes, No, RoHS Exempt. See the TI RoHS Statement for additional information and value definition.
 
(4) Lead finish/Ball material:  Parts may have multiple material finish options. Finish options are separated by a vertical ruled line. Lead finish/Ball material values may wrap to two lines if the finish value exceeds the maximum
column width.
 
(5) MSL rating/Peak reflow:  The moisture sensitivity level ratings and peak solder (reflow) temperatures. In the event that a part has multiple moisture sensitivity ratings, only the lowest level per JEDEC standards is shown.
Refer to the shipping label for the actual reflow temperature that will be used to mount the part to the printed circuit board.
 
(6) Part marking:  There may be an additional marking, which relates to the logo, the lot trace code information, or the environmental category of the part.
 
Multiple part markings will be inside parentheses. Only one part marking contained in parentheses and separated by a "~" will appear on a part. If a line is indented then it is a continuation of the previous line and the two
combined represent the entire part marking for that device.
 
Important Information and Disclaimer:The information provided on this page represents TI's knowledge and belief as of the date that it is provided. TI bases its knowledge and belief on information provided by third parties, and
makes no representation or warranty as to the accuracy of such information. Efforts are underway to better integrate information from third parties. TI has taken and continues to take reasonable steps to provide representative
and accurate information but may not have conducted destructive testing or chemical analysis on incoming materials and chemicals. TI and TI suppliers consider certain information to be proprietary, and thus CAS numbers
and other limited information may not be available for release.
 
In no event shall TI's liability arising out of such information exceed the total purchase price of the TI part(s) at issue in this document sold by TI to Customer on an annual basis.
 
Addendum-Page 1
```

### Page 56

> Structured table sidecar: [tables/table_12_tape_reel.md](./tables/table_12_tape_reel.md)

```text
PACKAGE MATERIALS INFORMATION
 
 
www.ti.com
25-Nov-2026
TAPE AND REEL INFORMATION
Reel Width (W1)
REEL DIMENSIONS
A0
B0
K0
W
Dimension designed to accommodate the component length
Dimension designed to accommodate the component thickness
Overall width of the carrier tape
Pitch between successive cavity centers
Dimension designed to accommodate the component width
TAPE DIMENSIONS
K0
 P1
B0 W
A0
Cavity
QUADRANT ASSIGNMENTS FOR PIN 1 ORIENTATION IN TAPE
Pocket Quadrants
Sprocket Holes
Q1
Q1
Q2
Q2
Q3
Q3
Q4
Q4
User Direction of Feed
P1
Reel
Diameter
 
*All dimensions are nominal
Device
Package
Type
Package
Drawing
Pins
SPQ
Reel
Diameter
(mm)
Reel
Width
W1 (mm)
A0
(mm)
B0
(mm)
K0
(mm)
P1
(mm)
W
(mm)
Pin1
Quadrant
ADS8588SIPMR
LQFP
PM
64
1000
330.0
24.4
12.5
12.5
2.2
16.0
24.0
Q2
Pack Materials-Page 1
```

### Page 57

```text
PACKAGE MATERIALS INFORMATION
 
 
www.ti.com
25-Nov-2026
TAPE AND REEL BOX DIMENSIONS
Width (mm)
W
L
H
 
*All dimensions are nominal
Device
Package Type
Package Drawing
Pins
SPQ
Length (mm)
Width (mm)
Height (mm)
ADS8588SIPMR
LQFP
PM
64
1000
336.6
336.6
41.3
Pack Materials-Page 2
```

### Page 58

> Structured table sidecar: [tables/table_13_tray.md](./tables/table_13_tray.md)

```text
PACKAGE MATERIALS INFORMATION
 
 
www.ti.com
25-Nov-2026
TRAY
 
 
L - Outer tray length without tabs
KO - 
Outer 
tray 
height
W - 
Outer 
tray 
width
P1 - Tray unit pocket pitch
CW - Measurement for tray edge (Y direction) to corner pocket center
CL - Measurement for tray edge (X direction) to corner pocket center
Text
 
 
Chamfer on Tray corner indicates Pin 1 orientation of packed units.
 
 
*All dimensions are nominal
Device
Package
Name
Package
Type
Pins
SPQ
Unit array
matrix
Max
temperature
(°C)
L (mm)
W
(mm)
K0
(µm)
P1
(mm)
CL
(mm)
CW
(mm)
ADS8588SIPM
PM
LQFP
64
160
8 X 20
150
315
135.9
7620
15.2
13.1
13
ADS8588SIPM.A
PM
LQFP
64
160
8 X 20
150
315
135.9
7620
15.2
13.1
13
Pack Materials-Page 3
```

### Page 59

```text
www.ti.com
PACKAGE OUTLINE
C
64X 0.27
0.17
60X 0.5
PIN 1 ID
0.05 MIN
4X 7.5
0.08
 TYP
12.2
11.8
(0.13) TYP
1.6 MAX
B
NOTE 3
10.2
9.8
A
NOTE 3
10.2
9.8
0.75
0.45
0.25
GAGE PLANE
-7
0
(1.4)
PLASTIC QUAD FLATPACK
LQFP - 1.6 mm max height
PM0064A
PLASTIC QUAD FLATPACK
4215162/A   03/2017
NOTES: 
 
1. All linear dimensions are in millimeters. Any dimensions in parenthesis are for reference only. Dimensioning and tolerancing
    per ASME Y14.5M. 
2. This drawing is subject to change without notice.
3. This dimension does not include mold flash, protrusions, or gate burrs. Mold flash, protrusions, or gate burrs shall not
    exceed 0.15 mm per side.
4. Reference JEDEC registration MS-026.
 
1
16
17
32
33
48
49
64
0.08
C A B
SEE DETAIL A
0.08
SEATING PLANE
DETAIL A
SCALE: 14
DETAIL  A
TYPICAL
SCALE  1.400
```

### Page 60

```text
www.ti.com
EXAMPLE BOARD LAYOUT
0.05 MAX
ALL AROUND
0.05 MIN
ALL AROUND
64X (1.5)
64X (0.3)
(11.4)
(11.4)
60X (0.5)
(R0.05) TYP
LQFP - 1.6 mm max height
PM0064A
PLASTIC QUAD FLATPACK
4215162/A   03/2017
NOTES: (continued)
 
5. Publication IPC-7351 may have alternate designs. 
6. Solder mask tolerances between and around signal pads can vary based on board fabrication site.
7. For more information, see Texas Instruments literature number SLMA004 (www.ti.com/lit/slma004).
LAND PATTERN EXAMPLE
EXPOSED METAL SHOWN
SCALE:8X
SYMM
SYMM
64
49
17
32
33
48
1
16
METAL
SOLDER MASK
OPENING
NON SOLDER MASK
DEFINED
SOLDER MASK DETAILS
EXPOSED METAL
SOLDER MASK
METAL UNDER
SOLDER MASK
SOLDER MASK
DEFINED
EXPOSED METAL
```

### Page 61

```text
www.ti.com
EXAMPLE STENCIL DESIGN
64X (1.5)
64X (0.3)
60X (0.5)
(R0.05) TYP
(11.4)
(11.4)
LQFP - 1.6 mm max height
PM0064A
PLASTIC QUAD FLATPACK
4215162/A   03/2017
NOTES: (continued)
 
8. Laser cutting apertures with trapezoidal walls and rounded corners may offer better paste release. IPC-7525 may have alternate
    design recommendations.   
9. Board assembly site may have different recommendations for stencil design.
 
SYMM
SYMM
64
49
17
32
33
48
1
16
SOLDER PASTE EXAMPLE
BASED ON 0.125 mm THICK STENCIL
SCALE:8X
```

### Page 62

```text
IMPORTANT NOTICE AND DISCLAIMER
TI PROVIDES TECHNICAL AND RELIABILITY DATA (INCLUDING DATASHEETS), DESIGN RESOURCES (INCLUDING REFERENCE 
DESIGNS), APPLICATION OR OTHER DESIGN ADVICE, WEB TOOLS, SAFETY INFORMATION, AND OTHER RESOURCES “AS IS” 
AND WITH ALL FAULTS, AND DISCLAIMS ALL WARRANTIES, EXPRESS AND IMPLIED, INCLUDING WITHOUT LIMITATION ANY 
IMPLIED WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE OR NON-INFRINGEMENT OF THIRD 
PARTY INTELLECTUAL PROPERTY RIGHTS.
These resources are intended for skilled developers designing with TI products. You are solely responsible for (1) selecting the appropriate 
TI products for your application, (2) designing, validating and testing your application, and (3) ensuring your application meets applicable 
standards, and any other safety, security, regulatory or other requirements.
These resources are subject to change without notice. TI grants you permission to use these resources only for development of an 
application that uses the TI products described in the resource. Other reproduction and display of these resources is prohibited. No license 
is granted to any other TI intellectual property right or to any third party intellectual property right. TI disclaims responsibility for, and you fully 
indemnify TI and its representatives against any claims, damages, costs, losses, and liabilities arising out of your use of these resources.
TI’s products are provided subject to TI’s Terms of Sale, TI’s General Quality Guidelines, or other applicable terms available either on 
ti.com or provided in conjunction with such TI products. TI’s provision of these resources does not expand or otherwise alter TI’s applicable 
warranties or warranty disclaimers for TI products. Unless TI explicitly designates a product as custom or customer-specified, TI products 
are standard, catalog, general purpose devices.
TI objects to and rejects any additional or different terms you may propose.
IMPORTANT NOTICE
Copyright © 2026, Texas Instruments Incorporated
Last updated 10/2025
```

---

## Extraction Notes & Audit Log

### Pass 2 Audit Log (Page-by-Page)

- **Page 1:** chars=3324, images=0, drawings=345, figs=0, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 2:** chars=6738, images=0, drawings=14, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 3:** chars=1161, images=0, drawings=5, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 4:** chars=1115, images=0, drawings=133, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 5:** chars=3970, images=0, drawings=389, figs=0, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 6:** chars=3217, images=0, drawings=266, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 7:** chars=1428, images=0, drawings=180, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 8:** chars=2583, images=0, drawings=360, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 9:** chars=2869, images=0, drawings=405, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 10:** chars=2222, images=0, drawings=322, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 11:** chars=2301, images=0, drawings=237, figs=0, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 12:** chars=2880, images=0, drawings=373, figs=0, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 13:** chars=2548, images=0, drawings=279, figs=0, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 14:** chars=2790, images=0, drawings=321, figs=0, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 15:** chars=797, images=0, drawings=327, figs=3, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 16:** chars=956, images=0, drawings=495, figs=3, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 17:** chars=512, images=0, drawings=83, figs=3, tbls=0, raw_glyph_warnings=[none]
- **Page 18:** chars=1354, images=0, drawings=308, figs=6, tbls=0, raw_glyph_warnings=[q_degC]
- **Page 19:** chars=1263, images=0, drawings=240, figs=6, tbls=0, raw_glyph_warnings=[q_degC]
- **Page 20:** chars=1566, images=0, drawings=328, figs=6, tbls=0, raw_glyph_warnings=[q_degC]
- **Page 21:** chars=1639, images=0, drawings=210, figs=6, tbls=0, raw_glyph_warnings=[q_degC]
- **Page 22:** chars=1539, images=0, drawings=299, figs=6, tbls=0, raw_glyph_warnings=[q_degC]
- **Page 23:** chars=1600, images=0, drawings=388, figs=6, tbls=0, raw_glyph_warnings=[colon_ohm, q_degC]
- **Page 24:** chars=1395, images=0, drawings=311, figs=6, tbls=0, raw_glyph_warnings=[q_degC]
- **Page 25:** chars=2644, images=0, drawings=440, figs=0, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 26:** chars=3500, images=0, drawings=42, figs=1, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 27:** chars=2450, images=0, drawings=66, figs=3, tbls=0, raw_glyph_warnings=[none]
- **Page 28:** chars=2583, images=0, drawings=341, figs=3, tbls=1, raw_glyph_warnings=[colon_ohm]
- **Page 29:** chars=3052, images=0, drawings=67, figs=1, tbls=0, raw_glyph_warnings=[split_uF]
- **Page 30:** chars=2512, images=0, drawings=102, figs=3, tbls=0, raw_glyph_warnings=[none]
- **Page 31:** chars=1572, images=0, drawings=150, figs=2, tbls=0, raw_glyph_warnings=[q_degC, split_uF]
- **Page 32:** chars=2214, images=0, drawings=230, figs=5, tbls=0, raw_glyph_warnings=[q_degC, split_uF]
- **Page 33:** chars=1930, images=0, drawings=168, figs=4, tbls=1, raw_glyph_warnings=[none]
- **Page 34:** chars=3965, images=0, drawings=12, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 35:** chars=4498, images=0, drawings=54, figs=0, tbls=1, raw_glyph_warnings=[colon_ohm]
- **Page 36:** chars=4170, images=0, drawings=54, figs=0, tbls=1, raw_glyph_warnings=[colon_ohm]
- **Page 37:** chars=3188, images=0, drawings=29, figs=0, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 38:** chars=3520, images=0, drawings=44, figs=0, tbls=1, raw_glyph_warnings=[none]
- **Page 39:** chars=3336, images=0, drawings=138, figs=1, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 40:** chars=2805, images=0, drawings=136, figs=1, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 41:** chars=4377, images=0, drawings=68, figs=0, tbls=1, raw_glyph_warnings=[colon_ohm]
- **Page 42:** chars=4174, images=0, drawings=23, figs=1, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 43:** chars=2555, images=0, drawings=496, figs=2, tbls=0, raw_glyph_warnings=[none]
- **Page 44:** chars=3123, images=0, drawings=97, figs=1, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 45:** chars=1300, images=0, drawings=224, figs=6, tbls=0, raw_glyph_warnings=[none]
- **Page 46:** chars=1751, images=0, drawings=836, figs=6, tbls=0, raw_glyph_warnings=[none]
- **Page 47:** chars=1973, images=0, drawings=328, figs=1, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 48:** chars=3637, images=0, drawings=72, figs=1, tbls=0, raw_glyph_warnings=[colon_ohm]
- **Page 49:** chars=2149, images=0, drawings=96, figs=1, tbls=0, raw_glyph_warnings=[formfeed_math]
- **Page 50:** chars=550, images=1, drawings=4, figs=2, tbls=0, raw_glyph_warnings=[none]
- **Page 51:** chars=1631, images=0, drawings=88, figs=1, tbls=0, raw_glyph_warnings=[none]
- **Page 52:** chars=3294, images=0, drawings=4, figs=2, tbls=0, raw_glyph_warnings=[none]
- **Page 53:** chars=777, images=0, drawings=723, figs=2, tbls=0, raw_glyph_warnings=[split_uF]
- **Page 54:** chars=2650, images=1, drawings=4, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 55:** chars=3504, images=0, drawings=139, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 56:** chars=807, images=0, drawings=411, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 57:** chars=281, images=0, drawings=172, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 58:** chars=709, images=0, drawings=352, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 59:** chars=809, images=1, drawings=1665, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 60:** chars=712, images=0, drawings=1759, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 61:** chars=522, images=0, drawings=1700, figs=0, tbls=0, raw_glyph_warnings=[none]
- **Page 62:** chars=2049, images=0, drawings=0, figs=0, tbls=0, raw_glyph_warnings=[none]

### Pass 3 Visual & Digitization QA

- **Figures extracted:** 77 high-DPI crops in `figures/` (`figures/figures_manifest.json`), including `figure_00_simplified_block.png`, `figure_pinout.png`, `figure_01–09.png` (timing), `figure_10–51.png` (Typical Characteristics 6-up grids re-cropped to exact row bounds), `figure_functional_block.png`, `figure_52.png`, `figure_72–83.png` (OSR histograms & filter responses), `figure_84–88.png` (application & PSRR), `figure_89–90.png` (top/bottom PCB layouts), and `figure_mechanical_outline.png` / `figure_land_pattern.png` / `figure_stencil_design.png`.
- **Visual fixes applied:** Re-cropped 6-up Typical Characteristics row bounds after catching clipped top spine on `figure_15.png`; trimmed prose above `figure_85.png`; verified Equations 1–2 directly from rendered `page_049.png`.
- **Plot digitizations verified:** Inspected `figure_12_verify.png`, `figure_15_verify.png`, and `figure_17_verify.png`. Switched to exact axis-frame bounding boxes (`bbox`), filtered 2 legend-box points (`y >= 1.00`) from `figure_12_data.csv`, and confirmed tight tracking on all three overlays.
- **Glyph corrections applied:** `1 M:` → `1 MΩ`, `(qC)` → `(°C)`, `kü` → `kΩ`, `P F` → `µF`, `Ps` → `µs`, and Equation 1–2 restored in LaTeX.
