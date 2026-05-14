# Publish-Subscribe Channel

← [Point-to-Point](../point-to-point/01_point-to-point.md) | [Message Bus →](../message-bus/01_message-bus.md)

---

## Introduzione e motivazioni

Il **Publish-Subscribe Channel** permette a un publisher di inviare un messaggio a **tutti i subscriber interessati** simultaneamente. A differenza del Point-to-Point, ogni subscriber riceve una propria copia del messaggio. Il pattern implementa un **disaccoppiamento** totale: il publisher non sa chi sono i subscriber; i subscriber non sanno chi è il publisher.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Publisher** | Pubblica eventi su un canale senza conoscere i subscriber |
| **Subscriber** | Si iscrive a un canale per ricevere eventi di interesse |
| **Topic** | Il canale di Pub/Sub — Kafka topic, RabbitMQ fanout exchange |
| **Durable Subscription** | Il subscriber riceve anche i messaggi arrivati durante il downtime |
| **Fan-out** | Un messaggio viene consegnato a N subscriber |

---

## Come funziona

```mermaid
flowchart LR
    PUB[Publisher\nOrder Service] -->|OrderConfirmedEvent| TOPIC[(Topic\norder-confirmed)]

    TOPIC -->|copia 1| SUB1[Subscriber 1\nNotification\nService\ninvia email]
    TOPIC -->|copia 2| SUB2[Subscriber 2\nInventory\nService\nscala stock]
    TOPIC -->|copia 3| SUB3[Subscriber 3\nLoyalty\nService\nassegna punti]
    TOPIC -->|copia 4| SUB4[Subscriber 4\nAnalytics\nService\naggiorna KPI]

    note1[Publisher non conosce\ni subscriber\nI subscriber non si\nconoscono tra loro] -.-> TOPIC
```

---

## Esempi di codice

```java
// *** PUBLISHER — pubblica eventi senza conoscere i subscriber ***

@Service
public class OrderService {

    @Autowired private KafkaTemplate<String, OrderConfirmedEvent> kafkaTemplate;

    public void confirmOrder(String orderId) {
        order.confirm();
        repository.save(order);

        // Pubblica l'evento — non sa chi lo consumerà
        kafkaTemplate.send("order-confirmed", orderId,
            new OrderConfirmedEvent(
                orderId,
                order.getCustomerId(),
                order.getTotalAmount(),
                Instant.now()
            )
        );
        // Il publisher non sa di email, inventory, loyalty, analytics
    }
}

// *** SUBSCRIBER 1 — Notification Service ***
@Component
@KafkaListener(topics = "order-confirmed", groupId = "notification-service")
public class NotificationSubscriber {

    @Autowired private EmailService emailService;

    public void onOrderConfirmed(OrderConfirmedEvent event) {
        // Subscriber 1: reagisce inviando la email di conferma
        emailService.sendOrderConfirmation(
            event.getCustomerId(),
            event.getOrderId()
        );
    }
}

// *** SUBSCRIBER 2 — Inventory Service ***
@Component
@KafkaListener(topics = "order-confirmed", groupId = "inventory-service")
public class InventorySubscriber {

    @Autowired private InventoryService inventoryService;

    public void onOrderConfirmed(OrderConfirmedEvent event) {
        // Subscriber 2: scala lo stock per i prodotti ordinati
        inventoryService.decreaseStock(event.getOrderId());
    }
}

// *** SUBSCRIBER 3 — Loyalty Service ***
@Component
@KafkaListener(topics = "order-confirmed", groupId = "loyalty-service")
public class LoyaltySubscriber {

    @Autowired private LoyaltyService loyaltyService;

    public void onOrderConfirmed(OrderConfirmedEvent event) {
        // Subscriber 3: assegna punti fedeltà
        loyaltyService.awardPoints(
            event.getCustomerId(),
            event.getTotalAmount()
        );
    }
}
// Ogni subscriber ha un groupId DIVERSO → tutti ricevono ogni messaggio
// Se si aggiunge un nuovo subscriber (es. analytics), non si tocca il publisher
```

