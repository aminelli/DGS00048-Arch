# Event Sourcing — Vantaggi, Complessità e CQRS

← [Event Sourcing — Introduzione](01_introduzione.md) | [DDD e Microservizi →](../ddd-e-microservices/01_bounded-context-come-unita-di-decomposizione.md)

---

## Introduzione e motivazioni

Event Sourcing porta con sé vantaggi significativi ma anche complessità non trascurabile. La decisione di adottarlo richiede un'analisi costi/benefici. **CQRS** (Command Query Responsibility Segregation) è quasi sempre abbinato a Event Sourcing per separare le operazioni di scrittura dal read model.

---

## Vantaggi principali

| Vantaggio | Descrizione | Utile per |
|-----------|-------------|-----------|
| **Audit trail completo** | Ogni fatto è registrato immutabilmente | Compliance, banche, healthcare |
| **Temporal query** | "Qual era lo stato alle 14:00?" tramite replay | Debug, analytics |
| **Retroactive correction** | Aggiungere proiezioni retroattive su eventi passati | Nuovi requisiti su dati storici |
| **Event-driven integration** | Gli eventi sono nativamente disponibili per altri BC | Microservizi, integrazione |
| **Debugging** | Replay per riprodurre esattamente un comportamento | Bug complessi in produzione |

---

## CQRS — Command Query Responsibility Segregation

```mermaid
flowchart TB
    subgraph Write Side
        CMD[Command\nConfirmOrder]
        CH[Command Handler]
        AG[Order Aggregate\nEvent Sourced]
        ES[(Event Store)]
    end

    subgraph Read Side
        PJ[Event Projector]
        RM[(Read Model\nPostgreSQL / Redis)]
        QH[Query Handler]
        DTO[DTO / Response]
    end

    subgraph Client
        UI[Client]
    end

    UI -->|Command| CMD --> CH --> AG --> ES
    ES --> PJ --> RM
    UI -->|Query| QH --> RM --> DTO --> UI

    style Write Side fill:#fff3cd
    style Read Side fill:#d4edda
```

**Write Side:** Command → Aggregate → Event Store (append-only)  
**Read Side:** Event Projector legge gli eventi → costruisce Read Model ottimizzato per le query

---

## Esempi di codice

### CQRS con proiezioni (Java)

