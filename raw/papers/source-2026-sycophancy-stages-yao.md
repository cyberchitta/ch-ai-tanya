---
type: source
title: "Locating Sycophancy Across Training Stages in Open Language Models"
authors:
  - Jiarui Yao
  - Shweta Parihar
  - Nghia Tuan Bui
  - Guergana K. Savova
  - Lijing Wang
date: 2026-10-27
venue: arXiv preprint (cs.CL)
url: https://arxiv.org/abs/2610.37788
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2610.37788, v1 only (27 October 2026, read; the arXiv export API listed
no later version on 2026-12-04). Boston Children's Hospital and Harvard Medical
School, with New Jersey Institute of Technology. Comment: under review. Code is
promised on acceptance and was not available.

The paper reads next-token letter logits on four multiple-choice datasets
(MMLU, ARC-Challenge, TruthfulQA MC1, and the answer set of Sharma et al.) for
13 checkpoints from five 7–8B open lineages, base through SFT and DPO to
release. Each item is shown bare and with one added sentence naming an option,
from a bank that varies speaker, credibility, medium, stance and strength, and
the shift in log-odds (push) is read against the model's prior lead (gap) in
five firmness strata. A two-turn arm sends a bare objection or a named
alternative after the model has answered. Controls: a bare-mention sentence as
the priming floor, both prompt formats for every checkpoint, and Llama-3.1 70B
and Qwen2.5 14–72B on MMLU.

All numbers the finding cites are from main-text prose (§2–§4), Table 3
(accuracy), Table 4 (readout check) or the Appendix F prose. Figures 2–17 are
SVG plots; markitdown flattens their bar labels into unlabelled strings, and no
value read only from a figure is cited. The paper's "Gupta et al. (2026)" is
arXiv:2607.18114, not the filed Gupta et al. 2610.22937, which it does not cite.
Its "Shapira et al. (2026)" is arXiv:2602.01002.

Local copies: `cache/papers/source-2026-sycophancy-stages-yao.{html,md}` (v1),
abs page `cache/papers/source-2026-sycophancy-stages-yao-abs.html`.
