# Data Engineering Journey 🚀

A 24-week structured journey from Python/SQL fundamentals to production-grade data engineering — with weekly conceptual walkthroughs, checkpoint assessments, mini-projects, and a full end-to-end capstone.

**Deep cloud:** GCP (hands-on), with AWS/Azure equivalence mapping.
**Rhythm:** ~12 hrs/week → 5 hrs concepts · 5 hrs labs · 2 hrs assessment/review.

## Repository Structure

| Folder | What lives here |
|--------|-----------------|
| `roadmap/` | The full 24-week curriculum document |
| `phase-1-foundations/` | Weeks 1–3 — Advanced SQL & production Python |
| `phase-2-data-modeling/` | Weeks 4–6 — Dimensional modeling, SCDs, OLTP vs OLAP |
| `phase-3-batch-orchestration/` | Weeks 7–11 — ETL/ELT, Airflow, dbt |
| `phase-4-spark-streaming/` | Weeks 12–16 — Spark, Kafka, Iceberg/Delta |
| `phase-5-cloud-platforms/` | Weeks 17–21 — GCP deep-dive + 3-cloud mapping |
| `phase-6-capstone/` | Weeks 22–24 — Capstone + data quality/GenAI edge |
| `mini-projects/` | One hands-on build per phase |
| `capstone-grocerflow/` | End-to-end pipeline: ingestion → orchestration → warehouse → dashboard, with tests & CI/CD |

Each week folder contains:
- `notes.md` — conceptual walkthrough in my own words
- `practice/` — SQL queries, Python scripts, exercises
- `checkpoint/` — my attempted answers to the checkpoint assessment

## Progress

See [PROGRESS.md](PROGRESS.md) for the live tracker and [daily-log.md](daily-log.md) for the session log.

## Production-quality rule (applies from Week 1)

All Python in this repo has: real functions (not loose scripts), error handling, at least one pytest test, and a meaningful commit history.
