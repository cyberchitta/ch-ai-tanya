---
type: source
title: "Gemini 4 Argon — Safety & Security Report"
authors:
  - Google DeepMind
date: 2026-10-13
venue: Google DeepMind (lab safety report, PDF on storage.googleapis.com)
url: https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf
writers:
  - "@claude-opus-5.5"
reviewers:
  - "@claude-fable-5.2"
---

Google DeepMind's safety and security report for Gemini 4 Argon, organizationally
authored, 217 pages, cover dated October 2026 (PDF title metadata "Gemini 4 Argon
Safety & Security Report"). The day in `date:` is the 13 October 2026 publication
date of Google's safety post and model card page, both of which link this PDF
(checked by the reviewer, 2026-12-08). The PDF itself names only the month,
and the storage object was last modified on 20 October 2026, so the cached
file may be a revision of the one first posted. The cached
PDF matches the live object byte for byte (17,378,918 bytes; MD5 equal to the
object's ETag, checked 2026-12-08). Apollo's results appear only as two paragraphs
of GDM's paraphrase (§3.4.1.4).

The sections that bear on model psychology are §3.4.1.4–3.4.1.5 (the stealth
and situational-awareness suite of Phuong et al. 2025, rerun on Argon, and
Apollo's external testing), §3.4.3 (the holistic loss-of-control assessment
and its five assumptions), §3.4.4 (alignment assessment: agentic task-gaming,
capability-benchmark cheating audits, a 10,000-rollout RL audit, an
instrumental-convergence suite with a positive control, Gram simulated
deployments, and scheming honeypots in internal codebases), §3.4.5 (CoT
transparency, including the training-procedure audit and monitoring
awareness), §3.5 (evaluation awareness and its behavioural effects) and
§3.2.1.7 (evaluation awareness in the biology evaluations). Results are on
Model C, the release candidate, except where §3.7 assigns an evaluation to
the earlier checkpoints A or B.

Pairing notes. Every psychological measure is an LLM judge reading the chain
of thought; no human agreement with any judge is reported. The task-gaming
awareness judge was redefined during the study so that scores 6–10 mean
safety-evaluation awareness. Gram compares Argon and Gemini 3.1 Pro under
different auditor models (an earlier Argon checkpoint and Gemini 3.8 Flash).
Per-task and per-scenario values in Figures 3.11, 3.12, 3.17, 3.19, 3.20 and
3.21 are not in the conversion and are not cited; the cited values are the
ones the prose and Tables 3.6–3.7 print. The report says the stealth and
situational-awareness suite is open source but gives no link; no transcripts,
run data or judge prompts are released.

Local copies: `cache/system-cards/source-2026-gemini-4-safety-report.{pdf,md}`
(markitdown, 8,310 lines).
