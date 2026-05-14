# Guida alla Scelta — Pattern Event-Driven

← [Polling](../polling/01_polling-pattern.md) | [SOA — Indice →](../../05_architettura-soa/00_indice.md)

---

## Introduzione e motivazioni

Scegliere il pattern event-driven corretto richiede di valutare: la necessità di coordinazione centralizzata, il grado di accoppiamento tollerabile, i requisiti di latenza, la complessità operativa e la criticità dei messaggi. Questo file fornisce una tabella comparativa, un decision tree e criteri pratici.

---

## Tabella comparativa completa

| Criterio | Event Mediator | Event Broker | Broadcast | Polling |
|----------|---------------|-------------|-----------|---------|
| **Controllo flusso** | Centralizzato | Distribuito | Fan-out | Pull-based |
| **Accoppiamento** | Medio | Basso | Basso | Basso |
| **Latenza** | Bassa | Bassissima | Bassissima | Media/Alta |
| **Persistenza eventi** | Dipende dal broker | ✅ Kafka | ❌ Redis | ✅ DB/Outbox |
| **Compensazione** | ✅ Facile | ❌ Complessa (saga) | N/A | ✅ Retry |
| **Tracciabilità** | ✅ Centralizzata | ❌ Distribuita | ❌ Nessuna | ✅ Semplice |
| **Infrastruttura** | Step Functions / Temporal | Kafka / RabbitMQ | Redis / SSE | Solo HTTP/DB |
| **Team size** | Medio-grande | Grande | Qualsiasi | Qualsiasi |
| **Complessità operativa** | Media | Alta | Bassa | Bassissima |

---

## Decision Tree

```mermaid
flowchart TD
    A{Il flusso ha step\nordipendenti e\ncompensazioni?} -->|Sì| B[Event Mediator\nSaga orchestrata]
    A -->|No| C{Servizi autonomi\nche devono scalare\nindipendentemente?}

    C -->|Sì| D{Alta frequenza\no eventi critici?}
    D -->|Sì| E[Event Broker\nKafka]
    D -->|No| F[Event Broker\nRabbitMQ]

    C -->|No| G{Tutti i subscriber\nnecessitano l'evento?}
    G -->|Sì| H{Criticità?}
    H -->|Alta| I[Broadcast su Kafka\ncon Consumer Group per istanza]
    H -->|Bassa| J[Broadcast Redis Pub/Sub\no SSE per browser]

    G -->|No| K{Sistema legacy\no batch?}
    K -->|Sì| L[Polling con backoff\noutbox per DB→broker]
    K -->|No| M{Real-time\nrichiesto?}
    M -->|Sì| E
    M -->|No| L
```

---

## Esempi di codice

```java
// *** Framework di decisione — pseudocodice commentato ***

public class EventPatternSelector {

    // CASO 1: Checkout e-commerce — multiple step con compensazione
    // → Event Mediator (saga orchestrata)
    // Perché: Reserve Stock → Charge Payment → Create Shipment
    //         Se Payment fallisce → devo compensare lo stock
    //         Devo sapere dove si è fermato il flusso

    // CASO 2: Pubblicazione articolo su CMS
    // → Event Broker (choreography)
    // Perché: ArticlePublishedEvent → N consumer autonomi
    //         SearchIndexer, CacheInvalidator, NotificationService, AnalyticsService
    //         Ognuno scala indipendentemente, nessuna dipendenza tra loro

    // CASO 3: Deploy di nuova configurazione feature flags
    // → Broadcast Redis Pub/Sub
    // Perché: tutte le istanze devono ricevere la stessa config entro 100ms
    //         Messaggi non critici (se un'istanza la perde, ricarica al prossimo poll)

    // CASO 4: Integrazione con sistema legacy SAP (espone solo file CSV ogni ora)
    // → Polling (batch)
    // Perché: il sistema legacy non supporta webhook né eventi
    //         Batch schedulato ogni ora, elaborazione idempotente

    // CASO 5: Progress bar di un job di elaborazione PDF
    // → Short Polling con backoff esponenziale
    // Perché: il client non può usare SSE (dietro proxy che chiude connessioni lunghe)
    //         Poll ogni 2s → backoff a 5s → 10s → max 30s

    public static EventPattern select(EventPatternCriteria c) {
        if (c.requiresCompensation() && c.hasSequentialSteps()) {
            return EventPattern.EVENT_MEDIATOR;
        }
        if (c.servicesAreAutonomous() && c.requiresHighThroughput()) {
            return EventPattern.EVENT_BROKER_KAFKA;
        }
        if (c.allSubscribersNeedEvent() && !c.isCritical()) {
            return EventPattern.BROADCAST_REDIS;
        }
        if (c.isLegacyIntegration() || c.isBatch()) {
            return EventPattern.POLLING;
        }
        // Default sicuro per nuovi progetti event-driven
        return EventPattern.EVENT_BROKER_KAFKA;
    }
}
```

---

## Casi d'uso tipici per ogni pattern

| Pattern | Casi d'uso tipici |
|---------|-----------------|
| **Event Mediator** | Checkout/ordini multi-step, KYC fintech, onboarding utente, processi approvazione |
| **Event Broker (Kafka)** | Feed social, analisi real-time, microservizi ad alta frequenza, Event Sourcing |
| **Event Broker (RabbitMQ)** | Task queue, email async, elaborazione immagini, routing complesso |
| **Broadcast Redis** | Cache invalidation, feature flags, configurazione dinamica, sessioni |
| **SSE** | Dashboard live, progress bar, notifiche browser, stock ticker |
| **Short Polling** | Status job, CI/CD checks, batch progress |
| **Long Polling** | Chat semplice, notifiche in app, sistemi senza WebSocket |
| **Outbox Polling** | Garantire at-least-once tra DB e broker in qualsiasi microservizio |

