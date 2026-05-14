# Resilienza nei Microservizi

← [Saga](../database-pattern/05_saga.md) | [Observability →](./02_observability.md)

---

## Introduzione e motivazioni

In un sistema distribuito con decine di microservizi, i fallimenti parziali sono inevitabili — non sono eccezioni, sono la norma. La **resilienza** è la capacità di un sistema di continuare a funzionare in modo degradato quando alcuni componenti falliscono. I pattern di resilienza — Circuit Breaker, Retry, Bulkhead — proteggono il sistema dagli effetti a cascata dei fallimenti.

---

## Concetti chiave

| Pattern | Problema risolto |
|---------|-----------------|
| **Circuit Breaker** | Evita di chiamare un servizio già down — fail fast |
| **Retry** | Riprova le operazioni fallite per errori transitori |
| **Bulkhead** | Isola i pool di risorse — un guasto non drena tutte le risorse |
| **Timeout** | Evita di aspettare indefinitamente un servizio lento |
| **Fallback** | Risposta alternativa quando il servizio principale è down |

---

## Come funziona

```mermaid
stateDiagram-v2
    [*] --> CLOSED : Servizio ok

    CLOSED --> OPEN : errorCount > threshold\n(es. 5 errori in 10s)
    OPEN --> HALF_OPEN : afterDelay\n(es. 30 secondi)
    HALF_OPEN --> CLOSED : successCount > minRequired\n(es. 3 successi)
    HALF_OPEN --> OPEN : any failure

    note right of CLOSED: Traffico normale\nMonitoring attivo
    note right of OPEN: Fail fast\nNessuna chiamata\nal servizio
    note right of HALF_OPEN: Test probe\nAlcune richieste\npassano
```

---

## Esempi di codice

```java
// *** Circuit Breaker con Resilience4j ***

// CONFIGURAZIONE del circuit breaker
@Bean
public CircuitBreakerConfig productServiceCircuitBreakerConfig() {
    return CircuitBreakerConfig.custom()
        .slidingWindowType(SlidingWindowType.COUNT_BASED)
        .slidingWindowSize(10)                  // finestra di 10 richieste
        .failureRateThreshold(50)               // 50% di errori → OPEN
        .waitDurationInOpenState(Duration.ofSeconds(30))  // 30s in OPEN
        .permittedNumberOfCallsInHalfOpenState(3)  // 3 probe in HALF_OPEN
        .minimumNumberOfCalls(5)                // min 5 chiamate prima di valutare
        .recordExceptions(IOException.class, TimeoutException.class,
                          HttpServerErrorException.class)
        .build();
}

// SERVIZIO con Circuit Breaker + Retry + Fallback
@Service
public class ProductServiceClient {

    // Circuit Breaker: non chiama product-service se è down
    // Retry: riprova 3 volte per errori transitori
    // Fallback: risposta di default se tutto fallisce
    @CircuitBreaker(name = "productService", fallbackMethod = "getProductFallback")
    @Retry(name = "productService")
    @TimeLimiter(name = "productService")  // timeout configurato a 2s
    public CompletableFuture<ProductDto> getProduct(String productId) {
        return CompletableFuture.supplyAsync(() ->
            restTemplate.getForObject(
                "http://product-service/products/" + productId,
                ProductDto.class
            )
        );
    }

    // FALLBACK: risposta degradata quando il circuit è aperto
    public CompletableFuture<ProductDto> getProductFallback(
            String productId, Exception ex) {
        log.warn("Product service unavailable for {}: {} — using fallback",
            productId, ex.getMessage());

        // Restituisce un DTO minimale con solo l'ID e dati di default
        return CompletableFuture.completedFuture(
            ProductDto.unknown(productId)  // "Prodotto non disponibile"
        );
    }
}

// *** BULKHEAD — isola i thread pool per evitare resource exhaustion ***
@Bean
public BulkheadConfig productServiceBulkheadConfig() {
    return BulkheadConfig.custom()
        .maxConcurrentCalls(10)          // max 10 chiamate parallele a product-service
        .maxWaitDuration(Duration.ZERO)  // se pieno, fail immediately
        .build();
}

// CONFIGURAZIONE YAML per Resilience4j
/*
resilience4j:
  circuitbreaker:
    instances:
      productService:
        registerHealthIndicator: true
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 3
  retry:
    instances:
      productService:
        maxAttempts: 3
        waitDuration: 500ms
        retryExceptions:
          - java.io.IOException
          - java.util.concurrent.TimeoutException
        ignoreExceptions:
          - com.example.ProductNotFoundException   ← non retry su 404
  timelimiter:
    instances:
      productService:
        timeoutDuration: 2s
*/
```

