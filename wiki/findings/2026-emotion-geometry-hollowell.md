---
type: finding
title: Re-run on base Gemma 2 27B, Sofroniew et al.'s emotion geometry recovers its valence axis but not a stable arousal axis, and cleaned vectors built from the static token embeddings already carry much of the valence and neighbour structure but little arousal
date: 2026-09-01
models:
  - Gemma 2
model-ids:
  - google/gemma-2-27b
source: https://arxiv.org/abs/2609.22208
cites:
  - source-2026-emotion-geometry-hollowell
refs:
  - 2026-emotions-functional-states
  - 2026-emotion-geometry-scale-hollowell
status: draft
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

## Summary

Hollowell re-runs the representational half of [Sofroniew et al.](2026-emotions-functional-states.md) on base Gemma 2 27B, inheriting every disclosed parameter of the original pipeline. The leading component carries 26.7% of the variance of 171 emotion vectors and correlates with human valence ratings at r = 0.72, against Sofroniew's 0.81. The arousal correlation matches numerically (0.67 against 0.66), but arousal is not counted as replicated: it sits on the second component only when the components are fit on all 171 emotions, and only in late layers. Vectors built from the static token embeddings, with no forward pass and cleaned against neutral text, already carry much of the neighbour structure and a valence correlation of 0.48, against 0.18 for arousal. On raw embedding vectors the gap narrows (0.38 against 0.28).

It is the first filed re-run of Sofroniew's geometry with a matched pipeline. It instantiates no concept: the study is observational, with no steering and no behavioural measure, so it does not meet the causal clause of `functional-emotional-states`. Its embedding-layer baseline bears on the Sofroniew finding's open question, shared substrate or learned lexical concepts, without settling it. A [follow-up grid](2026-emotion-geometry-scale-hollowell.md) by the same author extends the pipeline to six Gemma 2 checkpoints.

## Method

The subject is base google/gemma-2-27b, read at layer 31 of 46. That is the two-thirds depth Sofroniew states without giving Claude's layer count. Sofroniew released neither corpus, so Hollowell regenerated it to the same design with Claude Sonnet 4.5: 205,200 stories, 100 topics × 171 emotions × 12 variants. The author hand-coded a 300-story sample and found 298 depicting their labelled emotion. Each vector is a difference of means over tokens from the 50th onward. The top principal components of activations on 500 reconstructed neutral dialogues, to 50% of their variance, are projected out ("cleaned" vectors). Human comparison uses the same 45-emotion Russell–Mehrabian overlap as Sofroniew. The author pre-stated qualitative replication tests, set no numerical thresholds, and added one criterion for each axis: it must hold across emotion-set sizes and depth.

The paper adds analyses with no counterpart in the original:

- a 46-layer sweep;
- an embedding-layer baseline, the same construction applied to the static token embeddings, with raw results reported as primary and cleaned ones alongside;
- a logit-lens readout;
- a sweep over 47,274 held-out documents from the four corpora Sofroniew names.

## Key results

([Hollowell 2026](../../raw/papers/source-2026-emotion-geometry-hollowell.md), §4–§8; all at L31 on cleaned vectors unless stated.)

- **Axes.** PC1 carries 26.7% of variance, PC2 13.4% and PC3 11.6%. Hollowell compares these with about 27% and 14% read off the axis labels of Sofroniew's figures. Sofroniew's Figure 7 caption says 26% and 15%. PC1 orders emotions by valence and PC2 by arousal. Against the 45 rated emotions:
  - PC1 correlates with pleasure at r = 0.72 (bootstrap 95% CI 0.54–0.85) and PC2 with arousal at r = 0.67 (0.48–0.80).
  - The cross-correlations are −0.13 and −0.02, and no label shuffle in 5,000 reached either value.
  - Sofroniew's 0.81 and 0.66 fall inside both intervals.
