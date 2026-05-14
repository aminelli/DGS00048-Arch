# Pipe and Filter

← [Prerequisiti](../00_prerequisiti.md) | [Message Router →](../message-router/01_message-router.md)

---

## Introduzione e motivazioni

Il pattern **Pipe and Filter** decompone un'elaborazione complessa in una sequenza di passi indipendenti (**filter**) collegati da canali (**pipe**). Ogni filter riceve un messaggio, lo elabora, e lo manda al filter successivo. Il pattern promuove la **riusabilità** (ogni filter può essere usato in pipeline diverse), la **testabilità** (ogni filter è testabile in isolamento), e la **scalabilità** (ogni filter scala indipendentemente).

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Pipe** | Canale che trasporta messaggi tra filter |
| **Filter** | Componente che elabora/trasforma un messaggio |
| **Source** | Il primo componente — produce i messaggi |
| **Sink** | L'ultimo componente — consuma i messaggi elaborati |
| **Pipeline** | La sequenza completa di filter connessi da pipe |

---

## Come funziona

```mermaid
flowchart LR
    SOURCE[Source\nKafka Topic\norder-raw] 
    -->|pipe| F1[Filter 1\nValidazione\nordine]
    -->|pipe| F2[Filter 2\nArricchimento\ndati cliente]
    -->|pipe| F3[Filter 3\nCalcolo\nprezzo finale]
    -->|pipe| F4[Filter 4\nFrode\ndetection]
    -->|pipe| SINK[Sink\nKafka Topic\norder-processed]

    ERR1[DLQ\norder-invalid] -.- F1
    ERR4[DLQ\norder-fraud] -.- F4
```

---

## Esempi di codice

```java
// *** PIPE AND FILTER con Spring Integration / Kafka ***

// INTERFACCIA del Filter — componente riusabile
@FunctionalInterface
public interface MessageFilter<T> {
    // Elabora il messaggio e restituisce il risultato
    // Lancia FilterException per messaggi non validi → Dead Letter Queue
    T process(T message) throws FilterException;
}

// FILTER 1: Validazione ordine
@Component
public class OrderValidationFilter implements MessageFilter<OrderMessage> {

    @Override
    public OrderMessage process(OrderMessage order) throws FilterException {
        // Verifica campi obbligatori
        if (order.getCustomerId() == null || order.getCustomerId().isBlank()) {
            throw new FilterException("Missing customerId", order);
        }
        if (order.getItems() == null || order.getItems().isEmpty()) {
            throw new FilterException("Order has no items", order);
        }
        // Validazione superata — restituisce il messaggio invariato
        return order;
    }
}

// FILTER 2: Arricchimento — aggiunge dati del cliente
@Component
public class CustomerEnrichmentFilter implements MessageFilter<OrderMessage> {

    @Autowired private CustomerServiceClient customerClient;

    @Override
    public OrderMessage process(OrderMessage order) throws FilterException {
        // Recupera i dati del cliente e li aggiunge al messaggio
        CustomerDto customer = customerClient.findById(order.getCustomerId());
        if (customer == null) {
            throw new FilterException("Customer not found: " + order.getCustomerId(), order);
        }
        // Arricchisce il messaggio con i dati del cliente
        return order.withCustomerInfo(
            customer.getName(),
            customer.getEmail(),
            customer.getShippingAddress()
        );
    }
}

// FILTER 3: Calcolo prezzo finale con sconti e tasse
@Component
public class PricingFilter implements MessageFilter<OrderMessage> {

    @Autowired private PricingEngine pricingEngine;

    @Override
    public OrderMessage process(OrderMessage order) {
        // Calcola il prezzo finale applicando sconti fedeltà e IVA
        Money finalPrice = pricingEngine.calculate(order.getItems(), order.getCustomerInfo());
        return order.withFinalPrice(finalPrice);
    }
}

// PIPELINE ORCHESTRATOR — connette i filter in sequenza
@Service
public class OrderProcessingPipeline {

    @Autowired private OrderValidationFilter    validationFilter;
    @Autowired private CustomerEnrichmentFilter enrichmentFilter;
    @Autowired private PricingFilter            pricingFilter;
    @Autowired private KafkaTemplate<String, OrderMessage> kafkaTemplate;

    // Lista ordinata dei filter — l'ordine è la pipeline
    private List<MessageFilter<OrderMessage>> pipeline;

    @PostConstruct
    public void init() {
        // Costruisce la pipeline nell'ordine corretto
        pipeline = List.of(
            validationFilter,
            enrichmentFilter,
            pricingFilter
        );
    }

    @KafkaListener(topics = "order-raw")
    public void process(OrderMessage order) {
        OrderMessage current = order;

        // Esegue ogni filter in sequenza
        for (MessageFilter<OrderMessage> filter : pipeline) {
            try {
                current = filter.process(current);
            } catch (FilterException e) {
                // Invia al Dead Letter Queue — non blocca la pipeline
                log.error("Filter {} rejected order {}: {}",
                    filter.getClass().getSimpleName(),
                    order.getOrderId(), e.getMessage());
                kafkaTemplate.send("order-dlq", current);
                return;
            }
        }

        // Tutti i filter superati — invia al topic finale
        kafkaTemplate.send("order-processed", current);
    }
}
```

