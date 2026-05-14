# Message Endpoint

← [Message Router](../message-router/01_message-router.md) | [Point-to-Point →](../point-to-point/01_point-to-point.md)

---

## Introduzione e motivazioni

Il **Message Endpoint** è il pattern che definisce come un'applicazione si **connette a un canale di messaggistica**. È l'interfaccia tra il mondo dell'applicazione (business logic) e il mondo del messaging (broker, code, topic). Un buon Message Endpoint disaccoppia completamente la business logic dalla tecnologia di messaging.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Polling Consumer** | Legge messaggi attivamente dal canale a intervalli regolari |
| **Event-Driven Consumer** | Il broker notifica il consumer quando arriva un messaggio |
| **Competing Consumers** | Multipli consumer sullo stesso canale per scalabilità |
| **Selective Consumer** | Legge solo i messaggi che corrispondono a un filtro |
| **Durable Subscriber** | Consumer che riceve anche i messaggi arrivati durante un downtime |

---

## Come funziona

```mermaid
flowchart LR
    subgraph Application
        BL[Business Logic]
        EP[Message Endpoint\nAdapter]
    end

    subgraph Messaging Infrastructure
        CH[Channel\nKafka Topic /\nRabbitMQ Queue]
    end

    CH -->|deliver| EP
    EP -->|converted to\ndomain object| BL
    BL -->|domain event| EP
    EP -->|serialized to\nmessage| CH
```

---

## Esempi di codice

```java
// *** MESSAGE ENDPOINT con Spring Kafka — separazione concerns ***

// DOMINIO — nessun riferimento al messaging
public class OrderService {
    public void processOrder(Order order) {
        // Business logic pura — non sa nulla di Kafka
        order.validate();
        order.calculateFinalPrice();
        repository.save(order);
    }
}

// MESSAGE ENDPOINT — adapter tra Kafka e il dominio
@Component
public class OrderMessageEndpoint {

    @Autowired private OrderService orderService;
    @Autowired private ObjectMapper  objectMapper;

    // EVENT-DRIVEN CONSUMER: Kafka notifica all'arrivo del messaggio
    @KafkaListener(
        topics = "order-events",
        groupId = "order-processing-group",
        concurrency = "3"   // 3 consumer in parallelo (Competing Consumers)
    )
    public void onOrderEvent(
            ConsumerRecord<String, String> record,
            Acknowledgment ack) {

        try {
            // DESERIALIZZAZIONE: da messaggio Kafka a oggetto di dominio
            OrderEvent event = objectMapper.readValue(record.value(), OrderEvent.class);
            Order order = OrderMapper.toDomain(event);

            // DELEGA alla business logic — il servizio non sa di Kafka
            orderService.processOrder(order);

            // COMMIT MANUALE: dopo elaborazione con successo
            ack.acknowledge();

        } catch (ValidationException e) {
            // Errore di business → commit comunque (non riprocessabile)
            log.warn("Business validation failed for order: {}", e.getMessage());
            ack.acknowledge();

        } catch (Exception e) {
            // Errore tecnico → non committare → Kafka riprocessa
            log.error("Technical error processing order — will retry", e);
            // NON chiamare ack.acknowledge() → messaggio verrà riprocessato
        }
    }

    // SELECTIVE CONSUMER: filtra per tipo di evento con header Kafka
    @KafkaListener(
        topics = "order-events",
        groupId = "payment-group",
        filter = "orderConfirmedFilter"   // Spring Kafka MessageListenerContainerFactory
    )
    public void onOrderConfirmed(OrderEvent event) {
        // Questo endpoint riceve SOLO eventi OrderConfirmed
        // Il filtro è configurato nel MessageListenerContainerFactory
    }
}

// CONFIGURAZIONE del Selective Consumer filter
@Bean
public KafkaListenerContainerFactory<?> filteringContainerFactory(
        ConsumerFactory<String, String> consumerFactory) {
    ConcurrentKafkaListenerContainerFactory<String, String> factory =
        new ConcurrentKafkaListenerContainerFactory<>();
    factory.setConsumerFactory(consumerFactory);
    // Filtra: passa solo i messaggi con header "eventType=ORDER_CONFIRMED"
    factory.setRecordFilterStrategy(record ->
        !"ORDER_CONFIRMED".equals(record.headers()
            .lastHeader("eventType")
            .map(h -> new String(h.value()))
            .orElse("")
        )
    );
    return factory;
}
```

---

## Caso d'uso reale

**Contesto:** LinkedIn — Kafka consumer endpoint per feed activity.  
LinkedIn usa Message Endpoint con Competing Consumers per il sistema di feed: ogni like, commento, post genera un evento su Kafka; gli endpoint consumer (consumer group `feed-update`) hanno 100+ istanze in parallelo (Competing Consumers) — ogni partizione Kafka è consumata da esattamente un consumer nel gruppo; il throughput è di miliardi di eventi al giorno; la separazione tra l'endpoint Kafka (tecnologia) e il feed service (business) permette di cambiare il broker senza toccare la business logic.

---

## Confronto: Polling vs Event-Driven Consumer

