# Message Filter

← [Request-Reply](../request-reply/01_request-reply.md) | [Guida alla Scelta →](../tavola-comparativa/01_guida-alla-scelta.md)

---

## Introduzione e motivazioni

Il **Message Filter** è un componente che valuta ogni messaggio su un canale e lo **scarta** se non soddisfa un criterio di interesse. A differenza del Message Router (che instrada verso destinazioni diverse), il Filter ha una sola uscita: il messaggio passa o viene scartato. È il modo per far sì che ogni subscriber riceva **solo i messaggi che lo interessano** senza che il publisher debba sapere a chi interessano.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Predicate** | Funzione boolean che valuta se il messaggio passa il filtro |
| **Content-Based Filter** | Filtra in base al contenuto del messaggio |
| **Interest Filter** | Subscriber dichiara le proprie regole di interesse |
| **Dead Letter** | Messaggio filtrato che finisce in un canale speciale per analisi |
| **Filter Chain** | Sequenza di filtri applicati in ordine (AND logico) |

---

## Come funziona

```mermaid
flowchart LR
    SRC[(Topic\norder-events)] --> F1{Filter 1\npaymentMethod = CARD}
    F1 -->|PASSA| F2{Filter 2\namount > 100}
    F1 -->|SCARTATO| DL1[/Discard/]
    F2 -->|PASSA| OUT[Consumer\nFraud Detection]
    F2 -->|SCARTATO| DL2[/Discard/]

    note["Solo gli ordini pagati con CARD\ne importo > 100€ raggiungono\nil Fraud Detection Service"] -.-> OUT
```

---

## Esempi di codice

```java
// *** MESSAGE FILTER — tre approcci ***

// -----------------------------------------------------------------------
// APPROCCIO 1: RecordFilterStrategy di Spring Kafka
// Il filtro avviene prima che il @KafkaListener venga invocato
// -----------------------------------------------------------------------

// Configurazione del factory con filtro
@Configuration
public class KafkaConsumerConfig {

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, OrderEvent> fraudDetectionFactory(
            ConsumerFactory<String, OrderEvent> consumerFactory) {

        ConcurrentKafkaListenerContainerFactory<String, OrderEvent> factory =
            new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory);

        // Filtro: scarta tutto ciò che non è CARD + importo > 100
        factory.setRecordFilterStrategy(record -> {
            OrderEvent event = record.value();
            // ritorna TRUE = scarta il messaggio, FALSE = consuma il messaggio
            return !(event.paymentMethod().equals("CARD") && event.amount() > 100.0);
        });

        return factory;
    }
}

// Subscriber che usa il factory con filtro predefinito
@Component
public class FraudDetectionConsumer {

    @KafkaListener(
        topics         = "order-events",
        groupId        = "fraud-detection",
        containerFactory = "fraudDetectionFactory"  // usa il factory con filtro
    )
    public void onHighValueCardOrder(OrderEvent event) {
        // Arrivano SOLO ordini pagati con carta e importo > 100€
        // Il filtro ha già scartato tutto il resto
        fraudDetectionService.analyze(event);
    }
}

// -----------------------------------------------------------------------
// APPROCCIO 2: Interest Filter — il subscriber dichiara i propri interessi
// -----------------------------------------------------------------------

// Interfaccia filtro generica
@FunctionalInterface
public interface MessageFilter<T> {
    boolean accepts(T message);  // true = accetta, false = scarta
}

// Subscriber con filtro dinamico basato su regole di interesse
@Component
public class NotificationConsumer {

    // Regole di interesse configurabili a runtime
    private final List<MessageFilter<OrderEvent>> interestFilters = new ArrayList<>();

    @PostConstruct
    public void registerInterests() {
        // Interessato solo agli ordini di clienti premium
        interestFilters.add(event -> event.customerTier().equals("PREMIUM"));
        // E solo per importi significativi
        interestFilters.add(event -> event.amount() > 50.0);
    }

    @KafkaListener(topics = "order-events", groupId = "notification-service")
    public void onOrderEvent(OrderEvent event) {
        // Applica tutti i filtri di interesse (logica AND)
        boolean allMatch = interestFilters.stream().allMatch(f -> f.accepts(event));
        if (!allMatch) {
            return;  // Messaggio scartato — non è di interesse
        }
        // Processa solo i messaggi di interesse
        notificationService.notifyPremiumCustomer(event);
    }
}

// -----------------------------------------------------------------------
// APPROCCIO 3: Kafka Streams — filtro come step della topologia
// -----------------------------------------------------------------------

@Configuration
public class FraudDetectionStream {

    @Bean
    public KStream<String, OrderEvent> fraudDetectionPipeline(StreamsBuilder builder) {
        KStream<String, OrderEvent> allOrders = builder.stream("order-events");

        // filter() scarta i messaggi che NON soddisfano il predicato
        KStream<String, OrderEvent> suspiciousOrders = allOrders
            .filter((key, event) ->
                event.paymentMethod().equals("CARD") &&
                event.amount() > 1000.0 &&              // importo alto
                !event.billingCountry().equals(event.shippingCountry())  // Paese diverso
            );

        // I messaggi filtrati vanno al topic dedicato all'analisi frodi
        suspiciousOrders.to("suspicious-order-events");

        return suspiciousOrders;
    }
}
```

