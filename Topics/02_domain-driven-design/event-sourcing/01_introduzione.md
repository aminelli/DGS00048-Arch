# Event Sourcing — Introduzione

← [Integrazione tra Bounded Context](../domain-events/03_integrazione-bounded-context.md) | [Vantaggi e Complessità →](02_vantaggi-e-complessita.md)

---

## Introduzione e motivazioni

**Event Sourcing** è un pattern architetturale in cui lo stato di un Aggregate non viene salvato come snapshot corrente, ma come **sequenza immutabile di Domain Event**. Per conoscere lo stato attuale, si riproducono (*replay*) tutti gli eventi dalla sequenza.

**Problema risolto:** Il modello tradizionale "salva lo stato corrente" distrugge la storia: sappiamo *che* l'ordine è SHIPPED, ma non sappiamo *come* ci siamo arrivati, *quando*, e *perché*. Event Sourcing conserva ogni fatto, rendendo la storia interrogabile e il sistema riproducibile.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Event Store** | Database di soli eventi — append-only, mai update o delete |
| **Replay** | Ricostruzione dello stato rieseguendo gli eventi in ordine |
| **Snapshot** | Salvataggio periodico dello stato per velocizzare il replay |
| **Stream** | Sequenza degli eventi per un Aggregate specifico |
| **Proiezione** | Vista materializzata costruita dagli eventi per le query |

---

## Come funziona

```mermaid
flowchart LR
    subgraph Scrittura
        CMD[Command\nConfirmOrder]
        AS[Application Service]
        AG[Order Aggregate\nin memoria]
        ES[(Event Store\nappend-only)]
    end

    subgraph Lettura
        PJ[Proiezioni\nMaterialized Views]
        QM[Query Model\nread-optimized]
        RP[Replay\nper ricostruire]
    end

    CMD --> AS
    AS --> RP
    RP --> ES
    ES --> AG
    AS --> AG
    AG --> ES
    ES --> PJ --> QM

    style ES fill:#fff3cd
    style PJ fill:#d4edda
```

---

## Esempi di codice

### Order Aggregate con Event Sourcing (Java)