| Aspetto | Polling Consumer | Event-Driven Consumer |
|---------|-----------------|----------------------|
| **Latenza** | Alta (dipende dall'intervallo) | Bassa (notifica immediata) |
| **CPU** | Alta (polling continuo) | Bassa (idle quando non ci sono messaggi) |
| **Complessità** | Bassa | Media |
| **Ideal for** | Batch notturni, sistemi legacy | Real-time, alta frequenza |

---

## Best practice

1. **Commit manuale** — non usare auto-commit; committare l'offset solo dopo elaborazione con successo.
2. **Separazione tra endpoint e business logic** — l'endpoint non deve contenere business logic; solo deserializzazione, conversione, e delega.
3. **Idempotenza nel consumer** — in at-least-once delivery, lo stesso messaggio può arrivare due volte; il consumer deve gestirlo.
4. **Dead Letter Queue** — dopo N tentativi falliti, inviare il messaggio alla DLQ invece di bloccare il consumer.
5. **Competing Consumers per scalabilità** — più consumer sullo stesso consumer group per processare in parallelo.

---

## Anti-pattern e errori comuni

1. **Business logic nell'endpoint:** il `@KafkaListener` method contiene 200 righe di business logic → impossibile testare senza Kafka.
2. **Auto-commit abilitato:** auto.offset.commit=true → se il consumer crasha dopo il commit ma prima di completare l'elaborazione → messaggi persi.
3. **Nessun retry/DLQ:** se l'elaborazione fallisce → messaggio perso o consumer bloccato.

---

## Riferimenti

- *Enterprise Integration Patterns* — Gregor Hohpe, Bobby Woolf, "Message Endpoint" cap. 5
- Spring Kafka reference documentation — docs.spring.io
- Apache Kafka consumer documentation — kafka.apache.org

---

## Riepilogo

- Message Endpoint: adattatore tra la business logic applicativa e il canale di messaggistica
- Event-Driven Consumer (push): latenza bassa, CPU efficiente — preferito per real-time
- Polling Consumer: semplice ma latenza alta — per batch o sistemi legacy
- Competing Consumers: scalabilità orizzontale con consumer group
- Commit manuale + DLQ per gestione corretta di errori e retry

---

## Domande di verifica

1. Perché il Message Endpoint deve essere separato dalla business logic?
2. Qual è il rischio dell'auto-commit in Kafka e come si mitiga?
3. **(Scelta multipla)** Con 8 partizioni Kafka e un consumer group con 10 consumer, quanti consumer saranno attivi?
   - a) 10
   - b) 8 ✓
   - c) 1
   - d) Dipende dal load
4. Implementa un Message Endpoint robusto per un consumer Kafka che elabora ordini: gestisci i casi di errore tecnico (retry), errore di business (DLQ immediata), e messaggio malformato (DLQ con log).

<details>
<summary>Risposte attese</summary>

1. Separare il Message Endpoint dalla business logic porta questi vantaggi: (1) **Testabilità**: la business logic può essere testata con unit test senza bisogno di un broker Kafka reale; si testa solo passando un oggetto di dominio direttamente al service; (2) **Sostituibilità**: se si vuole passare da Kafka a RabbitMQ, si cambia solo l'endpoint (l'adapter) senza toccare la business logic; (3) **Single Responsibility**: l'endpoint si occupa di deserializzazione, conversion, ack/nack; il service si occupa della business logic; (4) **Riusabilità**: la stessa business logic può essere invocata sia da un endpoint Kafka, sia da un endpoint REST, sia da un endpoint schedulato; (5) **Chiarezza**: leggendo il service si capisce la business logic senza rumore tecnologico.
2. Con `auto.commit=true`, Kafka committa automaticamente l'offset ogni `auto.commit.interval.ms` (default 5 secondi) **indipendentemente dall'esito dell'elaborazione**. Scenario di rischio: (1) Kafka consegna il messaggio M al consumer a t=0; (2) auto-commit committa l'offset a t=2s (prima che l'elaborazione sia completa); (3) il consumer crasha a t=3s (elaborazione non completata); (4) al restart, Kafka non rilivera M (offset già committato) → messaggio perso definitivamente. Mitigazione: (1) `enable.auto.commit=false` — commit manuale; (2) chiamare `ack.acknowledge()` solo dopo che l'elaborazione è stata completata con successo; (3) se l'elaborazione fallisce, NON chiamare `ack.acknowledge()` → Kafka rilivera il messaggio.
3. b) — In Kafka, **ogni partizione è assegnata a esattamente un consumer nel consumer group**. Con 8 partizioni e 10 consumer: 8 consumer ricevono ciascuno una partizione, 2 consumer rimangono idle (senza partizioni assegnate). I consumer extra sono "standby" — se un consumer attivo crasha, Kafka fa rebalancing e assegna la sua partizione a uno dei consumer idle.
4. Implementazione robusta:

```java
@KafkaListener(topics = "order-events", groupId = "order-group")
public void onOrderEvent(ConsumerRecord<String, String> record, Acknowledgment ack) {
    
    OrderEvent event = null;
    try {
        // Passo 1: deserializzazione — errore tecnico se JSON malformato
        event = objectMapper.readValue(record.value(), OrderEvent.class);
    } catch (JsonProcessingException e) {
        // Messaggio malformato — non recuperabile; invia a DLQ e committa
        log.error("Malformed message at offset {} partition {} — sending to DLQ",
            record.offset(), record.partition(), e);
        dlqTemplate.send("orders-dlq-malformed", record.value());
        ack.acknowledge();  // non riprocessare
        return;
    }

    try {
        // Passo 2: elaborazione business logic
        orderService.processOrder(OrderMapper.toDomain(event));
        ack.acknowledge();  // successo
        
    } catch (BusinessValidationException e) {
        // Errore di business — non recuperabile con retry; DLQ immediata
        log.warn("Business validation failed for order {} — sending to DLQ: {}",
            event.getOrderId(), e.getMessage());
        dlqTemplate.send("orders-dlq-business", event);
        ack.acknowledge();  // non riprocessare
        
    } catch (Exception e) {
        // Errore tecnico — potrebbe essere transitorio; NON committare
        // Kafka riprocesserà dopo back-off
        // Il retry count è gestito da Spring Retry o dall'ErrorHandler
        log.error("Technical error for order {} — will retry",
            event.getOrderId(), e);
        // NON chiamare ack.acknowledge() → retry automatico
    }
}
```

</details>
