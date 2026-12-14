---
layout: single
ref: state-of-ai-2026-openrouter
title: "State of AI 2026: gli agenti consumano il 79% dei token e i modelli open ne gestiscono il 78%"
date: 2026-12-14
permalink: /blog/modelli/state-of-ai-2026-openrouter/
excerpt: "OpenRouter ha analizzato 3,13 quadrilioni di token. Chi usa davvero l'IA oggi sono i programmi, non le persone, e il costo medio per un agente è sceso da 1,00 a 0,12 dollari al milione di token."
categories:
  - Modelli
---

L'8 dicembre OpenRouter, la piattaforma americana che instrada richieste verso centinaia di modelli, ha pubblicato **State of AI 2026**, il suo rapporto annuale d'uso. Si basa su 3,13 quadrilioni di token e 209 miliardi di richieste tra dicembre 2025 e novembre 2026. È un campione di una sola piattaforma, non dell'intero mercato, ma è uno dei pochi dati reali di utilizzo disponibili.

## I numeri principali

- **Gli agenti hanno superato le persone.** A novembre il 79% dei token è arrivato da chiavi API che si comportano come agenti, contro il 19% di dicembre 2025. Gli agenti sono il 21% delle richieste ma il 54% della spesa.
- **I modelli open-weight fanno il volume.** A fine novembre gestivano il 78% dei token, contro il 31% di un anno prima, secondo la sintesi del rapporto. I modelli chiusi incassano però circa tre quarti della spesa.
- **Un agente manda molto più testo di quanto ne riceva.** In media 94 token in ingresso per ogni token in uscita, contro circa 8 per gli utenti umani. Le richieste degli agenti sono più lunghe e i modelli leggono dalla cache più del 90% dell'input.
- **Il costo è crollato.** Il costo medio per milione di token degli agenti è passato da 1,00 $ a gennaio a 0,12 $ a novembre. Il rapporto attribuisce la discesa dell'84% soprattutto a cache, modelli open più economici e traffico ricco di input; i prezzi di listino dei nuovi modelli hanno contato poco.
- **Cina e open source.** DeepSeek guida i modelli open-weight con il 46% dei loro token e sette dei primi dieci laboratori open sono cinesi.

## Chi guadagna e chi no

Dei dieci modelli con i punteggi più alti, solo Claude Opus 5.5 e Sonnet 5.5 hanno superato l'1% dei token, ma Opus 5.5 è il modello che ha raccolto più spesa (14%). La lettura che circola è questa: i modelli economici assorbono le chiamate di routine degli agenti, mentre quelli di fascia alta mantengono il potere di prezzo sui compiti difficili.

## Cosa significa per chi costruisce prodotti

1. **Calcola il costo per task, non per token.** Con agenti che mandano tanto input e leggono dalla cache, conta quanto spendi per ottenere un risultato (ne parliamo anche nel confronto tra Astra e Fable).
2. **Usa più modelli.** Instrada il lavoro facile verso modelli economici e riserva quelli costosi ai passaggi che falliscono. Il rapporto segnala startup che ne usano fino a 19 al mese.
3. **Cautela sui dati.** OpenRouter etichetta come "agentica" una chiave API con un classificatore di comportamento, e i clienti di una piattaforma di instradamento non rappresentano tutto il mercato.

## Fonti

- [OpenRouter: State of AI 2026](https://openrouter.ai/state-of-ai/2026)
- [i-SCOOP: sintesi del rapporto](https://www.i-scoop.eu/openrouter-state-of-ai-2026/)
- [AI Lounge: analisi](https://ai.lounge.ai/news/state-of-ai-2026)
- [AiThority: principali risultati](https://aithority.com/machine-learning/generative-ai/openrouter-releases-state-of-ai-2026-report/)
