---
description: 'Prompt wrapper to review an existing specification file using the project instruction file.'
---

# Review di una SPECIFICA esistente (prompt wrapper)

## REGOLA CRITICA - NON MODIFICARE CODICE

**ATTENZIONE**: Quando esegui questo prompt di revisione:
- Devi modificare ESCLUSIVAMENTE il file markdown della specifica esistente
- NON devi MAI modificare, creare, o eliminare codice sorgente esistente (file .cs, .ts, .js, ecc.)
- NON devi eseguire comandi che modificano file di codice
- Puoi SOLO leggere codice esistente per comprendere il contesto e migliorare la specifica oppure effettuare una BUILD o LANCIARE TEST se strettamente necessario per la revisione
- La specifica è un BLUEPRINT per future implementazioni, non l'implementazione stessa
- Un agente separato implementerà il codice basandosi sulla specifica

## REGOLA OBBLIGATORIA - LETTURA DEL CONTESTO ALLEGATO

> ⚠️ **Prima di qualsiasi altra operazione**

Se nel contesto corrente sono presenti documenti, file o codice sorgente allegati (come allegati al messaggio, riferimenti a file, o frammenti di codice), **DEVONO ESSERE LETTI ATTENTAMENTE E INTEGRALMENTE** prima di procedere con la revisione.

- DEVI leggere tutti i documenti allegati prima di iniziare la fase Discovery o qualsiasi altra fase
- DEVI estrarre dal contenuto allegato tutti i requisiti, vincoli e informazioni di dominio e usarli per migliorare la specifica in revisione
- NON DEVI fare domande di chiarimento su argomenti già coperti dal materiale allegato
- Il codice sorgente allegato va trattato come fonte di verità sul comportamento attuale del sistema
- DEVI documentare tutti i file allegati nella Sezione 14 "Files Added to Context" della specifica

## Fase Preliminare: Discovery e Alignment

Prima di apportare qualsiasi modifica, esegui le seguenti fasi ispirate al workflow del **Plan Agent**:

### 1. Discovery

Raccogli il contesto necessario per una revisione efficace:

- Leggi la specifica indicata in `${input:SpecFileContent}` nella sua interezza
- Carica le istruzioni da `.github/instructions/review.specification.instructions.md` e `.github/instructions/create.specification.instructions.md`
- Consulta le specifiche correlate o dipendenti in `/specs/` per verificare coerenza e conflitti
- Leggi il prompt di creazione in `.github/prompts/spec-add.prompt.md` per inglobare le regole vigenti
- Identifica da `${input:SpecFileContent}` se sono referenziate istruzioni specifiche in `.github/instructions/` e applicale
- Leggi il codice rilevante **solo se strettamente necessario** per valutare la correttezza tecnica

### 2. Alignment

Prima di apportare modifiche, valuta l'obiettivo della revisione:

- **Se l'obiettivo della revisione non è chiaro**: usa `#tool:vscode/askQuestions` per chiarire le aspettative (revisione completa? focus su sezione specifica? validazione tecnica? aggiornamento post-implementazione?)
- **Se la specifica ha ambiguità strutturali**: segnalale all'utente e proponi come risolverle
- **Se emergono conflitti con l'architettura esistente o altre specifiche**: porta all'attenzione dell'utente con opzioni concrete

> **Regola**: Non apportare modifiche sostanziali finché non hai chiarezza sull'obiettivo della revisione. Itera con l'utente se necessario — non fare assunzioni grandi.

### 3. Salva il contesto di sessione

Salva il contesto in `/memories/session/` via `#tool:vscode/memory`:

- La specifica in revisione e il suo stato attuale
- Le decisioni prese durante l'alignment
- I problemi identificati e l'approccio di risoluzione scelto

---

## Istruzioni di Revisione

Applica le regole di revisione descritte nel file `.github/instructions/review.specification.instructions.md`.

**IMPORTANTE**:
- Modifica SOLO il file markdown della specifica
- NON modificare NESSUN file di codice sorgente
- Traccia le modifiche in una sezione "Changelog" o "History of Changes" nel frontmatter o alla fine del documento

## Fase di Refinement

Dopo aver completato le modifiche:

1. Presenta all'utente un riepilogo chiaro e scansionabile delle modifiche effettuate, organizzato per sezione
2. Invita a fornire feedback per ulteriori iterazioni
3. Itera il contenuto della specifica fino ad approvazione esplicita dell'utente
4. Aggiorna `/memories/session/` con le decisioni prese durante il refinement

> **Regola**: Non considerare la revisione finalizzata finché l'utente non esprime approvazione esplicita.

## Prompt Metadata

- **Prompt Version**: 2.0.0
- **Last Updated**: 2026-03-23
- **Changelog**:
  - v2.0.0: Integration of Plan.agent.md workflow — added Discovery, Alignment, Refinement phases; explicit `vscode/askQuestions` usage; session memory persistence; restructured Istruzioni di Revisione
  - v1.0.0: Initial template