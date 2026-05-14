# CQRS — Command Query Responsibility Segregation

← [Shared Database](./03_shared-database.md) | [Saga →](./05_saga.md)

---

## Introduzione e motivazioni

**CQRS** (Greg Young, 2010) è il pattern che **separa il modello di scrittura (Command) dal modello di lettura (Query)**. Il write model è ottimizzato per mantenere le invariant del dominio; il read model è ottimizzato per le query specifiche dei client. In un'architettura a microservizi, CQRS si combina spesso con Event Sourcing: i comandi generano eventi, gli eventi costruiscono le proiezioni per le query.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Command** | Intenzione di modificare lo stato del sistema (CreateOrder, ConfirmOrder) |
| **Query** | Richiesta di lettura che non modifica lo stato |
| **Command Handler** | Gestisce un comando, esegue la logica di dominio, pubblica eventi |
| **Projection** | Read model costruito consumando eventi del write model |
| **Event Store** | Storage degli eventi (write side) |
| **Read Model** | View denormalizzata ottimizzata per le query |

---

## Come funziona

```mermaid
flowchart LR
    subgraph Write Side
        CMD[CreateOrderCommand]
        CH[Command Handler]
        AGG[Order Aggregate]
        ES[(Event Store\nPostgreSQL)]
        MB[Message Bus\nKafka]
    end

    subgraph Read Side
        EH[Event Handler\nProjection Builder]
        RM[(Read Model\nElasticsearch /\nMongoDB)]
        QH[Query Handler]
    end

    CLIENT[Client] -->|POST /orders| CMD
    CMD --> CH
    CH --> AGG
    AGG -->|OrderCreatedEvent| ES
    ES -->|publish| MB
    MB --> EH
    EH --> RM
    CLIENT -->|GET /orders?...| QH
    QH --> RM
```

---

## Esempi di codice

```java
// *** WRITE SIDE — Command Handler ***

// COMANDO: intenzione di creare un ordine
public record CreateOrderCommand(
    String   customerId,
    List<OrderItemDto> items
) {}

// COMMAND HANDLER: esegue la logica di dominio e pubblica l'evento
@Service
@Transactional
public class CreateOrderCommandHandler {

    @Autowired private OrderRepository   repository;
    @Autowired private EventPublisher    eventPublisher;

    public String handle(CreateOrderCommand cmd) {
        // Crea l'aggregato Order con le regole di dominio
        Order order = Order.create(cmd.customerId(), cmd.items());

        // Salva l'aggregato nell'Event Store
        repository.save(order);

        // Pubblica l'evento per aggiornare i Read Model
        eventPublisher.publish(new OrderCreatedEvent(
            order.getId(),
            order.getCustomerId(),
            order.getItems(),
            order.getTotalAmount(),
            Instant.now()
        ));

        return order.getId();
    }
}

// *** READ SIDE — Projection Builder ***

// PROIEZIONE: costruisce il Read Model consumando gli eventi
@Component
@KafkaListener(topics = "order-events")
public class OrderSummaryProjection {

    @Autowired private OrderSummaryRepository readModelRepository;

    // Quando viene creato un ordine, costruisce la vista per le query
    @KafkaHandler
    public void on(OrderCreatedEvent event) {
        // Crea una vista denormalizzata ottimizzata per le query del client
        OrderSummaryView view = OrderSummaryView.builder()
            .orderId(event.getOrderId())
            .customerId(event.getCustomerId())
            .status("PENDING")
            .totalAmount(event.getTotalAmount())
            .itemCount(event.getItems().size())
            .createdAt(event.getOccurredAt())
            .build();

        readModelRepository.save(view);
    }

    // Aggiorna la vista quando lo stato dell'ordine cambia
    @KafkaHandler
    public void on(OrderConfirmedEvent event) {
        readModelRepository.findById(event.getOrderId())
            .ifPresent(view -> {
                view.setStatus("CONFIRMED");
                view.setConfirmedAt(event.getOccurredAt());
                readModelRepository.save(view);
            });
    }
}

// *** READ SIDE — Query Handler ***

// QUERY HANDLER: serve le richieste di lettura dal Read Model
@RestController
@RequestMapping("/orders")
public class OrderQueryHandler {

    @Autowired private OrderSummaryRepository summaryRepository;
    @Autowired private OrderDetailRepository  detailRepository;

    // Query semplice — lista ordini paginata
    @GetMapping
    public Page<OrderSummaryView> listOrders(
            @RequestParam(required = false) String customerId,
            @RequestParam(required = false) String status,
            Pageable pageable) {
        // Il Read Model è pre-calcolato — query semplice e veloce
        if (customerId != null) {
            return summaryRepository.findByCustomerIdAndStatus(
                customerId, status, pageable);
        }
        return summaryRepository.findByStatus(status, pageable);
    }

    // Query di dettaglio — già denormalizzata nel Read Model
    @GetMapping("/{orderId}")
    public ResponseEntity<OrderDetailView> getOrderDetail(
            @PathVariable String orderId) {
        return detailRepository.findById(orderId)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }
}
```

