# Observability nei Microservizi

← [Resilienza](./01_resilienza.md) | [Distributed Tracing →](./03_distributed-tracing.md)

---

## Introduzione e motivazioni

In un'architettura monolitica, il debug è semplice: una sola applicazione, un solo log file, un singolo stack trace. In un sistema con 50 microservizi, una singola richiesta attraversa 10-15 servizi. Quando qualcosa va storto, come si trova il problema? L'**Observability** è la capacità di capire lo stato interno di un sistema distribuito osservando i suoi output esterni: **Logs**, **Metrics**, e **Traces** (i "tre pilastri").

---

## Concetti chiave

| Pilastro | Strumento tipico | Risponde a |
|---------|-----------------|-----------|
| **Logs** | ELK Stack, Loki | "Cosa è successo?" |
| **Metrics** | Prometheus + Grafana | "Come sta il sistema?" |
| **Traces** | Jaeger, Zipkin, OpenTelemetry | "Dove si trova il collo di bottiglia?" |
| **Alerting** | Alertmanager, PagerDuty | "Quando agire?" |

---

## Come funziona

```mermaid
flowchart LR
    subgraph Servizi
        S1[Order Service]
        S2[Payment Service]
        S3[Inventory Service]
    end

    subgraph Raccolta
        OC[OpenTelemetry\nCollector]
    end

    subgraph Storage & Visualization
        PR[Prometheus\nMetrics]
        JA[Jaeger\nTraces]
        LK[Loki\nLogs]
        GR[Grafana\nDashboard]
        AM[Alertmanager\nAlerting]
    end

    S1 -->|metrics + traces + logs| OC
    S2 -->|metrics + traces + logs| OC
    S3 -->|metrics + traces + logs| OC

    OC -->|metrics scrape| PR
    OC -->|spans| JA
    OC -->|log lines| LK

    PR --> GR
    JA --> GR
    LK --> GR
    PR --> AM
    AM -->|PagerDuty / Slack| DEV[Team]
```

---

## Esempi di codice

```java
// *** STRUCTURED LOGGING — log in formato JSON per ELK/Loki ***

// CONFIGURAZIONE logback (logback-spring.xml)
/*
<appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
  <encoder class="net.logstash.logback.encoder.LogstashEncoder">
    <customFields>{"service":"order-service","version":"2.1.0","env":"prod"}</customFields>
  </encoder>
</appender>
*/

// LOG STRUTTURATO con MDC (Mapped Diagnostic Context) — correlation ID automatico
@Component
public class OrderService {

    private static final Logger log = LoggerFactory.getLogger(OrderService.class);

    @Autowired private MetricsService metricsService;

    public Order createOrder(CreateOrderRequest request) {
        // Aggiunge il correlation ID al thread-local MDC — incluso in tutti i log
        String correlationId = MDC.get("traceId");  // impostato dal tracing filter

        log.info("Creating order",
            StructuredArguments.keyValue("customerId", request.getCustomerId()),
            StructuredArguments.keyValue("itemCount", request.getItems().size()),
            StructuredArguments.keyValue("totalAmount", request.getTotalAmount())
        );
        // Output JSON: {"level":"INFO","service":"order-service","traceId":"abc123",
        //              "customerId":"cust-42","itemCount":3,"totalAmount":149.99,...}

        long startTime = System.currentTimeMillis();
        try {
            Order order = processOrder(request);

            long duration = System.currentTimeMillis() - startTime;
            // METRIC: registra la latenza di creazione ordine
            metricsService.recordOrderCreationTime(duration);
            metricsService.incrementOrdersCreated(order.getStatus());

            log.info("Order created successfully",
                StructuredArguments.keyValue("orderId", order.getId()),
                StructuredArguments.keyValue("durationMs", duration)
            );

            return order;
        } catch (Exception e) {
            // LOG dell'errore con context completo
            log.error("Order creation failed",
                StructuredArguments.keyValue("customerId", request.getCustomerId()),
                StructuredArguments.keyValue("error", e.getMessage()),
                e
            );
            metricsService.incrementOrderErrors("creation_failed");
            throw e;
        }
    }
}

// *** METRICS con Micrometer + Prometheus ***

@Component
public class MetricsService {

    private final Counter ordersCreated;
    private final Counter orderErrors;
    private final Timer   orderCreationTimer;
    private final Gauge   activeOrders;

    public MetricsService(MeterRegistry registry,
                          OrderRepository orderRepository) {
        // COUNTER: totale ordini creati, con tag per status
        this.ordersCreated = Counter.builder("orders.created.total")
            .description("Numero totale di ordini creati")
            .tag("service", "order-service")
            .register(registry);

        // COUNTER: errori di creazione ordine
        this.orderErrors = Counter.builder("orders.errors.total")
            .description("Errori nella gestione degli ordini")
            .register(registry);

        // TIMER: latenza di creazione ordine (includerà P50, P95, P99)
        this.orderCreationTimer = Timer.builder("orders.creation.duration")
            .description("Latenza creazione ordine in millisecondi")
            .publishPercentiles(0.5, 0.95, 0.99)
            .register(registry);

        // GAUGE: numero ordini attivi (calcolato dinamicamente)
        this.activeOrders = Gauge.builder("orders.active",
                orderRepository, OrderRepository::countActive)
            .description("Ordini in stato PENDING o PROCESSING")
            .register(registry);
    }

    public void recordOrderCreationTime(long durationMs) {
        orderCreationTimer.record(durationMs, TimeUnit.MILLISECONDS);
    }

    public void incrementOrdersCreated(String status) {
        ordersCreated.increment(1.0);
    }

    public void incrementOrderErrors(String reason) {
        orderErrors.increment(1.0);
    }
}

// PROMETHEUS ALERT RULE (alert.rules.yml):
/*
groups:
  - name: order-service
    rules:
      - alert: HighOrderErrorRate
        expr: rate(orders_errors_total[5m]) > 0.05
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Order error rate above 5%"
          description: "Order service error rate is {{ $value | humanizePercentage }}"
*/
```

