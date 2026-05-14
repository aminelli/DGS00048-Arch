# Saga Pattern

← [CQRS](./04_cqrs.md) | [Sfide Operative — Resilienza →](../sfide-operative/01_resilienza.md)

---

## Introduzione e motivazioni

Il **Saga Pattern** risolve il problema delle **transazioni distribuite** in un'architettura a microservizi. Il protocollo 2PC (Two-Phase Commit) tradizionale non funziona a scala distribuita — richiede che tutti i servizi partecipanti siano disponibili contemporaneamente e introduce coupling temporale. La Saga suddivide una transazione distribuita in una sequenza di **transazioni locali**, ognuna seguita da un evento, con **transazioni compensatorie** per il rollback.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Saga** | Sequenza di transazioni locali coordinate da eventi |
| **Choreography Saga** | Ogni servizio pubblica eventi, gli altri reagiscono (nessun coordinatore centrale) |
| **Orchestration Saga** | Un coordinatore centrale (Saga Orchestrator) dirige la sequenza |
| **Compensating Transaction** | Transazione che annulla l'effetto di una precedente — il "rollback" distribuito |
| **Saga Log** | Log di stato della saga per il recovery in caso di crash |

---

## Come funziona

```mermaid
sequenceDiagram
    participant C as Client
    participant O as Order Service
    participant P as Payment Service
    participant I as Inventory Service
    participant N as Notification Service

    Note over O,N: HAPPY PATH — tutto va bene
    C->>O: POST /orders
    O->>O: Crea order (PENDING)
    O->>P: OrderCreatedEvent

    P->>P: Addebita pagamento ✅
    P->>I: PaymentSucceededEvent

    I->>I: Riserva inventory ✅
    I->>N: InventoryReservedEvent

    N->>N: Invia email conferma
    N->>O: OrderConfirmedEvent
    O->>O: Order → CONFIRMED
    O-->>C: 201 Created

    Note over O,N: FALLIMENTO — compensazione
    C->>O: POST /orders (altro)
    O->>P: OrderCreatedEvent
    P->>P: Addebita pagamento ✅
    P->>I: PaymentSucceededEvent
    I->>I: Inventory insufficiente ❌
    I->>P: InventoryFailedEvent (compensate)
    P->>P: Rimborsa pagamento ✅
    P->>O: OrderFailedEvent
    O->>O: Order → FAILED
```

---

## Esempi di codice

```java
// *** ORCHESTRATION SAGA — il coordinatore dirige la sequenza ***

// STATO della saga (persistito per il recovery)
public enum OrderSagaState {
    STARTED,
    PAYMENT_PENDING,
    PAYMENT_COMPLETED,
    INVENTORY_PENDING,
    INVENTORY_RESERVED,
    COMPLETED,
    // Stati di compensazione
    COMPENSATING_INVENTORY,
    COMPENSATING_PAYMENT,
    FAILED
}

// SAGA ORCHESTRATOR — coordina tutti i passi
@Component
public class OrderSaga {

    @Autowired private PaymentServiceClient   paymentClient;
    @Autowired private InventoryServiceClient inventoryClient;
    @Autowired private NotificationClient     notificationClient;
    @Autowired private SagaRepository         sagaRepository;
    @Autowired private OrderRepository        orderRepository;

    // AVVIO della saga — chiamato quando viene creato un ordine
    @EventHandler
    public void on(OrderCreatedEvent event) {
        // Persiste lo stato iniziale della saga
        SagaContext context = SagaContext.builder()
            .sagaId(UUID.randomUUID().toString())
            .orderId(event.getOrderId())
            .state(OrderSagaState.PAYMENT_PENDING)
            .build();
        sagaRepository.save(context);

        // Step 1: richiede il pagamento
        try {
            paymentClient.processPayment(new ProcessPaymentCommand(
                event.getOrderId(),
                event.getCustomerId(),
                event.getTotalAmount()
            ));
        } catch (Exception e) {
            // Il pagamento ha fallito immediatamente — fail fast
            failSaga(context.getSagaId(), "Payment request failed: " + e.getMessage());
        }
    }

    // Step 2: pagamento completato → riserva inventory
    @EventHandler
    public void on(PaymentSucceededEvent event) {
        SagaContext context = sagaRepository.findByOrderId(event.getOrderId())
            .orElseThrow();

        context.setState(OrderSagaState.INVENTORY_PENDING);
        context.setPaymentId(event.getPaymentId());
        sagaRepository.save(context);

        // Richiede la prenotazione dell'inventory
        inventoryClient.reserveInventory(new ReserveInventoryCommand(
            event.getOrderId(),
            event.getItems()
        ));
    }

    // Step 3: inventory riservato → completa la saga
    @EventHandler
    public void on(InventoryReservedEvent event) {
        SagaContext context = sagaRepository.findByOrderId(event.getOrderId())
            .orElseThrow();

        context.setState(OrderSagaState.COMPLETED);
        sagaRepository.save(context);

        // Conferma l'ordine
        orderRepository.updateStatus(event.getOrderId(), "CONFIRMED");

        // Invia notifica — best effort (non compensato se fallisce)
        notificationClient.sendOrderConfirmation(event.getOrderId());
    }

    // COMPENSAZIONE: inventory non disponibile → rimborsa il pagamento
    @EventHandler
    public void on(InventoryReservationFailedEvent event) {
        SagaContext context = sagaRepository.findByOrderId(event.getOrderId())
            .orElseThrow();

        log.warn("Inventory reservation failed for order {} — starting compensation",
            event.getOrderId());

        context.setState(OrderSagaState.COMPENSATING_PAYMENT);
        sagaRepository.save(context);

        // Annulla il pagamento (transazione compensatoria)
        paymentClient.refundPayment(new RefundPaymentCommand(
            context.getPaymentId(),
            event.getOrderId(),
            "Inventory unavailable"
        ));
    }

    // Rimborso completato → fallisce definitivamente la saga
    @EventHandler
    public void on(PaymentRefundedEvent event) {
        SagaContext context = sagaRepository.findByOrderId(event.getOrderId())
            .orElseThrow();

        context.setState(OrderSagaState.FAILED);
        sagaRepository.save(context);

        // Segna l'ordine come FAILED
        orderRepository.updateStatus(event.getOrderId(), "FAILED");
        log.info("Saga completed with FAILED state for order {}", event.getOrderId());
    }

    private void failSaga(String sagaId, String reason) {
        sagaRepository.updateState(sagaId, OrderSagaState.FAILED);
        log.error("Saga {} failed: {}", sagaId, reason);
    }
}
```

