# ADS8588S — Datasheet Bundle

[![Vendor](https://img.shields.io/badge/Vendor-Texas_Instruments-CC0000.svg)](./datasheet.pdf)
[![Doc ID](https://img.shields.io/badge/Doc_ID-SBAS642A-blue.svg)](./datasheet.pdf)
[![Skill Version](https://img.shields.io/badge/skill-v1.1.0-informational.svg)](../../.agents/skills/research-analyze-datasheet/CHANGELOG.md)
[![Fidelity](https://img.shields.io/badge/fidelity-100%25_(212%2F212_specs)-brightgreen.svg)](./fidelity_report.json)

**16-Bit, High-Speed, 8-Channel, Simultaneous-Sampling SAR ADC with Bipolar Inputs on a Single Supply** (`±10 V` / `±5 V`, `200 kSPS/ch`, `1-MΩ` input impedance, `64-pin LQFP PM`).

![Simplified Block Diagram](./figures/figure_00_simplified_block.png)

---

## Quick Navigation

### Markdown Docs
- [summary.md](./summary.md) — Engineering digest, headline specs, device family comparison, quick-start checklist
- [datasheet.md](./datasheet.md) — Verbatim 62-page glyph-cleaned extraction + Pass 2/3 audit logs
- [application.md](./application.md) — Typical application circuits (`Fig. 84–87`), sizing equations, external BOM
- [functional.md](./functional.md) — Block diagrams, transfer function, OSR Table 1, power-down & interface modes
- [timing.md](./timing.md) — Timing diagrams (`Fig. 1–9`) and timing/switching summary tables
- [layout.md](./layout.md) — Power-supply recommendations, decoupling matrix, PCB layout examples (`Fig. 88–90`)
- [equations.md](./equations.md) — LaTeX formulas with variable definitions and worked values

### Structured Data (CSV & JSON)
| Category | Files |
| --- | --- |
| **Core Specs & Pins** | [specs.csv](./specs.csv) · [specs.json](./specs.json) · [pins.csv](./pins.csv) (64 pins) · [metadata.json](./metadata.json) |
| **Packaging & Logistics** | [package.csv](./package.csv) · [tape_reel.csv](./tape_reel.csv) · [tray.csv](./tray.csv) · [family.csv](./family.csv) |
| **Design & Behavior** | [bom.csv](./bom.csv) · [modes.csv](./modes.csv) · [equations.json](./equations.json) · [design_rules.json](./design_rules.json) · [transfer_function.json](./transfer_function.json) |
| **Docs & History** | [revision_history.csv](./revision_history.csv) · [related_docs.csv](./related_docs.csv) · [plot_stats.csv](./plot_stats.csv) |
| **RAG / QA / Audit** | [chunks.jsonl](./chunks.jsonl) · [audit_manifest.json](./audit_manifest.json) · [fidelity_report.json](./fidelity_report.json) |

### Visual, Table & Plot Assets
- **Figures:** [figures/](./figures/) (`77` high-DPI crops + [figures_manifest.json](./figures/figures_manifest.json))
- **Tables:** [tables/](./tables/) (`13` table crops + CSV/MD sidecars + [tables_manifest.json](./tables/tables_manifest.json))
- **Digitized Plots:** [plot_data/](./plot_data/) ([Fig. 12 `RIN` vs Temp](./plot_data/figure_12_data.csv), [Fig. 15 `DNL`](./plot_data/figure_15_data.csv), [Fig. 17 `INL`](./plot_data/figure_17_data.csv) + `*_verify.png` overlays)
- **Source PDF:** [datasheet.pdf](./datasheet.pdf)

---

## Verification Status

| Check | Result |
| --- | --- |
| `pins.csv` | `64/64` pins, `0` duplicates, `0` unmatched names |
| `specs.csv` | `212/212` numeric cells matched cited PDF pages (`100.0%`) |
| `figures/*.png` | `74` checked, `0` clipped edges |
| `plot_data/*.csv` | `3` plots checked, `0` out-of-bounds issues |
| `validate_datasheet.py --strict` | `PASS` |
| `scorecard.py` | **`100.0 / 100`** |

For full column schemas and usage examples, see [`.agents/skills/research-analyze-datasheet/README.md`](../../.agents/skills/research-analyze-datasheet/README.md).
