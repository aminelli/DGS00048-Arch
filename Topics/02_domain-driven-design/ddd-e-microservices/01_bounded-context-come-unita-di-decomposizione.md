# DDD e Microservizi — Il Bounded Context come Unità di Decomposizione

← [Event Sourcing — Vantaggi e Complessità](../event-sourcing/02_vantaggi-e-complessita.md) | [Client/Server — Indice →](../../03_architetture-client-server/00_indice.md)

---

## Introduzione e motivazioni

I **Bounded Context** del DDD sono l'unità naturale di decomposizione per i microservizi: ogni BC diventa un microservizio (o un gruppo di microservizi correlati). Questo allineamento risolve la domanda più difficile nell'architettura a microservizi: "Dove traccio i confini del servizio?"

**Problema risolto:** La decomposizione dei microservizi senza un modello di dominio porta a servizi con confini arbitrari — troppo granulari (nano-servizi), troppo accoppiati (distributed monolith), o con modelli condivisi. Il DDD fornisce criteri basati sul business per definire confini stabili.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **1 BC = 1 Microservizio** | La regola di partenza — poi si raffina |
| **Autonomia** | Ogni servizio può essere deployato, scalato, sviluppato indipendentemente |
| **Database per servizio** | Nessun DB condiviso — ogni servizio ha il suo storage |
| **API come contratto** | Il Published Language diventa l'API REST/gRPC del servizio |
| **Team Topologies** | Un team possiede un BC/microservizio — Conway's Law |

---

## Come funziona — Mapping BC → Microservizi

```mermaid
flowchart TB
    subgraph Bounded Context = Microservizio
        OBC[Orders BC\n🛒 orders-service\nPostgreSQL]
        IBC[Inventory BC\n📦 inventory-service\nMongoDB]
        PBC[Payment BC\n💳 payment-service\nPostgreSQL]
        NBC[Notification BC\n📧 notification-service\nRedis]
        CBC[Catalog BC\n🛍️ catalog-service\nElasticsearch]
    end

    subgraph Comunicazione
        AG[API Gateway]
        KB[(Kafka\nEvent Bus)]
    end

    subgraph Client
        WEB[Web App]
        MOB[Mobile App]
    end

    WEB & MOB --> AG
    AG --> OBC & IBC & PBC & CBC
    OBC --> KB --> IBC & NBC & PBC

    style OBC fill:#fff3cd
    style IBC fill:#cce5ff
    style PBC fill:#f8d7da
    style NBC fill:#d4edda
    style CBC fill:#e2d9f3
```

---

## Esempi di codice

### Struttura di un microservizio DDD (Java/Spring Boot)

