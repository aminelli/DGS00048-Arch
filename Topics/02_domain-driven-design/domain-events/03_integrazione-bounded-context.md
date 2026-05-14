# Integrazione tra Bounded Context con Domain Events

← [Ciclo di Vita degli Eventi](02_ciclo-di-vita.md) | [Event Sourcing — Introduzione →](../event-sourcing/01_introduzione.md)

---

## Introduzione e motivazioni

I Domain Event sono il meccanismo preferito per la comunicazione **asincrona** tra Bounded Context. Ogni BC pubblica eventi quando qualcosa di rilevante accade; gli altri BC reagiscono senza conoscere il mittente. Questo crea il massimo disaccoppiamento: ogni BC è autonomo ed evolve indipendentemente.

**Problema risolto:** Come comunicare tra BC che hanno modelli diversi, team diversi, e possibilmente tecnologie diverse? Una chiamata REST sincrona accoppia i due BC — se il BC ricevente è down, l'operazione fallisce. Con i Domain Event, il mittente pubblica e dimentica; il ricevente riprende quando torna online.

---

## Architettura di integrazione

```mermaid
flowchart TB
    subgraph Orders BC
        OA[Order Aggregate]
        OS[OrderApplicationService]
        OOB[Outbox Table]
    end

    subgraph Inventory BC
        IH[StockReservationHandler]
        IA[Stock Aggregate]
        IR[InventoryRepository]
    end

    subgraph Notification BC
        NH[NotificationHandler]
        NS[NotificationService]
    end

    subgraph Finance BC
        FH[InvoiceHandler]
        FA[Invoice Aggregate]
        FR[InvoiceRepository]
    end

    KAFKA[(Kafka\nOrder.OrderConfirmedEvent)]

    OA --> OS --> OOB --> KAFKA
    KAFKA --> IH --> IA
    KAFKA --> NH --> NS
    KAFKA --> FH --> FA

    style Orders BC fill:#fff3cd
    style Inventory BC fill:#cce5ff
    style Notification BC fill:#d4edda
    style Finance BC fill:#f8d7da
```

---

## Esempi di codice

### Integrazione Orders BC → Inventory BC con ACL (Java)

