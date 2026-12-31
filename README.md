# Bryan Mowrey

I use Python and SQL quite a bit. I've also been writing proofs in [Lean](https://github.com/Bmowville/lean-prediction-proofs) and [Rocq (Coq)](https://github.com/Bmowville/rocq-proofs).

## New York City 311 requests

I wanted to see how well I could predict which [311 requests](https://github.com/Bmowville/civicops-ml) would take more than a week to close. The model only used information available when the request came in.

I tested it on 136,083 requests. If you only look at the top 10%, that's 13,609 requests to review. There were 26,679 delays, so even a perfect model would miss at least 13,070 of them. Mine missed 16,077.

[See the results](https://github.com/Bmowville/civicops-ml/blob/main/docs/results.md) or [check the numbers in Lean](https://github.com/Bmowville/lean-prediction-proofs/blob/main/PredictionProofs/ReviewBudget.lean).

## A few other projects

- I used flight delays to explain [when there's only one best fit line](https://github.com/Bmowville/lean-prediction-proofs/blob/main/Proof.md). In Rocq, I [checked what happens when two records tie](https://github.com/Bmowville/rocq-proofs/blob/main/StableSort.v) during a sort.
- You can [try 40 SQL problems](https://bmowville.github.io/sql-mini-challenges/#challenge-finder) in your browser. The [inventory problem](https://bmowville.github.io/sql-mini-challenges/challenge.html?id=038_inventory_stockout_risk) uses a week of sales to see which products are running low.
- My [weather job](https://github.com/Bmowville/data-engineering-lab/actions/workflows/weather.yml) collects readings from four cities every six hours. [DataOps](https://dataops-observability-api.vercel.app/dashboard) shows whether the job ran and which checks passed.
- [SignalBoard](https://flow-azure-beta.vercel.app/) keeps track of tasks and time set aside for them. The demo is shared.
- I also built [Outpost Builder](https://bmowville.github.io/outpostbuilder-godot/) in Godot. You'll need a keyboard and mouse. [Here are the controls](https://github.com/Bmowville/outpostbuilder-godot#controls).

[Portfolio](https://bmowville.github.io/) | [LinkedIn](https://www.linkedin.com/in/bryan-mowrey/)

<details>
<summary>Diagrams, code and test results</summary>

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