```java
// *** Struttura a package di un microservizio Orders compat DDD ***
//
// orders-service/
// ├── src/main/java/com/example/orders/
// │   ├── domain/                          ← Domain Layer (no framework)
// │   │   ├── model/
// │   │   │   ├── Order.java               ← Aggregate Root
// │   │   │   ├── OrderLine.java           ← Entity interna
// │   │   │   ├── OrderId.java             ← Value Object (Identity)
// │   │   │   ├── Money.java               ← Value Object
// │   │   │   └── OrderStatus.java         ← Enum di dominio
// │   │   ├── events/
// │   │   │   ├── OrderConfirmedEvent.java ← Domain Event
// │   │   │   └── OrderShippedEvent.java
// │   │   ├── repository/
// │   │   │   └── OrderRepository.java     ← Repository interface
// │   │   └── service/
// │   │       └── PricingDomainService.java
// │   ├── application/                     ← Application Layer
// │   │   ├── command/
// │   │   │   ├── ConfirmOrderCommand.java
// │   │   │   └── ConfirmOrderHandler.java
// │   │   └── query/
// │   │       ├── GetCustomerOrdersQuery.java
// │   │       └── GetCustomerOrdersHandler.java
// │   ├── infrastructure/                  ← Infrastructure Layer
// │   │   ├── persistence/
// │   │   │   ├── JpaOrderRepository.java  ← Repository Implementation
// │   │   │   ├── OrderJpaEntity.java      ← JPA Entity (mapping)
// │   │   │   └── OrderMapper.java
// │   │   ├── messaging/
// │   │   │   ├── KafkaOrderEventPublisher.java
// │   │   │   └── OutboxEventDispatcher.java
// │   │   └── config/
// │   │       └── PersistenceConfig.java
// │   └── interfaces/                      ← Interface Layer (API)
// │       ├── rest/
// │       │   ├── OrderController.java     ← REST Controller
// │       │   └── dto/
// │       │       ├── CreateOrderRequest.java
// │       │       └── OrderResponse.java
// │       └── events/
// │           └── PaymentReceivedHandler.java  ← ACL per eventi esterni

// *** REST Controller: interfaccia pubblica del BC ***
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {
    private final ConfirmOrderHandler confirmHandler;
    private final GetCustomerOrdersHandler ordersHandler;

    // POST /api/v1/orders/{id}/confirm
    @PostMapping("/{id}/confirm")
    @ResponseStatus(HttpStatus.OK)
    public void confirmOrder(@PathVariable String id,
                             @AuthenticationPrincipal JwtUser user) {
        confirmHandler.handle(new ConfirmOrderCommand(
            OrderId.of(id),
            UserId.of(user.getId())
        ));
    }

    // GET /api/v1/orders?customerId=xxx
    @GetMapping
    public List<OrderSummaryResponse> getCustomerOrders(
            @RequestParam String customerId) {
        return ordersHandler.handle(new GetCustomerOrdersQuery(CustomerId.of(customerId)))
            .stream()
            .map(OrderSummaryResponse::from)
            .toList();
    }
}

// *** ACL: riceve eventi da altri BC tramite Kafka ***
@Component
public class PaymentReceivedHandler {
    private final OrderApplicationService orderService;
    private final PaymentReceivedACL acl;

    // Riceve l'evento dal Payment BC
    @KafkaListener(topics = "payment.PaymentReceivedEvent", groupId = "orders-service")
    public void on(ConsumerRecord<String, String> record) {
        PaymentReceivedExternalEvent extEvent = deserialize(record.value());
        // ACL: traduce il modello Payment BC → modello Orders BC
        PaymentReceivedForOrderCommand cmd = acl.translate(extEvent);
        orderService.markPaymentReceived(cmd);
    }
}
```

---

## Caso d'uso reale

