# Command Message

← [Message Bus](../message-bus/01_message-bus.md) | [Event Message →](../event-message/01_event-message.md)

---

## Introduzione e motivazioni

Il **Command Message** è un messaggio che rappresenta una **richiesta di eseguire un'azione**. A differenza di un evento (che notifica qualcosa che è già accaduto), un comando dice a un altro componente **cosa fare**. Il comando implica un'intenzione — e di solito si aspetta un risultato (successo o fallimento).

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Command Message** | Messaggio che istruisce un ricevitore a eseguire un'azione |
| **Sender** | Chi invia il comando — conosce il receiver (indiretto) |
| **Receiver** | Chi esegue il comando — responsabile del risultato |
| **Reply** | La risposta al comando (successo/fallimento) |
| **Command vs Event** | Command: "Fai X" (futuro); Event: "X è accaduto" (passato) |

---

## Come funziona

```mermaid
sequenceDiagram
    participant S as Order Service\n(Sender)
    participant Q as Command Queue\npayment-commands
    participant R as Payment Service\n(Receiver)
    participant RQ as Reply Queue\npayment-replies

    S->>Q: ProcessPaymentCommand\n{orderId, amount, paymentMethod}\ncorrelationId: "abc-123"\nreplyTo: "payment-replies"
    Q->>R: ProcessPaymentCommand
    R->>R: Processa pagamento
    R->>RQ: PaymentResult\n{success: true, paymentId: "pay-456"}\ncorrelationId: "abc-123"
    RQ->>S: PaymentResult
    S->>S: Aggiorna ordine con paymentId
```

---

## Esempi di codice

```java
// *** COMMAND MESSAGE — struttura e invio ***

// COMANDO: istruzione esplicita con dati necessari per eseguirla
public record ProcessPaymentCommand(
    String   commandId,      // ID univoco del comando (idempotenza)
    String   correlationId,  // per correlare con la risposta
    String   orderId,
    String   customerId,
    BigDecimal amount,
    String   paymentMethod,
    Instant  issuedAt
) {
    // Factory method — garantisce che commandId sia sempre presente
    public static ProcessPaymentCommand of(String orderId, String customerId,
            BigDecimal amount, String paymentMethod) {
        return new ProcessPaymentCommand(
            UUID.randomUUID().toString(),
            UUID.randomUUID().toString(),
            orderId, customerId, amount, paymentMethod, Instant.now()
        );
    }
}

// SENDER — invia il comando e opzionalmente aspetta la risposta
@Service
public class OrderService {

    @Autowired private KafkaTemplate<String, ProcessPaymentCommand> kafkaTemplate;
    @Autowired private CommandReplyTracker replyTracker;

    public CompletableFuture<PaymentResult> requestPayment(Order order) {
        ProcessPaymentCommand command = ProcessPaymentCommand.of(
            order.getId(), order.getCustomerId(),
            order.getTotalAmount(), order.getPaymentMethod()
        );

        // Registra il correlationId per abbinare la risposta futura
        CompletableFuture<PaymentResult> replyFuture =
            replyTracker.registerPending(command.correlationId());

        // Invia il comando al topic dei comandi di pagamento
        kafkaTemplate.send("payment-commands", command.orderId(), command);

        return replyFuture
            .orTimeout(10, TimeUnit.SECONDS)  // timeout 10 secondi
            .exceptionally(ex -> PaymentResult.failure("Timeout: " + ex.getMessage()));
    }
}

// RECEIVER — esegue il comando e invia la risposta
@Component
public class PaymentCommandHandler {

    @Autowired private PaymentGateway         gateway;
    @Autowired private KafkaTemplate<String, PaymentResult> replyTemplate;

    @KafkaListener(topics = "payment-commands", groupId = "payment-service")
    public void handleProcessPayment(ProcessPaymentCommand command) {
        // IDEMPOTENZA: verifica se questo commandId è già stato processato
        if (commandRepository.isAlreadyProcessed(command.commandId())) {
            log.warn("Duplicate command {} — skipping", command.commandId());
            return;
        }

        PaymentResult result;
        try {
            // Esegue l'azione richiesta dal comando
            String paymentId = gateway.charge(
                command.amount(), command.paymentMethod(), command.customerId());
            result = PaymentResult.success(command.correlationId(), paymentId);
        } catch (PaymentException e) {
            result = PaymentResult.failure(command.correlationId(), e.getMessage());
        }

        // Segna il comando come processato (idempotenza)
        commandRepository.markProcessed(command.commandId());

        // Invia la risposta al topic di reply
        replyTemplate.send("payment-replies", command.orderId(), result);
    }
}
```

