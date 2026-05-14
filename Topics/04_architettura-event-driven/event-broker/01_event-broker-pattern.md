# Event Broker Pattern

← [Event Mediator](../event-mediator/01_event-mediator-pattern.md) | [Broadcast →](../broadcast/01_broadcast-pattern.md)

---

## Introduzione e motivazioni

L'**Event Broker** è un intermediario che riceve eventi dai producer e li distribuisce ai consumer — senza alcun orchestratore centrale. I consumer si iscrivono ai topic di interesse e reagiscono autonomamente: è il modello **choreography**. Apache Kafka, RabbitMQ e AWS SNS/SQS sono i broker più diffusi.

**Problema risolto:** disaccoppiamento massimo tra servizi — nessun servizio conosce gli altri.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Topic / Exchange** | Canale tematico su cui si pubblicano gli eventi |
| **Consumer Group** | Gruppo di consumer che condividono il carico di lettura |
| **Partition** | Partizione di un topic Kafka — unità di parallelismo |
| **Offset** | Posizione del consumer nel topic |
| **At-least-once** | Garanzia di delivery: ogni evento è consegnato almeno una volta |
| **Idempotent consumer** | Consumer che gestisce messaggi duplicati senza effetti collaterali |

---

## Come funziona

```mermaid
flowchart LR
    subgraph Producers
        OS[Order Service]
        PS[Payment Service]
    end

    subgraph Kafka Broker
        T1[Topic: order.confirmed\nPartition 0, 1, 2]
        T2[Topic: payment.received\nPartition 0, 1]
    end

    subgraph Consumer Groups
        CGA[Inventory CG\n2 consumer instances]
        CGB[Notification CG\n1 consumer instance]
        CGC[Analytics CG\n3 consumer instances]
    end

    OS -->|publish| T1
    PS -->|publish| T2
    T1 --> CGA
    T1 --> CGB
    T1 --> CGC
    T2 --> CGB

    style T1 fill:#fff3cd
    style T2 fill:#d4edda
```

---

## Esempi di codice

```java
// *** Event Broker con Apache Kafka — Producer e Consumer ***

// *** PRODUCER: pubblica l'evento senza conoscere i consumer ***
@Service
public class OrderEventPublisher {
    private final KafkaTemplate<String, Object> kafkaTemplate;

    public void publishOrderConfirmed(Order order) {
        OrderConfirmedEvent event = new OrderConfirmedEvent(
            order.getId(),
            order.getCustomerId(),
            order.getTotal(),
            Instant.now()
        );

        // La chiave (orderId) determina la partition: tutti gli eventi
        // dello stesso ordine vanno nella stessa partition → ordinamento garantito
        kafkaTemplate.send("order.confirmed", event.orderId(), event)
            .addCallback(
                result -> log.info("Event published: offset={}", result.getRecordMetadata().offset()),
                ex     -> log.error("Failed to publish event", ex)
            );
    }
}

// *** CONSUMER — Inventory Service: processa in parallelo (2 istanze) ***
@Component
public class InventoryConsumer {
    private final InventoryService     inventoryService;
    private final ProcessedEventStore  processedEvents;  // per idempotenza

    @KafkaListener(
        topics        = "order.confirmed",
        groupId       = "inventory-service",    // Consumer Group
        concurrency   = "2"                     // 2 thread parallel (= 2 partitions)
    )
    public void onOrderConfirmed(
            ConsumerRecord<String, OrderConfirmedEvent> record,
            Acknowledgment ack) {

        OrderConfirmedEvent event = record.value();

        // IDEMPOTENZA: verifica se già processato (deduplicazione)
        String eventId = event.orderId() + "-" + record.offset();
        if (processedEvents.contains(eventId)) {
            log.warn("Duplicate event skipped: {}", eventId);
            ack.acknowledge();  // ack comunque per non reprocessare
            return;
        }

        try {
            inventoryService.reserveStock(event.orderId(), event.items());
            processedEvents.markProcessed(eventId);
            ack.acknowledge();  // commit dell'offset solo dopo successo

        } catch (InsufficientStockException ex) {
            // Pubblica evento compensativo
            kafkaTemplate.send("order.stock-failed", event.orderId(),
                new StockReservationFailedEvent(event.orderId(), ex.getMessage()));
            ack.acknowledge();
        }
        // Non acknowledge in caso di errore tecnico → retry automatico
    }
}

// *** CONSUMER — Notification Service: diverso Consumer Group ***
@Component
public class NotificationConsumer {

    // Stesso topic, Consumer Group diverso → riceve una copia indipendente
    @KafkaListener(topics = "order.confirmed", groupId = "notification-service")
    public void onOrderConfirmed(OrderConfirmedEvent event) {
        notificationService.sendOrderConfirmation(event.customerId(), event.orderId());
    }
}
```

---

## Caso d'uso reale

**Contesto:** Uber — architettura a microservizi con Kafka come Event Broker.  
Quando un rider prenota una corsa, `BookingService` pubblica `TripRequestedEvent`. I consumer autonomi reagiscono: `DriverMatchingService` cerca il driver disponibile, `PricingService` calcola il prezzo dinamico, `NotificationService` invia la push al rider, `FraudDetectionService` analizza la transazione. Nessuno di questi servizi conosce gli altri — ognuno reagisce al proprio ritmo e scala indipendentemente. Uber processa milioni di eventi al giorno su Kafka.

