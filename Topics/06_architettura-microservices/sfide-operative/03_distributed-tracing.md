# Distributed Tracing

← [Observability](./02_observability.md) | [Messaging Pattern — Indice →](../../07_messaging-pattern/00_indice.md)

---

## Introduzione e motivazioni

Una singola richiesta HTTP a un'applicazione moderna può attraversare 10-15 microservizi. Se la latenza totale è 800ms, come si sa quali servizi hanno contribuito a quel tempo? Il **Distributed Tracing** risolve questo problema: propaga un **Trace ID** attraverso tutti i servizi, raccogliendo le latenze di ogni hop in una struttura ad albero chiamata **Trace**.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Trace** | L'intera storia di una singola richiesta attraverso tutti i servizi |
| **Span** | Una singola operazione nell'ambito di un trace (es. chiamata HTTP, query DB) |
| **Trace ID** | ID univoco propagato tramite HTTP headers attraverso tutti i servizi |
| **Span ID** | ID dello span corrente |
| **Parent Span ID** | ID dello span genitore — costruisce la struttura ad albero |
| **W3C Trace Context** | Standard per la propagazione del trace context tra servizi |

---

## Come funziona

```mermaid
sequenceDiagram
    participant CL as Client
    participant AG as API Gateway\n[Span A]
    participant OS as Order Service\n[Span B]
    participant PS as Payment Service\n[Span C]
    participant IS as Inventory Service\n[Span D]
    participant DB as Order DB\n[Span E]

    Note over CL,DB: TraceId: abc-123 propagato in tutti gli header

    CL->>AG: POST /checkout\n[0ms]
    AG->>OS: POST /orders\n[10ms] traceparent: 00-abc123-spanA-01
    OS->>DB: INSERT order\n[20ms]
    DB-->>OS: OK [25ms]
    OS->>PS: POST /payments [30ms]\ntraceparent: 00-abc123-spanB-01
    OS->>IS: POST /inventory [30ms]\ntraceparent: 00-abc123-spanB-01
    PS-->>OS: OK [80ms]
    IS-->>OS: OK [60ms]
    OS-->>AG: 201 Created [85ms]
    AG-->>CL: 201 Created [95ms]

    Note over CL,DB: Jaeger mostra: Total 95ms\nSpan B (Order) 75ms | Span C (Payment) 50ms | Span D (Inventory) 30ms
```

---

## Esempi di codice

```java
// *** OPENTELEMETRY — standard de facto per distributed tracing ***

// DIPENDENZA Maven
/*
<dependency>
    <groupId>io.opentelemetry.instrumentation</groupId>
    <artifactId>opentelemetry-spring-boot-starter</artifactId>
    <version>2.1.0-alpha</version>
</dependency>
*/

// CONFIGURAZIONE (application.yml) — zero-code instrumentation
/*
otel:
  service:
    name: order-service
  exporter:
    otlp:
      endpoint: http://otel-collector:4317   # OpenTelemetry Collector
  traces:
    sampler: parentbased_traceidratio
    sampler:
      arg: "0.1"   # Campiona il 10% del traffico in produzione
*/

// TRACING AUTOMATICO: Spring Cloud Gateway + WebClient propagano il traceId
// automaticamente grazie all'auto-instrumentation di OpenTelemetry.
// Per aggiungere span custom in punti critici:

@Service
public class OrderService {

    @Autowired private Tracer tracer;  // OpenTelemetry Tracer

    public Order createOrder(CreateOrderRequest request) {
        // SPAN CUSTOM: traccia l'operazione di validazione
        Span validationSpan = tracer.spanBuilder("order.validation")
            .setAttribute("customerId", request.getCustomerId())
            .setAttribute("itemCount", request.getItems().size())
            .startSpan();

        try (Scope scope = validationSpan.makeCurrent()) {
            validateOrder(request);
            validationSpan.setStatus(StatusCode.OK);
        } catch (ValidationException e) {
            // Marca lo span come errore con dettaglio
            validationSpan.setStatus(StatusCode.ERROR, e.getMessage());
            validationSpan.recordException(e);
            throw e;
        } finally {
            validationSpan.end();  // chiude sempre lo span
        }

        // SPAN AUTOMATICO: la chiamata HTTP a PaymentService è già instrumentata
        // dall'auto-instrumentation; il traceId viene propagato nell'header
        // "traceparent: 00-{traceId}-{spanId}-01"
        return processOrder(request);
    }

    // ANNOTAZIONE per span custom senza boilerplate
    @WithSpan("order.pricing.calculate")  // crea automaticamente uno span
    public Money calculateFinalPrice(
            @SpanAttribute("orderId") String orderId,
            List<OrderItem> items) {
        // Il metodo è automaticamente wrappato in uno span
        // orderId è aggiunto come attributo dello span
        return pricingEngine.calculate(items);
    }
}

// *** PROPAGAZIONE MANUALE con Kafka ***
// I messaggi Kafka non propagano automaticamente il traceId — serve farlo
// manualmente nei Kafka producer e consumer.

@Component
public class OrderEventPublisher {

    @Autowired private KafkaTemplate<String, Object> kafkaTemplate;
    @Autowired private Tracer tracer;

    public void publishOrderCreated(OrderCreatedEvent event) {
        // Inietta il trace context negli header del messaggio Kafka
        Span currentSpan = tracer.spanBuilder("kafka.publish.order-events")
            .setSpanKind(SpanKind.PRODUCER)
            .startSpan();

        try (Scope scope = currentSpan.makeCurrent()) {
            ProducerRecord<String, Object> record = new ProducerRecord<>(
                "order-events", event.getOrderId(), event);

            // Inietta il W3C traceparent header nel messaggio Kafka
            W3CTraceContextPropagator.getInstance().inject(
                Context.current(),
                record.headers(),
                (headers, key, value) -> headers.add(key, value.getBytes())
            );

            kafkaTemplate.send(record);
        } finally {
            currentSpan.end();
        }
    }
}
```

