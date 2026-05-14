# Event Message

← [Command Message](../command-message/01_command-message.md) | [Request-Reply →](../request-reply/01_request-reply.md)

---

## Introduzione e motivazioni

L'**Event Message** è un messaggio che notifica che **qualcosa è accaduto** nel sistema. A differenza del Command Message che dice "fai X", l'evento dice "X è successo". Il publisher non sa e non vuole sapere chi reagirà all'evento. Questo è il fondamento dell'**architettura event-driven**: i componenti si disaccoppiano comunicando tramite eventi del passato.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Event Message** | Notifica immutabile di un fatto accaduto nel dominio |
| **Domain Event** | Evento che rappresenta qualcosa di significativo per il business |
| **Event Schema** | Struttura dell'evento (versioned, backward-compatible) |
| **Event Sourcing** | Pattern che usa gli eventi come fonte di verità dello stato |
| **Thin Event** | Evento con solo l'ID dell'entità — il subscriber recupera i dettagli |

---

## Come funziona

```mermaid
flowchart LR
    PUB[Publisher\nOrder Service] -->|OrderShippedEvent <br> orderId, shippedAt, carrier| TOPIC[(Topic\norder-events)]

    TOPIC -->|copia indipendente| SUB1[Email Service\nNotifica cliente]
    TOPIC -->|copia indipendente| SUB2[Tracking Service\nCrea tracking record]
    TOPIC -->|copia indipendente| SUB3[Analytics\nAggiorna KPI]
    TOPIC -->|copia indipendente| SUB4[Customer Support\nAggiorna ticket]

    note1["L'evento è immutabile\nX è accaduto nel passato\nNon può essere 'rifiutato'"] -.-> TOPIC
```

---

## Esempi di codice

```java
// *** EVENT MESSAGE — struttura e pubblicazione ***

// EVENTO DI DOMINIO — immutabile, descrive un fatto passato
public record OrderShippedEvent(
    // METADATI DELL'EVENTO (obbligatori per tutti gli eventi)
    String  eventId,      // UUID univoco dell'evento
    String  eventType,    // "OrderShipped" — per routing e filtering
    int     eventVersion, // versioning per evoluzione dello schema
    Instant occurredAt,   // quando è accaduto (non quando è pubblicato)
    String  publishedBy,  // servizio che ha pubblicato

    // DATI DELL'EVENTO — il minimo necessario
    String  orderId,
    String  customerId,
    String  carrier,         // "DHL", "UPS", "GLS"
    String  trackingNumber,
    Instant estimatedDelivery
) {
    // Factory — garantisce i metadati obbligatori
    public static OrderShippedEvent of(Order order, ShipmentInfo shipment) {
        return new OrderShippedEvent(
            UUID.randomUUID().toString(),
            "OrderShipped",
            1,   // versione corrente dello schema
            Instant.now(),
            "order-service",
            order.getId(),
            order.getCustomerId(),
            shipment.getCarrier(),
            shipment.getTrackingNumber(),
            shipment.getEstimatedDelivery()
        );
    }
}

// PUBLISHER — pubblica l'evento dopo aver modificato lo stato
@Service
public class ShipmentService {

    @Autowired private OrderRepository   orderRepository;
    @Autowired private EventPublisher    eventPublisher;

    @Transactional
    public void shipOrder(String orderId, ShipmentInfo shipment) {
        Order order = orderRepository.findById(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));

        // 1. Modifica lo stato (side effect principale)
        order.markAsShipped(shipment);
        orderRepository.save(order);

        // 2. Pubblica l'evento (after commit — Transactional Outbox pattern)
        OrderShippedEvent event = OrderShippedEvent.of(order, shipment);
        eventPublisher.publish("order-events", event);
        // I subscriber reagiranno in modo asincrono e indipendente
    }
}

// SUBSCRIBER — reagisce all'evento in modo indipendente
@Component
public class TrackingEventSubscriber {

    @Autowired private TrackingRepository trackingRepository;

    @KafkaListener(topics = "order-events",
                   groupId = "tracking-service",
                   filter  = "orderShippedFilter")
    public void onOrderShipped(OrderShippedEvent event) {
        // Ogni subscriber decide come reagire all'evento
        // Il publisher non sa che questo subscriber esiste
        trackingRepository.create(TrackingRecord.builder()
            .orderId(event.orderId())
            .trackingNumber(event.trackingNumber())
            .carrier(event.carrier())
            .estimatedDelivery(event.estimatedDelivery())
            .build()
        );
    }
}

// VERSIONING DEGLI EVENTI — gestire l'evoluzione dello schema
// v1: OrderShippedEvent {orderId, customerId, carrier, trackingNumber}
// v2: OrderShippedEvent aggiunge estimatedDelivery (campo opzionale in v1)

// CONSUMER backward-compatible — gestisce entrambe le versioni
@KafkaHandler
public void onOrderShippedV1orV2(OrderShippedEvent event) {
    // estimatedDelivery è null se v1, valorizzato se v2
    if (event.estimatedDelivery() != null) {
        // logica specifica v2
    }
    // logica comune v1+v2
}
```

