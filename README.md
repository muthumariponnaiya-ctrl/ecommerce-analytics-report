# E-Commerce Sales & Customer Analytics

An end-to-end data analytics mini-project: a messy synthetic order export is
cleaned, analyzed, visualized, and turned into an automatically generated
slide-deck report — with one command rebuilding the whole thing.

**Business problem:** a mid-size online retailer needs visibility into revenue
trends, product/category/region performance, and customer value segments to
guide marketing spend and inventory planning.

## What this does

1. **Generate** (`generate_data.py`) — synthetic but realistic raw order data,
   deliberately messy: duplicate rows, missing values, mixed date formats,
   price entry errors, and returns mixed into the sales export.
2. **Clean + Analyze** (`clean_and_analyze.py`) — pandas pipeline that:
   - de-duplicates, parses mixed date formats, fixes price outliers
   - fills missing regions/discounts
   - separates returns from sales
   - computes KPIs, monthly revenue trend, top products/categories/regions
   - runs an RFM (Recency/Frequency/Monetary) customer segmentation
   - renders every chart as PNG and writes `report_summary.json`
3. **Report** (`build_deck.js`) — reads `report_summary.json` and the chart
   PNGs and assembles a 10-slide PowerPoint report with `pptxgenjs`.
4. **Automate** (`run_pipeline.py`) — runs steps 1–3 end to end and copies the
   final deliverables to an output folder.

## Quick start

```bash
# Python deps
pip install -r requirements.txt

# Node deps (for the deck builder)
npm install

# Run the full pipeline
python3 run_pipeline.py             # uses existing data/raw_orders.csv if present
python3 run_pipeline.py --regenerate  # also regenerates a fresh synthetic dataset
```

Outputs land in `output/`:
- `Ecommerce_Analytics_Report.pptx` — the slide deck
- `data/cleaned_orders.csv` — the cleaned dataset
- `data/report_summary.json` — every KPI/segment number, machine-readable

## Key findings (from the sample run)

- ~30% of customers ("Champions" in the RFM model) drive ~74% of revenue
- Sports & Outdoors and Home & Kitchen are the strongest categories (~45% of revenue combined)
- Regional demand is fairly balanced — no single region dominates
- Higher discount bands correlate with higher average order value (worth checking against margin)

## Project structure

```
.
├── generate_data.py        # synthetic messy raw data generator
├── clean_and_analyze.py    # cleaning, KPIs, RFM segmentation, chart generation
├── build_deck.js           # pptxgenjs slide-deck builder
├── run_pipeline.py         # one-command orchestrator
├── requirements.txt
├── package.json
├── data/                   # generated: raw_orders.csv, cleaned_orders.csv, report_summary.json
├── charts/                 # generated: chart PNGs
└── output/                 # generated: final .pptx
```

## Stack

Python (pandas, numpy, matplotlib) for data cleaning/analysis/visualization,
Node.js (`pptxgenjs`) for native PowerPoint generation.

## License

MIT — see `LICENSE`.
