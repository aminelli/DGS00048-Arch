# Database per Service

← [Introduzione Database](./01_introduzione.md) | [Shared Database →](./03_shared-database.md)

---

## Introduzione e motivazioni

Il pattern **Database per Service** stabilisce che ogni microservizio deve avere il proprio database privato, non condiviso con altri servizi. Questo garantisce il **loose coupling** a livello di dati: un servizio può cambiare lo schema del proprio DB senza impattare altri servizi, può scegliere il tipo di DB più adatto al proprio dominio (relazionale, documentale, grafo), e può scalare il proprio storage indipendentemente.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Schema isolation** | Ogni servizio ha il proprio schema DB inaccessibile agli altri |
| **Polyglot persistence** | Ogni servizio può usare il tipo di DB più adatto al dominio |
| **Eventual consistency** | La consistenza tra i dati di servizi diversi è eventuale, non immediata |
| **Event-driven sync** | I servizi si sincronizzano tramite eventi, non tramite join DB |
| **Bounded context data** | Ogni servizio possiede i dati del proprio bounded context |

---

## Come funziona

```mermaid
flowchart LR
    subgraph Order Service
        OS[OrderController]
        OR[OrderRepository]
        ODB[(PostgreSQL\norders, order_items)]
    end

    subgraph Product Service
        PS[ProductController]
        PR[ProductRepository]
        PDB[(MongoDB\nproducts catalog)]
    end

    subgraph User Service
        US[UserController]
        UR[UserRepository]
        UDB[(PostgreSQL\nusers, addresses)]
    end

    subgraph Comunicazione
        EV[Event Bus\nKafka]
    end

    OS --> OR --> ODB
    PS --> PR --> PDB
    US --> UR --> UDB

    OS -->|OrderCreated event| EV
    EV -->|ProductReserved event| OS

    note1[❌ Order Service NON accede\ndirettamente a PDB o UDB]
```

---

## Esempi di codice

```java
// *** Order Service — repository isolato ***

// L'Order Service possiede i suoi dati e non espone il DB agli altri
@Entity
@Table(name = "orders")
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private String id;

    private String  customerId;    // solo l'ID — non un join con la tabella users
    private String  status;        // PENDING, CONFIRMED, SHIPPED, DELIVERED
    private BigDecimal totalAmount;

    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();

    // *** DOMAIN EVENT: quando un ordine è confermato, pubblica un evento ***
    // Gli altri servizi reagiscono all'evento invece di leggere direttamente dal DB
    public List<DomainEvent> confirm() {
        if (this.status.equals("PENDING")) {
            this.status = "CONFIRMED";
            return List.of(new OrderConfirmedEvent(
                this.id,
                this.customerId,
                this.items.stream()
                    .map(i -> new OrderItemDto(i.getProductId(), i.getQuantity()))
                    .toList()
            ));
        }
        throw new IllegalStateException("Can only confirm PENDING orders");
    }
}

// ORDER REPOSITORY — solo l'Order Service accede a questo repository
@Repository
public interface OrderRepository extends JpaRepository<Order, String> {
    List<Order> findByCustomerIdOrderByCreatedAtDesc(String customerId);
    List<Order> findByStatus(String status);
}

// ORDER SERVICE — pubblica eventi per sincronizzare gli altri servizi
@Service
@Transactional
public class OrderService {

    @Autowired private OrderRepository  orderRepository;
    @Autowired private ApplicationEventPublisher eventPublisher;

    public Order confirmOrder(String orderId) {
        Order order = orderRepository.findById(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));

        // Conferma l'ordine e ottieni gli eventi di dominio
        List<DomainEvent> events = order.confirm();

        // Salva lo stato aggiornato
        orderRepository.save(order);

        // Pubblica gli eventi — gli altri servizi reagiranno
        // Product Service riceverà OrderConfirmedEvent e riserverà l'inventory
        // User Service riceverà OrderConfirmedEvent e invierà la notifica email
        events.forEach(eventPublisher::publishEvent);

        return order;
    }
}

// *** PRODUCT SERVICE — dati denormalizzati per le query dell'Order Service ***

// Quando il Product Service pubblica un evento ProductUpdated,
// l'Order Service salva una copia locale (denormalizzata) dei dati del prodotto
// necessari per i propri use case (es. nome del prodotto per la ricevuta)
@Entity
@Table(name = "product_snapshots")  // copia locale nel DB dell'Order Service
public class ProductSnapshot {

    @Id
    private String productId;        // stessa chiave del Product Service
    private String name;             // dati denormalizzati
    private BigDecimal price;
    private Instant lastUpdated;

    // Questa copia è eventualmente consistente con il Product Service
    // Il Product Service pubblica eventi quando i prodotti cambiano
}

// CONSUMER — l'Order Service si aggiorna quando il Product Service aggiorna i dati
@Component
@KafkaListener(topics = "product-events")
public class ProductEventConsumer {

    @Autowired private ProductSnapshotRepository snapshotRepository;

    @KafkaHandler
    public void handle(ProductUpdatedEvent event) {
        // Aggiorna la copia locale del prodotto
        snapshotRepository.save(new ProductSnapshot(
            event.getProductId(),
            event.getName(),
            event.getPrice(),
            Instant.now()
        ));
    }
}
```