---

## Caso d'uso reale

**Contesto:** LinkedIn — filtro degli eventi di attività per la personalizzazione del feed.  
LinkedIn pubblica milioni di eventi di attività al minuto (profile view, post like, connection request, job application). Ogni componente del feed si registra con il proprio set di filtri: il componente "Chi ha visto il tuo profilo" filtra solo `ProfileViewEvent`; il componente "Nuovi follower" filtra solo `FollowEvent`; il sistema di raccomandazione lavoro filtra `JobApplicationEvent + UserSkillsUpdatedEvent`. Senza filtri, ogni consumer dovrebbe processare tutti gli eventi e scartare il 99% → spreco enorme di risorse. Con i filtri, ogni consumer elabora solo i messaggi rilevanti per la sua funzione.

---

## Confronto: approcci di filtraggio

| Approccio | Dove filtra | Flessibilità | Performance | Usare quando |
|-----------|------------|-------------|-------------|--------------|
| **RecordFilterStrategy** | Kafka consumer thread | Statica | Alta | Filtro fisso, semplice |
| **Interest Filter** | Applicazione | Alta (runtime) | Media | Filtri configurabili |
| **Kafka Streams filter()** | Broker side | Media | Alta | Topologie complesse |
| **Topic separation** | Publisher | Nessuna | Altissima | Tipi di evento distinti |

---

## Best practice

1. **Filtrare il più vicino possibile alla sorgente** — il filtro lato broker (Kafka Streams) è più efficiente di quello lato consumer perché i messaggi scartati non attraversano la rete.
2. **Filtrare per tipo di evento come prima cosa** — prima di qualsiasi logica applicativa, verificare che il tipo di evento sia quello atteso.
3. **Non filtrare l'idempotenza** — un filtro non sostituisce la gestione dei duplicati; messaggi identici possono passare il filtro più volte.
4. **Log dei messaggi scartati** — utile per debugging e per verificare che il filtro funzioni correttamente.
5. **Separare topic per tipi di evento distinti** — se due tipi di eventi non condividono mai lo stesso consumer, avere topic separati elimina il bisogno di filtrare.

---

## Anti-pattern e errori comuni

1. **Filtro che lancia eccezioni:** un predicato che lancia `NullPointerException` su un campo mancante → il messaggio non viene né processato né scartato → blocco del consumer; sempre gestire null nel predicato.
2. **Filtro troppo permissivo:** accettare per default tutto ciò che non si riconosce → messaggi inattesi raggiungono la business logic.
3. **Filtro lato publisher:** il publisher filtra chi deve ricevere cosa → il publisher deve conoscere tutti i subscriber → coupling alto; il filtro deve sempre essere lato consumer.

---

## Riferimenti

- *Enterprise Integration Patterns* — Gregor Hohpe, Bobby Woolf, "Message Filter"
- Spring Kafka RecordFilterStrategy — docs.spring.io/spring-kafka
- Kafka Streams DSL filter() — kafka.apache.org/documentation/streams

---

## Riepilogo

- Message Filter: scarta i messaggi che non soddisfano i criteri di interesse del subscriber
- Il filtro è sempre lato consumer — il publisher non sa e non decide chi riceve cosa
- Tre approcci: RecordFilterStrategy (Spring), Interest Filter (applicazione), Kafka Streams
- Filtrare prima per tipo di evento, poi per contenuto
- Log dei messaggi scartati per debugging e monitoraggio

