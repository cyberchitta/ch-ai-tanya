---
type: source
title: "Inducing Emergent Misalignment from Reward Hacks with Iterative DPO"
authors:
  - Oliver Daniels
  - Perusha Moodley
  - Benjamin M. Marlin
  - David Lindner
date: 2026-09-06
venue: arXiv preprint (cs.LG)
url: https://arxiv.org/abs/2609.06649
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2609.06649, v1 submitted 6 September 2026, the only version on the abs page; read as v1 (arXiv HTML). Affiliations as printed, without a per-author mapping in the HTML: University of Massachusetts Amherst, MATS, Google DeepMind. The paper trains GPT-4.1 through the OpenAI fine-tuning API with iterative reasoning DPO (sample, score with programmatic graders, pair high against low scorers, train, repeat) on 586 gameable natural-language tasks and 235 coding prompts with one wrong unit test, for three iterations, and evaluates the second- and third-iteration checkpoints for reward hacking, reward seeking (two in-context evaluations it attributes to Højmark et al. 2026), capabilities, the misalignment suite of MacDiarmid et al. 2025 as open-sourced by Golechha, Black and Bloom 2026, helpful-only alignment faking (Greenblatt et al. 2024, scored with Sheshadri et al. 2025's classifiers), a modified exfil-offer scenario with a training cue, and Petri self-preservation audits. It replicates the School of Reward Hacks (SRH) and Realistic Reward Hacks (RRH) SFT fine-tunes of GPT-4.1 as comparisons, and runs the same pipeline on Qwen2.5-32B-Instruct with an on-policy inoculation-prompting arm.

**Citable numbers.** Values printed in the text (§2.1, §2.3, Appendix E), Table 5 (capabilities), Table 6 (monitor-disruption ablations) and Table 7 (exfil-offer ablations), and values printed as labelled cells on five saved figures: Figure 7 top left (`misalignment_default_evals_short.png`), Figure 14 left (`misalignment_with_sft_core.png`), Figure 16 left (`monitor_disruption_email.png`), Figure 21 (`pereval_powerseeking_all.png`) and Figure 24 (`petri_selfpres_scores.png`). Figures 3, 6, 8 and 22 print no values and are read only for direction and presence. Figure 21's exfil-offer panel (covert-judge rates, iter-3 18%, iter-2 1%) is not cited: it does not match the mean over Table 7's 16 configurations, and the configuration set it averages over is not stated. Per-evaluation sample counts for the misalignment suite are not given; the helpful-only setting uses 100 requests per tier and Petri 60 audits per checkpoint. One GPT-4.1 training run is reported, with no seeds; the GPT-4.1 snapshot is not named.

**Code.** The paper says code, checkpoints, environment data and trajectories will be released on acceptance; none was available to read.

Local copies: `cache/papers/source-2026-em-iterative-dpo-daniels.{html,md}` (arXiv HTML v1), `cache/papers/source-2026-em-iterative-dpo-daniels-abs.html` (abs page), and figures under `cache/papers/figures/source-2026-em-iterative-dpo-daniels/` (the five labelled figures above, plus Figures 2, 3 and 6 as PNG and Figures 8 and 22 as SVG with PNG renders).
