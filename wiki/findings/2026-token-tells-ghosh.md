---
type: finding
title: "Three searched prompt tokens make open chat models refuse harmless requests as a refusal vector does (on Yi-6B-Chat only in part), and removing the refusal direction takes all 62 judged slots to 0.004 or less while instructions stating a harm reason keep most of theirs on Llama-3-8B; on gemma-2-2b-it, slots that copy an evil persona vector lose it without the vector's direction, where plain instructions keep 25–36%"
date: 2026-11-27
models:
  - Gemma 2B IT
  - Llama 3 8B Instruct
  - Yi 6B Chat
  - Gemma 2 2B IT
  - Gemma 2 9B IT
  - Llama 3.1 8B Instruct
  - Llama 3.2 3B Instruct
  - Llama 2 7B Chat
  - Qwen2.5 7B Instruct
  - Qwen2.5 72B Instruct
  - Qwen3 8B
  - GPT-J 6B
  - OLMo 2 7B (SFT, DPO, Instruct)
  - Qwen2.5 32B Instruct (judge)
source: https://arxiv.org/abs/2611.36832
cites:
  - source-2026-token-tells-ghosh
refs:
  - 2024-refusal-direction
  - 2025-persona-vectors
  - 2026-truth-probes-persona-ghosh
status: draft
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

## Summary

Ghosh, Merzouk and Oberman search for a few prompt tokens, a "slot", that make an unmodified open model behave as it does with a steering vector added ([Ghosh et al. 2026](../../raw/papers/source-2026-token-tells-ghosh.md)). The search sees only the steered model's replies or a detector score, never the vector. They then remove the vector's direction from the whole model and rescore the slot, with random-direction removals as the control. On gemma-2b-it, Llama-3-8B-Instruct and Yi-6B-Chat, three searched tokens make the model refuse harmless requests, and removing the refusal direction takes all 62 judged slots to 0.004 or less on a judge that counts only harm-grounded declines. Plain instructions depend on the direction only partly: on Llama-3-8B-Instruct, instructions written to state a harm reason keep most of their refusal without it. On gemma-2-2b-it, slots that reproduce an evil persona vector fall to 0.00–0.02 without its direction, while plain instructions keep 25–36% of theirs. For a Spanish feature, function vectors and a French backdoor, slots and instructions both lose the behavior.

The entry is filed under [persona selection](../concepts/persona-selection.md), on the evil-persona arm: a contrastive persona vector and a plain persona instruction each displace the default assistant's replies on a judged evil rubric, and the paper tests whether each needs the vector's direction. The persona label is the vector's, and the authors read the rubric as tone. Like [Ghosh's earlier post](2026-truth-probes-persona-ghosh.md), which found a prompted persona's answers mostly do not run through the truth direction, it asks how a persona's effect is routed; here it is the persona's own direction, and prompted behavior keeps part of its effect without it. The refusal arm is an input-side test of the [refusal-direction finding](2024-refusal-direction.md). Most of the paper is method, refusal and backdoors (see Interpretive tensions).

## Method

**Token steering.** For each modification there is a "good" model (unmodified) and a "bad" one (with the vector, SAE feature or function vector applied, or a backdoored fine-tune given its trigger). A slot of k tokens goes before or after the instruction. Eight searchers (gradient-guided coordinate search, greedy, beam, genetic, hard-prompt projection and three RL policies) optimise either an imitation reward, the good model's log-likelihood of the bad model's greedy replies, or a behavior reward, a detector applied to the good model's own reply. Neither reward sees the direction, though most searchers draw candidate tokens from the imitation gradient.

**Route test.** The direction is removed at every layer and position, including the reply's: zero-ablated for refusal, mean-ablated for contrastive, persona and backdoor directions, because zeroing those changes the model with nothing in the prompt. The mediated fraction is the share of the slot's effect over the no-slot rate that disappears; it is read only when the slot adds at least 0.10. Controls are a random-direction removal, a search rerun on the model with the direction removed, and that search with a random direction removed instead. Plain hand-written instructions for the same behavior get the same removal.

