---
type: source
title: "Studying metagaming latents in language models"
authors:
  - Xiaojun Xu
  - Jenny Nitishinskaya
  - Bronson Schoen
  - Dan Mossing
  - Tom Dupre la Tour
date: 2026-10-06
venue: OpenAI Alignment Research Blog
url: https://openai.com/safety-alignment/metagaming-latents/
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

A research note on the OpenAI Alignment Research Blog, dated 6 October 2026, by Xu, Nitishinskaya, Schoen (Apollo Research), Mossing (work done while at OpenAI) and Dupre la Tour. It was first published at https://alignment.openai.com/metagaming-latents/, which on 2026-12-08 answered with a permanent redirect (308) to the URL above. The prose of the two copies is identical. The note works on checkpoints of one capabilities-focused o3 RL run, at one middle layer. It builds steering directions from contrastive gradients and picks four sparse-autoencoder latents from a 50-latent pool. It then steers and monitors a GPT-5-graded verbalized-metagaming score on four Apollo anti-scheming tasks and on a toy task with a leaked reward for odd numbers, tracks the latents across RL checkpoints, and steers the toy task with no chain of thought. No code, SAE, latent identifiers or data are released. The prior post it extends is the one filed from Apollo's copy as [Schoen and Nitishinskaya 2026](source-2026-metagaming-capability-rl.md); OpenAI's copy is at https://openai.com/safety-alignment/metagaming/.

**Where the cited numbers come from.** Every number the finding cites is in the note's prose or footnotes: the 50-latent pool and its make-up, the 100-token window, the roughly 20% unsteered odd rate, the 0% odd ratio in the even-rewarding control (footnote 4), the 8,192-token cap (footnote 5) and the 95% intervals of Figure 11 (footnote 7). The steering strengths (±0.1, ±0.2) are the legends of Figures 6b and 12 and appear in the prose for latent #4. No figure prints a value label, and no value is read off a figure. On both hosts, checked 2026-12-08, the Figure 6a image (SAE-latent steering on the alignment tasks) shows the same bars as Figure 2 (gradient-direction steering), with the same `vec_…` and `randomvec` tick labels, and only the axis title changed to "SAE latent". The note's claim that the SAE latents steer the alignment tasks therefore rests on its prose alone.

Local copies: `cache/posts/source-2026-metagaming-latents-openai.{html,md}` (alignment.openai.com, fetched 2026-11-19) and `cache/posts/source-2026-metagaming-latents-openai-openai-com.{html,md}` (openai.com, fetched 2026-12-08). Figures in `cache/posts/source-2026-metagaming-latents-openai-figs/`: `fig2.png`, `fig6a.png`, `fig6b.png`, `fig8.png`, `fig11.png` and `fig12.png` from the first host, and `openai-com-fig{2,6a,6b,8,11,12}.pdf` from the second, with PNG renders of Figures 2 and 6a (`openai-com-fig2-render.png`, `openai-com-fig6a-render.png`) that show the duplication.
