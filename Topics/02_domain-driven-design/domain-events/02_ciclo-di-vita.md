# Ciclo di Vita degli Eventi

← [Domain Events — Introduzione](01_introduzione.md) | [Integrazione tra Bounded Context →](03_integrazione-bounded-context.md)

---

## Introduzione e motivazioni

Un Domain Event ha un ciclo di vita preciso: viene **generato** dall'Aggregate, **raccolto** dall'Application Service, **persistito** (opzionalmente con Outbox Pattern), e **dispatched** verso i subscriber. Conoscere ogni fase permette di gestire correttamente affidabilità, deduplicazione e ordinamento.

---

## Ciclo di vita completo

```mermaid
sequenceDiagram
    participant AS as Application Service
    participant AG as Order Aggregate
    participant RP as OrderRepository
    participant DB as Database
    participant OB as Outbox Table
    participant DP as EventDispatcher
    participant EB as Event Bus (Kafka)
    participant H1 as NotificationHandler
    participant H2 as InventoryHandler

    AS->>AG: order.confirm()
    AG-->>AG: crea OrderConfirmedEvent\naggiunge a domainEvents[]
    AS->>RP: orderRepository.save(order)
    RP->>DB: UPDATE orders SET status=CONFIRMED
    RP->>OB: INSERT INTO outbox (event) VALUES (...)
    Note over DB,OB: Stessa transazione ACID
    DB-->>AS: commit OK
    AS->>AG: pullDomainEvents()
    AG-->>AS: [OrderConfirmedEvent]

    loop EventDispatcher (background process)
        DP->>OB: SELECT unprocessed events
        OB-->>DP: [OrderConfirmedEvent]
        DP->>EB: publish(OrderConfirmedEvent)
        EB-->>H1: deliver
        EB-->>H2: deliver
        H1-->>DP: ACK
        H2-->>DP: ACK
        DP->>OB: mark as processed
    end
```

---

## Esempi di codice

### Outbox Pattern e gestione affidabile degli eventi (Java)

```java
// *** Outbox Pattern: garantisce at-least-once delivery ***
// L'evento viene salvato nel DB nella stessa transazione dell'Aggregate

// 1. Outbox table entity (solo in Infrastructure)
@Entity
@Table(name = "outbox_events")
public class OutboxEvent {
    @Id
    private UUID eventId;
    private String aggregateType;   // es. "Order"
    private String aggregateId;     // es. UUID dell'ordine
    private String eventType;       // es. "OrderConfirmedEvent"
    private String payload;         // JSON serializzato dell'evento
    private Instant occurredOn;
    private boolean processed;      // true dopo il dispatch
    private Instant processedAt;

    public static OutboxEvent from(DomainEvent event, ObjectMapper mapper) throws JsonProcessingException {
        OutboxEvent outbox = new OutboxEvent();
        outbox.eventId       = event.eventId().value();
        outbox.aggregateType = event.aggregateType();
        outbox.aggregateId   = event.aggregateId();
        outbox.eventType     = event.getClass().getSimpleName();
        outbox.payload       = mapper.writeValueAsString(event);  // serializza a JSON
        outbox.occurredOn    = event.occurredOn();
        outbox.processed     = false;
        return outbox;
    }
}

// 2. Repository con Outbox integrato
@Repository
public class JpaOrderRepository implements OrderRepository {
    private final OrderJpaEntityRepository jpaRepo;
    private final OutboxEventRepository    outboxRepo;  // per l'outbox
    private final ObjectMapper             mapper;
    private final OrderMapper              orderMapper;

    @Override
    @Transactional  // ACID: salva Order e OutboxEvent nella stessa transazione
    public void save(Order order) {
        OrderJpaEntity entity = orderMapper.toJpa(order);
        jpaRepo.save(entity);

        // Salva ogni Domain Event nell'outbox — stessa transazione
        order.pullDomainEvents().forEach(event -> {
            try {
                outboxRepo.save(OutboxEvent.from(event, mapper));
            } catch (JsonProcessingException e) {
                throw new EventSerializationException("Impossibile serializzare evento", e);
            }
        });
    }
}

// 3. EventDispatcher: processo background che legge l'outbox e pubblica su Kafka
@Component
public class OutboxEventDispatcher {
    private final OutboxEventRepository outboxRepo;
    private final KafkaTemplate<String, String> kafkaTemplate;

    // Eseguito ogni 500ms dallo scheduler
    @Scheduled(fixedDelay = 500)
    @Transactional
    public void dispatchPendingEvents() {
        List<OutboxEvent> pending = outboxRepo.findUnprocessed(50);  // batch di 50

        for (OutboxEvent outboxEvent : pending) {
            try {
                // Pubblica su Kafka — topic = aggregateType.eventType
                String topic = outboxEvent.getAggregateType() + "." + outboxEvent.getEventType();
                kafkaTemplate.send(topic, outboxEvent.getAggregateId(), outboxEvent.getPayload());

                // Marca come processato
                outboxEvent.markProcessed();
                outboxRepo.save(outboxEvent);
            } catch (Exception e) {
                // Log + retry automatico al prossimo ciclo (at-least-once)
                log.error("Errore dispatch evento {}: {}", outboxEvent.getEventId(), e.getMessage());
            }
        }
    }
}

// 4. Event Handler con deduplicazione (idempotenza)
@Component
public class OrderConfirmedEventHandler {
    private final ProcessedEventRepository processedEventRepo;
    private final NotificationService      notificationService;

    @KafkaListener(topics = "Order.OrderConfirmedEvent", groupId = "notification-service")
    public void handle(ConsumerRecord<String, String> record) {
        OrderConfirmedEvent event = deserialize(record.value());

        // Deduplicazione: controlla se l'evento è già stato processato
        if (processedEventRepo.exists(event.eventId())) {
            log.info("Evento {} già processato — skip", event.eventId());
            return;  // idempotenza: non processare duplicati
        }

        // Processa l'evento
        notificationService.sendOrderConfirmation(event.customerId(), event.orderId());

        // Registra come processato
        processedEventRepo.save(event.eventId());
    }
}
```