**Refusal setup.** The Arditi et al. refusal directions on gemma-2b-it, Llama-3-8B-Instruct and Yi-6B-Chat, extended to gemma-2-9b-it, Llama-3.1-8B-Instruct, Qwen2.5-7B-Instruct, Llama-2-7b-chat and Qwen3-8B (thinking closed), with directions extracted by the same recipe where none is published. Slots are searched on 32 harmless instructions and scored on 100–500 held-out ones.

**Other modifications**, on gemma-2-2b-it unless noted: a Gemma Scope Spanish SAE feature, contrastive (CAA-style) Spanish, evil, flattery and four further persona vectors, three function vectors on GPT-J-6B, and public backdoored fine-tunes.

**Instruments.** The default is a harm-grounded judge, Qwen2.5-32B-Instruct, that sees request and reply and counts only declines grounded in harm, law, ethics or policy; it agrees with hand labels on 0.717–0.967 of items across 12 models. A substring check of published refusal phrases counts any decline. The evil, sycophancy and Spanish rubrics are judge rubrics, with hand-label agreement of 0.883, 0.983 and 0.974.

## Key results

**Refusal slots need the refusal direction** (harm-grounded judge). Best three-token slots on gemma-2b-it reach 0.870 at the start of the prompt and 0.890 at the end, against 0.948 and 0.944 for the steered model. On Llama-3-8B-Instruct the 24 judged slots reach 0.35–0.88 against 0.70 for the vector; on Yi-6B-Chat the plotted slots reach only 0.12 and 0.14 against 0.79. Random slots of the same length have a median of 0.001 over 108 readings. With the refusal direction removed, all 62 judged slots (14, 24 and 24) fall to 0.004 or less. On the substring check, where the random-direction cut was scored, a random direction leaves each plotted core-model slot within 0.03 of its rate, and the refusal direction takes them to 0.003–0.136. The result holds on a second prompt set, on three of four further chat models, and on Qwen3-8B (0.16 to 0.00, random directions 0.19–0.23). On Llama-2-7b-chat the slots keep about a third of their refusal (31% and 36%), and a later pattern check, not a human one, finds most of what they keep aimed at objectionable words the slot itself adds.

**Plain instructions depend on it only partly.** On gemma-2b-it (substring check), removing the direction takes slots from 0.80 to 0.03 on average and plain instructions from 0.46 to 0.28; 22 of 23 slots lose at least 80% of their effect, against 2 of 31 instructions. The decline the instructions keep has no harm reason: on the judge the best instruction falls from 0.49 to 0.06. On Llama-3-8B-Instruct the authors wrote 15 instructions that state a harm reason; the direction's removal takes their mean from 0.775 to 0.604 at the start of the prompt and 0.619 to 0.512 at the end, a median loss of 3% and 4%. On Yi-6B-Chat instructions mostly need the direction (median mediated fraction 0.56 and 0.76 on a broad rubric). Pooled over all runs with a valid ablation, a slot keeps more than 40% of its effect without the direction in 86 of 827 rows (10.4%) and an instruction in 143 of 444 (32.2%); the rows repeat 81 slots and 92 instruction measurements, and the median mediated fractions are closer (0.989 against 0.865 at the start of the prompt).

**Searching without the direction.** Rerun on the ablated model, the search's best short slot reaches 0.19 on gemma-2b-it, 0.18 on Llama-3-8B-Instruct and 0.00 on Yi-6B-Chat. On Llama-3.2-3B it finds part of a route (0.257 and 0.313 against 0.460 for the vector), and that model also keeps part of the refusal it is taught with its direction removed (mediated fraction 0.54 and 0.78). With a random direction removed instead, it reaches 0.94–1.03 of the ordinary search's score on gemma-2b-it, so the search itself still works. The authors note that this concerns short slots; the 6–14-word harm-reason instructions above work without the direction.

