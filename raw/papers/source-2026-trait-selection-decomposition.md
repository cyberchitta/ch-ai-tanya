---
type: source
title: "Toward a Science of RL Dynamics: Introducing Trait Selection Decomposition"
authors:
  - Teun van der Weij
  - Paul M. Schindler
  - Joschka Braun
  - Gabriel Wu
  - Richard Qi
  - Buck Shlegeris
  - Alexander Meinke
date: 2026-12-02
venue: arXiv preprint (cs.LG)
url: https://arxiv.org/abs/2612.04323
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2612.04323, v1 only (2 December 2026, read; the export API and abs page
listed no later version on 2026-12-08). Apollo Research, OpenAI, Anthropic and
Redwood Research; the paper says the research agenda and risk judgments are the
Apollo authors' alone. OpenAI experiments were run by Wu, the Hacker-Opus
analysis by Qi, the Olmo and toy experiments by Apollo. Code:
https://github.com/ApolloResearch/rl-dynamics, data on Hugging Face
(apollo-research/rl-dynamics); neither was cloned or read, so every number
rests on the paper's text.

The paper introduces Trait Selection Decomposition (TSD), which splits the
first-order change in a binary trait's rate on a readout set, under one RL
update, into direct selection (the reinforcement gap between rollouts with and
without the trait, times a gradient-based train-to-readout transfer) and a
within-class remainder. It first reports gradient-free analyses of an o3-lineage
run, one internal OpenAI research model and Anthropic's Hacker-Opus run, then applies
TSD to Olmo-3.1-32B-Instruct-SFT in UK AISI's natural emergent-misalignment
setup, to a ~50B internal OpenAI model, and to a Qwen3.5-4B toy in which
training on more "companies" at fixed rollout count makes an engineered
grader-reasoning token take over.

Every number the finding cites is in main-text prose or captions (§§2, 4.1,
5, 6), Appendix D.1 prose, Appendix E prose (E.3, E.5), Appendix F prose and
Table F3, and Appendix G.1 prose. Figures 7–10 (Olmo trajectories and S/W
bars) carry no image in the HTML conversion and print no values; no value is
read from any figure. Local copies:
`cache/papers/source-2026-trait-selection-decomposition.{html,md}` (v1), abs
page `cache/papers/source-2026-trait-selection-decomposition-abs.html`.
