# Caratteristiche Principali dell'Architettura Event-Driven

← [Indice Event-Driven](../00_indice.md) | [Panoramica Pattern →](../event-driven-pattern/01_panoramica.md)

---

## Introduzione e motivazioni

L'**architettura event-driven** (EDA) struttura il sistema attorno alla produzione, trasmissione e consumo di **eventi** — fatti immutabili che descrivono qualcosa che è già accaduto. A differenza dei modelli request/response, i componenti sono **disaccoppiati nel tempo e nello spazio**: il producer non sa chi consuma il suo evento, né quando.

**Problema risolto:** nei sistemi tradizionali, i servizi si chiamano direttamente (REST, RPC) — un cambiamento nel servizio B richiede un aggiornamento nel servizio A. Con EDA, A pubblica un evento e non sa nulla di B, C, D che reagiscono.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Evento** | Fatto immutabile già accaduto: `OrderConfirmedEvent`, `PaymentReceivedEvent` |
| **Producer** | Componente che emette l'evento |
| **Consumer** | Componente che reagisce all'evento |
| **Channel / Topic** | Canale di trasmissione (Kafka topic, RabbitMQ exchange) |
| **Disaccoppiamento** | Producer e consumer non si conoscono direttamente |
| **Asincronia** | Il producer non aspetta la risposta del consumer |

---

## Come funziona

```mermaid
flowchart LR
    subgraph Produzione
        OS[Order Service\nProducer]
    end

    subgraph Broker
        T1[Topic:\norder.confirmed]
    end

    subgraph Consumo
        IS[Inventory Service\nConsumer A]
        PS[Payment Service\nConsumer B]
        NS[Notification Service\nConsumer C]
    end

    OS -->|OrderConfirmedEvent| T1
    T1 --> IS
    T1 --> PS
    T1 --> NS

    style OS fill:#fff3cd
    style T1 fill:#f0f0f0
    style IS fill:#d4edda
    style PS fill:#cce5ff
    style NS fill:#f8d7da
```

---

## Esempi di codice

```java
// *** Event-Driven: struttura base di un sistema EDA in Java ***

// 1. EVENTO: fatto immutabile, named al passato
public record OrderConfirmedEvent(
    String  orderId,
    String  customerId,
    BigDecimal totalAmount,
    Instant occurredOn
) implements DomainEvent {
    // Evento immutabile — record Java è ideale
    // Nome al passato: "Confirmed" (non "Confirm")
}

// 2. PRODUCER: pubblica eventi senza conoscere i consumer
@Component
public class OrderEventPublisher {
    private final KafkaTemplate<String, Object> kafka;

    // Pubblica su un topic Kafka — zero accoppiamento con i consumer
    public void publish(OrderConfirmedEvent event) {
        kafka.send("order.confirmed", event.orderId(), event);
        // Fire-and-forget: il producer non aspetta risposta
    }
}

// 3. CONSUMER A — Inventory Service: gestisce la prenotazione stock
@Component
public class InventoryEventHandler {

    @KafkaListener(topics = "order.confirmed", groupId = "inventory-service")
    public void on(OrderConfirmedEvent event) {
        // Reagisce autonomamente all'evento — choreography
        inventoryService.reserveStock(event.orderId());
    }
}

// 4. CONSUMER B — Notification Service: invia conferma email
@Component
public class NotificationEventHandler {

    @KafkaListener(topics = "order.confirmed", groupId = "notification-service")
    public void on(OrderConfirmedEvent event) {
        notificationService.sendOrderConfirmation(
            event.customerId(),
            event.orderId()
        );
        // Completamente indipendente dall'Inventory Consumer
    }
}

// 5. CONSUMER C — Analytics: aggiorna le metriche di business
@Component
public class AnalyticsEventHandler {

    @KafkaListener(topics = "order.confirmed", groupId = "analytics-service")
    public void on(OrderConfirmedEvent event) {
        // Un nuovo consumer può essere aggiunto senza modificare il Producer
        metricsService.recordOrderConfirmed(event.totalAmount(), event.occurredOn());
    }
}
```

---

## Caso d'uso reale

**Contesto:** LinkedIn Feed.  
Ogni azione utente (post, like, commento, connessione) genera un evento Kafka. Decine di consumer paralleli reagiscono: il feed service aggiorna la home degli amici, il notification service invia la push notification, il search index aggiorna l'indice, il recommendation engine aggiorna i suggerimenti. LinkedIn processa miliardi di eventi al giorno su Kafka. Aggiungere un nuovo consumer (es. nuovo sistema di analytics) richiede zero modifiche al producer.

---

## Confronto con architettura request/response

