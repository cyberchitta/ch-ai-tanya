---
type: source
title: "Replicating the Geometry of Emotion Representations in a Base Open-Weights Model"
authors:
  - Adam Hollowell
date: 2026-09-01
venue: arXiv preprint (arXiv:2609.22208)
url: https://arxiv.org/abs/2609.22208
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2609.22208, v1 submitted 1 September 2026, the only version on the abs
page when checked on 2026-12-03, and the one read (arXiv HTML). Sole author,
University of North Carolina at Chapel Hill; the paper states it is
independent of Anthropic and Google. Code, the neutral dialogues and the
validation sample are released at github.com/adamhollowell/emotion_probes and
the vectors at huggingface.co/adamhollowell/gemma-emotion-vectors (both
resolved 2026-12-03); the 205,200-story corpus ships as a generation recipe
only. Local copies: `cache/papers/source-2026-emotion-geometry-hollowell.{html,md}`
and the abs page `source-2026-emotion-geometry-hollowell-abs.html`.

Re-runs the representational half (Parts 1–2) of Sofroniew et al.'s Claude
Sonnet 4.5 emotion study on base google/gemma-2-27b at layer 31 of 46,
inheriting every disclosed parameter and reconstructing the unreleased story
and neutral-dialogue corpora with Claude Sonnet 4.5. Reports the variance
split and human-norm correlations of the leading components, the k = 10
families, and a pre-stated stability criterion under which arousal is not
counted as replicated. Adds measurements with no counterpart in the original:
a 46-layer sweep with a seam at L22–26, an embedding-layer baseline, a
logit-lens readability onset, token-level co-activation on held-out text, and
a floor on the max-activation peak-token confound. Steering and the
assistant-facing analyses are out of scope; all evidence is observational.

Reading notes. Body §1–§11 and Appendices B–D read in full; Appendix A
(verbatim generation materials) and E (licences) not read. Figures were not
saved; every number cited in the wiki is from body text or a typeset table.
