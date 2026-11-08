# Bryan Mowrey

I am a senior data scientist and software engineer. I build predictive software, data pipelines, and applications, lead projects through testing and deployment, and train data scientists and junior colleagues. As a Mercor code reviewer and super reviewer, I also check code, tests, and technical answers against the source.

My work includes Python and SQL applications, forecasting, A/B testing, model deployment, and data integration with BigQuery, Snowflake, Databricks, and REST APIs. I hold a master's degree in Data Science. The public projects below include source code, tests, model results, and live applications.

[Portfolio](https://bmowville.github.io/) | [LinkedIn](https://www.linkedin.com/in/bryan-mowrey/)

## Featured Projects

### CivicOps ML

[![Container release](https://github.com/Bmowville/civicops-ml/actions/workflows/container.yml/badge.svg?branch=main)](https://github.com/Bmowville/civicops-ml/actions/workflows/container.yml)
[![Latest release](https://img.shields.io/github/v/release/Bmowville/civicops-ml?display_name=tag&sort=semver&label=release)](https://github.com/Bmowville/civicops-ml/releases/latest)

[Open app](https://civicops-ml.vercel.app/) | [Repository](https://github.com/Bmowville/civicops-ml) | [Model card](https://github.com/Bmowville/civicops-ml/blob/main/MODEL_CARD.md) | [Latest release](https://github.com/Bmowville/civicops-ml/releases/latest)

A machine-learning system for estimating seven-day NYC 311 resolution risk from creation-time information. It combines chronological evaluation, leakage controls, verified artifacts, human-review workflows, Entra application roles, append-only Neon audit storage, shared rate limits, and scheduled model monitoring. The app runs on Vercel, with container releases, SBOM, provenance, and alternative Azure infrastructure included in the repository.

The review console requires Microsoft Entra sign-in and an assigned application role. The model card and source are public.

<a href="https://civicops-ml.vercel.app/"><img src="./assets/civicops-ml-showcase.svg" alt="CivicOps ML production architecture" width="100%"></a>

### DataOps Observability API

[![CI](https://github.com/Bmowville/dataops-observability-api/actions/workflows/ci.yml/badge.svg)](https://github.com/Bmowville/dataops-observability-api/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/Bmowville/dataops-observability-api?display_name=tag&sort=semver&label=release)](https://github.com/Bmowville/dataops-observability-api/releases/latest)

[Live dashboard](https://dataops-observability-api.vercel.app/dashboard) | [API documentation](https://dataops-observability-api.vercel.app/docs) | [Repository](https://github.com/Bmowville/dataops-observability-api) | [Latest release](https://github.com/Bmowville/dataops-observability-api/releases/latest)

A FastAPI operations service for pipeline run tracking, data quality checks, webhook alerts, metrics, and ownership metadata. It runs on Vercel with durable Neon PostgreSQL storage and API-key-protected writes. The repository includes Alembic migrations, non-root containers, Azure infrastructure, CI quality gates, an SBOM, and build provenance.

<a href="https://dataops-observability-api.vercel.app/dashboard"><img src="./assets/dataops-observability-showcase.svg" alt="DataOps Observability API operations architecture" width="100%"></a>

### SQL Mini Challenges

[Live project site](https://bmowville.github.io/sql-mini-challenges/) | [Repository](https://github.com/Bmowville/sql-mini-challenges)

40 runnable SQL analytics challenges with validation checks, learning paths, and browser-friendly challenge pages. The exercises cover cohorts, retention, window functions, revenue analysis, and data engineering SQL patterns.

<a href="https://bmowville.github.io/sql-mini-challenges/"><img src="./assets/sql-mini-challenges-showcase.svg" alt="SQL Mini Challenges validated analytics practice" width="100%"></a>

## Additional Work

| Project | Scope | Stack |
| --- | --- | --- |
| [Data Engineering Lab](https://github.com/Bmowville/data-engineering-lab) | Python pipelines that ingest data, load SQLite, and write report outputs | Python, pandas, SQL, SQLite |
| [SignalBoard](https://github.com/Bmowville/flow) | Full-stack productivity dashboard with authentication, database models, tests, and a [live deployment](https://flow-azure-beta.vercel.app) | Next.js, TypeScript, Prisma, NextAuth, Vercel |

## Technical Focus

- Data science and analytics: chronological evaluation, leakage controls, calibration, drift analysis, SQL, and pandas
- Python services: FastAPI, SQLAlchemy, Alembic, pytest, and PostgreSQL
- Delivery: Docker, GitHub Actions, Azure Container Apps, release automation, and observability
- Full-stack development: TypeScript, Next.js, Prisma, and authentication
