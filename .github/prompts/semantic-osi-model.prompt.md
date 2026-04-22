---
description: 'Genera semantic-model.osi.yaml da EF Core / SQL schema del progetto corrente'
---

Genera `semantic-model.osi.yaml` seguendo la skill **semantic-osi-model** (spec OSI 0.1.1).

**Analisi sorgenti** (in ordine di priorità):
1. Se è allegato al contesto un file `.sql` di schema, usalo come fonte primaria; altrimenti chiedi all'utente se è disponibile prima di procedere.
2. Leggi tutti i file `*Migration*.cs`, `*Context*.cs` e `*DbContext*.cs`.
3. Leggi anche il codice che referenzia il DAL (services, repositories, endpoint) per arricchire la semantica.

**Genera il YAML**:
- `datasets`: un entry per ogni entità con `source`, `primary_key`, `fields` (con espressioni ANSI_SQL) e `ai_context.synonyms` derivati dal nome della classe.
- `relationships`: FK identificate nei file di mapping o migration.
- `metrics`: 3–5 metriche business rilevanti basate sui nomi delle entità e sulle colonne numeriche/date trovate.

**Post-generazione**: se nel progetto esistono file `AGENTS.md` che referenziano il DAL o i modelli analizzati, valuta se aggiornarli con un riferimento a `semantic-model.osi.yaml` e procedi solo se lo ritieni opportuno.
