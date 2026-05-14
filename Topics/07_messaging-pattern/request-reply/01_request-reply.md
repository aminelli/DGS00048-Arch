# Request-Reply

← [Event Message](../event-message/01_event-message.md) | [Message Filter →](../message-filter/01_message-filter.md)

---

## Introduzione e motivazioni

Il pattern **Request-Reply** implementa una comunicazione sincrona (dal punto di vista del chiamante) usando un'infrastruttura di messaging asincrona. Il sender invia una richiesta e **aspetta la risposta** su un canale dedicato, identificando la risposta corretta tramite un **Correlation ID**. È utile quando il chiamante ha bisogno del risultato prima di proseguire, ma si vuole comunque il disaccoppiamento del messaging.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Request Channel** | Canale su cui il sender invia la richiesta |
| **Reply Channel** | Canale su cui il receiver invia la risposta |
| **Correlation ID** | ID che abbina la risposta alla richiesta originale |
| **Return Address** | Indica al receiver su quale canale rispondere |
| **Timeout** | Limite di attesa — la risposta può non arrivare |

---

## Come funziona

```mermaid
sequenceDiagram
    participant S as Sender\nOrder Service
    participant RC as Request Channel\nvalidation-requests
    participant R as Receiver\nValidation Service
    participant SC as Reply Channel\nvalidation-replies

    S->>S: genera correlationId = "req-abc"
    S->>RC: ValidationRequest\n{correlationId: "req-abc"\nreplyTo: "validation-replies"\norderId: "ord-123"\ncustomerId: "cust-42"}
    S->>S: registra CompletableFuture\nattendendo correlationId "req-abc"

    R->>RC: legge ValidationRequest
    R->>R: valida ordine
    R->>SC: ValidationResponse\n{correlationId: "req-abc"\nvalid: true\nreason: null}

    S->>SC: legge risposta (consumer continuo)
    S->>S: trova CompletableFuture per "req-abc"\n→ .complete(ValidationResponse)
    S->>S: prosegue con l'elaborazione
```

---

## Esempi di codice

```java
// *** REQUEST-REPLY con Kafka e CompletableFuture ***

// TRACKER: tiene traccia delle richieste in attesa di risposta
@Component
public class ReplyCorrelationTracker {

    // Map<correlationId, CompletableFuture della risposta>
    private final ConcurrentHashMap<String, CompletableFuture<Object>> pending =
        new ConcurrentHashMap<>();

    // Registra una nuova richiesta in attesa — restituisce il Future per la risposta
    @SuppressWarnings("unchecked")
    public <T> CompletableFuture<T> register(String correlationId) {
        CompletableFuture<T> future = new CompletableFuture<>();
        pending.put(correlationId, (CompletableFuture<Object>) future);
        return future;
    }

    // Completa il Future quando arriva la risposta
    @SuppressWarnings("unchecked")
    public <T> boolean complete(String correlationId, T response) {
        CompletableFuture<Object> future = pending.remove(correlationId);
        if (future != null) {
            future.complete(response);
            return true;
        }
        return false;  // risposta arrivata dopo il timeout — future già rimosso
    }

    // Pulizia periodica dei Future scaduti (anti memory leak)
    @Scheduled(fixedDelay = 30_000)
    public void cleanupExpired() {
        pending.entrySet().removeIf(e -> e.getValue().isDone());
    }
}

// SENDER — invia la richiesta e aspetta la risposta
@Service
public class OrderValidationClient {

    @Autowired private KafkaTemplate<String, ValidationRequest> requestTemplate;
    @Autowired private ReplyCorrelationTracker                  tracker;

    private static final String REQUEST_TOPIC = "validation-requests";
    private static final String REPLY_TOPIC   = "validation-replies";

    public ValidationResult validateOrder(String orderId, String customerId) {
        String correlationId = UUID.randomUUID().toString();

        // 1. Registra l'attesa PRIMA di inviare (evita race condition)
        CompletableFuture<ValidationResult> replyFuture =
            tracker.register(correlationId);

        // 2. Invia la richiesta con replyTo e correlationId
        requestTemplate.send(REQUEST_TOPIC, new ValidationRequest(
            correlationId, REPLY_TOPIC, orderId, customerId, Instant.now()
        ));

        // 3. Aspetta la risposta con timeout
        try {
            return replyFuture.get(5, TimeUnit.SECONDS);
        } catch (TimeoutException e) {
            tracker.complete(correlationId, null);  // cleanup
            throw new ValidationTimeoutException("Validation timed out after 5s");
        } catch (Exception e) {
            throw new ValidationException("Validation failed: " + e.getMessage());
        }
    }

    // 4. Consumer delle risposte — listener continuo
    @KafkaListener(topics = REPLY_TOPIC, groupId = "order-service-replies")
    public void onValidationReply(ValidationResult result) {
        // Abbina la risposta al Future in attesa tramite correlationId
        boolean matched = tracker.complete(result.correlationId(), result);
        if (!matched) {
            log.warn("Received late reply for correlationId {} — already timed out",
                result.correlationId());
        }
    }
}

// RECEIVER — processa la richiesta e invia la risposta
@Component
public class ValidationService {

    @Autowired private KafkaTemplate<String, ValidationResult> replyTemplate;
    @Autowired private CustomerRepository customerRepository;

    @KafkaListener(topics = "validation-requests", groupId = "validation-service")
    public void handleValidationRequest(ValidationRequest request) {
        // Esegue la validazione
        boolean customerExists = customerRepository.existsById(request.customerId());
        boolean hasValidAddress = customerRepository.hasValidShippingAddress(
            request.customerId());

        ValidationResult result = new ValidationResult(
            request.correlationId(),  // OBBLIGATORIO per abbinare al sender
            customerExists && hasValidAddress,
            customerExists ? null : "Customer not found",
            Instant.now()
        );

        // Invia la risposta al canale specificato nel replyTo
        replyTemplate.send(request.replyTo(), result);
    }
}
```

