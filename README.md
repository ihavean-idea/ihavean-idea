# Ranveer Hajari

I study Computer Science and Artificial Intelligence at IIIT Lucknow. I build tools for automated software repair and time series forecasting. In both, I’m interested in how to tell when a model’s answer is worth trusting.

## Selected projects

### [RepoPilot](https://github.com/ihavean-idea/RepoPilot) · Python, Ollama

RepoPilot traces failing Python tests, proposes small edits, and reruns the tests in a temporary copy of the project. You can inspect the diff and see why the agent rejected other attempts.

[Replay a passing patch](https://repopilot-aii.vercel.app/#replay/84774/1) · [See why a patch was withheld](https://repopilot-aii.vercel.app/#replay/51860/4) · [Compare local models](https://repopilot-aii.vercel.app/#bench)

### [TrafficCast](https://github.com/ihavean-idea/trafficcast) · JavaScript, time series forecasting

TrafficCast forecasts seven days of traffic from Wikipedia pageviews or a local CSV. It trains four methods in the browser and tests them on past weeks.

Across 36 article-periods, ridge regression beat the weekly baseline 33 times. Boosted trees had the lowest mean absolute error overall. The dashboard lets you explore how those rankings change from one article to another.

[Try TrafficCast](https://trafficcast-ml.vercel.app/) · [Reproduce the benchmark](https://github.com/ihavean-idea/trafficcast#reproduce-the-benchmark)

## Open source

[My pull request to sktime](https://github.com/sktime/sktime/pull/12541) proposes computing SAX breakpoints directly with SciPy’s standard normal quantile function, preserving the probability grid and binning logic.
