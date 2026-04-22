---
description: 'Prompt wrapper to create a documentation file using the project instruction file.'
---

# Crea un file di documentazione (prompt wrapper)

Scopo: Questo prompt genera un documento Markdown analizzando quanto richiesto dal prompt immesso dall'utente.  Il risultato sarà un file di documentazione completo e ben strutturato salvato nel percorso `/docs/`. Il file avrà lo scopo di documentare funzionalità, moduli, o componenti del progetto come richiesto. il file sarà chiamato con il prefisso `doc.` seguito da una descrizione concisa del contenuto.

## REGOLA CRITICA - NON MODIFICARE CODICE

**ATTENZIONE**: Quando esegui questo prompt di creazione:
- Devi creare e editare ESCLUSIVAMENTE il file markdown della specifica esistente
- NON devi MAI modificare, creare, o eliminare codice sorgente esistente (file .cs, .ts, .js, ecc.)
- NON devi eseguire comandi che modificano file di codice
- Puoi SOLO leggere codice esistente per comprendere il contesto e migliorare la specifica oppure effettuare una BUILD o LANCIARE TEST se strettamente necessario per la revisione e l'analisi di documentazione.
- Leggi e applica esattamente le regole e il template presenti in `.github/instructions/documentation.instructions.md`.
- Non copiare o ripetere il testo delle istruzioni nel risultato; fai solo riferimento al loro percorso e applica le regole.
- Ricevi il parametro `${input:DocPurpose}` che contiene l'obiettivo ad alto livello della specifica e usalo come input principale per effettuare la ricerca e creare la documentazione richiesta.
- Salva il il parametro `${input:DocPurpose}` come riferimento nel frontmatter del file di documentazione assieme al nome del modello usato per generare il documento.

Output richiesto dal prompt:

1. Il contenuto completo del file di specifica in Markdown conforme al template del file di istruzioni.
2. Un nome file conforme alla convenzione: `doc.[a-z0-9-]+.md` (es. `doc.architecture-auth.md`).
3. Il percorso dove salvare il file: `/docs/`.
4. Il file potrà includere esempi di codice, diagrammi, tabelle, e qualsiasi altra risorsa utile per una documentazione completa.
5. Assicurati che il documento sia facilmente leggibile e ben organizzato, con sezioni chiare e titoli appropriati.
6. Assicurati di includere un sommario se il documento è lungo o complesso.
7. Assicurati di inserire il commit hash git di riferimento e il branch git nel frontmatter del file di documentazione.
8. Se necessario effettua build o esegui test per analizzare il codice sorgente e generare una documentazione accurata.