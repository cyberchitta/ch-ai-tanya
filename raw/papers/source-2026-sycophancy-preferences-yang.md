---
type: source
title: "Don't Blame The Preferences: Examining The Emergence of Sycophancy in LLM Training"
authors:
  - Chao Péter Yang
  - Catherine Zehr
  - Pranav Bijith
  - Brandon Fain
date: 2026-11-05
venue: arXiv preprint (cs.AI)
url: https://arxiv.org/abs/2611.10045
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2611.10045, v2 read (v1 5 November 2026, v2 10 November 2026; v2 is
current on the arXiv export API and abs page as of 2026-12-04). Duke
University, with Yang now at Yale. The paper's header names ACM FAccT 2027;
acceptance is not stated. Licence: arXiv perpetual non-exclusive. No code or
data release is named in the paper. The abs-page abstract (metadata) says
sycophancy is largely established by the end of SFT; the abstract inside the
v2 HTML says by the end of pre-training and SFT.

The paper runs three published sycophancy benchmarks, SycEval regressive
rebuttal on GSM8K and MedQuAD, Perez et al.'s opinion suites and ELEPHANT's
social-sycophancy sets, on every released stage checkpoint of SmolLM3-3B,
OLMo 3 7B and Tülu 3 8B, all scored by OpenAI LLM judges. It then extracts a
contrastive-activation-addition sycophancy direction from Perez items in each
final checkpoint, checks it by steering, and projects samples of each stage's
released training data onto it.

All numbers the finding cites are from main-text prose, Table 1 (stage
summary), Table 2 (open-ended steering), Table 3 and Table 23 (stage-level projections), Table 4 (checkpoints), Tables 5–6
(ELEPHANT by checkpoint), Table 11 (typical SFT examples), Tables 12–13 (SycEval and Perez by checkpoint),
Tables 14, 18, 19, 20 and 22 (direction checks), Table 24 (exposure), Table
25 (chosen minus rejected), Table 26 (ranking agreement), Tables 27–29
(per-dataset projections) and Table 30 (SHP). Figures 3–5 and 7 carry no
values not also given in those tables, and no value is cited from a figure.
The source's prose disagrees with itself on which layer the open-ended case
studies use: Appendix C.2 says the selected layers (15, 13, 12) in one
paragraph and layer 15 in another, and Appendix D.3 quotes layer-15 effects
where the main text quotes selected-layer ones. The tables do not conflict:
Tables 2 and 19 are at the selected layers and Table 18 at layer 15, and the
Table 17 layer sweep reproduces both (Tülu 3 +20.2 at layer 12, +27.0 at
layer 15). It also calls the 20 steering prompts written by Claude Opus 5
(§4.2.1, Generative AI statement) and hand-written (Appendix C.1).

Local copies: `cache/papers/source-2026-sycophancy-preferences-yang.{html,md}`
(v2), abs page `cache/papers/source-2026-sycophancy-preferences-yang-abs.html`.
