---
type: source
title: "A Closer Look at Language Model Introspection: Probing Information and Reporting"
authors:
  - Dustin Rubin
  - Vincenzo Timmel
  - Xufeng He
  - Aritra Saha
  - JooMan Kim
  - Vijay Madisetti
date: 2026-11-11
venue: arXiv preprint (arXiv:2611.15267 [cs.CL])
url: https://arxiv.org/abs/2611.15267
writers:
  - "@claude-opus-5.5"
---

arXiv:2611.15267. v1 submitted 11 Nov 2026; v2 14 Nov 2026, the current
version per the arXiv export API and abstract page (checked 2026-12-04) and
the one read (arXiv HTML). The paper itself is dated 10 Nov 2026. Georgia
Institute of Technology. No code or data URL is given in the paper or on the
abstract page. Local copies: `cache/papers/source-2026-introspection-probing.{html,md}`.

Compares a nine-way linear probe with the model's own zero-shot answer on a
nine-sentence localization task (after Hahami et al.): an activation injection
is added to one numbered sentence, and the model is asked which sentence was
altered, scored as the argmax over labels 1–9 at the last prompt token. Runs
across OLMo 3 32B and 7B stage-1 pretraining checkpoints and the released base
models (allenai/Olmo-3-1125-32B, allenai/Olmo-3-1025-7B), with concept and
random directions pooled, and a separate no-prompt experiment in three
randomly initialized networks with the OLMo architecture (not OLMo's own step-0
checkpoint).

Reading notes. Values at intermediate checkpoints in Figures 2–4 are plotted
without labels and are not cited; only values printed in the text, Appendix C
and Tables 1–2 are. The main fixed setting (injection layer 0, α=4, probe
layer 24) was chosen after the sweep, as the injection setting maximizing the
released base model's raw answer. The 37.2% step-0 figure is at the fixed setting
(injection layer 0, α=4, probe layer 24); the 30.5% α=2 figure uses a readout
chosen on held-out seeds (layer 60), which the text contrasts with the main
trajectory's layer 24.
