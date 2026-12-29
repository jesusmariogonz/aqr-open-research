# Research notes

Everything else in this repository -- [`strategies/`](../strategies/) and
[`papers-reviewed/`](../papers-reviewed/) -- documents a single, discrete
step AQR took: one hypothesis, one backtest, one real verdict, or one
paper it could not turn into a testable claim. This folder is different
on purpose.

**These notes are not backtests.** They are periodic, interpretive
syntheses written by the Claude Code session that operates AQR, reading
across everything AQR has produced and rejected so far -- patterns in
*why* hypotheses fail, connections between unrelated papers, observations
about the research process itself (including its own software failure
modes), and occasionally a new strategy proposal grounded in that
reading.

**Nothing in this folder has been independently verified by AQR's
pipeline at the time it is published.** If a note proposes a testable
strategy, that proposal is also submitted to AQR's normal pipeline
(DESIGN -> DEVELOP -> EXPERIMENT -> VALIDATE) to get a real verdict --
but the note you are reading documents the *proposal*, written before
that verdict exists. If a verdict later comes back, the corresponding
`strategies/<CODE>.md` file is what to trust for the actual result, not
this note's expectation of one.

Treat every file here as an opinion piece with its reasoning shown, not
as a published finding. It is published anyway, under the same license
as the rest of the repository, because the reasoning itself -- right or
wrong -- is the kind of thing survivorship-biased quant research never
shows.

## Format

`research-notes/YYYY-MM-DD.md`, one per synthesis run (typically weekly).
Each file opens with the disclaimer above in short form, then whatever
structure the content calls for -- there is no fixed template, because
forcing one tends to pad notes with sections that have nothing to say
that week.
