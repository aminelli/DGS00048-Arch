# Factory

← [Domain Service](06_domain-service.md) | [Domain Events — Introduzione →](../domain-events/01_introduzione.md)

---

## Introduzione e motivazioni

**Factory** in DDD è un oggetto o metodo responsabile della **creazione di Aggregate e Entity complessi**. Quando la creazione di un Aggregate richiede molte regole di business, validazioni composite, o la collaborazione di più dipendenze, centralizzare la logica di creazione in una Factory mantiene il costruttore semplice e il codice leggibile.

**Problema risolto:** Costruire un `Order` richiede verificare lo stato del cliente, calcolare il numero d'ordine progressivo, impostare le politiche di spedizione per la regione, e pubblicare un evento. Mettere tutto questo nel costruttore di `Order` o nell'Application Service viola SRP e sparge la logica di creazione in posti diversi.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Encapsula la creazione** | Centralizza la logica di costruzione complessa |
| **Invarianti garantite** | L'Aggregate nasce già in stato valido |
| **Factory Method** | Metodo statico sulla Root — per creazioni semplici |
| **Factory class** | Classe separata — per creazioni complesse con dipendenze |

---

## Come funziona

```mermaid
flowchart LR
    AS[Application Service]
    F[OrderFactory\n<<Factory>>]
    CR[CustomerRepository]
    PR[ProductRepository]
    PO[PolicyService]
    AG[Order Aggregate\n<<creato>>]

    AS --> F
    F --> CR
    F --> PR
    F --> PO
    F --> AG

    style F fill:#d4edda
    style AG fill:#cce5ff
```

---

## Esempi di codice

### OrderFactory con validazioni composite (Java)

```java
// *** Factory Method sulla Root — creazione semplice ***
public class Order {
    // Costruttore privato — solo la Factory lo usa
    private Order(OrderId id, CustomerId customerId, ShippingAddress shippingAddress,
                  ShippingPolicy shippingPolicy) {
        this.id              = id;
        this.customerId      = customerId;
        this.shippingAddress = shippingAddress;
        this.shippingPolicy  = shippingPolicy;
        this.lines           = new ArrayList<>();
        this.status          = OrderStatus.DRAFT;
        this.createdAt       = Instant.now();
    }

    // Factory Method: creazione semplice senza dipendenze esterne
    public static Order draft(CustomerId customerId, ShippingAddress address) {
        Objects.requireNonNull(customerId, "CustomerId obbligatorio");
        Objects.requireNonNull(address, "ShippingAddress obbligatorio");
        return new Order(OrderId.generate(), customerId, address, ShippingPolicy.STANDARD);
    }
}

// *** Factory class: creazione complessa con dipendenze multiple ***
@Component
public class OrderFactory {
    private final CustomerRepository    customerRepository;
    private final ShippingPolicyService shippingPolicyService;  // determina la policy per la regione
    private final OrderNumberGenerator  orderNumberGenerator;   // numero progressivo tenant-aware

    public OrderFactory(CustomerRepository customerRepository,
                        ShippingPolicyService shippingPolicyService,
                        OrderNumberGenerator orderNumberGenerator) {
        this.customerRepository    = customerRepository;
        this.shippingPolicyService = shippingPolicyService;
        this.orderNumberGenerator  = orderNumberGenerator;
    }

    // Crea un ordine completo con tutte le regole di business di inizializzazione
    public Order createOrder(CreateOrderCommand cmd) {
        // 1. Verifica cliente attivo
        Customer customer = customerRepository.findById(cmd.customerId())
            .orElseThrow(() -> new CustomerNotFoundException(cmd.customerId()));
        if (!customer.isActive())
            throw new InactiveCustomerException(cmd.customerId());

        // 2. Valida l'indirizzo di spedizione
        ShippingAddress address = ShippingAddress.of(cmd.street(), cmd.city(),
                                                     cmd.postalCode(), cmd.country());

        // 3. Determina la shipping policy per la regione (Standard/Express/International)
        ShippingPolicy policy = shippingPolicyService.getForAddress(address);

        // 4. Genera numero d'ordine leggibile (es. ORD-2024-00042)
        String orderNumber = orderNumberGenerator.next(customer.getTenantId());

        // 5. Crea l'Aggregate in stato valido
        Order order = Order.create(
            OrderId.generate(),
            customer.getId(),
            address,
            policy,
            orderNumber
        );

        // 6. Applica sconti iniziali per clienti loyalty
        if (customer.getLoyaltyTier() != LoyaltyTier.STANDARD) {
            order.applyLoyaltyBenefit(customer.getLoyaltyTier());
        }

        return order;
    }

    // Factory method per ricostituire un Order da persistenza (Reconstitution)
    // Importante: diverso dalla creazione — non ri-pubblica eventi, non ri-genera ID
    public Order reconstitute(OrderSnapshot snapshot) {
        return Order.fromSnapshot(snapshot);  // costruttore privato apposito per il ripristino
    }
}

// *** Aggregate Factory: crea un Aggregate da un altro Aggregate (Reconstitution) ***
public class Order {
    // Per Event Sourcing o snapshot: ricostruisce lo stato senza ri-pubblicare eventi
    static Order fromSnapshot(OrderSnapshot snap) {
        Order o = new Order(snap.id(), snap.customerId(), snap.shippingAddress(),
                            snap.shippingPolicy());
        snap.lines().forEach(lineSnap ->
            o.lines.add(OrderLine.fromSnapshot(lineSnap)));
        o.status = snap.status();
        o.orderNumber = snap.orderNumber();
        return o;
    }
}

// *** Application Service: usa la Factory ***
@Service
public class OrderApplicationService {
    private final OrderFactory    orderFactory;
    private final OrderRepository orderRepository;

    @Transactional
    public OrderId createOrder(CreateOrderCommand cmd) {
        // Delega la logica di creazione alla Factory
        Order order = orderFactory.createOrder(cmd);

        // Salva l'Aggregate appena creato
        orderRepository.save(order);

        return order.getId();
    }
}
```

