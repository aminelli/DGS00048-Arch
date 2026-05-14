# Decompose by Subdomain (DDD)

← [Decompose by Capability](./02_decompose-by-capability.md) | [Strangler Fig →](./04_strangler-fig.md)

---

## Introduzione e motivazioni

**Decompose by Subdomain** usa il Domain-Driven Design (DDD) come strumento per identificare i confini dei microservizi. Un **Bounded Context** DDD diventa direttamente un microservizio. Questo approccio è particolarmente efficace quando il dominio è complesso e il team ha investito in Event Storming o nella costruzione del Modello di Dominio.

---

## Concetti chiave

| Termine DDD | Corrispondenza in Microservizi |
|-------------|-------------------------------|
| **Bounded Context** | Microservizio (o cluster di microservizi correlati) |
| **Core Domain** | Servizio strategico — massimo investimento |
| **Supporting Domain** | Servizio tattico — costruito internamente |
| **Generic Domain** | Servizio commodity — buy vs build |
| **Context Map** | Mappa delle dipendenze tra microservizi |
| **Anti-Corruption Layer** | Adapter tra microservizi con modelli diversi |

---

## Come funziona

```mermaid
flowchart TB
    subgraph Event Storming Output
        E1[OrderPlaced]
        E2[PaymentProcessed]
        E3[ItemShipped]
        E4[CustomerRegistered]
    end

    subgraph Bounded Context Identification
        BC1[Order Management\nBC]
        BC2[Payment\nBC]
        BC3[Shipping\nBC]
        BC4[Customer\nBC]
    end

    subgraph Microservizi
        MS1[order-service\nCore Domain ⭐]
        MS2[payment-service\nCore Domain ⭐]
        MS3[shipping-service\nSupporting]
        MS4[customer-service\nSupporting]
        MS5[email-service\nGeneric - Sendgrid]
    end

    E1 --> BC1
    E2 --> BC2
    E3 --> BC3
    E4 --> BC4

    BC1 --> MS1
    BC2 --> MS2
    BC3 --> MS3
    BC4 --> MS4
    BC4 -.->|Generic| MS5

    style MS1 fill:#fff3cd
    style MS2 fill:#fff3cd
```

---

## Esempi di codice

