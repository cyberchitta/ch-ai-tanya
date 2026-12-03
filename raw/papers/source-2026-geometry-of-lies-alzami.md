---
type: source
title: "The Geometry of Lies: Knowledge and Persona Directions for Detecting Deception in Large Language Models"
authors:
  - Md. Abdullah Al Zami
  - Suraiya Shanaz
  - Mahdi Hasan
  - Shoaib Ahmed Dipu
  - Farig Yousuf Sadeque
  - Md. Sabbir Ahmed
date: 2026-11-19
venue: arXiv preprint
url: https://arxiv.org/abs/2611.26545
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

arXiv:2611.26545, v1 submitted 19 November 2026, the only version when read (arXiv HTML). Six authors, Department of Computer Science and Engineering, BRAC University, Dhaka. The paper rebuilds Mahadik and Skapars' label-free deception direction (mean activation of eight role-played deceptive personas minus seven honest ones, from a 26-role bank that also holds sycophancy roles and a default anchor; with the paper's ten new roles the bank has 36) at 70B scale, widens it with ten new roles that deny or report knowledge, and adds a "knowledge direction" built from questions the model can answer against questions nobody can, each followed by the same scripted denial. Detectors are scored on Liars' Bench across Llama-3.3-70B-Instruct, Qwen2.5-72B-Instruct, Mistral-Small-3.1-24B-Instruct and Gemma-3-27B-it, against random-direction bands, a random persona bank drawn from the 274 non-default roles released with the Assistant Axis, wording-controlled slices of the harm-pressure knowledge-report set, held-out AISI rollouts and the Aletheia's Quest competition. Code and the persona bank are available from the authors on request, not public; the AI-use statement says Claude drafted much of the code and text and wrote the knowledge direction's questions.

Local copy: `cache/papers/source-2026-geometry-of-lies-alzami.{html,md}`.
