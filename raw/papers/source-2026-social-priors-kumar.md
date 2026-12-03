---
type: source
title: "Social Priors: Descriptions of AI Users Shape How Language Models Trust and Cooperate"
authors:
  - Harsh Kumar
  - George Eilender
  - Ashton Anderson
date: 2026-10-12
venue: "arXiv:2610.16946 (University of Toronto)"
url: https://arxiv.org/abs/2610.16946
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

Kumar and Eilender (equal contribution) and Anderson finetune separate copies of Qwen3-32B, with OLMo-3.1-32B-Instruct as a replication, on four matched synthetic-document corpora built from the same 1,625 usage scenarios, which differ only in the motive they attribute to users of AI assistants (prosocial, antisocial, self-advancing, task-instrumental). They measure the resulting stated and truth-probe beliefs, primal world beliefs, trust-game transfers, intent attributions, assistance choices and outcomes in the GovSim fishery commons, with mixed groups in which one finetuned agent joins four reference agents. Controls include a regenerated antisocial corpus with assistant-behaviour descriptions suppressed, 8,880 documents of misaligned-AI discourse sampled from Tice et al.'s released midtraining configuration and trained under the same finetuning recipe, not Tice's pretraining, fortune/misfortune valence corpora, a 0–100% dose series against web text, Assistant-Axis capping, and persona-vector and emotion-direction steering.

Version read: v1, the only version. The abstract's statement that antisocial models send less is against prosocial models; against the unadapted Qwen3-32B with no record they send more (§3.1), so a summary that drops the baseline misreads it. No code or data release is linked; the paper describes a companion analysis archive and a user-history bank as forthcoming. GovSim private-plan and discussion codes come from two Claude model coders with human review, and no human-agreement statistics are reported.

Local copy: `cache/papers/source-2026-social-priors-kumar.{html,md}` (arXiv HTML and markitdown text) and `source-2026-social-priors-kumar-abs.html` (abstract page). Numbers cited from it were read from body prose, figure captions that state them, and Tables 9, 10, 11 and 13; no value was read off a plotted figure.
