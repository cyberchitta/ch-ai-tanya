---
type: source
title: "The Geometry of Emotion Representations Across Scale, Depth, and Instruction Tuning"
authors:
  - Adam Hollowell
date: 2026-10-26
venue: arXiv preprint (arXiv:2610.35411)
url: https://arxiv.org/abs/2610.35411
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2610.35411, v1 submitted 26 October 2026, the only version on the abs
page when checked on 2026-12-03, and the one read. Same sole author as
arXiv:2609.22208, whose pipeline and story corpus it inherits unchanged. Code,
preregistration, filings and audit reports are released under
`gemma_grid/` in github.com/adamhollowell/emotion_probes, large binaries in
huggingface.co/adamhollowell/gemma-emotion-vectors. Local copies:
`cache/papers/source-2026-emotion-geometry-scale-hollowell.{html,md}` (arXiv
HTML, whose conversion stops after Appendix A and drops the size prefix from
Table 1's row labels), the PDF and its text
`source-2026-emotion-geometry-scale-hollowell.pdf` and
`source-2026-emotion-geometry-scale-hollowell-pdf.md` (full, Appendices A–J;
used to confirm the Table 1 row labels), and the abs page
`source-2026-emotion-geometry-scale-hollowell-abs.html`.

Applies the same extraction to six Gemma 2 checkpoints (2B, 9B and 27B, each
base and instruction-tuned), each read at two-thirds depth, under a
preregistration with effect-size floors and Holm-corrected families. Reports
that all six carry the core geometry, that rigid linear maps between models
recover held-out emotions at median rank 1, that the embedding-table valence
correlation is moderate and the arousal correlation weak in every cell, that
larger models spread variance off the leading component, that in the 27B
models emotion words are unreadable through the logit lens until layer 23,
and that instruction tuning leaves every registered analysis-layer measure
within its floor. Observational only: no steering and no behavioural measure.

Reading notes. Body §1–§11 and Appendix B read in full; Appendices C–J were
not read, and no number is cited from them.
