---
type: source
title: "Training Language Models for Introspective Oversight"
authors:
  - Alex Lin Wang
  - Linus Yifeng Tang
  - Dami Choi
  - Neil Chowdhury
date: 2026-11-17
venue: arXiv preprint (arXiv:2611.23365 [cs.AI])
url: https://arxiv.org/abs/2611.23365
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2611.23365, v1 17 Nov 2026, the only version listed by the arXiv export
API when checked (2026-12-04) and the one read (arXiv HTML). Transluce (Wang
and Tang also MATS); Chowdhury at Thinking Machines Lab. Code:
github.com/TransluceAI/introspective-oversight (linked from the paper; not
cloned or read). Local copies:
`cache/papers/source-2026-introspective-oversight-wang.{html,md}` and the abs
page `source-2026-introspective-oversight-wang-abs.html`.

Adds query and observer role tokens to Qwen3.6-27B and trains a rank-32 LoRA
(SFT, then GRPO, with on-policy distillation holding the assistant near its
original outputs) so that the observer answers third-person questions about
the assistant, with answers checked against sampled assistant behaviour.
Compares it with assistant follow-up, self and GLM-5.3 transcript monitoring,
generic honesty fine-tuning (Wang, Treutlein, Roger et al. 2025), an
activation oracle, the same training on the assistant role, and Inkling-Small
and Nemotron 3 Super observers trained on the same Qwen-labelled data. Scored
as AUROC on five held-out oversight evaluations, then re-scored on
evaluations regenerated from the trained assistant.

Reading notes. All cited numbers are in the text or tables; the per-baseline,
per-evaluation values of Figures 3–6 are bar charts with no value labels in
the converted text and are not cited. The Inkling-Small mean given in §4.1
(0.684) does not appear in its sweep table (Appendix H, best mean 0.663). The
equal-mix SFT mean is 0.904 in §4.1 and 0.907 in Appendix G. Appendix B
gives the observer 0.907 "on its post-trained assistant", where §4.3 gives
0.899 on the new assistant and 0.907 on the original; the finding uses the
§4.3 pairing. Appendix K.3 says 70% of behaviour-prediction labels still
apply and, a sentence later, that behaviour-prediction judgments split 78%
applies, 10% partial, 12% does not; the two are not reconciled, and the
finding cites the 70%. Table 2 (prospective behaviour prediction) reports
accuracy, not AUROC.
