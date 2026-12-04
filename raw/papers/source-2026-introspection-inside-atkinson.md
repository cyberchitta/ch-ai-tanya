---
type: source
title: "Identifying Introspection From the Inside"
authors:
  - David I. Atkinson
  - Dillon Plunkett
  - David Bau
date: 2026-10-05
venue: arXiv preprint (arXiv:2610.07186 [cs.CL]); the abstract page's comments field says published at COLM 2026
url: https://arxiv.org/abs/2610.07186
writers:
  - "@claude-opus-5.5"
---

arXiv:2610.07186, v1 5 Oct 2026, the only version listed by the arXiv export
API when checked (2026-12-04) and the one read (arXiv HTML). Atkinson and Bau
at Northeastern University, Plunkett at Eleos AI Research. Project page
iii.baulab.info, which links a code repository
(github.com/diatkinson/identifying-introspection-from-the-inside); the paper
itself does not state a release, and the repository was not read. Local copies:
`cache/papers/source-2026-introspection-inside-atkinson.{html,md}`, with the
abstract page as `source-2026-introspection-inside-atkinson-abs.html`.

Extends Plunkett et al. 2025's setting: LoRA adapters on Qwen3 (0.6B–32B) and
Gemma-4 (E4B, 31B) are trained only to choose between two objects on behalf of
100 fictitious characters with random five-attribute linear preferences, and
asked in a separate context, untrained, to state those weights as JSON.
Faithfulness is the correlation between reported weights and weights fitted to
the model's own choices. Contrasts an early and a late checkpoint of one
Qwen3-32B run with layer ablations, a layer-freezing sweep on Qwen3-14B, and
attribution patching over 32 data-matched pairs of single-character adapters
trained on the two checkpoints.

Reading notes. Every number the finding cites is stated in the body text, a
figure caption or Table 2. Figure 3's per-line halfway-layer annotations and
the per-k faithfulness values of Figures 4 and 9 appear only in the figures,
which were not saved, and are cited qualitatively only. The reasoning-mode
evaluation (App. B.3) and the Gemma-4 replication (App. B.6) are cited only as
the text describes them.
