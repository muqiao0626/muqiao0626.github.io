Three generations of a self-improving research loop — public evidence
Prepared 2026-12-01. Study: rsi-selfdiag-v1 / synthetic-ctrl-v4.

This is a reviewed projection of saved synthetic measurements from one exploratory
lineage, three completed generations (0–2), and twelve already-inspected evaluation
tasks. No new simulation, model call or holdout evaluation was run for this release.

Files and download addresses
All addresses are public; no private repository access is required.

protocol.txt — Study design, source identities and methodological qualifications.
https://muqiao0626.github.io/assets/research-loop-v1/protocol.txt

efficiency.json — Geometric-mean eta, descriptive 95% intervals and paired hand-built comparison.
https://muqiao0626.github.io/assets/research-loop-v1/efficiency.json

scores.csv — 60 saved scoring rows: five procedures across twelve tasks.
https://muqiao0626.github.io/assets/research-loop-v1/scores.csv

decomposition.csv — 420 saved rows covering seven scoring conditions.
https://muqiao0626.github.io/assets/research-loop-v1/decomposition.csv

comparisons.csv — Paired log-cost comparisons and 95% task-bootstrap intervals.
https://muqiao0626.github.io/assets/research-loop-v1/comparisons.csv

task-gains.csv — Per-task control-cost gains.
https://muqiao0626.github.io/assets/research-loop-v1/task-gains.csv

generations.json — Accepted source identities and development/validation decisions.
https://muqiao0626.github.io/assets/research-loop-v1/generations.json

usage.csv — Per-procedure calls, tokens and development rollouts.
https://muqiao0626.github.io/assets/research-loop-v1/usage.csv

safety.csv — Scoring diagnostics.
https://muqiao0626.github.io/assets/research-loop-v1/safety.csv

generation-gains.png — Two-panel diagnostic figure.
https://muqiao0626.github.io/assets/research-loop-v1/generation-gains.png

generation-plot-data.csv — Exact plotted data.
https://muqiao0626.github.io/assets/research-loop-v1/generation-plot-data.csv

reproduce-statistics.txt — Standalone Python 3.13 / NumPy 2.3.5 saved-data analysis.
https://muqiao0626.github.io/assets/research-loop-v1/reproduce-statistics.txt

manifest.json — SHA-256 hashes of this guide and the supporting files.
https://muqiao0626.github.io/assets/research-loop-v1/manifest.json

Reproduction
Download scores.csv, decomposition.csv and reproduce-statistics.txt to one directory.
With Python 3.13 and NumPy 2.3.5 already installed, run:
  python3.13 reproduce-statistics.txt > reproduced.json
This reads CSVs only. It does not generate tasks or call a provider. Bootstrap:
10,000 paired task resamples, numpy default_rng seed 4300, percentile 95% intervals.
Eta intervals are descriptive presentation added after inspection; the registered
primary endpoint remains mean log(starting-loop cost / generation-2 cost).

Interpretation
One lineage and one controller search per version/task; task-bootstrap intervals do
not measure variability between independent lineages or repeated model searches.
The reference controller is not a proven optimum; eta can exceed 1. Later incremental
gains remain uncertain. The scores-only arm was not run. The scope was selected in
light of observed validation results and available allocation.
Four starting-loop controllers failed because an interface was unavailable; all tasks
remain included. Three starting-loop tasks have nonzero unsafe penalties. The other
selected controllers have no recorded failures/unsafe penalties in these trials only.
Shared configured allowances are not matched actual compute. Ten of sixty runs
crossed the 600,000-token stopping threshold (maximum 643,974). Early generations
retried refusals; generation 2 and every held-out comparison version counted them
without resampling. Retained totals are not complete lifetime usage. Failed/uncertain
attempts are preserved in private audit records; their token usage is incomplete.

Provenance limits
Recorded model: claude-opus-5-5; high controller-writing / xhigh loop-writing effort.
These are service labels, not an independent provider-identity certificate. The study
recorded Python 3.13.15; analysis here used Python 3.13.1 and NumPy 2.3.5. The historical
NumPy version was not recorded. Hash and saved-statistic verification is not a replay
of model generation or independent host-isolation certification. Raw conversations,
credentials, operational ledgers and live-service code are not included.