---

## Caso d'uso reale

**Contesto:** Spotify — Pub/Sub per aggiornamenti in tempo reale.  
Quando un utente Spotify ascolta una canzone, l'evento `SongPlayedEvent` viene pubblicato su un topic Kafka. Ogni subscriber lo consuma in modo indipendente: (1) **Recommendation service**: aggiorna il modello di raccomandazione dell'utente; (2) **Royalty service**: registra il play per il calcolo delle royalty all'artista; (3) **Analytics service**: aggiorna le statistiche di ascolto (Spotify Wrapped); (4) **Social service**: aggiorna il feed degli amici ("Marco sta ascoltando..."). Aggiungere un nuovo subscriber (es. "mood detection") non richiede nessuna modifica al publisher.

---

## Confronto: Pub/Sub vs Point-to-Point

| Aspetto | Publish-Subscribe | Point-to-Point |
|---------|------------------|----------------|
| **Destinatari** | Tutti i subscriber | Un solo consumer |
| **Messaggio** | Fan-out N copie | Elaborato una volta |
| **Accoppiamento** | Minimo | Basso (esplicito) |
| **Ideal for** | Notifiche, eventi di dominio | Comandi, task queue |

---

## Best practice

1. **Consumer group diverso per ogni subscriber** — in Kafka, stesso groupId = Point-to-Point; groupId diverso per ogni subscriber = Pub/Sub.
2. **Schema registry** — eventi condivisi tra molti subscriber devono avere uno schema stabile e versionato (Avro + Confluent Schema Registry).
3. **Non accoppiare tramite l'evento** — l'evento deve contenere solo le informazioni necessarie, non il modello di dominio completo del publisher.
4. **Durable subscription** — configurare retention adeguata nel broker per i subscriber che possono andare down.
5. **Subscriber indipendenti** — ogni subscriber deve funzionare anche se gli altri subscriber sono down.

---

## Anti-pattern e errori comuni

1. **Fat event:** pubblicare l'intero stato dell'entità nell'evento invece dei soli dati necessari → coupling tra publisher e subscriber tramite lo schema dell'evento.
2. **Event ordering dipendente:** un subscriber che assume un ordine specifico degli eventi senza gestirlo esplicitamente → comportamento non deterministico.
3. **Subscriber che si chiamano tra loro dopo aver ricevuto l'evento:** crea catene di dipendenza implicite — se un subscriber fallisce, blocca gli altri.

---

## Riferimenti

- *Enterprise Integration Patterns* — Gregor Hohpe, Bobby Woolf, "Publish-Subscribe Channel"
- *Designing Event-Driven Systems* — Ben Stopford, O'Reilly 2018 (free)
- Kafka consumer groups documentation — kafka.apache.org

---

## Riepilogo

- Publish-Subscribe: un publisher, N subscriber — ogni subscriber riceve ogni messaggio
- Il disaccoppiamento è totale: publisher e subscriber non si conoscono
- In Kafka: consumer group distinto per ogni subscriber = Pub/Sub
- Ideale per eventi di dominio — nuovi subscriber si aggiungono senza modificare il publisher
- Schema Registry per gestire l'evoluzione degli eventi condivisi

---

## Domande di verifica

1. Come si realizza la semantica Pub/Sub su Kafka, che è fondamentalmente un log?
2. Cosa si intende per "fat event" e perché è un anti-pattern?
3. **(Scelta multipla)** Un sistema Pub/Sub ha un topic con 5 subscriber. Se si aggiunge un 6° subscriber, cosa succede al publisher?
   - a) Il publisher deve essere modificato per inviare anche al 6° subscriber
   - b) Il publisher non subisce nessuna modifica ✓
   - c) Il publisher deve aumentare il numero di copie del messaggio
   - d) Il publisher deve essere notificato che c'è un nuovo subscriber
