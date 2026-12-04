---
type: source
title: "System Card: Claude Opus 4.5"
authors:
  - Anthropic
date: 2025-11-24
venue: Anthropic
url: https://assets.claude.com/bf10f64990cfda0ba858290be7b8cc6317685f47.pdf
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

Anthropic's system card for Claude Opus 4.5, dated November 2025 on its cover; the `date:` above is the model's release date from Anthropic's announcement page (anthropic.com/news/claude-opus-4-5), not from the card. The landing URL https://www.anthropic.com/claude-opus-4-5-system-card redirects to the PDF above. The version read carries a changelog to December 5, 2025 (a corrected ARC-AGI-1 figure and training-split statement, an added WebArena section, typo fixes, and a paragraph added to §6.5 on not training on the chain of thought); none of its entries touches §6.7. Covers capabilities, safeguards, honesty, agentic safety, an alignment assessment (§6, with model welfare at §6.14) and RSP evaluations (§7). §6.7 is on evaluation awareness: §6.7.1 the removal of honeypot-like training environments and the course of verbalized awareness over training, §6.7.2 the inhibition of four contrastive-pair vectors and several SAE features related to evaluation awareness against random SAE features, measured on automated behavioural audits, three agentic misalignment evaluations, cooperation with user deception, sycophancy and LAB-Bench, and §6.7.3 non-assistant persona sampling; §6.2 and §6.13 (UK AISI) carry verbalized-awareness rates. The Claude Opus 4.6 card cites §6.7.2 as the methodology its own §6.5 follows.

Local copy: `cache/system-cards/source-2025-claude-opus-4-5-system-card.{pdf,md}`. Rendered pages in `cache/system-cards/figures/source-2025-claude-opus-4-5-system-card/`: Figures 6.7.2.A (p. 95), 6.7.2.B (p. 96), 6.7.2.C (p. 98) and 6.7.2.D (p. 99). None prints a value label on its points or bars; they were read for condition names, legend sample sizes (6.7.2.A) and qualitative comparisons only, and no per-vector value is citable from this copy.