---

## Caso d'uso reale

**Contesto:** Twitter — da Zipkin a Jaeger.  
Twitter ha creato e open-sourced **Zipkin** nel 2012 per gestire il tracing del proprio sistema distribuito — il primo sistema di distributed tracing open source. Zipkin ha ispirato direttamente il design di Jaeger (Uber, 2017) e poi OpenTelemetry (CNCF, 2019). Twitter usa il tracing per: identificare le chiamate N+1 (ogni tweet che carica i follower genera 100+ span); ottimizzare la latenza della timeline (target P99 < 300ms); debugging di incident post-mortem (replay del trace dell'incident).

---

## Confronto: OpenTelemetry vs Jaeger vs Zipkin

| Aspetto | OpenTelemetry | Jaeger | Zipkin |
|---------|---------------|--------|--------|
| **Ruolo** | Standard + SDK di instrumentazione | Backend storage + UI | Backend storage + UI |
| **Vendor lock-in** | ✅ Nessuno (CNCF standard) | Medio | Medio |
| **Adozione** | ✅ Crescente, diventerà standard | Alta | Alta (legacy) |
| **Integrazione** | Produce dati per Jaeger/Zipkin/etc | Consuma dati OTLP | Consuma formato Zipkin |

---

## Best practice

1. **Sampling intelligente** — non tracciare il 100% del traffico in produzione; usare head-based sampling (10%) o tail-based sampling (campiona solo richieste lente/errate).
2. **Baggage context** — propagare informazioni contestuali (customerId, tenantId) nel baggage del trace per averle disponibili in tutti gli span senza passarle esplicitamente.
3. **Span naming consistente** — convenzione: `{verb}.{resource}` (es. `kafka.consume.order-events`, `http.post.payment`, `db.select.orders`).
4. **Trace nei log** — includere sempre il traceId nei log strutturati per correlare log e trace.
5. **Strumentare le code** — i messaggi Kafka/RabbitMQ devono propagare il traceId negli header del messaggio.

---

## Anti-pattern e errori comuni

1. **Sampling al 100% in produzione:** tracciare ogni richiesta in un sistema ad alto traffico → overhead CPU 5-10%, storage enorme, costi elevati.
2. **Span troppo granulari:** uno span per ogni istruzione → migliaia di span per trace, impossibile da leggere; uno span deve rappresentare un'operazione logica significativa.
3. **Tracing senza sampling strategy:** trace infiniti senza retention policy → lo storage Jaeger cresce indefinitamente → OOM o costi cloud eccessivi.

---

## Riferimenti

- OpenTelemetry specification — opentelemetry.io
- Dapper (Google) — "Dapper, a Large-Scale Distributed Systems Tracing Infrastructure" — Google Research 2010
- Jaeger documentation — jaegertracing.io
- *Distributed Systems Observability* — Cindy Sridharan, O'Reilly 2018 (free)

---

## Riepilogo

- Distributed Tracing: propaga un TraceID attraverso tutti i servizi per ricostruire il percorso di ogni richiesta
- Trace = insieme di Span; Span = singola operazione; i Span formano un albero di causalità
- OpenTelemetry è lo standard CNCF per instrumentazione — produce dati per Jaeger/Zipkin/Datadog
- Sampling intelligente: non tracciare il 100% — troppo overhead; 10% head-based o tail-based
- Sempre propagare il traceId nei log e negli header Kafka per correlare log e trace

---

## Domande di verifica

1. Qual è la differenza tra head-based sampling e tail-based sampling nel distributed tracing?
2. Perché è importante propagare il traceId anche nei messaggi Kafka (non solo nelle chiamate HTTP)?
3. **(Scelta multipla)** Quale header HTTP standard viene usato per la propagazione del trace context tra microservizi?
   - a) `X-Correlation-ID`
   - b) `X-Request-ID`
   - c) `traceparent` (W3C Trace Context) ✓
   - d) `X-B3-TraceId` (Zipkin B3)
