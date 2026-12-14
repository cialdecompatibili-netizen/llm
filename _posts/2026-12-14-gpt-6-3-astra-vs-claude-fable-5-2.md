---
layout: single
ref: astra-vs-fable-costo-per-task
title: "GPT-6.3 Astra contro Claude Fable 5.2: stesso prezzo di listino, conto quattro volte più basso"
date: 2026-12-14
permalink: /blog/modelli/gpt-6-3-astra-vs-claude-fable-5-2/
excerpt: "Un punto di differenza nell'indice di Artificial Analysis, ma 6,13 dollari contro 26,54 per task. Perché il prezzo al milione di token non basta per scegliere un modello."
categories:
  - Modelli
---

OpenAI ha lanciato GPT-6.3 Astra e Artificial Analysis, il benchmarker indipendente americano, lo ha messo al secondo posto del suo Intelligence Index: **64 punti contro i 65 di Claude Fable 5.2**, che resta primo. Il numero che ha fatto discutere su Hacker News, però, è un altro: quanto costa far girare lo stesso lavoro.

## I numeri a confronto

| | GPT-6.3 Astra (max) | Claude Fable 5.2 |
|---|---|---|
| Intelligence Index | 64 | 65 |
| Prezzo di listino per milione di token (input / output) | 8 $ / 40 $ | 8 $ / 40 $ |
| Costo per task dell'indice | **6,13 $** | **26,54 $** |
| Tempo medio per task* | 11,7 minuti | 42,1 minuti |

*Dato riportato da DataCamp nel suo confronto. Per completezza: Gemini 4 Neon ha totalizzato 62 punti a 6,44 $ per task.

## Perché prezzi uguali portano a conti diversi

Il prezzo di listino conta poco se un modello scrive molto più dell'altro. Secondo Artificial Analysis, Fable 5.2 produce circa 230.000 token di output in più per task e Astra ne usa circa sei volte meno. I token di output costano 40 $ al milione: è lì che si accumula la differenza. Sempre secondo Artificial Analysis, buona parte del costo per task di Astra (4,28 $ su 6,13 $) viene dalla lettura e scrittura della cache, non dal ragionamento.

## Dove i numeri vanno letti con cautela

- **Contesti molto lunghi.** Astra ha un listino a scaglioni: sopra i 272.000 token di input la richiesta intera passa a 16 $ / 60 $. Diverse analisi indicano che per agenti con molto contesto Fable resta più conveniente, perché mantiene un prezzo fisso fino a un milione di token.
- **Ragionamento difficile.** Fable è davanti nei test di ragionamento più duri; Astra è in testa nei test scientifici (83% su Terminal-Bench-Science al massimo sforzo, secondo Artificial Analysis).
- **Benchmark diversi, numeri diversi.** La tabella di lancio di OpenAI parla di 78,9% sullo stesso test scientifico: cambiano l'ambiente di prova e l'impostazione. Un punto di indice è dentro il rumore.

## Come scegliere davvero

Non scegliere dal punteggio. Prendi tre lavori che fai spesso, prepara per ciascuno un input realistico e fai girare entrambi i modelli. Per ogni prova annota esito (da 1 a 5), costo e minuti. La cifra che conta è il **costo per task riuscito**, non il prezzo al milione di token. Se la qualità è equivalente sui tuoi casi, il modello da quattro volte meno vince; se uno dei due sbaglia di più, il risparmio sparisce in correzioni.

## Fonti

- [Artificial Analysis: GPT-6.3 Astra, 1 punto dietro Fable 5.2 a un costo per task circa 4 volte inferiore](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)
- [DataCamp: GPT-6.3 Astra vs Claude Fable 5.2](https://www.datacamp.com/blog/gpt-6-3-astra-vs-claude-fable-5-2)
- [Confronto su benchmark e prezzi (Aleksei Aleinikov)](https://www.alekseialeinikov.com/en/blog/topics/ai/gpt-6-3-astra-vs-claude-fable-5-2-benchmarks-pricing)
- [Discussione su Hacker News](https://news.ycombinator.com/item?id=50859326)
