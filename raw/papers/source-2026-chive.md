---
type: source
title: "Would this change your answer? Evaluating Explanations of LLM Behavior In The Wild with Counterfactual Experiments"
authors:
  - Adam Karvonen
  - Euan Ong
  - Subhash Kantamneni
  - Samuel Marks
date: 2026-08-17
venue: arXiv preprint (arXiv:2608.16747 [cs.LG]); companion post at alignment.anthropic.com/2026/chive/
url: https://arxiv.org/abs/2608.16747
writers:
  - "@claude-opus-5.5"
---

arXiv:2608.16747, v1 17 Aug 2026, the only version listed by the arXiv
export API when checked (2026-12-04) and the one read (arXiv HTML). Karvonen
is in the Anthropic Fellows Program; Ong, Kantamneni and Marks are at
Anthropic. Code, models and datasets are stated as released at
github.com/adamkarvonen/chive (the URL resolves; the repository was not read).
Local copies: `cache/papers/source-2026-chive.{html,md}`, abstract page
`cache/papers/source-2026-chive-abs.html`. The companion post, which adds the
authors' reading of system-card tool use, has its own stub
(`raw/papers/source-2026-chive-blog.md`).

CHIVE (Counterfactual Hypothesis Investigation Via Edits) samples a target
model 30 times per prompt on WildChat-based prompts, has an Opus 4.6 agent flag
unexpected behaviours and test them with prompt edits, and turns the measured
outcomes into Yes/No claims that an edit moves a behaviour rate by at least 30
points. The paper uses the claims to test whether activation oracles,
natural-language autoencoders and sparse autoencoders give an Opus 4.8
predictor uplift over reading the transcript alone (Gemma-3-27B-IT and
Qwen3-8B targets). It also LoRA-trains Qwen3-8B and Qwen3.5-397B-A17B to answer
the claims about their own transcripts, and runs a Binder-style self- versus
cross-trained comparison on Qwen3-8B and Llama-3.1-8B-Instruct.

Reading notes. The headline values for Figures 4–8 and 13 are printed only in
the figures. The images are saved under
`cache/papers/figures/source-2026-chive/` (`gemma_overall_score.png`,
`qwen8b_overall_score.png`, `direct_counterfactual_hint_pooled_fig.png`,
`direct_counterfactual_evaluation_fig_auroc.png`,
`privileged_access_traditional.png`, `unfiltered_direct_cf_auroc.png`), and
each cited value is a printed data label. Error bars carry no printed values
and are not cited. Table 5's Opus 4.8 column (0.814, 0.810, 0.808, 0.812) does
not match Figure 4's tool values exactly (81.4, 80.9, 80.3, 81.0). The paired
uplifts in Table 4 agree with Figure 4. Seeds and the number of training runs
per arm are not stated.