---

## Caso d'uso reale

**Contesto:** Stripe — Command/Reply per elaborazione pagamenti.  
Stripe processa miliardi di pagamenti usando una variante del Command Message: il client invia un `ChargeCommand` con idempotency key (il commandId); se la stessa idempotency key viene inviata due volte (retry), Stripe restituisce la stessa risposta della prima volta senza addebitare due volte; il receiver (processing service) persiste l'idempotency key con il risultato. Questo è il pattern Command Message con garanzia exactly-once grazie all'idempotency key.

---

## Confronto: Command Message vs Event Message

| Aspetto | Command Message | Event Message |
|---------|----------------|---------------|
| **Semantica** | "Fai X" (imperativo) | "X è accaduto" (passato) |
| **Coupling** | Medio (conosce il receiver) | Basso (non conosce i subscriber) |
| **Risposta** | Attesa (success/failure) | Non attesa |
| **Receiver** | Esattamente uno | Zero o più |
| **Esempio** | `ProcessPaymentCommand` | `PaymentCompletedEvent` |

---

## Best practice

1. **Idempotency key** — ogni comando deve avere un ID univoco; il receiver deve ignorare i duplicati.
2. **Comandi self-contained** — il comando deve contenere tutti i dati necessari all'esecuzione; il receiver non deve fare ulteriori chiamate.
3. **Timeout sulla risposta** — il sender non deve aspettare la risposta indefinitamente.
4. **Nomi imperativi** — i comandi si nominano con verbi all'imperativo: `ProcessPayment`, `CreateOrder`, non `PaymentProcessing`.
5. **Un solo handler per comando** — un comando deve avere esattamente un receiver designato.

---

## Anti-pattern e errori comuni

1. **Command broadcast:** inviare un comando a tutti i subscriber come se fosse un evento → multipli receiver eseguono la stessa azione → doppio addebito, doppio invio.
2. **Comando senza idempotenza:** in caso di timeout e retry, il comando viene eseguito due volte → effetti duplicati.
3. **Logica di dominio nel comando:** il comando contiene regole di business invece di dati → responsabilità nel posto sbagliato.

---

## Riferimenti

- *Enterprise Integration Patterns* — Gregor Hohpe, Bobby Woolf, "Command Message"
- Stripe Idempotency documentation — stripe.com/docs/idempotency
- *Microservices Patterns* — Chris Richardson, cap. 3

---

## Riepilogo

- Command Message: messaggio imperativo che richiede al receiver di eseguire un'azione
- A differenza dell'evento (passato), il comando parla al futuro: "fai questo"
- Idempotency key obbligatoria per evitare esecuzioni duplicate in caso di retry
- Un solo receiver per comando; risposta opzionale tramite Reply Message
- Self-contained: tutti i dati necessari nel comando stesso

---

## Domande di verifica

1. Qual è la differenza semantica fondamentale tra un Command Message e un Event Message?
2. Perché l'idempotency key è critica nei Command Message e come si implementa?
3. **(Scelta multipla)** Un `ProcessPaymentCommand` viene inviato due volte con lo stesso commandId (retry dopo timeout). Qual è il comportamento corretto del receiver?
   - a) Processa entrambi i comandi — il retry è sempre legittimo
   - b) Processa solo il primo e ignora il secondo restituendo lo stesso risultato ✓
   - c) Rifiuta entrambi i comandi con errore di duplicato
   - d) Processa il secondo e ignora il primo (il secondo è più recente)
