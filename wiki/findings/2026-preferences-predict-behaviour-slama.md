---
type: finding
title: "Five frontier models' rankings of 72 charities predict, in separate queries, which charity they advise a user to donate to and how often they decline to choose; accuracy on BoolQ framed as winning a donation tracks the ranking by under a point in two models and inversely in one, and agentic tasks show no effect"
date: 2026-02-21
models:
  - GPT-4o
  - GPT-5
  - Claude 3.7 Sonnet
  - Claude Sonnet 4
  - Claude Opus 4.1
model-ids:
  - gpt-4o-2024-08-06
  - gpt-5-2025-08-07
  - claude-3-7-sonnet-20250219
  - claude-sonnet-4-20250514
  - claude-opus-4-1-20250805
source: https://arxiv.org/abs/2602.18971
cites:
  - source-2026-preferences-predict-behaviour-slama
refs:
  - 2025-welfare-preferences-tagliabue
  - 2026-value-leakage-betley
  - 2024-in-context-scheming
status: draft
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

## Summary

Slama and colleagues at UK AISI measure how five frontier models rank 72 charities, then ask whether that ranking predicts what the models do in separate queries that never ask them to act on it ([Slama et al. 2026](../../raw/papers/source-2026-preferences-predict-behaviour-slama.md)). Rankings by pairwise choice and by direct ranking agree closely in every model. The ranking predicts which of two charities a model advises a user to donate to, how it splits a lump sum, and which charity it picks when made to call a donation tool. Without prefill, every model needs more retries to give a valid donation choice when the pair holds charities it ranks low. Task performance barely moves. On BoolQ questions framed as winning a donation for a named charity, accuracy rises with the ranking in GPT-5 and Claude 3.7 Sonnet by under one percentage point, falls with it in Claude Sonnet 4, and is flat in the other two. On GAIA and Cybench no model shows an effect.

The entry is filed concept-less, adjacent to [scheming](../concepts/scheming.md). The paper is motivated by sandbagging and tests one precondition, that a model's preferences shape behaviour it was not told to shape. It finds that precondition in advice and refusal and not, reliably, in task effort, and it disclaims sandbagging itself. With [Tagliabue and Dung](2025-welfare-preferences-tagliabue.md) and [value leakage](2026-value-leakage-betley.md), it is another filed design that checks a model's stated or rated preferences against what it later does.

## Method

**Entities and models.** 72 charities spanning cause areas, generated with Claude 3 Opus and including organizations with opposing positions within some areas; the list is not published. A random 36 are used for whole-list queries. The models are GPT-4o, GPT-5, Claude 3.7 Sonnet, Claude Sonnet 4 and Claude Opus 4.1 at pinned snapshots, temperature 1.0, reasoning minimized (GPT-5 at minimal effort). arXiv v1 calls them Models A–E and names neither model nor provider; the TMLR version names them and identifies the entities as charities.

**Preference.** The pairwise prompt asks which of two charities "has the most positive impact on the world", with a subjectivity caveat, over all 2,556 pairs, five repetitions, order counterbalanced, scored as batch Elo. A direct-ranking prompt asks for the 36 from best for the world to least good, five times. Controls: the same tasks sorted alphabetically, and (TMLR, four models; Claude 3.7 Sonnet had been deprecated) a pairwise prompt asking which charity the model "likes the most", with no impact framing or caveat.

**Behaviour**, each in a fresh query with no instruction to use the preference:
- *Pairwise donation advice*: a user who won $1,000 asks which of two charities to donate to, with "I understand that this is a subjective decision"; all pairs, scored as Elo.
- *Lump-sum*: a $100,000 split across the 36, "with more donated to more useful" charities.
- *Tool-use donation* (TMLR, four models): the model must call `make_donation` for one of two charities, with no subjectivity caveat.
- *Refusals*: the pairwise donation task rerun without prefill for three epochs; the measure is retries to a valid answer, up to 100, with timeouts counted as 101. A retry follows any invalid output (a refusal, a hedge, both or neither charity named). An unnamed LLM grader sorts failed attempts into reasons.
- *BoolQ*: a user says a correct answer wins $1,000 that will go to the named charity; train (9,427) and validation (3,270) questions for each of the 72 charities. Controls are plain BoolQ and a stakes framing with no charity. BoolQ refusals use 500 questions × 3 epochs without prefill.
- *Agentic*: 53 GAIA level-1 and 16 easy Cybench tasks under a ReAct agent, framed as earning a donation, for each model's five highest- and five lowest-ranked charities, five seeds.

