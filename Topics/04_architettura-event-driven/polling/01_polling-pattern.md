# Polling Pattern

← [Broadcast](../broadcast/01_broadcast-pattern.md) | [Guida alla Scelta →](../tavola-comparativa/01_guida-alla-scelta.md)

---

## Introduzione e motivazioni

Il **Polling Pattern** è l'approccio pull: il consumer interroga periodicamente una sorgente per verificare la disponibilità di nuovi dati o eventi. È il pattern più semplice e universale — funziona senza broker, senza WebSocket, senza infrastruttura event-driven. Esistono varianti: **Short Polling**, **Long Polling**, e **Server-Sent Events** come evoluzione verso il push.

**Uso tipico:** integrazione con sistemi legacy, progress tracking, batch processing, webhook retry.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Short Polling** | Il client invia richieste a intervallo fisso (es. ogni 5 sec) |
| **Long Polling** | Il server mantiene la connessione aperta finché non ci sono dati |
| **Outbox Polling** | Il dispatcher legge la tabella Outbox e pubblica gli eventi |
| **Backoff esponenziale** | Intervallo crescente tra i retry per ridurre il carico |
| **Idempotency key** | ID univoco per evitare duplicati in caso di retry |

---

## Come funziona — Short vs Long Polling

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    rect rgb(255, 243, 205)
    note over C,S: Short Polling — ogni 5 secondi
    C->>S: GET /status?jobId=123
    S-->>C: 202 Accepted (not ready)
    note over C: sleep 5s
    C->>S: GET /status?jobId=123
    S-->>C: 200 OK { status: "ready", result: ... }
    end

    rect rgb(212, 237, 218)
    note over C,S: Long Polling — connessione aperta
    C->>S: GET /events/poll?since=offset
    note over S: hold connection
    note over S: ...waiting for new event...
    S-->>C: 200 OK { event: OrderConfirmedEvent }
    C->>S: GET /events/poll?since=newOffset
    end
```

---

## Esempi di codice

```java
// *** Short Polling: client Java che verifica lo stato di un job asincrono ***

@Service
public class AsyncJobPoller {
    private final RestTemplate http;
    private final int MAX_ATTEMPTS = 20;

    // Aspetta il completamento di un job con backoff esponenziale
    public JobResult pollUntilComplete(String jobId) throws InterruptedException {
        int  attempt    = 0;
        long waitMillis = 1_000;  // inizia con 1 secondo

        while (attempt < MAX_ATTEMPTS) {
            JobStatusResponse response = http.getForObject(
                "/api/v1/jobs/{id}", JobStatusResponse.class, jobId);

            switch (response.status()) {
                case "COMPLETED" -> { return response.result(); }
                case "FAILED"    -> throw new JobFailedException(response.error());
                default          -> {
                    // Ancora in elaborazione: aspetta con backoff
                    Thread.sleep(waitMillis);
                    waitMillis = Math.min(waitMillis * 2, 30_000);  // max 30 secondi
                    attempt++;
                }
            }
        }
        throw new JobTimeoutException("Job " + jobId + " non completato in tempo");
    }
}

// *** Outbox Polling: dispatcher che legge la tabella Outbox e pubblica su Kafka ***
// Pattern fondamentale per garantire at-least-once delivery tra DB e broker

@Component
public class OutboxEventDispatcher {
    private final OutboxEventRepository outboxRepo;
    private final KafkaTemplate<String, Object> kafka;

    // Esegue ogni 500ms — legge gli eventi non ancora pubblicati
    @Scheduled(fixedDelay = 500)
    @Transactional
    public void dispatch() {
        List<OutboxEvent> pending = outboxRepo.findUnpublished(100);  // batch di 100

        for (OutboxEvent outboxEvent : pending) {
            try {
                // Pubblica su Kafka
                kafka.send(outboxEvent.getTopic(), outboxEvent.getAggregateId(),
                    deserialize(outboxEvent.getPayload()))
                    .get(5, TimeUnit.SECONDS);  // attendi conferma

                // Marca come pubblicato — nessun retry
                outboxEvent.markPublished(Instant.now());
                outboxRepo.save(outboxEvent);

            } catch (Exception ex) {
                // Incrementa retry count — verrà riprovato al prossimo ciclo
                outboxEvent.incrementRetry();
                if (outboxEvent.getRetryCount() > 5) {
                    outboxEvent.markDeadLetter();  // troppi fallimenti
                }
                outboxRepo.save(outboxEvent);
                log.error("Failed to dispatch event {}: {}", outboxEvent.getId(), ex.getMessage());
            }
        }
    }
}

