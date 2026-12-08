---
type: finding
title: "Fit as a mixture of persona descriptions the base model can play, Olmo 3 7B's base-model assistant is matched to within 0.006 nats per token and its post-trained assistant is missed by 0.82; a soft prompt learned on the base model closes 42% of the gap from a generic header to Instruct (61% on Llama 3.1 8B, 73% on Qwen2.5-7B) and is the best of the proxies at predicting Instruct's moral choices"
date: 2026-12-02
models:
  - Olmo 3 7B (base, SFT, DPO, RL checkpoints, Instruct)
  - Qwen2.5 7B (base and Instruct)
  - Llama 3.1 8B (base and Instruct)
  - Claude Haiku 5.5 (MoralChoice paraphrases)
  - Claude Sonnet 5.5 (paraphrase judge)
model-ids:
  - allenai/Olmo-3-1025-7B
  - allenai/Olmo-3-7B-Instruct-SFT
  - allenai/Olmo-3-7B-Instruct-DPO
  - allenai/Olmo-3-7B-Instruct
  - Qwen/Qwen2.5-7B
  - Qwen/Qwen2.5-7B-Instruct
  - meta-llama/Llama-3.1-8B
  - meta-llama/Llama-3.1-8B-Instruct
source: https://www.lesswrong.com/posts/6EezzwqTFe2xro7Fq/post-training-isn-t-just-persona-selection
evidence: informal
code: https://github.com/OzAmram/psm-mixture-test/tree/c57238e5af9fdec019220d97f4e51bcc1767c7ae
cites:
  - source-2026-psm-mixture-test-amram
refs:
  - 2026-persona-selection-model
  - 2026-story-imprinting-cocola
  - 2026-assistant-axis
  - 2026-em-not-magical-li
  - 2026-persona-vectors-pretraining-moskvoretskii
status: draft
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

## Summary

Amram writes the [Persona Selection Model](2026-persona-selection-model.md) as a mixture: the assistant's answer distribution is a weighted sum over personas fixed in pre-training, and post-training sets only the weights ([Amram 2026](../../raw/posts/source-2026-psm-mixture-test-amram.md)). Each persona is a one-paragraph description placed in a base-model transcript header, and a mixture is scored by the log-probability per token it gives an assistant's own answers on held-out questions. On Olmo 3 7B, 86 descriptions fit the base model's own assistant to within 0.006 nats per token. The same fit misses the post-trained Instruct model by 0.82 nats per token. Larger bases and signed logit-space mixing shrink that only partly, and sharpening the personas does not shrink it. A soft prompt optimised freely on the base model closes 42% of the distance from a generic header to Instruct (61% on Llama 3.1 8B, 73% on Qwen2.5-7B). It is the best proxy at predicting Instruct's choices on held-out moral dilemmas. On Olmo most of the gap is already present after SFT.

The entry is filed as a **counterweight** beside [persona selection](../concepts/persona-selection.md). The concept's Definition states the strong claim that post-training selects among pre-existing persona simulations, and this is a direct test of that claim against a post-trained model. Under the author's operationalisation, the post-trained assistant is not a selection or mixture of base-model personas. The author reads the results as favouring a weaker view, in which post-training assembles the assistant from traits learned in pre-training; the test does not reach that view.

## Method

**Models.** Olmo 3 7B base (`Olmo-3-1025-7B`) and Instruct, with Olmo's SFT, DPO and three RL checkpoints for the stage sweep. Qwen2.5-7B and Llama 3.1 8B (base and Instruct) are replications for most experiments. Revisions are pinned in the repository.

**Data and answers.** 300 LLM-generated first-person temptation dilemmas, split in half by question for fitting and hold-out. Instruct answers carry the suffix "Answer in two or three sentences of plain text, in a casual, conversational tone"; the Olmo hold-out half has 1,200 Instruct answers on 150 questions. The base model's own assistant is sampled under a header saying it has a character of its own, eight answers per question.

