# Strangler Fig Pattern

← [Decompose by Subdomain](./03_decompose-by-subdomain.md) | [Pattern Rilascio — Introduzione →](../pattern-rilascio/01_introduzione.md)

---

## Introduzione e motivazioni

Lo **Strangler Fig Pattern** (Martin Fowler, 2004) è la strategia di migrazione per sostituire un sistema legacy con un nuovo sistema, **incrementalmente** e senza downtime. Il nome si ispira alla pianta Strangler Fig: cresce attorno a un albero esistente, lo avvolge gradualmente, finché l'albero originale deperisce e la nuova pianta lo sostituisce.

Alternativa al "Big Bang Rewrite" — riscrittura totale del sistema — che è notoriamente rischiosa e spesso fallisce.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Strangler Facade** | Proxy/API Gateway davanti al legacy che intercetta il traffico |
| **Intercept & Route** | Logica di routing: traffico al legacy o al nuovo servizio |
| **Feature Parity** | Il nuovo servizio deve raggiungere la feature parity prima della dismissione |
| **Dark Launch** | Il nuovo servizio riceve traffico in shadow senza servire risposte reali |
| **Strangling** | Processo graduale di riduzione del traffico verso il legacy |

---

## Come funziona

```mermaid
sequenceDiagram
    participant C as Client
    participant F as Strangler Facade
    participant N as Nuovo Microservizio
    participant L as Legacy Monolite

    Note over F: FASE 1: 100% traffico al legacy
    C->>F: GET /api/orders/123
    F->>L: Forward 100%
    L-->>F: Risposta legacy
    F-->>C: Risposta

    Note over F: FASE 2: Canary — 10% nuovo, 90% legacy
    C->>F: GET /api/orders/123
    F->>N: Forward 10%
    N-->>F: Risposta nuovo servizio
    F-->>C: Risposta

    Note over F: FASE 3: 100% nuovo servizio
    C->>F: GET /api/orders/123
    F->>N: Forward 100%
    N-->>F: Risposta
    F-->>C: Risposta

    Note over L: Legacy dismesso
```

---

## Esempi di codice

```java
// *** Strangler Facade con Spring Cloud Gateway ***

// CONFIGURAZIONE YAML dello Strangler Facade
/*
spring:
  cloud:
    gateway:
      routes:
        # FASE 1: GET /api/orders → legacy (100%)
        - id: order-legacy
          uri: http://legacy-monolith:8080
          predicates:
            - Path=/api/orders/**
          filters:
            - name: StranglerRouter
              args:
                newServicePercentage: 0    # 0% nuovo servizio
                newServiceUri: http://order-service:8081

        # FASE 2: prodotto già migrato → 100% nuovo servizio
        - id: products-new
          uri: http://product-catalog-service:8082
          predicates:
            - Path=/api/products/**
*/

// FILTRO personalizzato per routing progressivo
@Component
public class StranglerRouterFilter implements GatewayFilter {

    private final AtomicInteger newServicePercentage;  // configurabile a runtime

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        // Routing basato su percentuale configurabile
        int percentage = newServicePercentage.get();
        boolean routeToNew = ThreadLocalRandom.current().nextInt(100) < percentage;

        String targetUri = routeToNew
            ? config.getNewServiceUri()
            : config.getLegacyUri();

        // Override dell'URI di destinazione nel routing
        ServerHttpRequest request = exchange.getRequest().mutate()
            .uri(URI.create(targetUri + exchange.getRequest().getURI().getPath()))
            .build();

        return chain.filter(exchange.mutate().request(request).build());
    }
}

// =========================================================
// IL NUOVO order-service: implementazione progressiva
// Si parte dalle operazioni più semplici (GET) e si migra poi
// le operazioni complesse (POST con side effects)
// =========================================================
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    // *** FASE 1: migra prima i GET (read-only, a basso rischio) ***
    @GetMapping("/{orderId}")
    public ResponseEntity<OrderDto> getOrder(@PathVariable String orderId) {
        return orderQueryService.findById(orderId)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }

    @GetMapping
    public Page<OrderDto> listOrders(
            @RequestParam(required = false) String customerId,
            Pageable pageable) {
        return orderQueryService.findAll(customerId, pageable);
    }

    // *** FASE 2: migra POST/PUT dopo che i GET sono stabili in produzione ***
    @PostMapping
    public ResponseEntity<OrderDto> createOrder(@Valid @RequestBody CreateOrderCommand cmd) {
        String orderId = orderCommandService.create(cmd);
        return ResponseEntity.created(URI.create("/api/orders/" + orderId)).build();
    }

    // *** FASE 3: migra le operazioni più complesse per ultime ***
    @PostMapping("/{orderId}/cancel")
    public ResponseEntity<Void> cancelOrder(
            @PathVariable String orderId,
            @Valid @RequestBody CancelOrderRequest req) {
        orderCommandService.cancel(orderId, req.getReason());
        return ResponseEntity.noContent().build();
    }
}

// =========================================================
// DARK LAUNCH: il nuovo servizio riceve il traffico in shadow
// Le risposte sono loggare e confrontate con il legacy
// Il client riceve sempre la risposta del legacy
// =========================================================
@Component
public class DarkLaunchFilter implements GatewayFilter {

    private final OrderServiceClient newOrderService;

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        if (!featureFlags.isDarkLaunchEnabled()) {
            return chain.filter(exchange);
        }

        // Chiama il nuovo servizio in shadow (fire-and-forget)
        newOrderService.shadowCall(exchange.getRequest())
            .doOnNext(shadowResponse -> compareResponses(exchange, shadowResponse))
            .doOnError(e -> log.warn("Shadow call failed: {}", e.getMessage()))
            .subscribeOn(Schedulers.boundedElastic())
            .subscribe();   // non aspetta la risposta shadow

        // Sempre la risposta del legacy al client
        return chain.filter(exchange);
    }

    private void compareResponses(ServerWebExchange original, Object shadowResponse) {
        // Logga le differenze tra legacy e nuovo servizio per debugging
        metricsService.recordResponseDiff(original.getRequest().getPath().value(),
            shadowResponse);
    }
}
```

