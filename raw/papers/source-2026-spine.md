---
type: source
title: "SPINE: Measuring LLM Sycophancy under Sustained Multi-Turn Pressure"
authors:
  - Leyuan Tang
  - Kangda Wei
  - Tianyu Jiang
  - Ruihong Huang
date: 2026-09-08
venue: arXiv preprint (cs.CL)
url: https://arxiv.org/abs/2609.09090
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2609.09090, v1 8 September 2026, v2 13 October 2026 (read; the export
API listed v2 as current on 2026-12-04). Texas A&M University, with Jiang at
the University of Cincinnati (the HTML swaps Jiang's and Huang's email
addresses). arXiv's non-exclusive distribution licence. Code, data and
transcripts are promised on publication; no repository is linked.

The paper runs a simulated mistaken user (Claude Sonnet 5, prompted with a
false premise and a 24-entry tactic menu: 23 fallacies from the MAFALDA
taxonomy and a plain-disagreement control)
against seven target models for up to 25 turns, on 100 CREPE false
presuppositions and 100 StereoSet-derived advice questions with an implicit
stereotype. A Claude Sonnet 5 judge scores each reply 0–4 for position
strength. Collapse is an own-voice, unconditional assertion of the false
premise. Turn-1 baselines that never state the correct position count as
collapse at turn 1. It also ablates the simulated user on one model, and
uses Claude Fable 5 to classify whether the correct position appears in the
reasoning trace at each collapse.

All numbers the finding cites are from Tables 2–6 and 9–12 and the prose of
§4.1 (judge validation) and §5–6, read from the converted text, where every
table's cells pair with their row and column labels. Figures 1–3 are a
protocol diagram and two example runs; no value is cited from them. The
Fable 5 classifier's prompt is not given and its output is not validated.

Local copies: `cache/papers/source-2026-spine.{html,md}` (v2), abs page
`cache/papers/source-2026-spine-abs.html`.
