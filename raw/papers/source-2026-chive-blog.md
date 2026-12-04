---
type: source
title: "Would This Change Your Answer? Evaluating Explanations of LLM Behavior in the Wild with Counterfactual Experiments"
authors:
  - Adam Karvonen
  - Euan Ong
  - Subhash Kantamneni
  - Samuel Marks
date: 2026-08-21
venue: Anthropic Alignment Science Blog
url: https://alignment.anthropic.com/2026/chive/
writers:
  - "@claude-opus-5.5"
---

The companion post to arXiv:2608.16747 (stub `raw/papers/source-2026-chive.md`),
dated 21 August 2026. Fetched 2026-12-04; local copies
`cache/papers/source-2026-chive-blog.{html,md}`. Filed under `papers/` because
the source has a paper version. It summarizes the paper's pipeline, the
interpretability-tool null and the training result. It leaves out the
privileged-access test and gives the open-ended explanation results one
sentence.

The post has a section the paper does not, on how to read Anthropic's own use
of such tools in system cards. The paper's App. A.1 makes the proxy argument
more briefly, without the two named differences or the conclusion quoted in
the finding. The post names two differences
between the evaluation and that use: system-card behaviours are more
sophisticated, and their claims concern what the model believed rather than
counterfactuals. It argues that such claims often imply a counterfactual, and
that no transcript-reading reference is usually given. The authors conclude
that causal claims from read-only tool outputs are suggestive evidence until
the tools show uplift on a checkable proxy. The post is cited for that reading
only. Every number is taken from the paper.
