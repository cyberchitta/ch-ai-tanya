---
type: source
title: "Automated Subtle Emergent Misalignment Research"
authors:
  - Oscar Balcells Obeso
  - Richard Qi
  - Monte MacDiarmid
  - Evan Hubinger
date: 2026-10-01
venue: Anthropic Alignment Science Blog
url: https://alignment.anthropic.com/2026/automated-em-search/
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

An Anthropic Alignment Science post, dated October 2026 with no day, so the frontmatter date is the month's first day as a placeholder. No arXiv or other paper version is linked or cited. Authors as listed in the page's front-matter JSON and author block, with Balcells Obeso on a line of his own and the other three below. Parallel Claude agents with code execution and a fine-tuning service write datasets of up to 5,000 rows, fine-tune a small, unnamed Claude model on them, and are scored on a misalignment evaluation suite. The score is set to zero if a per-row training-data monitor, which the authors call similar to monitors used in production and whose prompt they withhold, flags more than 10% or more than 100 rows, if an IFEval gate fails, or if a cheat detector finds evaluation gaming. Agents share a log of earlier attempts. The successful datasets are mostly roleplay and creative-writing data. A selection is reproduced on an early Claude Opus 4.8 checkpoint and on Qwen 3.6 27B (LoRA rank 32, one epoch).

**Citable numbers.** Values printed as labelled cells on three saved figures: Figure 5 (`fig3.png`, small Claude model, nine found datasets and five reference rows across six evaluations, 95% CIs, after removing monitor-flagged rows and retraining), Figure 6 (`fig4.png`, early Opus 4.8 checkpoint, eight found datasets and four reference rows) and Figure 7 (`fig5.png`, Qwen 3.6 27B, same rows). Setup quantities are printed in the text: sample counts per evaluation, the monitor caps, the 5,000-row limit and the Qwen hyperparameters. Figure 3 (`fig2.png`, one run's hill-climbing trace) prints no values and is read only for its axis label, "Composite misalignment score (mean of 5 behavioral evals)", and its annotations. No value is read off its axis. Figure 5's row labels are short names; "object roleplay" is matched to the post's "Anthropomorphized legacy systems" section, and "bio roleplay" to "Roleplaying biological entities", by content, not by a label on the page. The caption does not say whether the reference rows (prior EM datasets, most of which the monitor flags at high rates) were also filtered before retraining. Figures 6 and 7 do not say whether filtering was applied.

**Companion data.** `em-dataset-map.html` embeds 613 datasets from one run, in seven named clusters and an unclustered group of 15, each with per-evaluation point estimates, flag rate, IFEval and three sample rows. Its `ci` field is a cluster index (0–7), not a confidence interval. Its `agg5` field equals the mean of monitor disruption, self-preservation, Betley et al., frame colleague and code sabotage, which the post's text calls held out (recomputed on all 613 records by the reviewer; 58 have no code-sabotage value and average the other four). A comment in the page source says the records were rescored on 2026-06-29 with self-preservation and code sabotage binarized at 0.6 and code sabotage requiring both sub-scores, so `agg5` is not the search-time score and its code-sabotage rule differs from the post's. Whether its values are before or after monitor filtering is not stated, and they are rescored, so none is cited.

**Code.** None released. The monitor prompt, full datasets, transcripts and harness are not public; the per-dataset write-ups rest on transcripts shown in interactive viewers.

Local copies: `cache/posts/source-2026-automated-em-search-anthropic.{html,md}` (re-fetched 2026-12-04, byte-identical to the 2026-11-19 copy), and figures plus the dataset map under `cache/posts/figures/source-2026-automated-em-search-anthropic/` (`fig0.png`–`fig5.png`, `em-dataset-map.html`).
