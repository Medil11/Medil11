### Data engineer

I build data pipelines end to end: ingestion from public APIs, modelling and storage, scheduling, testing, and a product on top that people can use.

**Stack:** Python · SQL · dbt · DuckDB / MotherDuck · Dagster · PostgreSQL · SQLAlchemy / Alembic · FastAPI · pandas · Docker · GitHub Actions · Supabase · Render

### Projects

| Project | What it shows |
|---|---|
| [**Hoopstack**](https://github.com/Medil11/Hoopstack): an NBA data warehouse, with a [live dashboard](https://medil11.github.io/Hoopstack/) | ESPN API → raw JSON → Parquet → star schema in dbt, on DuckDB and MotherDuck · incremental models, SCD type 2 team history, data tests · Dagster partitions and backfills · daily refresh on GitHub Actions · ~7,000 games and 3.3 million plays since 2021 |
| [**Undercard**](https://github.com/Medil11/Undercard): live esports scores, [running in production](https://undercard-ong3.onrender.com) | Ingestion from 2 APIs (REST + GraphQL) every minute with `pg_cron` · idempotent upserts · Alembic migrations · retention and freshness monitoring · 46 tests + CI · Docker · ~4,300 matches across 18 games |
| [**Nightcap**](https://github.com/Medil11/Nightcap): an automatic 60-second NBA recap every morning | Daily batch pipeline: ESPN API with a fallback source → story ranking → text-to-speech → OCR that matches video to play-by-play → FFmpeg render |
| [**NBA Data Analytics**](https://github.com/Medil11/NBA-Data-Analytics): the season on one map, and where players get hurt | Live nba.com stats → narrated vertical video (Pillow, Piper text-to-speech, FFmpeg) · joining injuries, game logs and salaries (5,000+ injured-list placements) · one-command data rebuild · animated GIFs and marimo dashboards · data-quality asserts |
