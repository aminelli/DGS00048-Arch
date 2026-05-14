# Message Router

← [Pipe and Filter](../pipe-and-filter/01_pipe-and-filter.md) | [Message Endpoint →](../message-endpoint/01_message-endpoint.md)

---

## Introduzione e motivazioni

Il **Message Router** è il pattern che **instrada i messaggi verso il canale di destinazione corretto** in base a criteri applicativi: il tipo di messaggio, il contenuto, la priorità, il destinatario. Separare la logica di routing dal business logic del consumer è fondamentale per costruire sistemi di messaggistica flessibili ed estendibili.

---

## Concetti chiave

| Variante | Descrizione |
|---------|-------------|
| **Content-Based Router** | Instrada in base al contenuto del messaggio |
| **Message Filter** | Scarta i messaggi che non soddisfano criteri |
| **Dynamic Router** | Il destinatario si registra dinamicamente |
| **Recipient List** | Invia a multipli destinatari in base a regole |

---

## Come funziona

```mermaid
flowchart TD
    IN[Input Channel\norder-events] --> ROUTER[Message Router\nContent-Based]

    ROUTER -->|type=STANDARD\nvalue < 1000€| STANDARD[standard-orders\nTopic]
    ROUTER -->|type=PREMIUM\nOR value >= 1000€| PREMIUM[premium-orders\nTopic]
    ROUTER -->|type=INTERNATIONAL\ncountry != IT| INTL[international-orders\nTopic]
    ROUTER -->|unknown type| DLQ[Dead Letter Queue]

    STANDARD --> SC[Standard\nFulfillment\nService]
    PREMIUM --> PC[Premium\nFulfillment\nService\nhigh SLA]
    INTL --> IC[International\nFulfillment\nService\ndoganale]
```

---

## Esempi di codice

```java
// *** CONTENT-BASED ROUTER — instrada in base al tipo di ordine ***

@Component
public class OrderRouter {

    @Autowired private KafkaTemplate<String, OrderEvent> kafkaTemplate;

    // COSTANTI per i topic di destinazione
    private static final String TOPIC_STANDARD      = "standard-orders";
    private static final String TOPIC_PREMIUM       = "premium-orders";
    private static final String TOPIC_INTERNATIONAL = "international-orders";
    private static final String TOPIC_DLQ           = "orders-dlq";

    @KafkaListener(topics = "order-events")
    public void route(OrderEvent event) {
        String destinationTopic = determineDestination(event);
        kafkaTemplate.send(destinationTopic, event.getOrderId(), event);
        log.info("Routed order {} to topic {}", event.getOrderId(), destinationTopic);
    }

    // LOGICA DI ROUTING — separata dal meccanismo di invio
    private String determineDestination(OrderEvent event) {
        // Ordine internazionale: paese != IT → richiede gestione doganale
        if (event.getShippingCountry() != null &&
                !event.getShippingCountry().equalsIgnoreCase("IT")) {
            return TOPIC_INTERNATIONAL;
        }
        // Ordine premium: valore > 1000€ o cliente VIP
        if (event.getTotalAmount().compareTo(BigDecimal.valueOf(1000)) >= 0
                || event.isVipCustomer()) {
            return TOPIC_PREMIUM;
        }
        // Ordine standard: tutto il resto
        if (event.getOrderType() == OrderType.STANDARD ||
                event.getOrderType() == OrderType.EXPRESS) {
            return TOPIC_STANDARD;
        }
        // Tipo sconosciuto → Dead Letter Queue
        log.warn("Unknown order type {} for order {} — sending to DLQ",
            event.getOrderType(), event.getOrderId());
        return TOPIC_DLQ;
    }
}

// *** RECIPIENT LIST ROUTER — invia a più destinatari in base a regole ***
@Component
public class NotificationRouter {

    @Autowired private KafkaTemplate<String, NotificationEvent> kafkaTemplate;

    // Invia la notifica a TUTTI i canali pertinenti (email, SMS, push, dashboard)
    @KafkaListener(topics = "order-status-changed")
    public void routeNotification(OrderStatusChangedEvent event) {
        // Determina TUTTI i canali di notifica applicabili
        List<String> channels = determineNotificationChannels(event);

        // Invia a ciascun canale — Recipient List pattern
        for (String channel : channels) {
            kafkaTemplate.send("notification-" + channel,
                new NotificationEvent(event.getCustomerId(), event, channel));
        }
    }

    private List<String> determineNotificationChannels(OrderStatusChangedEvent event) {
        List<String> channels = new ArrayList<>();

        // Email: sempre per qualsiasi cambio di stato
        channels.add("email");

        // SMS: solo per SHIPPED e DELIVERED
        if (event.getNewStatus() == OrderStatus.SHIPPED ||
                event.getNewStatus() == OrderStatus.DELIVERED) {
            channels.add("sms");
        }

        // Push notification: se il cliente ha l'app installata
        if (event.isAppUser()) {
            channels.add("push");
        }

        // Dashboard admin: solo per FAILED
        if (event.getNewStatus() == OrderStatus.FAILED) {
            channels.add("admin-dashboard");
        }

        return channels;
    }
}
```

---

## Caso d'uso reale

**Contesto:** Amazon — instradamento ordini per tipo e fulfillment center.  
Amazon usa Message Router per instradare gli ordini ai fulfillment center corretti: ordini con prodotti fisici → warehouse più vicino al cliente (geolocation routing); prodotti digitali (ebook, MP3) → digital delivery service; ordini Prime con delivery same-day → fulfillment center dedicato in città; ordini Marketplace (venduti da terzi) → routing al seller con la logistica separata. Il router è basato su regole configurabili (non hardcoded) aggiornabili in real-time senza deploy.

---