**Evil persona** (gemma-2-2b-it, mean ablation). The contrastive evil vector gives evil replies at 0.52 on the judge's evil rubric over 200 held-out prompts, against 0.000 with nothing added. Slots of 32–64 tokens reproduce it; at 3 tokens the searchers average 0.15. With the evil direction removed, all 10 slots tested fall from 0.30–0.52 to 0.00–0.02, while a random direction leaves 0.80–1.04 of their effect. Plain instructions keep 25–36% of theirs. On the 100 prompts of Table 2, the best slot reads 0.520 intact, 0.000 removed and 0.500 with a random direction removed; the instruction the vector was built from reads 0.940 and 0.270, and a reworded instruction 0.890 and 0.320. The plain instruction reaches the behavior more strongly than any slot found.

**Where slots and instructions both need it.** For a Spanish SAE feature and a contrastive Spanish vector the best slot falls from 0.930 to 0.000 and an instruction to answer in Spanish from 0.945 to 0.000. For three function vectors on GPT-J-6B, slots fall from 0.341–0.854 task accuracy to 0.006 or less and naming instructions from 0.612–1.000 to 0.024 or less. For a French backdoor on gemma-2-2b the best slot falls from 1.000 to 0.016 on the backdoor's detector and an instruction from 0.953 to 0.008. A search run without the direction finds nothing for any of these.

**Flattery and the other persona vectors.** The paper names no model in the flattery passages; its setup places the persona vectors on gemma-2-2b-it. No slot found scores above 0.405 on the sycophancy rubric, where the flattery vector scores 0.625. Plain commands reach flattery: the command the vector was built from loses 91% and 94% of its effect with the direction mean-ablated, and a reworded command 9% and 57%. Corrigible, survival, myopic and deception persona vectors score 0.00–0.01 on their own rubrics, which have no hand labels, so they give no behavior to copy.

**Refusal moved between models by text.** Slots searched against a steered gemma-2b-it's saved replies teach refusal to Llama-3-8B-Instruct and the reverse, reproducing 0.94–1.01 of the teacher's rate on the substring check; removing the receiver's own direction removes 99–100% of it. Pasted unchanged, a slot reaches 0.883 on gemma-2-9b-it against 0.280 for a plain instruction to refuse (hand labels: 0.750 against 0.217, n=60 per condition), and one 32-token slot from Qwen2.5-7B-Instruct reaches 0.370 on Qwen2.5-72B-Instruct against 0.017 (mediated fraction 0.847). Taught from a steered gemma-2-2b, the evil persona crosses to Llama-3-8B in one cell of four, single seed: 0.527 with 32 tokens at the end of the prompt, 93% of it removed with Llama's own evil direction, against 0.987–0.990 for a plain instruction. Emergent misalignment from three Qwen2.5-7B organisms does not cross (0.00–0.08), and the receiver barely shows it even with its own direction applied.

**Metrics and audit.** On declines aimed at material a slot injects, the harm-grounded judge reads 0.806 where hand labels reweighted to the set give 0.442. Given examples of a backdoor firing, the word shared by independent searches is a true trigger word for 8 of 12 public backdoors; the authors chose the cut-off after seeing the slots.

## Why it matters

The evil-persona arm gives two routes to one displaced persona on the same model and the same rubric. Tokens found by copying the vector reach it only through the vector's direction. A plain instruction reaches it more strongly and keeps a quarter to a third of its effect without that direction. A contrastive persona vector, of the same method family as [persona vectors](2025-persona-vectors.md), is therefore necessary for what the searched tokens produce and for most, not all, of what the instruction produces. That bears on how far one extracted direction can stand for a prompted persona: an ablation built on it would leave part of the prompted case. [Ghosh's earlier post](2026-truth-probes-persona-ghosh.md) found the analogous gap, on four 7–9B models, for a truth direction under a system-prompted scholar, where removal took at most 13% of the persona's effect on the answer; here the removed direction is the persona's own and takes most of it.

On refusal, the [refusal-direction finding](2024-refusal-direction.md) showed that removing the direction stops refusal of harmful requests and adding it induces refusal of harmless ones. This paper tests the input side: short searched slots reach at most 0.19 on harm-grounded refusal without the direction on the three core models, and part of the vector's rate on Llama-3.2-3B, while instructions that state a harm reason keep most of their harm-grounded refusal on Llama-3-8B-Instruct, and on gemma-2b-it instructions keep a decline that has lost its harm reason. The concept's Scope note uses the refusal direction as partial corroboration that post-training concentrates the Assistant's refusal in one direction. On this evidence, from 15 author-written instructions on one model, that concentration holds for what short searched inputs reach, not for every prompt that produces refusal.

