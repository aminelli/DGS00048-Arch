# Aggregate

← [Value Object](03_value-object.md) | [Repository →](05_repository.md)

---

## Introduzione e motivazioni

**Aggregate** è un cluster di Entity e Value Object trattato come una singola unità per le modifiche. L'**Aggregate Root** è l'unica Entity accessibile dall'esterno del cluster. Tutte le modifiche alle Entity interne passano obbligatoriamente attraverso la Root, che garantisce le invarianti di consistenza.

**Problema risolto:** In un sistema complesso, le relazioni tra Entity creano dipendenze intricate. Senza confini chiari, una transazione può modificare dozzine di oggetti correlati in modo incoerente. L'Aggregate definisce il confine di consistenza: tutto ciò che è dentro un Aggregate è consistente atomicamente.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Aggregate Root** | L'unica Entity visibile dall'esterno — gateway obbligatorio |
| **Invariant** | Regola di business sempre vera all'interno dell'Aggregate |
| **Boundary** | Cosa appartiene all'Aggregate e cosa no |
| **Transaction** | Una transazione modifica al massimo un solo Aggregate |

---

## Come funziona

```mermaid
classDiagram
    class Order {
        <<Aggregate Root>>
        -id: OrderId
        -customerId: CustomerId
        -lines: List~OrderLine~
        -status: OrderStatus
        -total: Money
        +addLine(productId, qty, price)
        +removeLine(lineId)
        +confirm()
        +ship()
        +cancel()
    }
    class OrderLine {
        <<Entity interno>>
        -id: OrderLineId
        -productId: ProductId
        -quantity: Quantity
        -unitPrice: Money
        +subtotal() Money
    }
    class Money {
        <<Value Object>>
        -amount: BigDecimal
        -currency: Currency
    }
    class OrderId {
        <<Value Object>>
        -value: UUID
    }

    Order *-- OrderLine : contiene
    Order *-- Money : total
    Order *-- OrderId : id
    OrderLine *-- Money : unitPrice

    note for Order "Accesso solo tramite Order <br> Non si usa OrderLine direttamente"
    note for OrderLine "Non accessibile dall'esterno <br> dell'Aggregate"
```

---

## Esempi di codice

### Order Aggregate con invarianti (Java)

