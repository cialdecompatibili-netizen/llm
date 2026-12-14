---
layout: single
ref: astra-vs-fable-costo-per-task
title: "GPT-6.3 Astra vs Claude Fable 5.2: same list price, a bill four times smaller"
date: 2026-12-14
permalink: /en/blog/models/gpt-6-3-astra-vs-claude-fable-5-2/
excerpt: "One point apart on the Artificial Analysis index, yet $6.13 versus $26.54 per task. Why the price per million tokens is not enough to pick a model."
categories:
  - Models
tr: tradotto
tr_hash: 1is5jno
---

OpenAI has launched GPT-6.3 Astra, and Artificial Analysis, the independent US benchmarker, placed it second on its Intelligence Index: **64 points against 65 for Claude Fable 5.2**, which stays first. The number that got people talking on Hacker News is a different one: what it costs to run the same job.

## The numbers side by side

| | GPT-6.3 Astra (max) | Claude Fable 5.2 |
|---|---|---|
| Intelligence Index | 64 | 65 |
| List price per million tokens (input / output) | $8 / $40 | $8 / $40 |
| Cost per index task | **$6.13** | **$26.54** |
| Average time per task* | 11.7 minutes | 42.1 minutes |

*Figure reported by DataCamp in its comparison. For reference, Gemini 4 Neon scored 62 at $6.44 per task.

## Why equal prices lead to different bills

The list price matters little if one model writes far more than the other. According to Artificial Analysis, Fable 5.2 produces roughly 230,000 more output tokens per task, and Astra uses about six times fewer. Output tokens cost $40 per million, which is where the gap builds up. Also per Artificial Analysis, most of Astra's per-task cost ($4.28 of $6.13) comes from cache reads and writes, not from reasoning.

## Where to read the numbers with care

- **Very long contexts.** Astra uses tiered pricing: above 272,000 input tokens the whole request moves to $16 / $60. Several analyses say Fable stays cheaper for agents carrying lots of context, since it keeps a flat price up to one million tokens.
- **Hard reasoning.** Fable leads the toughest reasoning tests; Astra leads on science (83% on Terminal-Bench-Science at max effort, per Artificial Analysis).
- **Different benchmarks, different numbers.** OpenAI's launch table lists 78.9% on the same science test: the harness and settings differ. One index point is within the noise.

## How to actually choose

Don't choose by score. Take three jobs you do often, prepare one realistic input for each and run both models. For every run, log the result (1 to 5), the cost and the minutes. The number that matters is the **cost per successful task**, not the price per million tokens. If quality is equivalent on your cases, the model that costs four times less wins; if one of them fails more often, the savings vanish into corrections.

## Sources

- [Artificial Analysis: GPT-6.3 Astra, 1 point behind Fable 5.2 at about 4x lower cost per task](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)
- [DataCamp: GPT-6.3 Astra vs Claude Fable 5.2](https://www.datacamp.com/blog/gpt-6-3-astra-vs-claude-fable-5-2)
- [Benchmark and pricing comparison (Aleksei Aleinikov)](https://www.alekseialeinikov.com/en/blog/topics/ai/gpt-6-3-astra-vs-claude-fable-5-2-benchmarks-pricing)
- [Hacker News discussion](https://news.ycombinator.com/item?id=50859326)
