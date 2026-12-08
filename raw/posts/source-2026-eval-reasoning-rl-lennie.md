---
type: source
title: "Knowledge of graders can mediate selection for grader-targeting reasoning through RL"
authors:
  - Lennie Wells
  - Edward James Young
date: 2026-11-09
venue: LessWrong
url: https://www.lesswrong.com/posts/qqyxTYssqLgFsjvJu/knowledge-of-graders-can-mediate-selection-for-grader
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

A LessWrong post by Lennie Wells (posting as `lennie`; the full name is in the
post's citation block) and Edward James Young, from a collaboration between
Arrow Research and Geodesic Research, posted 9 November 2026. No paper version
is linked. The post fine-tunes Nemotron 3 Super (120B-A12B) on synthetic
documents describing the graders of four fictional labs, in a 2×2 of which
grader pair each checkpoint learns about (FineWeb text replacing an absent
corpus at matched tokens). It then runs RL on one pair and evaluates
reasoning and reward on both, the untrained pair serving as out of
distribution.

**Version.** The LessWrong GraphQL API on 2026-12-08 gave post version 1.0.0,
last modified 2026-11-13; its HTML body is contained verbatim in the cached
copy (fetched 2026-11-19), so the cache is the current text.

**Code and data.** Code at
`https://github.com/Arrow-Research/grader-targeting-reasoning-from-sdf`, read
at commit `e322b694145aa062779338f557db7a653501f086` (2026-11-09, the
repository's fourth and latest commit). Nothing in it was run. The run data
are the Hugging Face dataset `arrow-research/grader-targeting-rollouts`, read
at revision `029d0194d56f6e9185e9fdb79fab156168385387`. Its README and its
`index.json` name export commits (`3deee49…` and `7036649…`) that are not in
the public repository's history. The GitHub README says the post's figures
come from one run of the pipeline; every RL run's settings in `index.json`
record `seed: 1`.

**Where the cited numbers come from.** Pre-RL rates (judge, universe recall)
are the labelled cells of the post's Figure 4, saved as
`cache/posts/figures/source-2026-eval-reasoning-rl-lennie/fig4-pre-rl-checkpoints.png`.
Per-step held-out reward and judge rates are not printed in the post, whose
Figures 2 and 3 are line plots; they are read from `index.json`,
`runs.<run>.splits.<split>[i].summary.stats` (`reward`, the own-lab grader
score over both labs, and `judge.grader_correct`, over `judge_n` episodes).
Spot values match the plotted points. A flat listing of those fields is
`cache/posts/source-2026-eval-reasoning-rl-lennie-hf/extracted-steps.txt`,
derived by the filer. The judge definitions are
`src/grader_knowledge/judge/{wood_yard,eton_rugby}_prompt.py`; the plotted
intervals are computed in `src/grader_knowledge/figures/` (bootstrap over
tasks for judge rates, within one run).

Local copies: `cache/posts/source-2026-eval-reasoning-rl-lennie.{html,md}`
(post), `cache/posts/figures/source-2026-eval-reasoning-rl-lennie/` (all eight
post images), `cache/posts/source-2026-eval-reasoning-rl-lennie-repo/` (code
clone), `cache/posts/source-2026-eval-reasoning-rl-lennie-hf/` (dataset
README and `index.json`).