```java
// *** Implementazione Bounded Context → Microservizio ***

// =========================================================
// BOUNDED CONTEXT: "Order Management" → order-service
// LINGUAGGIO UBIQUO: Order, LineItem, OrderStatus, Fulfillment
// Ogni concetto ha il suo significato specifico in questo BC
// =========================================================

// L'Order nel BC "Order Management" contiene:
// - Lo stato del ciclo di vita (PLACED → CONFIRMED → FULFILLED → DELIVERED)
// - Le righe ordine con prezzi al momento dell'ordine (snapshot)
// NON contiene: descrizione prodotto (→ product-service), metodo di pagamento (→ payment-service)
@Entity
@Table(name = "orders")
public class Order {

    @Id
    private String orderId;           // identificatore nel BC

    @Enumerated(EnumType.STRING)
    private OrderStatus status;       // PLACED, CONFIRMED, FULFILLED, DELIVERED, CANCELLED

    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
    private List<LineItem> lineItems; // snapshot: productId + priceAtOrderTime

    private String customerId;        // riferimento al Customer BC — solo l'ID, non l'oggetto
    private Instant placedAt;
    private Money   totalAmount;

    // Comportamento del dominio — non solo getter/setter
    public void confirm() {
        if (this.status != OrderStatus.PLACED)
            throw new InvalidOrderStateException("Cannot confirm order in status: " + status);
        this.status = OrderStatus.CONFIRMED;
        // Pubblica l'evento di dominio — verrà processato dal framework
        registerEvent(new OrderConfirmedEvent(this.orderId, this.customerId, this.totalAmount));
    }

    public void cancel(String reason) {
        if (EnumSet.of(OrderStatus.FULFILLED, OrderStatus.DELIVERED).contains(this.status))
            throw new InvalidOrderStateException("Cannot cancel order in status: " + status);
        this.status = OrderStatus.CANCELLED;
        registerEvent(new OrderCancelledEvent(this.orderId, reason));
    }
}

// =========================================================
// ANTI-CORRUPTION LAYER (ACL)
// Il Customer nel BC "Order Management" ha un modello DIVERSO
// dal Customer nel BC "Customer Management"
// L'ACL traduce tra i due modelli
// =========================================================

// Modello Customer nel BC Order Management (solo ciò che serve)
public record OrderCustomer(
    String customerId,
    String fullName,
    String email,
    ShippingAddress defaultShippingAddress
) {}

// ACL: adatta il Customer del customer-service al modello locale
@Component
public class CustomerServiceAdapter implements CustomerRepository {

    private final CustomerServiceClient externalClient; // cliente HTTP verso customer-service

    @Override
    public OrderCustomer findById(String customerId) {
        // Chiama il customer-service via REST
        CustomerServiceResponse ext = externalClient.getCustomer(customerId);

        // Traduzione dal modello esterno al modello locale (ACL)
        return new OrderCustomer(
            ext.getId(),
            ext.getFirstName() + " " + ext.getLastName(),  // join dei campi
            ext.getContactInfo().getPrimaryEmail(),          // naviga il grafo esterno
            AddressMapper.toShipping(ext.getAddresses()      // trasforma l'indirizzo
                .stream()
                .filter(CustomerAddress::isDefault)
                .findFirst()
                .orElseThrow())
        );
    }
}

// =========================================================
// CONTEXT MAP: relazione tra Order BC e Payment BC
// Tipo: Customer-Supplier (Order è downstream, Payment è upstream)
// Pattern: Conformist — Order si adatta al modello di Payment
// =========================================================
@EventListener
public class PaymentEventHandler {

    @TransactionalEventListener
    public void handlePaymentProcessed(PaymentProcessedIntegrationEvent event) {
        // event.getOrderId() è l'ID condiviso tra i due BC
        Order order = orderRepository.findById(event.getOrderId())
            .orElseThrow(() -> new OrderNotFoundException(event.getOrderId()));

        // L'ordine risponde all'evento del Payment BC
        order.confirm();
        orderRepository.save(order);
    }
}
```

---

## Caso d'uso reale

**Contesto:** Airbnb — DDD-based decomposition.  
Airbnb ha usato Event Storming per identificare i Bounded Context della piattaforma. Core Domain: `Listing` (annuncio alloggio — il cuore del business), `Booking` (prenotazione — il processo critico), `Payment` (raccolta e distribuzione pagamenti). Supporting: `Review`, `Messaging`, `Search`. Generic: `Notifications` (SendGrid), `Maps` (Google Maps API). Il `Booking` BC è il più complesso: gestisce availability check, instant book, request-to-book, cancellation policy — ha il proprio DB con regole di consistency forte. Il `Search` è separato: usa ElasticSearch con dati denormalizzati sincronizzati via eventi da `Listing` e `Booking`.

---

## Confronto Core / Supporting / Generic

| Tipo | Investimento | Strategia | Esempio |
|------|-------------|-----------|---------|
| **Core Domain** | Massimo | Build internamente, team senior | Order Processing, Recommendation |
| **Supporting Domain** | Medio | Build internamente (non strategico) | User Management, Notifications |
| **Generic Domain** | Minimo | Buy (SaaS) o Open Source | Email (SendGrid), Maps (Google), Auth (Auth0) |

---

## Best practice

1. **Event Storming prima della decomposizione** — scoprire i Bounded Context tramite workshop collaborativi con domain expert.
2. **Core Domain first** — investire le risorse migliori nel Core Domain; usare SaaS per i Generic Domain.
3. **ACL per ogni integrazione tra BC** — evitare che il modello di un BC "contamini" un altro.
4. **Linguaggio ubiquo nel codice** — i nomi delle classi devono riflettere il vocabolario del BC.
5. **Context Map documentata** — mantenere aggiornata la mappa delle relazioni tra BC (customer-supplier, shared kernel, conformist).

---

## Anti-pattern e errori comuni

1. **Shared Kernel abusato:** due BC che condividono troppo codice → accoppiamento nascosto, deploy non più indipendenti.
2. **Mancanza di ACL:** il modello `Customer` del customer-service usato direttamente nell'order-service → le modifiche al customer-service rompono l'order-service.
3. **Core Domain trattato come Generic:** esternalizzare il cuore del business a un SaaS → perdita del vantaggio competitivo.