| Aspetto | Request/Response (REST) | Event-Driven |
|---------|------------------------|--------------|
| **Accoppiamento** | ❌ Forte (client conosce il server) | ✅ Basso (producer ignora i consumer) |
| **Temporale** | ❌ Sincrono (attende risposta) | ✅ Asincrono (fire and forget) |
| **Scalabilità** | ⚠️ Lineare | ✅ Fan-out automatico |
| **Tracciabilità** | ✅ Stack trace lineare | ❌ Flusso distribuito |
| **Semplicità** | ✅ Debug semplice | ❌ Più complesso da debuggare |
| **Aggiungere consumer** | ❌ Modifica producer | ✅ Zero modifiche al producer |

---

## Best practice

1. **Nomi eventi al passato** — `OrderConfirmed`, non `ConfirmOrder` (che è un Command).
2. **Eventi immutabili** — mai modificare un evento pubblicato; pubblicare un nuovo evento correttivo.
3. **Idempotenza dei consumer** — un evento potrebbe essere ricevuto più volte (at-least-once delivery); il consumer deve gestirlo senza side effect duplicati.
4. **Schema Registry** — usare Avro + Schema Registry (Confluent) per validare la compatibilità degli eventi nel tempo.
5. **Dead Letter Queue (DLQ)** — gli eventi che falliscono dopo N retry finiscono in DLQ per ispezione manuale.

---

## Anti-pattern e errori comuni

1. **Event-driven spaghetti:** troppi eventi con relazioni non documentate → impossibile capire il flusso del sistema.
2. **Evento con troppi dati:** payload enorme in ogni evento → overhead di serializzazione, violazione del principio di riservatezza.
3. **Coupling nascosto:** consumer che assume l'ordine degli eventi o la presenza di altri consumer → fragilità.

---

## Riferimenti

- *Enterprise Integration Patterns* — Hohpe & Woolf, Addison-Wesley
- *Designing Event-Driven Systems* — Ben Stopford, O'Reilly
- Confluent Platform — kafka.apache.org
- Martin Fowler, "What do you mean by 'Event-Driven'?" — martinfowler.com

---

## Riepilogo

- EDA: componenti comunicano tramite eventi immutabili su canali asincroni
- Disaccoppiamento spaziale e temporale: producer ignora chi e quando consuma
- Aggiungere consumer senza modificare il producer: apertura/chiusura (OCP)
- Complessità: tracciabilità e debug più difficili rispetto a REST diretto
- Essenziale: idempotenza dei consumer, schema versionato, DLQ

---

## Domande di verifica

1. Qual è la differenza tra un Evento e un Command nel contesto EDA?
2. Cosa significa "idempotenza" per un consumer di eventi? Fai un esempio.
3. **(Scelta multipla)** In un'architettura event-driven, aggiungere un nuovo consumer richiede:
   - a) Modificare il producer per notificare il nuovo consumer
   - b) Nessuna modifica al producer — il consumer si iscrive al topic ✓
   - c) Una nuova API REST nel producer
   - d) Modificare tutti gli altri consumer esistenti
4. Elenca 3 scenari in cui preferiresti REST sincrono all'architettura event-driven.

<details>
<summary>Risposte attese</summary>

1. **Evento:** fatto già accaduto nel sistema — immutabile, descrive il passato (`OrderConfirmedEvent`, `PaymentReceivedEvent`). Il producer non sa chi lo leggerà né quando. È una notifica. **Command:** richiesta di fare qualcosa in futuro — è un imperativo (`ConfirmOrderCommand`, `SendEmailCommand`). Ha un destinatario specifico. La differenza chiave: l'evento è un fatto (passato, immutabile), il command è un'istruzione (futuro, può essere rifiutata). In EDA il producer pubblica eventi; i consumer reagiscono con azioni interne (che possono includere comandi ad altri sistemi).
2. **Idempotenza:** un'operazione è idempotente se eseguirla N volte produce lo stesso risultato che eseguirla 1 volta. Per un consumer di eventi: se l'evento `OrderConfirmedEvent(orderId=123)` arriva due volte (at-least-once delivery di Kafka), processarlo due volte non deve creare duplicati. Esempio: `NotificationEventHandler` che invia un'email di conferma. Senza idempotenza: il cliente riceve 2 email. Con idempotenza: prima di inviare, controlla `sentNotifications.contains(event.orderId())` — se già inviata, skip. Implementazione tipica: tabella `processed_events` con `event_id UNIQUE` — INSERT ON CONFLICT DO NOTHING prima di processare.
3. b)
4. Scenari dove preferire REST sincrono: (1) **Query con risposta immediata necessaria:** `GET /api/v1/products/123` — il client ha bisogno del dato adesso per renderizzare la pagina; un evento asincrono non ha senso; (2) **Validazione bloccante:** l'utente compila un form e deve sapere immediatamente se il codice fiscale è valido; un evento che risponde "dopo" peggiora l'UX; (3) **Operazioni transazionali semplici con forte consistenza:** aggiornare il profilo utente e mostrare subito il nuovo profilo — la consistenza eventuale del modello event-driven creerebbe confusione (l'utente vede ancora il vecchio profilo dopo il salvataggio).

</details>
