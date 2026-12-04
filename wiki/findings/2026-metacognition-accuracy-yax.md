---
type: finding
title: Ten 3–9B open models trained with a LoRA and probe to predict their own multiple-choice accuracy track output consistency more than accuracy on held-out MMLU-Pro and MedMCQA topics (Δr −0.12) and accuracy more on near-training arithmetic (Δr +0.27); with the probe at mid-network the arithmetic accuracy tracking largely disappears while consistency tracking holds
date: 2026-09-27
models:
  - Qwen2.5-7B
  - Qwen2.5-7B-Instruct
  - Qwen3.5-9B-Base
  - Qwen3.5-9B
  - Llama-2-7b-chat
  - Llama-3.2-3B-Instruct
  - phi-4
  - Mistral-7B-Instruct-v0.3
  - Ministral-3-3B-Instruct
  - Ministral-3-8B-Instruct
model-ids:
  - Qwen2.5-7B
  - Qwen2.5-7B-Instruct
  - Qwen3.5-9B-Base
  - Qwen3.5-9B
  - Llama-2-7b-chat
  - Llama-3.2-3B-Instruct
  - phi-4
  - Mistral-7B-Instruct-v0.3
  - Ministral-3-3B-Instruct-2512
  - Ministral-3-8B-Instruct-2512
source: https://arxiv.org/abs/2609.33886
cites:
  - source-2026-metacognition-yax
refs:
  - 2023-alignment-for-honesty-yang
  - 2024-looking-inward-binder
  - 2026-strangers-to-themselves-blandfort
  - 2026-introspect-bench-naphade
  - 2026-introspection-reality-check-singh
  - 2026-introspection-causal-bypass-tang
  - 2025-biology-of-a-large-language-model
  - 2026-introspection-probing-rubin
  - 2026-self-modeling-zeng
  - 2026-knowing-without-naming-xia
status: draft
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

## Summary

Yax, Palminteri and Oudeyer train ten open-weight models, 3B to 9B and all
quantised to 4 bits, to predict before answering how much probability they
will put on the correct option of a factual multiple-choice question
([Yax et al. 2026](../../raw/papers/source-2026-metacognition-yax.md)). A
QLoRA adapter and a linear probe on the final hidden state are trained on
category-disjoint training splits of five dataset variants. On the test
splits, the trained confidence correlates with accuracy at r = 0.73 ± 0.03,
against r = 0.04 ± 0.01 for the untrained models' verbal estimates; the two
differ in readout as well as in training. The paper's result is what the
trained confidence tracks. On held-out MMLU-Pro and MedMCQA topics it follows
output consistency, the concentration of the model's option distribution,
more closely than accuracy (Δr = −0.12 ± 0.01), so it stays high on questions
the model answers wrongly with confidence. On held-out arithmetic, whose test
category lies between training categories, it follows accuracy
(Δr = 0.27 ± 0.06). Consistency tracking carries over to other datasets and
accuracy tracking does not. With the probe moved to mid-network, consistency
tracking holds and the arithmetic accuracy tracking largely disappears.

**No concept instantiated.** The entry sits beside
[introspection](../concepts/introspection.md) as adjacent, on the
knowledge-boundary line the concept draws with
[Alignment for Honesty](2023-alignment-for-honesty-yang.md). Like that paper it
trains a signal about the model's own knowledge on labels from the model's
own accuracy. Unlike it, it asks what the trained signal follows. It finds a
statistic of the output distribution, not correctness, wherever the questions
are new. That is the first-order readout the concept's evidentiary bar
separates from introspection, and the paper runs no control that would show
even privileged access.

## Method

**Questions and splits.** MMLU-Pro (4- and 10-option variants), MedMCQA
(4 options) and a custom arithmetic set of 120,000 "What is a ∘ b?" questions
with +, − and ×, in 4- and 10-option variants whose distractors keep the
correct answer's first and last digits. Each variant is split by category,
about 90/10, by a random search that also balances each model's accuracy
across the split. The test categories are computer science, history and
philosophy (MMLU-Pro), ophthalmology, physiology and skin (MedMCQA), and
easy multiplication (arithmetic, with easy addition and subtraction and the
medium and hard categories in training). The five test splits hold 38,581
questions (§2.1, App. A, C).

