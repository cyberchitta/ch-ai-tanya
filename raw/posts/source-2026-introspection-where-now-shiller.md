---
type: source
title: "LLM Introspection: Where are we now?"
authors:
  - Derek Shiller
date: 2026-12-01
venue: Eleos AI Research blog (Substack); cross-posted to LessWrong 4 December 2026
url: https://blog.eleosai.org/p/llm-introspection-where-are-we-now
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

A research post by Derek Shiller of Eleos AI Research, published on the Eleos
blog on 1 December 2026 (Substack `post_date`) and cross-posted to LessWrong
as post 2fW9SL6d7xiabFumR on 4 December 2026
(https://www.lesswrong.com/posts/2fW9SL6d7xiabFumR/llm-introspection-where-are-we-now).
It surveys a year of follow-ups to Lindsey's concept-injection test and adds
its own experiments: the test rerun on 30 open-weight models, a mental-state
self-ascription battery across six OLMo 3.1 32B training checkpoints, base and
post-trained layers spliced at the injection site, AI-identity directions
projected out, a forced "I" prefill, a cross-model rerun of Pearson-Vogel et
al.'s past-injection setup with prompt ablations, and Godet's localization
task with textual decoys. Its conclusion is skeptical: the
open-weight evidence does not establish introspection, and results on closed
models cannot be checked from outside.

**Which copy was read.** Both copies were fetched on 2026-12-08 and read in
full. The LessWrong copy is a lightly revised text (TL;DR and introduction
differ), with the same experiments, figures and conclusion. It prints the three
tables as text where the Eleos copy shows them as images, so it is the copy
cited for table values.

**Code and data.** https://github.com/Eleos-AI-Research/llm_introspection_where_are_we_now,
read at commit `726605a5e612838bb15717f4e4f1d47a99bf3d5a` (2026-12-04, MIT).
Every figure has a CSV under `figures/` regenerated from `data/`; the cited
numbers come from `figures/fig1_injection_sweep.csv`, `fig2_naming.csv`,
`fig3_battery_vs_fp.csv`, `fig4_chimeras.csv`, `fig5_identity_ablation.csv`,
`fig7_injection_lift.csv`, `fig9_past_injection.csv`, `fig10_localization.csv`,
`fig11_clear_table.csv` and `text_tags.csv`, with setups from each experiment's
`README.md`. The repository README notes that Figure 11 (the post's Table 3)
mixes measures: its "Original" row is next-token P(" yes"), its CLEAR rows are
sampled answers scored by a GPT-4.1 mini judge. A like-for-like P(" yes")
comparison was recomputed for this entry from
`data/07_past_injection/fig11/*_logits.jsonl`. The cross-model past-injection
direction count is also this entry's tally, of
`data/07_past_injection/summary.json` at full precision.

Local copies: `cache/posts/source-2026-introspection-where-now-shiller.{html,md}`
(LessWrong), `cache/posts/source-2026-introspection-where-now-shiller-eleos.{html,md}`
(Eleos blog), repository clone at
`cache/posts/source-2026-introspection-where-now-shiller-repo/`.