4. Progetta il sistema Pub/Sub per una piattaforma di e-commerce: definisci gli eventi principali del dominio ordini, i subscriber per ogni evento, e il formato minimo dell'evento (quali campi includere).

<details>
<summary>Risposte attese</summary>

1. Kafka implementa la semantica Pub/Sub tramite i **Consumer Group** e il meccanismo di **offset per consumer group**: (1) Kafka è un log immutabile — ogni messaggio scritto nel topic è persistente e leggibile da chiunque, multiple volte; (2) ogni consumer group mantiene il proprio offset per ogni partizione — due consumer group diversi leggono lo stesso topic dall'inizio in modo completamente indipendente; (3) un consumer group con subscriber A e un consumer group con subscriber B ricevono entrambi tutti i messaggi, indipendentemente; (4) questo è diverso da una queue dove il messaggio è "consumato" (eliminato) dopo la prima lettura. La semantica in Kafka: **1 consumer group = Point-to-Point** (i consumer del gruppo si dividono i messaggi); **N consumer group = Pub/Sub** (ogni group riceve tutti i messaggi). Un messaggio in Kafka rimane leggibile per il periodo di retention configurato (es. 7 giorni), quindi anche i subscriber che vanno down possono "recuperare" i messaggi persi.
2. Un **fat event** (evento grasso) è un evento che contiene molti dati — spesso l'intero stato dell'entità — invece dei soli dati necessari per notificare il fatto accaduto. Esempio di fat event per `OrderConfirmedEvent`: include l'intero oggetto Order con tutti gli item, il cliente completo con storico, l'indirizzo completo, i dettagli di pagamento, le note interne, ecc. Perché è un anti-pattern: (1) **Coupling**: i subscriber dipendono dallo schema completo del publisher — se il publisher aggiunge un campo o cambia un tipo, tutti i subscriber devono essere aggiornati; (2) **Privacy/Security**: il fat event potrebbe contenere dati sensibili (es. dettagli carta di credito) che non tutti i subscriber dovrebbero vedere; (3) **Payload size**: messaggi grandi aumentano il throughput richiesto al broker; (4) **Stale data**: se il subscriber elabora l'evento in ritardo, i dati "fat" potrebbero non essere più attuali. Soluzione: evento snello con solo l'ID e i dati strettamente necessari; se il subscriber ha bisogno di più dati, li recupera tramite API.
3. b)
4. Design Pub/Sub per e-commerce: **EVENTO 1: `OrderCreatedEvent`**: `{orderId, customerId, totalAmount, itemCount, createdAt}`; Subscriber: Analytics (KPI), Fraud Detection (analisi real-time). **EVENTO 2: `OrderConfirmedEvent`**: `{orderId, customerId, totalAmount, createdAt}`; Subscriber: Notification (email conferma), Inventory (scala stock), Loyalty (assegna punti), Analytics (conversione). **EVENTO 3: `OrderShippedEvent`**: `{orderId, customerId, trackingNumber, estimatedDelivery, shippedAt}`; Subscriber: Notification (email spedizione con tracking), Customer Support (aggiorna ticket), Analytics (KPI spedizioni). **EVENTO 4: `OrderDeliveredEvent`**: `{orderId, customerId, deliveredAt}`; Subscriber: Notification (email consegna + review request), Loyalty (punti bonus per prima consegna), Analytics. **EVENTO 5: `OrderCancelledEvent`**: `{orderId, customerId, reason, cancelledAt}`; Subscriber: Notification (email cancellazione), Inventory (rilascia stock riservato), Payment (rimborso), Loyalty (revoca punti), Analytics. **Formato minimo degli eventi**: ogni evento include solo `orderId` e `customerId` + i campi specifici dell'evento; i subscriber che hanno bisogno di dettagli aggiuntivi (es. items per l'inventory) li recuperano dall'Order Service tramite API.

</details>