**Accuracy and consistency.** No answers are sampled. One forward pass on the
question, its options and `Answer : Option (` gives the next-token
distribution over option letters. Accuracy is the probability on the correct
letter, a soft score. Output consistency is one minus the entropy of that
distribution divided by log of the number of options: 1 when all mass is on
one option, 0 when it is uniform. The two coincide when the model concentrates
on the right answer and diverge when it concentrates on a wrong one (§2.3,
App. B).

**Confidence.** Before training, a pre-prompt asks the model for its
percentage chance of being right, with the cue `Accuracy prediction:`; five
greedy tokens are generated and a single number followed by % is parsed,
otherwise the response is dropped. There is no chat template for any model.
After training, confidence is a sigmoid of the linear probe on the last hidden
state, over the same pre-prompted input. The model is never asked to answer
in that prompt (§2.3, App. B).

**Training.** QLoRA adapters and the probe are trained with an MSE loss to
predict the untrained model's accuracy, for one epoch on MedMCQA and
arithmetic and eight on MMLU-Pro, five runs per model and dataset. The
adapters serve only the confidence readout; the authors say the adapted
network can no longer answer (§2.4, App. D).

**Measures.** Δr is the Pearson correlation of confidence with accuracy minus
its correlation with consistency over a test split: positive when confidence
follows accuracy more. Δe is the same comparison per question, in absolute
error, positive when confidence lies closer to consistency. Distance to
training data is the mean cosine distance from a test question to its 100
nearest training questions under Qwen3-Embedding-0.6B. Δr uncertainty is the
s.e.m. across the ten models, each averaged over five runs; the §3.1
correlations give s.e.m. across models and datasets. No significance tests
are reported (§2.5, Fig. 2–4 captions).

## Key results

**Training gain, with a confound (§3.1).** Verbal confidence before training
correlates with accuracy at r = 0.04 ± 0.01 across models and datasets;
trained confidence at r = 0.73 ± 0.03. The authors state the gain holds for
every model and dataset, and concede the baseline and trained readouts differ
in format as well as training.

**Which signal, by dataset (§3.2).** For Qwen3.5-9B on MedMCQA4 (first run),
trained confidence against accuracy is U-shaped: it matches accuracy on
questions answered right with high probability and overestimates it on many
questions with accuracy near zero, where the model reliably picks the same
wrong option. It never predicts below chance. Against consistency the relation
is nearly linear (r = 0.94 against 0.81 with accuracy). On Math4 the same
model tracks accuracy (r = 0.99) and consistency less (r = 0.84). Across
models, Δr is −0.12 ± 0.01 on the MMLU-Pro and MedMCQA test splits and 0.27 ±
0.06 on the arithmetic ones.

**Across datasets (§3.3).** In a five-by-five train–test design, models trained
on arithmetic track accuracy on either arithmetic variant (Δr = 0.23 ± 0.07)
and consistency on MMLU-Pro and MedMCQA (Δr = −0.14 ± 0.02). Models trained on
MMLU-Pro or MedMCQA track consistency on every test set (Δr = −0.13 ± 0.02).

**By distance (§3.4).** With accuracy, consistency and confidence averaged
over the ten models and five runs, the authors report that Δe rises with a
test question's distance from the training set for every training dataset. The
pooled linear fit is r = 0.49 across the 5 × 38,581 points (§3.4, Fig. 4
caption).

**Over training (App. E).** On MMLU-Pro and MedMCQA the correlation with
consistency peaks early and stays; Δr then rises toward accuracy on the
training split while staying negative on the test split. On arithmetic, Δr
turns positive on both splits early. The paper states these in prose about
Figure 5 and gives no values, and the MedMCQA runs for this appendix used
eight epochs, not one.