```java
// *** Event Sourcing: l'Aggregate ricostruisce lo stato dagli eventi ***
public class Order {
    private OrderId      id;
    private CustomerId   customerId;
    private OrderStatus  status;
    private List<OrderLine> lines;
    private int          version;  // numero progressivo degli eventi — per optimistic locking

    // Stato iniziale vuoto — sarà popolato dal replay
    private Order() {
        this.lines   = new ArrayList<>();
        this.status  = null;
        this.version = 0;
    }

    // *** Crea un nuovo Order — emette l'evento, NON modifica lo stato direttamente ***
    public static Order create(CustomerId customerId, ShippingAddress address) {
        Order order = new Order();
        // Applica l'evento: registra + aggiorna stato
        order.applyAndRecord(new OrderCreatedEvent(
            EventId.generate(), Instant.now(),
            OrderId.generate(), customerId, address
        ));
        return order;
    }

    // *** Confirm: emette evento, stato aggiornato dal apply() ***
    public void confirm() {
        if (status != OrderStatus.DRAFT)
            throw new InvalidOrderStateException("Solo DRAFT → CONFIRMED");
        if (lines.isEmpty())
            throw new EmptyOrderException("Almeno una riga obbligatoria");

        // NON: this.status = CONFIRMED  ← Event Sourcing non fa così
        // SÌ: emetti l'evento, il apply() aggiornerà lo stato
        applyAndRecord(new OrderConfirmedEvent(
            EventId.generate(), Instant.now(), this.id, this.customerId, calculateTotal()
        ));
    }

    public void addLine(ProductId productId, Quantity quantity, Money unitPrice) {
        if (status != OrderStatus.DRAFT) throw new InvalidOrderStateException("...");
        applyAndRecord(new OrderLineAddedEvent(
            EventId.generate(), Instant.now(), this.id, productId, quantity, unitPrice
        ));
    }

    // *** applyAndRecord: registra l'evento e applica lo stato ***
    private void applyAndRecord(DomainEvent event) {
        apply(event);              // 1. aggiorna lo stato in memoria
        this.version++;            // 2. incrementa la versione
        recordedEvents.add(event); // 3. registra per il salvataggio
    }

    // *** apply(): ogni evento aggiorna lo stato — chiamato anche durante il replay ***
    private void apply(DomainEvent event) {
        switch (event) {
            case OrderCreatedEvent e -> {
                this.id         = e.orderId();
                this.customerId = e.customerId();
                this.status     = OrderStatus.DRAFT;
            }
            case OrderConfirmedEvent e -> {
                this.status = OrderStatus.CONFIRMED;
            }
            case OrderLineAddedEvent e -> {
                this.lines.add(new OrderLine(e.productId(), e.quantity(), e.unitPrice()));
            }
            case OrderShippedEvent e -> {
                this.status = OrderStatus.SHIPPED;
            }
            // ... altri eventi
            default -> throw new UnknownEventException(event.getClass().getSimpleName());
        }
    }

    // *** Ricostruzione dal replay (Event Store → Aggregate) ***
    public static Order rehydrate(List<DomainEvent> eventStream) {
        Order order = new Order();
        eventStream.forEach(event -> {
            order.apply(event);
            order.version++;
        });
        return order;
    }

    // Restituisce gli eventi da salvare nell'Event Store
    public List<DomainEvent> pullRecordedEvents() {
        List<DomainEvent> events = List.copyOf(recordedEvents);
        recordedEvents.clear();
        return events;
    }

    private final List<DomainEvent> recordedEvents = new ArrayList<>();
    public int getVersion() { return version; }
    public OrderId getId()  { return id; }
}

// *** Event Store: salva e recupera eventi per stream ***
public interface EventStore {
    // Salva gli eventi per uno stream (es. "Order-uuid-123")
    void append(String streamId, List<DomainEvent> events, int expectedVersion);

    // Legge tutti gli eventi di uno stream
    List<DomainEvent> loadStream(String streamId);

    // Legge eventi da una posizione specifica (per replay parziale dopo snapshot)
    List<DomainEvent> loadStreamFrom(String streamId, int fromVersion);
}

// *** Repository con Event Sourcing ***
@Repository
public class EventSourcedOrderRepository implements OrderRepository {
    private final EventStore eventStore;

    @Override
    public Optional<Order> findById(OrderId orderId) {
        String streamId = "Order-" + orderId.value();
        List<DomainEvent> events = eventStore.loadStream(streamId);
        if (events.isEmpty()) return Optional.empty();
        return Optional.of(Order.rehydrate(events));  // ricostruisce lo stato dagli eventi
    }

    @Override
    public void save(Order order) {
        String streamId = "Order-" + order.getId().value();
        List<DomainEvent> newEvents = order.pullRecordedEvents();
        // Optimistic locking: expectedVersion evita write conflicts concorrenti
        eventStore.append(streamId, newEvents, order.getVersion() - newEvents.size());
    }
}
```

---

## Caso d'uso reale

**Contesto:** Sistema bancario — movimenti di conto corrente.  
Il saldo di un conto bancario è la somma di tutti i movimenti (eventi). Le banche non cancellano i movimenti: il saldo corrente si ottiene sommando tutti i `DepositEvent` e `WithdrawalEvent` dalla data di apertura del conto. Event Sourcing è il modello naturale: ogni transazione è immutabile, si può ricostruire il saldo a qualsiasi data storica, e c'è un audit trail completo per compliance.

---

## Event Sourcing vs CRUD tradizionale

| Aspetto | CRUD Tradizionale | Event Sourcing |
|---------|-------------------|----------------|
| **Cosa si salva** | Stato corrente | Sequenza di eventi |
| **Storia** | Persa (solo snapshot) | Completa e interrogabile |
| **Audit trail** | Extra (log separato) | Intrinseco |
| **Temporal query** | Difficile | Replay fino alla data X |
| **Debug** | Stato corrente | Replay degli eventi |
| **Complessità** | Bassa | Alta |
| **Scalabilità letture** | Standard | Proiezioni multiple |

---

## Best practice

