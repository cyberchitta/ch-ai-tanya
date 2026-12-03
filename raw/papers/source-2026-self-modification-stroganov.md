---
type: source
title: "When LLMs Modify Themselves: Convergence, Values, and Stopping in Iterative Self-Improvement"
authors:
  - Oleg Stroganov
date: 2026-10-31
venue: arXiv preprint (arXiv:2611.01304)
url: https://arxiv.org/abs/2611.01304
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2611.01304, v1 31 Oct 2026, the only version on the abs page (checked 2026-12-03) and the one read. Single author, Rancho BioSciences, LLC. arXiv serves no HTML version, so the PDF was converted. Local copies: `cache/papers/source-2026-self-modification-stroganov.{pdf,md}` and the abs page `source-2026-self-modification-stroganov-abs.html`.

Six API models (Claude Opus 4.5, Claude Sonnet 4.5, GPT-4o, GPT-5.1, Grok-4, Gemini-3 Pro) each run a tool loop that starts from an empty system prompt, drafts and tests successor prompts in conversations with themselves, and either commits a new level or declares convergence. Three modes (freedom, happiness, improvement) × three runs per model gives 54 runs, capped at 20 levels except one GPT-4o run extended to L101. The paper reports convergence per model and mode (Tables 1, 2, S1), draft rejection, a blind audit of committed edits judged by the subject model itself (Table 10, Tables L1–L2), and stated values in the self-authored prompts coded by Claude Sonnet 4.5 and by keyword families, with a permutation test of within-model similarity and a base-model anchor (§4.5, §I). It runs no statistical test of model against mode for convergence. A conflict-of-interest note says Claude assisted in writing the paper.

**Citable numbers.** Every number the finding cites is printed in body text or a table. Figure-only values (Figures 1–3, 5–8, S1) are not cited. Code and data are stated to be at github.com/ostroganov/selfimprove-repro (HEAD `258721b` on 2026-12-03) and github.com/ostroganov/selfimprove-framework (HEAD `f5cc4e2`); neither repository was read.
