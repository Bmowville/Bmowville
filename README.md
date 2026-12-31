# Bryan Mowrey

I'm a senior data scientist and software engineer. I build and test predictive models, write software, and help other developers and data scientists review their work. I also use Lean and Rocq to check mathematical proofs.

[Portfolio](https://bmowville.github.io/) | [LinkedIn](https://www.linkedin.com/in/bryan-mowrey/)

## Formal mathematics

**[Lean 4 and Mathlib](https://github.com/Bmowville/lean-prediction-proofs)** - When is there only one best fit line? For a nonempty sample, the slope and intercept are unique exactly when the inputs aren't all the same. Even when several lines fit equally well, they agree at every input in the sample.

[Read the argument](https://github.com/Bmowville/lean-prediction-proofs/blob/main/Proof.md) | [Lean proof](https://github.com/Bmowville/lean-prediction-proofs/blob/main/PredictionProofs/LeastSquares.lean) | [Build history](https://github.com/Bmowville/lean-prediction-proofs/actions/workflows/proofs.yml)

**[Rocq (Coq)](https://github.com/Bmowville/rocq-proofs)** - A list can be sorted correctly and still reverse two records that have the same key. The proof checks that insertion sort keeps those records in their original order. The other files cover Euclid's algorithm and sums of consecutive numbers.

[Sorting proof](https://github.com/Bmowville/rocq-proofs/blob/main/StableSort.v) | [Euclid's algorithm](https://github.com/Bmowville/rocq-proofs/blob/main/Euclid.v) | [Sums](https://github.com/Bmowville/rocq-proofs/blob/main/Sums.v) | [Build history](https://github.com/Bmowville/rocq-proofs/actions/workflows/proofs.yml)

## Software and data

### CivicOps ML

[![Container release](https://github.com/Bmowville/civicops-ml/actions/workflows/container.yml/badge.svg?branch=main)](https://github.com/Bmowville/civicops-ml/actions/workflows/container.yml)
[![Latest release](https://img.shields.io/github/v/release/Bmowville/civicops-ml?display_name=tag&sort=semver&label=release)](https://github.com/Bmowville/civicops-ml/releases/latest)

CivicOps estimates which New York City 311 requests will take more than a week to close. In a test of 136,083 requests, 77.9% of the highest scoring tenth took longer than a week, compared with 19.6% overall. That group included 39.7% of all delays.

Even a perfect ranking would have missed at least 13,070 delays with that many review slots. The model missed 16,077. [The Lean proof](https://github.com/Bmowville/lean-prediction-proofs/blob/main/PredictionProofs/ReviewBudget.lean) checks the difference against the published counts and rounded rates.

[Read the results](https://github.com/Bmowville/civicops-ml/blob/main/docs/results.md) | [Source](https://github.com/Bmowville/civicops-ml) | [Model card](https://github.com/Bmowville/civicops-ml/blob/main/MODEL_CARD.md) | [Review console (sign-in required)](https://civicops-ml.vercel.app/)

<a href="https://github.com/Bmowville/civicops-ml/blob/main/docs/results.md"><img src="./assets/civicops-ml-showcase.svg" alt="CivicOps ML production architecture" width="100%"></a>

### DataOps Observability API

[![CI](https://github.com/Bmowville/dataops-observability-api/actions/workflows/ci.yml/badge.svg)](https://github.com/Bmowville/dataops-observability-api/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/Bmowville/dataops-observability-api?display_name=tag&sort=semver&label=release)](https://github.com/Bmowville/dataops-observability-api/releases/latest)

[Live dashboard](https://dataops-observability-api.vercel.app/dashboard) | [API documentation](https://dataops-observability-api.vercel.app/docs) | [Repository](https://github.com/Bmowville/dataops-observability-api) | [Latest release](https://github.com/Bmowville/dataops-observability-api/releases/latest)

The dashboard shows pipeline runs and data quality checks. It also pulls the latest builds straight from GitHub, so you can open a run and see which checks passed or failed.

<a href="https://dataops-observability-api.vercel.app/dashboard"><img src="./assets/dataops-observability-showcase.svg" alt="DataOps Observability API operations architecture" width="100%"></a>

### SQL Mini Challenges

[Live project site](https://bmowville.github.io/sql-mini-challenges/) | [Repository](https://github.com/Bmowville/sql-mini-challenges)

There are 40 problems with data, queries and tests. [Inventory stockout risk](https://bmowville.github.io/sql-mini-challenges/challenge.html?id=038_inventory_stockout_risk) is one place to start.

<a href="https://bmowville.github.io/sql-mini-challenges/"><img src="./assets/sql-mini-challenges-showcase.svg" alt="SQL Mini Challenges validated analytics practice" width="100%"></a>

## More projects

- [Data Engineering Lab](https://github.com/Bmowville/data-engineering-lab) reads public data, checks it and loads it into SQLite for analysis.
- [SignalBoard](https://github.com/Bmowville/flow) calculates task counts and scheduled focus time from saved workspace records. [Open the app](https://flow-azure-beta.vercel.app/)
- [Outpost Builder](https://github.com/Bmowville/outpostbuilder-godot) is a playable Godot prototype. Build generators, unlock an extractor and start mining. [Gameplay test](https://github.com/Bmowville/outpostbuilder-godot/blob/main/tests/gameplay.gd)