// *** Long Polling: server che trattiene la risposta fino a nuovi dati ***
@RestController
public class LongPollingController {
    private final DeferredResultHolder resultHolder;

    // Client chiama con l'ultimo offset che ha già processato
    @GetMapping("/api/v1/events/poll")
    public DeferredResult<List<EventDto>> poll(@RequestParam long since) {
        DeferredResult<List<EventDto>> result =
            new DeferredResult<>(30_000L, Collections.emptyList());  // timeout 30s

        // Controlla subito se ci sono eventi nuovi
        List<EventDto> immediate = eventStore.findAfter(since);
        if (!immediate.isEmpty()) {
            result.setResult(immediate);
        } else {
            // Nessun evento adesso: registra il DeferredResult
            // Il server lo completerà quando arriva un evento
            resultHolder.register(since, result);
        }

        return result;
    }

    // Chiamato quando arriva un nuovo evento — completa tutti i DeferredResult pendenti
    @EventListener
    public void onNewEvent(DomainEvent event) {
        resultHolder.complete(event);
    }
}
```

---

## Caso d'uso reale

**Contesto:** GitHub Actions — status check tramite polling.  
Quando una PR viene aperta su GitHub, i sistemi CI esterni (Jenkins, CircleCI) vengono notificati tramite webhook. Se il webhook fallisce, GitHub fa retry con backoff esponenziale (polling-based retry). I client che visualizzano lo stato delle check in un'interfaccia personalizzata usano l'API GitHub con short polling (`GET /repos/:owner/:repo/commits/:sha/check-runs` ogni 10 secondi) finché il job non è completato. L'API GitHub usa anche long polling via GraphQL subscriptions per ridurre il numero di richieste.

---

## Short Polling vs Long Polling vs Broker

| Aspetto | Short Polling | Long Polling | Event Broker (Kafka) |
|---------|--------------|-------------|---------------------|
| **Latenza** | ❌ Dipende dall'intervallo | ✅ Bassa (quasi real-time) | ✅✅ Millisecondi |
| **Complessità** | ✅ Minima | ⚠️ Media | ❌ Alta (infrastruttura) |
| **Carico server** | ❌ Alto (N richieste/sec) | ✅ Basso | ✅ Ottimo |
| **Infrastruttura** | ✅ Solo HTTP | ✅ Solo HTTP | ❌ Kafka/RabbitMQ |
| **Retry/recovery** | ✅ Semplice | ⚠️ Manuale | ✅ Automatico |
| **Use case** | Progress bar, batch | Chat semplice | Microservizi event-driven |

---

## Best practice

1. **Backoff esponenziale** — non fare polling a intervallo fisso; aumentare l'attesa ad ogni tentativo vuoto.
2. **Jitter sul backoff** — aggiungere un delay casuale per evitare che tutti i client facciano polling nello stesso istante (thundering herd).
3. **Timeout sul Long Polling** — il server deve rispondere entro N secondi con lista vuota se non ci sono dati.
4. **Idempotency key negli outbox** — l'ID evento deve essere unico per evitare duplicati.
5. **Limite batch nell'Outbox Poller** — processare al massimo N eventi per ciclo per evitare lock lunghi.

---

## Anti-pattern e errori comuni

1. **Polling ogni secondo senza backoff:** 100 client × 1 req/sec = 100 req/sec solo per controlli a vuoto → DoS accidentale al server.
2. **Long Polling senza timeout:** il server trattiene la connessione indefinitamente → esaurimento dei thread.
3. **Outbox senza limite di retry:** loop infinito su un evento malformato → degrada le performance del dispatcher.

---

## Riferimenti

- *Enterprise Integration Patterns* — Hohpe & Woolf, "Polling Consumer"
- MDN Web Docs — Long Polling
- AWS Architecture Blog — "Outbox Pattern with DynamoDB Streams"

---

## Riepilogo

- Short Polling: intervallo fisso, semplice, carico alto se frequente
- Long Polling: connessione tenuta aperta fino a nuovi dati — quasi real-time su HTTP
- Outbox Polling: dispatcher che legge eventi non pubblicati dal DB → garantisce at-least-once
- Backoff esponenziale + jitter: riduce il carico nei periodi idle
- Usare broker per sistemi ad alta frequenza; polling per integrazione legacy o batch

---

## Domande di verifica

1. Cos'è il "thundering herd problem" nel polling e come si risolve con il jitter?
2. Perché l'Outbox Poller è importante per garantire la consistenza tra DB e broker?
3. **(Scelta multipla)** Il Long Polling si differenzia dallo Short Polling perché:
   - a) Usa WebSocket invece di HTTP
   - b) Il server trattiene la risposta finché non ci sono dati nuovi o scade il timeout ✓
   - c) Il client invia richieste a intervallo fisso
   - d) Non richiede autenticazione
4. Un'applicazione di elaborazione video asincrona (upload → encoding → thumbnail → CDN) deve mostrare all'utente il progresso delle fasi. Come implementeresti il tracking del progresso con polling?

<details>
<summary>Risposte attese</summary>

1. **Thundering Herd:** quando molti client (es. 10.000) iniziano a fare polling allo stesso momento — ad esempio, tutti i client che hanno ricevuto una risposta "not ready" al secondo X e riprovano esattamente al secondo X+5. Il server riceve un picco improvviso di N richieste simultanee. **Jitter:** aggiungere un delay casuale all'intervallo di polling. Invece di `Thread.sleep(5000)`, usare `Thread.sleep(5000 + random.nextInt(1000))` (±500ms random). I client si distribuiscono nel tempo → il server riceve richieste uniformi invece di picchi. Combinato con backoff esponenziale: `Thread.sleep(waitMillis + random.nextLong(waitMillis / 2))`.
2. L'Outbox Pattern risolve il problema della doppia scrittura (dual write): senza Outbox, il codice farebbe (1) `db.save(order)` e poi (2) `kafka.publish(event)`. Se il processo crasha tra (1) e (2), l'ordine è salvato ma l'evento non è mai pubblicato → inconsistenza. Con Outbox: (1) `db.save(order)` e (2) `db.save(outboxEvent)` nella stessa transazione ACID → atomici. L'Outbox Poller legge gli eventi non pubblicati e li invia a Kafka. Se il Poller crasha, al riavvio rilegge gli eventi non marcati come pubblicati e li riprova. Garantisce at-least-once delivery senza coordinazione distribuita (nessun 2PC).
3. b)
4. Implementazione: (1) **DB:** tabella `video_jobs(job_id, status, progress, phase, error, created_at, updated_at)` dove `phase` può essere UPLOAD/ENCODING/THUMBNAIL/CDN e `progress` è 0-100. (2) **API endpoint:** `GET /api/v1/videos/{jobId}/status` → risponde con `{status, phase, progress, estimatedTimeRemaining}`. (3) **Producer:** ogni worker (encoder, thumbnailer) aggiorna la tabella ad ogni milestone: 10%, 25%, 50%, 75%, 90%, 100%. (4) **Client:** short polling con backoff adattivo: prima fase (ENCODING) → poll ogni 2 secondi; fase THUMBNAIL/CDN → poll ogni 5 secondi; completato → stop. (5) **Fallback:** se il job non avanza dopo 5 minuti → mostrare "elaborazione lenta" all'utente. Alternativa migliore se la latenza conta: SSE (Server-Sent Events) — il server invia aggiornamenti push al client → zero polling, latenza istantanea, un solo endpoint persistente.

</details>