**Contesto:** Spotify — organizzazione a "Squad" e BC.  
Spotify ha allineato i team ("Squad") con i Bounded Context: il Squad Search possiede il BC Catalog (ricerca brani/artisti), il Squad Player possiede il BC Playback, il Squad Social possiede il BC Followers/Following. Ogni Squad ha autonomia completa sul proprio BC/servizio: database, deployment pipeline, tech stack. La comunicazione avviene tramite API pubbliche (OHS+PL) e Domain Event su Kafka. Questo allineamento (Conway's Law inversa) riduce la coordinazione tra team.

---

## BC → Microservizi: possibili mappature

| Situazione | Mappatura |
|-----------|-----------|
| BC con bassa complessità | 1 BC = 1 microservizio |
| BC molto grande con sub-domini distinti | 1 BC = N microservizi (decomposizione interna) |
| BC con requisiti molto simili | N BC = 1 microservizio (initially) |
| Core Domain critico | BC separato, team dedicato, deployment indipendente |

---

## Best practice

1. **Seguire i confini del BC** — non decomporsi per strato tecnico (no user-service, no email-service).
2. **Database per servizio** — nessun DB condiviso; la consistenza è eventuale tramite Domain Event.
3. **API come Published Language** — lo schema REST/gRPC è il contratto evolutivo del BC.
4. **Team ownership** — un team per BC; nessun BC gestito da più team.
5. **Evolvere gradualmente** — iniziare con confini larghi, decomporre quando la crescita lo richiede.

---

## Anti-pattern e errori comuni

1. **Distributed Monolith:** microservizi con DB condiviso o chiamate sincrone a cascata — peggio di un monolite.
2. **Decomposizione per layer tecnico:** `UserController`, `EmailService`, `DatabaseService` — non sono BC.
3. **Nano-servizi:** un servizio per ogni Entity (`OrderService`, `OrderLineService`) — overhead di rete, complessità operativa.

---

## Riferimenti

- *Building Microservices* — Sam Newman, cap. 3 (Modeling Services)
- *Team Topologies* — Skelton & Pais (Conway's Law)
- *Implementing Domain-Driven Design* — Vaughn Vernon, cap. 2

---

## Riepilogo

- Bounded Context = unità naturale di decomposizione per microservizi
- 1 BC = 1 microservizio come regola di partenza
- Database per servizio; consistenza eventuale tramite Domain Event
- Team ownership allineata al BC (Conway's Law)
- Evolvere gradualmente: iniziare largo, decomporre con la crescita

---

## Domande di verifica

1. Perché il BC del DDD è una buona base per definire i confini dei microservizi?
2. Cos'è un "Distributed Monolith" e come si evita?
3. **(Scelta multipla)** Decomporre i microservizi per strato tecnico (`UserController`, `UserRepository`) è:
   - a) Best practice per separare responsabilità
   - b) Anti-pattern — non allineato ai BC ✓
   - c) Corretto per microservizi di piccole dimensioni
   - d) Suggerito da Sam Newman
4. Un e-commerce ha i BC: Catalog, Orders, Inventory, Payment, Shipping, Notification, Auth. Quali decomporresti in microservizi separati da subito e quali potresti tenere insieme inizialmente? Motiva.

<details>
<summary>Risposte attese</summary>

1. Il BC definisce confini basati su criteri di business (Ubiquitous Language, coerenza del modello, autonomia del team) — non su criteri tecnici. I confini del BC sono stabili nel tempo: cambiano quando cambiano le regole di business, non quando cambia la tecnologia. Ogni BC ha già: modello coerente, linguaggio comune, autonomia. Questi sono esattamente i requisiti di un microservizio. Decomporsi lungo i BC evita il problema più comune: confini arbitrari che portano a servizi troppo accoppiati o troppo granulari.
2. Un Distributed Monolith è un sistema decomposto in "microservizi" che mantengono accoppiamenti forti: condivisione del database (stessa tabella acceduta da più servizi), chiamate sincrone a cascata (A chiama B che chiama C che chiama D — se uno è down, tutto fallisce), schema condiviso tra servizi. È il peggio dei due mondi: la complessità operativa dei microservizi senza i benefici di autonomia. Si evita con: database per servizio; comunicazione asincrona tramite eventi per le operazioni non critiche; API ben definite per comunicazione sincrona; nessuno schema condiviso.
3. b)
4. Separare da subito: **Payment** (integrazione esterna con gateway, team dedicato, compliance PCI-DSS), **Auth** (cross-cutting concern, usato da tutti, team sicurezza dedicato), **Notification** (bassa interdipendenza, sostituibile con SaaS, nessuna logica di business critica). Tenere insieme inizialmente: **Catalog + Inventory** (fortemente correlati nelle query di ricerca con stock; separare quando la scalabilità lo richiede — Catalog ha molte letture, Inventory molte scritture). **Orders + Shipping** (Shipping dipende fortemente dagli ordini; separare quando i requisiti di delivery diventano complessi). Alla maturità: tutti separati. Motivazione generale: iniziare con meno servizi riduce la complessità operativa; separare quando il carico, la complessità del modello, o la velocità di sviluppo del team lo richiedono.

</details>
