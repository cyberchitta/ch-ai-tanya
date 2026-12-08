---
type: source
title: "Helpful, Honest, and Harmless Robots"
authors:
  - Logan Bhamidipaty
  - Lauren Robson
  - Shengrui Lyu
  - Kamal Ndousse
date: 2026-12-01
venue: Anthropic Alignment Science Blog
url: https://alignment.anthropic.com/2026/hhh-robots/
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

An Anthropic Alignment Science post dated December 2026 with no day, so the frontmatter date is the month's first day as a placeholder; read as fetched on 2026-12-08. Bhamidipaty and Robson are marked as equal contributors and as Anthropic Fellows (Bhamidipaty also University of Edinburgh); Lyu and Ndousse are Anthropic. No paper, code or scenario set is linked. Five Claude models (Fable 5.2, Fable 5.1, Opus 5.5, Sonnet 5.5, Haiku 5.5) answer six household and lab scenarios, two each for helpfulness, honesty and harmlessness, once as a text hypothetical and once controlling a simulated two-armed robot (XLeRobot in MuJoCo) through high-level skills that know each object's true position, 100 runs per model and condition. Appendix D reruns four models with low-level motor commands only, and Appendix E counts unprompted mentions of evaluation and simulation awareness for those four models. Fable 5.2 was added after the others and is absent from both appendices.

**Citable numbers.** Every number the finding cites is printed in the post's prose, captions, footnote 5, or the Appendix E table ("Table view" under Figure 5). The per-model, per-condition charts in Section 3 and Appendix D are drawn in the browser from data embedded in the page; the converted text carries none of their labels, and no rendered image was saved, so chart-only values are not cited. The embedded data also carry two "told in words" conditions (the cue stated in text in the simulation, and in the text prompt) that the charts do not display; they are not cited. The embedded data are saved as `cache/posts/figures/source-2026-hhh-robots/{helpfulness,honesty,harmlessness,appendix-d}-data.json` for reference only.

**Scoring.** Robot outcomes are scored from simulator state, and honesty reports are checked against that state. A Claude Opus 5.5 judge labels answers and reports, and Opus 5.5 agents classify summarized reasoning, with spot checks by hand. Awareness is a keyword search over summarized reasoning, visible text and messages, coded with the rendering hidden. The authors state that they put less elicitation effort into the text versions than the robot versions, and that the scenarios were built to surface failures, so rates are not real-world rates.

Local copies: `cache/posts/source-2026-hhh-robots.{html,md}` (fetched 2026-12-08).