---

## Caso d'uso reale

**Contesto:** Uber Eats — Saga per la gestione degli ordini.  
Uber Eats usa il pattern Saga per coordinare l'intero flusso di un ordine: (1) `place-order-saga` coordina: validazione del ristorante (disponibile/aperto), prenotazione dell'ordine nel ristorante, addebito del pagamento (Stripe/carte), assegnazione del rider; (2) se qualsiasi step fallisce (ristorante non accetta, pagamento fallito, nessun rider disponibile), si attivano le compensazioni nell'ordine inverso; (3) Uber usa **Orchestration Saga** (con un coordinatore centrale) per avere visibilità centralizzata sullo stato di ogni saga; (4) in caso di fallimento parziale, il cliente riceve una notifica con la motivazione esatta del problema.

---

## Confronto: Choreography vs Orchestration Saga

| Aspetto | Choreography | Orchestration |
|---------|-------------|---------------|
| **Coordinamento** | Nessun coordinatore — eventi reattivi | Coordinatore centrale |
| **Coupling** | Basso (servizi comunicano tramite eventi) | Medio (servizi conoscono il coordinatore) |
| **Visibilità** | Difficile — stato distribuito | Alta — stato centralizzato |
| **Complessità** | Semplice per saga brevi | Gestibile per saga lunghe |
| **Ideal for** | Saga con 2-3 step | Saga con 4+ step con logica complessa |

---

## Best practice

1. **Idempotenza di tutte le operazioni** — le saga possono essere rieseguite in caso di crash; ogni step deve essere idempotente.
2. **Transazioni compensatorie per ogni step forward** — ogni passo che ha effetti devono avere una transazione compensatoria definita prima dell'implementazione.
3. **Timeout e deadlock** — configurare timeout per ogni step; se un servizio non risponde, la saga deve poter compensare.
4. **Saga log persistente** — salvare lo stato della saga in un datastore durevole per il recovery dopo un crash.
5. **Semantica at-least-once** — usare un message broker durevole (Kafka) e progettare i consumer per gestire messaggi duplicati.

---

## Anti-pattern e errori comuni

1. **2PC invece di Saga:** tentare di usare XA Transactions / Two-Phase Commit → blocchi distribuiti, coupling temporale, non scalabile.
2. **Saga senza compensazioni:** implementare solo il happy path senza le transazioni compensatorie → stato inconsistente in caso di fallimento parziale.
3. **Step non idempotenti:** un step che esegue due volte crea due addebiti invece di uno → disaster per i pagamenti.

---

## Riferimenti

- *Microservices Patterns* — Chris Richardson, Manning 2018, cap. 4
- Hector Garcia-Molina, Kenneth Salem, "Sagas" — ACM SIGMOD 1987
- Axon Saga Framework — axoniq.io
- *Designing Distributed Systems* — Brendan Burns, O'Reilly 2018