---

## Caso d'uso reale

**Contesto:** Netflix — da Hystrix a Resilience4j.  
Netflix creò **Hystrix** (2011) — la prima libreria di circuit breaker — dopo il grande outage del 2011 dove un fallimento a cascata aveva abbattuto l'intero sistema. Hystrix introduce circuit breaker, fallback, e thread pool isolation (Bulkhead). Netflix ha poi passato a Resilience4j (più moderno, reactive-friendly) nel 2018. Ogni microservizio Netflix ha circuit breaker configurati: il `recommendation-service` down non impatta lo streaming — il fallback è "mostra i contenuti più visti"; il `search-service` down usa una cache — risultati leggermente stale ma sistema ancora funzionante.

---

## Confronto: Resilience4j vs Hystrix

| Aspetto | Resilience4j | Hystrix (deprecato) |
|---------|-------------|---------------------|
| **Modello** | Decorator funzionale | Comandi imperativo |
| **Reactive** | ✅ Supporto WebFlux | ❌ Limitato |
| **Thread model** | Semaphore o thread pool | Thread pool |
| **Manutenzione** | ✅ Attivo | ❌ Deprecato (2018) |
| **Composizione** | ✅ Multiple decorator | ❌ Singolo aspect |

---

## Best practice

1. **Configurare timeout su ogni chiamata esterna** — un servizio senza timeout può bloccare tutti i thread disponibili.
2. **Fallback significativi** — il fallback non deve essere solo un errore; deve fornire una risposta degradata utile (dati cachati, valori di default).
3. **Bulkhead per servizi non critici** — isolare il pool di risorse per i servizi non critici (es. recommendation) da quelli critici (es. authentication).
4. **Monitoring del circuit breaker** — dashboard con stato del circuit (OPEN/CLOSED/HALF_OPEN) per ogni dipendenza.
5. **Non retry su 4xx** — fare retry solo su errori di rete e 5xx; mai su 4xx (Bad Request, Not Found) — i retry non risolvono errori del client.

---

## Anti-pattern e errori comuni

1. **Retry senza circuit breaker:** retry aggressivi su un servizio già down → amplificazione del carico su un servizio in difficoltà (retry storm).
2. **Timeout infiniti:** non configurare timeout sulle chiamate HTTP → un servizio lento drena tutti i thread del servizio chiamante.
3. **Fallback che fallisce:** il metodo fallback che lancia un'altra exception → errore non gestito che bypassa tutta la logica di resilienza.

---

## Riferimenti

- Resilience4j documentation — resilience4j.readme.io
- *Release It!* — Michael Nygard, Pragmatic Programmer 2018
- Netflix Tech Blog, "Fault Tolerance in a High Volume, Distributed System" — netflixtechblog.com

---

## Riepilogo

- Circuit Breaker: fail fast quando un servizio è down — evita cascading failures
- Retry: riprova per errori transitori; mai su 4xx; usa exponential backoff
- Bulkhead: isola i pool di risorse per evitare resource exhaustion
- Timeout: obbligatorio su ogni chiamata esterna
- Fallback: risposta degradata ma utile quando il servizio primario non risponde

---

## Domande di verifica

