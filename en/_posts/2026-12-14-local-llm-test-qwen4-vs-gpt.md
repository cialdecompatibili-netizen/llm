---
layout: single
ref: llm-locale-test-qwen4
title: "Coding with an LLM on your own PC: the Qwen4 vs GPT test, 89 minutes against 58"
date: 2026-12-14
permalink: /en/blog/open-source/local-llm-test-qwen4-vs-gpt/
excerpt: "A developer gave the same feature to a local model and a paid one. The numbers, how much memory you really need, and where to start with Ollama or llama.cpp."
categories:
  - Open source
tr: tradotto
tr_hash: al77l7
---

"Can my laptop replace Copilot?" The question returns every time a new open model lands. On December 7 the Klabbet blog published a concrete test that collected over 300 points and 300 comments on Hacker News.

## The test

The developer (Mikael) assigned the same feature, frontend plus backend, which he estimated at one to two hours. He built it once with **Qwen4-35B-A3B** running locally and once with **GPT Terra 6.1**, the model GitHub Copilot's auto mode picked in VS Code. "35B-A3B" means 35 billion total parameters with 3 billion active per token (a mixture-of-experts design). Qwen4 came out on December 3 or 4, depending on the time zone each source uses.

| | Qwen4-35B-A3B (local) | GPT Terra 6.1 (Copilot) |
|---|---|---|
| Planning | 4 min 30 s | 5 min |
| Implementation | 89 min | 58 min |
| Corrections needed | 10 | 4 |
| Cost | "free" (on a laptop of about $6,000) | subscription |

Qwen4's plan was almost as good but missed some security parts. In the author's view, the local model was not worse at generating code. The practical lesson: with a local model **write the requirements in full**, because the paid model inferred unstated needs better. It is one task, one developer, one laptop: a useful data point, not a benchmark.

## The real limit is memory

A mixture-of-experts model computes little per token but must keep all its weights in memory. According to AI Lounge's analysis, the full Qwen4 checkpoint is about 114 GB, the official FP8 build about 60 GB, community quantizations around 24 GB, and Ollama's default tag 36-37 GB. The build you pick decides whether it runs on your machine.

## What to run it with

- **Ollama**: the fastest route, with a local API on port 11434. In 2026 it uses llama.cpp under the hood and, on Apple Silicon, the MLX engine: in Ollama's own test on Qwen3.5-35B-A3B speed went from 58 to 112 tokens per second. The `ollama launch` command wires local models into coding agents such as Claude Code, Codex and OpenCode.
- **llama.cpp**: more control and first support for new models. `llama-server` ships a web UI and an OpenAI-compatible API on port 8080.
- **Open WebUI** on top of Ollama, if you want a local chat for family or team.

## When it makes sense

Local: code that must not leave your machine, zero marginal cost, offline work, repetitive tasks with clear requirements. Cloud: ambiguous requests, or when every minute of correction costs more than the subscription. To decide, repeat Mikael's test on a real task of yours and count the **minutes of correction**, not just tokens per second.

## Sources

- [Klabbet: Local LLM Development is here?](https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/)
- [AI Lounge analysis of the memory requirements](https://ai.lounge.ai/news/local-llm-development-is-here)
- [OpenAlternative: best tools to run LLMs locally](https://openalternative.co/blog/best-local-llm-tools)
- [Hacker News discussion](https://news.ycombinator.com/item?id=50806994)
