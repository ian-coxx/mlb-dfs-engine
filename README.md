# MLB DFS Engine

A custom daily-fantasy-sports projection engine for MLB DraftKings, built as a freelance project for an experienced DFS player who wanted his own model with weights he controls, instead of relying on black-box subscription tools.

The goal: take a non-technical user from "I trust someone else's numbers" to "I understand exactly what's driving every ranking, and I can tune it myself."

## What it does

- Pulls live MLB data every day (player stats, confirmed lineups, probable starters, salaries, weather, park factors)
- Scores every hitter and pitcher on the day's main slate using a transparent, weighted model
- Ranks players by position and computes **value** (projected fantasy points per $1K of salary) to surface underpriced plays
- Tiers players into simple, at-a-glance buckets (love / like / fine / avoid)
- Exposes every weight as an adjustable slider so the user can tune the model to his own philosophy, no code required
- Exports a clean lineup-ready shortlist

## Architecture

```
Data scrapers  →  Normalization  →  Weighted scoring  →  Ranking + value  →  Dashboard / export
```

- **Ingestion:** modular scrapers, one per data source, each isolated so a single upstream change doesn't break the pipeline
- **Normalization:** raw stats scaled to a common 0–100 basis so dissimilar metrics can be blended
- **Scoring:** configurable weighted model driven by a YAML config; separate logic for batter-vs-pitcher matchups and starting-pitcher evaluation
- **Situational adjustments:** ballpark factors, weather, handedness splits, lineup slot
- **Delivery:** a Streamlit dashboard designed for a zero-programming user, with live weight sliders and one-click export

## Tech stack

- **Python** — data pipeline and scoring engine
- **pandas** — transformation and ranking
- **Streamlit** — no-code dashboard and weight controls
- **YAML** — human-readable model configuration
- **pytest** — test coverage on the data layer
- Public data sources (FanGraphs, Baseball Savant Statcast, MLB Stats API)

## Design principles

- **Transparency over black box** — every number traces back to a weight the user can see and change
- **Built for a non-technical user** — the whole thing runs without touching code
- **Resilient ingestion** — scrapers fail independently, not as a chain
- **Sport-extensible** — the scoring framework is designed to extend to NFL, NHL, and PGA

## Status

Live and in active use for the 2026 MLB season. Additional sports on the roadmap.

> This is a client project. The production source, data scrapers, and tuned model weights are kept private. This repository is a technical overview of the architecture and approach.
