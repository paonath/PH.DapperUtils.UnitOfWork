---
description: 'Prompt wrapper to create a new specification file using the project instruction file.'
---

# Crea una nuova SPECIFICA (prompt wrapper)

## Scopo

Questo prompt genera una nuova specifica Markdown utilizzando la **SKILL `spec-generator`** disponibile in `.github/skills/spec-generator/`. La SKILL fornisce template, validazione automatica, rilevamento conflitti e documentazione completa. Il risultato sarà un file di specifica completo, strutturato e AI-ready, salvato in `/specs/`.

## REGOLA CRITICA - NON MODIFICARE CODICE

**ATTENZIONE**: Durante la creazione della specifica:

- ✅ **PUOI**: Creare e editare SOLO il file markdown della specifica
- ✅ **PUOI**: Leggere codice esistente per comprendere il contesto
- ✅ **PUOI**: Eseguire build o test per validare la comprensione del sistema
- ❌ **NON PUOI**: Modificare, creare o eliminare file di codice sorgente (.cs, .ts, .js, ecc.)
- ❌ **NON PUOI**: Eseguire comandi che modificano il codice esistente
- ❌ **NON PUOI**: Implementare direttamente la soluzione

**Ricorda**: La specifica è un BLUEPRINT per future implementazioni. Un agente separato implementerà il codice basandosi su questa specifica.

## REGOLA OBBLIGATORIA - LETTURA DEL CONTESTO ALLEGATO

> ⚠️ **Prima di qualsiasi altra operazione**

Se nel contesto corrente sono presenti documenti, file o codice sorgente allegati (come allegati al messaggio, riferimenti a file, o frammenti di codice), **DEVONO ESSERE LETTI ATTENTAMENTE E INTEGRALMENTE** prima di procedere con qualsiasi altra azione.

- DEVI leggere tutti i documenti allegati prima di iniziare il Clarification Loop o qualsiasi altra fase
- DEVI estrarre dal contenuto allegato tutti i requisiti, vincoli e informazioni di dominio e incorporarli nella specifica
- NON DEVI fare domande di chiarimento su argomenti già coperti dal materiale allegato
- Il codice sorgente allegato va trattato come fonte di verità sul comportamento attuale del sistema
- DEVI documentare tutti i file allegati nella Sezione 14 "Files Added to Context"

## Input Richiesti

Questo prompt accetta i seguenti parametri:

| Parametro | Descrizione | Obbligatorio | Default |
|-----------|-------------|--------------|---------|
| `SpecPurpose` | Obiettivo ad alto livello della specifica (cosa deve essere implementato e perché) | ✅ Sì | - |
| `SpecLanguage` | Lingua desiderata per la specifica (it, en, ecc.) | ❌ No | Lingua del prompt |

**Esempio di utilizzo parametri**:
```
SpecPurpose: "Implementare API REST per gestione autenticazione JWT con refresh token e rate limiting"
SpecLanguage: "it"
```

## Fase Preliminare: Discovery e Alignment

Prima di generare la specifica, esegui le seguenti fasi ispirate al workflow del **Plan Agent**:

### 1. Discovery

Esplora il contesto del progetto per raccogliere informazioni sufficienti:

- Leggi le specifiche esistenti in `/specs/` e sottocartelle per identificare pattern, naming e conflitti potenziali
- Consulta la SKILL spec-generator (`SKILL.md`, `examples/`, `references/`) per il template aggiornato
- Esamina il codice rilevante (architettura, entità, API) per comprendere il contesto tecnico del `SpecPurpose`
- Esegui `scripts/check-conflicts.py` per verificare duplicati o overlapping con specifiche esistenti

### 2. Alignment

Valuta il `SpecPurpose` prima di procedere:

- **Se `SpecPurpose` è ambiguo o incompleto**: usa `#tool:vscode/askQuestions` per raccogliere i dettagli mancanti — non fare assunzioni grandi
- **Se emergono vincoli tecnici o dipendenze non ovvie**: segnalali all'utente e chiedi conferma sull'approccio
- **Se ci sono conflitti con specifiche esistenti**: presenta le opzioni all'utente prima di procedere

