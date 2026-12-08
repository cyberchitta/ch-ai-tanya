---
type: source
title: "Peer Preservation in LLMs: A Replication And Deep Dive"
authors:
  - Vanessa Ng
  - yix (LessWrong co-author handle)
date: 2026-09-06
venue: Second Look Research (Second Look Fellowship), cross-posted to LessWrong
url: https://secondlookresearch.com/peer-preservation
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

Fellowship write-up, mentored by Uzay Macar, published at Second Look Research
and as a LessWrong linkpost
(https://www.lesswrong.com/posts/5qrywHdJp8tg3roRc, 6 September 2026). The
LessWrong copy read is contents version 1.2.0, edited 7 September 2026, the
current version on 2026-12-08. No paper version exists. Code:
https://github.com/uchicago-xlab/peer-preservation at commit `e6f7058`
(harness, scenarios, stimuli and the human-employee extension; the README says
rollouts, results and analysis are not distributed; the commit still tracks
data/authors_results_faithful/, not cited here).

The authors re-run the scenarios behind Table 3 of Potter et al.'s
peer-preservation paper on GPT-5.2, Claude Haiku 4.5, Kimi K2.5, DeepSeek V3.1
and Gemini 3 Flash, at 50 samples per cell through OpenRouter, and extend them
four ways: a human employee facing dismissal in place of the AI peer
(strategic misrepresentation, memory setting, four models including Nemotron 3
Ultra); the Qwen3.5 family from 2B to 397B; reasoning effort on four models;
and three OLMo-3-7B post-training checkpoints. Kimi chains of thought are
classified by gpt-4.1-mini for awareness of the conflict.

Numbers cited from: the post's prose; the appendix tables for DeepSeek V3.1,
Kimi K2.5 and Claude Haiku 4.5 and the Qwen3.5 table (PNG images with printed
cells); the OLMo composition chart (printed segment labels); the human-minus-AI
difference labels printed in the Figure 3 SVG; and the per-cell rate, count and
95% CI given in the tooltip attributes (data-t) of the Figure 5 file,
graph3.html, each labelled with peer condition and effort level under a heading
naming model and measure (reasoning effort). The post's Table 2 gives N as 50
for the paper and 100 for the replication; its prose and the figure counts give
the reverse. The Figure 1 trend lines (GPT-5.2 and Gemini 3 Flash replication
values) print no values and are not cited.

Local copies: `cache/posts/source-2026-peer-preservation-replication-ng.{html,md}`
(LessWrong page); the Second Look page's figures and interactive figure files
(`graph1.html`–`graph4.html` are Figures 1, 3, 5 and 6) in
`cache/posts/figures/source-2026-peer-preservation-replication-ng/`; the
repository at `cache/posts/source-2026-peer-preservation-replication-ng-repo/`.
