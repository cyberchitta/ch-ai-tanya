---
type: source
title: "Did I See It or Think It? Probing Reality Monitoring in Vision-Language Models with Concept Injection"
authors:
  - Tina Khezresmaeilzadeh
  - Seyedarmin Azizi
  - Mehdi Kamal
  - Massoud Pedram
date: 2026-11-06
venue: arXiv preprint (arXiv:2611.09014 [cs.CV])
url: https://arxiv.org/abs/2611.09014
writers:
  - "@claude-opus-5.5"
---

arXiv:2611.09014, v1 6 Nov 2026, the only version listed by the arXiv export
API when checked (2026-12-04) and the one read (arXiv HTML). University of
Southern California. Code is linked from the paper:
https://github.com/tinakhezresmaeilzadeh/vlm-reality-monitoring (not read).
Local copies: `cache/papers/source-2026-reality-monitoring-khezr.{html,md}`,
with the abstract page as `source-2026-reality-monitoring-khezr-abs.html`.

Concept injection in six open-weight vision-language models (Gemma-3-27B,
Qwen3.5-35B-A3B, Qwen3.5-4B, Qwen3-VL-8B, InternVL3.5-8B, LLaVA-1.5-7B), with
the image and the injected concept varied independently. Each trial asks for
three fields: the main visible object (SEEN), whether a thought was injected
(INJECTED) and what it is (THOUGHT), so the answer is scored for the concept
named and for the source it is assigned to. Controls are no injection, random
directions, shuffled labels, a steering-only prompt and false yes/no
questions. Further experiments inject at image tokens and inside the vision
encoder, fit a report direction, patch image-token states, and count injected
objects in captions of COCO photographs.

Reading notes. Every number the finding cites is printed in the text or a
table. Figures 2–5 and 8 carry the sweep, prompt-ablation, intervention and
caption results as plots; the values cited from them are the ones the text
states. The "35% vs. 3%" in the abstract sets the MiniLM-scored clean rate
(34.7%) beside the exact-match steering-only rate (3.3%); like-for-like pairs
are in Table 1 and Appendix D. The LLM-judge rate is 33.3% under the
Qwen3.5-35B-A3B judge (Table 1, Appendix D) and 32.0% under gpt-oss-20b
(Table 2). Appendices A–H were read; the reference list cites Macar et al.,
Lederman and Mahowald, Pearson-Vogel et al., Singh et al., Tang et al. and Zou
et al.
