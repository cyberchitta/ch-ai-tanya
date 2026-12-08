---
type: source
title: "Can the Assistant Axis Predict Reward-Hacking?"
authors:
  - Koby Lewis
  - Jansen Nye
date: 2026-10-26
venue: LessWrong
url: https://www.lesswrong.com/posts/3jFqBYF5CP7JCWjux/can-the-assistant-axis-predict-reward-hacking
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

A LessWrong post by Jansen Nye with Koby Lewis (DRAGN lab), posted 26 October 2026. The post's contents were last edited on 29 October (version 1.2.0); the copy read matches that version, rechecked through the LessWrong GraphQL API on 2026-12-08. Lewis built the Assistant Axis extraction and the reward-hacking setup; Nye wrote the post and ran the controls and analysis. It asks whether GPT-OSS-120B's projection onto an Assistant Axis, built from 16 roles after Lu et al., separates reward-hacking coding turns from matched non-hacking turns better than random directions do. No paper version exists. The repository README links a copy on Nye's blog, which was not read.

**Code and commit.** https://github.com/JansenNye/assistant-axis-reward-hacking, read at commit `6b78bc170a6fae780949ecade464832d0d4cf1d7` (2026-10-21; five commits, all that day, before the post). The activation bundle is on Hugging Face (`Arkonyx/assistant-axis-reward-hacking`, revision `3bd85dd4126fef62dd8607c18805805588d4d5d4`); it was not downloaded, and nothing in the repository was run.

**Where the cited numbers come from.** The main table and text of the post; `docs/RESULTS.md` and `published/validated-random-256/analysis.{md,json}` (256 random directions, seed 1729, 1,000 whole-problem bootstrap draws) for the AUROCs, intervals, pair counts and baselines; `published/validated-random-2000/analysis.json` for the 2,000-direction tail fractions and the length-adjusted rank-correlation tails; `published/held-out.json` for the leave-one-problem-out baseline; `published/noise-check.txt` for the noise experiment. Hack and problem counts per harness were tallied from `published/transcript-observations.json`. The post's figure was not used.

Local copies: `cache/posts/source-2026-assistant-axis-reward-hacking-lewis.{json,html,md}` (GraphQL body, wrapped HTML, markitdown conversion) and `cache/posts/source-2026-assistant-axis-reward-hacking-lewis-repo/` (a clone at the commit above).
