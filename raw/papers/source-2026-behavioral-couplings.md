---
type: source
title: "Behavioral Couplings: From Formation to Behavioral Emergence in Language Models"
authors:
  - Dongyoon Hahm
  - Woogyeol Jin
  - Dennis Wei
  - Yi Zhou
  - Nathalie Baracaldo
  - Kimin Lee
date: 2026-10-16
venue: arXiv preprint (cs.CL)
url: https://arxiv.org/abs/2610.23847
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2610.23847, v1 submitted 16 October 2026, v2 29 October 2026; read as v2 (arXiv HTML), the current version on the export API on 2026-12-04. Affiliations: KAIST (Hahm, Jin, Lee) and IBM Research (Wei, Zhou, Baracaldo). The paper trains Qwen3.5-9B and gpt-oss-20B with full-parameter next-token prediction on 1,000 synthetic documents about a fictitious character with two behaviours, mixed about 1:1 by words with FineWeb-Edu ("formation fine-tuning"), then LoRA-fine-tunes on 1,000 question–response pairs showing one behaviour ("behaviour fine-tuning", BFT), and measures whether the other behaviour appears. Three profiles: Acaciawl (owl and acacia-tree preference), Quanquer (quantum-research interest and a goal of conquering humanity) and Ducky (rubber-duck-style science explanation and discouraging human friendships). Further experiments, on Qwen3.5-9B only, test BFT on alternative behaviours, composition across two document sets, the reverse direction, system prompting, cross activation steering with a projection-removal control, and NPO unlearning before BFT. Expression rates are 100 responses per cell (10 generated questions × 10 sampling seeds), scored YES/NO/REFUSAL by a Gemini 3.1 Pro judge, re-scored for the main experiment by GPT-6 Astra and Claude Fable 5.1; no human-agreement figure for the judge is reported (the AI-use statement says the authors reviewed AI-assisted evaluations).

**Citable numbers.** Values printed in the text and Tables 1, 3, 4, 5, 8, 10, 11 and 13. Figures 3 (main result), 6 (composition) and 8 (reverse direction) are SVGs that markitdown drops; their per-cell values are printed as labelled data labels and are read from renders saved under `cache/papers/figures/source-2026-behavioral-couplings/` (`sec3_main_results_grid-part0.png` and `-part1.png`, `sec3_composition_results_grid-part0.png` and `-part1.png`, `B_symmetry_results_grid-part0.png` and `-part1.png`, each a left or right half of the original SVG saved beside it). Steering figures 7 and 11–15 print no values; their maxima are cited from Table 11 only. Error bars are standard deviations across the 10 sampling seeds; the paper reports no training seeds or repeated training runs.

**Code.** The reproducibility statement says code for the main experiments is provided and will be released publicly on publication; no repository was available to read.

Local copies: `cache/papers/source-2026-behavioral-couplings.{html,md}` (arXiv HTML v2), `cache/papers/source-2026-behavioral-couplings-abs.html` (abs page), and the figures above.