4. Analisi di un trace Jaeger: un'operazione `checkout` impiega 1200ms in totale. Il trace mostra: API Gateway 5ms, Order Service 1180ms (di cui: DB insert 20ms, chiamata Payment Service 800ms, chiamata Inventory Service 850ms in parallelo). Individua i problemi e proponi soluzioni.

<details>
<summary>Risposte attese</summary>

1. **Head-based sampling** — la decisione di campionare o meno la richiesta viene presa **all'inizio** della richiesta (quando il primo span viene creato), prima di sapere l'esito. Se campionata, tutti gli span del trace vengono raccolti. Vantaggio: overhead minimo (decisione presa una sola volta). Svantaggio: campiona casualmente — potrebbe perdere richieste errate o lente che sarebbe utile analizzare. **Tail-based sampling** — la decisione di campionare viene presa **alla fine** della richiesta, quando tutti gli span sono già stati raccolti e inviati al collector. Il collector può quindi decidere di scartare i trace normali e tenere solo quelli interessanti (errori, latenza alta). Vantaggio: si campionano gli eventi interessanti (100% degli errori). Svantaggio: ogni span deve essere bufferizzato fino alla fine della richiesta — overhead di storage nel collector; più complesso da implementare. In pratica: si usa head-based sampling con un rate fisso (10%) e si aggiunge una regola "sempre campionare gli errori".
2. I messaggi Kafka non hanno un meccanismo nativo di propagazione del contesto di tracing. Se il traceId non viene propagato: (1) il consumer Kafka crea un nuovo trace dalla sua prospettiva, senza connessione al trace originale; (2) in Jaeger si vedranno due trace disconnessi: uno per la parte HTTP e uno per la parte Kafka; (3) impossibile fare root cause analysis di un problema che attraversa la boundary HTTP→Kafka→servizio consumatore. Con la propagazione del traceId negli header del messaggio Kafka: (1) il consumer riceve il traceId dell'operazione originale; (2) crea il suo span come figlio del parent span; (3) in Jaeger si vede un unico trace che attraversa HTTP + Kafka + consumer; (4) si può misurare la latenza totale dal click dell'utente alla elaborazione finale del messaggio.
3. c) — Il `traceparent` è lo standard W3C Trace Context (https://www.w3.org/TR/trace-context/). Il formato è `00-{traceId-128bit}-{parentSpanId-64bit}-{flags}`. Prima dello standard W3C, Zipkin usava B3 headers (`X-B3-TraceId`, `X-B3-SpanId`, etc.) ancora diffusi nei sistemi legacy. OpenTelemetry supporta entrambi ma promuove W3C come standard.
4. **Analisi del trace checkout (1200ms):** Problema 1 — **Payment e Inventory chiamati in sequenza**: Payment 800ms + Inventory 850ms → implicano che vengano chiamati sequenzialmente (800 + 850 = 1650ms, ma con overhead Order Service è 1180ms — suggerisce una leggera sovrapposizione ma non completa parallelizzazione). Soluzione: usare `CompletableFuture.allOf(paymentFuture, inventoryFuture)` per parallelizzare le due chiamate → latenza max(800, 850) = 850ms invece di 800+850. Problema 2 — **Payment Service lento (800ms)**: 800ms è molto alto per una chiamata interna. Verificare: il payment service sta chiamando un gateway esterno? Aggiungi span custom nel payment service per identificare quale operazione richiede 800ms. Soluzioni: circuit breaker + timeout aggressivo (500ms max), caching del payment token, async payment confirmation. Problema 3 — **Inventory Service lento (850ms)**: simile a payment. Verificare se sta facendo una query lenta su DB (aggiungi span per la query DB). Soluzioni: query optimization, index, read replica. **Risultato atteso dopo ottimizzazioni**: parallelizzando payment+inventory: 5ms (gateway) + overhead order service (30ms) + max(800, 850) = 880ms. Ottimizzando i servizi lenti: target < 400ms totali.

</details>
