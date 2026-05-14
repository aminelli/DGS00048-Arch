# Event Mediator Pattern

← [Panoramica Pattern](../event-driven-pattern/01_panoramica.md) | [Event Broker →](../event-broker/01_event-broker-pattern.md)

---

## Introduzione e motivazioni

L'**Event Mediator** è un orchestratore centralizzato che riceve un evento iniziale e coordina l'esecuzione di un workflow multi-step verso uno o più **Event Processor**. A differenza del Broker, il Mediator *conosce il flusso*: sa in quale ordine eseguire i passi, gestisce le dipendenze tra di essi e può reagire agli errori.

**Problema risolto:** quando un processo business richiede più step sequenziali con logica di compensazione (es. saga), il Mediator mantiene la visibilità centralizzata sul flusso.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Event Channel** | Canale in ingresso dove arriva l'evento iniziale |
| **Event Mediator** | Orchestratore — conosce il workflow |
| **Event Channel per Processor** | Il Mediator pubblica eventi specifici per ogni processor |
| **Event Processor** | Componente specializzato che esegue un singolo passo |

---

## Come funziona

```mermaid
sequenceDiagram
    participant C as Client
    participant MED as Event Mediator
    participant INV as Inventory Processor
    participant PAY as Payment Processor
    participant SHIP as Shipping Processor
    participant NOT as Notification Processor

    C->>MED: OrderPlacedEvent
    MED->>INV: ReserveStockEvent
    INV-->>MED: StockReservedEvent
    MED->>PAY: ChargePaymentEvent
    PAY-->>MED: PaymentChargedEvent
    MED->>SHIP: CreateShipmentEvent
    SHIP-->>MED: ShipmentCreatedEvent
    MED->>NOT: SendConfirmationEvent
    NOT-->>MED: ConfirmationSentEvent
    MED-->>C: OrderProcessedEvent
```

---

## Esempi di codice

```java
// *** Event Mediator: implementazione di un workflow ordine ***

// Evento iniziale
public record OrderPlacedEvent(String orderId, String customerId,
                               List<OrderItem> items, BigDecimal total) {}

// Mediator: orchestra il workflow
@Component
public class OrderWorkflowMediator {
    private final InventoryProcessor  inventoryProcessor;
    private final PaymentProcessor    paymentProcessor;
    private final ShippingProcessor   shippingProcessor;
    private final NotificationProcessor notificationProcessor;
    private final WorkflowStateStore  stateStore;  // tiene traccia dello stato saga

    @EventListener  // oppure @KafkaListener
    public void handle(OrderPlacedEvent event) {
        WorkflowContext ctx = WorkflowContext.start(event.orderId());

        try {
            // Step 1: Riserva stock
            StockReservation reservation = inventoryProcessor.reserve(event.items());
            ctx.recordStep("STOCK_RESERVED", reservation.reservationId());

            // Step 2: Addebita pagamento
            PaymentResult payment = paymentProcessor.charge(
                event.customerId(), event.total());
            ctx.recordStep("PAYMENT_CHARGED", payment.transactionId());

            // Step 3: Crea spedizione
            Shipment shipment = shippingProcessor.create(
                event.orderId(), event.items());
            ctx.recordStep("SHIPMENT_CREATED", shipment.trackingCode());

            // Step 4: Notifica
            notificationProcessor.sendConfirmation(
                event.customerId(), event.orderId(), shipment.trackingCode());
            ctx.recordStep("NOTIFICATION_SENT", null);

            stateStore.complete(ctx);

        } catch (PaymentFailedException ex) {
            // Compensazione: rollback stock se il pagamento fallisce
            inventoryProcessor.releaseReservation(
                ctx.getStepData("STOCK_RESERVED"));
            stateStore.fail(ctx, ex.getMessage());
            throw ex;
        } catch (ShippingException ex) {
            // Compensazione: rimborso + rilascio stock
            paymentProcessor.refund(ctx.getStepData("PAYMENT_CHARGED"));
            inventoryProcessor.releaseReservation(
                ctx.getStepData("STOCK_RESERVED"));
            stateStore.fail(ctx, ex.getMessage());
            throw ex;
        }
    }
}

// Event Processor: componente single-responsibility
@Component
public class PaymentProcessor {

    public PaymentResult charge(String customerId, BigDecimal amount) {
        // Il Processor NON conosce il workflow — esegue solo il suo step
        PaymentIntent intent = stripeClient.createIntent(customerId, amount);
        PaymentResult result  = stripeClient.confirm(intent.getId());

        if (!result.isSuccessful()) {
            throw new PaymentFailedException("Pagamento fallito: " + result.getFailureReason());
        }
        return result;
    }

    public void refund(String transactionId) {
        stripeClient.refund(transactionId);
    }
}
```

---

## Caso d'uso reale

**Contesto:** AWS Step Functions per workflow di onboarding utente.  
Un'applicazione fintech usa Step Functions (Event Mediator gestito) per il processo KYC (Know Your Customer): 1) verifica documento d'identità (OCR), 2) controllo AML (anti-money laundering), 3) verifica indirizzo, 4) attivazione account, 5) invio email di benvenuto. Il Mediator gestisce retry automatici per ogni step, timeout, e compensazioni in caso di fallimento. La visibilità sul flusso è completa nella console AWS.

