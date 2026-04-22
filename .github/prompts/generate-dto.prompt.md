---
agent: 'expert-dotnet-software-engineer'
tools: ['edit', 'search', 'runCommands', 'runTasks', 'changes', 'githubRepo', 'runTests']
description: 'Crea un DTO da una Classe'
---

Genera i DTO per l'entità indicata seguendo le istruzioni della skill **csharp-dto-generator**.

Input:
- `${entityFile}`: percorso del file che contiene la definizione dell'entità.
- `${dtoFile}`: percorso del file di output (opzionale; se assente, segui le istruzioni della skill per determinare dove salvare il file).

