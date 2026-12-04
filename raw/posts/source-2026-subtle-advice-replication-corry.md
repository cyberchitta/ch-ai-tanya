---
type: source
title: "Subtly wrong advice misaligns models more than obviously wrong advice - Replication"
authors:
  - Christine Corry
  - Arav Dhoot
  - Jozdien
date: 2026-10-28
venue: LessWrong (linkpost for secondlookresearch.com/subtle-obvious-em)
url: https://www.lesswrong.com/posts/yMPR6Pkv6jQXM4rWu
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

A Second Look Fellowship replication, supervised by Zephaniah Roe and Arun Jose, of the subtle-versus-obvious result in [Wang et al. 2025](../papers/source-2025-persona-features-wang.md). Twelve open-weight models from 1B to 550B are LoRA fine-tuned on OpenAI's correct, obviously incorrect and subtly incorrect advice sets in eight domains, then scored by a GPT-4o judge on Wang et al.'s 44 free-form questions. Two of the models are also audited with Petri, and the post adds a fit of misalignment against model size, a breakdown of unscorable answers and by question family, and a comparison of judges. The LessWrong byline lists the handle Jozdien as third author; the repository README credits Corry and Dhoot only, as equal contributors.

**Commit and date.** Code read at commit `198c53e69de2e73cb171db48fc5c47223cd6c6ba` (2026-10-24), the repository's only commit. The post is dated 28 October 2026. The cached post re-fetched on 2026-12-04 matched the 2026-11-19 cache in its body text.

**Where the cited numbers come from.** Every number is in the post: the pooled gap and its interval, the 12-of-12 and 88-of-96 counts (footnote 3), the domain spread, the Petri table, the size-slope table, the unscorable shares, the question-family table and the judge tables. markitdown drops inline math. Three values were read from the MathJax labels in the cached HTML: the learning-rate–size correlation (r = 0.3), the gpt-4o / gpt-4o-mini rate correlation (r = 0.997) and the MoE proxy √(active × total). The repository holds code only. `results/` and `data/` are gitignored, the training data and eval files are fetched from OpenAI's repository at a pinned commit by `scripts/fetch_upstream.sh`, and the README says the analysis code is not included. No completions, judgments or summaries are public. Protocol and per-model learning rates were checked against `README.md`; the Gemma training settings in `src/train.py` disagree with the post (see the finding). The README (L253–254) says the size fits are separate for dense and MoE models and never pooled, while the post's slope table has an "all 12" column.

The three training-example images the post embeds (health, automotive, finance; the text is in the images only) are saved as `cache/posts/figures/source-2026-subtle-advice-replication-corry/{training-example-health,auto-examples,finance-examples}.png`.

Local copies: `cache/posts/source-2026-subtle-advice-replication-corry.{html,md}` and `cache/posts/source-2026-subtle-advice-replication-corry-repo/` (a clone at the commit above; nothing in it was run).