---

## Caso d'uso reale

**Contesto:** GitHub — eventi webhook per CI/CD pipeline.  
GitHub pubblica eventi su webhook quando avvengono azioni nel repository: `PushEvent`, `PullRequestEvent`, `IssueEvent`. Ogni piattaforma di CI/CD (Jenkins, CircleCI, GitHub Actions) si registra come subscriber agli eventi. Quando un developer fa push: GitHub pubblica `PushEvent {repo, branch, commitSha, pusher}`; Jenkins avvia la build; CircleCI avvia i test; Slack riceve la notifica. GitHub non sa e non si preoccupa di quanti o quali sistemi sono registrati. La struttura immutabile degli eventi è documentata pubblicamente (Event Schema) per permettere ai terzi di integrarsi.

---

## Confronto: Thin Event vs Fat Event

| Aspetto | Thin Event | Fat Event |
|---------|-----------|-----------|
| **Payload** | Solo ID + dati minimi | Stato completo dell'entità |
| **Coupling** | Basso | Alto (schema dell'entità) |
| **Privacy** | Alta | Rischio di esporre dati sensibili |
| **Chiamate aggiuntive** | Il subscriber deve fare API call | Nessuna |
| **Usare quando** | I subscriber hanno esigenze diverse | Tutti i subscriber hanno le stesse esigenze |

---

## Best practice

1. **Nomi al passato** — gli eventi si nominano al passato: `OrderShipped`, `PaymentCompleted`, non `ShipOrder`.
2. **Immutabilità** — gli eventi non vengono mai modificati dopo la pubblicazione; descrivono la storia immutabile del sistema.
3. **Versioning esplicito** — includere `eventVersion` per gestire l'evoluzione dello schema senza rompere i consumer.
4. **occurredAt vs publishedAt** — includere quando l'evento è accaduto nel dominio (es. orario dell'acquisto), non solo quando è stato pubblicato.
5. **Schema Registry** — registrare lo schema di ogni evento; i consumer non devono fidarsi del formato senza validazione.

---

## Anti-pattern e errori comuni

1. **Evento con logica:** il publisher decide nel payload "cosa devono fare" i subscriber — es. `OrderShippedEvent {notifyByEmail: true, updateInventory: false}` → l'evento diventa un comando mascherato; il publisher viola l'Open/Closed.
2. **Mutable event:** modificare un evento già pubblicato per "correggerlo" → la storia del sistema diventa inconsistente; usare un evento compensatorio (`OrderShipmentCorrectedEvent`).
3. **Evento senza contesto:** `Event {id: "abc"}` senza dati aggiuntivi → ogni subscriber deve fare N+1 query per recuperare i dati → inefficiente.

---

## Riferimenti

- *Enterprise Integration Patterns* — Gregor Hohpe, Bobby Woolf, "Event Message"
- Martin Fowler, "Domain Event" — martinfowler.com
- *Designing Event-Driven Systems* — Ben Stopford, O'Reilly 2018

---

## Riepilogo

- Event Message: notifica immutabile che qualcosa è accaduto — passato, non futuro
- Il publisher non conosce né si preoccupa dei subscriber
- Nomina al passato: `OrderShipped`, `PaymentCompleted`
- Versioning obbligatorio per l'evoluzione dello schema senza breaking changes
- Thin event (solo dati chiave) vs Fat event (stato completo) — scegliere in base ai subscriber

