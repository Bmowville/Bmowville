# Bryan Mowrey

[311 results](https://github.com/Bmowville/civicops-ml/blob/main/docs/results.md) | [Lean proof](https://github.com/Bmowville/lean-prediction-proofs/blob/main/PredictionProofs/ReviewBudget.lean) | [Rocq sorting proof](https://github.com/Bmowville/rocq-proofs/blob/main/StableSort.v) | [Run SQL](https://bmowville.github.io/sql-mini-challenges/challenge.html?id=038_inventory_stockout_risk)

## How many delays could a review team catch?

I tested [CivicOps ML](https://github.com/Bmowville/civicops-ml) on 136,083 New York City 311 requests. Of the 13,609 requests the model ranked highest, 77.9% took more than a week to close. Across the full sample, 19.6% took that long.

That left 16,077 delays outside the review list. Even a perfect ranking would have missed 13,070 with the same number of slots. [See the monthly results](https://bmowville.github.io/#work) or [check the calculation in Lean](https://github.com/Bmowville/lean-prediction-proofs/blob/main/PredictionProofs/ReviewBudget.lean).

## Formal mathematics

- [Lean 4 and Mathlib](https://github.com/Bmowville/lean-prediction-proofs) - When is the best fit line unique? [Explanation](https://github.com/Bmowville/lean-prediction-proofs/blob/main/Proof.md) | [Proof](https://github.com/Bmowville/lean-prediction-proofs/blob/main/PredictionProofs/LeastSquares.lean)
- [Rocq (Coq)](https://github.com/Bmowville/rocq-proofs) - [Stable sorting](https://github.com/Bmowville/rocq-proofs/blob/main/StableSort.v), [Euclid's algorithm](https://github.com/Bmowville/rocq-proofs/blob/main/Euclid.v) and [sums](https://github.com/Bmowville/rocq-proofs/blob/main/Sums.v).

## Try a project

- [Run a SQL query](https://bmowville.github.io/sql-mini-challenges/challenge.html?id=038_inventory_stockout_risk) to see which products could run out. [Browse all 40 challenges](https://bmowville.github.io/sql-mini-challenges/#challenge-finder).
- [Check the weather pipeline](https://dataops-observability-api.vercel.app/dashboard). [Data Engineering Lab](https://github.com/Bmowville/data-engineering-lab/actions/workflows/weather.yml) collects readings for four cities every six hours. [DataOps](https://github.com/Bmowville/dataops-observability-api) tracks the runs and data checks.
- [Open SignalBoard](https://flow-azure-beta.vercel.app/) to explore tasks and scheduled work in a shared demo. [Source](https://github.com/Bmowville/flow)
- [Play Outpost Builder](https://bmowville.github.io/outpostbuilder-godot/) with a keyboard and mouse. Build generators and mine the green patches. [Controls](https://github.com/Bmowville/outpostbuilder-godot#controls)

<details>
<summary>Project diagrams, code and build history</summary>

[Model details](https://github.com/Bmowville/civicops-ml/blob/main/MODEL_CARD.md) | [Review console (sign-in required)](https://civicops-ml.vercel.app/) | [DataOps API](https://dataops-observability-api.vercel.app/docs) | [SQL source](https://github.com/Bmowville/sql-mini-challenges)

[Lean builds](https://github.com/Bmowville/lean-prediction-proofs/actions/workflows/proofs.yml) | [Rocq builds](https://github.com/Bmowville/rocq-proofs/actions/workflows/proofs.yml) | [Gameplay tests](https://github.com/Bmowville/outpostbuilder-godot/actions/workflows/game.yml)

[![Container release](https://github.com/Bmowville/civicops-ml/actions/workflows/container.yml/badge.svg?branch=main)](https://github.com/Bmowville/civicops-ml/actions/workflows/container.yml)

[![Latest release](https://img.shields.io/github/v/release/Bmowville/civicops-ml?display_name=tag&sort=semver&label=release)](https://github.com/Bmowville/civicops-ml/releases/latest)

<a href="https://github.com/Bmowville/civicops-ml/blob/main/docs/results.md"><img src="./assets/civicops-ml-showcase.svg" alt="CivicOps ML production architecture" width="100%"></a>

[![CI](https://github.com/Bmowville/dataops-observability-api/actions/workflows/ci.yml/badge.svg)](https://github.com/Bmowville/dataops-observability-api/actions/workflows/ci.yml)

[![Latest release](https://img.shields.io/github/v/release/Bmowville/dataops-observability-api?display_name=tag&sort=semver&label=release)](https://github.com/Bmowville/dataops-observability-api/releases/latest)

<a href="https://dataops-observability-api.vercel.app/dashboard"><img src="./assets/dataops-observability-showcase.svg" alt="DataOps Observability API operations architecture" width="100%"></a>

<a href="https://bmowville.github.io/sql-mini-challenges/"><img src="./assets/sql-mini-challenges-showcase.svg" alt="SQL Mini Challenges validated analytics practice" width="100%"></a>

</details>

[Portfolio](https://bmowville.github.io/) | [LinkedIn](https://www.linkedin.com/in/bryan-mowrey/)
