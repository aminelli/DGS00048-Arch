# Repository

← [Aggregate](04_aggregate.md) | [Domain Service →](06_domain-service.md)

---

## Introduzione e motivazioni

**Repository** è un pattern DDD che astrae l'accesso alla persistenza per un Aggregate. Il Domain Layer definisce l'interfaccia del Repository; il layer Infrastructure ne fornisce l'implementazione. Così il dominio non sa nulla di database, ORM o query SQL.

**Problema risolto:** Il dominio non deve dipendere dall'infrastruttura. Senza Repository, le regole di business si mescolano con le query JPA — il dominio diventa impossibile da testare senza un database reale, e cambiare il database richiede modifiche al dominio.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Interface nel Domain** | Il contratto è definito dove serve — nel dominio |
| **Implementation nell'Infrastructure** | JPA, MongoDB, Redis implementano il contratto |
| **Aggregate-oriented** | Un Repository per Aggregate Root — non per ogni Entity |
| **Ubiquitous Language** | I metodi usano il linguaggio del dominio: `findByCustomerId()`, non `SELECT * FROM orders` |

---

## Come funziona

```mermaid
flowchart LR
    subgraph Domain Layer
        AS[Application Service]
        RI[OrderRepository\n<<interface>>]
        AG[Order Aggregate]
    end
    subgraph Infrastructure Layer
        JPA[JpaOrderRepository\n<<implementation>>]
        DB[(PostgreSQL)]
        CACHE[Redis Cache]
    end

    AS --> RI
    RI -.->|implements| JPA
    JPA --> DB
    JPA --> CACHE
    AG ..> RI : gestito da

    style Domain Layer fill:#fff3cd
    style Infrastructure Layer fill:#f8d7da
```

---

## Esempi di codice

### OrderRepository: interfaccia nel dominio, implementazione JPA (Java)

```java
// *** DOMAIN LAYER: interfaccia Repository — zero dipendenze esterne ***
// Il dominio non sa cosa c'è dietro: potrebbe essere JPA, MongoDB, in-memory
public interface OrderRepository {
    // Ricerca per ID — retituisce Optional (null-safe)
    Optional<Order> findById(OrderId id);

    // Query di dominio — linguaggio UL, non SQL
    List<Order> findByCustomerId(CustomerId customerId);
    List<Order> findByStatus(OrderStatus status);
    List<Order> findPendingOlderThan(Duration threshold);  // ordini in attesa da troppo tempo

    // Persistenza — salva sia nuovi che modificati (upsert semantics)
    void save(Order order);

    // Rimozione — tipicamente soft-delete nel dominio
    void remove(OrderId id);

    // Conteggio — utile per business metrics senza caricare tutti gli oggetti
    long countByCustomerId(CustomerId customerId);
}

// *** INFRASTRUCTURE LAYER: implementazione JPA ***
// In un modulo/package infrastruttura — dipende da Spring, JPA, ecc.
@Repository
public class JpaOrderRepository implements OrderRepository {
    private final OrderJpaEntityRepository jpaRepo;  // Spring Data JPA repo
    private final OrderMapper mapper;                // converte tra DomainModel ↔ JpaEntity

    public JpaOrderRepository(OrderJpaEntityRepository jpaRepo, OrderMapper mapper) {
        this.jpaRepo = jpaRepo;
        this.mapper  = mapper;
    }

    @Override
    public Optional<Order> findById(OrderId id) {
        return jpaRepo.findById(id.value())   // cerca la JPA entity per UUID
                      .map(mapper::toDomain); // converte JPA entity → Aggregate del dominio
    }

    @Override
    public List<Order> findByCustomerId(CustomerId customerId) {
        return jpaRepo.findByCustomerId(customerId.value())
                      .stream()
                      .map(mapper::toDomain)
                      .collect(Collectors.toList());
    }

    @Override
    public List<Order> findByStatus(OrderStatus status) {
        return jpaRepo.findByStatus(status.name())
                      .stream()
                      .map(mapper::toDomain)
                      .toList();
    }

    @Override
    public List<Order> findPendingOlderThan(Duration threshold) {
        Instant cutoff = Instant.now().minus(threshold);
        return jpaRepo.findByStatusAndCreatedAtBefore("DRAFT", cutoff)
                      .stream()
                      .map(mapper::toDomain)
                      .toList();
    }

    @Override
    @Transactional
    public void save(Order order) {
        OrderJpaEntity entity = mapper.toJpa(order);  // Aggregate → JPA entity
        jpaRepo.save(entity);
        // Pubblica Domain Events dopo il commit della transazione
        // (tipicamente con Spring ApplicationEventPublisher o Outbox Pattern)
    }

    @Override
    @Transactional
    public void remove(OrderId id) {
        jpaRepo.deleteById(id.value());
    }

    @Override
    public long countByCustomerId(CustomerId customerId) {
        return jpaRepo.countByCustomerId(customerId.value());
    }
}

// *** Application Service: usa il Repository tramite interfaccia ***
@Service
public class OrderApplicationService {
    private final OrderRepository     orderRepository;
    private final CustomerRepository  customerRepository;

    public OrderApplicationService(OrderRepository orderRepository,
                                   CustomerRepository customerRepository) {
        this.orderRepository    = orderRepository;
        this.customerRepository = customerRepository;
    }

    // Use case: conferma un ordine
    @Transactional
    public OrderId confirmOrder(ConfirmOrderCommand cmd) {
        // 1. Recupera l'Aggregate dal Repository
        Order order = orderRepository.findById(cmd.orderId())
            .orElseThrow(() -> new OrderNotFoundException(cmd.orderId()));

        // 2. Esegui il comportamento di dominio
        order.confirm();

        // 3. Salva l'Aggregate aggiornato
        orderRepository.save(order);

        return order.getId();
    }

    // Use case: recupera ordini di un cliente
    public List<OrderSummaryDto> getCustomerOrders(CustomerId customerId) {
        // Verifica che il cliente esista
        customerRepository.findById(customerId)
            .orElseThrow(() -> new CustomerNotFoundException(customerId));

        return orderRepository.findByCustomerId(customerId)
            .stream()
            .map(OrderSummaryDto::from)
            .toList();
    }
}
```

