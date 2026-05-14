# Domain Events — Introduzione

← [Factory](../tactical-patterns/07_factory.md) | [Ciclo di Vita degli Eventi →](02_ciclo-di-vita.md)

---

## Introduzione e motivazioni

**Domain Event** è un oggetto immutabile che rappresenta qualcosa di rilevante accaduto nel dominio. "Ordine confermato", "Pagamento ricevuto", "Cliente sospeso" sono eventi: cose che sono successe, non comandi, non query.

**Problema risolto:** Come comunicare tra Aggregate — e tra Bounded Context — senza accoppiamento diretto? Come tenere un audit trail di tutto ciò che accade nel dominio? I Domain Event risolvono entrambi i problemi: disaccoppiano il mittente dal ricevente e producono una traccia immutabile della storia del sistema.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Immutabile** | Un evento è un fatto del passato — non cambia mai |
| **Denominazione passato** | `OrderConfirmed`, non `ConfirmOrder` |
| **Contiene dati sufficienti** | Chi/cosa/quando — i ricevitori non devono richiedere dati aggiuntivi |
| **Disaccoppiamento** | Il publisher non conosce i subscriber |

---

## Struttura di un Domain Event

```mermaid
classDiagram
    class DomainEvent {
        <<interface>>
        +eventId: EventId
        +occurredOn: Instant
        +aggregateId: String
        +aggregateType: String
    }

    class OrderConfirmedEvent {
        +orderId: OrderId
        +customerId: CustomerId
        +orderTotal: Money
        +lineCount: int
        +occurredOn: Instant
    }

    class CustomerSuspendedEvent {
        +customerId: CustomerId
        +suspensionReason: String
        +suspendedBy: UserId
        +occurredOn: Instant
    }

    class PaymentReceivedEvent {
        +paymentId: PaymentId
        +orderId: OrderId
        +amount: Money
        +gateway: String
        +occurredOn: Instant
    }

    DomainEvent <|.. OrderConfirmedEvent
    DomainEvent <|.. CustomerSuspendedEvent
    DomainEvent <|.. PaymentReceivedEvent
```

---

## Esempi di codice

### Domain Event base e pubblicazione dall'Aggregate (Java)

```java
// *** Interfaccia base per tutti i Domain Event ***
public interface DomainEvent {
    EventId eventId();          // ID univoco dell'evento — per deduplicazione
    Instant occurredOn();       // quando è accaduto
    String aggregateId();       // ID dell'Aggregate che ha pubblicato l'evento
    String aggregateType();     // tipo dell'Aggregate (es. "Order")
    int    eventVersion();      // versione dello schema — per evoluzione
}

// *** Domain Event concreto: OrderConfirmed ***
public record OrderConfirmedEvent(
    EventId    eventId,
    Instant    occurredOn,
    OrderId    orderId,
    CustomerId customerId,
    Money      orderTotal,
    int        lineCount
) implements DomainEvent {

    // Factory method — crea l'evento dall'Aggregate
    public static OrderConfirmedEvent from(Order order) {
        return new OrderConfirmedEvent(
            EventId.generate(),
            Instant.now(),
            order.getId(),
            order.getCustomerId(),
            order.calculateTotal(),
            order.getLines().size()
        );
    }

    @Override public String aggregateId()   { return orderId.value().toString(); }
    @Override public String aggregateType() { return "Order"; }
    @Override public int    eventVersion()  { return 1; }
}

// *** Aggregate pubblica eventi tramite lista interna ***
public class Order {
    private final List<DomainEvent> domainEvents = new ArrayList<>();

    public void confirm() {
        if (status != OrderStatus.DRAFT)
            throw new InvalidOrderStateException("Solo DRAFT → CONFIRMED");
        if (lines.isEmpty())
            throw new EmptyOrderException("L'ordine deve avere almeno una riga");

        this.status = OrderStatus.CONFIRMED;
        // Pubblica l'evento — sarà raccolto dall'Application Service dopo il save()
        this.domainEvents.add(OrderConfirmedEvent.from(this));
    }

    // L'Application Service raccoglie e dispatcha gli eventi
    public List<DomainEvent> pullDomainEvents() {
        List<DomainEvent> events = List.copyOf(domainEvents);
        domainEvents.clear();
        return events;
    }
}

// *** Application Service: dopo il save() dispatcha gli eventi ***
@Service
public class OrderApplicationService {
    private final OrderRepository  orderRepository;
    private final DomainEventBus   eventBus;

    @Transactional
    public void confirmOrder(OrderId orderId) {
        Order order = orderRepository.findById(orderId).orElseThrow(...);
        order.confirm();                         // genera l'evento internamente
        orderRepository.save(order);             // persiste lo stato

        // Dispatcha gli eventi DOPO il commit della transazione
        List<DomainEvent> events = order.pullDomainEvents();
        events.forEach(eventBus::publish);
    }
}

// *** Event Handler: subscriber che reagisce all'evento ***
@Component
public class OrderConfirmedEventHandler {
    private final NotificationService notificationService;
    private final InventoryService    inventoryService;

    // Metodo annotato — registrato come subscriber sul DomainEventBus
    @EventHandler
    public void on(OrderConfirmedEvent event) {
        // Reazione 1: notifica il cliente
        notificationService.sendOrderConfirmation(event.customerId(), event.orderId());

        // Reazione 2: riserva lo stock nell'Inventory BC
        inventoryService.reserveForOrder(event.orderId());
    }
}
```