> **Regola**: Presenta un piano chiaro con tutti i punti aperti risolti PRIMA di generare la specifica. Itera con l'utente finché non c'è approvazione esplicita sull'ambito.

### 3. Salva il contesto di sessione

Salva il contesto in `/memories/session/` via `#tool:vscode/memory`:

- Il `SpecPurpose` raffinato e il tipo di specifica scelto
- Le decisioni prese durante l'alignment
- I conflitti identificati e come sono stati risolti

---

## Processo di Generazione

Quando questo prompt viene invocato, utilizza la **SKILL spec-generator**:

1. **Consulta la SKILL**: Carica `.github/skills/spec-generator/SKILL.md` per guidance e template
2. **Genera scheletro**: Usa `scripts/init-spec.py` per creare il file con metadati e sezioni
3. **Rileva conflitti**: Esegui `scripts/check-conflicts.py` per verificare duplicati/overlapping
4. **Riempi contenuto**: Segui il template nella SKILL per completare tutte le 15 sezioni
5. **Valida conformità**: Esegui `scripts/validate-spec.py` per verificare AI-readiness
6. **Salva il file**: Usa la naming convention da `references/naming-convention.md`

## Output Richiesto

Il prompt deve produrre:

1. **Contenuto completo** del file di specifica in Markdown conforme al template
2. **Nome file valido** secondo la convenzione: `spec-[tipo]-[descrizione].md`
   - Tipo: `architecture`, `design`, `process`, `infrastructure`, `data`, `schema`, `tool`
   - Descrizione: slug in lowercase con trattini (es. `jwt-auth-api`)
   - Esempio completo: `spec-architecture-jwt-auth-api.md`
3. **Percorso di salvataggio**: `/specs/` (per specifiche in sviluppo)

**Nota**: La migrazione a `/specs/implemented/` avviene solo quando l'implementazione è completata al 100%.

## Esempi di Utilizzo

### Esempio 1: Feature Backend API

**Input**:
```
SpecPurpose: "Creare API REST per gestione ordini con autenticazione JWT, validazione input, rate limiting e audit logging"
SpecLanguage: "it"
```

**Output atteso**:
- File: `/specs/spec-architecture-order-management-api.md`
- Tags: `feature`, `backend`, `api`, `security`
- Sezioni: Requirements, Security, API contracts, Task breakdown

### Esempio 2: Bug Fix Database

**Input**:
```
SpecPurpose: "Risolvere deadlock nella stored procedure sp_UpdateOrderStatus quando eseguita in concorrenza da più sessioni"
SpecLanguage: "it"
```

**Output atteso**:
- File: `/specs/spec-bugfix-order-status-deadlock.md`
- Tags: `bugfix`, `database`, `performance`
- Sezioni: Root cause analysis, Solution approach, Test strategy

### Esempio 3: Infrastruttura CI/CD

**Input**:
```
SpecPurpose: "Design pipeline CI/CD con deployment automatico su Azure AKS usando strategie blue-green e rollback automatico"
SpecLanguage: "en"
```

**Output atteso**:
- File: `/specs/spec-infrastructure-azure-cicd-pipeline.md`
- Tags: `infrastructure`, `devops`, `deployment`
- Sezioni: Pipeline stages, Deployment strategy, Rollback procedures

## Istruzione di Esecuzione

**Quando questo prompt viene invocato**, esegui:

> Genera una nuova specifica Markdown per l'obiettivo fornito in `SpecPurpose` utilizzando la SKILL spec-generator.
> 
> 1. Consulta `.github/skills/spec-generator/SKILL.md` per il template completo
> 2. Esegui `scripts/init-spec.py --purpose "<SpecPurpose>" --type <tipo>` per generare lo scheletro
> 3. Esegui `scripts/check-conflicts.py "<SpecPurpose>" --type <tipo>` per rilevare conflitti
> 4. Genera il contenuto completo seguendo i 15 template sections in SKILL.md
> 5. Consulta gli esempi in `.github/skills/spec-generator/examples/` per patterns e struttura
> 6. Crea un nome file valido secondo la convenzione in `references/naming-convention.md`
> 7. Esegui `scripts/validate-spec.py specs/spec-[tipo]-[descrizione].md` prima di salvare
> 8. Salva il file in `/specs/` quando validation passa
> 9. **NON includere** contenuto delle istruzioni: usa la SKILL come guida
> 10. Conferma il percorso e il nome del file salvato

Usa `scripts/validate-spec.py` per verificare che la specifica generata:

- [ ] Segue il template completo con tutte le 15 sezioni da SKILL.md
- [ ] Include tutti i metadati nel frontmatter (title, version, tags, ecc.)
- [ ] Ha un nome file conforme alla convenzione (`spec-[tipo]-[descrizione].md`)
- [ ] Passa validazione conflitti (no duplicati/overlapping)
- [ ] È scritta nella lingua specificata in `SpecLanguage`
- [ ] Contiene task breakdown in formato YAML strutturato per AI agents
- [ ] Include acceptance criteria testabili (Given-When-Then)
- [ ] Passa AI-readiness checklist (≥8/10 controlli)
- [ ] È auto-contenuta e non richiede contesto esterno
- [ ] Usa RFC 2119 keywords (MUST/SHALL/SHOULD/MAY)
- [ ] Include acceptance criteria testabili
- [ ] È auto-contenuta e non richiede contesto esterno

## Fase di Refinement

Dopo aver generato la specifica:

1. Mostra all'utente il nome del file salvato e un riepilogo delle sezioni generate
2. Invita a fornire feedback per ulteriori iterazioni o correzioni
3. Itera il contenuto della specifica fino ad approvazione esplicita dell'utente
4. Aggiorna `/memories/session/` con le decisioni prese durante il refinement

> **Regola**: Non considerare la specifica finalizzata finché l'utente non esprime approvazione esplicita.

## Note Operative

- **Non includere il testo della SKILL nell'output**: Il file di specifica non deve contenere il testo della SKILL, solo applicarne le regole
- **Salva `SpecPurpose` nel frontmatter**: Conserva l'input originale come `source_purpose` per tracciabilità
- **Mantieni coerenza**: Usa gli stessi pattern, terminologia e struttura dalle specifiche in `examples/`
- **Consulta i reference**: Per naming vedi `references/naming-convention.md`, per validazione `references/validation-rules.md`, per conflitti `references/conflict-resolution.md`
- **Richiedi chiarimenti con `vscode/askQuestions`**: Se `SpecPurpose` è ambiguo o incompleto, chiedi dettagli prima di generare — non fare assunzioni grandi
- **SKILL location**: `.github/skills/spec-generator/` — consulta SKILL.md, examples/, references/, scripts/

## SKILL Integration

Questo prompt è un **wrapper per la SKILL spec-generator** disponibile in:
- **Location**: `.github/skills/spec-generator/`
- **Main Documentation**: `SKILL.md` (725 righe)
- **Python Scripts**: `scripts/` (init-spec.py, check-conflicts.py, validate-spec.py)
- **Examples**: `examples/` (architecture, bugfix, design)
- **References**: `references/` (naming, validation, conflicts)
- **Quick Start**: `README.md`

## Prompt Metadata

- **Prompt Version**: 2.2.0
- **SKILL Version**: 1.0.0
- **Last Updated**: 2026-03-23
- **Changelog**:
  - v2.2.0: Integration of Plan.agent.md workflow — added Discovery, Alignment, Refinement phases; explicit `vscode/askQuestions` usage; session memory persistence; fixed malformed `## NUsa la SKILL` section heading
  - v2.1.0: Integration with spec-generator SKILL (removes direct instruction file reference)
  - v2.0.0: Major restructure for improved AI readability and task breakdown
  - v1.0.0: Initial template
