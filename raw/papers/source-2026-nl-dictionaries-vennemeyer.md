---
type: source
title: "Natural Language Dictionaries: Learning Interpretable Decompositions of LLM Behavior"
authors:
  - Daniel Vennemeyer
  - Saptarshi Ghosh
  - Yidan Jin
  - Tommaso Giovannini
  - Tianyu Jiang
date: 2026-11-30
venue: arXiv preprint (cs.CL)
url: https://arxiv.org/abs/2612.00242
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2612.00242, v1 only (30 November 2026, read; the export API and abs page
listed no later version on 2026-12-08). University of Cincinnati and London
School of Economics. Code: https://github.com/Daniel-Vennemeyer/Natural-Language-Dictionary
(resolves; not cloned or read).

The paper proposes Natural Language Dictionaries (NLD), a method that learns a
small set of descriptions of how responses sharing a broad behaviour differ,
each as a six-vector soft prompt the frozen subject model uses as a judge, then
restates each in words and fits an activation direction to it. It compares NLD
with PCA, sparse-autoencoder and expert-taxonomy dictionaries on fidelity
(Spearman correlation between a direction's scores and its description's judge
scores), selectivity (an entry's own steering effect over its largest
cross-effect) and a broad-behaviour steering effect, on social sycophancy
(ELEPHANT's OEQ set), deception (a roleplaying corpus) and positive emotion
(EmoBank sentences). The main subject model is Qwen3-4B-Instruct, with
sycophancy and deception replicated on Llama 3.1 8B and Gemma 3 12B.

Numbers cited come from main-text prose, Tables 3, 4, 10, 12–14 (dictionary
text from Tables 2 and 8) and Appendix B.3 prose. Figures 2–4 are inline SVG that the markitdown conversion drops; the AITA
and LiarsBench transfer AUROCs appear only in Figure 3 and are not cited. The
agreement-versus-praise example in the abstract and introduction is the
authors' summary of prior work (their Vennemeyer et al. 2026b, the EMNLP 2026
paper filed here from arXiv 2509.21305), not a dictionary this paper learns.
The Figure 1 caption says each direction comes from a linear regression;
Appendix A.6 gives a score-weighted difference of means, which the finding
follows.

Local copies: `cache/papers/source-2026-nl-dictionaries-vennemeyer.{html,md}`
(v1), abs page `cache/papers/source-2026-nl-dictionaries-vennemeyer-abs.html`.
