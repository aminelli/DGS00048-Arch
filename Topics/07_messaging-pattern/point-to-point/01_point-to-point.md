# Point-to-Point Channel

← [Message Endpoint](../message-endpoint/01_message-endpoint.md) | [Publish-Subscribe →](../publish-subscribe/01_publish-subscribe.md)

---

## Introduzione e motivazioni

Il **Point-to-Point Channel** garantisce che un messaggio venga consegnato a **esattamente un consumer**. È il pattern per inviare comandi e task: si vuole che un solo worker elabori ogni messaggio, senza duplicazioni. Kafka, RabbitMQ, AWS SQS e Azure Service Bus implementano tutti varianti di questo pattern.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Point-to-Point Channel** | Canale con garanzia di consegna a un solo consumer |
| **Queue** | Implementazione tipica — RabbitMQ queue, SQS queue |
| **Consumer Group** | In Kafka: group di consumer che si dividono le partizioni |
| **Load Balancing** | Il broker distribuisce i messaggi tra i consumer disponibili |
| **Message Durability** | I messaggi sopravvivono al riavvio del broker |

---

## Come funziona

```mermaid
flowchart LR
    PROD[Producer\nOrder Service] -->|send command| QUEUE[(Queue\norder-processing)]

    QUEUE -->|message 1| C1[Worker 1\nelabora ordine #1]
    QUEUE -->|message 2| C2[Worker 2\nelabora ordine #2]
    QUEUE -->|message 3| C3[Worker 3\nelabora ordine #3]

    note1[Ogni messaggio va\na UN SOLO worker] -.-> QUEUE
```

---

## Esempi di codice

```java
// *** POINT-TO-POINT con Kafka (Consumer Group) ***

// PRODUCER: invia il comando a un topic con una partizione per worker
@Service
public class OrderCommandProducer {

    @Autowired private KafkaTemplate<String, ProcessOrderCommand> kafkaTemplate;

    public void sendProcessOrderCommand(ProcessOrderCommand command) {
        // La partizione è determinata dalla chiave (customerId)
        // → tutti gli ordini dello stesso cliente vanno allo stesso worker
        // → garanzia di ordering per cliente
        kafkaTemplate.send("order-processing", command.getCustomerId(), command);
    }
}

// CONSUMER GROUP: ogni messaggio va a esattamente UN consumer nel gruppo
@Component
public class OrderProcessingWorker {

    @Autowired private OrderService orderService;

    // groupId = "order-workers" → Kafka assegna ogni partizione a un solo consumer
    // concurrency = "4" → 4 worker thread (4 consumer in questo gruppo)
    @KafkaListener(
        topics      = "order-processing",
        groupId     = "order-workers",
        concurrency = "4"
    )
    public void processOrder(
            ProcessOrderCommand command,
            @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
            Acknowledgment ack) {

        log.info("Worker processing order {} from partition {}",
            command.getOrderId(), partition);

        orderService.process(command);
        ack.acknowledge();
    }
}

// *** POINT-TO-POINT con RabbitMQ (Queue classica) ***
@Component
public class RabbitOrderWorker {

    // @RabbitListener garantisce che un solo consumer per messaggio
    // RabbitMQ fa round-robin tra i consumer disponibili
    @RabbitListener(queues = "order.processing.queue")
    public void processOrder(ProcessOrderCommand command) {
        orderService.process(command);
        // ACK automatico al termine del metodo (Spring AMQP default)
    }
}
```

---

## Caso d'uso reale

**Contesto:** Amazon SQS — job queue per elaborazione ordini.  
Amazon usa SQS (Simple Queue Service) per distribuire i job di elaborazione ordini tra i worker del fulfillment center: quando un ordine è confermato, viene inserito in una SQS queue; i worker EC2 nel fulfillment center fanno polling dalla queue; ogni messaggio va a esattamente un worker (SQS visibility timeout); se il worker crasha durante l'elaborazione, il messaggio torna disponibile dopo il visibility timeout; la scalabilità è automatica — più worker vengono aggiunti durante i picchi (Black Friday).

---

## Best practice

1. **Visibility Timeout** (SQS) o **Ack Timeout** — configurare il timeout abbondante; se il worker crasha, il messaggio deve tornare disponibile.
2. **Dead Letter Queue** — dopo N tentativi falliti, spostare nella DLQ invece di perdere il messaggio.
3. **Idempotenza** — il messaggio può essere riprocessato (at-least-once); il consumer deve essere idempotente.
4. **Ordering** — in Kafka, usare la stessa chiave di partizione per garantire ordinamento per entità (es. tutti gli ordini dello stesso cliente sulla stessa partizione).
5. **Backpressure** — monitorare la profondità della queue; scalare automaticamente i worker quando cresce.

---

## Anti-pattern e errori comuni

1. **Multiple consumer group sullo stesso topic Kafka credendo sia Point-to-Point:** se ci sono 2 consumer group distinti, Kafka consegna il messaggio a ENTRAMBI i group → non è più Point-to-Point ma Publish-Subscribe.
2. **Visibility Timeout troppo breve:** il worker impiega 30s per elaborare ma il timeout è 20s → il messaggio torna disponibile e viene elaborato due volte → doppia elaborazione.
3. **Nessuna DLQ:** messaggi che falliscono continuamente restano in queue → loop infinito di retry che blocca i messaggi successivi.