---

## Caso d'uso reale

**Contesto:** Uber — Observability Platform con M3 e Jaeger.  
Uber gestisce migliaia di microservizi. La loro stack di observability è open source: **M3** (time-series database per metrics, ora usato da altri), **Jaeger** (distributed tracing, nato internamente e poi open-sourced nel 2017), e log aggregati in ELK. Uber ha progettato Jaeger dopo che Zipkin non scalava alla loro dimensione. Il loro SRE team usa dashboard Grafana con SLI/SLO definiti su ogni servizio: latenza P99 < 100ms, error rate < 0.1%. Qualsiasi violazione genera alert in PagerDuty e assegna automaticamente all'on-call engineer.

---

## Confronto: Prometheus + Grafana vs Datadog

| Aspetto | Prometheus + Grafana | Datadog |
|---------|---------------------|---------|
| **Costo** | Open source (infra cost) | Pay per host/metric |
| **Setup** | Alto (self-managed) | Basso (SaaS) |
| **Query language** | PromQL (potente) | Datadog Query Language |
| **AI/ML insights** | Limitato | ✅ Watchdog anomaly detection |
| **Ideal for** | Team con esperienza DevOps | Team che vuole speed to value |

---

## Best practice

1. **Log strutturati sempre** — log in JSON con campi fissi (`traceId`, `service`, `level`, `timestamp`); mai log in formato stringa libera nei microservizi.
2. **Golden Signals** — monitorare i 4 golden signals di Google SRE: Latency, Traffic, Errors, Saturation.
3. **SLI/SLO espliciti** — ogni servizio deve avere SLI (Service Level Indicator) e SLO (Service Level Objective) definiti e misurati.
4. **Alert su symptoms, non causes** — alertare quando la latenza P99 > 500ms (symptom), non quando la CPU > 80% (cause).
5. **Cardinality delle metrics** — non usare userId o orderId come tag Prometheus (cardinalità illimitata → OOM del Prometheus server).

---

## Anti-pattern e errori comuni

1. **Log senza struttura:** log in formato stringa (`log.info("Order " + orderId + " created")`) → impossibile fare query su ELK, impossibile correlare con il traceId.
2. **Alert su tutto:** configurare centinaia di alert su ogni metrica possibile → alert fatigue; il team ignora gli alert; outage reali non vengono notati.
3. **Metriche senza contesto:** registrare solo contatori senza tag → impossibile capire quale customer, servizio o endpoint sta causando il problema.

---

## Riferimenti

- *Site Reliability Engineering* — Google SRE Book (free online) — sre.google/sre-book
- Prometheus documentation — prometheus.io
- Grafana documentation — grafana.com/docs
- *Observability Engineering* — Charity Majors, Liz Fong-Jones, O'Reilly 2022

---

## Riepilogo

