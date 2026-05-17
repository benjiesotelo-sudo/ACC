# End-of-Day Sales Forecasting

**Status:** Draft v0.1 — subject to change

## Objective

Predict end-of-day (EOD) sales for each store and product, updated continuously throughout the day as live POS data streams in. Forecasts should converge toward actuals as the day progresses.

## Scope

- **Stores:** 10
- **Product categories:** 4 (Cakes, Loaves, Cookies, Bars)
- **Subtypes per category:** 5
- **Total SKUs in scope:** 20 (4 × 5) → 200 forecast series per store-SKU
- **Aggregations:** SKU-level, category-level, store-level, chain-level

## Data Inputs

- **Live POS feed:** per-transaction or per-minute updates (units sold, revenue, timestamp, store, SKU)
- **Historical sales:** for baselining and seasonality (minimum 12 months recommended)
- **Calendar features:** day of week, month, holidays, local events
- **Optional later:** weather, promotions, foot traffic, inventory/stockouts

## Forecasting Approach

A two-layer model is a reasonable starting point:

1. **Baseline forecast** (run pre-open): historical patterns by store-SKU-day-of-week, seasonality, holidays.
1. **Intraday update:** blend baseline with realized sales-so-far using a “pace” model — what fraction of EOD sales has typically occurred by time *t*. As the day progresses, weight shifts from baseline toward observed pace.

Candidate models to evaluate:

- ARIMA / Prophet for baseline
- Gradient boosting (LightGBM) for feature-rich version
- Simple pace ratio for intraday

## Forecast Outputs

- Point forecast + prediction interval (e.g. 80% and 95%) per store-SKU
- Refresh cadence: every 15–30 min (TBC)
- Delivery: dashboard + API endpoint (TBC)

## Open Questions

- POS update frequency and latency?
- How much historical data is available?
- Store hours uniform across the 10 stores?
- Known promotions or markdowns that affect EOD?
- Who consumes the forecast — ops, supply, finance? Drives latency/accuracy targets.
- Success metric: MAPE, WAPE, or business-driven (waste reduction, stockout rate)?

## Milestones

1. Data audit + access to POS and history
1. Baseline model + backtest
1. Intraday pace model
1. Evaluation harness + accuracy targets
1. Dashboard / API integration
1. Pilot on 1–2 stores, then rollout