---

## Caso d'uso reale

**Contesto:** Apache Kafka Streams — pipeline di elaborazione eventi finanziari.  
Bloomberg usa Pipe and Filter via Kafka Streams per l'elaborazione del flusso di dati di mercato: (1) **Filter 1 — Validation**: scarta i tick di prezzo con valori anomali (> 3 sigma); (2) **Filter 2 — Normalization**: normalizza i prezzi da formati diversi (NYSE, NASDAQ, LSE) in un formato interno unico; (3) **Filter 3 — Enrichment**: aggiunge metadati (settore, capitalizzazione, indice di appartenenza); (4) **Filter 4 — Risk Calculation**: calcola VaR (Value at Risk) in real-time; (5) **Sink**: pubblica su `market-data-enriched` per i consumer downstream. Ogni filter è un Kafka Streams processor che scala indipendentemente in base al volume.

---

## Confronto: Pipe and Filter vs Monolithic Processing

| Aspetto | Pipe and Filter | Monolithic |
|---------|----------------|------------|
| **Testabilità** | Alta (ogni filter testato in isolamento) | Bassa |
| **Riusabilità** | Alta (filter condivisi tra pipeline) | Bassa |
| **Complessità** | Media (orchestrazione pipeline) | Bassa |
| **Scalabilità** | Per-filter | Tutta insieme |
| **Debug** | Facile (Dead Letter per ogni step) | Difficile |

---

## Best practice

1. **Ogni filter deve fare una sola cosa** — Single Responsibility: validazione separata da arricchimento separata da trasformazione.
2. **Filter idempotenti** — in caso di retry, un messaggio elaborato due volte deve produrre lo stesso risultato.
3. **Dead Letter Queue per ogni filter** — i messaggi rifiutati non devono bloccare la pipeline; archiviarli per analisi.
4. **Filter senza stato** — i filter non devono mantenere stato interno; lo stato va nel messaggio stesso (immutable transformation).
5. **Logging del messaggio a ogni step** — loggare il messageId a ogni filter per il debug end-to-end.

---

## Anti-pattern e errori comuni

1. **Filter con logica di business:** un filter che fa validazione + arricchimento + prezzo + frode → monolite travestito da pipeline; perdita di tutti i vantaggi.
2. **Pipeline con stato shared:** filter che condividono stato mutable (es. contatori globali) → race condition in ambiente distribuito.
3. **Nessuna Dead Letter Queue:** un filter che lancia un'exception blocca tutta la pipeline → messaggi downstream non elaborati.

---

## Riferimenti

- *Enterprise Integration Patterns* — Gregor Hohpe, Bobby Woolf, cap. 4 "Message Routing"
- Kafka Streams documentation — kafka.apache.org/documentation/streams
- Unix Philosophy — "Do one thing and do it well"

---

## Riepilogo

- Pipe and Filter: decompone elaborazione complessa in filter indipendenti collegati da pipe
- Ogni filter: riceve input, elabora, produce output; non conosce il filter precedente/successivo
- Filter idempotenti e senza stato per correttezza in ambienti distribuiti
- Dead Letter Queue per ogni filter — i messaggi rifiutati non bloccano la pipeline
- Scalabilità indipendente per ogni filter in base al suo carico