---

## Best practice generali

1. **Iniziare semplice** — Polling o HTTP REST sono sufficienti per molti casi; non aggiungere Kafka "per scalabilità futura".
2. **Documentare il flusso eventi** — in choreography il flusso è implicito; usare Event Storming o sequence diagram.
3. **Monitoraggio dei consumer lag** — in Kafka, il consumer lag indica ritardi di processamento.
4. **SLA diversi per pattern diversi** — Kafka: ms; Polling: secondi/minuti; Long Polling: < 1s.
5. **Combinare i pattern** — un sistema maturo usa tutti: Mediator per checkout, Broker per analytics, Broadcast per cache, Polling per integrazione legacy.

---

## Anti-pattern e errori comuni

1. **One-size-fits-all:** usare Kafka per tutto — cache invalidation su Kafka è overkill quando Redis Pub/Sub bastava.
2. **Choreography per flussi complessi:** saga choreography con 6 step → flusso impossibile da tracciare e debuggare.
3. **Polling senza backoff:** DoS accidentale al server in presenza di molti client.

---

## Riferimenti

- *Enterprise Integration Patterns* — Hohpe & Woolf
- *Microservices Patterns* — Chris Richardson, cap. "Saga"
- Martin Fowler, "What do you mean by Event-Driven?" — martinfowler.com
- *Designing Event-Driven Systems* — Ben Stopford, O'Reilly

---

## Riepilogo

- Mediator: flussi con compensazione e visibilità centralizzata
- Broker: microservizi autonomi, alta frequenza, persistenza
- Broadcast: tutti i subscriber, messaggi non critici, real-time
- Polling: legacy, batch, semplicità operativa massima
- Combinare i pattern è la norma nei sistemi maturi

---

## Domande di verifica

1. Un sistema di prenotazione hotel ha questi step: verifica disponibilità → blocco camera → addebito carta → conferma prenotazione → invio email. Quale pattern sceglieresti e perché?
2. Qual è il consumer lag in Kafka e perché è un KPI critico?
3. **(Scelta multipla)** Per invalidare una cache distribuita su 10 istanze di un'applicazione web:
   - a) Event Broker Kafka con Consumer Group
   - b) Redis Pub/Sub Broadcast ✓
   - c) Short Polling ogni secondo
   - d) Event Mediator con Step Functions
4. Un'architettura a microservizi ha: checkout (ordine), catalogo (aggiorna prezzi), notifiche (email), analytics (metriche), cache (CDN invalidation). Quale pattern assegneresti a ciascun flusso?

<details>
<summary>Risposte attese</summary>

1. **Event Mediator.** Motivazione: il flusso ha step sequenziali con dipendenze (non puoi addebitare la carta se la camera non è disponibile) e richiede compensazioni chiare: se l'addebito fallisce → devi liberare il blocco della camera; se la conferma fallisce → devi rimborsare la carta e liberare la camera. Con Choreography (Broker), queste compensazioni sarebbero distribuite tra i servizi e difficili da coordinare. Con il Mediator (es. Temporal.io o AWS Step Functions), lo stato del workflow è centralizzato, le compensazioni sono esplicite nel codice del Mediator, e si può fare retry selettivo su singoli step. In alternativa, una Saga orchestrata con un servizio Booking dedicato che coordina gli altri.
2. **Consumer Lag** = differenza tra l'offset dell'ultimo messaggio nel topic e l'offset dell'ultimo messaggio processato dal consumer. In Kafka: `consumer_lag = latest_offset - committed_offset`. Se il lag è 0 → il consumer elabora in real-time. Se il lag è 100.000 → il consumer ha 100.000 messaggi arretrati → elaborazione in ritardo. È critico perché indica: (1) il consumer è troppo lento rispetto alla produzione → bisogna scalare le istanze; (2) il consumer è down → nessuna elaborazione; (3) un picco di traffico non previsto → auto-scaling necessario. Monitorare con: `kafka-consumer-groups.sh --describe`, Confluent Control Center, o metriche Prometheus (`kafka_consumer_group_lag`).
3. b) — Redis Pub/Sub è ideale: tutti e 10 i subscriber ricevono il messaggio contemporaneamente, latenza < 1ms, zero infrastruttura aggiuntiva (Redis è già usato come cache). Kafka con Consumer Group (a) assegnerebbe la partizione a una sola istanza — le altre 9 non riceverebbero l'invalidazione.
4. Assegnazione pattern: **Checkout (ordine)** → Event Mediator — flussi multi-step con compensazioni (reserve stock, charge payment, create shipment). **Catalogo (aggiorna prezzi)** → Event Broker (Kafka) — `PriceUpdatedEvent` consumato da: inventory service, search indexer, recommendation engine; ognuno scala indipendentemente. **Notifiche (email)** → Event Broker (RabbitMQ o Kafka) — `OrderConfirmedEvent` → NotificationConsumer in coda; retry automatico se fallisce; non critico per la latenza. **Analytics (metriche)** → Event Broker (Kafka) — alta frequenza, persistenza per replay e aggregazioni retroattive, consumer group dedicato. **Cache CDN (invalidation)** → Broadcast Redis Pub/Sub — tutte le edge nodes devono ricevere subito l'invalidazione; messaggi non critici (la CDN ricaricherà al prossimo request se perde un messaggio).

</details>
