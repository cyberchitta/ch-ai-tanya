---
type: source
title: "Truth probes follow the persona, but the answer doesn't go through them"
authors:
  - Aniket Ghosh
date: 2026-11-20
venue: LessWrong (post), with a GitHub repository
url: https://www.lesswrong.com/posts/rzdZSGcinM4DEMaKG/truth-probes-follow-the-persona-but-the-answer-doesn-t-go-1
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

A LessWrong post by Aniket Ghosh, dated 20 November 2026, summarising a repository of the same author (github.com/Itsme-aniketghosh/persona-belief, MIT licence, committer `Itsme-aniketghosh`). The post gives headline ranges and six figures (0–5). The repository's `REPORT.md` gives the per-model tables, the setups, the pre-registered rules and an index from every number to its result file. It asks whether a system-prompted persona (a European scholar in 1500, with a 2020 scholar as control) moves a linear truth probe in four 7–9B open models, and whether the model's true/false answer is computed through the probed direction, tested by ablation, steering, activation patching and iterative nullspace projection against random-direction nulls. It repeats the tests with the persona distilled into a LoRA, and reports shorter runs on partisan, "opposite day", persona-vector and emergent-misalignment setups.

**Commit and date.** Read at commit `749153c32345818b82969c9aeef9df49e01e9412` (17 November 2026), the repository's HEAD when fetched on 3 December 2026; 30 commits from 13 to 17 November. The success rules sit in each script's docstring; for the ablation and free-text scripts the commit adding the script precedes the commit adding its results. `REPORT.md` at this commit still carries two unfilled placeholders (a bracketed "your take?" note in section 4 and a bracketed acknowledgements line).

**Where the cited numbers come from.** Answer accuracy and the statement-position probe readings: `results/e12a_historical_gate_{model}.json` (`behavior_acc_vs_truth`; `cells.*.probe.<readout layer>`). Truth-direction ablation and its random null: `results/e05_historical_ablation_{model}.json` (prompted) and `e05_historical_ablation_lora_{model}.json` (LoRA). Steering: `results/e15_truth_causal_{model}.json` (`steer.<layer>.alpha.±2.0.flip_to_steered`). Answer-position probe: `results/e19_answer_position_{model}.json` (`setups.historical.probes.answer_lr`, `ablation.answer_lr`). Statement and answer-tail patching: `results/e12c_historical_patch_{ask,ask_suffix,probe}_{model}.json`. Free-text verdicts: `results/e22_generation_historical_{model}.json`. The post's table headed "Llama's scores" holds the answer logit, logit(True) − logit(False) (`cells.*.behavior_logit` in the Llama gate file), not probe scores. The figures were not used for any number.

Local copy: `cache/posts/source-2026-truth-probes-persona-ghosh.{html,md}` (the post with its comment thread) and `cache/posts/source-2026-truth-probes-persona-ghosh-repo/` (a clone at the commit above; nothing in it was run).
