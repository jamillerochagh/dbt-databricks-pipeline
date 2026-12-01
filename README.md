# Job Postings Analytics with dbt and Databricks

A learning project built while following Luke Barousse’s **dbt for Data Analytics & Engineering** course. It transforms job-posting and skill data into models for exploring hiring demand, company activity, and advertised salaries.

This is my Databricks implementation after completing a [dbt + DuckDB pipeline](https://github.com/jamillerochagh/dbt-duckdb-pipeline). The project structure and dataset come from the course; I used this repository to practice building, testing, and troubleshooting the pipeline myself.

## What the pipeline does

- Loads the course Parquet dataset into a Unity Catalog Volume and raw Delta tables.
- Cleans posting and skill records in staging views.
- Extracts salary ranges, pay periods, currencies, and benefit indicators from scraped text.
- Keeps the latest observation per job in the postings fact table.
- Builds company and skill dimensions, plus a bridge between jobs and skills.
- Tracks changes to posting content using a dbt snapshot.

## Data flow

![Course reference architecture for the dbt and Databricks job-postings pipeline](analytics/img/p2_pipeline.png)

*Course reference diagram. Scheduled execution and incremental processing shown here are not yet documented as implemented in this repository.*

```text
Course dataset → Unity Catalog Volume → raw.jobs
                                         │
                        stg_job_postings / stg_job_skills
                                         │
                      intermediate models + skill category seed
                                         │
                        fct_job_postings + dimensions + bridge

stg_job_postings → stg_job_postings_current → job_postings_snapshot
```

| Model | Purpose |
| --- | --- |
| `stg_job_postings` | Clean posting observations and parse salary and benefit fields |
| `stg_job_skills` | Clean job-to-skill records |
| `stg_job_postings_current` | Select the latest posting per job for snapshots; ephemeral model |
| `int_skill_observations` | Aggregate skill observations |
| `fct_job_postings` | Store the latest observation per `job_id` |
| `dim_company` | Summarize postings and annual USD salaries by company |
| `dim_skill` | Combine skill categories with posting counts |
| `bridge_job_skills` | Link skills to jobs in the fact table |
| `job_postings_snapshot` | Preserve versions when tracked posting attributes change |

## Run locally

You need access to a Databricks workspace, a SQL Warehouse, and the relevant Unity Catalog catalogs and schemas. Install a dbt client that supports Databricks; dbt Core also requires the `dbt-databricks` adapter.

1. Import `scripts/load_raw.py` as a Databricks notebook and run it to load the course dataset. This script runs inside Databricks, not as a standalone local Python script.
2. Create `analytics/profiles.yml` with a profile named `databricks`. Configure your workspace host, warehouse HTTP Path, catalog, schema, and authentication. Keep credentials local: this file is excluded from Git.
3. Run from the dbt project directory:

```bash
cd analytics
dbt debug --profiles-dir .
dbt deps --profiles-dir .
dbt build --profiles-dir .
dbt snapshot --profiles-dir .
```

`dbt build` executes models, seeds, and tests. Snapshots run separately. Run a snapshot again after source data changes to capture subsequent versions; the first run does not reconstruct earlier history automatically.

## Tests and analysis

The project includes uniqueness, not-null, relationship, accepted-value, and salary validation tests, plus a unit test for salary parsing. A successful connection alone does not mean the data tests have passed: check the build summary.

The analysis in `analytics/analyses/in_demand_skills.sql` ranks skills by the number and percentage of jobs that mention them. Compile it with:

```bash
dbt compile --select in_demand_skills --profiles-dir .
```

Then run the compiled SQL against Databricks.

## What I learned

Getting the pipeline to run involved more than writing SQL. I worked through Python and dbt environment differences, missing macros and package dependencies, and authentication configuration. A failed uniqueness test also helped me distinguish a posting observation from a unique job: the fact table now selects the latest record per job.

I also learned to keep credentials out of version control and to validate transformations with tests before building downstream models.

## Repository structure

https://jamillerochagh.github.io/dbt-databricks-pipeline/

```text
analytics/
├── analyses/       # Skill-demand query
├── macros/         # Salary parsing, schema naming, and text helpers
├── models/
│   ├── staging/
│   ├── intermediate/
│   └── marts/
├── seeds/          # Skill categories
├── snapshots/      # Posting change history
└── tests/          # Custom data tests
scripts/
├── load_raw.py
└── backfill_job_postings_snapshot.sql
```

## Credits

Developed alongside [Luke Barousse’s dbt for Data Analytics & Engineering course](https://github.com/lukebarousse/dbt_Analytics_Engineering_Course). The dataset and reference implementation are provided by the course. This repository documents my implementation and learning process.