---

## Caso d'uso reale

**Contesto:** Amazon — "You build it, you run it, you own the data".  
Amazon fu pioniere del Database per Service con il suo **Two-Pizza Team model**: ogni team ha massimo 8-10 persone e possiede completamente il proprio servizio, incluso il database. Il team del `Catalog Service` possiede il MongoDB con i dati del catalogo; il team del `Cart Service` possiede Redis; il team del `Order Service` possiede PostgreSQL. Nessun team può accedere direttamente al database di un altro team — deve usare le API. Questo ha permesso ad Amazon di scalare a centinaia di team indipendenti che deployano autonomamente senza coordinamento. La consistenza tra i servizi avviene tramite eventi su Kinesis (il loro Kafka interno).

---

## Confronto: tipo di DB per dominio

| Dominio | Tipo DB consigliato | Motivo |
|---------|--------------------|----|
| Catalogo prodotti | MongoDB (documentale) | Schemi flessibili, attributi variabili |
| Ordini, pagamenti | PostgreSQL (relazionale) | Transazioni ACID, dati strutturati |
| Sessioni, cache | Redis | Bassa latenza, TTL built-in |
| Ricerca full-text | Elasticsearch | Query di ricerca complesse |
| Grafo delle relazioni | Neo4j | Recommendations, social graph |
| Time-series (metriche) | InfluxDB / TimescaleDB | Ottimizzato per dati temporali |

---

## Best practice

1. **Mai condividere le tabelle** — anche se due servizi usano lo stesso database engine, devono avere schema separati con accessi separati.
2. **Comunicare tramite eventi, non tramite join** — se il `order-service` ha bisogno del nome del cliente, riceve l'evento `CustomerUpdated` e aggiorna la propria copia locale.
3. **Polyglot persistence** — scegliere il tipo di database più adatto al dominio del servizio, non un unico DB per tutto.
4. **Schema migrations come parte del deployment** — ogni migration del DB è versionata e deployata insieme al codice del servizio.
5. **Backup e recovery per servizio** — ogni servizio ha la propria strategia di backup, non dipendente dal team centrale.

---

## Anti-pattern e errori comuni

1. **Integration database:** due servizi che accedono alle stesse tabelle per risparmiare tempo → coupling fortissimo sullo schema; impossibile modificare una tabella senza coordinare tutti i servizi.
2. **Distributed join via API:** `order-service` che fa una chiamata a `product-service` per ogni riga in una lista di ordini → N+1 query distribuita, latenza inaccettabile.
3. **Duplicazione senza sincronizzazione:** copiare i dati tra servizi ma non mantenere la consistenza eventuale → dati stale che causano bug difficili da tracciare.

---

## Riferimenti

- *Microservices Patterns* — Chris Richardson, Manning 2018, cap. 2
- Sam Newman, *Building Microservices*, O'Reilly 2021
- Martin Fowler, "Polyglot Persistence" — martinfowler.com

---

