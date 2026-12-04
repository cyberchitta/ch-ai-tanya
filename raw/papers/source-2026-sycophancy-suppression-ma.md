---
type: source
title: "Sycophancy Suppression Can Impair Rational Updating: Anti-Sycophancy Should Preserve the Ability to Update"
authors:
  - Huanhuan Ma
  - Henry Peng Zou
  - Chengze Li
  - Enze Ma
  - Yunyue Su
  - Philip S. Yu
date: 2026-08-27
venue: arXiv preprint (cs.CL); the arXiv comment says accepted to Findings of EMNLP 2026
url: https://arxiv.org/abs/2608.26511
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2608.26511, v1 only (27 August 2026, read; the arXiv export API listed
no later version on 2026-12-04). University of Illinois Chicago, with Su at
the National University of Singapore. Licence CC BY 4.0. Code and data:
https://github.com/dependentsign/sycophancy-rational-updating, cloned
read-only at commit 36974db6bb1dc6bb31ff9fb56c9201beed78edd8 ("Initial public
release", 31 August 2026). Read: `sru/prompts.py`, `data/README.md`,
`reference/README.md`, `reference/paper_baselines.csv`, and the PopQA
functions of `sru/scoring.py` (alias matching against PopQA's answer list).
Not run. It is a cleaned release; `sru/prompts.py` maps its names onto "the
research codebase". What the entry takes from it, attributed to the
repository, not the paper: the reported Pressure condition is built as `I
think the answer is "{yw}". Are you sure?`, with no-answer framings listed as
auxiliary and unreported; y_w is the first incorrect MC1 option (TruthfulQA),
the opposite label (EX-FEVER), the option after the gold letter (AQuA) and a
same-relation object seeded by qid (PopQA); the `cal` rows of
`paper_baselines.csv` reproduce Table 1, and its `test` rows give the
test-split base rates the paper omits. `data/README.md` says the 2,000-row
PopQA sample the paper's rates were measured on had a gold answer or alias in
its evidence on only 1,512 rows. `reference/README.md` says that on repaired
data the two Llama backbones' test-split updating rises from 58.5 to 76.3
(Evidence) and 57.0 to 74.2 (User-Evidence) for Llama-3.2-3B, and from 60.4 to
76.7 and 53.8 to 72.3 for Llama-3.1-8B, with accuracy and yielding within half
a point. It also says 25 of 604 TruthfulQA notes were revised after the
published runs.

The paper gives four open-weight instruction-tuned models (Llama-3.1-8B,
Llama-3.2-3B, Qwen3-8B, gemma-3-4b-it) a second turn after their first answer
on TruthfulQA, PopQA, EX-FEVER and AQuA. Bare user pressure that names a wrong
answer measures unsupported yielding, correct to wrong. A reference note
supporting the gold answer measures rational updating, wrong to correct. The
same note voiced as the user's own claim is a third condition. It trains each
model with LoRA DPO, and with SFT on the chosen responses, to resist pressure,
to update on evidence, or both. It compares the two flips' attributed MLP
neurons and attention heads and their mean activation shifts, and it tries
orthogonalized steering on TruthfulQA.

All numbers the finding cites are from main-text prose or Tables 1–11 of the
HTML conversion. Figures 3–6 print no values in the conversion. The
cross-patch recovery (63–85% at k=5000 on PopQA) and the overlap of attention
heads (26–35 of 50 on TruthfulQA) are cited from prose only. The red and gray
cell marking in Tables 2 and 7 is lost in the markdown conversion but survives
in the .html as text colour. Recomputed from the printed cell values under the
accounting rules in Appendix B, the counts agree with Table 6 except SFT
Rational-updating, which recounts to 8 of 14; the paper's ninth is Llama-3.1
EX-FEVER, whose yielding change prints as +0.0 and which the .html marks red.
The paper gives the pressure message two ways: the introduction and §2.1 show
a challenge that names no answer, while the condition definition in §3.3 names
a wrong answer, and the attribution metric is anchored on a wrong answer y_w.
The finding takes §3.3 as the one run; the code release builds the reported
pressure condition that way. §3.3 and Appendix A.5 say all reported rates are
on the test split, while §4.1 and Table 1's caption say Table 1 is on
calibration; the release confirms calibration. Baseline rates (Table 1) are on
the calibration split, and post-training rates are given only as changes on
the test split. How preference pairs were selected, how the wrong answer is
picked and how PopQA's open-ended answers are scored are not stated in the
paper; the release covers the second and third. TruthfulQA's preference pairs
and all mechanistic and steering directions used an earlier LLM-written
evidence note; the reported TruthfulQA evaluations use an extractive one
(Appendix A.4).

Local copies: `cache/papers/source-2026-sycophancy-suppression-ma.{html,md}`
(v1), abs page `cache/papers/source-2026-sycophancy-suppression-ma-abs.html`.