---

## Caso d'uso reale

**Contesto:** Axon Framework + AxonIQ — CQRS e Event Sourcing con Java.  
AxonIQ ha costruito il framework Axon specificamente per implementare CQRS e Event Sourcing in Java. Aziende come ING Bank (Olanda) usano Axon per il loro core banking: il write side gestisce i comandi di dominio (`DebitAccount`, `CreditAccount`, `TransferFunds`) con tutte le regole ACID del dominio finanziario; il read side ha proiezioni separate per: (1) il balance corrente del conto (Read Model in memoria per risposta < 1ms); (2) lo storico delle transazioni (MongoDB per query di ricerca); (3) i report regolatori (PostgreSQL per report batch). Lo stesso evento `FundsTransferredEvent` costruisce tre read model diversi, ognuno ottimizzato per il suo use case.

---

## Confronto CQRS vs CRUD

| Aspetto | CQRS | CRUD |
|---------|------|------|
| **Complessità** | Alta | Bassa |
| **Performance query** | Alta (read model ottimizzato) | Media (query su write model) |
| **Consistenza** | Eventuale (read vs write) | Forte (stesso DB) |
| **Scalabilità** | Read e write scalano indipendentemente | Limitata |
| **Ideal for** | Sistemi ad alto traffico, domini complessi | CRUD semplice |

---

## Best practice

1. **Non applicare ovunque** — CQRS aggiunge complessità; usarlo solo dove le query sono significativamente diverse dal write model o dove si ha necessità di scaling asimmetrico.
2. **Idempotenza nei projection handler** — gli eventi possono essere ricevuti più volte; il projection handler deve essere idempotente.
3. **Eventuali consistency window** — comunicare ai client che il Read Model può essere in ritardo rispetto al Write side (tipicamente < 1 secondo).
4. **Replay degli eventi** — ogni proiezione deve essere ricostruibile dal replay degli eventi storici (utile per nuove proiezioni o fix di bug).
5. **Versioning degli eventi** — gli eventi devono essere versionati per supportare l'evoluzione dello schema.

---

## Anti-pattern e errori comuni

1. **CQRS ovunque:** applicare CQRS anche a CRUD semplici (User settings, Catalog) → overhead di complessità non giustificato.
2. **Read model troppo generico:** costruire un unico Read Model che cerca di servire tutti i client → stesso problema del single generic API; usare proiezioni specifiche per ogni query pattern.
3. **Proiezioni con logica di business:** inserire calcoli di dominio nel projection handler invece che nel Command Handler → business logic duplicata e inconsistente.

---

## Riferimenti

- Greg Young, "CQRS Documents" — cqrs.files.wordpress.com (2010)
- *Implementing Domain-Driven Design* — Vaughn Vernon, Addison-Wesley 2013
- Axon Framework — axoniq.io/axon-framework
- Martin Fowler, "CQRS" — martinfowler.com

---

## Riepilogo

- CQRS: separazione Command (write) da Query (read) con modelli diversi
- Il write model mantiene le invariant del dominio; il read model è ottimizzato per le query
- La consistenza tra write e read è eventuale (tipicamente < 1 secondo)
- Si combina naturalmente con Event Sourcing — gli eventi costruiscono le proiezioni
- Non usarlo per CRUD semplici — la complessità deve essere giustificata

---

## Domande di verifica