## Riepilogo

- Database per Service: ogni microservizio ha il proprio DB privato, non condiviso
- Polyglot persistence: ogni servizio sceglie il DB più adatto al proprio dominio
- Comunicazione tramite eventi per mantenere la consistenza eventuale tra servizi
- Dati denormalizzati localmente dove necessario per evitare join distribuiti
- Schema isolation garantisce il loose coupling a livello di dati

---

## Domande di verifica

1. Perché l'Integration Database è considerato il peggior anti-pattern nei microservizi?
2. Come fa un servizio a ottenere dati di un altro servizio senza accedere direttamente al suo database?
3. **(Scelta multipla)** Un `review-service` che deve mostrare il nome del prodotto accanto a ogni review. Quale approccio è corretto con il pattern Database per Service?
   - a) `review-service` fa un join con la tabella `products` del `product-service`
   - b) `review-service` chiama l'API del `product-service` per ogni review
   - c) `review-service` mantiene una copia locale del nome del prodotto aggiornata tramite eventi ✓
   - d) Si usa un database condiviso per prodotti e review
4. Il tuo `order-service` deve generare un report mensile con: nome cliente, nome prodotti, quantità, prezzi. I dati sono in tre servizi diversi. Come lo implementeresti senza violare il pattern Database per Service?

<details>
<summary>Risposte attese</summary>

1. L'Integration Database è il peggior anti-pattern perché: (1) **Coupling dello schema** — se il team del `user-service` deve aggiungere una colonna alla tabella `users`, deve verificare che nessun altro servizio che legge quella tabella si rompa; con 10 servizi che leggono la stessa tabella, ogni migration diventa un'operazione di coordinamento tra 10 team; (2) **Impossibile cambiare il tipo di DB** — se si vuole migrare da MySQL a PostgreSQL, tutti i servizi che accedono al DB devono essere migrati contemporaneamente; (3) **Nessuna autonomia dei team** — i team non possono deployare indipendentemente se una migration rompe gli altri servizi; (4) **Violation degli SLA** — un servizio con query pesanti può degradare le performance per tutti gli altri che condividono il DB; (5) **Difficoltà di scaling** — non si può scalare il DB per un solo servizio; si scala per tutti, con costi elevati.
2. Un servizio ottiene dati di un altro servizio in tre modi principali: (1) **Chiamata API sincrona** — `GET /api/products/{id}`; appropriata per dati che cambiano frequentemente e devono essere aggiornati real-time; problemi: latenza, coupling temporaneo, N+1; (2) **Evento asincrono + copia locale** — il servizio si sottoscrive agli eventi del servizio sorgente (es. `ProductUpdated`) e mantiene una copia locale dei dati necessari; appropriata per dati che cambiano raramente (nome prodotto, nome cliente); vantaggio: zero dipendenza a runtime dal servizio sorgente; (3) **CQRS con Read Model dedicato** — un servizio specializzato (es. un `reporting-service`) aggrega dati da più servizi tramite eventi e costruisce una view denormalizzata ottimizzata per le query; appropriata per query complesse o report che attraversano più domini.
3. c)
4. Approccio per il report mensile senza violare Database per Service: **Opzione A — Read Model / Reporting Service (consigliata):** creare un `reporting-service` dedicato che: (1) si sottoscrive agli eventi di tutti e tre i servizi (`OrderConfirmed`, `CustomerUpdated`, `ProductUpdated`); (2) costruisce e mantiene aggiornata una tabella denormalizzata `order_report_facts` con tutti i dati necessari per il report; (3) genera il report mensile interrogando solo la propria tabella. Vantaggio: zero impatto sui servizi di produzione durante la generazione del report. **Opzione B — Event Sourcing + Replay:** se si usa Event Sourcing, replayare tutti gli eventi degli ultimi 30 giorni in un processo di batch reporting. **Opzione C — API aggregation (sconsigliata per report mensili):** chiamare le API dei tre servizi per ogni riga del report — per 10.000 ordini mensili = 10.000 × 3 = 30.000 chiamate API → inaccettabile sia per latenza che per carico sui servizi.

</details>