---

## Domande di verifica

1. Perché gli eventi sono considerati immutabili e come si gestiscono gli errori nei dati di un evento già pubblicato?
2. Qual è la differenza tra `occurredAt` e `publishedAt` in un evento e perché entrambi sono utili?
3. **(Scelta multipla)** Un evento `OrderShippedEvent` contiene `{notifyCustomer: true, updateInventory: false}`. Qual è il problema?
   - a) Il nome dell'evento non è al passato
   - b) L'evento contiene istruzioni su cosa fare — è un comando mascherato ✓
   - c) Il payload è troppo piccolo
   - d) Manca l'eventId
4. Il team vuole aggiungere un campo `deliveryInstructions` all'evento `OrderCreatedEvent` già in uso da 5 subscriber. Descrivi come fare in modo backward-compatible senza rompere i subscriber esistenti.

<details>
<summary>Risposte attese</summary>

1. Gli eventi sono immutabili perché rappresentano **fatti storici** — cose che sono accadute nel mondo reale e che non possono essere "non accadute". Un ordine è stato spedito → questo fatto è permanente. Modificare un evento già pubblicato violerebbe l'integrità della storia del sistema: (a) subscriber che hanno già processato l'evento hanno già agito sulla base del dato originale; (b) chi ha fatto replay degli eventi per ricostruire lo stato avrebbe risultati diversi su replay successivi. **Gestione degli errori**: se un evento contiene dati errati (es. tracking number sbagliato), non si modifica l'evento → si pubblica un nuovo evento compensatorio: `OrderShipmentCorrectedEvent {orderId, correctedTrackingNumber, originalTrackingNumber, correctionReason, correctedAt}`. I subscriber ricevono entrambi gli eventi e applicano la correzione. Questo mantiene la traccia storica completa: "prima era così, poi è stato corretto".
2. **`occurredAt`** — il timestamp di quando il fatto è accaduto nel dominio di business. Esempio: l'ordine è stato spedito alle 14:30 dal magazzino (operatore che ha scansionato il pacco). Questo è il dato business-meaningful. **`publishedAt`** — il timestamp di quando il messaggio è stato effettivamente pubblicato nel broker. Può essere diverso da `occurredAt` per: (a) **retry/replay**: se il sistema era down e ripubblica eventi in batch, `publishedAt` sarà ore dopo `occurredAt`; (b) **latenza applicativa**: tra l'azione e la pubblicazione dell'evento può passare del tempo. Perché entrambi sono utili: `occurredAt` è usato per la business logic (calcolare la latenza di spedizione, verificare SLA); `publishedAt` è usato per il debugging tecnico (capire quando il messaggio ha attraversato il broker, calcolare il consumer lag, confrontare con i log del broker).
3. b)
4. Aggiunta backward-compatible di `deliveryInstructions`: **Step 1 — Rendere il campo opzionale nel schema**: aggiornare lo schema Avro/JSON Schema: `deliveryInstructions: {type: "string", nullable: true, default: null}`; il campo è opzionale con default null; i subscriber che non leggono il campo non si rompono. **Step 2 — Aggiornare il publisher**: il publisher popola `deliveryInstructions` quando disponibile, lascia null se assente; incrementa `eventVersion` da 1 a 2 (o mantiene 1 se il campo è davvero opzionale e non breaking). **Step 3 — Comunicare agli subscriber**: notificare i 5 subscriber team che c'è un nuovo campo opzionale disponibile; ognuno può scegliere quando iniziare a leggere il campo. **Step 4 — Aggiornare lo Schema Registry**: pubblicare la nuova versione dello schema; configurare la compatibility strategy come BACKWARD_COMPATIBLE (i consumer v1 possono leggere messaggi v2). **Regola d'oro per la backward compatibility**: (a) si può aggiungere un campo opzionale → compatible; (b) non si può rimuovere un campo esistente → breaking change; (c) non si può rendere obbligatorio un campo che era opzionale → breaking change; (d) non si può cambiare il tipo di un campo → breaking change. Per le breaking changes vere: incrementare la versione major (v2) e mantenere entrambe le versioni in parallelo durante la transizione.

</details>
