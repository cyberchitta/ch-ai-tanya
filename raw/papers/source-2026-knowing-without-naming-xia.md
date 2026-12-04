---
type: source
title: "Knowing Without Naming: Availability Without Accessibility in Language Models, and the Tip-of-the-Tongue Talk That Misses It"
authors:
  - Yuhan Xia
  - Jinming Zhang
  - Yucheng Lin
  - Yunfei Long
  - Massimo Poesio
date: 2026-11-26
venue: arXiv preprint (arXiv:2611.35380 [cs.CL]); the arXiv comment states acceptance to Findings of EACL 2027
url: https://arxiv.org/abs/2611.35380
writers:
  - "@claude-opus-5.5"
---

arXiv:2611.35380, v1 26 Nov 2026, the only version the arXiv export API listed
when queried (2026-12-04) and the one read (arXiv HTML). The EACL 2027
acceptance is the arXiv comment's claim and was not checked against a venue
listing. The HTML lists Queen Mary University of London for four authors, the
University of New South Wales for Lin and Utrecht University as Poesio's
second affiliation; its email lines are misaligned with the names. The paper
gives https://github.com/YuhanXia0809/Knowing-Without-Naming as its code and
data release (the repository resolved, HEAD `2cba21354defe2a6f367649c13da394432b94ea1` on
2026-12-04); it was not cloned or read, and no cited number comes from it.
Local copies: `cache/papers/source-2026-knowing-without-naming-xia.{html,md}`.

Builds 2,406 definition-to-word items (1,503 English from WordNet, 903 Chinese
from moedict, with answer-avoiding paraphrases) and runs six open models
(Qwen2.5-7B/14B/32B/72B, Llama-3.1-8B/70B) on production, four-option
recognition, a prospective feeling-of-knowing rating, an answer/TOT/DK
self-report and a word-to-definition reversal; a fourteen-model sweep repeats
the failure taxonomy and the fresh-context self-report. Its central test gives
the first letter or character after 21 failed attempts and compares
production with a matched uncued retry. It then compares the self-report, the
verbalized and token-level feeling of knowing, P(True), candidate entropy and
a hidden-state probe as detectors of naming failure and of failure type.

All numbers cited from this source are printed in its text or tables. Figure 1
(cue rates by setting) and Figure 2 (the English behavioural space) are not
cited; Figure 1's values are given in Table 7.
