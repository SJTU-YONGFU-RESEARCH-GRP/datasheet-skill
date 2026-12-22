# ADS8588S — Engineering Summary

> **Source:** [datasheet.pdf](./datasheet.pdf) (`SBAS642A`, Texas Instruments) | **Bundle:** [README.md](./README.md) · [datasheet.md](./datasheet.md)

## Headline Specifications

| Key | Value |
| --- | --- |
| `resolution_bits` | `16` |
| `channels` | `8` |
| `max_sample_rate_ksps` | `200` |
| `input_ranges_v` | `['±10', '±5']` |
| `input_impedance_mohm` | `1.0` |
| `avdd_v` | `{'min': 4.75, 'nom': 5.0, 'max': 5.25}` |
| `dvdd_v` | `{'min': 2.3, 'nom': 3.3, 'max': 'AVDD'}` |
| `internal_vref_v` | `2.5` |
| `dnl_typ_lsb` | `±0.35` |
| `inl_typ_lsb` | `±0.45` |
| `snr_osr16_10v_db` | `96.4` |
| `thd_db` | `-114` |
| `offset_drift_max_ppm_c` | `3` |
| `gain_drift_typ_ppm_c` | `6` |
| `esd_hbm_analog_v` | `7000` |
| `temp_range_c` | `{'min': -40, 'max': 125}` |

## Device Family Comparison

| product | resolution_bits | channels | input_type | max_sample_rate_ksps | page |
| --- | --- | --- | --- | --- | --- |
| ADS8588S | 16 | 8 | single-ended | 200 | 4 |
| ADS8586S | 16 | 6 | single-ended | 250 | 4 |
| ADS8584S | 16 | 4 | single-ended | 330 | 4 |
| ADS8578S | 14 | 8 | single-ended | 200 | 4 |

![Simplified Block Diagram](./figures/figure_00_simplified_block.png)