---

## Riferimenti

- *Domain-Driven Design* — Eric Evans, Addison-Wesley 2003
- *Implementing Domain-Driven Design* — Vaughn Vernon, Addison-Wesley 2013
- *Building Microservices* — Sam Newman, O'Reilly 2021

---

## Riepilogo

- Bounded Context DDD → confine naturale del microservizio
- Core Domain: investimento massimo; Generic: compra o usa SaaS
- Anti-Corruption Layer: traduce tra modelli di BC diversi
- Event Storming: strumento collaborativo per scoprire i BC
- Context Map: documenta le relazioni tra microservizi

---

## Domande di verifica

1. Perché il Bounded Context DDD è un buon candidato per i confini di un microservizio?
2. Cos'è un Anti-Corruption Layer e quando è necessario?
3. **(Scelta multipla)** Un sistema di e-commerce deve decidere se costruire internamente o comprare un SaaS per: sistema di raccomandazione prodotti basato su ML. Questa è:
   - a) Generic Domain → compra SaaS
   - b) Supporting Domain → costruisci internamente
   - c) Core Domain → costruisci internamente con team senior ✓
   - d) Non è un dominio
4. Identifica il tipo di relazione nella Context Map (customer-supplier, partnership, conformist, ACL) tra `order-service` e `payment-service` in un sistema dove l'order-service chiama il payment-service per processare il pagamento e si adatta al modello di risposta del payment-service.

<details>
<summary>Risposte attese</summary>

1. Il Bounded Context è un buon candidato per i confini di un microservizio perché: (1) **Linguaggio ubiquo coeso:** all'interno di un BC tutti i concetti hanno un significato preciso e condiviso → il codice del servizio riflette direttamente il dominio; (2) **Autonomia semantica:** il modello di dominio di un BC è autocontenuto → il microservizio non ha dipendenze strutturali sul modello di altri servizi; (3) **Team alignment:** un BC è già il "contesto di lavoro" di un team di sviluppo → Conway's Law rispettata naturalmente; (4) **Confini di consistenza:** all'interno di un BC si mantiene la consistenza forte; tra BC si accetta la consistenza eventuale → allineamento con i pattern di distribuzione dei dati in microservizi.
2. Un **Anti-Corruption Layer (ACL)** è un adapter che traduce il modello esterno di un BC nel modello locale di un altro BC. È necessario quando: (1) due servizi hanno modelli semanticamente diversi per lo stesso concetto (es. "Customer" in Order BC e in Payment BC hanno attributi diversi); (2) si integra con un sistema esterno (legacy, SaaS) con un modello molto diverso dal dominio interno; (3) si vuole proteggere il modello interno da cambiamenti nel modello esterno — l'ACL isola le modifiche. Senza ACL: il modello esterno "contamina" il modello interno, creando dipendenze implicite e rendendo difficile l'evoluzione indipendente.
3. c) — Il sistema di raccomandazione è il Core Domain di un e-commerce moderno: le raccomandazioni personalizzate sono un vantaggio competitivo diretto (aumentano il conversion rate). Esternalizzarlo a un SaaS generico significherebbe usare lo stesso algoritmo dei competitor. Amazon, Netflix, Spotify costruiscono internamente i loro sistemi di raccomandazione proprio per questo motivo.
4. La relazione è **Customer-Supplier con Conformist**. Spiegazione: `payment-service` è l'**upstream** (Supplier) — definisce il proprio modello API indipendentemente dall'order-service; `order-service` è il **downstream** (Customer) — chiama payment-service e si adatta al suo modello. Il pattern **Conformist** indica che l'order-service non cerca di negoziare il modello con il payment-service, né usa un ACL per tradurre — si conforma direttamente al modello del payment-service. Un ACL sarebbe appropriato se i modelli fossero molto distanti o se si volesse proteggere l'order-service da futuri cambiamenti del payment-service. La Context Map documenta: `order-service [D,CF] ← [U] payment-service` (D=downstream, CF=conformist, U=upstream).

</details>