1. **Snapshot periodici** — per Aggregate con molti eventi, snapshotare ogni N eventi e fare replay solo dal snapshot.
2. **Event Store append-only** — mai update o delete di eventi — è la garanzia di immutabilità.
3. **Proiezioni per le query** — il replay non è usato per le query frequenti; si costruiscono read model aggiornati.
4. **Versionamento degli eventi** — `eventVersion` per gestire la migrazione degli eventi.
5. **Non applicare ovunque** — Event Sourcing aggiunge complessità significativa, usarlo dove la storia è un requisito.

---

## Anti-pattern e errori comuni

1. **Event Store come database di stato:** aggiornare o cancellare eventi — viola l'immutabilità e la garanzia di audit.
2. **Replay per le query:** ricaricare l'Aggregate dal replay per ogni query di lettura — costosissimo.
3. **Applicare senza CQRS:** senza separare le proiezioni per le letture, le query sullo stato corrente diventano lente.

---

## Riferimenti

- *Implementing Domain-Driven Design* — Vaughn Vernon, cap. 8
- Greg Young, "CQRS and Event Sourcing" — talk originale
- EventStoreDB — database nativo per Event Sourcing

---

## Riepilogo

- Event Sourcing: lo stato è la sequenza degli eventi, non uno snapshot
- Audit trail completo e temporal query sono intrinseci
- Replay ricostruisce lo stato; snapshot velocizza il replay
- Proiezioni per il read model — non replay per le query
- Alta complessità: usare solo dove la storia è un requisito di business

---

## Domande di verifica

1. Come si ottiene il saldo corrente di un conto in Event Sourcing?
2. Cos'è uno snapshot in Event Sourcing e perché serve?
3. **(Scelta multipla)** In Event Sourcing, aggiornare un evento già salvato nell'Event Store è:
   - a) Normale — come un UPDATE SQL
   - b) Anti-pattern — viola l'immutabilità ✓
   - c) Necessario per la migrazione
   - d) Supportato da EventStoreDB
4. Confronta l'implementazione di `Order` CRUD vs Event Sourcing: quali sono i vantaggi di ES per un sistema di e-commerce che deve mostrare la timeline completa degli stati di un ordine?

<details>
<summary>Risposte attese</summary>

1. Il saldo corrente si ottiene eseguendo il replay di tutti gli eventi del conto dall'inizio: si parte da saldo=0 e si applica ogni evento in ordine: `DepositEvent(100)` → saldo=100; `WithdrawalEvent(30)` → saldo=70; `DepositEvent(50)` → saldo=120. Questo è esattamente come funzionano i sistemi bancari reali. Per performance, si usa uno snapshot (es. ogni 30 giorni): si parte dall'ultimo snapshot (es. saldo=5000 al 01/01) e si riapplicano solo gli eventi successivi.
2. Uno snapshot è una copia dello stato dell'Aggregate a un certo punto della sequenza degli eventi. Serve per performance: se un BankAccount ha 10 anni di movimenti (es. 100.000 eventi), fare il replay di tutti gli eventi ad ogni operazione è proibitivo. Con snapshot: ogni N eventi (es. ogni 1000 eventi) si salva lo stato corrente come snapshot. Al successivo caricamento, si parte dallo snapshot più recente e si riapplicano solo gli eventi successivi → il replay è O(N) invece di O(eventi totali). Lo snapshot non sostituisce gli eventi — sono sempre presenti e l'audit trail è intatto.
3. b)
4. CRUD: salva solo lo stato corrente (`status=SHIPPED`). Per la timeline, occorre un log separato (tabella `order_history`) da mantenere manualmente — rischio di inconsistenza se il code path aggiorna lo stato senza aggiornare il log. Event Sourcing: ogni transizione di stato è un evento immutabile. La timeline è intrinseca: `OrderCreated(t1)` → `OrderConfirmed(t2)` → `OrderShipped(t3)` → `DeliveryAttemptFailed(t4)` → `OrderDelivered(t5)`. Vantaggi per e-commerce: (1) timeline completa gratis — nessun log separato; (2) si può ricostruire lo stato dell'ordine in qualsiasi momento passato; (3) analytics: quanti ordini rimangono in CONFIRMED per più di 24h?; (4) debug: replay dell'ordine specifico per capire un comportamento anomalo; (5) proiezioni multiple: read model per customer (timeline ordine), read model per operations (ordini pending), read model per analytics (conversion funnel).

</details>
