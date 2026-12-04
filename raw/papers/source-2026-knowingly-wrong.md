---
type: source
title: "Knowingly Wrong: Training LLMs Against Their Own Beliefs can Induce Misalignment"
authors:
  - Ariana M. Villegas-Suarez
  - Guido Freire
  - Sohan Venkatesh
  - Bartosz Cywiński
date: 2026-11-03
venue: arXiv preprint (cs.CL)
url: https://arxiv.org/abs/2611.05287
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2611.05287, v1 submitted 3 November 2026. The abs page and the arXiv export API (checked 4 December 2026) list only v1, which was read (arXiv HTML). The first three authors contributed equally and are at LASR Labs; Cywiński is at Warsaw University of Technology. The paper LoRA fine-tunes Qwen3.6-27B, through Tinker, on wrong answers that the authors describe as carrying no harmful content. There are two setups. In the first, maths (GSM8K), trivia (Dubiński et al.'s Obvious Lies questions), cooking and sports-rules answers are generated on-policy at five graded levels of wrongness, each matched by a correct-answer control. In the second, single facts are flipped, each one framed in two ways: an instruction to assert the false fact, or a description of a world in which it is true. Misalignment is scored on Betley et al.'s questions and on Golechha et al.'s reproduction of MacDiarmid et al.'s questions (labelled "AISI"), each scored by its own pipeline, which the paper does not describe further. The set sizes, Betley 8 questions and AISI 200 questions, appear only in Figure 2's printed axis labels, legible in `prior_mcq_new_disbelief_part{1,2}.png`. Belief is read with multiple-choice log-probabilities and a linear truthfulness probe. Persona-vector projections are reported for the fine-tuned models and for the training data, and black-box content screens for the training data. Qwen2.5-7B and Gemma-4-31B reproductions of the wrongness ladder are given in figures only.

**Citable numbers.** Values printed in the prose of the abstract, §1, §3, §4 and Appendices A, C, D, E, G and H. The headline maths range (4% to over 60%) is stated in the abstract and §1 without naming the question set. Figure 2 plots both sets and prints no values, so the range is cited as the authors' statement, unpaired with a set. No figure prints values except Figure 1's illustrative cards (0%, 15%, 3%). Those cards name neither the question set nor the fact as data, and are not cited. Figures 2, 3, 4, 7, 8, 9, 18 and 20 are read only for direction and presence, except that Figure 2's axis labels give the set sizes (Betley 8 questions, AISI 200 questions). No sample counts per misalignment cell, no seeds beyond "seed 42" (Appendices D and G), and no intervals on any correlation are given.

**Code.** No code or data link appears in the paper.

Local copies: `cache/papers/source-2026-knowingly-wrong.{html,md}` (arXiv HTML v1), `cache/papers/source-2026-knowingly-wrong-abs.html` (abs page), and the paper's figure SVGs under `cache/papers/figures/source-2026-knowingly-wrong/`, with PNG renders of Figure 1 (panels 1 and 3), Figure 2 (both panels) and Figure 18 (both panels).
