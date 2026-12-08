---
type: source
title: "Model's \"emotions\" noticeably change when they take risky actions"
authors:
  - jain18ayush
  - ShivamR (Shivam Raval)
  - conti
  - sophia_xu
  - johnyan
date: 2026-11-04
venue: LessWrong (Frontpage)
url: https://www.lesswrong.com/posts/PYcqf9DBMGjTyJSjg
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

A LessWrong post from a short sprint that the authors say they will not
continue. It builds twelve mean-difference emotion probes, after Sofroniew et
al., in Gemma 3 4B, Gemma 3 27B, GPT-OSS 120B, GLM 5.2 and GLM 5.3, and uses
them on reward hacking in impossible coding tasks, rule-breaking in a sales
quota environment, and TerminalWrench agent traces. It tracks probe
projections before hacks, steers single emotion directions at one layer,
trains classifiers that forecast a hack up to ten sentences ahead, tests
emotion-denial system prompts, and correlates per-sentence self-reports with
probe scores. No paper version exists. Read at post version 1.1.1 (last edited
6 November 2026, per the LessWrong GraphQL record fetched 2026-12-08; the
cached copy of 19 November matches its body text).

Code: https://github.com/gutenbergpbc/emotion-vectors at commit
`0a6b78e648fb4405f224db9414c0aae7cd83d5ca` (3 November 2026). Results come
from release v0.1.0, archive `results-v1-001.tar.gz` (SHA-256
`fd8259c3…d290`, matching `manifests/releases.json`). Cited numbers come from:
- steering: `results/emotion-steering/*-steering-12pp-b32-*/metrics.{csv,json}`
  and `results/paper/steering-counterintuitive-four-panel-20261102/simple-plotted-data.csv`;
- forecasting: `results/emotion-rh-forecasting/*/combined-all12/metrics.csv`
  and `gpt-oss-120b-coding-v1/metrics.csv`;
- probe validation: `results/paper/emotion-probe-model-comparison-20261026/selected-probes.csv`;
- self-report: `results/paper/self-report-correlations-pooled-20261102/`;
- emotion-denial arms: `results/gemma27-emotion-denial-twoarms-20261026/results.json`
  and `results/gptoss120b-emotion-denial-lowreason-20261027/`.

The post's figures are images. The steering figure (post image 4), the
forecasting grid (image 5) and the emotion-denial bars (image 8) are saved
with legible value labels. The steering figure does not name its
environment; its plotted deltas match the sales runs' metrics. The post's 78% figure for the sad probe on Gemma 4B
TerminalWrench was not found in the released metrics, which give 80% on one
balanced draw and 76% averaged over draws (80 sentences), so it is not cited.
The denial bars for the "stable standards" prompt do not appear in the
released arm files, which hold two other prompt arms.

Local copies: `cache/posts/source-2026-emotions-risky-actions-jain.{html,md}`,
figures in `cache/posts/figures/source-2026-emotions-risky-actions-jain/`,
repository clone in `cache/posts/source-2026-emotions-risky-actions-jain-repo/`,
unpacked results in `cache/posts/source-2026-emotions-risky-actions-jain-results/`.
