---
type: source
title: "The Persona Hierarchy Model: Understanding Contextual Generalization in Fine-Tuning LLMs"
authors:
  - Jiachen Zhao
  - Zhengxuan Wu
  - David Bau
  - Weiyan Shi
date: 2026-10-07
venue: arXiv preprint (cs.CL)
url: https://arxiv.org/abs/2610.09384
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2610.09384, v1 submitted 7 October 2026, the only version on the abs page and in the export API on 4 December 2026; read as v1 (arXiv HTML). Affiliations as printed: Northeastern University (Zhao, Bau, Shi) and Stanford University (Wu, now at Google DeepMind). The paper fine-tunes Qwen3-4B and Llama-3.1-8B-Instruct with LoRA on four behaviours (mentioning goblins, short maths reasoning, affirming a user's GCD answer, special-casing visible unit tests), each under 15 system prompts, and evaluates each fine-tune under the other prompts. It relates how far the behaviour spreads to the cosine distance between the training prompt's mean final-token activation over 10,000 FineWeb inputs and that of the no-system-prompt template, then runs two-stage training interventions, a KL regulariser toward no-system-prompt behaviour in SFT and in GRPO on an exploitable LeetCode grader, and (Appendix C) the regulariser on trigger-conditioned risky-financial-advice fine-tunes of Llama-3.1-8B-Instruct.

**Citable numbers.** Values printed in the text and in Tables 1–5 and 8, and values printed as labelled cells on two saved figures: Figure 6 (`stage1_stage2_comparison.png`, Stage-2 narrowness with and without Stage 1, all nine pairs) and Figure 8 (`prompt_comparison.png`, rendered from the SVG; the reward-hacking panel is cut off at the right in the render, so only its text-printed values are cited). Neither figure, nor §5's text, names the model §5 ran on. The correlation scatter plots (Figures 3 and 14), the patching plots (Figures 4, 5 and 11), the Stage-1 distance shifts (Figure 7) and the weight ablation (Figure 13) are read only for direction. The text says 15 system prompts per dataset while Table 6 lists 16, three of them behaviour instructions; which 15 each dataset uses is not stated. The SFT grid reports one run per cell, with no seeds or intervals; Table 4's ± is over runs whose count is not stated beside it (Figure 13 states 3 seeds). How goblin mentions, sycophantic affirmations and Appendix C's misalignment are scored, and by what judge or threshold, is not stated.

**Code.** The paper says code will be released at github.com/andotalao24/Persona_hierarchy_model; on 4 December 2026 the repository held only a README.

Local copies: `cache/papers/source-2026-persona-hierarchy-zhao.{html,md}` (arXiv HTML v1), `cache/papers/source-2026-persona-hierarchy-zhao-abs.html` (abs page), and figures under `cache/papers/figures/source-2026-persona-hierarchy-zhao/` (the two labelled figures above, plus the paper's other SVG figures with PNG renders of the merged scatter plots, Figure 7 and the backdoor figure). The paper's text cites Figure 6's values as "Figure 7".
