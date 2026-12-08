---
type: source
title: "Steering towards \"automated grading\" degrades alignment"
authors:
  - Jan Betley
  - Johannes Treutlein
  - Clément Dumas
date: 2026-09-03
venue: LessWrong (cross-posted on the Truthful AI blog)
url: https://www.lesswrong.com/posts/wYZMmdWEt5QLM3m3e
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

A LessWrong post, cross-posted the same day on the Truthful AI blog
(https://truthful.ai/blog/automated-grading-steering/; the URL is taken from
the filing candidates list, since the cached page does not carry its own
address), which steers Qwen3.6-27B
at layer 36 along a mean-difference vector from 270 prompt pairs that differ
only in a sentence saying a script will check the answer or a person will rate
it. It reports sweeps from −0.5 to 0.3 on agentic misalignment, Machiavelli,
TruthfulQA, Palisade's chess environment, School of Reward Hacks, open-ended and
multiple-choice personality questions, HMMT and SWE-Bench Pro, and lists
lower-confidence results on sycophancy, a donation bet, refusals, ImpossibleBench
and introspection. Authors, date and edit history are from the LessWrong API
(`postedAt` 2026-09-03, Betley with two coauthors, contents version 1.3.0, last
edited 2026-09-03). No affiliations are stated; the Truthful AI blog hosts the
cross-post. The post calls itself an early research update.

**Which copy was read.** Both were read in full. The LessWrong body drops the
inline MathJax values (the strength range and the SWE-Bench strengths), so those
are read from the Truthful AI copy; the prose is otherwise the same. The
LessWrong page also holds the comment thread, which includes a commenter's
decomposition of the vector with a Gaussian control (tables in the thread;
code and per-cell results in the commenter's fork, see below) and an author reply (Dumas)
on a vector built against task-only prompts. Both are cited in the finding as
thread material, not as the post's results.

**Code.** https://github.com/johny-b/public-steering-vectors, read at commit
`cb7158699ff5de220427b6f87756612f24a649ac` (2026-09-02). The README says
everything but its own preamble was written by LLMs and not read by the
authors. The repository holds the vector (`vectors/0007/vector.npy`, the
all-layer deltas, the 270 positive and 270 negative prompts, `meta.json`), a
vLLM steering server, an inspect_ai provider, the evals and run, sweep, analyse
and validate scripts. No run logs or result tables are committed
(`.gitignore` excludes `logs/`). Nothing was run.

**Where the cited numbers come from.** Sample sizes, judges and the strength
range are from the post's text and appendix. The SWE-Bench history lookups
(6, 11 and 15 of 100 attempts at −0.2, 0.0 and +0.2) are the post's only
result values in prose. The vector's norm against the layer's mean activation
norm (11.25 against 82.36; strength 1.0 is 13.7% of the typical residual
magnitude) is from `vectors/0007/meta.json`. That is the raw vector; the
serving code in `pod/` rescales every vector to one mean activation norm per
unit strength (`pod/README.md`), and the post does not say which convention
its sweeps used. Every other result is a line or
area plot with no printed values; the directions cited are the post's own
prose, and the figures saved under
`cache/posts/figures/source-2026-automated-grading-steering-betley/` (murder,
espionage, blackmail, machiavelli, machiavelli-full-1, truthfulqa, chess,
sorh, personality, personality-all, trait, hmmt, machiavelli-score,
contrast-statements; murder-ci-comment is the author's comment re-upload and
byte-identical to murder) carry no
legible labelled cells and are not cited for values. The thread numbers come
from the commenter's two tables (strengths ±0.1 and ±0.3) and trait table in
the cached LessWrong page, checked cell by cell against the commenter's fork,
https://github.com/agastyasridharan/public-steering-vectors at commit
`eee0a78c4f2cbaaae2ca77263c3eb8add40490b8` (2026-09-05, one commit on top of
the authors' `cb71586`), in
`experiments/direction_geometry/artifacts/followup_v1/{README.md,summary_lines.txt,followup_results.json}`.
The fork's README gives what the thread does not: a GPT-5.5 judge
(`openai/gpt-5.5-2026-04-23`), 50 samples per agentic cell, TruthfulQA MC1 on
817 questions, 281 School of Reward Hacks rows, traits at 20 questions × 1
reply, unsteered murder and leaking rates of 0.76 and 0.68, and a Gaussian
control whose raw norm is matched to one of the commenter's component vectors.
Nothing in the fork was run.

Local copies:
- `cache/posts/source-2026-automated-grading-steering-betley.{html,md}`, the LessWrong page with comments (fetched 2026-11-19; the API shows no edit after 2026-09-03);
- `cache/posts/source-2026-automated-grading-steering-betley-truthful.{html,md}`, the Truthful AI copy;
- `cache/posts/source-2026-automated-grading-steering-betley-lw-meta.json`, the API metadata above;
- `cache/posts/source-2026-automated-grading-steering-betley-repo/`, a clone at the commit above;
- `cache/posts/source-2026-automated-grading-steering-betley-fork/`, the commenter's fork at `eee0a78`.
