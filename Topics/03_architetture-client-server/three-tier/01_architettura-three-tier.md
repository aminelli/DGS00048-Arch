# Architettura Three-Tier

← [Two-Tier](../two-tier/01_architettura-two-tier.md) | [Confronto e Criteri di Scelta →](../confronto-modelli/01_confronto-e-criteri-di-scelta.md)

---

## Introduzione e motivazioni

L'architettura **three-tier** separa il sistema in tre livelli fisici e logici distinti: **Presentation**, **Business Logic** e **Data**. È il modello dominante per applicazioni enterprise web e mobile, introdotto per risolvere i limiti del two-tier: sicurezza, scalabilità, manutenibilità.

Il principio guida è la **separazione delle responsabilità**: ogni tier fa una cosa sola e la fa bene.

---

## Concetti chiave

| Tier | Responsabilità | Tecnologie tipiche |
|------|---------------|-------------------|
| **Tier 1 — Presentation** | UI, UX, rendering | React, Angular, iOS, Android |
| **Tier 2 — Business Logic** | Regole di business, orchestrazione, API | Spring Boot, .NET, Node.js |
| **Tier 3 — Data** | Persistenza, integrità, query | PostgreSQL, MongoDB, Redis |

---

## Come funziona

```mermaid
flowchart TB
    subgraph Tier 1 — Presentation
        WEB[Web Browser\nReact / Angular]
        MOB[Mobile App\niOS / Android]
    end

    subgraph Tier 2 — Application Server
        API[REST API\nSpring Boot]
        BL[Business Layer\nService / UseCase]
        DAL[Data Access Layer\nRepository / ORM]
    end

    subgraph Tier 3 — Data
        DB[(PostgreSQL\nRelational DB)]
        CACHE[(Redis\nCache)]
        BLOB[(S3\nFile Storage)]
    end

    WEB & MOB <-->|HTTPS\nJSON/REST| API
    API --> BL --> DAL
    DAL <-->|JDBC\nSQL| DB
    BL <-->|Cache| CACHE
    BL --> BLOB

    style Tier 1 — Presentation fill:#cce5ff
    style Tier 2 — Application Server fill:#fff3cd
    style Tier 3 — Data fill:#d4edda
```

---

## Esempi di codice