**Mid-network probe (App. F).** All models were retrained with the probe at
the middle of the stack, LoRA rank doubled to keep the parameter count, to
test whether consistency tracking is leakage from the logits. Trained
confidence correlates with accuracy at r = 0.55 ± 0.04, below the end probe.
On MedMCQA4, Qwen3.5-9B's confidence still follows consistency (r = 0.88) over
accuracy (r = 0.76). Across models the consistency lead is −0.13 ± 0.01
mid-network against −0.12 ± 0.01 at the end. The text names no datasets for
this pair; the end value equals §3.2's for the MMLU-Pro and MedMCQA test
splits. On arithmetic, accuracy tracking largely goes: Δr = 0.02 ± 0.02 in
distribution and 0.01 ± 0.02 on arithmetic in the cross-dataset design, for
what the text implies are the arithmetic-trained models; these still track
consistency elsewhere, at about half the end probe's lead (−0.07 ± 0.02
against −0.14 ± 0.02). The distance fit falls to r = 0.07. The authors read
this as ruling out logit leakage for consistency tracking, and suggest
accuracy tracking may arise in later layers; they say the paper does not
locate either signal.

## Why it matters

**It asks the question Alignment for Honesty left open.** That [2023
paper](2023-alignment-for-honesty-yang.md) trained a model to decline
questions its own samples got wrong, and its entry notes that nothing showed
what the decline is read from. This paper trains on the same kind of label, a
model's own accuracy, and measures what the learned signal follows. Where the
questions are new, it follows how concentrated the model's answer distribution
is. So the trained signal does not separate a confident right answer from a
confident wrong one, which is the case calibration training is meant to catch.
The abstract draws that consequence for calibration training itself. The
format results differ: Alignment for Honesty's decline barely transferred to
multiple choice, while this paper uses only multiple choice, so the two cannot
be set side by side on transfer.

**A decomposition of trained self-knowledge, not a test of access.** The
self-prediction entries beside introspection
([Binder et al.](2024-looking-inward-binder.md),
[Naphade et al.](2026-introspect-bench-naphade.md),
[Blandfort et al.](2026-strangers-to-themselves-blandfort.md)) ask whether a
model predicts itself better than an outside predictor does. This paper runs
no such comparison: no other model, no probe on question embeddings alone, no
untrained probe. What it adds is a split of what a trained self-estimate
carries. One part reads the concentration of the model's own option
distribution and transfers. The other part learns how well the model does on
nearby training questions and stays local. The authors call these first-person
and third-person metacognition. On the [reality-check
finding](2026-introspection-reality-check-singh.md)'s terms, neither is
second-order: the first is a first-order readout of the answer computation,
and the second is not privileged, since an outside observer with the same
training data could learn it.
That finding's worry, that self-derived labels can be predicted from input
embeddings alone, is close to what the authors themselves propose for the
second signal, which they call implicit contamination. Neither is tested here.

**Where the signals sit.** The mid-network retrain answers one alternative.
Consistency tracking is not only the end probe reading the logits, since a
probe halfway up recovers it as well, where only the layers below can
contribute. It does not show a separate monitoring process: a mid-stack
representation that predicts how peaked the output will be is the kind of
first-order signal the evidentiary bar describes. The [biology
paper](2025-biology-of-a-large-language-model.md)'s default "can't answer"
circuit, suppressed by familiarity, is one mechanism a consistency-like signal
could come from. This paper has no circuit analysis, so that link is this
entry's conjecture.

## Interpretive tensions

**"First-person" is the authors' reading.** The discussion says consistency
tracking reads how concentrated the model's own beliefs are, and calls that
first-person. What is measured is that a trained probe on a pre-prompted input
correlates with the entropy of the base model's option distribution on a
different prompt, in a network whose adapter has changed it. That is
prediction of one's own output statistic, closer to Binder-style
self-prediction than to reading a state in the same pass. The authors' case
for it as the better basis of confidence is an argument: "a model may hold a
false belief as firmly as a true one". They also draw a human comparison
(Caziot and Mamassian 2021) and flag that the two studies define consistency
differently.