- **Arousal withheld.** Refit on the 45 rated emotions alone, arousal rotates off PC2. In random 27-emotion subsets it leaves PC2 in two of three, with median correlation 0.43. Across depth its sign on PC2 flips before L27 and is stably positive only from L27 on. The author counts it as failing the stability criterion and does not classify it as replicated. Valence holds on both scale and depth.
- **Families.** The k = 10 partition matches Sofroniew's published membership at adjusted Rand index 0.547 for the reported seed, 0.660 averaged over 50 seeds. Across seeds the partition agrees with itself at only 0.686. Exuberant Joy, Hostile Anger and Fear and Overwhelm recover by name; the other boundaries do not.
- **Embedding-layer baseline** (Table 3). With no forward pass:
  - The cleaned embedding vectors give valence r = 0.479, against 0.720 at L31, and arousal r = 0.179, against 0.668. On raw vectors the figures are valence 0.378 and arousal 0.282.
  - Their similarity structure agrees with L31's at 0.882. Their family partition agrees with L31's at ARI 0.481, close to L31's least-agreeing seeds (0.467). The afraid–scared cosine is 0.960, against 0.987 at L31.
  - The author's reading of arousal is that "the network has to build arousal for itself".
- **Depth.** Similarity to L31's geometry is about 0.89–0.90 through L0–21, rises across L22–26 and reaches 0.999 across L27–34. Through the logit lens, the median rank of each emotion's own word falls from about 20,200 at L21 to 5,400 at L23. Word frequency explains little of the onset (R² about 0.02 to 0.07).
- **Held-out text.**
  - On the 723 top-activating held-out documents, the vectors' token-level co-activation matches their cosine geometry at r = 0.907.
  - At each vector's single strongest token, 52.6% of peaks (90 of 171) fall on numerals, punctuation, whitespace or function words. Random directions run through the same classifier peak on such tokens 66.0% of the time, against 51.5% for the emotion vectors.
  - Of 148 top documents that contain the emotion's own word, the peak lands on that word 9 times (6.1%).
  - Every vector separates its own stories from natural text by at least 1.01 standard deviations of the natural-text spread.

## Why it matters

The filed Sofroniew finding rests its human-like geometry on one post-trained frontier model, and its authors expected a simple embedding model to recover similar structure. This paper tests both. The valence half of the geometry travels to another developer and to a base model. The embedding baseline then finds, on cleaned vectors, much of the valence and neighbour structure present before any layer runs, while arousal is weak there and built by the forward pass. That bears on the Sofroniew finding's open question, shared substrate or learned lexical concepts, without answering it. Valence still rises substantially from table to L31, and nothing here tests whether the L31 valence axis is the table's direction carried forward.

For `functional-emotional-states`, whose Scope note says the representation is emergent in pretraining, this is direct base-model evidence for the representation from outside the Claude family. It is silent on the causal coupling the concept requires.

## Interpretive tensions

- **Replication of what.** The abstract says the core results are recovered. The core means Sofroniew's Parts 1–2 only. The steering results, the part that made the filed finding a causal claim, are out of scope, and nothing here shows that Gemma uses these directions when it writes.
- **Arousal: matched or not.** At L31 the arousal correlation equals Sofroniew's. It is withheld on a criterion the author set in advance, not because the number fell short. A reader without that criterion would count it as replicated.
- **Cleaned or raw.** The embedding-table asymmetry is a cleaned-vector result. The paper calls the raw result primary, and there arousal (0.28) is closer to valence (0.38).
- **Claude in the loop.** Every vector is Gemma reading stories written by Claude Sonnet 4.5, and the adversarial audit was run by a fresh-context Claude Opus 4.8 session. The author notes that the generator side breaks the original's same-family circularity. It is this entry's inference that the stimulus side keeps a Claude-specific dependence, untested until a second generator is run.
- **Confounded comparison.** Against Claude, the comparison crosses family, developer and base-versus-tuned at once, on a reconstructed corpus, so no single factor explains the gaps. The author notes that the bootstrap intervals do not even distinguish them from sampling.
- **Peak tokens.** The vectors select emotional passages, but their single strongest token usually falls on a non-content token or misses the emotion word. Max-activation examples of the kind Sofroniew et al. and Hollowell both show are a weak guide to where the representation lives.

## Concepts

**No concept instantiated.** The paper measures representations only, with no steering, ablation or behavioural outcome, so the causal clause of the functional-emotional-states Definition is not met. This is the adjacent situation; the relation is labelled below.

- [Functional emotional states](../concepts/functional-emotional-states.md) — **adjacent**. It re-measures the representational half of the concept's primary instantiation in a base open-weight model and finds the valence geometry reproduced, with much of it present in cleaned token embeddings, but runs no causal test.

## Sources

- Hollowell, A. (2026). [Replicating the Geometry of Emotion Representations in a Base Open-Weights Model](../../raw/papers/source-2026-emotion-geometry-hollowell.md). arXiv:2609.22208, v1 1 September 2026.