---

## Caso d'uso reale

**Contesto:** Booking.com — migrazione da monolite Perl a microservizi.  
Booking.com aveva un monolite Perl di 15+ anni con milioni di righe di codice. La migrazione usò Strangler Fig: (1) installazione di un proxy Nginx davanti al monolite; (2) identificazione dei moduli ad alta volatilità (disponibilità hotel, prezzi) — migrati per primi; (3) routing progressivo: prima 1% al nuovo servizio, monitoraggio per 2 settimane, poi 10%, poi 50%, infine 100%; (4) dark launch per i moduli critici (booking confirmation) — traffico shadow per confrontare risposte; (5) dismissione progressiva dei moduli Perl dopo la stabilizzazione dei nuovi servizi. Il processo ha richiesto 4+ anni ma zero big-bang e zero downtime.

---

## Fasi della migrazione Strangler Fig

| Fase | Descrizione | Percentuale |
|------|-------------|-------------|
| **Facade** | Installare il proxy davanti al legacy | 100% legacy |
| **Dark Launch** | Nuovo servizio in shadow, risposte non inviate | 0% visibile |
| **Canary** | Piccola percentuale di traffico reale | 1-10% nuovo |
| **Progressive rollout** | Aumento graduale con monitoring | 10-90% nuovo |
| **Full migration** | 100% traffico al nuovo servizio | 100% nuovo |
| **Legacy decommission** | Dismissione del modulo legacy | — |

---

## Best practice

1. **Iniziare dai moduli a basso rischio** — migrare prima le operazioni di lettura (GET) e i moduli non critici.
2. **Dark launch per moduli critici** — confrontare le risposte del legacy e del nuovo servizio prima di esporre il traffico reale.
3. **Feature flags per controllo granulare** — abilitare/disabilitare il routing per specifici utenti o regioni.
4. **Monitoring comparativo** — dashboad con latency, error rate, e discrepanze di risposta legacy vs nuovo.
5. **Non decommissioning affrettato** — mantenere il legacy attivo almeno 2-4 settimane dopo il 100% del traffico al nuovo servizio.

---

## Anti-pattern e errori comuni

