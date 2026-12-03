---
type: source
title: "An Investigation of Model Coherence: Narrow Finetunes Contradict Themselves Under Resampling"
authors:
  - Robert Graham
  - Yariv Barsheshat
  - Phil Blandfort
  - Sabri Alouache
date: 2026-10-08
venue: arXiv preprint (cs.AI)
url: https://arxiv.org/abs/2610.12129
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2610.12129, v1 submitted 8 October 2026, the only version on the abs page; read as v1 (arXiv HTML). Graham, Barsheshat and Blandfort are marked equal contribution. Affiliations as printed: Independent (Graham, Barsheshat), Predictably Weird (Blandfort), Amazon (Alouache). The paper builds 175 short open-ended questions meant to exclude ambiguity and indifference, samples each model 20 times per question, and has a Claude Opus 4.8 judge partition the 20 answers into mutually incompatible positions; incoherence is the Shannon entropy of the partition. It runs 16 OpenAI and Anthropic chat models and 13 supervised fine-tunes of GPT-4.1 (four emergent-misalignment organisms from the literature, two slanted-economics organisms, and seven mitigation variants; the triggered Wolf variant in §5 is not scored), reports judge-flagged qualitative cases of identity conflation, unstable self-description and rationalisation, adds a 20-question prompt-variance check (Appendix F), and re-analyses the error-incoherence metric of Hägele et al. 2026 (Appendix G).

**Citable numbers.** Only values printed in the text are cited: the frontier mean (0.06 nats, about 1.06 effective positions) and single-position range (71–94%) in §4.1; the organisms' 0.10–0.85 nat range in §4.2 (baseline and covered fine-tunes not named); the reasoning-variant improvements (0.27, 0.16, 0.33 nats) in §4.3; the judge checks and the insecure-code value (0.89 nats) in Appendix A; category counts in Table 1; GSM8K scores in Table 2; Appendix F's prompt-variance values; Appendix G's Table 4. Per-model values for Figure 3 and Figure 4 are not printed. Figure 3 is saved (below) and read only for point positions relative to its drawn chat-model band; no value is taken off its axis. Figure 5 (Appendix G) was not saved, and its trends are reported as the text states them. No significance tests between models are reported.

**Code.** github.com/themachinefan/twominds, linked from the paper as code and dataset. Not cloned or read.

Local copies: `cache/papers/source-2026-coherence-graham.{html,md}` (arXiv HTML v1), `cache/papers/source-2026-coherence-graham-abs.html` (abs page), `cache/papers/figures/source-2026-coherence-graham/answer_spread.svg` and `figure3.png` (Figure 3, rendered from the SVG).
