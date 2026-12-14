---
layout: single
ref: come-scrivere-agent-skill
title: "Come scrivere una Agent Skill che l'agente usa davvero: guida a SKILL.md"
date: 2026-12-14
permalink: /blog/agenti-e-skill/come-scrivere-agent-skill/
excerpt: "Una skill è una cartella con un file SKILL.md. Funziona con Claude Code, Codex, Cursor e Copilot. Ecco le regole del formato, dove metterla e gli errori che la rendono inutile."
categories:
  - Agenti e skill
---

Una **Agent Skill** è una cartella con dentro un file `SKILL.md`: istruzioni riutilizzabili per un tipo di lavoro, che l'agente carica solo quando serve. Lo stesso formato è letto da Claude Code, OpenAI Codex, Cursor, GitHub Copilot e VS Code, e il numero di guide in circolazione è esploso nelle ultime settimane. Questa è la versione corta, con le regole che contano.

## Il formato

`SKILL.md` inizia con un blocco YAML e continua con le istruzioni in Markdown.

```
---
name: revisione-codice
description: Fa la revisione di codice e pull request. Usala quando l'utente chiede "rivedi questo codice", "controlla la PR" o una ricerca di bug. Non modifica il codice.
---

# Revisione del codice

1. Leggi i file modificati.
2. Controlla ogni punto di references/checklist.md.
3. Rispondi con un elenco ordinato per gravità.
4. Non riportare nulla che non hai verificato nel codice.
```

Le regole della specifica:

- **name**: da 1 a 64 caratteri, solo minuscole, numeri e trattini singoli, uguale al nome della cartella.
- **description**: da 1 a 1.024 caratteri. Deve dire **cosa fa e quando usarla**.
- Campi facoltativi: `license`, `compatibility`, `metadata` e `allowed-tools` (sperimentale, con supporto diverso da un agente all'altro).
- Cartelle facoltative accanto al file: `scripts/`, `references/`, `assets/`.

## Dove metterla

| Strumento | Cartella del progetto | Come la richiami |
|---|---|---|
| Claude Code | `.claude/skills/<nome>/SKILL.md` (personale: `~/.claude/skills/`) | `/nome` |
| Codex | `.agents/skills/<nome>/SKILL.md` | `$nome` |
| Cursor | `.cursor/skills/` e `.agents/skills/` | `/nome` |

Per condividerla tra più strumenti, tieni la skill in `.agents/skills/` e crea un collegamento simbolico in `.claude/skills/`.

## Cinque regole per farla scattare

1. **Scrivi la descrizione per l'agente, non per le persone.** L'agente sceglie la skill confrontando la tua richiesta con la descrizione. "Aiuta con i report" non scatta mai; "Genera il report settimanale dai dati del CSV quando l'utente chiede il report vendite" sì.
2. **Metti le frasi che l'utente scrive davvero**, nella sua lingua, e all'inizio: Claude Code taglia descrizione e `when_to_use` a 1.536 caratteri nell'elenco delle skill.
3. **Corpo breve.** Sotto le 500 righe (consigliato dalla specifica e dalla documentazione di Claude Code); alcune guide suggeriscono anche meno. Le tabelle lunghe e i modelli vanno in `references/`, collegati con un solo livello di profondità.
4. **I passaggi deterministici sono script.** Metti in `scripts/` ciò che deve dare sempre lo stesso risultato e provalo fuori dall'agente.
5. **Prova su un compito vero** e controlla che la skill scatti quando deve e non quando non deve.

## Skill o AGENTS.md?

`AGENTS.md` è sempre caricato e dice come lavorare nel progetto: comandi, convenzioni, regole. Una skill si carica solo quando la richiesta corrisponde, quindi tiene basso il consumo di contesto.

## Sicurezza

Una skill è codice e istruzioni che l'agente eseguirà. Tratta quelle di terzi come una dipendenza: leggile prima di installarle e controlla gli script.

## Fonti

- [Flavio Copes: How to write an Agent Skill](https://flaviocopes.com/agent-skills/)
- [Mote: aggiungere skill a Claude Code e Codex](https://www.getmote.md/guides/claude-code-skills)
- [TypeFire: SKILL.md spiegato](https://typefire.app/blog/skill-md-agent-skills)
- [NxDev: una skill che funziona ovunque](https://nxdevsolutions.com/blog/agent-skills-guide-skill-md)
