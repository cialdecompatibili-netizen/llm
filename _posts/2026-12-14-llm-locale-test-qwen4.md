---
layout: single
ref: llm-locale-test-qwen4
title: "Programmare con un LLM sul tuo PC: il test Qwen4 contro GPT, 89 minuti contro 58"
date: 2026-12-14
permalink: /blog/open-source/llm-locale-test-qwen4/
excerpt: "Uno sviluppatore ha dato la stessa funzionalità a un modello locale e a uno a pagamento. I numeri, quanta memoria serve davvero e da dove partire con Ollama o llama.cpp."
categories:
  - Open source
---

"Il mio portatile può sostituire Copilot?" È la domanda che torna ogni volta che esce un nuovo modello open. Il 7 dicembre il blog Klabbet ha pubblicato un test concreto che ha raccolto oltre 300 punti e 300 commenti su Hacker News.

## Il test

Lo sviluppatore (Mikael) ha assegnato la stessa funzionalità, frontend più backend, che stimava in una o due ore. L'ha fatta una volta con **Qwen4-35B-A3B** in locale e una con **GPT Terra 6.1**, il modello scelto dalla modalità automatica di GitHub Copilot in VS Code. "35B-A3B" significa 35 miliardi di parametri totali, di cui 3 miliardi attivi per ogni token (architettura mixture of experts). Qwen4 è uscito il 3 o 4 dicembre, a seconda del fuso orario delle fonti.

| | Qwen4-35B-A3B (locale) | GPT Terra 6.1 (Copilot) |
|---|---|---|
| Pianificazione | 4 min 30 s | 5 min |
| Implementazione | 89 min | 58 min |
| Correzioni necessarie | 10 | 4 |
| Costo | "gratis" (su un portatile da circa 6.000 $) | abbonamento |

Il piano di Qwen4 era quasi buono come l'altro ma mancava di alcune parti di sicurezza. Per l'autore, nella generazione di codice il modello locale non era peggiore. La lezione pratica: con un modello locale **scrivi i requisiti per esteso**, perché quello a pagamento ha dedotto meglio ciò che non era stato detto. È un compito, uno sviluppatore, un portatile: un dato utile, non un benchmark.

## Il vero limite è la memoria

Un modello mixture of experts calcola poco per token, ma deve tenere in memoria tutti i pesi. Secondo l'analisi di AI Lounge, il checkpoint completo di Qwen4 pesa circa 114 GB, la versione FP8 ufficiale circa 60 GB, le quantizzazioni della community intorno a 24 GB e il tag predefinito di Ollama 36-37 GB. È la build che scegli a decidere se gira sul tuo computer.

## Con cosa farlo girare

- **Ollama**: il percorso più rapido, con API locale sulla porta 11434. Nel 2026 usa llama.cpp internamente e, su Apple Silicon, il motore MLX: nel test dichiarato da Ollama su Qwen3.5-35B-A3B la velocità è passata da 58 a 112 token al secondo. Il comando `ollama launch` collega i modelli locali ad agenti di coding come Claude Code, Codex e OpenCode.
- **llama.cpp**: più controllo e supporto ai modelli nuovi per primo. `llama-server` include un'interfaccia web e un'API compatibile OpenAI sulla porta 8080.
- **Open WebUI** sopra Ollama, se vuoi una chat locale per la famiglia o per il team.

## Quando ha senso

Locale: codice che non deve uscire dalla tua macchina, costo marginale zero, lavoro offline, compiti ripetitivi con requisiti chiari. Cloud: richieste ambigue, quando ogni minuto di correzione costa più dell'abbonamento. Per decidere, ripeti il test di Mikael su un tuo compito reale e conta i **minuti di correzione**, non solo i token al secondo.

## Fonti

- [Klabbet: Local LLM Development is here?](https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/)
- [Analisi di AI Lounge sui requisiti di memoria](https://ai.lounge.ai/news/local-llm-development-is-here)
- [OpenAlternative: i migliori strumenti per eseguire LLM in locale](https://openalternative.co/blog/best-local-llm-tools)
- [Discussione su Hacker News](https://news.ycombinator.com/item?id=50806994)
