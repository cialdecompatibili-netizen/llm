---
layout: single
ref: trace-act-modelli-open-weight
title: "The TRACE Act: will you need ID to download open-weight models? What the US bill does (and doesn't) say"
date: 2026-12-14
permalink: /en/blog/open-source/trace-act-open-weight-models/
excerpt: "Two US House members want Hugging Face and GitHub to register who downloads certain models. What the press release and text say, what is still open, and what changes today."
categories:
  - Open source
tr: tradotto
tr_hash: 16qzkr9
---

On December 9, 2026, Representatives Josh Gottheimer (D-NJ) and John Moolenaar (R-MI, who chairs the House select committee on China) introduced the **TRACE Act**. In the following days it was one of the most discussed topics on Hacker News. First of all: it is a bill, not a law. It has not passed any vote and **today nothing changes** for anyone downloading a model.

## What it does, according to the release and the text

- Platforms such as **Hugging Face and GitHub** would have to register people who upload or download AI models, agents and tools developed by "foreign entities of concern", with China named first.
- Derived versions would be covered too: an analysis of the bill text (dated December 7) says fine-tunes, distilled models, merges and quantizations all count. No registration would be required for other models.
- The Commerce Department would write and enforce the rules, and could also name specific models.
- According to Semafor, which broke the story, fines would reach $50,000 for platforms and $10,000 for users. The text analysis adds that the user fine is aimed mainly at false statements, not at the download itself.
- Data to be collected, according to another reading of the text: name, country, affiliation, verified email and phone.

## The two readings

**The bill's backers** present it as a tool against cybercriminals who use AI-based open-source hacking tools: the press release title is about stopping exactly that. The idea is to apply a financial-sector principle, "know your customer", to platforms that distribute models.

**Critics** point out that anonymous access to open-weight models has always been the norm, and an identity check would change how researchers, hobbyists and companies obtain models. On December 10, Hugging Face CEO Clément Delangue wrote that it is time to speak up about the importance of protecting open-source AI.

## What is still open

- Which platforms are "covered": only the big sites, or also mirrors, package registries and self-hosted servers?
- Which models are in scope: sources differ, and some also mention frontier models above capability thresholds. Commerce would decide the list.
- Whether the bill moves forward: to become law it must pass the House and the Senate and be signed.

Much hotter takes are circulating online. Here we stick to what appears in the press release and in analyses of the text: before you share a headline, read the bill.

## What to do in practice

If your company uses open-weight models of Chinese origin, keep a list of which models and versions you use: you will need it whatever the outcome. Otherwise, follow the process and the platforms' statements.

## Sources

- [Tokenstead: TRACE Act and download registration](https://tokenstead.ai/guides/trace-act-open-weight-kyc)
- [Analysis of the bill text (Asterism)](https://asterismdev.com/en/posts/trace-act-open-weight-ai-id-checks-fines)
- [Cellcog: what the text says](https://cellcog.ai/blog/trace-act-open-weight-models/)
- [ExplainX: claimed vs verified](https://explainx.ai/blog/trace-act-gottheimer-moolenaar-open-weight-model-kyc-hugging-face-github-claimed-vs-verified-december-2026)
