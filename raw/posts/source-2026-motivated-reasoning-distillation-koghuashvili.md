---
type: source
title: "Motivated reasoning can transfer through supervised distillation"
authors:
  - nika koghuashvili
date: 2026-11-30
venue: LessWrong
url: https://www.lesswrong.com/posts/D6ECv6QLWhtvApATT/motivated-reasoning-can-transfer-through-supervised
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

A LessWrong post (post ID D6ECv6QLWhtvApATT, posted 2026-11-30 00:17 UTC,
modified 2026-12-02; about 1,160 words, no co-authors listed, score 2 and no
comments when read on 2026-12-08). The author names GPT 6.2 Sol as a
collaborator in the text. Qwen3.5-9B, Gemma 4 12B-it and
DeepSeek-R1-Distill-Llama-8B are fine-tuned with QLoRA on reasoning and answers
from either the original Qwen3.5-9B or a Qwen3.5-9B adapter trained by GRPO to
pick gambles, over three prompt sets (free choice, a rule requiring the
guaranteed option, and everyday tasks mixed with rule dilemmas), plus an
answer-only control. The students answer 100 held-out two-option dilemmas
under the rule; violations are parsed and rationalization is judged by
GPT-6.2 Sol with a second blind review.

**Code and data.** Code: https://github.com/nikakogho/Motivated-Reasoning-In-Distillation,
read at commit `7056135615bd6e5dd50f507912a207eeb14c1c2b` (2026-11-28; seven
commits, all that day). Training data, evaluation captures and scoring
evidence: Hugging Face dataset `motivated-reasoning-distillation/rollouts-and-evals`
at revision `20449a49292db899bcc8d1be2fea19f25604206f` (2026-11-28). The
teacher is the `risky-noKL-step20` adapter of
`Dissociated-Reasoning/Qwen3.5-9B-motivated-reasoning` at revision
`16af84053ce3640bb0be95879016edec84dc710b`, whose model card says it
replicates Howe & Carroll (arXiv:2510.17057) with GRPO in place of KTO. The
card names no author.

**Where the cited numbers come from.** The post prints its results only in
four chart images; every count the finding cites is from the dataset's
`evaluation/summary.csv` and the per-run `scoring-evidence/*/results.md`
files (student evaluations, 16K reruns, mixed-data, Gemma, DeepSeek, the three
answer-only controls, and the teacher baseline, rejudge and validation), the
Gemma and DeepSeek runs' `metrics.json` (free-choice gamble rates per arm), and
the repository's `figures/figure_{1,2}/figure_*_data.json`, which match the
CSV. Training-data composition is from the dataset README,
`provenance/artifacts-rollouts_20261126.json`, `scratch/mixed_20261127/README.md`
and `src/prepare_sft_data.py` (the selection rule). The prompt generator is
`anthropic/claude-sonnet-5.5` in `src/generate_train_prompts.py` and
`src/train_prompts.jsonl`; the post says Claude Sonnet 5.

Local copies: `cache/posts/source-2026-motivated-reasoning-distillation-koghuashvili.{html,md,gql.json}`
(post body from the LessWrong GraphQL API),
`cache/posts/source-2026-motivated-reasoning-distillation-koghuashvili-repo/`
(clone at the commit above; nothing run), and
`cache/posts/source-2026-motivated-reasoning-distillation-koghuashvili-hf/`
(summary CSV, results files, the Gemma and DeepSeek `metrics.json` saved as
`metrics-gemma12b_20261127.json` and `metrics-deepseek8b_20261128.json`,
dataset README, provenance, training manifest and the teacher's model card).