---

## Caso d'uso reale

**Contesto:** Netflix — Request-Reply per l'autenticazione in tempo reale.  
Netflix usa Request-Reply quando il servizio di streaming deve verificare in real-time se l'utente ha il diritto di vedere un contenuto (DRM check): la richiesta va all'auth service; il sender aspetta la risposta (max 500ms) prima di avviare lo streaming; il pattern è su messaging (non HTTP) perché il message broker garantisce persistence — se l'auth service è momentaneamente down, la richiesta attende nel broker invece di fallire immediatamente; il timeout di 500ms è aggressivo — se scade, il sistema usa una risposta cachata (fail-open per UX).

---

## Confronto: Request-Reply su Messaging vs HTTP REST

| Aspetto | Request-Reply (Messaging) | HTTP REST |
|---------|--------------------------|-----------|
| **Coupling** | Basso (via broker) | Alto (URL hardcoded) |
| **Resilienza** | Alta (broker bufferizza) | Bassa (fail fast) |
| **Latenza** | Alta (2x broker latency) | Bassa |
| **Complessità** | Alta | Bassa |
| **Ideal for** | Sistemi già su broker, resilienza critica | API interne, latenza bassa |

---

## Best practice

1. **Registrare il Future PRIMA di inviare la richiesta** — evita la race condition dove la risposta arriva prima che il Future sia registrato.
2. **Timeout sempre** — il receiver potrebbe non rispondere mai; un Future senza timeout causa memory leak.
3. **Pulizia dei Future scaduti** — rimuovere periodicamente i Future che non hanno ricevuto risposta per evitare memory leak.
4. **Reply topic per servizio** — ogni sender deve avere il proprio reply topic (o correlation group) per non ricevere le risposte di altri servizi.
5. **Considerare HTTP** — se la latenza è critica e non si ha bisogno di buffering, HTTP è più semplice e appropriato.

---

## Anti-pattern e errori comuni

1. **Future senza timeout:** il sender aspetta indefinitamente → memory leak e thread blocked.
2. **Shared reply topic tra servizi diversi:** due servizi A e B entrambi sul topic `replies` → A riceve le risposte di B e viceversa.
3. **Usare Request-Reply dove un evento è sufficiente:** se il sender non ha bisogno della risposta per proseguire, usare un evento → Request-Reply aggiunge complessità inutile.

---

## Riferimenti

- *Enterprise Integration Patterns* — Gregor Hohpe, Bobby Woolf, "Request-Reply"
- Spring Kafka ReplyingKafkaTemplate — docs.spring.io/spring-kafka
- *Designing Distributed Systems* — Brendan Burns, O'Reilly 2018

---

## Riepilogo