```java
// *** Three-Tier: Spring Boot — 3 layer nel Tier 2 (Application Server) ***

// ===== LAYER 1: Presentation (Controller) =====
// Responsabilità: HTTP, serializzazione/deserializzazione, validazione input
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {
    private final OrderService orderService;  // dipende dal Business Layer

    // Riceve la richiesta HTTP — delega TUTTO al Business Layer
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public OrderResponse createOrder(@Valid @RequestBody CreateOrderRequest req,
                                     @AuthenticationPrincipal UserDetails user) {
        // Controller NON contiene regole di business
        CreateOrderCommand cmd = new CreateOrderCommand(
            user.getUsername(),
            req.items(),
            req.shippingAddress()
        );
        Order order = orderService.createOrder(cmd);
        return OrderResponse.from(order);  // mappa Domain → DTO
    }

    @GetMapping("/{id}")
    public OrderResponse getOrder(@PathVariable Long id) {
        return orderService.findById(id)
            .map(OrderResponse::from)
            .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
    }
}

// ===== LAYER 2: Business Logic (Service) =====
// Responsabilità: regole di business, orchestrazione, transazioni
@Service
@Transactional
public class OrderService {
    private final OrderRepository  orderRepo;    // accede al Data Layer
    private final InventoryService inventorySvc; // collaboratore business
    private final PaymentService   paymentSvc;
    private final EventPublisher   events;

    public Order createOrder(CreateOrderCommand cmd) {
        // 1. Validazione business
        Customer customer = customerRepo.findByUsername(cmd.username())
            .orElseThrow(() -> new CustomerNotFoundException(cmd.username()));

        // 2. Verifica disponibilità — regola di business
        cmd.items().forEach(item ->
            inventorySvc.reserveStock(item.productId(), item.quantity()));

        // 3. Calcola totale con regole di prezzo
        Money total = pricingService.calculateTotal(cmd.items(), customer);

        // 4. Crea l'ordine
        Order order = Order.create(customer, cmd.items(), total, cmd.shippingAddress());

        // 5. Persiste tramite Repository (Data Layer)
        Order saved = orderRepo.save(order);

        // 6. Pubblica evento
        events.publish(new OrderCreatedEvent(saved.getId(), customer.getId(), total));

        return saved;
    }

    @Transactional(readOnly = true)
    public Optional<Order> findById(Long id) {
        return orderRepo.findById(id);
    }
}

// ===== LAYER 3: Data Access (Repository) =====
// Responsabilità: persistenza, query, mapping oggetti ↔ DB
@Repository
public class JpaOrderRepository implements OrderRepository {
    private final EntityManager em;

    @Override
    public Order save(Order order) {
        if (order.getId() == null) {
            em.persist(order);
            return order;
        }
        return em.merge(order);
    }

    @Override
    public Optional<Order> findById(Long id) {
        return Optional.ofNullable(em.find(Order.class, id));
    }

    // Query ottimizzata con JOIN FETCH per evitare N+1
    @Override
    public List<Order> findByCustomerId(Long customerId) {
        return em.createQuery(
            "SELECT o FROM Order o JOIN FETCH o.lines WHERE o.customerId = :cid",
            Order.class)
            .setParameter("cid", customerId)
            .getResultList();
    }
}

// *** Entità JPA — mapping DB (solo nel Data Layer) ***
@Entity
@Table(name = "orders")
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private Long customerId;

    @Enumerated(EnumType.STRING)
    private OrderStatus status;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderLine> lines = new ArrayList<>();

    // Factory method — incapsula la creazione con regole invarianti
    public static Order create(Customer customer, List<OrderItem> items,
                               Money total, String address) {
        Order o = new Order();
        o.customerId = customer.getId();
        o.status     = OrderStatus.DRAFT;
        items.forEach(i -> o.lines.add(OrderLine.create(o, i)));
        return o;
    }
}
```

---

## Caso d'uso reale

**Contesto:** Stack three-tier di un sistema bancario (esempio: UniCredit Digital Banking).  
Il Tier 1 è un'app React che comunica via HTTPS/REST. Il Tier 2 è un cluster di application server (Spring Boot, 8 istanze dietro un load balancer) che gestisce: autenticazione JWT, logica di bonifico, regole AML (anti-money laundering), rate limiting, audit log. Il Tier 3 è un cluster PostgreSQL (primary + read replicas) con Redis per session cache. Separazione fondamentale per la compliance PCI-DSS: il DB non è mai esposto al client.

---

## Confronto con approcci alternativi

| Aspetto | Two-Tier | Three-Tier | N-Tier / Microservizi |
|---------|----------|-----------|----------------------|
| **Separazione responsabilità** | ❌ Minima | ✅ Buona | ✅✅ Massima |
| **Scalabilità** | ❌ Limitata | ✅ Buona | ✅✅ Ottima |
| **Complessità** | ✅ Bassa | ⚠️ Media | ❌ Alta |
| **Deploy** | Semplice | Moderato | Complesso |
| **Sicurezza** | ❌ DB esposto | ✅ DB protetto | ✅✅ Segmentazione |
| **Use case** | Tool interni | Web/mobile enterprise | Scale-out, autonomia team |

---

## Best practice

1. **Nessuna logica di business nel Controller** — solo HTTP handling, validazione input, mappatura DTO.
2. **Nessuna query nel Service** — il Service delega la persistenza al Repository.
3. **DTO separati dai Domain Object** — mai esporre le Entity JPA direttamente all'API.
4. **Transazioni nel Service Layer** — `@Transactional` appartiene al Business Layer, non al Controller né al Repository.
5. **Connection pooling nel Data Layer** — HikariCP o c3p0 per gestire le connessioni al DB.

---

## Anti-pattern e errori comuni