```java
// *** Orders BC: pubblica OrderConfirmedEvent ***
// (già visto nei file precedenti — riassunto)
public record OrderConfirmedEvent(
    EventId    eventId,
    Instant    occurredOn,
    OrderId    orderId,
    CustomerId customerId,
    List<OrderLineDto> lines,   // include productId + quantity per ogni riga
    Money      orderTotal
) implements DomainEvent { ... }

// *** Inventory BC: riceve l'evento tramite ACL (Anti-Corruption Layer) ***
// L'ACL traduce il modello Events BC → modello Inventory BC

// Evento esterno (schema del BC mittente) — viene deserializzato dal Kafka consumer
public record OrderConfirmedExternalEvent(
    String eventId,
    String orderId,
    List<LineItem> lines  // schema del BC Orders — potrebbe cambiare
) {
    public record LineItem(String productId, int quantity) {}
}

// *** ACL: traduce l'evento esterno nel linguaggio del Inventory BC ***
@Component
public class OrderConfirmedEventACL {

    // Converte l'evento esterno in un comando interno al BC Inventory
    public ReserveStockCommand translate(OrderConfirmedExternalEvent external) {
        List<StockReservationLine> reservationLines = external.lines().stream()
            .map(line -> new StockReservationLine(
                new InventoryProductId(line.productId()),  // ID esterno → ID interno
                new ReservationQuantity(line.quantity())
            ))
            .toList();

        return new ReserveStockCommand(
            new ReservationId(external.orderId()),  // orderId come ReservationId nel Inventory BC
            reservationLines
        );
    }
}

// *** Handler nel Inventory BC: usa l'ACL ***
@Component
public class OrderConfirmedHandler {
    private final OrderConfirmedEventACL acl;
    private final StockApplicationService stockService;
    private final ProcessedEventRepository processedEventRepo;

    @KafkaListener(topics = "Order.OrderConfirmedEvent", groupId = "inventory-bc")
    public void handle(ConsumerRecord<String, String> record) {
        // 1. Deserializza l'evento esterno
        OrderConfirmedExternalEvent externalEvent = deserialize(record.value());

        // 2. Deduplicazione
        if (processedEventRepo.exists(externalEvent.eventId())) {
            return;
        }

        // 3. ACL: traduce il modello esterno nel modello interno Inventory BC
        ReserveStockCommand command = acl.translate(externalEvent);

        // 4. Usa il modello interno — zero conoscenza del BC Orders
        stockService.reserveStock(command);

        // 5. Registra come processato
        processedEventRepo.save(externalEvent.eventId());
    }
}

// *** Saga: gestione di flussi multi-step tra BC ***
// Esempio: checkout che coordina Orders → Inventory → Payment

@Component
public class CheckoutSaga {
    // Lo stato della Saga è persistito nel DB
    private final SagaStateRepository sagaRepo;
    private final OrderApplicationService    orderService;
    private final PaymentApplicationService  paymentService;

    // Step 1: Ordine confermato → prenota stock
    @SagaOrchestrator(event = OrderConfirmedEvent.class)
    public void onOrderConfirmed(OrderConfirmedEvent event) {
        SagaState saga = sagaRepo.findByOrderId(event.orderId());
        saga.transitionTo(SagaStatus.STOCK_RESERVATION_PENDING);
        sagaRepo.save(saga);
        // Il messaggio di riserva stock viene inviato al Inventory BC
    }

    // Step 2: Stock riservato → avvia pagamento
    @SagaOrchestrator(event = StockReservedEvent.class)
    public void onStockReserved(StockReservedEvent event) {
        SagaState saga = sagaRepo.findByOrderId(event.orderId());
        saga.transitionTo(SagaStatus.PAYMENT_PENDING);
        sagaRepo.save(saga);
        paymentService.initiatePayment(saga.getOrderId(), saga.getTotal());
    }

    // Step 3: Pagamento fallito → compensazione (rollback della riserva stock)
    @SagaOrchestrator(event = PaymentFailedEvent.class)
    public void onPaymentFailed(PaymentFailedEvent event) {
        SagaState saga = sagaRepo.findByOrderId(event.orderId());
        // Transazione compensatoria: rilascia la riserva stock
        saga.transitionTo(SagaStatus.COMPENSATING);
        sagaRepo.save(saga);
        // Pubblica ReleaseStockReservationCommand → Inventory BC
    }
}
```

---

## Caso d'uso reale

**Contesto:** Uber — gestione delle corse.  
Quando una corsa viene completata (`RideCompletedEvent` nel BC Ride), diversi BC reagiscono: il BC Payment addebita la carta del passeggero, il BC Driver aggiorna la disponibilità e i guadagni del guidatore, il BC Incentives verifica se il guidatore ha raggiunto un obiettivo. Ogni BC ha il suo modello: per Payment è un `PaymentCharge`, per Driver è un `EarningsRecord`. L'ACL in ogni BC traduce l'evento in termini del suo modello.

---

## Pattern di integrazione tra BC

| Pattern | Descrizione | Quando usarlo |
|---------|-------------|--------------|
| **Event-based** | BC pubblica eventi; altri BC reagiscono | Massimo disaccoppiamento |
| **Open Host Service** | BC espone API REST + Schema documentato | Quando serve risposta sincrona |
| **Shared Kernel** | Due BC condividono subset del modello | BC molto correlati, stesso team |
| **ACL** | Traduzione del modello all'ingresso | Sempre, per eventi provenienti da BC esterni |
| **Saga** | Coordinazione di flussi multi-step | Business process che attraversa più BC |

---

## Best practice

1. **ACL sempre agli ingressi** — tradurre l'evento esterno nel modello interno prima di processarlo.
2. **Handler indipendenti** — ogni BC ha il suo handler con la sua logica, non condivide handler con altri BC.
3. **Saga per processi multi-step** — non chiamate sincrone a cascata tra BC.
4. **Schema Registry** — versioning dello schema degli eventi per evoluzione controllata.
5. **Dead Letter Queue** — eventi non processabili vengono messi in coda separata per analisi.

