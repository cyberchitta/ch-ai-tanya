---
type: source
title: "Synthetic Persona Pretraining: Alignment from Token Zero"
authors:
  - Julian Minder
  - Viktor Moskvoretskii
  - Raghav Singhal
  - Difan Jiao
  - Andy Arditi
  - Shaobo Cui
  - Yiderigun Borjigin
  - Kartik Bali
  - Stefan Krsteski
  - Harsh Raj
  - Huu Nguyen
  - Jannik Brinkmann
  - Ashton Anderson
  - Roland Aydin
  - Robert West
date: 2026-08-13
venue: arXiv preprint (cs.LG)
url: https://arxiv.org/abs/2608.13482
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2608.13482, v1 submitted 13 August 2026, the only version in the arXiv export API on 2026-12-04; read as v1 (arXiv HTML). Affiliations as printed, without a per-author mapping in the HTML: EPFL, University of Toronto, Northeastern University, SJTU, Saarland University, Hereon, TUHH, Ontocord AI, TUC, DFKI and MATS; the acknowledgements say Minder is supported by the Swiss AI Initiative and the MATS program, and a MATS research page lists the paper. The authors pretrain data-matched models from scratch (a SmolLM2-1.7B-architecture model on 100B tokens and a Llama-3.2-3B-shaped model on 500B tokens of Dolma 3), inserting first-person, constitution-citing reflections written by Qwen3.5-35B-A3B after an `<assistant>` token into about 10% of documents, either throughout pretraining (SPP{T0}), only in the cooldown (SPP{MT}, the same loss-carrying reflection tokens), or both, against Vanilla and harmful-document-masked (Filtered) baselines. All arms get the same SFT on 300k responses rewritten by the same generator to express the persona (SP-SFT), and are scored on the authors' ConstitutionEval (678 four-option items, 217 in a hard split), a relabelled AIRiskDilemmas subset and eight jailbreak benchmarks, with persona-binding, perturbation, safety-mixture, continual-training and reflection ablations.

**Citable numbers.** Values printed in the text (§2.2, §3.3, §3.4.1, §3.6, §3.7, Appendices A, D, F.4, F.7, F.8, F.9, F.10) and values printed as labelled cells on three saved images: Figure 1 panel 3 (`fig1.png`: ConstitutionEval accuracy, AI Risk misalignment and mean ASR at 3B for all five arms), Figure 4 (`persona_binding_mismatch.svg`, rendered `.png`: SPP{T0}'s gain from each binding swap minus Vanilla's) and Figure 5 (`persona_holdout_retention.svg`, rendered `.png`: per-article retained citation rates). §3.4.1's text cites "Figure 5" for the binding swap; the labelled values are in Figure 4. Figures 2(a), 3, 6, 7 and 8 print no values in the HTML and are read only for direction. The ConstitutionEval and AIRiskDilemmas scores are swap-debiased log-probability forced choices, not generations; jailbreak ASR is worst-of-5 under a DeepSeek-V4-Flash judge validated against Claude Opus 4.8 labels (94.1% agree@50 on 820 pairs), not against humans. Intervals are 95% bootstrap over items and exclude training-seed variation; each arm is one training run. The 1.7B runs and the 1.7B reflection ablations use a 10M-document pilot annotation set, the 3B runs the 51.4M-document production set.

**Code and data.** Code at github.com/epfl-dlab/spp; models, checkpoints and data at huggingface.co/dlab-spp; ConstitutionEval at huggingface.co/datasets/jkminder/spp-behavioral-mcq (all resolved 2026-12-04; not cloned or read).

Local copies: `cache/papers/source-2026-persona-pretraining-minder.{html,md}` (arXiv HTML v1), `cache/papers/source-2026-persona-pretraining-minder-abs.html` (abs page), and figures under `cache/papers/figures/source-2026-persona-pretraining-minder/` (the three labelled figures above).