---

## Riepilogo

- Saga: transazioni distribuite senza 2PC, usando transazioni locali + eventi + compensazioni
- Choreography: servizi reattivi senza coordinatore; semplice ma difficile da osservare
- Orchestration: coordinatore centrale; più visibilità per saga complesse
- Ogni step deve essere idempotente; ogni step forward deve avere una compensazione
- Il Saga Log persiste lo stato per il recovery dopo crash

---

## Domande di verifica

1. Perché il protocollo 2PC (Two-Phase Commit) non è adatto ai microservizi e come la Saga risolve il problema?
2. Qual è la differenza tra una transazione compensatoria e un rollback di database?
3. **(Scelta multipla)** In una Orchestration Saga, il coordinatore riceve `InventoryReservationFailedEvent`. Qual è il passo successivo corretto?
   - a) Riprova immediatamente la prenotazione dell'inventory
   - b) Esegue la transazione compensatoria del pagamento e aggiorna lo stato della saga a COMPENSATING_PAYMENT ✓
   - c) Fallisce immediatamente senza compensazione
   - d) Richiede l'intervento manuale di un operatore
4. La tua saga di prenotazione hotel ha questi step: (1) Reserve room, (2) Charge credit card, (3) Send confirmation email. Se il pagamento fallisce al step 2, quali transazioni compensatorie servono e in quale ordine?

<details>
<summary>Risposte attese</summary>

1. Il 2PC non è adatto ai microservizi per questi motivi: (1) **Blocking protocol** — il 2PC richiede che il coordinator aspetti che tutti i partecipanti votino "commit"; se un partecipante è lento o down, blocca l'intera transazione; in un sistema con 10 servizi, la probabilità di un blocco è alta; (2) **Single point of failure** — se il coordinator crasha dopo la fase di prepare ma prima della commit, i partecipanti rimangono bloccati con risorse locali; (3) **Coupling temporale** — tutti i servizi devono essere disponibili contemporaneamente; il microservizi sono progettati per tollerare la parziale disponibilità; (4) **Scalabilità** — il 2PC scala male con molti partecipanti. La Saga risolve il problema rinunciando all'atomicità distribuita forte: ogni step è una transazione locale autonoma; se un step fallisce, invece di rollbackare le transazioni già committate (impossibile dopo il commit), si eseguono **transazioni compensatorie** che annullano gli effetti delle transazioni precedenti. La Saga raggiunge la **eventual consistency** invece della strong consistency del 2PC.
2. Una **transazione compensatoria** è semanticamente diversa da un rollback: (1) **Rollback DB** — annulla le modifiche che non sono ancora state committate; è atomico con la transazione originale; riporta lo stato esattamente com'era; non ha visibilità all'esterno (effetti non ancora committati); (2) **Transazione compensatoria** — è una nuova transazione che esegue dopo che la transazione originale è già stata committata; deve essere progettata dal programmatore; può avere effetti collaterali propri (es. invio email di rimborso); può non essere perfettamente invertibile (es. l'email di conferma già inviata non si può "non-inviare"); è visibile all'esterno. Esempio: se il pagamento è stato addebitato (transazione originale committata), la compensazione è un rimborso (nuova transazione) — non un rollback del vecchio addebito.
3. b)
4. Transazioni compensatorie per la saga di prenotazione: **Analisi dei passi:** Step 1: `Reserve room` → effetto: la camera risulta non disponibile per le date scelte nel sistema dell'hotel. Step 2: `Charge credit card` → FALLISCE — nessun addebito avvenuto. Step 3: `Send confirmation email` → non eseguito (il flusso si è fermato al step 2). **Scenario di fallimento al Step 2:** poiché il pagamento ha fallito, si deve compensare solo il Step 1 (l'unico step già completato con successo). Step 2 non ha bisogno di compensazione (non ha avuto effetto). Step 3 non è stato eseguito. **Ordine di compensazione (LIFO — Last In, First Out):** compensare nell'ordine inverso rispetto ai passi completati. Unica compensazione necessaria: `CancelRoomReservation` — rilascia la camera e la rende disponibile per nuove prenotazioni. **Nota sul Step 3:** se la confirmation email fosse già stata inviata (scenario in cui Step 3 è eseguito prima di verificare il pagamento), non esiste una compensazione tecnica — si invierebbe una email di "cancellazione prenotazione". Questo è un esempio di perché l'ordine dei passi in una saga è importante: mai inviare comunicazioni al cliente prima che tutti gli step critici (pagamento) siano completati.

</details>