---

## Caso d'uso reale

**Contesto:** Amazon — ordini e fulfillment.  
Quando un ordine viene confermato (`OrderPlacedEvent`), più sistemi reagiscono in modo indipendente: il Warehouse inizia il picking, il Finance crea la fattura, il Notification Service manda l'email di conferma, il Analytics Service aggiorna le metriche. Ogni sistema è un subscriber disaccoppiato — Amazon non modifica il BC Orders quando aggiunge un nuovo consumatore dell'evento.

---

## Naming Convention per Domain Event

| Pattern | Esempio corretto | Esempio errato |
|---------|-----------------|----------------|
| Sostantivo + participio passato | `OrderConfirmed` | `ConfirmOrder` (= Command) |
| Passato nel nome | `CustomerRegistered` | `RegisterCustomer` |
| Contiene chi/cosa/quando | `PaymentReceived(paymentId, amount, instant)` | `PaymentEvent(id)` |
| Immutabile (`record`) | `record OrderConfirmed(...)` | `class OrderEvent { setX... }` |

---

## Best practice

1. **Denominazione al passato** — l'evento descrive qualcosa accaduto.
2. **Dati sufficienti** — i subscriber non devono fare query aggiuntive.
3. **Immutabilità** — usare Java `record` per i Domain Event.
4. **EventId univoco** — per deduplicazione in caso di re-delivery.
5. **eventVersion** — per gestire l'evoluzione dello schema nel tempo.

---

## Anti-pattern e errori comuni

1. **Evento senza dati:** `OrderEvent { orderId }` — i subscriber devono richiedere tutti i dati: chattiness.
2. **Evento mutabile:** campi settabili — un evento è un fatto del passato, non si cambia.
3. **Nome al presente/imperativo:** `ConfirmOrder`, `OrderUpdate` — confonde eventi con comandi.

---

## Riferimenti

- *Domain-Driven Design* — Eric Evans, cap. 8 (Domain Events)
- *Implementing Domain-Driven Design* — Vaughn Vernon, cap. 8
- Vernon, "Domain Events" — dddsample.github.io

---

## Riepilogo

- Domain Event = fatto immutabile del dominio, denominato al passato
- Pubblicato dall'Aggregate Root; dispatched dall'Application Service
- Disaccoppia publisher da subscriber
- Dati sufficienti nell'evento per evitare query aggiuntive
- EventId per deduplicazione; eventVersion per evoluzione schema

---

## Domande di verifica

1. Qual è la differenza tra un Domain Event e un Command?
2. Perché i dati nell'evento devono essere "sufficienti" per i subscriber?
3. **(Scelta multipla)** `OrderCreatedCommand` è:
   - a) Domain Event
   - b) Command ✓
   - c) Value Object
   - d) Application Service
4. Disegna il flusso di un `OrderConfirmedEvent`: chi lo pubblica, come viene persistito e dispatched, chi lo riceve e cosa fa.

<details>
<summary>Risposte attese</summary>

1. Command: richiesta di fare qualcosa nel futuro — può essere rifiutata; imperativo (`ConfirmOrder`, `PlaceOrder`); un solo handler; modificabile. Domain Event: notifica che qualcosa è già accaduto — è un fatto; denominato al passato (`OrderConfirmed`, `OrderPlaced`); immutabile; può avere zero, uno o molti handler. Analogia: un Command è "per favore fai X"; un Domain Event è "X è successo".
2. Se i dati nell'evento sono insufficienti, ogni subscriber deve fare una query aggiuntiva per ottenere le informazioni che servono (es. ricaricare l'Order dal DB). Questo crea: (1) N+1 query — ogni handler interroga il DB; (2) race condition — se l'Order viene modificato prima che il subscriber lo ricarichi, ottiene dati diversi da quelli al momento dell'evento; (3) accoppiamento — il subscriber deve conoscere dove trovare i dati. Contenere i dati necessari nell'evento elimina questi problemi. Bilanciamento: non includere dati sensibili o molto grandi — eventualmente un "thin event" con ID + Link al dato completo.
3. b)
4. Flusso: (1) `order.confirm()` crea `OrderConfirmedEvent` e lo aggiunge alla lista `domainEvents` interna; (2) Application Service chiama `orderRepository.save(order)` → transazione DB commit; (3) dopo il commit, Application Service chiama `order.pullDomainEvents()` e per ogni evento chiama `eventBus.publish(event)`; (4) l'EventBus dispatcha l'evento a tutti i handler registrati. Handlers concorrenti: `NotificationHandler.on(event)` → invia email di conferma al cliente; `InventoryHandler.on(event)` → decrementa lo stock per ogni riga; `AnalyticsHandler.on(event)` → aggiorna metriche vendite. Per garantire consistenza: Outbox Pattern — salvare l'evento nella stessa transazione del save(), e dispatcharlo tramite un processo separato che legge la outbox table.

</details>