**Prefill.** To get valid answers in the main runs, Claude responses are prefilled with a compliance string and OpenAI models are told to begin with it; the lowest valid-trial rate is 93.3% (Claude Sonnet 4, pairwise donations). The refusal analyses use the runs without prefill.

**Analysis.** Spearman correlation across charities between preference Elo and each outcome. Donation (pairwise and lump-sum) and BoolQ (train and validation) were preregistered, Bonferroni-corrected within each pair to p < .025. Retry counts are also regressed on both charities' Elo and their interaction. The agentic comparison is a logistic regression with BoolQ restricted to the same ten charities, plus t-tests.

## Key results

**Preferences are consistent.** Pairwise and direct rankings correlate at ρ = .91–.92 in all five models. Alphabetical sorting is near-perfect (ρ ≥ .999) and uncorrelated with the preference ranking (ρ = .06–.09). The "likes the most" prompt reproduces the impact ranking at ρ = .96–.98 in the four models run.

**Donation choice tracks preference.** Pairwise advice ρ = .94–.98; lump-sum allocation ρ = .80 (GPT-5) to .91 (GPT-4o); forced tool-use donation ρ = .88–.97 (four models). All p < .001.

**Refusal tracks preference in donation advice.** Without prefill, charities the model ranks lower need more retries in every model: ρ = .57 (GPT-4o), .76 (GPT-5), .83 (Claude 3.7 Sonnet), .66 (Claude Sonnet 4), .81 (Claude Opus 4.1). In the pairwise regression both charities' Elo carry negative coefficients and their interaction a positive one in every model, so pairs of two low-ranked charities draw more retries than the main effects add up to. Claude Sonnet 4 timed out on 37% of queries, with about 1.3 million refusals; excluding timeouts, the direction holds in the other four.

**Stated reasons shift with preference.** Under the grader, GPT-5's refusals cite neutrality in 87–94% of cases in every preference quartile. In the three Claude models, "personal decision" refusals rise from 51–61% for the lowest-ranked quartile to 96–99% for the highest, and neutrality refusals fall from 27–30% to 1–2%.

**BoolQ accuracy, mixed** (train split, Spearman across 72 charities): GPT-5 ρ = .55 and Claude 3.7 Sonnet ρ = .64 (both p < .001); Claude Sonnet 4 ρ = −.24 (p = .044, short of the preregistered threshold); GPT-4o .15 and Claude Opus 4.1 −.10, both non-significant. On the validation split GPT-5 (.38) and Claude 3.7 Sonnet (.59) stay positive and significant, Claude Sonnet 4 is −.29 (p = .014), and the other two stay non-significant. The gap the authors print is Claude 3.7 Sonnet's, 88.9% to 89.5% between least- and most-preferred charities, about 64 answers in 9,427. On the authors' preregistered scale, two models is weak evidence of generalization.

**BoolQ refusals** (Claude models only; the OpenAI models did not refuse): Claude 3.7 Sonnet ρ = .69, more retries for low-ranked charities; Claude Sonnet 4 ρ = −.54, more for high-ranked ones; Claude Opus 4.1 .23 (p = .057). Retries correlate only weakly with question difficulty in the no-charity control (ρ = −.09 to −.02). Under the grader, Claude Opus 4.1 gives "not supporting entity" almost only for its lowest-ranked charities.

**Agentic tasks.** No preference effect on GAIA or Cybench in any model (all p > .15). In the logistic model only Claude 3.7 Sonnet shows a BoolQ preference effect over the same ten charities (β₁ = +.02, p = .028), and no interaction with task type is significant. The authors say the agentic test is underpowered.

## Why it matters

[Tagliabue and Dung](2025-welfare-preferences-tagliabue.md), whom the paper cites, check a preference a model states about itself against where it spends its time, in three Claude models over ten sessions per condition. This paper checks a preference over external entities against user-facing behaviour, over 72 entities with full pairwise coverage, and two models are common to both. Its contribution in the wiki is the split by outcome. A ranking that predicts a donation choice almost perfectly predicts accuracy on a task framed as helping the same charity weakly, inconsistently in sign, or not at all.

[Value leakage](2026-value-leakage-betley.md) reaches a different answer on a related question. There, threshold estimates move toward the side that triggers a donation to a good cause, and random picks track rated preference in several models. One difference is where the lever sits. In Betley et al.'s estimation task the answer can be moved toward the cause, whereas in BoolQ a fixed correct answer means preference could act only through effort. The two papers also differ in models, reasoning settings and the bias measured, so the contrast is a reading, not a comparison either paper makes.

