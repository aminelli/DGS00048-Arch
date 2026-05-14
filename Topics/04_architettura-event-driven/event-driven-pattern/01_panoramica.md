# Panoramica dei Pattern Event-Driven

← [Caratteristiche principali](../caratteristiche/01_caratteristiche-principali.md) | [Event Mediator →](../event-mediator/01_event-mediator-pattern.md)

---

## Introduzione e motivazioni

L'architettura event-driven non è un pattern unico — è una famiglia di pattern che condividono il concetto di evento come meccanismo di comunicazione. Ogni pattern ha caratteristiche diverse per quanto riguarda l'accoppiamento, la complessità e il controllo del flusso.

---

## I 4 pattern event-driven principali

| Pattern | Controllo flusso | Accoppiamento | Complessità | Use case |
|---------|-----------------|---------------|-------------|---------|
| **Event Mediator** | Centralizzato (orchestratore) | Medio | Media | Workflow complessi |
| **Event Broker** | Distribuito (choreography) | Basso | Alta (implicita) | Microservizi autonomi |
| **Broadcast** | Fan-out automatico | Basso | Bassa | Notifiche, cache invalidation |
| **Polling** | Pull-based (consumer) | Basso | Bassa | Batch, legacy integration |

---

## Mappa visuale

```mermaid
flowchart TB
    EDA[Architettura Event-Driven]

    EDA --> MED[Event Mediator\nOrchestrazione centrale]
    EDA --> BRK[Event Broker\nChoreography]
    EDA --> BRD[Broadcast\nFan-out]
    EDA --> POL[Polling\nPull-based]

    MED -->|Esempio| MED_EX[Saga orchestrata\nBPEL, AWS Step Functions]
    BRK -->|Esempio| BRK_EX[Kafka Consumer Groups\nRabbitMQ exchanges]
    BRD -->|Esempio| BRD_EX[Redis pub/sub\nSSE, WebSocket broadcast]
    POL -->|Esempio| POL_EX[Outbox pattern\nWebhook retry]

    style EDA fill:#f0f0f0
    style MED fill:#fff3cd
    style BRK fill:#d4edda
    style BRD fill:#cce5ff
    style POL fill:#f8d7da
```

---

## Quando usare quale pattern

```mermaid
flowchart TD
    A{Il flusso ha\nstep sequenziali\nda coordinare?} -->|Sì| B[Event Mediator]
    A -->|No| C{Servizi autonomi\nche reagiscono\nindipendentemente?}
    C -->|Sì| D[Event Broker\nChoreography]
    C -->|No| E{Notifica a molti\nconsumer in parallelo?}
    E -->|Sì| F[Broadcast / Pub-Sub]
    E -->|No| G[Polling\nBatch o Legacy]
```

---

## Riepilogo rapido

- **Event Mediator:** orchestratore centrale conosce il flusso completo — più controllo, più accoppiamento
- **Event Broker:** ogni servizio reagisce autonomamente — meno accoppiamento, flusso implicito difficile da tracciare
- **Broadcast:** un evento va a tutti i subscriber contemporaneamente — ideale per notifiche e invalidazione cache
- **Polling:** il consumer chiede periodicamente se ci sono nuovi dati — semplice, meno real-time

I capitoli successivi approfondiscono ciascun pattern con codice, diagrammi e casi reali.
