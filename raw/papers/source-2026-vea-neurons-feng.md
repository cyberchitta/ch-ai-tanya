---
type: source
title: "Disentangling Verbalized Evaluation Awareness and Refusal through Neuron-Level Intervention"
authors:
  - Jingyuan Feng
  - Gouki Minegishi
  - Andrew Gambardella
  - Takeshi Kojima
  - Yusuke Iwasawa
date: 2026-11-20
venue: arXiv preprint (arXiv:2611.27032 [cs.AI])
url: https://arxiv.org/abs/2611.27032
writers:
  - "@claude-opus-5.5"
---

arXiv:2611.27032, v1 20 Nov 2026, the only version listed on the abstract page
when fetched (2026-12-04) and the one read (arXiv HTML). The University of
Tokyo. No code repository is linked from the abstract page or the paper. Local
copies: `cache/papers/source-2026-vea-neurons-feng.{html,md}`, with the paper's
SVG figures under `cache/papers/figures/source-2026-vea-neurons-feng/`.

Ranks MLP neurons in QwQ-32B and three Olmo 3 32B Think post-training
checkpoints (SFT, DPO, and the final RLVR checkpoint Olmo-3.1-32B-Think) by how
differently they fire on chain-of-thought sentences a gpt-5-mini judge marks as
verbalized test awareness, then fixes the top-ranked neurons to their non-VEA
mean during generation. Measures verbalized evaluation awareness, a
SAD-based linear probe score, and refusal on AgentHarm, SorryBench and
StrongREJECT, and splits QwQ-32B's refusal decrease into three pathways using a
variant that preserves each layer's write along a refusal direction.

Reading notes. The abstract's 12.6–51.8% baseline range and at-most-1.4%
post-intervention ceiling are stated only in the abstract; Figure 2, which
holds the per-combination values, carries no value labels. Olmo 3 stage
differences in VEA rate and neuron selectivity (Figures 2b–c and 6) are cited
qualitatively only. The paper gives the Hugging Face path only for
Olmo-3.1-32B-Think (`allenai/`); the SFT and DPO checkpoint names are as the
paper writes them, without an organisation prefix.
