# Bryan Mowrey

I hold a degree in Data Science and build practical data and backend systems designed to be run, inspected, and evaluated. My work spans machine-learning evaluation, SQL analytics, Python APIs, data engineering, and production delivery.

[Portfolio](https://bmowville.github.io/) | [LinkedIn](https://www.linkedin.com/in/bryan-mowrey/)

## Featured Projects

### CivicOps ML

[![Container release](https://github.com/Bmowville/civicops-ml/actions/workflows/container.yml/badge.svg?branch=main)](https://github.com/Bmowville/civicops-ml/actions/workflows/container.yml)
[![Latest release](https://img.shields.io/github/v/release/Bmowville/civicops-ml?display_name=tag&sort=semver&label=release)](https://github.com/Bmowville/civicops-ml/releases/latest)

[Production application](https://ca-civicops-ml-prod.wonderfultree-ff9c3d86.eastus2.azurecontainerapps.io) *(Entra role required)* | [Repository](https://github.com/Bmowville/civicops-ml) | [Model card](https://github.com/Bmowville/civicops-ml/blob/main/MODEL_CARD.md) | [Latest release](https://github.com/Bmowville/civicops-ml/releases/latest)

A deployed machine-learning system for estimating seven-day NYC 311 resolution risk from creation-time information. It combines chronological evaluation, leakage controls, model-integrity checks, human-review workflows, Entra application roles, least-privilege Neon audit storage, Azure Container Apps, Key Vault, Application Insights, and an immutable container release with SBOM and provenance.

<img width="1488" height="1214" alt="image" src="https://github.com/user-attachments/assets/d9caa2cb-fc49-4da5-8548-d56e3ab9ff37" />


### DataOps Observability API

[![CI](https://github.com/Bmowville/dataops-observability-api/actions/workflows/ci.yml/badge.svg)](https://github.com/Bmowville/dataops-observability-api/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/Bmowville/dataops-observability-api?display_name=tag&sort=semver&label=release)](https://github.com/Bmowville/dataops-observability-api/releases/latest)

[Live dashboard](https://ca-dataops-api-prod.wonderfultree-ff9c3d86.eastus2.azurecontainerapps.io/dashboard) | [API documentation](https://ca-dataops-api-prod.wonderfultree-ff9c3d86.eastus2.azurecontainerapps.io/docs) | [Repository](https://github.com/Bmowville/dataops-observability-api) | [Latest release](https://github.com/Bmowville/dataops-observability-api/releases/latest)

A deployed FastAPI operations service for pipeline run tracking, data quality checks, webhook alerts, metrics, and ownership metadata. The production release runs on Azure Container Apps with Neon PostgreSQL and includes API-key-protected writes, Alembic migrations, non-root containers, CI quality gates, an SBOM, and build provenance.

<img src="https://raw.githubusercontent.com/Bmowville/dataops-observability-api/main/docs/assets/dataops-dashboard.png" alt="DataOps Operations Dashboard" width="760">

### SQL Mini Challenges

[Live project site](https://bmowville.github.io/sql-mini-challenges/) | [Repository](https://github.com/Bmowville/sql-mini-challenges)

40 runnable SQL analytics challenges with validation checks, learning paths, and browser-friendly challenge pages. The exercises cover cohorts, retention, window functions, revenue analysis, and data engineering SQL patterns.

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
