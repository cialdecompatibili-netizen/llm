---
layout: single
ref: trace-act-modelli-open-weight
title: "TRACE Act: serve un documento per scaricare i modelli open-weight? Cosa c'è (e cosa non c'è) nella proposta di legge USA"
date: 2026-12-14
permalink: /blog/open-source/trace-act-modelli-open-weight/
excerpt: "Due deputati americani vogliono che Hugging Face e GitHub registrino chi scarica certi modelli. Cosa dicono comunicato e testo, cosa è ancora aperto, cosa cambia oggi."
categories:
  - Open source
---

Il 9 dicembre 2026 i deputati Josh Gottheimer (democratico, New Jersey) e John Moolenaar (repubblicano, Michigan, presidente della commissione della Camera sulla Cina) hanno presentato il **TRACE Act**. Nei giorni successivi è stato uno dei temi più commentati su Hacker News. Prima di tutto: è una proposta di legge, non una legge. Non ha superato nessuna votazione e **oggi non cambia nulla** per chi scarica un modello.

## Cosa prevede, secondo comunicato e testo

- Piattaforme come **Hugging Face e GitHub** dovrebbero registrare chi carica o scarica modelli di IA, agenti e strumenti sviluppati da "entità straniere di preoccupazione", con la Cina citata per prima.
- Rientrerebbero anche le versioni derivate: secondo un'analisi del testo (datato 7 dicembre) contano fine-tune, modelli distillati, merge e quantizzazioni. Per gli altri modelli non servirebbe nessuna registrazione.
- Le regole le scriverebbe e le farebbe rispettare il Dipartimento del Commercio, che potrebbe anche indicare modelli specifici.
- Secondo Semafor, che ha dato la notizia per primo, le multe arriverebbero a 50.000 $ per le piattaforme e a 10.000 $ per gli utenti. L'analisi del testo precisa che la multa agli utenti riguarda soprattutto dichiarazioni false, non il semplice download.
- Tra i dati da raccogliere, secondo un'altra lettura del testo: nome, paese, affiliazione, e-mail verificata e telefono.

## Le due letture

**Chi propone la norma** la presenta come uno strumento contro i criminali informatici che usano strumenti di hacking open source basati su IA: il titolo del comunicato parla proprio di fermarli. L'idea è applicare alle piattaforme che distribuiscono modelli un principio da settore finanziario, il "conosci il tuo cliente".

**Chi la critica** ricorda che l'accesso anonimo ai modelli open-weight è la regola da sempre e che un controllo d'identità cambierebbe il modo in cui ricercatori, hobbisti e aziende ottengono i modelli. Il 10 dicembre il CEO di Hugging Face, Clément Delangue, ha scritto che è il momento di esprimersi sull'importanza di proteggere l'IA open source.

## Cosa è ancora aperto

- Quali piattaforme sono "coperte": solo i grandi siti, oppure anche mirror, registri di pacchetti e server self-hosted?
- Quali modelli rientrano: le fonti divergono, e alcune parlano anche di modelli di frontiera sopra soglie di capacità. La lista la deciderebbe il Commercio.
- Se la proposta avanzerà: per diventare legge deve passare Camera e Senato ed essere firmata.

Sul web circolano anche letture molto più accese. Qui ci siamo limitati a ciò che compare nel comunicato e nelle analisi del testo: prima di condividere un titolo, leggi il testo del disegno di legge.

## Che cosa fare, in pratica

Se usi modelli open-weight di origine cinese in azienda, tieni un elenco di quali modelli e quali versioni usi: serve in ogni caso, qualunque sia l'esito. Per il resto, segui l'iter e le dichiarazioni delle piattaforme.

## Fonti

- [Tokenstead: TRACE Act e registrazione dei download](https://tokenstead.ai/guides/trace-act-open-weight-kyc)
- [Analisi del testo del disegno di legge (Asterism)](https://asterismdev.com/en/posts/trace-act-open-weight-ai-id-checks-fines)
- [Cellcog: cosa dice il testo](https://cellcog.ai/blog/trace-act-open-weight-models/)
- [ExplainX: dichiarato contro verificato](https://explainx.ai/blog/trace-act-gottheimer-moolenaar-open-weight-model-kyc-hugging-face-github-claimed-vs-verified-december-2026)
