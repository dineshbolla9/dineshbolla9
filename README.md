<h1 align="center">Dinesh Kumar Bolla</h1>

<p align="center">
  <b>MSc Data Science student · Data & ML engineering · Building tested, data-driven applications</b><br>University of Surrey · Guildford, UK
</p>

<p align="center">
  <a href="https://dineshbolla9.github.io"><img src="https://img.shields.io/badge/Portfolio-dineshbolla9.github.io-2563eb?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/bolla-dinesh-kumar-801982225/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://dineshbolla9.github.io/cv.pdf"><img src="https://img.shields.io/badge/CV-Download-111827?style=for-the-badge&logo=readthedocs&logoColor=white" alt="CV"></a>
  <a href="mailto:dineshbolla9@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hello-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<p align="center">
  <b>Open to a 12-month industrial placement from June 2027 (UK)</b>
</p>

---

I build **data products end to end**: validated ingestion, tested pipelines, machine-learning models that know when to ask a person, and the APIs and web apps around them.

Before my MSc I spent ten months as a **Business Analyst at ServiceNow**, running UAT on 5+ platform releases (zero critical defects) and owning the KPI reports senior leadership read every week. That job showed me where data products go wrong — numbers that don't reconcile, checks that say *"37 rows failed"* without saying which, and models nobody can question. Each project below takes on one of those problems, with tests that prove the answer and docs that say what doesn't work yet.

- MSc Data Science with Professional Practice, University of Surrey (2026–2028)
- Co-author of 2 published papers on AI for satellite-image analysis (2024)
- Previously: Business Analyst, ServiceNow

## Featured projects

