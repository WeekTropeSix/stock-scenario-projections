---
name: scenario-projections
description: Use when asked to build a Bull/Base/Bear (or similarly named multi-scenario) share price projection for a stock — computes forward EPS, share price range, and CAGR from growth-rate and P/E assumptions across three scenarios. Triggers on requests like "run bull/base/bear projections for X", "scenario analysis with PE multiples", "project share price under different growth assumptions".
---

# Scenario Projections (Bull / Base / Bear)

Computes a 3-scenario, multi-year share price projection from a small set of
growth-rate and P/E assumptions. This is a forward-EPS × exit-multiple model,
not a DCF — it's meant for quick, assumption-driven scenario comparison.

## Required inputs

Baseline (fetch via whatever financial data connector is available — e.g. the
financial analysis plugin's connectors — or ask the user if none is available):

- `baselineYear` — the current/most recent fiscal year
- `currentPrice` — current share price
- `sharesOutstanding`
- `baselineRevenue` — latest annual/TTM revenue
- `baselineNetIncome` — latest annual/TTM net income

Per scenario (Bull, Base, Bear — or however many the user wants), per
projection year: four assumptions, each independently settable per year
(don't assume a single value applies across all years unless the user says so):

- `revGrowth%` — YoY revenue growth
- `netIncGrowth%` — YoY net income growth
- `peLow`, `peHigh` — the P/E multiple range to apply that year

If the user doesn't specify a projection horizon, default to 4 years beyond
baseline (5 columns total, matching a typical 5-year scenario table).

## Calculation chain

Per share price and CAGR do **not** require shares outstanding — compute EPS
by compounding directly:

```
EPS(t) = EPS(t-1) × (1 + netIncGrowth%(t))
SharePriceLow(t)  = EPS(t) × peLow(t)
SharePriceHigh(t) = EPS(t) × peHigh(t)

CAGR_Low(t)  = (SharePriceLow(t)  / currentPrice) ^ (1 / (t - baselineYear)) - 1
CAGR_High(t) = (SharePriceHigh(t) / currentPrice) ^ (1 / (t - baselineYear)) - 1
```

Only show CAGR from a **2-year horizon onward** (i.e. skip it for
`t - baselineYear < 2`) — a 1-year CAGR is just the raw return and is
normally omitted from these tables.

Revenue, Net Income, and Net Income Margin are contextual rows — they
compound independently from the same growth assumptions and are not part of
the price/CAGR output chain:

```
Revenue(t)    = Revenue(t-1) × (1 + revGrowth%(t))
NetIncome(t)  = NetIncome(t-1) × (1 + netIncGrowth%(t))
Margin(t)     = NetIncome(t) / Revenue(t)
```

`EPS(baselineYear) = baselineNetIncome / sharesOutstanding`.
`Margin(baselineYear) = baselineNetIncome / baselineRevenue`.

## Output format

One table per scenario, columns = baseline year + each projection year, rows
in this order: Year, Revenue, Rev Growth %, Net Income, Net Inc. Growth %,
Net Inc. Margin, EPS, PE Low, PE High, Share Price Low, Share Price High,
CAGR Low, CAGR High.

State the assumptions used for each scenario explicitly above its table —
don't bury them only inside the table. If baseline figures came from a data
connector, name the source and as-of date; if the user supplied them
manually, say so instead of implying they were fetched.

## Sanity-check reference

For validation: baseline price $340.88, shares 686,000,000, baseline revenue
$81,398,000,000, baseline net income $12,188,851,155.60, baseline year 2026.
With 10% rev growth / 15% net income growth / PE 30–35 held flat across all
years, year 4 (2030) should produce EPS ≈ $31.08, Share Price Low/High ≈
$932 / $1,088, CAGR Low/High ≈ 29% / 34%. If your output diverges
meaningfully from this, recheck the formulas above before trusting the run.