---

## Domande di verifica

1. In che modo il pattern Pipe and Filter migliora la testabilità rispetto a una elaborazione monolitica?
2. Perché i filter devono essere idempotenti in un sistema distribuito con Kafka?
3. **(Scelta multipla)** Un filter in una pipeline riceve un messaggio con dati mancanti. Qual è il comportamento corretto?
   - a) Lancia un'exception che blocca tutta la pipeline
   - b) Invia il messaggio a una Dead Letter Queue e prosegue con il prossimo messaggio ✓
   - c) Tenta di riparare il messaggio aggiungendo valori di default
   - d) Scarta silenziosamente il messaggio senza logging
4. Progetta una pipeline Pipe and Filter per l'elaborazione di transazioni bancarie: le transazioni arrivano grezze da ATM e online banking. Definisci almeno 4 filter con il loro scopo e i criteri di rifiuto.

<details>
<summary>Risposte attese</summary>

1. Il Pipe and Filter migliora la testabilità per questi motivi: (1) **Test unitari per filter**: ogni filter implementa un'interfaccia semplice (`process(input) → output`). Si può testare in completo isolamento con mock delle dipendenze — nessun bisogno di bootstrappare l'intera pipeline; (2) **Test dei casi di errore**: si può testare direttamente il comportamento del filter quando riceve un messaggio non valido, senza creare scenari complessi a livello di sistema; (3) **Test della pipeline**: si può testare la pipeline intera componendo i filter reali con input/output controllati — verifica che i filter si compongano correttamente; (4) **Test indipendente dalla tecnologia**: i filter non dipendono da Kafka o RabbitMQ — testabili come semplice logica Java senza broker. Nel monolite: per testare la validazione, si deve instanziare anche l'arricchimento, il pricing e la fraud detection → test lenti, fragili, difficili da debuggare.
2. In Kafka, la garanzia di delivery è **at-least-once**: un messaggio può essere consegnato più di una volta in caso di crash del consumer dopo l'elaborazione ma prima del commit dell'offset. Se il filter NON è idempotente: la prima esecuzione addebita 100€ al cliente; Kafka riprocessa il messaggio (crash recovery); la seconda esecuzione addebita altri 100€ — doppio addebito → disastro finanziario. Se il filter È idempotente: usa un `messageId` (UUID univoco nel messaggio); prima esecuzione: elabora e salva `processedMessageIds.add(messageId)`; seconda esecuzione: controlla `processedMessageIds.contains(messageId)` → skip, messaggio già elaborato. Meccanismi pratici di idempotenza: (1) unique constraint sul DB con messageId; (2) Redis SET con TTL per tracciare messaggi processati; (3) Kafka Exactly-Once Semantics con transazioni (più complesso).
3. b)
4. Pipeline per transazioni bancarie: **Source**: topic `bank-transactions-raw` — transazioni grezze da ATM, online banking, bonifici. **Filter 1 — Validazione struttura**: scarta se mancano campi obbligatori (IBAN mittente, IBAN destinatario, importo, timestamp); scarta se importo <= 0; DLQ: `transactions-invalid`. **Filter 2 — Normalizzazione formato**: converte tutti gli IBAN in formato BBAN interno; normalizza timestamp in UTC; converte currency in EUR usando exchange rate del giorno; non scarta — trasforma sempre; DLQ: N/A (se il formato è sconosciuto → DLQ). **Filter 3 — Verifica disponibilità fondi**: chiama il balance service per verificare che il conto mittente abbia fondi sufficienti; se insufficienti → DLQ: `transactions-insufficient-funds` (il customer service notificherà il cliente). **Filter 4 — Fraud detection**: regole: (a) importo > 5000€ in 24h dallo stesso conto → flag per review; (b) transazione verso IBAN in country a rischio → flag; (c) pattern anomalo rispetto al profilo storico del cliente → flag; se fraud score > threshold → DLQ: `transactions-fraud-review` (team fraud). **Filter 5 — AML (Anti-Money Laundering)**: verifica obblighi normativi per importi > 10000€ → notifica automatica autorità (compliance). **Sink**: topic `transactions-approved` — pronto per l'esecuzione del bonifico.

</details>
