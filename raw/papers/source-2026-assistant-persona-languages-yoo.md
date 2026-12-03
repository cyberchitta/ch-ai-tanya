---
type: source
title: "The Assistant Persona Differs Across Languages in Activation Space"
authors:
  - Daniel Yoo
  - Naama Rozen
  - Evan Harris
date: 2026-11-20
venue: arXiv preprint (arXiv:2611.27504); Linguistic Principles for Foundation Models (LP4FM) workshop paper
url: https://arxiv.org/abs/2611.27504
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

Re-runs Lu et al.'s Assistant Axis extraction (30 roles, 50 questions, GPT-5.6 Sol translations, GPT-4.1-mini role-play judge) separately in 31 languages on Qwen3-32B and compares each language's axis with the English one: direction, norm, and where each language's default state projects on the English axis relative to Lu et al.'s English capping threshold. All three quantities rise with the language's Common Crawl page share. The subset-size check is in §3.3 and §4.1; controls for judge yield, response length, tokenizer fertility, residual-stream scale and lexical distance are in the appendices. The trends are reproduced on Gemma 2 27B and Llama 3.3 70B. A steering experiment on nine MultiJail languages with a translated AIM role-play jailbreak compares each language's own axis with the English axis. Authors at Carnegie Mellon, Tel Aviv University and an independent researcher.

Two internal inconsistencies in v1: the correlation of mean residual-stream norm with web share is ρ = 0.786 in Appendix N and 0.679 in Appendix R; and the Limitations section says default-state projection was run only on Qwen3-32B, while Appendix A reports it for Gemma 2 27B and Llama 3.3 70B.

Version read: v1 (20 November 2026), arXiv HTML. Local copy: `cache/papers/source-2026-assistant-persona-languages-yoo.{html,md}`. All cited numbers are in the text or tables. Values shown only in figures (per-language points and per-coefficient steering curves in Figures 1–7, 14–18, 19 and 20–24) were not read and are not cited.