---

## Confronto Kafka vs RabbitMQ

| Aspetto | Apache Kafka | RabbitMQ |
|---------|-------------|---------|
| **Modello** | Log distribuito append-only | Message broker tradizionale |
| **Retention** | Configurabile (giorni/GB) | Finché non consumato |
| **Replay** | ✅ Rileggi eventi passati | ❌ No replay |
| **Throughput** | ✅✅ Milioni msg/sec | ✅ Decine di migliaia/sec |
| **Routing** | Per topic/partition | Per exchange (topic, fanout, direct) |
| **Use case** | Event Sourcing, analytics, audit | Task queue, RPC, routing complesso |

---

## Best practice

1. **Chiave di partizione = business key** (orderId, userId) — garantisce l'ordinamento degli eventi per entità.
2. **Consumer Group per ogni servizio** — ogni servizio ha la propria vista indipendente del topic.
3. **Manual acknowledge** (`enable.auto.commit=false`) — commetti l'offset solo dopo aver processato con successo.
4. **Schema evolution** — usare Avro + Confluent Schema Registry per compatibilità forward/backward.
5. **Dead Letter Topic** — eventi che falliscono dopo N retry → DLT per analisi e reprocessing manuale.

---

## Anti-pattern e errori comuni

1. **Auto-commit offset:** commit prima del processamento → perdi messaggi in caso di crash.
2. **Consumer senza idempotenza:** Kafka garantisce at-least-once → messaggi duplicati non gestiti causano dati doppi.
3. **Topic come tabella DB:** eventi con stato mutabile nel topic → Kafka non è un DB, è un log di fatti.

---

## Riferimenti

- *Designing Data-Intensive Applications* — Martin Kleppmann, cap. 11
- *Kafka: The Definitive Guide* — Shapira, Palino, O'Reilly
- Apache Kafka Documentation — kafka.apache.org

---

## Riepilogo

- Event Broker: intermediario che disaccoppia producer e consumer (choreography)
- Ogni Consumer Group riceve una copia indipendente degli eventi
- Chiave di partizione = business key per ordinamento garantito
- Idempotenza obbligatoria: Kafka garantisce at-least-once delivery
- Kafka per throughput alto e replay; RabbitMQ per routing complesso

---

## Domande di verifica

1. Cosa succede se due istanze dello stesso servizio hanno lo stesso Consumer Group?
2. Perché l'auto-commit dell'offset è un anti-pattern in scenari critici?
3. **(Scelta multipla)** Per garantire l'ordinamento degli eventi relativi allo stesso ordine in Kafka:
   - a) Usare un solo topic con un'unica partizione
   - b) Usare l'orderId come chiave di partizione ✓
   - c) Consumare tutti gli eventi nel Consumer Group su un solo thread
   - d) Usare RabbitMQ invece di Kafka
4. Descrivi come implementare l'idempotenza in un consumer Kafka che deve inviare un'email per ogni `OrderConfirmedEvent`.

<details>
<summary>Risposte attese</summary>

1. Se due istanze dello stesso servizio condividono lo stesso Consumer Group, Kafka assegna le partizioni tra le istanze (partition rebalancing). Esempio: topic con 4 partizioni e 2 istanze → istanza A processa partizioni 0 e 1, istanza B processa partizioni 2 e 3. Ogni messaggio è consegnato esattamente una volta all'interno del Consumer Group. Questo è il meccanismo di scalabilità orizzontale in Kafka: aggiungere istanze al Consumer Group aumenta il parallelismo (fino al numero di partizioni). Se le istanze superano il numero di partizioni, le istanze extra restano idle.
2. Con auto-commit (default ogni 5 secondi), l'offset viene committato periodicamente indipendentemente dal risultato del processamento. Se il consumer crasha dopo il commit ma prima di completare il processamento → il messaggio è perso (not processed, but offset committed). Con manual acknowledge: il commit avviene solo dopo aver chiamato `ack.acknowledge()` → se il consumer crasha prima dell'ack, il messaggio viene riprocessato dalla partizione (at-least-once). In sistemi critici (pagamenti, ordini) preferire at-least-once + idempotenza rispetto a at-most-once con possibile perdita.
3. b)
4. Implementazione idempotenza per email: (1) Creare una tabella `sent_emails(event_id VARCHAR PRIMARY KEY, order_id VARCHAR, sent_at TIMESTAMP)` con constraint UNIQUE su `event_id`. (2) Nel consumer, prima di inviare l'email: `INSERT INTO sent_emails(event_id, order_id, sent_at) VALUES (?, ?, ?) ON CONFLICT (event_id) DO NOTHING` — il numero di righe inserite indica se è la prima elaborazione (1) o un duplicato (0). (3) Se righe inserite = 0 → email già inviata → skip + ack. (4) Se righe inserite = 1 → inviare l'email → se invio fallisce: non chiamare ack → Kafka riproverà; se invio riesce → ack. Alternative: Redis con `SET event_id NX EX 86400` (SET if Not eXists, expire 24h); o campo `processed` nella tabella degli ordini.

</details>