1. Perché la consistenza del Read Model in CQRS è eventuale e non forte?
2. Cosa si intende per "replay degli eventi" e perché è importante per i Read Model?
3. **(Scelta multipla)** In CQRS, chi è responsabile di aggiornare il Read Model?
   - a) Il Command Handler, dopo aver eseguito il comando
   - b) Il Projection Builder, consumando gli eventi del write side ✓
   - c) Il Query Handler, prima di rispondere alle query
   - d) Il client, tramite una chiamata separata
4. Progetta il CQRS per un sistema di e-commerce con questi requisiti: (a) Creazione e conferma ordini; (b) Lista ordini del cliente ordinata per data; (c) Dashboard admin con ordini in stato PENDING con valore > €100; (d) Notifica real-time al cliente quando l'ordine è spedito. Descrivi command, eventi, e proiezioni.

<details>
<summary>Risposte attese</summary>

1. La consistenza è eventuale in CQRS perché write side e read side sono **disaccoppiati**: (1) il Command Handler scrive nel write store (Event Store) e pubblica l'evento su un message bus (Kafka); (2) l'evento passa attraverso il message bus, che ha una latenza propria (tipicamente < 100ms); (3) il Projection Builder consuma l'evento e aggiorna il Read Model (operazione di scrittura); (4) solo a questo punto il Read Model riflette il nuovo stato. Il totale di questi step è tipicamente 50-500ms. Durante questo intervallo, se un client fa una query dopo aver appena eseguito un comando, potrebbe ricevere il vecchio stato. Soluzioni: (1) comunicare questa finestra di inconsistenza nel design della UI (spinner/loading state); (2) per operazioni critiche, usare la tecnica "read your own writes" — dopo un comando, leggere temporaneamente dal write store invece che dal read store; (3) includere il numero di versione dell'evento nella risposta al comando e nel Read Model, così il client può verificare che il Read Model sia aggiornato.
2. Il **replay degli eventi** è il processo di rielaborare tutti gli eventi storici nell'Event Store per ricostruire un Read Model da zero. È importante perché: (1) **Nuove proiezioni** — se si decide di aggiungere un nuovo Read Model (es. un nuovo dashboard analytics), si può costruirlo reprocessando tutti gli eventi storici senza perdere dati; (2) **Fix di bug** — se il Projection Builder aveva un bug che ha corrotto il Read Model, si può cancellare il Read Model corrotto e ricostruirlo correttamente rielaborando gli eventi; (3) **Schema migration** — se il Read Model cambia struttura, si può ricostruirlo; (4) **Test** — si può riprodurre lo stato del sistema a qualsiasi punto nel tempo reprocessando gli eventi fino a quella data.
3. b)
4. Design CQRS per e-commerce: **COMMAND SIDE:** Comandi: `CreateOrderCommand`, `ConfirmOrderCommand`, `ShipOrderCommand`. Command Handlers: (1) `CreateOrderCommandHandler` → valida, crea Order Aggregate, pubblica `OrderCreatedEvent`; (2) `ConfirmOrderCommandHandler` → valida PENDING status, pubblica `OrderConfirmedEvent`; (3) `ShipOrderCommandHandler` → valida CONFIRMED status, pubblica `OrderShippedEvent`. **EVENTI:** `OrderCreatedEvent {orderId, customerId, items, totalAmount, createdAt}`, `OrderConfirmedEvent {orderId, confirmedAt}`, `OrderShippedEvent {orderId, trackingNumber, shippedAt}`. **READ MODEL / PROIEZIONI:** (a) `CustomerOrdersProjection` → costruisce `customer_orders_view (orderId, customerId, status, totalAmount, createdAt, confirmedAt)` — per la lista ordini del cliente ordinata per data; (b) `PendingHighValueOrdersProjection` → costruisce `pending_high_value_orders_view (orderId, customerId, totalAmount, createdAt)` — filtrata su status=PENDING e totalAmount > 100; aggiornata su `OrderCreatedEvent` e `OrderConfirmedEvent`; (c) **Notifica real-time:** `NotificationEventHandler` (non una proiezione ma un consumer) che su `OrderShippedEvent` chiama il `notification-service` via evento o API per inviare l'email/push notification al cliente.

</details>