---

## Caso d'uso reale

**Contesto:** LinkedIn — sistema di notifiche per le connessioni.  
Quando un utente accetta una richiesta di connessione (`ConnectionAcceptedEvent`), più handler reagiscono: notifica push all'utente che ha inviato la richiesta, aggiornamento del feed, calcolo del nuovo grado di separazione nel grafo. L'Outbox Pattern garantisce che nessun evento venga perso anche in caso di crash del processo dopo il commit del DB. La deduplicazione previene notifiche duplicate in caso di re-delivery Kafka.

---

## Garanzie di consegna

| Garanzia | Come si ottiene | Trade-off |
|----------|----------------|-----------|
| **At-least-once** | Outbox Pattern + retry | Gestire duplicati (idempotenza) |
| **At-most-once** | Publish senza persistenza | Possibile perdita di eventi |
| **Exactly-once** | 2PC o Kafka Transazioni | Complessità elevata |
| **Idempotenza** | Tabella `processed_events` | Storage aggiuntivo |

---

## Best practice

1. **Outbox Pattern** per at-least-once delivery garantita.
2. **Handler idempotenti** — stessa elaborazione due volte produce lo stesso risultato.
3. **Deduplicazione con `eventId`** — tabella `processed_events` o check su DB.
4. **Batch processing** nell'EventDispatcher — non processare un evento per volta.
5. **Versionamento schema** — `eventVersion` per gestire l'evoluzione dei campi.

---

## Anti-pattern e errori comuni

1. **Publish pre-commit:** pubblicare su Kafka prima del commit DB → se il commit fallisce, l'evento è stato inviato ma l'Aggregate non è aggiornato.
2. **Handler non idempotente:** processa due volte → duplicati (email doppie, doppie fatture).
3. **Event ordering assunto:** gli eventi possono arrivare fuori ordine su Kafka — non assumere che `OrderConfirmed` arrivi prima di `OrderShipped`.

---

## Riferimenti

- *Designing Data-Intensive Applications* — Martin Kleppmann, cap. 11
- Chris Richardson, "Microservices Patterns" — Outbox Pattern
- Confluent, "Exactly-Once Semantics in Kafka"

---

## Riepilogo

- Ciclo di vita: generazione → raccolta → persistenza (outbox) → dispatch → handling
- Outbox Pattern: salva evento e stato Aggregate nella stessa transazione
- At-least-once delivery: garantita dall'outbox + retry
- Idempotenza degli handler: deduplicazione tramite `eventId`
- Non assumere ordinamento degli eventi

---

## Domande di verifica

1. Perché NON si deve pubblicare su Kafka prima del commit della transazione DB?
2. Cos'è l'Outbox Pattern e quale problema risolve?
3. **(Scelta multipla)** Un handler idempotente che riceve lo stesso evento due volte:
   - a) Produce un effetto doppio
   - b) Ignora il duplicato e produce lo stesso stato finale ✓
   - c) Lancia un'eccezione
   - d) Annulla l'effetto della prima elaborazione
4. Un `PaymentReceivedEvent` deve scatenare: (1) aggiornamento stato ordine, (2) email ricevuta pagamento, (3) emissione fattura. Come garantisci che tutte e tre le operazioni vengano eseguite esattamente una volta anche in caso di crash?

<details>
<summary>Risposte attese</summary>

1. Perché si crea una inconsistenza tra il message broker e il database. Scenario: Application Service pubblica `OrderConfirmedEvent` su Kafka, poi chiama `orderRepository.save(order)`. Se il commit DB fallisce (es. deadlock, constraint violation), Kafka ha già ricevuto l'evento ma il DB non ha lo stato aggiornato. I subscriber ricevono `OrderConfirmed` ma l'ordine nel DB è ancora in DRAFT → i subscriber lavoreranno su dati inconsistenti. La sequenza corretta: prima commit DB, poi publish. Con Outbox Pattern: l'evento viene salvato nel DB nella stessa transazione del commit dell'Aggregate — garantendo atomicità tra stato e evento.
2. Outbox Pattern: una tabella `outbox_events` nel DB viene usata come buffer per i Domain Event. Il Repository salva l'Aggregate e gli eventi nell'outbox nella stessa transazione ACID. Un processo separato (OutboxEventDispatcher) legge periodicamente l'outbox e pubblica gli eventi su Kafka, marcandoli come processati. Problema risolto: garantisce che ogni evento venga pubblicato almeno una volta, anche in caso di crash del processo dopo il commit DB ma prima della pubblicazione. Senza Outbox, un crash in quel momento causerebbe la perdita dell'evento.
3. b)
4. Soluzione con Outbox Pattern + handler idempotenti. (1) `PaymentReceivedEvent` viene salvato nell'outbox nella stessa transazione del `Payment` Aggregate. (2) OutboxDispatcher pubblica l'evento su Kafka. (3) Tre handler indipendenti (order-update, notification, invoice) sono subscriber su Kafka con group-id diversi. (4) Ogni handler ha una tabella `processed_events(event_id, handler_id)`. Prima di processare, controlla se `(event_id, "order-update-handler")` è già presente — se sì, skip. Dopo l'elaborazione, inserisce il record. (5) In caso di crash durante l'elaborazione, Kafka re-deliver l'evento (at-least-once) e il handler lo riprocessa — ma la deduplicazione previene effetti doppi. Garantisce exactly-once-per-handler-logic grazie all'idempotenza.

</details>
