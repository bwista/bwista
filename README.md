# Billy Weingarten

Data analyst in the Chicago area. On my own time I build and run forecasting systems for MLB and the NHL.

The code for the three projects below is in private repositories. I'm glad to give read access or walk through any of it on request: BillyWeingarten@gmail.com or [LinkedIn](https://linkedin.com/in/billy-weingarten).

## RINK: NHL player shot forecasting

September 2026 to present

- 22 scheduled jobs on Airflow on AWS EC2 (Ubuntu) for data ingest, live forecasts, and next-morning grading, with stale-data limits, timeouts, overlap locks, failure alerts, and 1,600+ tests.
- Incremental, idempotent ingest into Supabase Postgres with upserts, 32 SQL migrations, and retries with backoff and rate limiting on the NHL API.
- A three-stage forecast of player shots on goal (lineup, ice time, shots) that simulates 200 lineups per team-game. Its 80% ranges covered 80.0% of outcomes in validation.
- LLM extraction of 441,732 lineup claims from 58,827 beat-writer posts, benchmarked on 152 reviewed posts.

## xwOBART: MLB hitter forecasting

July 2026 to November 2026

- [Live dashboard](https://xwobart.pages.dev)
- [Analysis write-up on Medium](https://medium.com/@billyweingarten/is-xwoba-predictive-three-answers-instead-of-a-verdict-3aad64d8189b)

Forecasts a hitter's season-end xwOBA from any point in the season, with 50/80/90% ranges, built from 8M Statcast rows and covering 5,167 player-seasons. Backtested on 744K forecasts across nine seasons, with ranges covering 49.6/79.4/89.5% of results against the 50/80/90% targets.

## KIT (K Inference Toolkit): MLB strikeout prediction

March 2026 to September 2026

- [Blinded by the Win](https://medium.com/@billyweingarten/blinded-by-the-win-526a024e6788), a write-up of the first month of live results

An eight-stage Polars pipeline over seven seasons of pitch-level Statcast data (2020 to 2026), stored as monthly Parquet files, feeding a hierarchical Bayesian strikeout model. Rebuilt mid-season as a plate-appearance simulation and backtested walk-forward on 4,000+ predictions against sportsbook closing lines.
