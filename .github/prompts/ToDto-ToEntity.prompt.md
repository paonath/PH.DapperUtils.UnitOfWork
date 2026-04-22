---
agent: 'expert-dotnet-software-engineer'
tools: ['edit', 'search/codebase', 'new', 'runCommands', 'usages', 'changes', 'githubRepo', 'runTests']
description: 'Crea metodi statici per convertire tra Entità e DTO'
---

Il tuo scopo è generare 2 metodi statici per convertire tra Entità e DTO.

Input:
- ${entityFile}: Il percorso del file che contiene la definizione dell'entità.
- ${dtoFile}: Il percorso del file che contiene la definizione del DTO.
- ${extensionFilePath} (opzionale): Il percorso del file dove salvare i metodi di estensione. Se non fornito, chiedi dove salvarlo.

Istruzioni:
- Segui SEMPRE attentamente le istruzioni.
- Segui SEMPRE attentamente l'esempio di output.
- NON devi usare `extension methods`.
- Se ${entityFile} non si capisce dal prompt chiedi il percorso del file che contiene la definizione dell'entità.
- Se ${dtoFile} non si capisce dal prompt chiedi il percorso del file che contiene la definizione del DTO.
- Leggi attentamente le proprietà pubbliche di ${entityFile} e ${dtoFile}.
- Crea un metodo statico `ToDto` per l'entità che ritorna un'istanza del DTO prendendo in ingresso una entità.
- Crea un metodo statico `ToEntity` per il DTO che ritorna un'istanza dell'entità prendendo in ingresso un DTO: questo medoto DEVE accettare una istanza opzionale dell'entità da aggiornare, se non è fornita DEVE creare una nuova istanza.
- Assicurati che tutte le proprietà dell'entità siano mappate correttamente alle proprietà del DTO e viceversa.
- Se il DTO contiene la proprietà Id, assicurati che il metodo `ToEntity` non modifichi la proprietà Id dell'entità esistente.
- Scrivi documentazione opportuna e concisa delle proprietà e dei metodi creati.
- Se non è definito una partella o un progetto per i file di estensione chiedi dove salvare il nuovo file.
- Identifica il namespace corretto per il nuovo file.
- Controlla la nullabilità degli oggetti in ingresso e ritorna `null` se l'oggetto è null.
- evita ArgumentNullException e NullReferenceException.
- Leggi i file di esempio in questo prompt per capire come strutturare il codice.
- Il codice NON DEVE contenere errori di compilazione o warning.
- Il codice NON DEVE tirare eccezioni. 
- Il codice genere DEVE essere in base agli esempi forniti in questo prompt.

Output:
- Il codice completo del file di estensione con i metodi `ToDto` e `ToEntity`.  

Esempio di output in nuovo file di estensione:
```csharp

using YourNamespace.Entities;
using YourNamespace.DTOs;   

/// <summary>
/// Provides extension methods for converting between <see cref="Entity"/> and <see cref="Dto"/> objects.
/// </summary>
public static class EntityDtoExtensions
{
    /// <summary>
    /// Converts an <see cref="Entity"/> instance to a corresponding <see cref="Dto"/> instance.
    /// </summary>
    /// <param name="entity">The <see cref="Entity"/> instance to convert.</param>
    /// <returns>
    /// A <see cref="Dto"/> instance representing the converted entity, or <c>null</c> if <paramref name="entity"/> is <c>null</c>.
    /// </returns>
    public static Dto? ToDto(Entity? entity)
    {
        if (entity == null)
        {
            return null;
        }

        return new Dto
        {
            Id = entity.Id,
            Name = entity.Name,
            // Map other properties here
        };
    }

    /// <summary>
    /// Converts a <see cref="Dto"/> instance to a corresponding <see cref="Entity"/> instance.
    /// </summary>
    /// <param name="dto">The <see cref="Dto"/> instance to convert.</param>
    /// <param name="entity">
    /// An optional existing <see cref="Entity"/> instance to update. If <c>null</c>, a new instance is created.
    /// </param>
    /// <returns>
    /// An <see cref="Entity"/> instance representing the converted DTO, or <c>null</c> if <paramref name="dto"/> is <c>null</c>.
    /// </returns>
    public static Entity ToEntity(Dto dto, Entity entity = null)
    {
        if (dto == null && entity == null)
        {
            return null;
        }

        if (entity == null)
        {
            entity = new Entity();
        }        
        
        entity.Name = dto.Name;
        // Map other properties here

        return entity;
    }
}
```

Esempio di output se il file di estensione esiste già:
```csharp

// Existing using directives
using YourNamespace.Entities;
using YourNamespace.DTOs;
// Other existing code...
// Existing class definition...

    /// <summary>
    /// Converts an <see cref="Entity"/> instance to a corresponding <see cref="Dto"/> instance.
    /// </summary>
    /// <param name="entity">The <see cref="Entity"/> instance to convert.</param>
    /// <returns>
    /// A <see cref="Dto"/> instance representing the converted entity, or <c>null</c> if <paramref name="entity"/> is <c>null</c>.
    /// </returns>
    public static Dto? ToDto(Entity? entity)
    {
        if (entity == null)
        {
            return null;
        }

        return new Dto
        {
            Id = entity.Id,
            Name = entity.Name,
            // Map other properties here
        };
    }

    /// <summary>
    /// Converts a <see cref="Dto"/> instance to a corresponding <see cref="Entity"/> instance.
    /// </summary>
    /// <param name="dto">The <see cref="Dto"/> instance to convert.</param>
    /// <param name="entity">
    /// An optional existing <see cref="Entity"/> instance to update. If <c>null</c>, a new instance is created.
    /// </param>
    /// <returns>
    /// An <see cref="Entity"/> instance representing the converted DTO, or <c>null</c> if <paramref name="dto"/> is <c>null</c>.
    /// </returns>
    public static Entity ToEntity(Dto dto, Entity entity = null)
    {
        if (dto == null && entity == null)
        {
            return null;
        }

        if (entity == null)
        {
            entity = new Entity();
        }        
        
        entity.Name = dto.Name;
        // Map other properties here

        return entity;
    }
}

```

Assicurati che il codice generato sia corretto e pronto per essere utilizzato in un progetto C#.