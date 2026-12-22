# Datasheet Dataset

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Skill Version](https://img.shields.io/badge/skill-v1.1.0-blue.svg)](./.agents/skills/research-analyze-datasheet/CHANGELOG.md)
[![Datasheets](https://img.shields.io/badge/datasheets-1_verified-success.svg)](./datasheets/DATASHEETS.md)
[![Fidelity](https://img.shields.io/badge/specs_reconciled-100%25-brightgreen.svg)](./datasheets/ads8588s/fidelity_report.json)
[![Python 3](https://img.shields.io/badge/python-3.10%2B-3776AB.svg?logo=python&logoColor=white)](./.agents/skills/research-analyze-datasheet/scripts/)

A structured, multi-artifact **semiconductor component datasheet dataset** built for **hardware engineers, EDA/PCB automation, firmware/FPGA drivers, and LLM/RAG benchmarking**.

Each datasheet is processed through our **`research-analyze-datasheet`** skill using **Skill-Level RSI** (*closed-loop evaluation, verification, and self-updating scripts/schemas — not model weight training*).

---

## Repository Layout

```text
datasheet-dataset/
├── README.md                                  # Project overview (this file)
├── LICENSE                                    # CC BY 4.0 license
├── .agents/skills/research-analyze-datasheet/ # Skill, schemas, templates & scripts
│   ├── SKILL.md                               # Multi-pass extraction & RSI workflow (Pass 0–5)
│   ├── README.md                              # File usage guide & model/tool matrix
│   ├── reference.md                           # JSON & CSV column schemas
│   ├── CHANGELOG.md                           # Versioned learnings & backfill log
│   ├── templates/                             # Markdown templates
│   └── scripts/                               # Scaffold, audit, clip, digitize, validate, verify, backfill
└── datasheets/
    ├── DATASHEETS.md                          # Master catalog index
    └── <slug>/                                # One verified bundle per component
        ├── datasheet.pdf                      # Original vendor datasheet PDF
        ├── datasheet.md                       # Verbatim glyph-cleaned Markdown + audit logs
        ├── summary.md / application.md / functional.md / timing.md / layout.md / equations.md
        ├── metadata.json / specs.json / design_rules.json / transfer_function.json / equations.json
        ├── specs.csv / pins.csv / package.csv / tape_reel.csv / tray.csv / bom.csv / family.csv / modes.csv / plot_stats.csv / revision_history.csv / related_docs.csv
        ├── chunks.jsonl                       # Section/page-aware RAG chunks
        ├── audit_manifest.json / fidelity_report.json
        ├── figures/                           # High-DPI crops + figures_manifest.json
        ├── tables/                            # Table crops + CSV/MD sidecars + tables_manifest.json
        └── plot_data/                         # Digitized curves (*.csv), verify overlays (*_verify.png) & manifest
```

For a complete explanation of every output file and the model/tool used to produce it, see [`.agents/skills/research-analyze-datasheet/README.md`](./.agents/skills/research-analyze-datasheet/README.md).

---

## Available Datasheets

| Part Number | Vendor | Category | Key Specs | Package | Doc ID | Bundle | Fidelity |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **ADS8588S** | Texas Instruments | SAR ADC / DAQ | 16-bit, 8-ch simultaneous, 200 kSPS, ±10 V / ±5 V | 64-pin LQFP (`PM`) | `SBAS642A` | [ads8588s/](./datasheets/ads8588s/summary.md) | 64/64 pins, 212/212 specs (`100%`) |

See [`datasheets/DATASHEETS.md`](./datasheets/DATASHEETS.md) for the full catalog table.

---

## Quick Start

### Load structured specs or pins in Python

```python
import pandas as pd

specs = pd.read_csv("datasheets/ads8588s/specs.csv")
print(specs[specs["symbol"].isin(["SNR", "THD", "INL", "DNL"])][["symbol", "test_conditions", "min", "typ", "max", "unit"]])

pins = pd.read_csv("datasheets/ads8588s/pins.csv")
print(pins[pins["is_multifunction"] == True][["pin_no", "pin_name", "functions"]])
```

### Run the skill checks

```bash
SKILL=.agents/skills/research-analyze-datasheet

# Structural & link validation
python3 "$SKILL/scripts/validate_datasheet.py" datasheets/ads8588s --strict

# Pass 4 automated fidelity verification (pins, specs-to-PDF, crop edges, plot bounds)
python3 "$SKILL/scripts/verify_fidelity.py" datasheets/ads8588s

# Pass 5 backfill check & Skill-Level RSI regression scorecard
python3 "$SKILL/scripts/check_backfill.py" datasheets
python3 "$SKILL/scripts/scorecard.py" datasheets --out datasheets/scorecard.json
```

---

## Using the Skill (Example Prompts)

You can invoke **`/research-analyze-datasheet`** (or ask in plain text) for several different workflows:

| Goal | Example Prompt |
| --- | --- |
| **Analyze a new datasheet** | `/research-analyze-datasheet process datasheets/ads1299.pdf into a full verified bundle` |
| **Digitize additional curves** | `Using research-analyze-datasheet, digitize Figures 31–38 (SNR/SINAD/THD/SFDR) in datasheets/ads8588s into plot_data/ and verify the overlays.` |
| **Re-audit / fix accuracy** | `Run Pass 4 (verify_fidelity.py) on datasheets/ads8588s and fix any unmatched specs, pin names, or clipped figures.` |
| **Evolve the skill (RSI loop)** | `While analyzing datasheets/foo.pdf we found a register map. Add registers.csv and registers.json to research-analyze-datasheet, bump CHANGELOG.md, and run check_backfill.py.` |
| **Backfill older datasheets** | `Run check_backfill.py on datasheets/ and reprocess any bundles older than the current skill version.` |
| **Compare multiple parts** | `Compare SNR, THD, INL, DNL, input impedance, and power from datasheets/*/specs.csv into a Markdown summary table.` |
| **Query for hardware / PCB design** | `Using datasheets/ads8588s/bom.csv, layout.md, and design_rules.json, generate a schematic review checklist for the reference and decoupling pins.` |
| **Query for firmware / FPGA drivers** | `Using datasheets/ads8588s/timing.md, modes.csv, and transfer_function.json, write a C/Python driver note for serial readback during conversion.` |

---

## Quality & Skill-Level RSI Workflow

> *Scope note: "Skill-Level RSI" operates on the agent's skill instructions, extraction scripts, validators, and schemas — not on model weights.*

Every datasheet goes through **6 stages**:
1. **Pass 0 — Audit**: Inventory pages, figure/table headers, vector/image counts, and PDF glyph-corruption warnings (`audit_manifest.json`).
2. **Pass 1 / 1b / 1c — Extract**: Verbatim `datasheet.md`, high-DPI cropped figures/tables, structured CSV/JSON + topic docs, and digitized plot curves (`plot_data/*.csv`).
3. **Pass 2 — Page-by-Page Audit**: Fix corrupted glyphs (`Ω`, `µ`, `°C`), verify equations in LaTeX from rendered pages, and attach footnotes/conditions.
4. **Pass 3 — Visual QA**: Inspect cropped PNGs and `*_verify.png` plot overlays; pass `validate_datasheet.py --strict`.
5. **Pass 4 — Automated Fidelity Verification**: Reconcile `specs.csv` / `pins.csv` against source PDF pages, detect clipped edges, and validate digitized bounds (`fidelity_report.json`).
6. **Pass 5 — Self-Update, Regression Gate & Backfill**: Log new learnings in [`CHANGELOG.md`](./.agents/skills/research-analyze-datasheet/CHANGELOG.md), patch scripts/schemas, gate changes with `scorecard.py --baseline` (keep only if score improves with zero regressions), and run `check_backfill.py` to reprocess older bundles.

---

## Citation

If you use this dataset or the `research-analyze-datasheet` skill in your research, please cite:

```bibtex
@misc{sjtu_yongfu_datasheet_dataset,
  title  = {Datasheet Dataset: Structured Multi-Artifact Semiconductor Datasheet Corpus},
  author = {{SJTU Yongfu Research Group}},
  year   = {2026},
  url    = {https://github.com/SJTU-YONGFU-RESEARCH-GRP/datasheet-dataset}
}
```

---

## License

The **dataset structure, extracted CSV/JSON/Markdown annotations, scripts, and documentation** in this repository are licensed under the **[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)** — see [LICENSE](./LICENSE).

> **Note:** Original vendor PDF datasheets (e.g. `datasheet.pdf`) and vendor diagrams remain the intellectual property and copyright of their respective manufacturers (e.g., Texas Instruments Incorporated) and are referenced strictly for research and engineering documentation purposes.
