# Ranveer Hajari

I study Computer Science and Artificial Intelligence at IIIT Lucknow. I build tools for automated software repair and time series forecasting. In both, I’m interested in how to tell when a model’s answer is worth trusting.

**[Portfolio](https://ranveer-hajari.vercel.app)** · **[Resume (PDF)](./Ranveer_Hajari_Resume.pdf)** · [Portfolio source](https://github.com/ihavean-idea/portfolio) · [LinkedIn](https://www.linkedin.com/in/ranveer-hajari/) · [Codeforces (1282)](https://codeforces.com/profile/ranveerhajari) · [CodeChef (1543)](https://www.codechef.com/users/ranveer_hajari)

## Selected projects

### [RepoPilot](https://github.com/ihavean-idea/RepoPilot) · Python, Pyodide, Ollama

RepoPilot traces failing Python tests, proposes AST-bounded edits, and reruns the tests in a temporary copy or in-browser Pyodide worker. You can inspect the diff and see why the agent rejected other attempts.

On a 20-case CPython development suite (17 reproduced failures), rules-first routing eliminated wasted model calls on settled cases (`v3`: `10/17` rule fixes, `0/7` live `qwen3.5:9b` wins). The `v4` release candidate fixed callee-scope routing and reached `14/17` rule fixes (`2.1×` faster live hybrid at `403.7s`), plus `5/7` on a separate held-out suite (`0` model calls).

[Replay a passing patch](https://repopilot-aii.vercel.app/#replay/84774/1) · [See why a patch was withheld](https://repopilot-aii.vercel.app/#replay/51860/4) · [Run benchmarks](https://repopilot-aii.vercel.app/#bench) · [Verified report](https://github.com/ihavean-idea/RepoPilot/blob/main/benchmarks/HYBRID-V3-AND-V4.md)

### [TrafficCast](https://github.com/ihavean-idea/trafficcast) · JavaScript, time series forecasting

TrafficCast forecasts seven days of traffic from Wikipedia pageviews or a local CSV. It trains four methods in the browser and tests them on past weeks.

Across 36 article-periods, ridge regression beat the weekly baseline 33 times. Boosted trees had the lowest mean absolute error overall. The dashboard lets you explore how those rankings change from one article to another.

[Try TrafficCast](https://trafficcast-ml.vercel.app/) · [Reproduce the benchmark](https://github.com/ihavean-idea/trafficcast#reproduce-the-benchmark)

## Open source

- [`sktime` #12653](https://github.com/sktime/sktime/pull/12653) *(open)* — Supports callable column selectors (such as `make_column_selector`) in `ColumnEnsembleTransformer` (fixes #3787).
- [`sktime` #12605](https://github.com/sktime/sktime/pull/12605) *(open)* — Preserves same-class estimators passed to `BaseBenchmark` as a list.
- [`sktime` #12541](https://github.com/sktime/sktime/pull/12541) *(open)* — Proposes computing SAX breakpoints directly with SciPy’s standard normal quantile function, preserving the probability grid and binning logic.
- [`rasbt/mlxtend` #1369](https://github.com/rasbt/mlxtend/pull/1369) *(open)* — Avoids integer overflow in permutation R² residuals.
- [`rasbt/mlxtend` #1368](https://github.com/rasbt/mlxtend/pull/1368) *(open)* — Computes binary F1 directly from confusion matrix counts.
- [`lvlanson/VeQ` #95 branch](https://github.com/ihavean-idea/VeQ/tree/fix/euclidean-nan-gradient) *(fork branch)* — Fixes `nan` gradient in `EuclideanDistance` at zero distance with double-`torch.where` guard and tests.
