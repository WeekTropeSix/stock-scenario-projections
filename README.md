# stock-scenario-projections

A small Claude Cowork plugin marketplace containing one plugin:
`scenario-projections`.

## What it does

Teaches Claude a forward-EPS x exit-multiple methodology for building
Bull/Base/Bear (or however many scenarios you want) share price projections
from growth-rate and P/E assumptions. Pair it with a data-connector plugin
(e.g. one of Cowork's financial services plugins) so baseline figures come
from a live source, or supply them yourself.

The formulas are generic equity-analysis methodology (forward P/E scenario
modeling) — not tied to any specific product or data provider.

## Install in Cowork

Cowork → Plugins → Add marketplace → paste this repo's URL, then install
`scenario-projections` from the list.

## Verify it's working correctly

The skill includes a reference case in its own text. Ask Claude to run it
with: baseline price $340.88, shares 686,000,000, revenue $81,398,000,000,
net income $12,188,851,155.60, baseline year 2026, 10% revenue growth / 15%
net income growth / PE 30-35 flat across 4 years. Year 4 should come out to
EPS ≈ $31.08, Share Price Low/High ≈ $932 / $1,088, CAGR Low/High ≈ 29% / 34%.