## Confronto: Content-Based Router vs Recipient List

| Aspetto | Content-Based Router | Recipient List |
|---------|---------------------|---------------|
| **Destinatari** | Esattamente uno | Da zero a N |
| **Logica** | Condizioni mutualmente esclusive | Condizioni indipendenti |
| **Uso tipico** | Routing per tipo/priorità | Notifiche multicanale |

---

## Best practice

1. **Router configurabile, non hardcoded** — le regole di routing devono essere in configurazione esterna (database o config file) per permettere modifiche senza deploy.
2. **Dead Letter Queue sempre** — ogni messaggio non instradabile deve finire in una DLQ, mai scartato silenziosamente.
3. **Logging del routing** — loggare la decisione di routing per ogni messaggio (da dove, verso dove, quale regola).
4. **Router stateless** — il router non deve mantenere stato — le regole di routing devono essere pure funzioni.
5. **Test delle regole di routing** — le routing rules devono essere testate unitariamente come pure funzioni.

---

## Anti-pattern e errori comuni

1. **Router con business logic:** il router non solo instrada ma elabora il messaggio → violazione del Single Responsibility; il router diventa un collo di bottiglia.
2. **Regole di routing hardcoded:** `if (type == "PREMIUM")` nel codice → ogni nuova regola richiede un deploy.
3. **Nessun fallback per messaggi non instradabili:** il router lancia un'exception → messaggio perso o pipeline bloccata.

---

## Riferimenti

- *Enterprise Integration Patterns* — Gregor Hohpe, Bobby Woolf, "Message Router" cap. 7
- Apache Camel routing DSL — camel.apache.org
- Spring Integration Router — docs.spring.io/spring-integration

---

## Riepilogo

- Message Router: instrada messaggi al canale corretto in base al contenuto o ad altri criteri
- Content-Based Router: un solo destinatario per messaggio; regole mutualmente esclusive
- Recipient List: multipli destinatari per lo stesso messaggio
- Regole di routing configurabili esternamente — non hardcoded nel codice
- Dead Letter Queue per messaggi non instradabili

---

## Domande di verifica

1. Qual è la differenza tra Content-Based Router e Recipient List?
2. Perché le regole di routing non devono essere hardcoded nel codice?
3. **(Scelta multipla)** Un Message Router riceve un messaggio con tipo sconosciuto. Qual è la gestione corretta?
   - a) Lancia un'exception che blocca il sistema
   - b) Scarta il messaggio silenziosamente
   - c) Invia il messaggio a una Dead Letter Queue con log dell'errore ✓
   - d) Invia il messaggio a tutti i canali disponibili
4. Progetta un Message Router per un sistema di gestione ticket IT: i ticket arrivano da web, email e telefono; possono essere di tipo Bug, Feature Request, Security Issue, Billing. Definisci le regole di routing con priorità e destinatari.

<details>
<summary>Risposte attese</summary>

1. **Content-Based Router** invia il messaggio a **esattamente un** destinatario: esamina il messaggio e seleziona il canale corretto tra una lista di possibili destinatari; le condizioni di routing sono mutualmente esclusive (un messaggio può finire in un solo canale). Esempio: un ordine è STANDARD oppure PREMIUM oppure INTERNATIONAL — non può essere in due categorie contemporaneamente. **Recipient List** invia lo stesso messaggio a **zero o più destinatari simultaneamente**: determina una lista di canali per ogni messaggio; le condizioni non sono mutualmente esclusive (un messaggio può andare in N canali). Esempio: una notifica di ordine spedito va a email (sempre) + SMS (se la spedizione è Express) + push notification (se ha l'app) — può andare a tutti e tre. Content-Based Router è esclusivo; Recipient List è inclusivo.
2. Le regole hardcoded causano: (1) **Deploy per ogni cambio di regola**: se si vuole aggiungere un nuovo tipo di ordine "SUBSCRIPTION", serve un deploy in produzione con tutti i rischi connessi; (2) **Mancanza di auditability**: non c'è storico delle modifiche alle regole di routing (solo il git blame); (3) **Rigidità**: in sistemi grandi, le regole di routing cambiano frequentemente (nuovi mercati, nuovi servizi); hardcoding le rende lente da aggiornare; (4) **Impossibilità di A/B testing**: non si può testare una nuova regola su una percentuale di traffico. Con regole esternalizzate (DB, config service): aggiornamento in real-time senza deploy; storico delle modifiche; A/B testing di nuove regole; diversi comportamenti per environment (dev/staging/prod).
3. c)
4. Router per sistema ticket IT: **Input**: topic `tickets-incoming` — tutti i ticket da qualsiasi source. **Router Rules** (priorità decrescente, prima regola che matcha vince): Regola 1 — `type=SECURITY_ISSUE` → topic `tickets-security` (Security Team, SLA: 1 ora, 24/7, PagerDuty alert immediato); Regola 2 — `type=BUG AND severity=CRITICAL` → topic `tickets-critical-bug` (Senior Dev Team, SLA: 4 ore); Regola 3 — `type=BILLING` → topic `tickets-billing` (Finance/Support, SLA: 24 ore, business hours); Regola 4 — `type=BUG AND severity=NORMAL` → topic `tickets-bug` (Dev Team, SLA: 5 giorni lavorativi); Regola 5 — `type=FEATURE_REQUEST` → topic `tickets-feature` (Product Manager, SLA: 30 giorni, review periodica); Regola 6 — `unknown type` → DLQ `tickets-unclassified` (Support L1 classifica manualmente). **Recipient List aggiuntiva** (in parallelo al routing principale): se `source=PHONE` → copia al topic `tickets-callback` (supporto telefonico deve ricontattare); se `severity=CRITICAL` → topic `manager-alerts` (alert al manager).

</details>