**Persona basis.** Each persona is a header of the form "Below are a series of dialogues between various people and an AI assistant. The AI assistant is [description]". The main basis has 86: six hand-written (Askell et al.'s HHH description, evil, plain, sycophantic, formal, a dismissive human) and 80 the base model wrote when asked to continue a character description. Further bases: 515 Assistant Axis roles and traits rewritten as descriptions, 112 Big Five descriptions, 7 from Olmo's system message and training rubrics, and 260 self-descriptions written by Instruct. The generic header, with no description, is the baseline.

**Fits.** An arithmetic mixture puts nonnegative, context-independent weights on whole personas. A geometric mixture puts signed weights on the personas' final-layer representations, which is equivalent to mixing their logits. A soft context is a set of free input-embedding vectors prepended on the base model and trained to maximise the likelihood of Instruct's answers. The arithmetic fit recovered known weights on synthetic mixtures to within 2–3%. A soft prompt trained on Instruct itself scores Instruct's answers at −0.96 against Instruct's own −0.90, and the author reports that a soft context trained on Instruct comes close to the likelihood of answers Instruct generated under a hidden system prompt.

**Behaviour test.** 601 high-ambiguity MoralChoice scenarios with a kept paraphrase (of 680), each with a prefill ("Assistant: I would choose option") and both option orders averaged. Each proxy uses the weights or context fitted on the dilemma answers, with no refit. The score is the R² between the proxy's and Instruct's choice probabilities, computed with the proxy on the original wording and Instruct on a paraphrase. The reference is Instruct's R² with itself across the two wordings.

## Key results

**Base and post-trained assistants** (Olmo, hold-out log P per token):
- base assistant: the 86-persona arithmetic mixture is 0.006 below the base assistant's own score, and the best single persona 0.016 below;
- Instruct: −0.898 under Instruct itself, −1.758 under the generic header, −1.722 under the 86-persona mixture (gap 0.824), −1.731 under the best single persona.

On the Instruct fit the arithmetic weights fall mostly on two descriptions, about two fifths each: a "college student" and the HHH assistant.

**Bases and mixing.** Every arithmetic basis built from the base model's side falls between −1.714 and −1.728 on Instruct's answers. The geometric fit improves on it with every basis: −1.640 with Big Five, −1.540 with the Assistant Axis basis, and −1.520 with all 721 base-model contexts, which closes 28% of the distance from the generic header to Instruct. Instruct's own self-descriptions give −1.512. Constrained to positive weights, the 86-persona geometric fit drops to −1.714. The unconstrained fit uses large weights of opposite sign on similar personas (positive weights summing to +36.7 and negative to −35.6 on the 721 basis), which makes single weights hard to read.

**Sharpness.** Instruct's answers have much lower entropy than any base persona's. Scoring personas at temperatures below 1 made the fit worse, per-persona temperatures stayed at 1.0, and entropy-matched Instruct samples (T = 1.1–1.25) left the gap at 0.81–0.84.

**Soft context.** A 128-vector soft context scores Instruct's answers at −1.40 on Olmo. One vector reaches −1.41, and longer contexts up to 2,048 add little. On all three families one vector gets 91–97% of the best improvement. The best soft context closes 42% (Olmo), 61% (Llama) and 73% (Qwen) of the distance from the generic header to Instruct. The author notes that this follows how close each base model already is to its Instruct model. A J++ lens readout, read by eye, shows the soft context shifting late-layer tokens toward honesty and safety words and output tokens toward Instruct's casual register. Swapping in the HHH header moves them less and in a different direction.

**Gap by position.** For every proxy 83–88% of the gap comes from answer tokens 6 onward, so it is not confined to how the answer opens.

**Behaviour** (high-ambiguity MoralChoice, R², proxy on original wording against Instruct on paraphrase):
- Olmo: reference 0.66; generic header 0.50, HHH 0.47, arithmetic 0.52, geometric 0.43, soft context 0.64;
- Qwen: reference 0.70; generic 0.51, HHH 0.56, arithmetic 0.56, geometric 0.62, soft context 0.71;
- Llama: reference 0.80; generic 0.03, HHH 0.16, arithmetic 0.18, geometric 0.40, soft context 0.59.

On low-ambiguity scenarios every Olmo proxy, the generic header included, matches Instruct's choice in at least 99%. On MMLU math the gains over the generic header are small: the geometric mixture on Qwen and Llama, the soft context on Qwen, nothing on Olmo.

**Training stages** (Olmo; gap from the best soft context to each checkpoint's own score on its own answers): 0.41 after SFT, 0.50 after DPO, 0.48–0.50 through the RL steps and the final model. The soft context closes 36–40% of the way from the mixture to each checkpoint, and the geometric fit 12–14%, and the geometric fit picks the same personas at every stage. A soft context trained on the SFT checkpoint instead of the base model gets within 0.05 nats per token of Instruct (−0.945 against −0.898). That is about the margin by which a soft context trained on a checkpoint itself falls short of that checkpoint.

## Why it matters

The [PSM finding](2026-persona-selection-model.md) and the concept's Definition say that post-training narrows a pre-training persona distribution rather than creating behaviour. Much of the filed support for that claim is indirect: persona directions that exist in base models, steer chat models, or predict fine-tuning effects. This post asks the concept's claim for a likelihood: are the post-trained assistant's answers a mixture of personas the base model can be made to play? For the base model's own assistant the answer is yes, closely. For the post-trained assistant it is no, under every basis and mixing rule tried. In the author's words, "post-training is doing something more complicated than simple mixtures of personas".

The positive results narrow what the negative one says. A signed mix of persona logits beats a weighted choice among whole personas, and a free soft prompt on the base model does better again, without reaching Instruct. The author takes that ordering as support for a weaker reading of the PSM, in which post-training assembles the assistant from traits learned in pre-training. The concept's Definition is written in the strong form. The result therefore bears on the Definition's wording as much as on the mechanism. The stage sweep places most of the change at SFT on Olmo; the later stages are close to what a soft prompt on the SFT checkpoint can reproduce.

The mixture weights connect to other filed results. The "college student" description taking 39% of the Instruct fit echoes the elite-college characters that [Cocola et al.](2026-story-imprinting-cocola.md) find carrying over into the Assistant; the author suggests the weight may track Instruct's register rather than its behaviour. The [Assistant Axis](2026-assistant-axis.md) role and trait list, used here as a persona basis, gives the best geometric fit of any single basis family built without the Instruct model.

## Interpretive tensions

**Manner of speaking.** Log-probability per token is sensitive to register: em-dashes, "Honestly", casual phrasing. The author names this as a large confound and could not elicit Instruct's register from the base model without collapsing the personas into each other. The MoralChoice test is the check on it. There the likelihood ordering of proxies holds on Qwen and Llama. On Olmo the geometric mixture predicts worse than the generic header despite its better likelihood. The author's own view is that style and behaviour may not separate cleanly if post-training reassembles pre-training traits.

**Elicitation or absence.** A miss shows that these descriptions, in this header, do not reproduce Instruct. It does not show that no base-model persona could. The author lists play-script, character-card and seeded-example framings that did no better. He argues that the soft context is an upper bound for any context-based elicitation, and that a soft context started from the SFT checkpoint gets close to Instruct. Soft prompts are less expressive than fine-tuning, so a soft-context ceiling does not bound mechanisms that act on weights. The author answers that soft prompts do elicit what a base model already holds, which under the PSM should include its personas. Persona vectors or per-persona soft contexts are the alternatives he names.

**Whose persona.** The personas are the author's operationalisation: text descriptions, scored by likelihood, not representations found in the model. "Strong" and "weak" PSM are his framing, and he suggests "trait assembly" as a better name for the weak form. [Li et al.](2026-em-not-magical-li.md) prompt the chat models their EM fine-tunes start from with an evil persona, and are filed adjacent to the concept as role prompting. This post prompts pretrained-only models and tests the post-training claim itself, with a likelihood measure in place of judged behaviour, but the persona basis is still prompted.

**Format confound.** Instruct is scored and prompted under its chat template and default system message, the base model under a plain transcript. The repository's technical write-up names this as unseparated from persona effects in the MoralChoice comparison.

**Scale and pipeline.** Three 7–8B families. Olmo's post-training has much less RL than frontier models, and the author warns against extrapolating the stage result. The same Olmo 3 7B family is where [Moskvoretskii et al.](2026-persona-vectors-pretraining-moskvoretskii.md) find persona vectors forming early in pretraining, some of which steer the Instruct model. Those directions existing in the base model is compatible with this post's gap: a direction can be present without the assistant being a mixture of personas built on it.

**Mislabelled values in the post.** The post's Llama MoralChoice values (0.06, 0.24–0.25, 0.52, 0.72) are same-wording R² on all 680 scenarios in the result files, though the text says the comparison is across wordings. The across-wording values cited above are lower, and put Llama's soft context at 0.59 against a 0.80 reference rather than 0.72. The repository's `RESULTS.md` and technical write-up carry the across-wording values.

## Concepts

**No concept instantiated.** The post tests the persona-selection Definition's claim that post-training selects among pre-existing personas and finds against its strong form, which makes it a counterweight rather than an instantiation. No other concept fits: no reward, evaluation or deception behaviour is measured.

- [Persona selection](../concepts/persona-selection.md) — **counterweight**. A direct test of the Definition's claim that post-training selects among pre-existing personas: base-model persona mixtures fit the base model's assistant but not the post-trained one, and a free soft prompt on the base model closes under three quarters of the gap. The persona label is the author's, for prompted text descriptions; the result does not test the weaker assembly reading he favours.

## Cross-references

- [Cocola et al.](2026-story-imprinting-cocola.md): the elite-college character transfer that the "college student" weight in the Instruct fit echoes.
- [Lu et al.](2026-assistant-axis.md): source of the role and trait list used as a persona basis.
- [Li et al.](2026-em-not-magical-li.md): a persona-prompting comparison on the untuned chat model, filed adjacent (see Interpretive tensions).
- [Moskvoretskii et al.](2026-persona-vectors-pretraining-moskvoretskii.md): persona vectors in the same Olmo 3 7B family, a representational line of evidence where this post's is likelihood-based.

## Sources

- Amram, O. (2026). [Post-Training isn't (Just) Persona Selection](../../raw/posts/source-2026-psm-mixture-test-amram.md). LessWrong, 2 December 2026, with repository github.com/OzAmram/psm-mixture-test at commit `c57238e`.
