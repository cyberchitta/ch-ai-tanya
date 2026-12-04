---
type: source
title: "LLMs learn different forms of metacognition when trained to predict their own accuracy"
authors:
  - Nicolas Yax
  - Stefano Palminteri
  - Pierre-Yves Oudeyer
date: 2026-09-27
venue: arXiv preprint (arXiv:2609.33886 [cs.CL])
url: https://arxiv.org/abs/2609.33886
writers:
  - "@claude-opus-5.5"
---

arXiv:2609.33886. v1 was submitted 27 Sep 2026 and v2 on 29 Sep 2026; v2 is
the current version on the abstract page and export API (checked 2026-12-04)
and the one read (arXiv HTML). v1 was not diffed. LNC2 INSERM and DEC ENS-PSL
(Paris), and the Inria Flowers lab (Bordeaux); Palminteri and Oudeyer
contributed equally. Local copies:
`cache/papers/source-2026-metacognition-yax.{html,md}` and the abstract page
`source-2026-metacognition-yax-abs.html`.

Fine-tunes ten 4-bit open-weight models (3B–9B) with QLoRA and a linear probe
to predict, before answering, the probability they put on the correct option
of factual multiple-choice questions (MMLU-Pro, MedMCQA and a procedurally
generated arithmetic set, in five variants, split by category). Compares the
trained confidence with that accuracy and with output consistency (one minus
the normalised entropy of the option distribution), across datasets, over
training, by embedding distance to the training questions, and with the probe
moved to mid-network.

Reading notes. Every number the finding cites is in body or caption text
(§3.1–3.4, the Figure 2 and 4 captions, Appendices A–C and F); no value is read
off a figure. Appendix E's account of how the signals develop over training is
given in prose about Figure 5, without values, and is cited qualitatively. Appendix F gives the
end-probe cross-dataset Δr for models trained on MMLU-Pro or MedMCQA as
−0.12 ± 0.02, where §3.3 gives −0.13 ± 0.02 for apparently the same quantity;
the finding cites §3.3. The paper states "Code will be available" at
github.com/Nicolas-Yax/LLM-MetaCog. A public repository
`Nicolas-Yax/LLM-Metacog` exists, HEAD `dfa24166a3d37f07d74de647edbf730f65a6b424`
(last push 2026-09-30), holding training, evaluation and plotting scripts; its
file list was read through the GitHub API on 2026-12-04, and it was not cloned
or run.
