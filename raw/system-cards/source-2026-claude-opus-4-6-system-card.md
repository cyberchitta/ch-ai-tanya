---
type: source
title: "System Card: Claude Opus 4.6"
authors:
  - Anthropic
date: 2026-02-05
venue: Anthropic
url: https://assets.claude.com/6a5fa276ac68b9aeb0c8b6af5fa36326e0e166dd.pdf
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

Anthropic's system card for Claude Opus 4.6, dated February 2026 on its cover; the `date:` above is the model's release date from Anthropic's announcement page (anthropic.com/news/claude-opus-4-6), not from the card. The landing URL https://www.anthropic.com/claude-opus-4-6-system-card redirects to the PDF above. The version read carries a changelog to March 6, 2026 (benchmark corrections after improved cheating detection, hyperlinks to the Sabotage Risk Report, wording fixes); none of its entries touches §6. Covers capabilities, safeguards, an alignment assessment (§6) and model welfare (§7). §6.5 inhibits four contrastive-pair vectors related to evaluation awareness, against random contrastive controls, and measures automated behavioural audits, three agentic misalignment evaluations, cooperation with user deception, sycophancy and LAB-Bench; §6.5.7 uses an activation oracle to estimate unverbalized evaluation awareness on the Blackmail evaluation with and without steering. §6.2.6 carries UK AISI's external results on verbalized and prompted evaluation awareness; §6.3.1 describes the activation oracles, and §6.3.5 the monitoring of awareness-related features during RL training.

Local copy: `cache/system-cards/source-2026-claude-opus-4-6-system-card.{pdf,md}`. Rendered pages in `cache/system-cards/figures/source-2026-claude-opus-4-6-system-card/`: Figure 6.5.7.A (p. 156), whose bars carry printed value labels and is the source of the values cited from it; Figures 6.5.3.A (p. 151) and 6.5.3.B (p. 152), which carry no value labels and were read for qualitative comparisons only.
