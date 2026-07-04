# GrocerFlow — Capstone (Weeks 22–24)

End-to-end pipeline: ingestion → orchestration (Airflow) → transformation (dbt) → warehouse (BigQuery) → dashboard, with pytest tests and CI/CD.

- `ingestion/` — source extractors
- `orchestration/` — DAGs
- `transformations/` — dbt models
- `tests/` — data quality + unit tests
- `docs/` — architecture diagram, design decisions