---

## Riferimenti

- *Enterprise Integration Patterns* — Gregor Hohpe, Bobby Woolf, "Point-to-Point Channel"
- Apache Kafka consumer groups — kafka.apache.org
- AWS SQS documentation — docs.aws.amazon.com/sqs

---

## Riepilogo

- Point-to-Point: garanzia che ogni messaggio venga elaborato da esattamente un consumer
- Implementato con code (RabbitMQ, SQS) o consumer group Kafka
- Ideale per comandi e task — evita la doppia elaborazione
- Visibility Timeout / Ack Timeout per gestire crash del worker
- DLQ per messaggi che non possono essere elaborati dopo N tentativi

---

## Domande di verifica

1. Come Kafka implementa il Point-to-Point channel nonostante sia un log distribuito?
2. Cosa succede se il Visibility Timeout SQS è più breve del tempo di elaborazione?
3. **(Scelta multipla)** Con un topic Kafka a 6 partizioni e due consumer group (group-A con 4 consumer, group-B con 2 consumer), come vengono distribuiti i messaggi?
   - a) Ogni messaggio va a group-A o group-B, non a entrambi
   - b) Ogni messaggio va a tutti i 6 consumer
   - c) Ogni messaggio va a un consumer di group-A E a un consumer di group-B ✓
   - d) Solo group-A riceve i messaggi (group-B è in standby)
4. Progetta il sistema di code per un servizio di invio email: gli email devono essere inviati in ordine per ogni utente; l'invio può fallire (SMTP down); nessuna email deve essere persa; il sistema deve scalare a 1M email/giorno.

<details>
<summary>Risposte attese</summary>

1. Kafka implementa il Point-to-Point tramite i **Consumer Group**: (1) ogni messaggio viene scritto in una partizione specifica del topic; (2) ogni partizione viene assegnata a esattamente UN consumer all'interno di un consumer group (tramite il coordinator Kafka); (3) quindi ogni messaggio viene elaborato da esattamente un consumer nel gruppo; (4) se si aggiungono più consumer dello stesso consumer group, Kafka fa il rebalancing delle partizioni. La chiave: è il **consumer group** che crea la semantica Point-to-Point in Kafka. Se si ha un secondo consumer group distinto, Kafka consegna lo stesso messaggio anche al secondo group → Publish-Subscribe. Kafka è fondamentalmente un log append-only — è il consumer group che determina la semantica di delivery.
2. Se il Visibility Timeout è più breve del tempo di elaborazione: (1) il worker W1 riceve il messaggio M e inizia l'elaborazione (richiede 30s); (2) il Visibility Timeout scade dopo 20s — il messaggio M torna "visibile" nella queue; (3) un altro worker W2 riceve lo stesso messaggio M e inizia l'elaborazione; (4) sia W1 che W2 elaborano M contemporaneamente → doppia elaborazione. Conseguenze: (a) se l'operazione è idempotente (es. aggiornare uno stato), il secondo tentativo sovrascrive il primo — probabilmente ok; (b) se l'operazione NON è idempotente (es. invio email, addebito) → email inviata due volte, addebito doppio → disastro. Soluzione: configurare Visibility Timeout > max(tempo di elaborazione) × 2 come margine di sicurezza; oppure, prima di iniziare l'elaborazione, estendere il timeout programmaticamente.
3. c) — In Kafka, i consumer group sono **completamente indipendenti**: group-A e group-B hanno ognuno il proprio insieme di offset per lo stesso topic; ogni messaggio viene consegnato a un consumer in group-A (il consumer che ha la partizione assegnata) E a un consumer in group-B; questo è il motivo per cui Kafka supporta ENTRAMBE le semantiche: Point-to-Point (un consumer group, ogni messaggio va a un consumer) e Publish-Subscribe (multipli consumer group, ogni messaggio va a tutti i group).
4. Design del sistema di email queue: **Struttura della queue:** `email-queue` con partizioni per userId → ordini per utente garantiti; chiave di partizione = userId → tutte le email dello stesso utente nella stessa partizione → ordering garantito. **Reliability:** DLQ `email-dlq` dopo 3 tentativi falliti (SMTP down); Visibility Timeout: 60s (invio email tipicamente < 10s; margine abbondante); retry con exponential backoff: 1s, 5s, 30s → poi DLQ. **Scalabilità per 1M email/giorno:** 1M / 86400s ≈ 12 email/sec; con 10 partizioni e 10 worker → 100+ email/sec peak capacity; scaling automatico dei worker su metriche della queue depth. **Idempotenza:** ogni email ha un `emailId` univoco (UUID); prima di inviare, controlla `sent_emails` table (idempotency key); se già inviata → skip. **Monitoraggio:** alert su: queue depth > 10.000 (backlog), DLQ non vuota (email fallite), error rate > 1%.

</details>
