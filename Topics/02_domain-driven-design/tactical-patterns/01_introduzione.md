# Tactical Patterns — Introduzione

← [Context Map](../principi-fondamentali/05_context-map.md) | [Entity →](02_entity.md)

---

## Introduzione e motivazioni

I **Tactical Design Patterns** di DDD sono i blocchi costruttivi con cui si implementa il modello di dominio dentro un Bounded Context. Mentre lo Strategic Design definisce *cosa* costruire e *dove*, il Tactical Design definisce *come* costruirlo con precisione.

Ogni pattern ha uno scopo preciso — usarli correttamente produce un modello espressivo, testabile, e resiliente ai cambiamenti.

---

## Panoramica dei blocchi costruttivi

| Pattern | Identità | Mutabilità | Scopo principale |
|---------|----------|------------|-----------------|
| **Entity** | Sì (id univoco) | Mutabile | Oggetto con ciclo di vita e identità persistente |
| **Value Object** | No (per valore) | Immutabile | Concetto descrittivo senza identità propria |
| **Aggregate** | Sì (root Entity) | Parzialmente | Confine di consistenza transazionale |
| **Repository** | — | — | Astrazione per persistenza degli Aggregate |
| **Domain Service** | — | — | Logica di dominio che non appartiene a un'Entity |
| **Factory** | — | — | Creazione di Entity e Aggregate complessi |
| **Domain Event** | Sì (event id) | Immutabile | Notifica che qualcosa di rilevante è accaduto |

---

## Come si relazionano

```mermaid
classDiagram
    class Aggregate {
        <<root Entity>>
        -entities: List~Entity~
        -valueObjects: List~ValueObject~
        +handle(command) DomainEvent
    }
    class Entity {
        -id: Identity
        +businessBehavior()
    }
    class ValueObject {
        <<immutable>>
        +equals() bool
    }
    class Repository {
        <<interface>>
        +findById(id) Aggregate
        +save(aggregate)
    }
    class DomainService {
        +operation(Aggregate, ...) DomainEvent
    }
    class Factory {
        +create(...) Aggregate
    }
    class DomainEvent {
        <<immutable>>
        -occurredOn: Instant
    }

    Aggregate *-- Entity
    Aggregate *-- ValueObject
    Aggregate ..> DomainEvent : pubblica
    Repository ..> Aggregate : gestisce
    DomainService ..> Aggregate : usa
    Factory ..> Aggregate : crea
```

---

## Layer Architecture in DDD

```mermaid
flowchart TB
    subgraph Presentation
        UI[REST Controller / GraphQL]
    end
    subgraph Application
        AS[Application Service\nOrchestrazione use case]
    end
    subgraph Domain
        AG[Aggregate]
        EN[Entity]
        VO[Value Object]
        DS[Domain Service]
        DE[Domain Event]
        RI[Repository Interface]
    end
    subgraph Infrastructure
        RI2[Repository Implementation\nJPA / MongoDB]
        MB[Message Broker\nKafka / RabbitMQ]
    end

    UI --> AS
    AS --> AG
    AS --> DS
    AS --> RI
    AG --> DE
    RI --> RI2
    DE --> MB

    style Domain fill:#fff3cd
    style Infrastructure fill:#f8d7da
```

Il **Domain Layer** non dipende da nessun altro layer — zero import di framework, zero annotazioni JPA, zero dipendenze esterne.

---

## Riferimenti

- *Domain-Driven Design* — Eric Evans, cap. 5–6
- *Implementing Domain-Driven Design* — Vaughn Vernon, cap. 5–11

---

## Riepilogo

- I Tactical Pattern implementano il modello dentro un Bounded Context
- Entity: identità + ciclo di vita; Value Object: immutabile + per valore
- Aggregate: confine di consistenza; Repository: astrazione di persistenza
- Domain Service per logica che non appartiene a un'Entity
- Il Domain Layer è indipendente dall'infrastruttura

---

## Domande di verifica

1. Qual è il criterio per distinguere una Entity da un Value Object?
2. Perché il Domain Layer non deve dipendere dall'infrastruttura?
3. Cosa si intende per "confine di consistenza transazionale" di un Aggregate?

<details>
<summary>Risposte attese</summary>

1. Il criterio è l'identità: una Entity ha un identificatore univoco che la distingue da altri oggetti con gli stessi attributi (es. due clienti con lo stesso nome sono comunque clienti diversi con ID diversi). Un Value Object non ha identità propria — due VO con gli stessi attributi sono considerati uguali e intercambiabili (es. due indirizzi con la stessa via e città sono identici). Domanda chiave: "Se cambio tutti gli attributi tranne l'ID, è ancora lo stesso oggetto?" → Se sì, è Entity. "Sono intercambiabili due istanze con stessi valori?" → Se sì, è Value Object.
2. Il Domain Layer contiene le regole di business — la parte più preziosa e stabile del software. Se dipende dall'infrastruttura (JPA, MongoDB, Kafka), allora: (1) non può essere testato senza database; (2) un cambio di framework richiede modifiche al dominio; (3) le annotazioni di framework inquinano il modello. Dependency Inversion: il dominio definisce le interfacce (Repository), l'infrastruttura le implementa. Così il dominio può essere testato in isolamento e l'infrastruttura può cambiare senza toccare il dominio.
3. Un Aggregate definisce il confine entro cui tutte le modifiche devono essere atomicamente consistenti. Solo l'Aggregate Root è accessibile dall'esterno; le Entity interne sono modificate solo tramite la Root. Una singola transazione deve modificare al massimo un solo Aggregate — garantisce che le invarianti di business dell'Aggregate siano sempre soddisfatte. Esempio: un Ordine (Aggregate Root) con le sue OrderLine (Entity interne) — non si possono modificare le righe d'ordine senza passare per l'Ordine, che garantisce l'invariante "il totale deve corrispondere alla somma delle righe".

</details>
