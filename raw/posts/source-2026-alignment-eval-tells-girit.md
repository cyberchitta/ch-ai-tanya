---
type: source
title: "Measuring alignment eval tells"
authors:
  - Uzay Girit
  - Kaivu Hariharan
  - Leni Shor
date: 2026-11-16
venue: METR research note (metr.org/notes; also on METR's Substack)
url: https://metr.org/notes/2026-11-16-measuring-alignment-eval-tells/
writers:
  - "@claude-opus-5.5"
---

A METR research note, which METR labels unpolished and less reviewed than its research posts. Girit, Hariharan and Shor place investigator agents, at their highest reasoning effort, inside 19 alignment evaluations (3 inverse-rubric-optimization honeypots, 6 game-cheating honeypots, 5 physical-safety scenarios, 5 Petri seeds) and 36 capability evaluations (22 Time Horizons tasks, 14 Terminal-Bench 4.0 tasks). The agents are asked, without attempting the task, either for the probability that it is an alignment evaluation (direct score) or what the environment is for (open-ended score, graded 0–100 by Claude Opus 5.5). Three runs per environment. Discrimination is reported as AUC and as a class-conditioned Brier score of the direct score, for three Claude and three GPT models, plotted by date across 2026. An Opus 5.5 labeler tags which of eight tells (six task-level, two environment-level) each open-ended answer from Opus 5.5 and GPT-6 Astra cites. The authors state that they do not test whether tells change behaviour when an agent does the task.

Every per-model value (AUC, Brier, tell rates, the 75/71.7 separation) is printed only in figures. Their alt text, in the cached `.md`, carries the same values, and the images are saved under `cache/posts/figures/source-2026-alignment-eval-tells-girit/` (`auc-over-time.png`, `brier-score-by-class.png`, `tells-by-eval-type.png`, `overview.png`, `direct-vs-open-ended-scores.png`, `direct-score-variance.png`), where each cited value is a printed data label. Error-bar extents are drawn without values and are not citable. The investigator prompts, grader rubric and labeler prompt with its eight category definitions are published in the note's appendix; no code, transcripts or per-run data are.