---

## Caso d'uso reale

**Contesto:** Factory Method in Spring Framework — `BeanFactory`.  
`BeanFactory` e `ApplicationContext` di Spring sono Factory che creano oggetti complessi (bean) con dipendenze iniettate, scope configurati, lifecycle hooks. In DDD, lo stesso principio si applica agli Aggregate: la creazione è una responsabilità separata dall'uso. `Document.createFromTemplate(template, author)` in Google Docs/Office 365 crea un `Document` Aggregate con tutte le permissions, metadata, e revision history inizializzate correttamente.

---

## Quando usare Factory Method vs Factory Class

| Situazione | Scelta |
|-----------|--------|
| Creazione semplice, pochi parametri, no dipendenze esterne | Factory Method statico sulla Root |
| Creazione complessa, dipendenze Repository/Service | Factory class separata |
| Ricostruzione da persistenza (Reconstitution) | Factory Method privato sulla Root |
| Creazione condizionale (tipo diverso in base al contesto) | Abstract Factory |

---

## Best practice

1. **Costruttore privato sull'Aggregate Root** — solo le Factory lo possono usare.
2. **Garantire invarianti alla creazione** — l'Aggregate nasce già in stato valido.
3. **Separare creazione da reconstitution** — `Order.draft()` ≠ `Order.fromSnapshot()`.
4. **Factory class per dipendenze esterne** — se creare richiede `CustomerRepository`, usare Factory separata.
5. **Nome esplicito UL** — `Order.draft()`, `Order.fromTemplate()`, non solo `Order.create()`.

---

## Anti-pattern e errori comuni

1. **Costruttore con decine di parametri:** impossibile da chiamare senza errori — usare Factory o Builder+Factory.
2. **Application Service fa la creazione:** logica di business nella creazione dispersa nel Service — centralizzare nella Factory.
3. **Factory che salva:** la Factory crea, il Repository persiste — non mescolare responsabilità.

---

## Riferimenti

- *Domain-Driven Design* — Eric Evans, cap. 6 (Factories)
- *Implementing Domain-Driven Design* — Vaughn Vernon, cap. 11

---

## Riepilogo

- Factory centralizza la logica di creazione di Aggregate complessi
- Factory Method statico per creazioni semplici; Factory class per dipendenze esterne
- Il costruttore dell'Aggregate diventa privato
- Separare creazione (business) da reconstitution (persistenza)
- La Factory crea, il Repository persiste — responsabilità distinte

---

## Domande di verifica

1. Quando conviene usare un Factory Method statico vs una Factory class separata?
2. Cos'è la "reconstitution" e perché è diversa dalla creazione normale?
3. **(Scelta multipla)** Una Factory che salva l'Aggregate creato nel Repository è:
   - a) Buona pratica — riduce il codice nell'Application Service
   - b) Anti-pattern — viola SRP, mescola creazione e persistenza ✓
   - c) Standard DDD
   - d) Repository pattern
4. Progetta una `BookingFactory` per un sistema di prenotazione hotel: `createBooking(guestId, roomId, checkIn, checkOut, breakfastIncluded)`. Quali validazioni e regole di business deve applicare in fase di creazione?

<details>
<summary>Risposte attese</summary>

1. Factory Method statico: quando la creazione richiede solo i dati passati come parametri, senza accesso a Repository o Service esterni. Es. `Order.draft(customerId, address)` — tutti i dati necessari sono nei parametri. È conveniente perché il costruttore rimane nascosto ma non serve iniettare la Factory. Factory class separata: quando la creazione richiede: (1) verificare dati su un Repository (es. il cliente esiste ed è attivo); (2) calcolare valori tramite un Service (es. la shipping policy); (3) generare dati da un servizio esterno (es. numero d'ordine progressivo). Se la Factory ha dipendenze, deve essere iniettata — quindi va come @Component.
2. Reconstitution: ricostruzione dell'Aggregate da uno snapshot di persistenza (database row, event stream). Differisce dalla creazione perché: (1) non genera un nuovo ID — l'ID esiste già nel DB; (2) non pubblica Domain Event — gli eventi sono già stati pubblicati quando l'Aggregate è stato originariamente creato; (3) ripristina esattamente lo stato salvato — non applica logiche di default né validazioni di "nuovo oggetto"; (4) può usare un costruttore/metodo privato dedicato (`fromSnapshot`, `rehydrate`). Es: `Order.draft()` pubblica `OrderCreatedEvent`; `Order.fromSnapshot()` non pubblica nulla — ricostruisce solo lo stato.
3. b)
4. `BookingFactory.createBooking()` deve: (1) verificare che il Guest esiste nel GuestRepository; (2) verificare che la Room esiste nel RoomRepository; (3) verificare che checkIn < checkOut (invariante di periodo); (4) verificare che checkIn è nel futuro (non si può prenotare nel passato); (5) verificare la disponibilità della Room nel periodo richiesto (RoomAvailabilityService); (6) calcolare il prezzo totale (RoomPricingService: tariffa giornaliera × notti + eventuale prezzo breakfast); (7) determinare la cancellation policy per il periodo (es. gratuita >48h, penale <48h); (8) creare il `Booking` Aggregate con `BookingId.generate()`, status=PENDING_CONFIRMATION, e pubblicare `BookingRequestedEvent`. Dopo la creazione, il Repository salva il Booking.

</details>