```java
// *** Aggregate Root: Order ***
public class Order {
    private final OrderId  id;
    private final CustomerId customerId;
    private final List<OrderLine> lines;  // Entity interne — non esposte direttamente
    private OrderStatus status;
    private final List<DomainEvent> domainEvents = new ArrayList<>();

    // Costruttore privato — usare Factory o metodo statico
    private Order(OrderId id, CustomerId customerId) {
        this.id         = id;
        this.customerId = customerId;
        this.lines      = new ArrayList<>();
        this.status     = OrderStatus.DRAFT;
    }

    public static Order create(CustomerId customerId) {
        Order o = new Order(OrderId.generate(), customerId);
        o.domainEvents.add(new OrderCreatedEvent(o.id, customerId));
        return o;
    }

    // *** Modifica delle Entity interne SOLO tramite la Root ***
    public void addLine(ProductId productId, Quantity quantity, Money unitPrice) {
        guardNotConfirmedOrCancelled(); // Invariante: non modificare ordini confermati
        if (productId == null) throw new IllegalArgumentException("ProductId obbligatorio");
        if (quantity.isZero()) throw new IllegalArgumentException("Quantità deve essere > 0");

        // Controlla se esiste già una riga per questo prodotto — aggiorna la quantità
        lines.stream()
            .filter(l -> l.getProductId().equals(productId))
            .findFirst()
            .ifPresentOrElse(
                existing -> existing.increaseQuantity(quantity),
                () -> lines.add(new OrderLine(OrderLineId.generate(), productId, quantity, unitPrice))
            );
    }

    public void removeLine(OrderLineId lineId) {
        guardNotConfirmedOrCancelled();
        boolean removed = lines.removeIf(l -> l.getId().equals(lineId));
        if (!removed) throw new LineNotFoundException(lineId);
    }

    // *** confirm() verifica l'invariante "almeno una riga" ***
    public void confirm() {
        if (status != OrderStatus.DRAFT)
            throw new InvalidOrderStateException("Solo un ordine DRAFT può essere confermato");
        if (lines.isEmpty())
            throw new EmptyOrderException("Un ordine deve avere almeno una riga per essere confermato");

        this.status = OrderStatus.CONFIRMED;
        this.domainEvents.add(new OrderConfirmedEvent(id, customerId, calculateTotal()));
    }

    public void ship() {
        if (status != OrderStatus.CONFIRMED)
            throw new InvalidOrderStateException("Solo un ordine CONFIRMED può essere spedito");
        this.status = OrderStatus.SHIPPED;
        this.domainEvents.add(new OrderShippedEvent(id));
    }

    public void cancel(CancellationReason reason) {
        if (status == OrderStatus.SHIPPED || status == OrderStatus.DELIVERED)
            throw new InvalidOrderStateException("Non è possibile cancellare un ordine già spedito");
        this.status = OrderStatus.CANCELLED;
        this.domainEvents.add(new OrderCancelledEvent(id, reason));
    }

    // *** Invariante: totale = somma delle righe ***
    public Money calculateTotal() {
        return lines.stream()
            .map(OrderLine::subtotal)        // subtotal() = unitPrice * quantity
            .reduce(Money.zero("EUR"), Money::add);
    }

    // *** Non esporre la lista interna — solo una vista non modificabile ***
    public List<OrderLine> getLines() {
        return Collections.unmodifiableList(lines);  // no set/add/remove dall'esterno
    }

    private void guardNotConfirmedOrCancelled() {
        if (status == OrderStatus.CONFIRMED || status == OrderStatus.CANCELLED)
            throw new InvalidOrderStateException("Ordine in stato " + status + " non modificabile");
    }

    public List<DomainEvent> pullDomainEvents() {
        List<DomainEvent> e = List.copyOf(domainEvents);
        domainEvents.clear();
        return e;
    }

    public OrderId getId()         { return id; }
    public OrderStatus getStatus() { return status; }
}

// *** Entity interna: non accessibile dall'esterno dell'Aggregate ***
class OrderLine {
    private final OrderLineId orderLineId;
    private final ProductId   productId;
    private Quantity quantity;      // mutabile, ma solo tramite Order
    private final Money unitPrice;

    OrderLine(OrderLineId id, ProductId productId, Quantity quantity, Money unitPrice) {
        this.orderLineId = id;
        this.productId   = productId;
        this.quantity    = quantity;
        this.unitPrice   = unitPrice;
    }

    void increaseQuantity(Quantity additional) {
        this.quantity = this.quantity.add(additional);
    }

    public Money subtotal() {
        return unitPrice.multiply(quantity.getValue());
    }

    public OrderLineId getId()     { return orderLineId; }
    public ProductId getProductId() { return productId; }
    // visibilità package — non pubblica
}
```

---

## Caso d'uso reale

**Contesto:** Amazon — gestione degli ordini di acquisto.  
`PurchaseOrder` è l'Aggregate Root; `OrderItem` e `ShippingAddress` sono Entity/VO interni. L'invariante chiave: il totale dell'ordine deve sempre corrispondere alla somma degli item. Una transazione ACID copre un solo Aggregate — se due ordini devono essere modificati, sono due transazioni separate. La coerenza tra Aggregate diversi (es. Order + Inventory) è gestita con Domain Event in modo asincrono.

---

## Linee guida per i confini dell'Aggregate

| Domanda | Risposta suggerita |
|---------|-------------------|
| Queste due Entity devono essere consistenti in tempo reale? | Se sì → stesso Aggregate |
| Questa Entity ha senso senza la sua Root? | Se no → Entity interna all'Aggregate |
| Quante istanze di questa Entity per ogni Root? | Molte (>100) → considerare Aggregate separato |
| Il carico transazionale è alto? | Aggregate piccoli → meno contention |

---

## Best practice

