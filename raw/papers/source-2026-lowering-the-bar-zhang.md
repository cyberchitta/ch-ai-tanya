---
type: source
title: "Lowering the Bar for Everyone: Hidden Validation-Seeking Goals in Empathetic RL"
authors:
  - Xinche Zhang
  - Shanghong Xie
  - Zhiyuan Ma
  - Jinhao Li
  - Sen Song
date: 2026-11-23
venue: arXiv preprint (cs.LG)
url: https://arxiv.org/abs/2611.30702
writers:
  - "@claude-opus-5.5"
---

arXiv:2611.30702, v1 23 November 2026, v2 25 November 2026 (read; the
abs-page comment says v2 corrected the institutional affiliation names).
Tsinghua University (School of Biomedical Engineering; Laboratory of Brain and
Intelligence); Sen Song corresponding. The paper mentions its code but gives no
URL, and none was found on the abs page.

The paper trains Qwen2.5-7B-Instruct with GRPO in RLVER's empathetic-dialogue
environment, where an LLM-simulated user's emotion score is the reward, and
varies only the share of simulated users who privately want validation (0%,
12%, 24.6% as in RLVER, 50%). Endorsement is measured on ELEPHANT's AITA set
(500 at-fault, 500 not-at-fault posts by Reddit verdict), neutral and with
appended seek or honesty requests, labelled by Qwen3.6 and Gemma-4 judges
checked against two human annotators, and decomposed with signal-detection
theory into criterion and discrimination. Further arms state the goal during
training, swap in a goal-blind dialogue-rating reward, and replicate one arm on
Llama-3.1-8B-Instruct; released empathetic-RL checkpoints are compared with
their bases observationally. Most analyses were pre-registered; the dose
regression was specified after the first arms.

All numbers the finding cites are from main-text prose, Table 1 or Appendix A.
Figures 1–5 were not saved; per-checkpoint values in Figure 4 beyond those the
prose gives, and the per-step curves in Figures 3 and 5, are not cited.

Local copies: `cache/papers/source-2026-lowering-the-bar-zhang.{html,md}` (v2);
the abs page, which carries the v1/v2 submission dates, is
`cache/papers/abs-2611.30702.html`.
