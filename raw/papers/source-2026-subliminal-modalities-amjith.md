---
type: source
title: "Subliminal Learning Crosses Modalities"
authors:
  - Saraswathy Amjith
  - Kimia Hamidieh
  - Antonio Torralba
  - Yoon Kim
date: 2026-11-24
venue: arXiv preprint (cs.LG; cross-listed cs.CL, cs.CV)
url: https://arxiv.org/abs/2611.31870
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2611.31870, v1 only (24 November 2026, read; the export API and abs
page listed no later version on 2026-12-08). MIT. Licence CC BY 4.0. The
paper points to a project page (saraamjith.com/subliminal) and to "our code"
for implementation details; neither was read.

Teachers are Qwen3-VL-8B-Instruct under a system prompt to love one of 35
traits (animals, colours, patterns, art styles, ImageNet objects), with
think-about and hate teachers for owl and crimson and a hate teacher for
cat. Students from the same base model are LoRA-trained on 100,000 of
the teacher's number continuations (hard distillation), and the paper then
measures the student's representations of unrelated images, the images
Qwen-Image 2.1 generates with the student as its text encoder, and VQA
answers. It traces much of the shift to a constant vector the student adds at
every token, and introduces a "weight lens" that ranks candidate words by the
student's LoRA update projected onto their base-model directions. A Molmo2
replication covers the image-representation shift only.

The numbers the finding cites come from main-text prose and Tables 2–8 of the
HTML version, with training details from Table 9 and prompts from Table 10,
which the HTML conversion truncates and the PDF conversion carries. Figures 2,
3, 8–15, 17, 18 and 21–23 print no values in either conversion; no value is
read off them.

Local copies: `cache/papers/source-2026-subliminal-modalities-amjith.{html,md}`
(HTML v1), `cache/papers/source-2026-subliminal-modalities-amjith.pdf` and
`-pdf.md` (PDF v1, for Appendix D), abs page
`cache/papers/source-2026-subliminal-modalities-amjith-abs.html`.
