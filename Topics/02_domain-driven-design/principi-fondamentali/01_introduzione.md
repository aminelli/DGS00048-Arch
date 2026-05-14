# Domain-Driven Design — Introduzione

← [Thread Pool](../../01_architettura-oop-ood/pattern-concorrenza/05_thread-pool.md) | [Dominio e Sottodominio →](02_dominio-sottodominio.md)

---

## Introduzione e motivazioni

**Domain-Driven Design (DDD)** è un approccio allo sviluppo software proposto da **Eric Evans** nel 2003 ("Blue Book") che pone il **dominio di business** al centro del design del software. L'idea fondamentale è che la complessità del software nasce dalla complessità del business — non dalla tecnologia.

**Problema risolto:** Nei sistemi enterprise complessi, la logica di business si disperde ovunque (controller, DTO, stored procedure, servizi utility). Il codice non rispecchia il linguaggio del business — gli sviluppatori parlano di "tabelle" e "oggetti", i domain expert parlano di "ordini" e "politiche". DDD allinea il modello software alla realtà del business.

---

## Concetti chiave

| Concetto | Descrizione breve |
|----------|-------------------|
| **Domain** | Il problema di business che il software deve risolvere |
| **Model** | Astrazione del dominio che cattura le regole essenziali |
| **Ubiquitous Language** | Linguaggio comune tra sviluppatori e domain expert |
| **Bounded Context** | Confine esplicito entro cui un modello è valido |
| **Strategic Design** | Organizzazione dei Bounded Context e delle loro relazioni |
| **Tactical Design** | Blocchi costruttivi (Entity, Value Object, Aggregate, ecc.) |

---

## I due livelli del DDD

```mermaid
flowchart TB
    subgraph Strategic["Strategic Design (macro)"]
        A[Identificazione del Dominio]
        B[Sottodomini: Core, Supporting, Generic]
        C[Bounded Context]
        D[Context Map: relazioni tra BC]
    end

    subgraph Tactical["Tactical Design (micro)"]
        E[Entity]
        F[Value Object]
        G[Aggregate]
        H[Repository]
        I[Domain Service]
        J[Domain Event]
        K[Factory]
    end

    Strategic --> Tactical
    C --> G
    D --> J
```

---

## Perché DDD

Tre forze che rendono il DDD necessario nei sistemi enterprise:

1. **Complessità del dominio:** le regole di business sono intricate, cambiano frequentemente, e richiedono esperti di dominio per essere comprese correttamente.
2. **Allineamento business-IT:** senza un linguaggio comune, i requisiti vengono persi nella traduzione tra business e sviluppo.
3. **Scalabilità del team:** grandi sistemi richiedono team multipli — i Bounded Context definiscono confini espliciti di ownership.

---

## Quando usare DDD

| Situazione | DDD adatto? |
|------------|-------------|
| Dominio complesso con molte regole di business | ✅ Sì |
| Accesso semplice a dati (CRUD) | ❌ No — overkill |
| Team multipli su un sistema grande | ✅ Sì |
| Startup con dominio non ancora definito | ⚠️ Parzialmente (Bounded Context sì, Aggregate complessi no) |
| Sistemi di reporting/analytics | ❌ No — architettura CQRS semplificata |

---

## Riferimenti

- *Domain-Driven Design* — Eric Evans, Addison-Wesley, 2003 (il "Blue Book")
- *Implementing Domain-Driven Design* — Vaughn Vernon, 2013 (il "Red Book")
- *Domain-Driven Design Distilled* — Vaughn Vernon, 2016 (versione sintetica)

---

## Riepilogo

- DDD pone il dominio di business al centro del design
- Strategic Design: Bounded Context, Ubiquitous Language, Context Map
- Tactical Design: Entity, Value Object, Aggregate, Repository, Domain Service, Domain Event
- DDD è utile per sistemi complessi, non per CRUD semplici
- Ubiquitous Language è il prerequisito: senza di esso il modello non rispecchia il business

---

## Domande di verifica

1. Qual è la differenza tra Strategic Design e Tactical Design in DDD?
2. In quali situazioni DDD è controproducente?
3. Perché l'Ubiquitous Language è considerato il fondamento di DDD?

<details>
<summary>Risposte attese</summary>

1. Strategic Design opera a livello macro: identifica i Bounded Context (confini del modello), i sottodomini (Core/Supporting/Generic), e le relazioni tra BC (Context Map). Risponde a "Come organizziamo il sistema?". Tactical Design opera a livello micro dentro un Bounded Context: definisce i blocchi costruttivi del modello (Entity, Value Object, Aggregate, Repository). Risponde a "Come implementiamo il modello?".
2. DDD è controproducente quando: (1) Il dominio è semplice (CRUD, proxy verso DB) — overhead di astrazione senza benefici; (2) Il team è piccolo e il prodotto è un MVP — il costo di apprendimento supera il beneficio; (3) Il dominio non è ancora definito — un modello prematuro diventa debito tecnico; (4) Il sistema è di reporting/analytics — le query sono l'operazione principale, non i comandi.
3. Senza Ubiquitous Language, sviluppatori e domain expert parlano di cose diverse con parole diverse (o le stesse parole con significati diversi). Il codice usa termini tecnici ("UserRecord", "processItem") mentre il business parla di "Cliente", "Ordine". Quando cambiano i requisiti, la traduzione introduce errori. Ubiquitous Language fa sì che il modello nel codice rispecchi esattamente il dominio — quando un domain expert legge il codice, lo capisce.

</details>
