# Bryan Mowrey

I hold a degree in Data Science and build practical data and backend systems designed to be run, inspected, and evaluated. My work spans machine-learning evaluation, SQL analytics, Python APIs, data engineering, and production delivery.

[Portfolio](https://bmowville.github.io/) | [LinkedIn](https://www.linkedin.com/in/bryan-mowrey/)

## Featured Projects

Hosted access for CivicOps ML and DataOps is temporarily unavailable. Both repositories include local setup and validation instructions.

### CivicOps ML

[![Container release](https://github.com/Bmowville/civicops-ml/actions/workflows/container.yml/badge.svg?branch=main)](https://github.com/Bmowville/civicops-ml/actions/workflows/container.yml)
[![Latest release](https://img.shields.io/github/v/release/Bmowville/civicops-ml?display_name=tag&sort=semver&label=release)](https://github.com/Bmowville/civicops-ml/releases/latest)

[Local setup](https://github.com/Bmowville/civicops-ml#application-runtime) | [Repository](https://github.com/Bmowville/civicops-ml) | [Model card](https://github.com/Bmowville/civicops-ml/blob/main/MODEL_CARD.md) | [Latest release](https://github.com/Bmowville/civicops-ml/releases/latest)

A machine-learning system for estimating seven-day NYC 311 resolution risk from creation-time information. It combines chronological evaluation, leakage controls, model-integrity checks, human-review workflows, Entra application roles, least-privilege Neon audit storage, Azure Container Apps infrastructure, Key Vault, Application Insights, and an immutable container release with SBOM and provenance.

<a href="https://github.com/Bmowville/civicops-ml"><img src="./assets/civicops-ml-showcase.svg" alt="CivicOps ML production architecture" width="100%"></a>

### DataOps Observability API

[![CI](https://github.com/Bmowville/dataops-observability-api/actions/workflows/ci.yml/badge.svg)](https://github.com/Bmowville/dataops-observability-api/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/Bmowville/dataops-observability-api?display_name=tag&sort=semver&label=release)](https://github.com/Bmowville/dataops-observability-api/releases/latest)

[Run locally](https://github.com/Bmowville/dataops-observability-api#quick-start) | [API reference](https://github.com/Bmowville/dataops-observability-api#api-surface) | [Repository](https://github.com/Bmowville/dataops-observability-api) | [Latest release](https://github.com/Bmowville/dataops-observability-api/releases/latest)

A FastAPI operations service for pipeline run tracking, data quality checks, webhook alerts, metrics, and ownership metadata. It includes Azure Container Apps infrastructure, Neon PostgreSQL integration, API-key-protected writes, Alembic migrations, non-root containers, CI quality gates, an SBOM, and build provenance.

<a href="https://github.com/Bmowville/dataops-observability-api"><img src="./assets/dataops-observability-showcase.svg" alt="DataOps Observability API operations architecture" width="100%"></a>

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
