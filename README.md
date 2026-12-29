[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25685196.svg)](https://doi.org/10.5281/zenodo.25685196)

---
license: cc-by-4.0
task_categories:
- tabular-regression
- tabular-classification
language:
- en
tags:
- water-filtration
- reverse-osmosis
- pfas
- nsf-ansi
- sustainability
- consumer-specs
pretty_name: WaterPurifier-Review.com Open Water Filtration Specification Dataset
size_categories:
- n<1K
---

# WaterPurifier-Review.com Open Water Filtration Specification Dataset (`v2.0.0`)

Normalized, machine-readable specification dataset covering **173 verified water purifiers and filtration systems** across 7 categories, maintained by **[WaterPurifier-Review.com](https://waterpurifier-review.com/)**.

- **Live Interactive Specification Database:** [https://waterpurifier-review.com/database/](https://waterpurifier-review.com/database/)
- **Deterministic Spec Score Methodology (v1.0):** [https://waterpurifier-review.com/methodology/spec-score/](https://waterpurifier-review.com/methodology/spec-score/)
- **Free Interactive Tools (Client-Side & Embeddable):**
  - [Water Filter System Finder (PFAS, Well vs City, Renter)](https://waterpurifier-review.com/finder/)
  - [5-Year True Cost & Filter Replacement Calculator](https://waterpurifier-review.com/tco-calculator/)
  - [Exact-Fit Replacement Water Filter Finder (OEM SKUs)](https://waterpurifier-review.com/filter-finder/)
  - [Under-Sink Clearance & RO Waste Calculator (3:1 vs 1:3)](https://waterpurifier-review.com/clearance-calculator/)
- **Core Technical Guides:**
  - [Best Water Filters for PFAS, PFOA & PFOS](https://waterpurifier-review.com/guides/best-pfas-water-filters/)
  - [Best Under-Sink Tankless RO Systems](https://waterpurifier-review.com/guides/best-tankless-ro-systems/)
  - [Replacement Water Filter Guide & 5-Year TCO](https://waterpurifier-review.com/guides/replacement-water-filters/)
  - [Under-Sink vs Countertop Reverse Osmosis](https://waterpurifier-review.com/guides/under-sink-vs-countertop-ro/)

## Dataset Schema (`data/water_purifier_specs.csv` & `data/water_purifier_specs.json`)

| Column | Description |
|---|---|
| `slug`, `name`, `brand`, `category` | System identifier across `tankless-ro`, `tank-ro`, `countertop-ro`, `gravity`, `pitcher`, `whole-house`, `inline` |
| `spec_score`, `spec_score_low`, `spec_score_high`, `spec_coverage` | Deterministic 0–100 Spec Score, sensitivity interval, and published data coverage (`0.0–1.0`) |
| `nsf_certifications` | Semicolon-delimited NSF/ANSI standards (`42`, `53`, `58`, `401`, `P473`, `372`, `61`) |
| `pfas_reduction_pct`, `lead_reduction_pct`, `fluoride_reduction_pct`, `chlorine_reduction_pct`, `microplastics_reduction_pct`, `tds_reduction_pct` | Published contaminant and TDS reduction percentages (`null` when unpublished) |
| `flow_gpd`, `flow_gpm`, `pure_to_drain_ratio`, `pure_to_drain_num` | Flow throughput and pure-to-drain efficiency ratio (e.g. `3:1`, `1:3`, `No wastewater`) |
| `remineralization`, `uv_stage` | Alkaline/mineral restoration status and UV-C sterilization stage |
| `filter_life_gallons`, `filter_life_months`, `est_system_usd`, `annual_filter_cost_usd` | Rated cartridge lifespan and 5-year TCO inputs |
| `width_in`, `depth_in`, `height_in`, `requires_power`, `renter_friendly` | Physical cabinet clearance and installation requirements |
| `replacement_skus` | Exact OEM replacement cartridge SKU codes |
| `profile_url`, `source_url` | Canonical WaterPurifier-Review.com profile and published manufacturer source URL |

## License & Attribution

Published under **CC-BY-4.0**. If you use this dataset in research, calculators, or data journalism, please attribute **WaterPurifier-Review.com** (`https://waterpurifier-review.com/`).