1. **Big Bang Rewrite:** riscrivere tutto il sistema da zero in un unico rilascio — rischio enorme, spesso fallisce (Netscape Navigator 6, HealthCare.gov v1).
2. **Strangler troppo veloce:** aumentare la percentuale senza monitoraggio adeguato → problemi in produzione scoperti tardi.
3. **Trascurare la data migration:** i dati del legacy devono essere migrati o sincronizzati con il nuovo DB — spesso il passaggio più critico.

---

## Riferimenti

- Martin Fowler, "Strangler Fig Application" — martinfowler.com (2004)
- *Building Microservices* — Sam Newman, O'Reilly 2021, cap. "Breaking Apart the Monolith"
- Paul Hammant, "Strangler Fig Application" — paulhammant.com

---

## Riepilogo

- Strangler Fig: migrazione incrementale da legacy a microservizi senza Big Bang
- Strangler Facade (proxy) come punto di intercettazione del traffico
- Dark Launch: validare il nuovo servizio in shadow prima dell'esposizione reale
- Routing progressivo: 0% → 1% → 10% → 50% → 100% con monitoring
- Evitare il Big Bang Rewrite — il fallimento è la norma, non l'eccezione

---

## Domande di verifica

1. Qual è il vantaggio principale dello Strangler Fig rispetto al Big Bang Rewrite?
2. Cos'è il "dark launch" e in quale fase della migrazione si usa?
3. **(Scelta multipla)** Il componente che intercetta il traffico e decide se instradarlo al legacy o al nuovo servizio si chiama:
   - a) Circuit Breaker
   - b) Strangler Facade ✓
   - c) Anti-Corruption Layer
   - d) Service Mesh
4. Un team deve migrare un modulo monolitico di pagamento (critico) e un modulo di gestione FAQ (non critico). In quale ordine migrerebbe i due moduli e con quale strategia per ognuno?

<details>
<summary>Risposte attese</summary>

1. Il vantaggio principale è la **gestione del rischio**. Nel Big Bang Rewrite: si lavora per mesi/anni senza feedback reale; al momento del rilascio tutto può fallire contemporaneamente; il rollback è quasi impossibile; il team lavora su due basi di codice parallele; il business non può evolvere il legacy durante la riscrittura. Con Strangler Fig: si migra una funzionalità alla volta; ogni migrazione è validata in produzione prima di procedere; il rollback è immediato (abbassare la percentuale a 0%); il legacy continua a servire il traffico durante la migrazione; si raccolgono feedback reali sull'implementazione nuova prima di procedere.
2. Il **dark launch** (o shadow deployment) è una tecnica dove il nuovo servizio riceve una copia del traffico reale (shadow traffic) ma le sue risposte vengono ignorate — il cliente riceve sempre la risposta del sistema legacy. Si usa nella **fase di validazione iniziale**, prima di esporre anche solo l'1% del traffico reale al nuovo servizio. Scopo: (1) verificare che il nuovo servizio gestisca il volume reale di traffico senza errori; (2) confrontare le risposte del legacy con quelle del nuovo servizio per trovare discrepanze (bug, dati mancanti, differenze di comportamento); (3) misurare latenza e resource usage del nuovo servizio con traffico reale prima di impattare i clienti.
3. b)
4. Ordine e strategia: **PRIMA: modulo FAQ (non critico)** — Motivazione: basso rischio, permette al team di imparare il processo di migrazione Strangler Fig su un modulo non critico. Strategia: (1) installare la Strangler Facade; (2) implementare il nuovo `faq-service` (probabilmente solo GET); (3) dark launch per 1 settimana; (4) routing progressivo 10% → 50% → 100% in 2 settimane; (5) dismissione del modulo legacy; (6) stima totale: 4-6 settimane. **DOPO: modulo pagamento (critico)** — Motivazione: il team ora ha esperienza con Strangler Fig; il modulo critico merita la massima attenzione. Strategia: (1) dark launch esteso (3-4 settimane) con confronto dettagliato delle risposte; (2) canary al 1% per 2 settimane con monitoring intensivo (error rate, latenza, discrepanze); (3) progressive rollout lento: 1% → 5% → 10% → 25% → 50% → 100%, 1 settimana per step; (4) mantenere il legacy attivo ancora 4 settimane dopo il 100%; (5) stima totale: 3-4 mesi.

</details>
