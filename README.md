# US Real-Leather Open Datasets (2026) — Climate, Clothing Sales Tax & Brand Label Transparency

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Source: ScoreLook US](https://img.shields.io/badge/Source-scorelook.style-6d1b2b)](https://scorelook.style/)
[![MCP Server](https://img.shields.io/badge/MCP-15%20Read--Only%20Tools-223a54)](https://github.com/drakkB/scorelook-style-mcp)

Two open, independently verified US consumer-research datasets published under **CC BY 4.0** by **[ScoreLook US (`scorelook.style`)](https://scorelook.style/)**:

1. **[50-State US Real Leather Climate & Clothing Sales Tax Atlas (2026)](https://scorelook.style/us-leather-climate-atlas)** (`us-leather-climate-atlas-2026.csv` & `.json`)
   - **`50` US states** with official **NOAA 1991–2020** monthly normals converted into comfortable smooth-leather and suede wearing months, winter snow/salt exposure, and summer heat/humidity thresholds.
   - **Official 2026 state clothing sales tax rules**, identifying the **9 `$0` clothing sales-tax states** (Delaware, Minnesota, Montana, New Hampshire, New Jersey, Oregon, Pennsylvania, Vermont, plus Alaska's `0%` state rate) and state thresholds (e.g., Massachusetts `$175`, New York `$110`).
   - Interactive web atlas & state calendars: [https://scorelook.style/us-leather-climate-atlas](https://scorelook.style/us-leather-climate-atlas)
   - Hugging Face mirror: [drakkeng/us-leather-climate-atlas-2026](https://huggingface.co/datasets/drakkeng/us-leather-climate-atlas-2026)

2. **[2026 US Real-Leather Brand Label Transparency Index](https://scorelook.style/us-leather-brands)** (`us-leather-transparency-2026.csv` & `.json`)
   - **`44` US & designer brands** aggregated across **226 verified in-stock real-leather listings** (152 apparel pieces across skirts, pants, dresses, jackets & coats + 74 real-leather boots, ankle boots & pumps; zero faux/PU/bonded/recycled leather).
   - Scores product-page label transparency (`0` to `5`) under **FTC 16 CFR Part 24** disclosures: hide species named, lining stated, care or outsole stated, specific country of manufacture stated (beyond generic "Imported"), and garment length/inseam or heel height stated.
   - Includes observed USD price ranges, median 5-year cost per wear (`240` wears + specialist cleaning), and observed markdown counts.
   - Interactive directory & 0-JS brand comparator: [https://scorelook.style/us-leather-brands](https://scorelook.style/us-leather-brands) · [Methodology](https://scorelook.style/methodology)
   - Hugging Face mirror: [drakkeng/us-leather-transparency-2026](https://huggingface.co/datasets/drakkeng/us-leather-transparency-2026)

---

## Files

| File | Rows | Format | Description |
|---|---:|---|---|
| `us-leather-climate-atlas-2026.csv` | 50 | CSV | 50-state NOAA leather & suede comfort calendars + state clothing sales tax |
| `us-leather-climate-atlas-2026.json` | 50 | JSON | Full structured Atlas dataset with metadata and attribution |
| `us-leather-transparency-2026.csv` | 44 | CSV | 44-brand US real-leather label transparency scores, USD ranges & 5-year CPW |
| `us-leather-transparency-2026.json` | 44 | JSON | Full structured Brand Transparency Index with survey dates & FTC note |
| `datapackage.json` | — | JSON | Frictionless Data Package descriptor |

---

## Live Querying via Free Public MCP Server

AI assistants and scripts can also query both datasets live with zero API key via ScoreLook's public read-only MCP endpoint:
- **Endpoint:** `https://scorelook.style/mcp`
- **Docs & client config:** [https://scorelook.style/mcp-server](https://scorelook.style/mcp-server) · [drakkB/scorelook-style-mcp](https://github.com/drakkB/scorelook-style-mcp)
- **Relevant tools:** `get_us_state_leather_climate`, `compare_us_leather_brands`, `get_us_leather_study_stats`, `get_us_leather_price_drops`

---

## Citation (CC BY 4.0)

```bibtex
@misc{scorelook_us_leather_datasets_2026,
  title        = {ScoreLook US Open Real-Leather Datasets: 50-State NOAA Climate & Tax Atlas and 44-Brand Label Transparency Index},
  author       = {ScoreLook (ScoreZenith)},
  year         = {2026},
  url          = {https://scorelook.style/us-leather-climate-atlas},
  note         = {CC BY 4.0 open research datasets}
}
```

## License & Editorial Independence

Released under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. All product prices and disclosures are recorded directly from official US brand product pages with zero paid rankings and zero sponsored placements.
