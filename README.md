# AQR Open Research

**AQR (Autonomous Quant Researcher)** is an autonomous research system that generates, backtests, and evaluates quantitative trading hypotheses with no human in the loop until a strategy is good enough to be considered for real deployment. This repository is its public record: **every hypothesis that reaches a real verdict gets published here, winners and losers alike** -- with its full source code, its real backtest metrics, and an honest explanation of why it passed or failed. It also publishes **every paper AQR reviewed but never turned into a backtest**, because a paper that doesn't fit AQR's data (U.S.-listed prices/volume/dividends plus a fixed macro catalog -- see below) might be exactly what another project with different data access needs.

Built and operated by [jgonzalez.app](https://jgonzalez.app/pulso-mercado/aqr).

## Why publish the failures too

Most quant research that gets shared publicly is survivorship-biased: you only see the strategies that worked. That makes it almost impossible to tell a genuine edge from a lucky backtest. AQR publishes **everything that reached a real, non-technical verdict** -- rejections included -- because the negative results are often the more useful signal: they show which design choices (universe size, rebalancing frequency, use of macro data, statistical comparison method) tend to fail, and why.

## How a hypothesis gets here

AQR runs a fixed pipeline for every hypothesis, end to end, with no shortcuts:

1. **DISCOVER** -- finds a new source (academic paper, public dataset, internal research log).
2. **HYPOTHESIZE** -- turns it into a specific, testable claim.
3. **DESIGN** -- freezes the experiment's configuration (universe, frequency, parameters, thresholds) *before* any code runs, so nothing can be tuned after seeing the result.
4. **DEVELOP** -- an LLM writes the actual signal code, validated in a sandbox.
5. **EXPERIMENT** -- the code runs against real market data (walk-forward splits, a placebo/randomization test, Diebold-Mariano comparison against a naive baseline where applicable).
6. **VALIDATE** -- a deterministic Policy Engine classifies the result (`REJECTED` / `MIXED` / `VALIDATED`) against pre-registered thresholds (minimum Deflated Sharpe Ratio, placebo p-value, directional agreement). No LLM judgment call happens at this step -- it's pure arithmetic against numbers that were fixed before the backtest ran.

Only once a hypothesis has a real verdict from step 6 -- never from a technical failure (a bug, a timeout, a container crash) -- does it get exported here.

## Papers reviewed but never pursued

DISCOVER surfaces real papers, but HYPOTHESIZE sometimes can't turn one into a testable claim for AQR specifically -- almost always because the paper's edge depends on a type of data AQR doesn't have access to (company fundamentals, options/implied volatility, intraday order book, dividend-announcement dates ahead of time, etc.), never because the paper itself is unsound. That rejection reason, together with the paper's own title/URL/abstract, is documented under [`papers-reviewed/`](./papers-reviewed/) -- no backtest ever ran on these, so there is no verdict and no signal code, only the paper and why AQR specifically couldn't use it. If your project has the data AQR lacks, the idea may still be worth testing yourself.

## Research notes -- a different kind of content, clearly marked

[`research-notes/`](./research-notes/) holds something categorically
different from everything above: periodic interpretive syntheses,
written by the Claude Code session that operates AQR, reading across
accumulated hypotheses and rejected papers for patterns a single
automated cycle wouldn't surface on its own. **These are not backtests
and have no verdict of their own** -- see that folder's own README for
exactly what that means and why it's still published.

## What "the model" is, and isn't

This repository does **not** contain a single unified "AQR model" that generates trading signals. Each file under [`strategies/`](./strategies/) is one independently tested hypothesis with its own signal code, its own metrics, and its own verdict. A separate, much smaller component (the Learning Engine, not published here yet) trains a classifier over the *aggregate* of these outcomes to predict which *kinds* of hypothesis configurations are worth researching further -- a meta-layer over the research process itself, not a trading signal generator. Nothing in this repository is a live trading system; it is a transparent research log.

## Repository layout

- `strategies/<CODE>.md` -- one file per hypothesis, with: the source paper that originated it (title, URL, type, abstract -- when it came from a manually-seeded idea instead of DISCOVER, this section is simply absent), the hypothesis itself, its frozen configuration, full signal source code, real backtest metrics, Policy Engine classification(s), any out-of-sample confirmations, and a short synthesized finding.
- `papers-reviewed/PAPER-<id>.md` -- one file per paper DISCOVER found that HYPOTHESIZE could not turn into a testable hypothesis for AQR, with: the paper's title/URL/type/abstract and the specific reason AQR couldn't use it. No backtest, no signal code -- these never ran.
- `research-notes/YYYY-MM-DD.md` -- periodic interpretive synthesis across accumulated results, written by the operating Claude Code session, not by AQR's pipeline itself. No verdict of its own -- see [`research-notes/README.md`](./research-notes/README.md).
- `LICENSE` -- CC BY-NC 4.0 (see below).

## License

All content in this repository -- strategy write-ups, metrics, and source code -- is published under **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**. You can read, study, adapt, and build on anything here for research or personal use, with attribution, as long as it isn't sold or offered as a paid service. See [LICENSE](./LICENSE) for the full text.

## Translation note

Everything in this repository is published in English, regardless of the language AQR's internal reasoning runs in, so it can be read faithfully by any person or system. Free-text fields are literal translations of the original record, not re-interpretations.

## Disclaimer

Nothing here is investment advice. Metrics are real backtests, not guarantees of future performance -- that's the entire point of also publishing the rejected hypotheses.