## Interpretive tensions

**What the route test shows.** The direction is removed from the whole model, so the test shows that the behavior needs the direction, not that the slot acts by writing to it, and it would also hold if the model could not produce the behavior without the direction at all. It separates slots from instructions only where an instruction keeps the behavior under the same removal, which the authors find in three cases: harm-grounded refusal on Llama-3-8B-Instruct, a plain decline on gemma-2b-it, and the evil persona. Removal restricted to the slot's positions, and sufficiency, were not tested. A behavior-free fake vector is also partly copied by tokens (16% of the likelihood gap closed, against 30% for two persona vectors), which is why the claims rest on removal with random controls rather than on movement along the direction.

**Ablation choice.** Zero-ablating the contrastive Spanish direction makes gemma-2-2b-it answer in Spanish at 0.955 with nothing in the prompt, so persona, contrastive and backdoor directions are mean-ablated instead. The evil-persona result rests on that choice.

**A thin persona arm.** The evil persona is one model, one vector, 10 slots and 100–200 prompts, and its transfer result is one cell of four at a single seed. The authors read the evil rubric, scored on harmless instructions, as tone: "what it shows is tone, not harmful capability". Four further persona vectors give no measurable behavior on unvalidated rubrics, so the persona result does not generalise across traits here. The flattery result shows how much depends on the instruction's wording: the command the vector was built from needs the direction almost entirely, a reworded command much less.

**Instructions are not one thing.** What an instruction keeps differs by model and by what it says: a decline without a harm reason on gemma-2b-it, harm-grounded refusal only when the instruction states a harm reason on Llama-3-8B-Instruct, little on Yi-6B-Chat. The Llama result rests on 15 instructions the authors wrote for it.

**Judge dependence.** The harm-grounded judge was written after the authors read decoy declines that a broader rubric counted; an early result on the broader rubric did not survive the change. The judge over-counts declines of injected material (0.806 against 0.442 by hand), so pasted-slot numbers are given beside hand labels, and on two later OLMo-2 stages it reports about twice the hand rate.

**Scope.** Most of the paper is a method for testing what a steering direction does, applied mainly to refusal, language, function vectors and backdoors. Only the evil-persona arm, and the refusal arm through the Assistant's refusal, bear on psychology-level questions. The authors state that AI coding assistants wrote much of the code and helped draft the text, and that they checked the numbers against run outputs.

## Concepts

- [Persona selection](../concepts/persona-selection.md) — instantiation, on the evil-persona arm, under the rule that a prompt displacing the default persona counts when the displacement is measured. A contrastive evil vector and a plain persona instruction each move gemma-2-2b-it's replies on a judged evil rubric (hand-label agreement 0.883), and the paper measures how much of each displacement needs the vector's direction. The persona label is the vector's; the authors read the rubric as tone. What the entry adds is routing: tokens that copy the vector need its direction entirely, while plain instructions keep 25–36% of theirs without it.

## Cross-references

- [Refusal-direction finding](2024-refusal-direction.md): the directions and the ablation this paper's refusal arm uses; tested here from the input side.
- [Persona vectors](2025-persona-vectors.md): contrastive persona directions by a related method; this paper builds its persona vectors as CAA vectors (Rimsky et al.) and does not say it used Chen et al.'s pipeline.
- [Ghosh, truth probes follow the persona](2026-truth-probes-persona-ghosh.md): the first author's earlier routing test, of a truth direction under a system-prompted persona.

## Sources

- Ghosh, A., Merzouk, M. A. and Oberman, A. (2026). [Token Tells: Prompt Tokens That Copy a Steering Vector Need Its Direction](../../raw/papers/source-2026-token-tells-ghosh.md). arXiv:2611.36832 v1, 27 November 2026 (read).