---

## Anti-pattern e errori comuni

1. **Modello condiviso tra BC:** BC A usa le stesse classi Java del BC B per i suoi eventi — accoppiamento diretto, impossibile evolvere separatamente.
2. **Callback sincrono:** BC A pubblica evento e attende risposta → annulla il disaccoppiamento.
3. **Saga senza compensazione:** flusso multi-step senza gestione dei fallimenti → dati inconsistenti.

---

## Riferimenti

- *Implementing Domain-Driven Design* — Vaughn Vernon, cap. 8 (Integrating Bounded Contexts)
- *Microservices Patterns* — Chris Richardson (Saga, Outbox)
- *Enterprise Integration Patterns* — Hohpe & Woolf

---

## Riepilogo

- Domain Event = meccanismo preferito per integrazione asincrona tra BC
- ACL all'ingresso: traduce il modello esterno nel modello interno
- Saga per processi multi-step con compensazione
- Schema versionato per evoluzione controllata
- Dead Letter Queue per eventi non processabili

---

## Domande di verifica

1. Perché si usa un ACL quando si riceve un evento da un altro BC?
2. Cos'è una Saga e quando è necessaria?
3. **(Scelta multipla)** Due BC che condividono le stesse classi Java per i Domain Event applicano:
   - a) Published Language
   - b) Shared Kernel — con rischio di accoppiamento ✓
   - c) Open Host Service
   - d) Separate Ways
4. Progetta l'integrazione tra Orders BC e Notification BC: l'utente riceve un'email quando l'ordine è confermato e un SMS quando viene spedito. Quali eventi, quali handler, come garantisci at-least-once senza duplicati?

<details>
<summary>Risposte attese</summary>

1. Perché ogni BC ha il suo modello e il suo Ubiquitous Language. L'evento che arriva dall'esterno usa i termini e le strutture dati del BC mittente. Se il ricevente usasse direttamente quel modello, dipenderebbe dal BC mittente — ogni cambio del modello del mittente romperebbe il ricevente. L'ACL traduce: (1) i nomi dei campi (es. `custRef` → `CustomerId`); (2) i tipi (es. `String productId` → `InventoryProductId`); (3) la struttura (es. lista flat → struttura gerarchica); (4) i valori (es. codici numerici → enum del dominio). Così il BC ricevente conosce solo il proprio modello.
2. Una Saga è un pattern per gestire transazioni distribuite tra più BC che non possono usare una transazione ACID classica. Una Saga è una sequenza di transazioni locali, ciascuna in un BC diverso. Se una transazione intermedia fallisce, si eseguono transazioni compensatorie per annullare quelle già completate. Es. checkout: Order.confirm() → Stock.reserve() → Payment.charge(). Se Payment.charge() fallisce, si deve compensare: Stock.release() + Order.cancel(). È necessaria quando un business process attraversa più BC e richiede consistenza eventuale con rollback semantico.
3. b) — è Shared Kernel se condividono un sottoinsieme del modello coordinato; ma condividere classi di eventi direttamente senza coordinazione è di fatto un accoppiamento di codice.
4. Events: `OrderConfirmedEvent` (Orders BC → Kafka topic `orders.confirmed`), `OrderShippedEvent` (Orders BC → Kafka topic `orders.shipped`). Notification BC ha due handler: `OrderConfirmedNotificationHandler` (groupId `notification-confirmed`) e `OrderShippedNotificationHandler` (groupId `notification-shipped`). Ogni handler: (1) legge dal topic Kafka; (2) verifica deduplicazione su tabella `processed_notifications(event_id, handler_id)`; (3) recupera indirizzo email/telefono del cliente dal Customer BC (via REST o dal proprio read model); (4) invia email/SMS tramite provider (Sendgrid, Twilio); (5) inserisce in `processed_notifications`. At-least-once: Orders BC usa Outbox Pattern. No duplicati: deduplicazione con `event_id`. Se l'invio email fallisce, Kafka re-deliver e si riprova — ma la deduplicazione previene doppi invii se l'email è già stata inviata.

</details>