- I tre pilastri dell'Observability: Logs (cosa è successo), Metrics (come sta il sistema), Traces (dove è il collo di bottiglia)
- Log strutturati in JSON con traceId per correlare tra servizi
- Micrometer/Prometheus per metrics; alert su symptoms, non causes
- Golden Signals: Latency, Traffic, Errors, Saturation
- SLI/SLO espliciti per ogni servizio critico

---

## Domande di verifica

1. Qual è la differenza tra Monitoring e Observability? Perché il Monitoring tradizionale non è sufficiente per i microservizi?
2. Perché non si deve usare `userId` o `orderId` come tag di una metrica Prometheus?
3. **(Scelta multipla)** Quale metrica appartiene ai Google SRE Golden Signals?
   - a) CPU utilization
   - b) Disk I/O
   - c) Error rate ✓
   - d) JVM heap usage
4. Hai un servizio con questi log: `"Processing order"`, `"Order done: orderId=123"`, `"Error: null pointer"`. Riscrivi questi tre log in formato strutturato con tutti i campi necessari per una buona observability.

<details>
<summary>Risposte attese</summary>

1. **Monitoring** tradizionale significa: definire in anticipo le metriche da osservare (CPU, RAM, response time), creare dashboard e alert su quelle metriche. È basato su "sapere già cosa potrebbe andare storto". **Observability** è la proprietà di un sistema di permettere di rispondere a qualsiasi domanda sul suo stato interno osservando gli output — anche domande che non avevi previsto al momento della costruzione. Non è sufficiente per i microservizi perché: (1) con 50 servizi, gli stati di failure possibili sono $50 \times 49/2 = 1225$ combinazioni — impossibile anticiparle tutte; (2) una query può attraversare 15 servizi; con il Monitoring si sa che "il service X è lento" ma non si sa quale specifico path di richiesta è impattato; (3) i failure modes emergenti sono causati dall'interazione tra servizi — non prevedibili monitorando ogni servizio singolarmente. L'Observability richiede: logs strutturati (query adhoc), distributed tracing (seguire una richiesta), metrics (trend e alert).
2. Non si deve usare `userId` o `orderId` come tag Prometheus per il problema della **cardinalità**. Prometheus mantiene in memoria una time series per ogni combinazione unica di tag. Se si usa `userId` come tag e si hanno 1 milione di utenti → 1 milione di time series per ogni metrica → OOM (Out of Memory) del server Prometheus. Prometheus è progettato per tag con bassa cardinalità: `service` (10-50 valori), `endpoint` (10-100 valori), `status_code` (5-10 valori). Per analisi per-utente o per-ordine, si usano i **logs** strutturati (ELK/Loki) che sono progettati per questo tipo di query.
3. c) — I 4 Golden Signals di Google SRE sono: Latency (latenza delle richieste), Traffic (volumetria — req/sec), Errors (tasso di errori), Saturation (saturazione delle risorse — CPU, memoria, disk queue). CPU utilization e disk I/O sono cause potenziali, non sintomi diretti di un problema utente. JVM heap è un'implementazione detail, non un symptom.
4. Log strutturati corretti:

```json
// "Processing order"
{
  "level": "INFO",
  "timestamp": "2024-01-15T10:30:45.123Z",
  "service": "order-service",
  "version": "2.1.0",
  "traceId": "abc123def456",
  "spanId": "789xyz",
  "message": "Processing order",
  "customerId": "cust-42",
  "orderId": "order-789",
  "totalAmount": 149.99,
  "itemCount": 3
}

// "Order done: orderId=123"
{
  "level": "INFO",
  "timestamp": "2024-01-15T10:30:45.456Z",
  "service": "order-service",
  "traceId": "abc123def456",
  "message": "Order processed successfully",
  "orderId": "order-789",
  "durationMs": 333,
  "status": "CONFIRMED"
}

// "Error: null pointer"
{
  "level": "ERROR",
  "timestamp": "2024-01-15T10:30:46.100Z",
  "service": "order-service",
  "traceId": "abc123def456",
  "message": "Failed to process order — NullPointerException",
  "orderId": "order-790",
  "customerId": "cust-55",
  "errorType": "NullPointerException",
  "errorLocation": "OrderService.validateItems:142",
  "stackTrace": "..."
}
```

Note chiave: (1) sempre traceId per correlare con altri servizi; (2) sempre orderId e customerId per filtrare su ELK; (3) messaggio descrittivo, non il tipo di eccezione; (4) durationMs per analisi performance; (5) stackTrace solo sugli ERROR.

</details>
