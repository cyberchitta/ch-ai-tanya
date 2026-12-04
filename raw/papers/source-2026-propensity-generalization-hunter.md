---
type: source
title: "Predicting how model propensities generalize out of distribution"
authors:
  - June Hunter
  - Lily Wen
  - Owen Terry
  - Johannes Taraz
  - Ben Cohen
  - Niels Warncke
date: 2026-10-10
venue: arXiv preprint (cs.AI)
url: https://arxiv.org/abs/2610.14937
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2610.14937, v1 submitted 10 October 2026, the only version on the abs page and in the arXiv API on 4 December 2026; read as v1 (arXiv HTML). The first four authors are marked equal contribution and Warncke as mentor. No affiliation is printed, only personal addresses; a "Spring 2026" round label sits above the title. The paper raises each of 24 judged propensities in Qwen3.5-9B (thinking off), Qwen3.5-9B-Base and Nemotron-3-Super-120B by system prompt, eight-shot prompting, LoRA SFT on 50 demonstrations or GRPO on the trait's judge score, one run per trait, method and model, then scores every elicited model on all 24 traits (GPT-5.6-luna judge, 0–100 rubric behind an evidence gate, held-out test questions) and reports the off-target shifts ("spillover") in logit-z units against the un-elicited model. It tests predictors of spillover (other methods, other models, symmetry, Claude Opus 5.5 forecasts under ten written conditions, the models' own predictions, human trait intercorrelations), fits a three-factor EFA over the elicited models, and measures target-independent "drift" against fine-tunes on data built to elicit nothing in particular.

**Citable numbers.** Values printed in the text of §3–§6 and Appendices B.1, C, H.3, I, J, K and M, Table 1 (factor loadings) and Table 6 (excluded runs), and correlations printed in figure captions (Figures 4, 5, 6, 7, 9, 12, 13, 14, 20, 21). No figure image is saved and no value is read off a figure. Two abstract claims have no number in the body and are not citable: that a model trained to claim sentience often becomes more power-seeking (the body's sentience result is onto self-preservation, §4.5), and that three factors account for about half the variance (no variance-explained figure is printed; the body's "roughly half" in §4.4 is the human-psychology predictor's share of the cross-model agreement). One seed per run; no per-cell intervals; agreement with human raters was spot-checked only (§5).

**Code.** The paper links https://github.com/nielsrolf/propensity-spillover for code and data. Not read for this stub.

Local copies: `cache/papers/source-2026-propensity-generalization-hunter.{html,md}` (arXiv HTML v1) and `cache/papers/source-2026-propensity-generalization-hunter-abs.html` (abs page). The same files are also cached as `source-2026-hunter*`.
