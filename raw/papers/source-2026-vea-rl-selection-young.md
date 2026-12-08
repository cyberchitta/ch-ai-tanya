---
type: source
title: "How Does Reinforcement Learning Select for Model Cognition? A Case Study of Verbalised Evaluation Awareness in Olmo 3"
authors:
  - Edward James Young
  - Cam Tice
  - Nathalie Kirch
  - Kyle O'Brien
  - David Demitri Africa
  - Puria Radmard
date: 2026-12-01
venue: arXiv preprint (cs.AI)
url: https://arxiv.org/abs/2612.02221
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2612.02221, v1 only (1 December 2026, read; the export API listed no
later version on 2026-12-08). Geodesic Research, with Africa at Resolution.
Licence CC BY 4.0. LoRA adapters for the authors' RL runs and the rollout data
are released on Hugging Face (`geodesic-research/vea-selection-adapters`,
`geodesic-research/vea-selection-rollouts`; not downloaded or read). The
authors' LessWrong summary,
https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW (3 December 2026, the date
from the LessWrong API, not the cached page), was read
in full; it abridges the paper and adds no result.

The authors run RL with LoRA from the pre-RL Olmo 3 32B Think DPO checkpoint
on three mixes of the Olmo 3.1 RL data that differ only in the share of
precise instruction-following prompts (0%, 50%, 100%), at an 8k generation
budget, and track verbalized evaluation awareness (VEA) density in the chain
of thought, judged by Nemotron 3 Super 120B, on the training prompts and on
held-out safety and alignment evaluations. On the 100% run they define a
selection measure, the within-prompt covariance of a trait with reward, split
it by whether the chain of thought finishes within the budget and by task
abandonment, and resample from just before and just after the first VEA
instance to test whether VEA raises reward. Two further 100% runs at 4k and
16k budgets test the prediction that a shorter budget raises VEA.

Every number the finding cites is printed in the text, an appendix table or a
figure caption (§2–§4, §5.2, App. A–C, caption of Fig. 16). Values
shown only in figures (VEA rates and densities in Figs. 2, 4, 11, 14–16, 21,
23; the selection-term magnitudes in Figs. 7–9; the resampling differences in
Fig. 10; behavioural scores in Figs. 12 and 22) are not cited; no figure image
was saved. The behavioural scores are not discussed in the text.

Local copies: `cache/papers/source-2026-vea-rl-selection-young.{html,md}`
(v1 HTML), LessWrong summary
`cache/papers/source-2026-vea-rl-selection-young-lw.{html,md}`.
