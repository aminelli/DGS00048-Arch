# Introduzione ai Database Pattern per Microservizi

← [Service Mesh](../pattern-progettazione/05_service-mesh.md) | [Database per Service →](./02_database-per-service.md)

---

## Introduzione e motivazioni

Uno degli aspetti più sfidanti dei microservizi è la **gestione dei dati**. Nei sistemi distribuiti, la regola fondamentale è che ogni servizio dovrebbe possedere i propri dati — ma questo crea nuove sfide: come si mantiene la consistenza? Come si fanno query che attraversano i confini di più servizi? Come si gestiscono le transazioni distribuite?

---

## Concetti chiave

| Pattern | Problema risolto |
|---------|-----------------|
| **Database per Service** | Isolamento dei dati — ogni servizio ha il proprio DB |
| **Shared Database** | Anti-pattern — database condiviso tra servizi |
| **CQRS** | Separazione Read Model da Write Model |
| **Saga** | Transazioni distribuite senza 2PC |

---

## Come funziona

```mermaid
flowchart TB
    subgraph Anti-pattern - Shared DB
        S1[Service A] & S2[Service B] & S3[Service C] --> DB_SHARED[(DB condiviso)]
    end

    subgraph Best Practice - DB per Service
        S4[Service A] --> DB_A[(DB A)]
        S5[Service B] --> DB_B[(DB B)]
        S6[Service C] --> DB_C[(DB C)]
    end

    style Anti-pattern - Shared DB fill:#ffcccc
    style Best Practice - DB per Service fill:#ccffcc
```

---

## Riferimenti

- *Microservices Patterns* — Chris Richardson, Manning 2018
- *Designing Data-Intensive Applications* — Martin Kleppmann, O'Reilly 2017
- Pat Helland, "Life Beyond Distributed Transactions" — ACM Queue
