### 6 Pin Functions (64-Pin LQFP PM Package)

| pin_no | pin_name | pin_group | type | domain | is_multifunction | functions | description | ref_section | page |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | AVDD | POWER | P | AVDD | False | Analog supply | Analog supply pin. Decouple to closest AGND pin. | 10 | 5 |
| 2 | AGND | POWER | P | AGND | False | Analog ground | Analog ground pin. | 11.1 | 5 |
| 3 | OS0 | CONTROL | DI | DVDD | False | Oversampling mode LSB | Oversampling mode control pin (LSB). | 8.4.2.4 | 6 |
| 4 | OS1 | CONTROL | DI | DVDD | False | Oversampling mode bit 1 | Oversampling mode control pin. | 8.4.2.4 | 6 |
| 5 | OS2 | CONTROL | DI | DVDD | False | Oversampling mode MSB | Oversampling mode control pin (MSB). | 8.4.2.4 | 6 |
| 6 | PAR/SER/BYTE SEL | CONTROL | DI | DVDD | False | Interface mode select | Logic input pin to select between parallel, serial, or parallel byte interface mode. | 8.4.1.4 | 6 |
| 7 | STBY | CONTROL | DI | DVDD | False | Power-down control | Active low logic input to enter standby or shutdown mode. | 8.4.2.1 | 6 |
| 8 | RANGE | CONTROL | DI | DVDD | True | Input range select (±10V/±5V) | Power-down mode select (STBY=0) | When STBY is high selects ±10 V or ±5 V range; when STBY is low selects standby vs shutdown. | 8.4.1.2 | 6 |
| 9 | CONVSTA | CONTROL | DI | DVDD | False | Start conversion ch 1-4 | Active high logic input to control start of conversion for first half of input channels (ch 1–4). | 8.4.1.5 | 5 |
| 10 | CONVSTB | CONTROL | DI | DVDD | False | Start conversion ch 5-8 | Active high logic input to control start of conversion for second half of input channels (ch 5–8). | 8.4.1.5 | 5 |
| 11 | RESET | CONTROL | DI | DVDD | False | Digital reset | Active high logic input to reset device digital logic. | 8.4.1.6 | 6 |
| 12 | RD/SCLK | CONTROL | DI | DVDD | True | Parallel/Byte RD (active low) | Serial SCLK input | Active-low read input in parallel/byte modes; clock input in serial mode. | 8.4.1.7 | 6 |
| 13 | CS | CONTROL | DI | DVDD | False | Chip select | Active low logic input chip-select signal. | 8.4.1.8 | 5 |
| 14 | BUSY | CONTROL | DO | DVDD | False | Conversion busy status | Active high digital output indicating ongoing conversion. | 8.4.1.10 | 5 |
| 15 | FRSTDATA | CONTROL | DO | DVDD | False | Channel 1 readback indicator | Active high digital output indicating data read back from channel 1. | 8.4.1.11 | 5 |
| 16 | DB0 | DIGITAL_IO | DO | DVDD | False | Data bit 0 (LSB) | Data output DB0 (LSB) in parallel/byte interface mode. | 8.4.1.17 | 5 |
| 17 | DB1 | DIGITAL_IO | DO | DVDD | False | Data bit 1 | Data output DB1 in parallel/byte interface mode. | 8.4.1.17 | 5 |
| 18 | DB2 | DIGITAL_IO | DO | DVDD | False | Data bit 2 | Data output DB2 in parallel/byte interface mode. | 8.4.1.17 | 5 |
| 19 | DB3 | DIGITAL_IO | DO | DVDD | False | Data bit 3 | Data output DB3 in parallel/byte interface mode. | 8.4.1.17 | 5 |
| 20 | DB4 | DIGITAL_IO | DO | DVDD | False | Data bit 4 | Data output DB4 in parallel/byte interface mode. | 8.4.1.17 | 5 |
| 21 | DB5 | DIGITAL_IO | DO | DVDD | False | Data bit 5 | Data output DB5 in parallel/byte interface mode. | 8.4.1.17 | 5 |
| 22 | DB6 | DIGITAL_IO | DO | DVDD | False | Data bit 6 | Data output DB6 in parallel/byte interface mode. | 8.4.1.17 | 5 |
| 23 | DVDD | POWER | P | DVDD | False | Digital supply | Digital supply pin; decouple with AGND on pin 26. | 10 | 5 |
| 24 | DB7/DOUTA | DIGITAL_IO | DO | DVDD | True | Parallel/Byte DB7 | Serial DOUTA (ch 1–4) | Data output DB7 in parallel/byte mode; serial data output A in serial mode. | 8.4.1.16 | 5 |
| 25 | DB8/DOUTB | DIGITAL_IO | DO | DVDD | True | Parallel DB8 | Serial DOUTB (ch 5–8) | Tri-state in Byte mode | Data output DB8 in parallel mode; serial data output B in serial mode. | 8.4.1.15 | 5 |
| 26 | AGND | POWER | P | AGND | False | Analog ground | Analog ground pin (decoupling return for DVDD pin 23). | 11.1 | 5 |
| 27 | DB9 | DIGITAL_IO | DO | DVDD | False | Data bit 9 | Data output DB9 in parallel interface mode. | 8.4.1.14 | 5 |
| 28 | DB10 | DIGITAL_IO | DO | DVDD | False | Data bit 10 | Data output DB10 in parallel interface mode. | 8.4.1.14 | 5 |
| 29 | DB11 | DIGITAL_IO | DO | DVDD | False | Data bit 11 | Data output DB11 in parallel interface mode. | 8.4.1.14 | 5 |
| 30 | DB12 | DIGITAL_IO | DO | DVDD | False | Data bit 12 | Data output DB12 in parallel interface mode. | 8.4.1.14 | 5 |
| 31 | DB13 | DIGITAL_IO | DO | DVDD | False | Data bit 13 | Data output DB13 in parallel interface mode. | 8.4.1.14 | 5 |
| 32 | DB14/HBEN | DIGITAL_IO | DIO | DVDD | True | Parallel DB14 | Byte mode HBEN (high/low byte select) | Data output DB14 in parallel mode; byte order control input in byte mode. | 8.4.1.13 | 5 |
| 33 | DB15/BYTE SEL | DIGITAL_IO | DIO | DVDD | True | Parallel DB15 (MSB) | Serial/Byte mode select | Data output DB15 (MSB) in parallel mode; active-high control input to enable byte mode. | 8.4.1.12 | 5 |
| 34 | REFSEL | CONTROL | DI | DVDD | False | Reference source select | Active high logic input to enable the internal 2.5-V reference. | 8.4.1.1 | 6 |
| 35 | AGND | POWER | P | AGND | False | Analog ground | Analog ground pin. | 11.1 | 5 |
| 36 | REGCAP1 | REGULATOR | AO | AVDD | False | Internal regulator cap 1 | Output pin 1 for internal voltage regulator; decouple separately to AGND using 1-µF capacitor. | 11.1 | 6 |
| 37 | AVDD | POWER | P | AVDD | False | Analog supply | Analog supply pin. Decouple to closest AGND pin. | 10 | 5 |
| 38 | AVDD | POWER | P | AVDD | False | Analog supply | Analog supply pin. Decouple to closest AGND pin. | 10 | 5 |
| 39 | REGCAP2 | REGULATOR | AO | AVDD | False | Internal regulator cap 2 | Output pin 2 for internal voltage regulator; decouple separately to AGND using 1-µF capacitor. | 11.1 | 6 |
| 40 | AGND | POWER | P | AGND | False | Analog ground | Analog ground pin. | 11.1 | 5 |
| 41 | AGND | POWER | P | AGND | False | Analog ground | Analog ground pin. | 11.1 | 5 |
| 42 | REFIN/REFOUT | REFERENCE | AIO | REFGND | True | Internal ref output (REFSEL=1) | External ref input (REFSEL=0) | Internal 2.5-V ref output when REFSEL=1; external ref input when REFSEL=0; decouple with 10-µF to REFGND pin 43. | 8.3.8 | 6 |
| 43 | REFGND | REFERENCE | P | REFGND | False | Reference ground | Reference GND pin. Short to analog GND plane; decouple with REFIN/REFOUT pin 42 using 10-µF cap. | 11.1 | 6 |
| 44 | REFCAPA | REFERENCE | AO | REFGND | False | Reference buffer output A | Short to REFCAPB and decouple to REFGND/AGND using low-ESR 10-µF ceramic capacitor. | 8.3.8 | 6 |
| 45 | REFCAPB | REFERENCE | AO | REFGND | False | Reference buffer output B | Short to REFCAPA and decouple to REFGND/AGND using low-ESR 10-µF ceramic capacitor. | 8.3.8 | 6 |
| 46 | REFGND | REFERENCE | P | REFGND | False | Reference ground | Reference GND pin. Short to analog GND plane. | 11.1 | 6 |
| 47 | AGND | POWER | P | AGND | False | Analog ground | Analog ground pin. | 11.1 | 5 |
| 48 | AVDD | POWER | P | AVDD | False | Analog supply | Analog supply pin. Decouple to closest AGND pin. | 10 | 5 |
| 49 | AIN_1P | ANALOG_INPUT | AI | AVDD | False | Ch 1 positive input | Analog input channel 1: positive input. | 8.3.1 | 5 |
| 50 | AIN_1GND | ANALOG_INPUT | AI | AGND | False | Ch 1 negative input | Analog input channel 1: negative input. | 8.3.1 | 5 |
| 51 | AIN_2P | ANALOG_INPUT | AI | AVDD | False | Ch 2 positive input | Analog input channel 2: positive input. | 8.3.1 | 5 |
| 52 | AIN_2GND | ANALOG_INPUT | AI | AGND | False | Ch 2 negative input | Analog input channel 2: negative input. | 8.3.1 | 5 |
| 53 | AIN_3P | ANALOG_INPUT | AI | AVDD | False | Ch 3 positive input | Analog input channel 3: positive input. | 8.3.1 | 5 |
| 54 | AIN_3GND | ANALOG_INPUT | AI | AGND | False | Ch 3 negative input | Analog input channel 3: negative input. | 8.3.1 | 5 |
| 55 | AIN_4P | ANALOG_INPUT | AI | AVDD | False | Ch 4 positive input | Analog input channel 4: positive input. | 8.3.1 | 5 |
| 56 | AIN_4GND | ANALOG_INPUT | AI | AGND | False | Ch 4 negative input | Analog input channel 4: negative input. | 8.3.1 | 5 |
| 57 | AIN_5P | ANALOG_INPUT | AI | AVDD | False | Ch 5 positive input | Analog input channel 5: positive input. | 8.3.1 | 5 |
| 58 | AIN_5GND | ANALOG_INPUT | AI | AGND | False | Ch 5 negative input | Analog input channel 5: negative input. | 8.3.1 | 5 |
| 59 | AIN_6P | ANALOG_INPUT | AI | AVDD | False | Ch 6 positive input | Analog input channel 6: positive input. | 8.3.1 | 5 |
| 60 | AIN_6GND | ANALOG_INPUT | AI | AGND | False | Ch 6 negative input | Analog input channel 6: negative input. | 8.3.1 | 5 |
| 61 | AIN_7P | ANALOG_INPUT | AI | AVDD | False | Ch 7 positive input | Analog input channel 7: positive input. | 8.3.1 | 5 |
| 62 | AIN_7GND | ANALOG_INPUT | AI | AGND | False | Ch 7 negative input | Analog input channel 7: negative input. | 8.3.1 | 5 |
| 63 | AIN_8P | ANALOG_INPUT | AI | AVDD | False | Ch 8 positive input | Analog input channel 8: positive input. | 8.3.1 | 5 |
| 64 | AIN_8GND | ANALOG_INPUT | AI | AGND | False | Ch 8 negative input | Analog input channel 8: negative input. | 8.3.1 | 5 |
