# Before You Poll with LLMs: A Deliberative Diagnostic Framework

[![DOI](https://zenodo.org/badge/1351909624.svg)](https://doi.org/10.5281/zenodo.22184355)

Response data and experiment registry for the paper *Before You Poll with LLMs:
A Deliberative Diagnostic Framework* (EMNLP 2026 Main Conference).

Ahmed Wali, Hassaan Tayyab — Lahore University of Management Sciences

## What this is

The Deliberative Polling Diagnostic Framework compares human and LLM belief
shifts after identical informational interventions, using data from America in
One Room (A1R; 526 participants, 72 questions, 2019). This repository contains
the raw LLM responses from every experimental condition reported in the paper.

## Contents

- `Experiments.xlsx` — the experiment registry. **Start here.** Maps every CSV
  to its experiment number, model, question count, persona count, column
  schema, condition, and purpose.
- `agg/main/` — GPT-5.1 main study and ablations
- `agg/multimodel/` — Gemini 2.0 Flash, Claude Sonnet 4.5, Llama 3.3 70B,
  DeepSeek V3

## File conventions

Each condition has a `responses_pre_*.csv` (no briefing) and
`responses_post_*.csv` (after briefing). Belief shift is Δ = Post − Pre,
computed per persona per question. Responses are integers on a 0–10 scale;
non-numeric or out-of-range outputs are invalid and excluded from analysis.
Timestamps in filenames are run dates, not versions.

## Human baseline

Not included here. The A1R dataset is publicly available through Harvard
Dataverse under a CC0 license.

## Notes

Analysis code is not released. Prompt templates, model configuration, and full
statistical specifications are in the paper's appendices.

## License

CC0 1.0 Universal.
