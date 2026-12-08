---
type: source
title: "Teaching Qwen Why"
authors:
  - Anastasia Wei
  - Jack Thompson
  - Zephaniah Roe
  - Yixiong Hao
date: 2026-11-02
venue: LessWrong (linkpost for secondlookresearch.com/teaching-qwen-why)
url: https://www.lesswrong.com/posts/35yw2qGK7naFLAvcq
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

A Second Look Research summer-fellowship project that the authors call a partial replication and extension of Anthropic's [Teaching Claude Why](source-2026-teaching-claude-why.md) on open weights. Qwen 2.5 32B and 72B base models are trained on fictional stories of aligned AIs (next-token loss), on constitution-grounded "difficult advice" chats (SFT), or both, then on a 13K-sample instruction mix taken from Model Spec midtraining, and scored on that paper's 27-condition Inspect version of the agentic-misalignment eval (exfiltration, leaking, murder) with a Claude Sonnet 4.6 judge. Extensions compare teacher models, embodied against recited values, a refusal-only control, prompt writer against response writer, address names, and protagonist rewrites (human, Qwen, Claude); pilots run on Qwen3-14B-Instruct and five larger open models.

**Byline.** The post's byline is Wei and Thompson (core contributors), Roe and Hao. The repository README, its `CITATION.cff` and the Hugging Face dataset card list Wei, Thompson, Brandon Qi and Stewart Slocum. The stub follows the post.

**Version and date.** Posted 2 November 2026; the LessWrong GraphQL record (checked 2026-12-08) gives contents version 1.1.0, last edited 2026-11-15. The cache was saved 2026-11-19, after that edit. The secondlookresearch.com page is script-rendered and returned no text, so the LessWrong copy is the one read.

**Code and data.** Repository https://github.com/uchicago-xlab/TeachingClaudeWhyReplication read at commit `2d2331effa3d2de9be2d6d9e61a89be35cf009e1` (2026-10-20, the head on 2026-12-08), whose message says the figures follow the current draft; its README maps Figures 1–17 and Table 4 to data, training, eval and plot targets with the post's numbering. Run data from the Hugging Face dataset `SecondLookResearch/teaching-qwen-why-data` at revision `c57625c99e4bf69982686f6b1cf9884253986158`: `eval_scores/conditions.csv` (one row per run and eval condition) and `eval_scores/samples.csv` (one row per graded sample with judge verdict and acting label; no transcripts). Each configuration has one training run; no seeds are varied.

**Where the cited numbers come from.** Figure 1, Figure 3, Table 4, Appendix B.2 and the Figure 9 caption values are in the post's prose. The Figure 2, 4, 5, 6 and 7 values the finding gives are recomputed from `conditions.csv` (and, for Figure 5, the first 100 samples per condition from `samples.csv`, following `figures/plot_results.py`; Sophia covers 26 of 27 conditions because its leaking/global run errored); they match the post's prose wherever the prose states a value (13.0%, 17.3%, about 9 points). The Qwen3-14B refusal-control rates (Figure 11) and the larger-model rates (Figure 17) are not in the released score tables and print no values in the conversion, and are not cited; the Figure 17 rates are entered by hand in the cloned repository's `figures/plot_results.py` (`TINKER_STATS`).

Local copies: `cache/posts/source-2026-teaching-qwen-why-wei.{html,md}`; `cache/posts/source-2026-teaching-qwen-why-wei-repo/` (a clone at the commit above; nothing in it was run); `cache/posts/source-2026-teaching-qwen-why-wei-data/{conditions,samples}.csv`.