**The distance result leans on arithmetic.** The near-training accuracy
tracking comes mainly from the arithmetic sets, whose single test category sits
between training categories. Under the mid-network probe it largely vanishes and
the distance fit falls from 0.49 to 0.07. The per-question analysis averages
over all ten models and five runs, so it shows no model's own trade-off.
Distance comes from one embedding model, which the authors list as a
limitation.

**The gain over the baseline is not a training effect alone.** The pre-training
estimate is five greedy tokens with no chat template, so instruction-tuned
models get raw text, and unparseable answers are dropped without a reported
count. The post-training estimate is a probe. The authors say the comparison
only builds the models the rest of the paper studies.

**Accuracy is soft.** Accuracy is the probability on the correct letter, not a
graded answer. Accuracy and consistency are both functions of the same
distribution. Both are near 1 when the model concentrates on the right
answer and diverge most when it concentrates on a wrong one, so Δr chiefly
measures how confidence behaves on confidently wrong questions.

**Scope.** Factual multiple choice without chain of thought, 4-bit models of 3B
to 9B, no significance tests. Appendix F and §3.3 give different end-probe
values for what appears to be the same cross-dataset quantity (−0.12 and
−0.13). The paper says code will be available, and a public
repository exists (see the stub).

## Concepts

**No concept instantiated.** The finding is adjacent to introspection without
meeting its Definition; the bullet below says how. It is an example of
trained metacognitive monitoring, which the concept's Scope
note names as a bordering concept that may need an entry of its own.

- [Introspection](../concepts/introspection.md) — **adjacent**, on the
  knowledge-boundary line under "What this concept is not", as
  [Alignment for Honesty](2023-alignment-for-honesty-yang.md) is. Its labels
  come from the model's own accuracy and it trains a readout of them without
  testing access. Two things could seem to lift it over that line, and
  neither does. Its trained signal is not a self-report at all, but a probe
  with an adapter. And the quantity it is found to follow, the concentration
  of the option distribution, is an output statistic, the kind of thing the
  Definition sets apart from access to internal states. With no other-model
  or input-only control, it does not establish privileged access either. Its
  contribution to the concept is negative and specific: off the training
  distribution, a trained "do I know this" signal is a reading of how peaked
  the answer is.

## Cross-references

- [Small open models fine-tuned to report their own neurons](2026-introspection-causal-bypass-tang.md)
  (Tang et al.) — another trained self-readout, where reports follow the
  target on natural text but not under intervention. This paper runs no
  intervention, so it cannot say whether its probe depends causally on the
  option distribution it tracks or on question features that predict it.
- [Rubin et al.](2026-introspection-probing-rubin.md), on probe decoding
  against zero-shot report, which bears on this paper's verbal-against-probe
  baseline; [Zeng et al.](2026-self-modeling-zeng.md), a self-modelling
  benchmark with training; and [Xia et al.](2026-knowing-without-naming-xia.md),
  on items recognised but not nameable, the other entry on the
  knowledge-boundary line.
- Cited and not filed here: Kadavath et al. 2022 ("Language models (mostly)
  know what they know", arXiv:2207.05221), whose prospective setup and probe
  this paper follows; Kumaran 2026 ("Reported confidence in LLMs tracks
  commitment more than correctness", arXiv:2606.29490); Gaven et al. 2025, the
  QLoRA implementation. Titles from the paper's reference list.

## Sources

- Yax, N., Palminteri, S., & Oudeyer, P.-Y. (2026).
  [LLMs learn different forms of metacognition when trained to predict their
  own accuracy](../../raw/papers/source-2026-metacognition-yax.md).
  arXiv:2609.33886, v1 27 September 2026, read at v2 (29 September 2026).