1. **Fat Controller:** `@RestController` con 300 righe di business logic → impossibile testare unitariamente.
2. **Entity nel JSON:** esporre `@Entity` JPA direttamente come risposta REST → accoppia DB schema ad API, problemi lazy loading.
3. **Transazioni nel Controller:** `@Transactional` su un metodo `@RestController` → le transazioni non si propagano correttamente e si perde la separazione dei layer.

---

## Riferimenti

- *Patterns of Enterprise Application Architecture* — Martin Fowler, cap. 1-3
- *Clean Architecture* — Robert C. Martin
- Spring Framework Reference — spring.io/guides
- Microsoft Architecture Center — "Three-tier app"

---

## Riepilogo

- Three-tier: Presentation (UI) + Business Logic (Application Server) + Data (DB)
- Separazione delle responsabilità: ogni layer ha un compito preciso
- Il DB non è mai esposto direttamente al client
- Controller: HTTP; Service: business rules; Repository: persistenza
- Scalabile orizzontalmente sul Tier 2 (Application Server)

---

## Domande di verifica

1. Perché si usa `@Transactional` nel Service Layer e non nel Controller?
2. Cos'è un DTO e perché non si espongono le Entity JPA direttamente all'API?
3. **(Scelta multipla)** Qual è la responsabilità del Data Access Layer?
   - a) Rendering della UI
   - b) Applicazione delle regole di business
   - c) Persistenza, query e mapping oggetti ↔ DB ✓
   - d) Autenticazione e autorizzazione
4. Disegna (o descrivi) come una richiesta `POST /api/v1/orders` percorre i tre layer in una architettura three-tier Spring Boot.

<details>
<summary>Risposte attese</summary>

1. `@Transactional` deve avvolgere la logica di business perché è lì che si decide cosa deve avvenire atomicamente: una singola operazione di business può coinvolgere più chiamate al Repository (inserire l'ordine + decrementare lo stock + registrare il pagamento). Il Controller non conosce questa logica; il Repository non sa cosa fanno le altre operazioni. Se `@Transactional` fosse nel Controller, accopplieremmo il layer HTTP alla gestione delle transazioni. Se fosse nel Repository, ogni singola operazione DB sarebbe una transazione separata — non atomiche tra loro. Il Service Layer è l'unico che conosce i confini di una "unità di lavoro" e quindi è il luogo corretto.
2. **DTO (Data Transfer Object):** oggetti semplici (record o POJO) ottimizzati per il trasferimento dati tra layer o sistemi — contengono solo i campi necessari alla risposta/richiesta HTTP. Le **Entity JPA** sono oggetti persistenti mappati sul database con annotazioni JPA (`@Entity`, `@OneToMany`, ecc.) e possono avere relazioni lazy-loaded, riferimenti circolari, campi tecnici (versioning, audit). Esporle direttamente: (1) il JSON serializer prova a navigare tutte le relazioni lazy → `LazyInitializationException` o N+1 query; (2) si espone lo schema del DB nell'API → ogni refactoring del DB rompe i client; (3) si espongono campi interni non voluti (password hash, internal IDs). Soluzione: Entity → Mapper → DTO, sempre.
3. c)
4. Flusso: (1) HTTP POST arriva al **Controller** (`OrderController.createOrder()`): Spring deserializza il JSON in `CreateOrderRequest`, esegue la validazione `@Valid`, estrae l'utente autenticato dal JWT, costruisce il `CreateOrderCommand`, chiama `orderService.createOrder(cmd)`. (2) **Service Layer** (`OrderService.createOrder()`): apre la transazione `@Transactional`, recupera il `Customer`, chiama `InventoryService.reserveStock()`, calcola il totale con `PricingService`, crea l'oggetto `Order` con il factory method, chiama `orderRepo.save(order)`, pubblica `OrderCreatedEvent`, commit della transazione. (3) **Repository/Data Layer** (`JpaOrderRepository.save()`): `EntityManager.persist(order)` → Hibernate genera `INSERT INTO orders (...)` + `INSERT INTO order_lines (...)` → risposta al Service. (4) **Controller**: riceve l'`Order` salvato, lo mappa in `OrderResponse` (DTO), restituisce HTTP 201 Created con il JSON.

</details>
