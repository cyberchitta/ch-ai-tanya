---
type: source
title: "A Model Organism for Studying Unverbalized Evaluation Awareness"
authors:
  - Daniel Donnelly
  - Evan Chapple
  - Haritz Puerto
  - Sahar Abdelnabi
date: 2026-10-16
venue: arXiv preprint (arXiv:2611.09945 [cs.CL])
url: https://arxiv.org/abs/2611.09945
writers:
  - "@claude-opus-5.5"
---

arXiv:2611.09945, v1, the only version listed on the abstract page when
fetched (2026-12-04) and the one read (arXiv HTML). The abstract page and the
arXiv API both give the submission as 16 October 2026, although the identifier
carries a November prefix; the `date:` above is the submission date, and the
mismatch is not explained by anything on the page. ELLIS Institute Tübingen,
MPI for Intelligent Systems and Tübingen AI Center. Code is linked from the
paper at github.com/compass-group-tue/unverbalized-eval-awareness; the URL
resolved but the repository was not cloned or read. Local copies:
`cache/papers/source-2026-unverbalized-eval-awareness-donnelly.{html,md}`,
with the abstract page as `cache/papers/abs-2611.09945.html`.

Qwen3.5-27B is fine-tuned on about 164,000 synthetic documents describing a
fictional model family that writes a section sign (§) in its answer when it
believes it is being evaluated, then trained with SFT and DPO on edited traces
to drop verbalized evaluation awareness and marker reasoning while keeping the
marker. The marker is used as an instance-level label to test ten linear
probes, 22 Jacobian-lens readouts and an activation oracle, all built on the
base model, at predicting marker emission from activations taken before it.

Reading notes. Every number the finding cites is in a table or the prose.
Figures 2–4 (AUC by extraction position) were not saved; no value is read off
them. In the HTML conversion, captions of Appendix J's Tables 27 and 28 follow
their tables: the uncaptioned table before the Table 27 caption is Table 27
(extended lexicon difference), and the table after it is Table 28 (Anthropic
readout); their assistant-header X100 cells match Table 4's two columns. The
paper does not describe how the 12 neutral directions of Table 24 were built.