---

## Event Mediator vs Event Broker

| Aspetto | Event Mediator | Event Broker |
|---------|---------------|-------------|
| **Controllo flusso** | ✅ Centralizzato e visibile | ❌ Distribuito, implicito |
| **Accoppiamento** | ⚠️ Mediator conosce i processor | ✅ Producer non conosce i consumer |
| **Compensazione** | ✅ Facile da implementare | ❌ Saga choreography complessa |
| **Single point of failure** | ❌ Il Mediator è critico | ✅ Distribuito |
| **Scalabilità** | ⚠️ Bottleneck potenziale | ✅ Scalabile indipendentemente |
| **Debug e tracciabilità** | ✅ Stack trace nel mediator | ❌ Distribuita |

---

## Best practice

1. **Separare il Mediator dai Processor** — il Mediator orchestra, i Processor non sanno nulla del flusso.
2. **Stato del workflow persistente** — salvare ogni step completato per consentire il resume dopo crash.
3. **Timeout per ogni step** — un Processor lento non deve bloccare l'intero workflow.
4. **Idempotenza dei Processor** — in caso di retry, lo stesso step non deve produrre effetti doppi.
5. **Compensazione esplicita** — documentare e testare il percorso di rollback di ogni step.

---

## Anti-pattern e errori comuni

1. **God Mediator:** il Mediator contiene logica di business dei Processor → diventa un monolite.
2. **Nessuna compensazione:** workflow senza rollback → stati inconsistenti in caso di errore a metà flusso.
3. **Accoppiamento diretto Mediator→Processor:** chiamate sincrone invece di eventi → il Mediator diventa dipendente dalla disponibilità di ogni Processor.

---

## Riferimenti

- *Enterprise Integration Patterns* — Hohpe & Woolf, cap. "Process Manager"
- AWS Step Functions Documentation — aws.amazon.com/step-functions
- *Microservices Patterns* — Chris Richardson, cap. "Saga"

---

## Riepilogo

- Event Mediator: orchestratore centralizzato che coordina step multipli
- I Processor sono single-responsibility: eseguono un solo step del workflow
- Compensazione esplicita per gestire i fallimenti a metà flusso
- Vantaggi: visibilità, controllo; Svantaggi: single point of failure, accoppiamento
- Ideale per: workflow con dipendenze tra step, saga con compensazioni

---

## Domande di verifica

1. Qual è la differenza tra orchestrazione (Mediator) e choreography (Broker)?
2. Perché è importante persistere lo stato del workflow nel Mediator?
3. **(Scelta multipla)** In un Event Mediator, i Processor devono:
   - a) Conoscere il workflow completo
   - b) Pubblicare eventi agli altri Processor
   - c) Eseguire solo il proprio step, senza conoscere il flusso ✓
   - d) Chiamare direttamente il Mediator per ogni azione
4. Disegna il percorso di compensazione per un workflow: Reserve Stock → Charge Payment → Create Shipment, quando Create Shipment fallisce.

<details>
<summary>Risposte attese</summary>

1. **Orchestrazione (Mediator):** un componente centrale (il Mediator) conosce l'intero workflow e coordina i partecipanti — dice a ciascuno quando deve agire. Analogia: un direttore d'orchestra. Vantaggi: visibilità centrale, compensazione semplice. Svantaggi: single point of failure, accoppiamento. **Choreography (Broker):** non esiste un coordinatore centrale — ogni partecipante reagisce autonomamente agli eventi degli altri. Analogia: una danza di gruppo dove tutti conoscono i passi. Vantaggi: disaccoppiamento massimo, scalabilità. Svantaggi: il flusso è implicito e difficile da visualizzare, le compensazioni sono complesse.
2. In caso di crash del Mediator (es. restart del pod, errore di rete), senza persistenza dello stato non si sa quali step sono stati completati. Al restart, il Mediator ripartirebbe dall'inizio → step già completati verrebbero rieseguiti → pagamento addebitato due volte, stock prenotato due volte. Con lo stato persistente: al restart il Mediator sa che "STOCK_RESERVED" e "PAYMENT_CHARGED" sono completati → riprende da "CREATE_SHIPMENT". Tecnologie: database relazionale con tabella `workflow_executions`, Redis, Temporal.io, AWS Step Functions (stato gestito dal servizio).
3. c)
4. Percorso di compensazione quando Create Shipment fallisce: (1) `ShippingException` caught nel Mediator. (2) **Compensate Payment:** `paymentProcessor.refund(ctx.getStepData("PAYMENT_CHARGED"))` — rimborsa il pagamento già addebitato. (3) **Compensate Stock:** `inventoryProcessor.releaseReservation(ctx.getStepData("STOCK_RESERVED"))` — rilascia lo stock riservato. (4) Marcare il workflow come `FAILED` con motivo "Shipping unavailable". (5) Opzionale: pubblicare `OrderFailedEvent` per notificare il cliente. Nota: l'ordine di compensazione è inverso rispetto all'ordine di esecuzione (stack di compensazioni). Nota 2: le compensazioni devono essere idempotenti — se il refund fallisce, deve poter essere ritentato senza rimborsare due volte.

</details>
