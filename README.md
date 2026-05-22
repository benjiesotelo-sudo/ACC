# ACC — End-of-Day Sales Forecasting

> **Status:** Draft v0.1 — subject to change

A forecasting system that predicts end-of-day (EOD) sales for each store and product, updated continuously throughout the day as live POS data streams in. Forecasts converge toward actuals as the day progresses.

## Scope

- **10 stores**, each forecasting across **4 product categories** (Cakes, Loaves, Cookies, Bars) with 5 subtypes each — **20 SKUs / 200 forecast series per store-SKU**.
- Aggregations available at SKU, category, store, and chain level.

## Data Inputs

| Source | Description |
|---|---|
| Live POS feed | Per-transaction or per-minute updates (units, revenue, timestamp, store, SKU) |
| Historical sales | Baseline and seasonality (minimum 12 months recommended) |
| Calendar features | Day of week, month, holidays, local events |
| Future (optional) | Weather, promotions, foot traffic, inventory/stockouts |

## Forecasting Approach

A two-layer model:

1. **Baseline forecast** (pre-open) — historical patterns by store-SKU-day-of-week, seasonality, and holidays.
2. **Intraday update** — blends baseline with realized sales using a "pace" model (fraction of EOD sales typically observed by time *t*). Weight shifts from baseline → observed pace as the day progresses.

**Candidate models:** ARIMA / Prophet (baseline), LightGBM (feature-rich), simple pace ratio (intraday).

## Forecast Outputs

- Point forecast + prediction intervals (80% and 95%) per store-SKU
- Refresh cadence: every 15–30 min (TBC)
- Delivery: dashboard + API endpoint (TBC)

## Milestones

1. Data audit + POS/history access
2. Baseline model + backtest
3. Intraday pace model
4. Evaluation harness + accuracy targets
5. Dashboard / API integration
6. Pilot on 1–2 stores → full rollout

## Open Questions

See [`PROJECT SPEC.md`](PROJECT%20SPEC.md) for the full list of open questions around POS latency, historical data availability, store hours, promotions, stakeholders, and success metrics.

## Repository Structure

```
ACC/
├── PROJECT SPEC.md   # Detailed project specification
└── README.md         # This file
```

## License

TBD