---

## Caso d'uso reale

**Contesto:** Spring Data JPA in applicazioni enterprise Java.  
`JpaRepository<T, ID>` di Spring Data è un Repository nel senso DDD — astrae CRUD e query sul database. La differenza: Spring Data espone metodi per ogni Entity, non solo per gli Aggregate Root. In un progetto DDD corretto, si crea un'interfaccia di dominio (`OrderRepository`) e si fa implementare da Spring Data tramite un adapter — così il dominio rimane indipendente da Spring.

---

## Repository vs DAO (Data Access Object)

| Aspetto | Repository (DDD) | DAO |
|---------|-----------------|-----|
| **Granularità** | Aggregate Root | Tabella/Entity |
| **Linguaggio** | Ubiquitous Language | SQL/Tabella |
| **Posizione interfaccia** | Domain Layer | Infrastructure o nessuna |
| **Scopo** | Nascondere la persistenza | Isolare il DB dal codice |
| **Metodi** | `findByCustomerId()`, `findPending()` | `findByField()`, `executeQuery()` |

---

## Best practice

1. **Un Repository per Aggregate Root** — non un Repository per ogni Entity.
2. **Interfaccia nel Domain Layer** — zero import di JPA/Spring nel dominio.
3. **Metodi con UL** — `findPendingOlderThan()` invece di `findByStatusAndCreatedAtBefore()`.
4. **Optional per lookup single** — mai ritornare `null`.
5. **Separare Read Model** — per le query di reporting usare un Query Object o CQRS, non il Repository.

---

## Anti-pattern e errori comuni

1. **Repository per ogni Entity:** `OrderLineRepository`, `AddressRepository` — le Entity interne si accedono tramite l'Aggregate Root, non direttamente.
2. **Logica di business nel Repository:** calcoli, validazioni di dominio — il Repository è solo persistenza.
3. **Dipendenza dal framework nel dominio:** `import javax.persistence.*` nel Domain Layer — rompe l'isolamento.

---

## Riferimenti

- *Domain-Driven Design* — Eric Evans, cap. 6 (Repositories)
- *Implementing Domain-Driven Design* — Vaughn Vernon, cap. 12
- Spring Data JPA — Reference Documentation

---

## Riepilogo

- Repository astrae la persistenza di un Aggregate Root
- Interfaccia nel Domain Layer, implementazione nell'Infrastructure
- I metodi usano il linguaggio del dominio (UL)
- Un Repository per Aggregate Root — non per ogni Entity
- Per le query di reporting considerare Query Object o CQRS

---

## Domande di verifica

1. Perché l'interfaccia del Repository deve stare nel Domain Layer?
2. Qual è la differenza tra Repository e DAO?
3. **(Scelta multipla)** Un `OrderLineRepository` in un sistema DDD è:
   - a) Buona pratica — granularità fine
   - b) Anti-pattern — le Entity interne si accedono tramite la Root ✓
   - c) Necessario per le performance
   - d) Standard JPA
4. Scrivi l'interfaccia `CustomerRepository` con metodi appropriati per: trovare per ID, trovare per email, trovare tutti i clienti attivi, salvare, rimuovere.

<details>
<summary>Risposte attese</summary>

1. Perché il Domain Layer deve essere indipendente dall'infrastruttura (Dependency Inversion). Se l'interfaccia fosse nell'Infrastructure Layer, il Domain Layer dovrebbe dipendere dall'Infrastructure per usarla — invertendo la dipendenza corretta. Con l'interfaccia nel Domain Layer: (1) il dominio definisce il contratto secondo le sue esigenze (metodi UL); (2) l'Application Service nel Domain Layer può dipendere dall'interfaccia; (3) l'infrastruttura implementa l'interfaccia, dipendendo dal dominio — non viceversa; (4) test unitari del dominio usano un'implementazione in-memory (Fake), senza JPA.
2. DAO (Data Access Object): pattern J2EE degli anni 2000. Astrae l'accesso a una singola tabella/Entity con operazioni CRUD generiche. Non ha concetto di Aggregate, non usa UL, l'interfaccia è tipicamente nell'infrastruttura. Repository (DDD): astrae la persistenza di un Aggregate Root nel suo insieme. Usa il linguaggio del dominio. Interfaccia nel Domain Layer. Nasconde non solo il tipo di DB ma anche la struttura della persistenza (il dominio non sa se è su un DB, su Redis, su Cassandra).
3. b)
4. `public interface CustomerRepository { Optional<Customer> findById(CustomerId id); Optional<Customer> findByEmail(Email email); List<Customer> findAllActive(); Page<Customer> findAllActive(Pageable pageable); // per grandi volumi void save(Customer customer); void remove(CustomerId id); boolean existsByEmail(Email email); // per validazione unicità }` Nota: `findByEmail` ritorna `Optional` perché l'email potrebbe non esistere. `existsByEmail` è più efficiente di `findByEmail(...).isPresent()` quando si vuole solo controllare l'esistenza.

</details>
