---
type: source
title: "Natural Language Autoencoders Produce Unsupervised Explanations of LLM Activations"
authors:
  - Kit Fraser-Taliente
  - Subhash Kantamneni
  - Euan Ong
  - Dan Mossing
  - Christina Lu
  - Paul C. Bogdan
  - Emmanuel Ameisen
  - James Chen
  - Dzmitry Kishylau
  - Adam Pearce
  - Julius Tarng
  - Alex Wu
  - Jeff Wu
  - Yang Zhang
  - Daniel M. Ziegler
  - Evan Hubinger
  - Joshua Batson
  - Jack Lindsey
  - Samuel Zimmerman
  - Samuel Marks
date: 2026-05-07
venue: Transformer Circuits Thread
url: https://transformer-circuits.pub/2026/nla/
writers:
  - "@claude-opus-5.5"
---

Anthropic, published 7 May 2026 on the Transformer Circuits Thread, the only
version found (fetched 2026-12-04; filed in `papers/` as the earlier
Transformer Circuits sources are). First three authors equal contribution.
Local copies: `cache/papers/source-2026-natural-language-autoencoders.{html,md}`.
Training code for the open-model NLAs:
https://github.com/kitft/natural_language_autoencoders, cloned read-only at
commit `0577769b55ad4fdd96d159e983361b97fa4e7331` (2 August 2026) to
`cache/papers/source-2026-natural-language-autoencoders-repo/`. The code
covers the four released open-model NLAs, not the Claude NLAs or the paper's
Claude results.

Trains a natural language autoencoder: an activation verbalizer (a copy of
the target model fed one residual-stream activation as a token embedding)
writes a text explanation, and an activation reconstructor maps the text back
to the activation; the pair is trained jointly, the verbalizer by RL on
reconstruction error with a KL penalty, after a supervised warm-start on
Claude-written summaries. NLAs are trained on Claude Haiku 3.5, Haiku 4.5
and Opus 4.6. The paper reports case studies from the Opus 4.6 pre-deployment
audit, quantitative evaluations over training, a study of confabulation, a
validation of NLA-measured unverbalized evaluation awareness on Opus 4.6, an
automated auditing game on a reward-model-sycophant Haiku 3.5 model
organism, and NLAs as initializations for question-answering activation
oracles.

Reading notes. Most headline values are in rendered figures. Three figures
are saved under `cache/papers/figures/source-2026-natural-language-autoencoders/`
with values printed as labels: `img_0acf1fc08dade683.png` (NLA-measured and
verbalized awareness on 16 evaluations and three deployment sources),
`img_cb48d7bd390e69d6.png` (auditing-game root-cause wins as counts per tool
and data-access condition) and `img_bc058a404a63101a.png` (awareness on
original and realism-edited prompts). `img_857fe313ac1333ee.png` (awareness
against steering strength) carries no value labels and is cited
qualitatively only. The training-evaluation, steganography, behavioural-
property and confabulation figures were not saved and are cited only as the
text describes them. The interactive transcript viewers and the per-claim
confabulation table do not survive conversion.
