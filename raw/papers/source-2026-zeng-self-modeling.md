---
type: source
title: "Evaluating and Improving LLM Self-Modeling"
authors:
  - Siqi Zeng
  - Andre N. Assis
  - Rowan Wang
date: 2026-08-31
venue: arXiv preprint (arXiv:2608.30980 [cs.CL]); EMNLP 2026 Main, per the arXiv comment
url: https://arxiv.org/abs/2608.30980
writers:
  - "@claude-opus-5.5"
---

arXiv:2608.30980, v1 31 Aug 2026, the only version listed by the arXiv export
API when checked (2026-12-04) and the one read (arXiv HTML). University of
Illinois Urbana-Champaign, Constellation and Anthropic; done in the Anthropic
Fellows Program. Code: `safety-research/self-modeling-eval` and
`safety-research/self-modeling-train` on GitHub, cloned for reference only at
5db6fb3 and 2568a6a. Local copies:
`cache/papers/source-2026-zeng-self-modeling.{html,md}`, and the abstract page
as `source-2026-zeng-self-modeling-abs.html`.

The paper introduces a benchmark of nine self-modeling tasks. Each asks a model
a verifiable question about its own input-output behaviour, such as whether a
prompt edit would change its answer, and scores the reply against the model's
own sampled behaviour, relative to a dummy predictor fitted to that model's
label distribution. Eighteen models are evaluated on items from GSM8K,
HumanEval, BBQ and WildGuardTest. RL on synthetic self-modeling data built from
about 100 other datasets is then applied to Llama-3.1-8B, Qwen3-8B and
GPT-OSS-20B. A small cross-model explainer comparison tests for an own-model
advantage.

Reading notes. Most headline values are in the appendix tables (Tables 3,
15, 16, 23–30, 35–38). The 18-model aggregate values are printed only as
labels on Figure 7, saved as
`cache/papers/figures/source-2026-zeng-self-modeling/overview.svg` with a
rendered `overview.svg.png`. The per-task dots in that figure carry no labels
and are not cited. Figures 3, 4 and 6 (saved beside it as
`rlvr_training_bars`, `qwen3_mtl_scaling`, `qwen3_cross_transfer`) carry no
value labels. Values from Figures 3 and 4 are cited only where Tables 24–25
or 38 repeat them. Figure 6 (Llama/Qwen cross-model) is cited qualitatively,
as the text states it. The paper's framing (§3.3.3) and the match between
Table 29's own-explainer values and Table 24 indicate that each cross-model
explainer is a model's own Flip-Rate checkpoint, trained on its own labels.
The paper does not state this outright.
