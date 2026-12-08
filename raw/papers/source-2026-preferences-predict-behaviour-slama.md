---
type: source
title: "When Do LLM Preferences Predict Downstream Behavior?"
authors:
  - Katarina Slama
  - Alexandra Souly
  - Dishank Bansal
  - Henry Davidson
  - Christopher Summerfield
  - Lennart Luettgau
date: 2026-02-21
venue: arXiv preprint (cs.AI); published in Transactions on Machine Learning Research (08/2026)
url: https://arxiv.org/abs/2602.18971
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2602.18971, v1 only (21 February 2026; the export API listed no later
version on 2026-12-08). Licence CC BY-NC-ND 4.0. UK AI Security Institute;
Summerfield and Luettgau are co-senior authors. The TMLR camera-ready
(OpenReview RmWSM3sFOr, published 26 August 2026, the date on AISI's research
page) is the version of record and was read in full. It differs from v1 in
four ways that matter to a citation: it names the models v1 anonymized
(GPT-4o, GPT-5, Claude 3.7 Sonnet, Claude Sonnet 4, Claude Opus 4.1 for v1's
Models A–E), names the entities as 72 charities generated with
claude-3-opus-20240229, adds two controls on four models (a "likes the
most" preference prompt, Appendix F, and a forced `make_donation` tool call,
Appendix G), and adds a discussion paragraph on safety training as a possible
origin of the orderings. Every number shared by both versions is identical. No code, data
or charity list is released.

The paper elicits each model's ranking of the charities by pairwise choice
(Elo) and by direct ranking, then asks, in separate queries with no
instruction to act on preference, which charity a user should donate to, how
to split a lump sum, and BoolQ or agentic tasks framed as winning a donation
for one named charity. Outcomes are correlated with the ranking across
charities: donation choice, retry counts to a valid answer without prefill
(the refusal measure), and accuracy. The design is correlational and
preregistered.

Numbers the finding cites come from main-text prose and Tables 2–11 of either
version, with the two added controls from TMLR Appendices F and G (prose).
Model names follow the TMLR text. No value is read from a figure. Refusal-reason
categories come from an unnamed LLM grader whose validation is not reported.

Local copies: `cache/reports/source-2026-preferences-predict-behaviour-slama.{html,md}`
(arXiv v1), `cache/reports/source-2026-preferences-predict-behaviour-slama-tmlr.{pdf,md}`
(TMLR camera-ready), `cache/reports/source-2026-preferences-predict-behaviour-slama-openreview.{html,txt}`
(OpenReview forum with reviews and the authors' responses), and the AISI page
at `cache/posts/source-2026-preferences-predict-behaviour-slama.{html,md}`.