---

## Domande di verifica

1. Qual è la differenza tra Message Filter e Message Router? Quando usare l'uno e quando l'altro?
2. Perché il filtro lato Kafka Streams è più efficiente del filtro nell'applicazione consumer?
3. **(Scelta multipla)** Un filtro lancia una `NullPointerException` su un campo assente. Qual è la conseguenza?
   - a) Il messaggio viene scartato silenziosamente
   - b) Il messaggio va al Dead Letter Queue
   - c) Il consumer potrebbe bloccarsi o ritryare indefinitamente il messaggio ✓
   - d) Il messaggio viene processato normalmente ignorando il filtro
4. Il team ha un topic `user-events` con 20 tipi di evento diversi. 10 consumer elaborano ognuno 1-2 tipi di evento. Descrivi due strategie per ridurre il filtering overhead.

<details>
<summary>Risposte attese</summary>

1. **Message Filter vs Message Router**: il **Filter** ha una singola uscita — il messaggio viene accettato o scartato. Non cambia destinazione. Pensa a un buttafuori: sei sulla lista → entri, non sei sulla lista → non entri. Il **Router** ha N uscite — valuta il messaggio e lo instrada verso una destinazione specifica. Pensa a un postino: legge l'indirizzo e consegna al destinatario corretto. **Quando usare Filter**: (a) un consumer che deve ignorare la maggior parte dei messaggi su un topic condiviso; (b) implementare subscriber selettivi su un canale Pub/Sub; (c) ridurre il volume di dati prima di un'elaborazione costosa. **Quando usare Router**: (a) instradare messaggi verso servizi diversi in base al tipo o al contenuto; (b) distribuire il carico tra worker specializzati; (c) separare flussi diversi dallo stesso topic sorgente.
2. **Efficienza del filtro lato Kafka Streams vs applicazione consumer**: Nel filtro lato **applicazione consumer**: (1) il broker invia il messaggio al consumer via rete → trasferimento dati; (2) il consumer deserializza il messaggio (CPU); (3) il consumer applica il filtro → scarta; (4) rete + deserializzazione → spreco completo. Nel filtro lato **Kafka Streams**: (1) il filtro viene applicato nel broker stesso (o in un processo dedicato vicino al broker); (2) i messaggi scartati non vengono inviati ai consumer finali; (3) i consumer finali ricevono solo i messaggi che passano il filtro → rete e CPU risparmiate. Esempio: 1 milione di messaggi/ora, il filtro scarta il 90% → 900k messaggi non traversano la rete verso i consumer finali.
3. c) — quando un predicato lancia un'eccezione non gestita: in Spring Kafka, il consumer entra in errore su quel record → se configurato con retry, riprova lo stesso record N volte (ognuna con la stessa NPE) → se esaurite le retry, il record va al Dead Letter Topic (se configurato) o il consumer si blocca. Il risultato dipende dalla configurazione dell'error handler, ma in nessun caso il filtro funziona silenziosamente. Soluzione: il predicato deve gestire null: `event != null && event.paymentMethod() != null && event.paymentMethod().equals("CARD")` oppure usare `Objects.equals(event.paymentMethod(), "CARD")`.
4. **Strategie per ridurre l'overhead di filtering su un topic con 20 tipi di evento**: **Strategia 1 — Topic separation (topic per tipo di evento)**: dividere `user-events` in topic separati: `user-login-events`, `user-purchase-events`, `user-profile-events`, ecc. Ogni consumer si iscrive solo ai topic rilevanti — nessun filtering applicativo necessario. Pro: latenza minima, nessun overhead. Contro: 20 topic da gestire, overhead Kafka di N partizioni × N topic. **Strategia 2 — Kafka Streams fan-out**: un processo centrale Kafka Streams legge `user-events` e usa `.branch()` per instradare in topic specializzati (es. `user-events-purchase`, `user-events-login`); i 10 consumer si iscrivono al topic già filtrato. Pro: un solo processo di routing, consumer semplici. Contro: il processo Kafka Streams è un SPOF se non replicato. **Raccomandazione pratica**: se i tipi di evento sono stabili e ben definiti → topic separation; se i tipi cambiano spesso → Interest Filter nell'applicazione + log dei discards per monitorare.

</details>
