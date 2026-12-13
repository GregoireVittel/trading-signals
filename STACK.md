# Stack

Trading Decision Signals: a daily LONG / SHORT / FLAT signal for 26 liquid instruments, built from macro, technical and news views. Research and paper trading only.

## Runtime
- Python for ingestion, signal calculations, backtests and the dashboard
- Docker Compose to run the services on a self-hosted machine

## Storage
- DuckDB or Postgres for the database
- Parquet files for historical price and macro series

## Data sources
- Macro: FRED, EIA, ECB Data Portal
- Prices: yfinance while prototyping; a licensed feed in production
- News: a licensed feed, or RSS, GDELT and an economic calendar as fallbacks

## News processing
- Finance-tuned sentiment model or an LLM classifier with a fixed prompt and schema

## Risk and performance math
- TradingCalc (VaR, Sharpe, position sizing)

## Scheduling
- Daily batch after the US close
- News poller running alongside it

## Configuration and outputs
- Weights, instrument mappings and thresholds versioned in Git
- Each signal stores its config hash
- Dashboard with one row per instrument; alerts on threshold crossings and high-severity events