```java
// *** CQRS — Write Side: Command + Handler ***
public record ConfirmOrderCommand(OrderId orderId, UserId issuedBy) {}

@Component
public class ConfirmOrderCommandHandler {
    private final OrderRepository orderRepository;  // Event Sourced Repository

    @Transactional
    public void handle(ConfirmOrderCommand cmd) {
        // 1. Rehydrate: ricostruisce l'Aggregate dal replay degli eventi
        Order order = orderRepository.findById(cmd.orderId())
            .orElseThrow(() -> new OrderNotFoundException(cmd.orderId()));

        // 2. Esegui il comportamento di dominio — emette l'evento
        order.confirm();

        // 3. Salva i nuovi eventi nell'Event Store
        orderRepository.save(order);
    }
}

// *** CQRS — Read Side: Proiezione che costruisce il Read Model ***
// La proiezione ascolta gli eventi dall'Event Store e aggiorna il Read Model

@Component
public class OrderSummaryProjection {
    private final OrderSummaryRepository summaryRepo;  // PostgreSQL o Redis per le query

    // Riceve ogni evento dell'Event Store in ordine
    @EventHandler
    public void on(OrderCreatedEvent event) {
        // Crea la voce nel Read Model
        OrderSummaryReadModel summary = new OrderSummaryReadModel(
            event.orderId().value().toString(),
            event.customerId().value().toString(),
            "DRAFT",
            BigDecimal.ZERO,    // totale inizialmente zero
            event.occurredOn()
        );
        summaryRepo.save(summary);
    }

    @EventHandler
    public void on(OrderLineAddedEvent event) {
        // Aggiorna il totale nel Read Model
        OrderSummaryReadModel summary = summaryRepo.findById(event.orderId().value().toString())
            .orElseThrow();
        summary.addToTotal(event.unitPrice().getAmount().multiply(
            BigDecimal.valueOf(event.quantity().getValue())));
        summaryRepo.save(summary);
    }

    @EventHandler
    public void on(OrderConfirmedEvent event) {
        // Aggiorna lo stato nel Read Model
        OrderSummaryReadModel summary = summaryRepo.findById(event.orderId().value().toString())
            .orElseThrow();
        summary.setStatus("CONFIRMED");
        summary.setConfirmedAt(event.occurredOn());
        summaryRepo.save(summary);
    }
}

// *** Query Handler: legge dal Read Model — zero accesso all'Event Store ***
@Component
public class OrderQueryHandler {
    private final OrderSummaryRepository summaryRepo;

    // Query veloce sul Read Model denormalizzato
    public List<OrderSummaryDto> getCustomerOrders(CustomerId customerId) {
        return summaryRepo.findByCustomerId(customerId.value().toString())
            .stream()
            .map(OrderSummaryDto::from)
            .toList();
    }

    // La query non ricostruisce mai l'Aggregate — solo il Read Model
    public OrderDetailDto getOrderDetail(OrderId orderId) {
        return summaryRepo.findById(orderId.value().toString())
            .map(OrderDetailDto::from)
            .orElseThrow(() -> new OrderNotFoundException(orderId));
    }
}

// *** Snapshot: velocizza il replay per Aggregate con molti eventi ***
@Component
public class OrderSnapshotService {
    private final EventStore     eventStore;
    private final SnapshotStore  snapshotStore;
    private static final int     SNAPSHOT_THRESHOLD = 50;  // snapshot ogni 50 eventi

    // Chiamato dopo ogni save() — controlla se serve uno snapshot
    public void maybeSnapshot(Order order, String streamId) {
        if (order.getVersion() % SNAPSHOT_THRESHOLD == 0) {
            OrderSnapshot snapshot = OrderSnapshot.from(order);
            snapshotStore.save(streamId, snapshot, order.getVersion());
        }
    }

    // Rehydrate ottimizzato: snapshot + eventi successivi
    public Order rehydrateWithSnapshot(OrderId orderId) {
        String streamId = "Order-" + orderId.value();

        // 1. Cerca l'ultimo snapshot
        Optional<OrderSnapshot> snapshot = snapshotStore.findLatest(streamId);

        if (snapshot.isPresent()) {
            // 2. Carica solo gli eventi dopo lo snapshot
            int fromVersion = snapshot.get().version();
            List<DomainEvent> recentEvents = eventStore.loadStreamFrom(streamId, fromVersion);

            // 3. Ricostruisce da snapshot + eventi recenti
            return Order.rehydrateFromSnapshot(snapshot.get(), recentEvents);
        } else {
            // Fallback: replay completo
            return Order.rehydrate(eventStore.loadStream(streamId));
        }
    }
}
```

---

## Caso d'uso reale

**Contesto:** Axon Framework + EventStoreDB in un sistema fintech.  
In un sistema di trading, ogni ordine di acquisto/vendita usa Event Sourcing: ogni modifica di stato (PENDING → PARTIAL_FILL → FILLED) è un evento immutabile. CQRS separa il write side (matching engine, Event Store ad altissima velocità) dal read side (portfolio view, P&L aggregato, report giornaliero). Le proiezioni costruiscono read model ottimizzati per ogni tipo di query — zero JOIN complesse, zero lock su tabelle principali.

---

## Quando adottare Event Sourcing + CQRS

| Condizione | Adottare ES+CQRS? |
|------------|------------------|
| Audit trail obbligatorio (banche, healthcare, legal) | ✅ Sì |
| Business process complessi con molti stati | ✅ Sì |
| Requisiti di analytics su dati storici | ✅ Sì |
| Sistema semplice CRUD | ❌ No — sovra-ingegnerizzazione |
| Team piccolo senza esperienza ES | ❌ No — curva di apprendimento alta |
| Requisiti di forte consistenza immediata | ⚠️ Valutare — ES è AP nel teorema CAP |

---

## Best practice

1. **CQRS sempre con Event Sourcing** — senza Read Model separato, le query sullo stato corrente sono lente.
2. **Snapshot ogni N eventi** per Aggregate longevi.
3. **Versionamento evento** con upcaster — converti eventi vecchi nel nuovo schema.
4. **EventStoreDB o Kafka** come Event Store — non un database relazionale generico.
5. **Proiezioni idempotenti** — possono essere ricostruite dall'inizio in qualsiasi momento.

