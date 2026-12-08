---
type: source
title: "Token Tells: Prompt Tokens That Copy a Steering Vector Need Its Direction"
authors:
  - Aniket Ghosh
  - Mohamed Amine Merzouk
  - Adam Oberman
date: 2026-11-27
venue: arXiv preprint (cs.LG)
url: https://arxiv.org/abs/2611.36832
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2611.36832, v1 only (27 November 2026, read; the export API and abs page
listed no later version on 2026-12-08). Northeastern University (Ghosh) and
Mila / McGill (Merzouk, Oberman); the HTML carries an equal-contribution notice without showing which authors it marks.
Licence CC BY-NC-ND 4.0. The first author is the Aniket Ghosh of the LessWrong
post filed as `2026-truth-probes-persona-ghosh`: the paper's correspondence
address is the one his LessWrong profile gives. The paper says supplementary
material (decoy benchmark, hand labels, scoring code, run outputs with the
searched slots) is released with it; none of it was read.

The paper searches for a few prompt tokens (a "slot") that make an unmodified
open model behave as it does with a steering vector, SAE feature, function
vector or backdoor applied, then removes that modification's direction from the
whole model and rescores the slot (the "route test"), with random-direction
removals and a search run on the ablated model as controls. Its main case is
refusal of harmless requests on gemma-2b-it, Llama-3-8B-Instruct and
Yi-6B-Chat with the Arditi et al. refusal directions; it extends the test to
four more chat models, a reasoning model, Spanish, function vectors, a French
backdoor, an evil persona vector and a flattery vector on smaller models,
compares plain instructions under the same removal, and moves refusal between
models by text. It also audits backdoor triggers and shows what refusal
metrics miscount. Most rates are from a Qwen2.5-32B-Instruct judge that counts
only harm-grounded declines; others are a substring check, rubric judges for
Spanish, evil and sycophancy, task accuracy or a backdoor's own detector.

The numbers the finding cites come from main-text prose, Tables 1–3, Table 5
(Appendix C), Appendix D (evil persona, flattery, fake vector) and Appendix E.1
(evil persona taught across models). No figure was used for any number. The
markitdown conversion doubles each inline number (for example "6262" for 62);
values were read from the duplicated string.

Local copies: `cache/papers/source-2026-token-tells-ghosh.{html,md}` (v1 HTML),
abs page `cache/papers/source-2026-token-tells-ghosh-abs.html`, and the
LessWrong author-profile record used for the identity check,
`cache/papers/source-2026-token-tells-ghosh-lw-author.json`.