1. **Aggregates piccoli:** preferire Aggregate con poche Entity — meno lock, più scalabilità.
2. **Una transazione, un Aggregate:** la consistenza tra Aggregate diversi è eventuale (Domain Event).
3. **Riferire altri Aggregate per ID:** mai navigare da un Aggregate all'altro direttamente — usare gli ID.
4. **Proteggere le invarianti nella Root:** la Root valida sempre le regole di business prima di delegare.
5. **Non esporre Entity interne:** `getLines()` restituisce `unmodifiableList` — nessun accesso diretto.

---

## Anti-pattern e errori comuni

1. **God Aggregate:** un Aggregate enorme con decine di Entity — lock su ogni transazione, performance degradate.
2. **Accesso diretto alle Entity interne:** `order.getLines().get(0).setQuantity(5)` — bypassa le invarianti della Root.
3. **Consistenza tra Aggregate nella stessa transazione:** modificare Order e Inventory nella stessa transazione crea accoppiamento — usare Domain Event.

---

## Riferimenti

- *Domain-Driven Design* — Eric Evans, cap. 6 (Aggregates)
- *Implementing Domain-Driven Design* — Vaughn Vernon, cap. 10
- Vaughn Vernon, "Effective Aggregate Design" (3 articoli, DDD Community)

---

## Riepilogo

- Aggregate = cluster di Entity+VO con una Root come gateway obbligatorio
- La Root garantisce le invarianti di business per tutto il cluster
- Una transazione → un solo Aggregate
- Aggregates piccoli → meno contention, più scalabilità
- Riferire altri Aggregate per ID, non per navigazione diretta

---

## Domande di verifica

1. Perché si deve modificare solo "un Aggregate per transazione"?
2. Come si gestisce la consistenza tra due Aggregate diversi (es. Order e Inventory)?
3. **(Scelta multipla)** `order.getLines().add(new OrderLine(...))` è:
   - a) Accesso corretto tramite Root
   - b) Bypass dell'Aggregate Root — anti-pattern ✓
   - c) Value Object pattern
   - d) Repository pattern
4. Progetta i confini dell'Aggregate per un sistema di prenotazione hotel: `Booking`, `Room`, `Guest`, `Payment`, `Invoice`.

<details>
<summary>Risposte attese</summary>

1. Perché ogni Aggregate incapsula un insieme di invarianti che devono essere sempre soddisfatte atomicamente. Se una transazione modifica due Aggregate, si crea un problema: (a) le transazioni distribuite (2PC) sono costose e fragili; (b) due Aggregate con alta frequenza di accesso creano lock su più tabelle/documenti; (c) se il sistema è distribuito (microservices), i due Aggregate potrebbero essere su database diversi. La regola "una transazione, un Aggregate" forza la progettazione di confini corretti e spinge verso la consistenza eventuale per la coordinazione tra Aggregate.
2. Con Domain Event in modo asincrono: (1) la transazione A modifica l'Order (es. `order.confirm()`) e pubblica un `OrderConfirmedEvent`; (2) l'event handler nel BC Inventory riceve l'evento e avvia una transazione separata per decrementare lo stock; (3) se lo stock non è disponibile, pubblica un `StockUnavailableEvent` e l'Order viene cancellato. Questo pattern garantisce consistenza eventuale — per un breve periodo i due Aggregate possono essere in stato non allineato, ma alla fine convergeranno. Per operazioni critiche si può usare il pattern Saga.
3. b)
4. Aggregate boundaries suggeriti: `Booking` (Root) + `BookingLine` (Entity interna, una per notte) + `BookingPeriod` (VO, check-in/check-out). `Room` è un Aggregate separato (può avere alta frequenza di accesso). `Guest` è un Aggregate separato (ciclo di vita indipendente). `Payment` è un Aggregate separato (integrazione con gateway esterno). `Invoice` è un Aggregate separato (può essere generata dopo il pagamento con delay). La consistenza tra `Booking` e `Room` (availability) è eventuale: `BookingCreatedEvent` → Inventory BC che aggiorna la disponibilità della camera.

</details>