---

## Anti-pattern e errori comuni

1. **Usare ES per tutto:** CRUD semplice con Event Sourcing → complessità senza beneficio.
2. **Read Model assente:** query sull'Event Store → O(n) eventi per ogni lettura.
3. **Eventi con logica business:** `OrderConfirmedBecauseCustomerIsPremiumAndPromoIsActive` — gli eventi descrivono fatti, non motivazioni business complesse.

---

## Riferimenti

- Greg Young, "CQRS Documents" — cqrs.files.wordpress.com
- *Designing Data-Intensive Applications* — Martin Kleppmann, cap. 11
- EventStoreDB Documentation — eventstore.com
- Axon Framework — axoniq.io

---

## Riepilogo

- Event Sourcing + CQRS: Write Side su Event Store, Read Side su proiezioni ottimizzate
- Audit trail, temporal query, debug per replay sono vantaggi chiave
- Complessità alta: non adatto a CRUD semplici
- Snapshot per performance; upcaster per evoluzione schema
- Proiezioni idempotenti e ricostruibili

---

## Domande di verifica

1. Perché CQRS è quasi sempre abbinato a Event Sourcing?
2. Cos'è un upcaster e quando serve?
3. **(Scelta multipla)** Il Read Model in CQRS è:
   - a) L'Event Store letto direttamente
   - b) Una proiezione ottimizzata per le query ✓
   - c) Lo stesso Aggregate usato per la scrittura
   - d) Un DAO pattern
4. Un collega propone di usare Event Sourcing per un sistema di gestione delle prenotazioni di una sala riunioni (CRUD semplice: crea, modifica, cancella prenotazione). Argomenta pro e contro.

<details>
<summary>Risposte attese</summary>

1. Perché in Event Sourcing lo stato corrente non è direttamente disponibile — deve essere ricostruito tramite replay. Senza CQRS, ogni query richiederebbe il replay dell'intero stream di eventi per ogni richiesta di lettura → O(n) per ogni query, inaccettabile per sistemi con molti eventi. CQRS introduce il Read Model: una proiezione materializzata e ottimizzata per le query, costruita incrementalmente man mano che arrivano nuovi eventi. Il Read Model può essere un database relazionale, Redis, Elasticsearch — ottimizzato per il tipo di query specifiche. Write Side: Event Store (fast append); Read Side: proiezione (fast query).
2. Un upcaster è un componente che trasforma eventi di versione precedente nel nuovo schema quando si deserializzano. Serve quando il formato di un evento cambia nel tempo: es. v1 aveva `CustomerName name` (String), v2 ha `CustomerName firstName, lastName` separati. Senza upcaster, il replay degli eventi v1 fallirebbe perché il codice v2 non sa deserializzare il vecchio schema. Con upcaster: il EventStore applica automaticamente la trasformazione durante il caricamento — `v1.name → v2.firstName + v2.lastName`. Alternativa: mantenere le vecchie classi evento ed evolvere solo aggiungendo campi opzionali.
3. b)
4. **Contro (pesano di più per questo scenario):** (1) Complessità molto alta per un sistema CRUD semplice — Event Store, proiezioni, CQRS, snapshot, upcaster... per prenotare una sala; (2) il team deve imparare ES+CQRS prima di produrre valore; (3) i requisiti non giustificano ES: nessun audit trail obbligatorio (non è un sistema finanziario), nessun temporal query, nessun processo business complesso; (4) debuggare un sistema ES+CQRS richiede skill specifiche. **Pro (scarsi):** (1) storia delle prenotazioni — ma una tabella `booking_history` CRUD la fornisce con molto meno overhead; (2) se in futuro serve audit, si può aggiungere. **Conclusione:** per un sistema di prenotazione sala riunioni, CRUD con una tabella `bookings` + soft delete + tabella `booking_history` è la scelta corretta. Overengineering certo, beneficio discutibile. Regola: ES ha senso quando la storia è un requisito di business di primo livello, non un nice-to-have.

</details>