### [IT Service Intelligence Platform](https://github.com/dineshbolla9/it-service-intelligence-platform)
[![CI](https://img.shields.io/github/actions/workflow/status/dineshbolla9/it-service-intelligence-platform/ci.yml?branch=main&style=flat-square&label=CI&logo=githubactions&logoColor=white)](https://github.com/dineshbolla9/it-service-intelligence-platform/actions/workflows/ci.yml)
[![Last commit](https://img.shields.io/github/last-commit/dineshbolla9/it-service-intelligence-platform?style=flat-square)](https://github.com/dineshbolla9/it-service-intelligence-platform/commits/main)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](https://github.com/dineshbolla9/it-service-intelligence-platform/blob/main/LICENSE)

Incident analytics a service-desk manager can trust. Turns a real ServiceNow audit log (**141,712 events → 24,918 incidents**) into reconciled SLA, backlog and resolution KPIs.
- Incremental, fingerprinted ingestion · Pandera contracts with a quarantine table · DuckDB + dbt star schema
- Every KPI reconciled against an independent pandas implementation · **36 pytest + 29 dbt tests**
- Web product in development on the [`commercial` branch](https://github.com/dineshbolla9/it-service-intelligence-platform/tree/commercial)
- Finding: SLA met **78.4%** when routed right first time vs **45.6%** when reassigned

`Python` `DuckDB` `dbt` `SQL` `Pandera` `Streamlit` `Power BI` `FastAPI` `Docker`

### [Automated Data Quality Platform](https://github.com/dineshbolla9/automated-data-quality-platform)
[![CI](https://img.shields.io/github/actions/workflow/status/dineshbolla9/automated-data-quality-platform/ci.yml?branch=main&style=flat-square&label=CI&logo=githubactions&logoColor=white)](https://github.com/dineshbolla9/automated-data-quality-platform/actions/workflows/ci.yml)
[![Last commit](https://img.shields.io/github/last-commit/dineshbolla9/automated-data-quality-platform?style=flat-square)](https://github.com/dineshbolla9/automated-data-quality-platform/commits/main)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](https://github.com/dineshbolla9/automated-data-quality-platform/blob/main/LICENSE)

Every failed check traced to the exact source row. Profiles a dataset, validates it against a YAML ruleset, scores it and writes an Excel exception report a business user can work through.
- **100% precision and recall** on 18 injected defect types · validates **1M rows in 3.0 s**
- Run fingerprints + history catch regressions · exit code 2 blocks a failing CI pipeline
- Multi-tenant web app (Next.js + FastAPI + PostgreSQL), run locally with Docker · **86 tests + 28 shared-package tests**

`Python` `pandas` `Pandera` `Pydantic` `Polars` `FastAPI` `Next.js` `PostgreSQL` `SQLite` `Docker`

![A data quality check in the web app](https://raw.githubusercontent.com/dineshbolla9/automated-data-quality-platform/main/docs/screenshots/web_checks.png)

### [AI-Powered Ticket Classification](https://github.com/dineshbolla9/ai-powered-ticket-classification)
[![CI](https://img.shields.io/github/actions/workflow/status/dineshbolla9/ai-powered-ticket-classification/ci.yml?branch=main&style=flat-square&label=CI&logo=githubactions&logoColor=white)](https://github.com/dineshbolla9/ai-powered-ticket-classification/actions/workflows/ci.yml)
[![Last commit](https://img.shields.io/github/last-commit/dineshbolla9/ai-powered-ticket-classification?style=flat-square)](https://github.com/dineshbolla9/ai-powered-ticket-classification/commits/main)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](https://github.com/dineshbolla9/ai-powered-ticket-classification/blob/main/LICENSE)

Suggests a queue and priority for support tickets, with a confidence score and a human-review decision for every prediction.
- Leakage-safe splitting (near-duplicates grouped) · TF-IDF baselines vs fine-tuned MiniLM · calibration and coverage-vs-accuracy analysis
- Confidence thresholds route uncertain, high-priority and security tickets to a person · MLflow tracking · **60 tests incl. Playwright end-to-end**

`Python` `scikit-learn` `PyTorch` `Sentence-Transformers` `MLflow` `FastAPI` `Next.js` `PostgreSQL` `Docker`

## Tech stack

**Languages & data**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![Apache Parquet](https://img.shields.io/badge/Parquet-50ABF1?style=flat-square&logo=apache&logoColor=white)

**Machine learning & AI**<br>
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)

**Backend, frontend & BI**<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)

**Databases, DevOps & testing**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![ServiceNow](https://img.shields.io/badge/ServiceNow-62D84E?style=flat-square&logo=servicenow&logoColor=white)

## How I work

- **Prove it with tests.** Every KPI, rule and model ships with tests and CI (lint, tests, dependency audits).
- **Trace it to the row.** Lineage, fingerprints and quarantine tables instead of silent drops.
- **Say what doesn't work yet.** Each README lists readiness and known limitations.
- **One command to run.** Every project starts with `docker compose up`.

## Currently developing
- Schema drift and dataset comparison for the data quality platform
- Scheduled ingestion and reports for the service-desk analytics
- Cloud deployment: nothing is publicly hosted yet, and that is the next thing I want to learn properly

## Collaborate
Contributions are welcome on all three projects. Each has a contributing guide, a roadmap and Discussions:

| Project | Start here | Ask or suggest |
|---|---|---|
| IT Service Intelligence | [Contributing](https://github.com/dineshbolla9/it-service-intelligence-platform/blob/main/CONTRIBUTING.md) · [Issues](https://github.com/dineshbolla9/it-service-intelligence-platform/contribute) | [Discussions](https://github.com/dineshbolla9/it-service-intelligence-platform/discussions) |
| Data Quality | [Contributing](https://github.com/dineshbolla9/automated-data-quality-platform/blob/main/CONTRIBUTING.md) · [Issues](https://github.com/dineshbolla9/automated-data-quality-platform/contribute) | [Discussions](https://github.com/dineshbolla9/automated-data-quality-platform/discussions) |
| Ticket Classification | [Contributing](https://github.com/dineshbolla9/ai-powered-ticket-classification/blob/main/CONTRIBUTING.md) · [Issues](https://github.com/dineshbolla9/ai-powered-ticket-classification/contribute) | [Discussions](https://github.com/dineshbolla9/ai-powered-ticket-classification/discussions) |

## Let's talk

I'm looking for a **12-month data / ML / analytics engineering placement starting June 2027** in the UK.
Reach me on [LinkedIn](https://www.linkedin.com/in/bolla-dinesh-kumar-801982225/), by [email](mailto:dineshbolla9@gmail.com), or see more at **[dineshbolla9.github.io](https://dineshbolla9.github.io)**.