1. Perché un Circuit Breaker allo stato OPEN è meglio di continuare a chiamare un servizio down?
2. Descrivi la differenza tra Bulkhead e Circuit Breaker in termini di problema risolto.
3. **(Scelta multipla)** Il Circuit Breaker è in stato HALF_OPEN. Le prossime 3 richieste hanno tutte successo. Qual è la transizione di stato?
   - a) Rimane HALF_OPEN
   - b) Torna a OPEN
   - c) Va a CLOSED ✓
   - d) Va a OPEN dopo altre 3 richieste
4. Il tuo `checkout-service` chiama 4 servizi: `payment-service` (critico), `inventory-service` (critico), `recommendation-service` (non critico), `loyalty-service` (non critico). Progetta la strategia di resilienza differenziata.

<details>
<summary>Risposte attese</summary>

1. Un Circuit Breaker allo stato OPEN è preferibile a continuare a chiamare perché: (1) **Fail fast** — invece di aspettare il timeout (es. 5s) per ogni richiesta, il Circuit Breaker OPEN risponde immediatamente con un errore (< 1ms); questo libera immediatamente il thread per gestire altre richieste; (2) **Evita cascading failures** — se `service-A` chiama `service-B` che è down, senza circuit breaker: tutti i thread di A aspettano il timeout di B; tutti i thread di A sono bloccati; anche A diventa down; tutti i servizi che chiamano A diventano down — effetto cascata; con il Circuit Breaker: A fail fast su B; i thread di A rimangono disponibili; A continua a servire le richieste (con fallback); il sistema degrada gracefully invece di collassare; (3) **Recupero del servizio down** — il servizio down riceve meno traffico (quello del OPEN state); può usare le risorse ridotte per recuperare invece di essere bombardato da richieste.
2. **Circuit Breaker** risolve il problema del **servizio esterno non disponibile**: monitora il tasso di errori delle chiamate a un servizio specifico; quando il tasso supera la soglia, smette di chiamare quel servizio (OPEN) per un periodo; protegge da cascading failures verso servizi downstream. **Bulkhead** risolve il problema dell'**esaurimento delle risorse locali**: isola i pool di thread (o semaphore) per diversi servizi; se le chiamate a `recommendation-service` sono tutte lente, i loro thread non "rubano" i thread disponibili per le chiamate a `payment-service`; protegge da resource exhaustion locale causata da un singolo servizio lento. In sintesi: Circuit Breaker protegge il servizio chiamato (downstream); Bulkhead protegge il servizio chiamante (upstream) dalle proprie risorse esaurite.
3. c)
4. Strategia di resilienza differenziata: **`payment-service` (critico):** Circuit Breaker: threshold alto (70% errori), finestra grande (20 richieste), recovery rapido (15s OPEN state); Retry: max 2 tentativi, 200ms delay, solo su 5xx e network errors; Timeout: 3s (i pagamenti devono essere veloci ma devo aspettare la risposta della banca); Bulkhead: pool dedicato di 20 thread; NO fallback automatico — se down, l'utente vede un errore e non può procedere al checkout. **`inventory-service` (critico):** Circuit Breaker: simile a payment; Retry: max 3 tentativi; Timeout: 2s; Fallback: controllato — mostrare "Verifica disponibilità..." invece di bloccare, tentare di nuovo tra 5 secondi. **`recommendation-service` (non critico):** Circuit Breaker: threshold basso (30% errori) — apre subito; Retry: max 1 tentativo; Timeout: 500ms (aggressivo — non voglio aspettare); Bulkhead: pool di 5 thread (isolato da quelli critici); Fallback: lista dei prodotti più venduti dalla cache → l'esperienza degrada ma il checkout non è impattato. **`loyalty-service` (non critico):** Circuit Breaker: aggressivo; Timeout: 200ms; NO Retry; Fallback: prosegui senza mostrare i punti fedeltà → feature disabilitata temporaneamente.

</details>
