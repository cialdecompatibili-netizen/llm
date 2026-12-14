---
layout: single
ref: state-of-ai-2026-openrouter
title: "State of AI 2026: agents burn 79% of tokens and open models handle 78%"
date: 2026-12-14
permalink: /en/blog/models/state-of-ai-2026-openrouter/
excerpt: "OpenRouter analyzed 3.13 quadrillion tokens. Programs, not people, are now the main AI users, and the average agent cost fell from $1.00 to $0.12 per million tokens."
categories:
  - Models
tr: tradotto
tr_hash: 17ig5ed
---

On December 8, OpenRouter, the US platform that routes requests to hundreds of models, published **State of AI 2026**, its annual usage report. It is based on 3.13 quadrillion tokens and 209 billion requests between December 2025 and November 2026. It is a sample from one platform, not the whole market, but it is one of the few sets of real usage data available.

## The headline numbers

- **Agents have overtaken people.** In November, 79% of tokens came from API keys that behave like agents, up from 19% in December 2025. Agents are 21% of requests but 54% of spend.
- **Open-weight models carry the volume.** By late November they handled 78% of tokens, against 31% a year earlier, according to a summary of the report. Closed models still take about three quarters of the spend.
- **An agent sends far more text than it receives.** On average 94 input tokens for every output token, against about 8 for human users. Agent requests are longer and the models read over 90% of their input from cache.
- **Costs collapsed.** The average cost per million tokens for agents went from $1.00 in January to $0.12 in November. The report attributes the 84% drop mostly to caching, cheaper open models and input-heavy traffic; lower list prices on new models played a small role.
- **China and open source.** DeepSeek leads open-weight models with 46% of their tokens, and seven of the top ten open labs are Chinese.

## Who earns and who doesn't

Of the ten highest-scoring models, only Claude Opus 5.5 and Sonnet 5.5 took more than 1% of tokens, yet Opus 5.5 collected the most spend (14%). The reading going around: cheap models absorb the routine agent calls, while top-tier models keep their pricing power on hard tasks.

## What it means if you build products

1. **Count cost per task, not per token.** With agents sending lots of input and reading from cache, what matters is what you spend to get a result (we cover this in the Astra vs Fable comparison).
2. **Use several models.** Route the easy work to cheap models and keep the expensive ones for the steps that fail. The report notes startups using up to 19 models a month.
3. **Be careful with the data.** OpenRouter labels an API key "agentic" with a behavior classifier, and the customers of a routing platform do not represent the whole market.

## Sources

- [OpenRouter: State of AI 2026](https://openrouter.ai/state-of-ai/2026)
- [i-SCOOP: summary of the report](https://www.i-scoop.eu/openrouter-state-of-ai-2026/)
- [AI Lounge: analysis](https://ai.lounge.ai/news/state-of-ai-2026)
- [AiThority: main findings](https://aithority.com/machine-learning/generative-ai/openrouter-releases-state-of-ai-2026-report/)
