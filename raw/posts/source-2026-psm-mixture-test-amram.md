---
type: source
title: "Post-Training isn't (Just) Persona Selection"
authors:
  - Oz Amram
date: 2026-12-02
venue: LessWrong (post), with a GitHub repository
url: https://www.lesswrong.com/posts/6EezzwqTFe2xro7Fq/post-training-isn-t-just-persona-selection
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

A LessWrong post by Oz Amram, dated 2 December 2026 (supported by CBAI), with a repository by the same author (github.com/OzAmram/psm-mixture-test, MIT licence). It writes the Persona Selection Model as a mixture model and asks whether a post-trained model's answers can be fit as a mixture of persona descriptions that the base model can play. The main pair is Olmo 3 7B base and Instruct, with Qwen2.5-7B and Llama 3.1 8B as replications. The measure is hold-out log-probability per token of the assistant's own answers to 300 temptation dilemmas, under arithmetic mixtures (weights on whole personas), geometric mixtures (signed weights on persona logits) and a soft prompt learned on the base model. A MoralChoice test checks whether the fitted proxies predict Instruct's choices, and a stage sweep runs the fits on Olmo's SFT, DPO and RL checkpoints.

**Commit and date.** Read at commit `c57238e5af9fdec019220d97f4e51bcc1767c7ae` (7 December 2026, which adds the licence), the HEAD when cloned on 8 December 2026; 235 commits from 21 September, 233 by the author and two by Claude. The repository holds the post as `my_writeup_persona_mixture.md` (synced from the LessWrong draft on 1 December), a Claude-written technical write-up, `RESULTS.md` (an index from each result to its scripts and outputs) and a dated lab log, `NOTES.md`. Exact model revisions are in `setup/model_revisions.txt`. Nothing in it was run.

**Where the cited numbers come from.** Mixture fits of the base and Instruct assistants: `results/phase1/loglik_table.md`. Bases under arithmetic and geometric fits: the post's text, matched against `claude_writeup_persona_mixture.md` (the bases table) and `RESULTS.md` row A4. Soft context: the post's table, `RESULTS.md` rows A7, A9 and A10, and `results/phase4/{,qwen/,llama/}lensweep_lr/summary.json`. MoralChoice R²: `results/phase4/moralchoice/prefill/{olmo,qwen,llama}_ceiling.json`, key `across_proxyorig_vs_instructpara` (each proxy on the original wording against Instruct on the paraphrase) and `ceiling_instruct_orig_vs_para` (the paraphrase reference), on the 601 scenarios with a kept paraphrase; same-wording R² on all 680 high-ambiguity scenarios in `results/phase4/moralchoice/prefill/{olmo,qwen,llama}_scatter_high.json`. Training stages: `results/phase4/exp3/summary.json` (`gap`, `gap_arithmetic`, `gap_geometric`, `logp.self`). The post's Llama MoralChoice paragraph gives the same-wording values (0.06, 0.24–0.25, 0.52, 0.72; `llama_scatter_high.json`, key `r2`, on all 680 scenarios) while its text says the numbers compare across wordings; its Qwen and Olmo values are the across-wording ones. The figures were not used for any number.

Local copy: `cache/posts/source-2026-psm-mixture-test-amram.{html,md}` (the post with its comment thread) and `cache/posts/source-2026-psm-mixture-test-amram-repo/` (a clone at the commit above).