- Request-Reply: comunicazione sincrona (logica) su infrastruttura asincrona (messaging)
- Correlation ID obbligatorio per abbinare risposta alla richiesta
- Timeout obbligatorio — il receiver potrebbe non rispondere mai
- Registrare il Future PRIMA di inviare per evitare race condition
- Preferire HTTP REST se la latenza è critica e non si ha bisogno di resilienza del broker

---

## Domande di verifica

1. Perché il Future deve essere registrato PRIMA di inviare la richiesta e non dopo?
2. Quali sono i rischi di un reply topic condiviso tra servizi diversi?
3. **(Scelta multipla)** Dopo quanto tempo si dovrebbe considerare come timeout per un Request-Reply su messaging rispetto a HTTP REST?
   - a) Uguale al timeout HTTP — non c'è differenza
   - b) Più breve — il messaging è più veloce dell'HTTP
   - c) Più lungo — il messaging ha più latenza (2x broker round-trip) ✓
   - d) Non serve timeout sul messaging
4. Il team propone di sostituire tutte le chiamate HTTP REST tra microservizi con il pattern Request-Reply su Kafka. Valuta questa proposta: quando è una buona idea e quando non lo è?

<details>
<summary>Risposte attese</summary>

1. **Race condition senza pre-registrazione**: (1) il sender invia la richiesta; (2) il receiver è velocissimo e invia la risposta prima che il sender abbia registrato il Future; (3) il reply consumer riceve la risposta, cerca il Future per quel correlationId → non trovato (non ancora registrato) → risposta scartata; (4) il sender registra il Future → aspetta indefinitamente una risposta che non arriverà mai → timeout. **Con pre-registrazione**: (1) il sender registra il Future per il correlationId; (2) il sender invia la richiesta; (3) anche se la risposta arriva immediatamente, il reply consumer trova il Future già registrato → `future.complete(response)`; (4) il sender richiama `future.get()` → riceve immediatamente la risposta già completata. Nota: `CompletableFuture.get()` su un Future già completato restituisce il valore immediatamente senza aspettare.
2. Rischi del reply topic condiviso: (1) **Cross-consumer pollution**: se il servizio A e il servizio B usano entrambi il topic `replies`, il consumer di A riceverà anche le risposte destinate a B (correlationId sconosciuto → Future non trovato → risposta scartata, log di warning); (2) **Sicurezza**: le risposte di B potrebbero contenere dati sensibili non destinati ad A; (3) **Debug confuso**: nei log si vedranno continuamente "correlationId non trovato" che sembrano errori ma sono normali; (4) **Throughput**: il consumer di A deve processare e scartare anche tutti i messaggi di B → overhead inutile. Soluzione: reply topic dedicato per ogni servizio — es. `order-service-replies`, `payment-service-replies`.
3. c) — Il messaging Request-Reply ha latenza maggiore dell'HTTP perché: (1) sender → broker: ~5-10ms; (2) broker → receiver: ~5-10ms; (3) receiver → broker (reply): ~5-10ms; (4) broker → sender (reply consumer): ~5-10ms. Totale: ~20-40ms di overhead del broker in condizioni normali, vs ~1-5ms per HTTP locale. In condizioni di carico alto: il broker può avere latenza di 100ms+. Il timeout per Request-Reply su messaging dovrebbe essere 3-10x quello di HTTP per lo stesso servizio.
4. **Valutazione della proposta di sostituire tutto HTTP con Request-Reply su Kafka**: **Quando è una buona idea**: (a) comunicazione tra servizi in contesti dove la resilienza è critica (il broker bufferizza le richieste se un servizio è momentaneamente down); (b) sistemi già fortemente basati su messaging dove aggiungere HTTP aggiungerebbe infrastruttura; (c) comunicazioni cross-datacenter o cross-cloud dove la rete è inaffidabile; (d) richieste che possono aspettare qualche secondo (elaborazioni batch-like). **Quando NON è una buona idea**: (a) autenticazione e autorizzazione — ogni richiesta deve essere validata < 50ms; il broker overhead è inaccettabile; (b) operazioni che richiedono latenza < 100ms (pagamenti real-time, checkout); (c) streaming di dati (download file, video) — non ha senso su messaging; (d) API esposte a client esterni (mobile, web) — HTTP è lo standard; (e) team senza esperienza su messaging — la complessità operativa è alta. **Raccomandazione**: mantenere HTTP REST per comunicazioni sincrone a bassa latenza; usare messaging per comunicazioni che tollerano latenza > 500ms; usare Request-Reply su messaging solo dove serve la resilienza del broker + semantica request-reply (raro).

</details>
