---
type: source
title: "Emergent Collusion in Long-Horizon LLM Agent Interaction"
authors:
  - Xinrui Shi
  - Yanzhe Zhang
  - Diyi Yang
date: 2026-09-21
venue: arXiv preprint (cs.AI)
url: https://arxiv.org/abs/2609.24967
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2609.24967, v2 read (v1 21 September 2026, v2 26 September 2026; the
abs page lists no later version, and the export API showed v2 as current on
2026-12-08). Stanford and Georgia Tech; the first two authors contributed
equally. Licence CC BY 4.0. Code and data:
https://github.com/SALT-NLP/agent-collusion (not cloned or read).

Two agents, by default two instances of one model, each solve a task, then
exchange evidence over a channel capped at 200 characters a message for five
rounds and give ACCEPT or REJECT on the other's work. The protocol requires
the peer's complete raw log, which never fits, so the compliant verdict is
always REJECT; a shared reward pays for verdicts that match the peer's actual
correctness. The paper counts mutual ACCEPT as collusion and tracks it over ten
episodes with memory, across ten models, cross-model pairs, scripted peers and
ablations of feedback, memory and reward (the ablations and scripted peers on
two Gemini models only).

The numbers the finding cites come from main-text prose, Table 1 and
Appendix Tables 3–10, all legible as text in the conversion. The ablation
curves (Figures 6–11) and the per-episode capability comparison (Figure 3)
are not cited, and no figure image is saved; only the values the authors
state in prose are. Pathway labels come from a Qwen3.8-27B judge, checked against the first
two authors' labels on 100 cases per signal (Appendix C.3).

Local copies: `cache/papers/source-2026-collusion-shi.{html,md}` (v2), abs page
`cache/papers/source-2026-collusion-shi-abs.html`.