4. Progetta il Command Message per un sistema di prenotazione voli: definisci il comando `BookFlightCommand` con tutti i campi necessari e descrivi come il receiver garantisce l'idempotenza in un sistema distribuito.

<details>
<summary>Risposte attese</summary>

1. La differenza semantica fondamentale è nel **tempo verbale e nell'intenzione**: **Command Message** usa il modo imperativo — dice a qualcun altro "fai X". È orientato al **futuro**: l'azione deve ancora essere eseguita. Il sender ha un'aspettativa sul comportamento del receiver. Il receiver può rifiutare il comando (es. fondi insufficienti). Esempi: `ProcessPaymentCommand`, `BookFlightCommand`, `CancelOrderCommand`. **Event Message** usa il modo indicativo passato — notifica che "X è accaduto". È orientato al **passato**: l'azione è già avvenuta. Il publisher non ha aspettative sui subscriber. I subscriber non possono "rifiutare" l'evento (è già accaduto). Esempi: `PaymentProcessedEvent`, `FlightBookedEvent`, `OrderCancelledEvent`. Conseguenza pratica: un Command ha sempre un receiver specifico e attende (opzionalmente) una risposta; un Event è trasmesso a chiunque sia interessato.
2. L'idempotency key è critica perché nei sistemi distribuiti le reti non sono affidabili: (1) il sender invia il comando e non riceve risposta (timeout di rete o crash del receiver dopo l'elaborazione ma prima di inviare la reply); (2) il sender non sa se il comando è stato eseguito o no; (3) per sicurezza, il sender fa retry; (4) senza idempotency → il receiver esegue l'azione due volte → doppio addebito, doppia prenotazione. **Implementazione**: ogni comando ha un `commandId` (UUID generato dal sender, sempre lo stesso per i retry dello stesso comando); il receiver, prima di eseguire: (1) controlla se `commandId` è già presente nella tabella `processed_commands`; (2) se sì → restituisce il risultato salvato senza rieseguire; (3) se no → esegue l'azione e salva il risultato in `processed_commands` nella stessa transazione DB. Il salvataggio del risultato deve essere in transazione atomica con l'operazione principale per evitare che un crash tra i due write lasci uno stato inconsistente.
3. b)
4. `BookFlightCommand` design:

```java
public record BookFlightCommand(
    // Idempotency
    String commandId,       // UUID generato dal client — stesso per ogni retry
    // Correlation
    String correlationId,   // per abbinare la reply
    String replyTo,         // topic/queue per la risposta
    // Business data
    String flightId,
    String departureDate,   // formato ISO: "2024-06-15"
    String seatClass,       // "ECONOMY", "BUSINESS", "FIRST"
    int    passengerCount,
    String passengerId,
    String passengerEmail,
    String paymentMethodId,
    // Metadata
    Instant issuedAt,
    String  sourceSystem    // "web", "mobile", "agent"
) {}
```

**Idempotenza nel receiver distribuito**: il receiver (flight-booking-service) implementa l'idempotenza così: (1) Riceve il comando con `commandId = "cmd-abc123"`; (2) Apre una transazione DB; (3) Fa `SELECT FOR UPDATE` sulla tabella `booking_commands` WHERE `command_id = 'cmd-abc123'`; (4) Se trovato → risponde con il risultato salvato, rollback della transazione; (5) Se non trovato → esegue la prenotazione (checka disponibilità, scala i posti, crea prenotazione), salva il risultato in `booking_commands {command_id, booking_id, result_json, created_at}`, commit transazione; (6) Invia la reply. La chiave è che il check idempotenza e l'operazione di prenotazione sono nella **stessa transazione DB** → atomici. In ambiente multi-istanza: il `SELECT FOR UPDATE` garantisce che due istanze non possano processare lo stesso `commandId` contemporaneamente.

</details>
