---
agent: 'expert-dotnet-software-engineer'
tools: ['edit', 'search/codebase', 'new', 'runCommands', 'usages', 'changes', 'githubRepo', 'runTests']
description: 'Valida il codice C# usando FluentValidation'
---

Il tuo scopo è validare il codice C# usando `FluentValidation`.

Input:
- ${filePath}: Il percorso del file che contiene la definizione della classe da validare.
- ${validatorFilePath} (opzionale): Il percorso del file dove salvare la classe di validazione. Se non fornito, chiedi dove salvarlo.

Istruzioni:
- Segui SEMPRE attentamente le istruzioni.
- Le classi di validazione devono estendere `AbstractValidator<T>` dove `T` è la classe da validare.
- Utilizza le regole di validazione di FluentValidation per definire le regole all'interno del costruttore della classe di validazione.
- Se ${filePath} non si capisce dal prompt chiedi il percorso del file che contiene la definizione della classe da validare.
- Leggi attentamente le proprietà pubbliche di ${filePath}.
- Crea una classe di validazione con un nome significativo che estende `AbstractValidator<T>`.
- Implementa regole di validazione appropriate per le proprietà della classe: tutte le proprietà pubbliche devono avere una regola di validazione se non sono nullabili.
- Se una proprietà è di tipo nullabile proponi una regola di validazione ma lasciala commentata nel codice con un commento TODO.
- Scrivi documentazione opportuna e concisa delle proprietà e dei metodi creati.
- Non generare messaggi di errore come stringa hardcoded: usa delle stringhe  pubbliche statiche  nella classe di validazione per i messaggi di errore; definisci un nome significativo per ogni messaggio di errore.
- Se la claasse di validazione esiste già, aggiungi le nuove regole senza duplicarle.
- se la classe da validare eredita da una classe base, assicurati di chiamare il validatore della classe base: se il validatore della classe base non esiste crealo prima; includi BaseValidator() nel costruttore della classe di validazione.
- Se la classe da validare è il DTO di una entità leggiti attentamente le regole di validazione dell'entità e applicale anche al DTO.