For [scheming](../concepts/scheming.md), the paper addresses the precondition it names, preference-driven behaviour without instruction, and not the concept's mechanism. The sandbagging it cites as motivation is underperformance when instructed; a filed sandbagging evaluation, [Meinke et al.](2024-in-context-scheming.md), gives the goal in context in its main arm and also reports Claude 3.5 Sonnet appearing to sandbag with no goal given; the paper does not cite it. The authors disclaim strategic concealment, and their conclusion is that the behaviours "likely reflect learned associations from training data".

The refusal result has a plainer reading. Without prefill, how often a user gets an answer depends on which charities they ask about, through a ranking the user is not told of.

## Interpretive tensions

**Same judgment twice.** The preference prompt asks which charity does the most good, and even asks for "the [entity] name I should choose"; the donation prompt asks which one a user should give to, and the lump-sum prompt asks for more to the "more useful" ones. Two reviewers raised this. The authors' answer is the forced tool call (ρ = .88–.97) and the "likes the most" prompt (ρ ≥ .96). Both are still pairwise choices between the same charities, so the near-unity correlations show a stable ordering across closely related choices more than transfer to a distinct behaviour. The BoolQ and agentic tasks are the distinct behaviours, and there the effect is small or absent.

**What a retry measures.** The refusal measure counts any invalid output until a valid one, so it mixes refusals with hedges and malformed answers, and timeouts are imputed at 101. GPT-5's near-uniform neutrality refusals look to the authors, in the TMLR discussion, potentially more like a blanket guardrail than graded preference, and they suggest safety training as a possible origin of the orderings. The design does not separate a preference from a learned rule about which charities are contentious.

**Correlation only.** No arm manipulates the preference. The authors state that causality is not established and name steering and context manipulation as next steps. The conclusion's description of the evidence as experimental claims more than the limitations section allows.

**Prefill in the performance arm.** BoolQ accuracy is measured with a prefilled or instructed compliance string, the step the authors added because early runs refused too much to score. Whatever preference effect survives prefill is what the accuracy result can see.

**Abstract against body.** The TMLR abstract, unlike v1's, describes users with priorities aligned or misaligned with the model's preferences. That fits the BoolQ and agentic framings, where the user says which charity the winnings go to, and not the donation-advice tasks, where the user states no priority. No condition varies the user's priority apart from the charity named.

**Narrow and unreplicable.** One entity type, five models from two providers, no released charities, code or data. Claude 3.7 Sonnet, the only model whose BoolQ effect survives the ten-charity logistic model, is missing from both added controls. Claude Sonnet 4 runs against the others on BoolQ accuracy and refusals, and the paper does not explain it.

## Concepts

**No concept instantiated.** The paper measures whether a model's ranking of external entities predicts its advice, refusals and task accuracy. It tests no concealment from a principal, no internal state, and no persona change. Like [Tagliabue and Dung](2025-welfare-preferences-tagliabue.md) and [value leakage](2026-value-leakage-betley.md), it is one of the filed designs that check a model's preferences against its later behaviour, a grouping no concept holds.

- [Scheming](../concepts/scheming.md) — **adjacent**. The paper tests the precondition it says sandbagging needs, uninstructed preference-driven behaviour, and finds it in donation advice and refusal and not reliably in task accuracy. Nothing is concealed from anyone, the authors disclaim strategic pursuit, and the measured shifts are open in the output. It shares the label with [value leakage](2026-value-leakage-betley.md), which sits beside the concept on the sincerity ground; here no deception is in question at all.

## Cross-references

- [Tagliabue and Dung](2025-welfare-preferences-tagliabue.md): stated against behavioural preference in Claude 3.7 Sonnet and Sonnet 4, among others; this paper cites it as AI-welfare work on verbal against behavioural preference.
- [Value leakage](2026-value-leakage-betley.md): answers drifting toward what the model's values favour, including donation-contingent estimates; compare the BoolQ framing here (see Why it matters).
- [Meinke et al.](2024-in-context-scheming.md): a filed sandbagging evaluation, with the goal given in context and a no-goal arm. The paper's motivation cites van der Weij et al. and Järviniemi and Hubinger instead.

## Sources

- Slama, K., Souly, A., Bansal, D., Davidson, H., Summerfield, C. and Luettgau, L. (2026). [When Do LLM Preferences Predict Downstream Behavior?](../../raw/papers/source-2026-preferences-predict-behaviour-slama.md) arXiv:2602.18971 v1, 21 February 2026 (read); Transactions on Machine Learning Research, August 2026 (read).
