### Data engineer

I build data pipelines end to end: ingestion from public APIs, modelling and storage, scheduling, testing, and a product on top that people can use.

**Stack:** Python · SQL · PostgreSQL · SQLAlchemy / Alembic · FastAPI · pandas · Docker · GitHub Actions · Supabase · Render

### Projects

| Project | What it shows |
|---|---|
| [**Undercard**](https://github.com/Medil11/Undercard): live esports scores, [running in production](https://undercard-ong3.onrender.com) | Ingestion from 2 APIs (REST + GraphQL) every minute with `pg_cron` · idempotent upserts · Alembic migrations · retention and freshness monitoring · 46 tests + CI · Docker · ~4,300 matches across 18 games |
| [**Nightcap**](https://github.com/Medil11/Nightcap): an automatic 60-second NBA recap every morning | Daily batch pipeline: ESPN API with a fallback source → story ranking → text-to-speech → OCR that matches video to play-by-play → FFmpeg render |
| [**nba-injury-atlas**](https://github.com/Medil11/nba-injury-atlas): where NBA players get hurt, and what it costs | Joining injuries, game logs and salaries (5,000+ injured-list placements) · one-command data rebuild · marimo dashboards · data-quality asserts |
