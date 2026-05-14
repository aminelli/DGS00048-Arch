# State

← [Observer](07_observer.md) | [Strategy →](09_strategy.md)

---

## Introduzione e motivazioni

**Scopo:** Permettere a un oggetto di alterare il proprio comportamento quando il suo stato interno cambia. L'oggetto sembrerà cambiare la propria classe.

**Problema risolto:** Un oggetto ha comportamenti radicalmente diversi in base al suo stato interno. Implementare tutto con `if/switch` sulla variabile di stato porta a codice fragile, difficile da estendere e violazione dell'OCP. State incapsula ogni comportamento in una classe dedicata e le transizioni di stato sono gestite in modo esplicito.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Context** | Mantiene un riferimento allo stato corrente; delega le operazioni allo stato |
| **State** | Interfaccia comune per tutti i comportamenti legati agli stati |
| **ConcreteState** | Implementa il comportamento per uno stato specifico; può gestire le transizioni |

---

## Come funziona

```mermaid
stateDiagram-v2
    [*] --> PENDING : ordine creato
    PENDING --> CONFIRMED : conferma pagamento
    PENDING --> CANCELLED : annullamento utente
    CONFIRMED --> SHIPPED : preso in carico magazzino
    CONFIRMED --> CANCELLED : annullamento pre-spedizione
    SHIPPED --> DELIVERED : consegna avvenuta
    SHIPPED --> RETURNED : rientro al mittente
    DELIVERED --> RETURNED : reso entro 30 giorni
    CANCELLED --> [*]
    DELIVERED --> [*]
    RETURNED --> [*]
```

---

## Esempi di codice

### Ordine e-commerce con ciclo di vita completo (Java)

```java
// Interfaccia State: ogni stato definisce le operazioni disponibili
public interface OrderState {
    void confirm(Order order);
    void ship(Order order);
    void deliver(Order order);
    void cancel(Order order);
    void returnOrder(Order order);
    String getStateName();
}

// Stato PENDING: ordine creato, in attesa di pagamento
public class PendingState implements OrderState {
    @Override
    public void confirm(Order order) {
        System.out.println("[PENDING → CONFIRMED] Pagamento confermato");
        order.setState(new ConfirmedState());
    }
    @Override
    public void cancel(Order order) {
        System.out.println("[PENDING → CANCELLED] Ordine annullato prima della conferma");
        order.setState(new CancelledState());
    }
    @Override
    public void ship(Order order)        { System.out.println("[PENDING] Impossibile spedire: ordine non confermato"); }
    @Override
    public void deliver(Order order)     { System.out.println("[PENDING] Impossibile consegnare"); }
    @Override
    public void returnOrder(Order order) { System.out.println("[PENDING] Niente da restituire"); }
    @Override
    public String getStateName() { return "PENDING"; }
}

// Stato CONFIRMED: pagato, in attesa di spedizione
public class ConfirmedState implements OrderState {
    @Override
    public void ship(Order order) {
        System.out.println("[CONFIRMED → SHIPPED] Ordine preso in carico dal magazzino");
        order.setState(new ShippedState());
    }
    @Override
    public void cancel(Order order) {
        System.out.println("[CONFIRMED → CANCELLED] Annullamento con rimborso");
        order.setState(new CancelledState());
    }
    @Override
    public void confirm(Order order)     { System.out.println("[CONFIRMED] Già confermato"); }
    @Override
    public void deliver(Order order)     { System.out.println("[CONFIRMED] Spedire prima di consegnare"); }
    @Override
    public void returnOrder(Order order) { System.out.println("[CONFIRMED] Non ancora spedito"); }
    @Override
    public String getStateName() { return "CONFIRMED"; }
}

// Stato SHIPPED: in consegna
public class ShippedState implements OrderState {
    @Override
    public void deliver(Order order) {
        System.out.println("[SHIPPED → DELIVERED] Consegna avvenuta");
        order.setState(new DeliveredState());
    }
    @Override
    public void returnOrder(Order order) {
        System.out.println("[SHIPPED → RETURNED] Rientro al mittente");
        order.setState(new ReturnedState());
    }
    @Override
    public void confirm(Order order) { System.out.println("[SHIPPED] Già confermato"); }
    @Override
    public void ship(Order order)    { System.out.println("[SHIPPED] Già in spedizione"); }
    @Override
    public void cancel(Order order)  { System.out.println("[SHIPPED] Impossibile annullare: già spedito"); }
    @Override
    public String getStateName() { return "SHIPPED"; }
}

// Stato DELIVERED e stati terminali (Cancelled, Returned) — implementazione analoga
public class DeliveredState implements OrderState {
    @Override
    public void returnOrder(Order order) {
        System.out.println("[DELIVERED → RETURNED] Reso avviato entro 30 giorni");
        order.setState(new ReturnedState());
    }
    @Override public void confirm(Order order) { System.out.println("[DELIVERED] Operazione non consentita"); }
    @Override public void ship(Order order)    { System.out.println("[DELIVERED] Già consegnato"); }
    @Override public void deliver(Order order) { System.out.println("[DELIVERED] Già consegnato"); }
    @Override public void cancel(Order order)  { System.out.println("[DELIVERED] Avviare reso se necessario"); }
    @Override public String getStateName() { return "DELIVERED"; }
}

public class CancelledState implements OrderState {
    @Override public void confirm(Order order)     { System.out.println("[CANCELLED] Ordine annullato — creare nuovo ordine"); }
    @Override public void ship(Order order)        { System.out.println("[CANCELLED] Annullato — impossibile spedire"); }
    @Override public void deliver(Order order)     { System.out.println("[CANCELLED] Annullato"); }
    @Override public void cancel(Order order)      { System.out.println("[CANCELLED] Già annullato"); }
    @Override public void returnOrder(Order order) { System.out.println("[CANCELLED] Annullato — niente da restituire"); }
    @Override public String getStateName() { return "CANCELLED"; }
}

public class ReturnedState implements OrderState {
    @Override public void confirm(Order o)     { System.out.println("[RETURNED] Stato finale"); }
    @Override public void ship(Order o)        { System.out.println("[RETURNED] Stato finale"); }
    @Override public void deliver(Order o)     { System.out.println("[RETURNED] Stato finale"); }
    @Override public void cancel(Order o)      { System.out.println("[RETURNED] Stato finale"); }
    @Override public void returnOrder(Order o) { System.out.println("[RETURNED] Già restituito"); }
    @Override public String getStateName() { return "RETURNED"; }
}

// Context: l'ordine — delega tutti i comportamenti allo stato corrente
public class Order {
    private final String orderId;
    private       OrderState state;  // stato corrente

    public Order(String orderId) {
        this.orderId = orderId;
        this.state   = new PendingState();  // stato iniziale
        System.out.printf("[ORDER %s] Creato in stato %s%n", orderId, state.getStateName());
    }

    // Cambia stato — chiamato dagli stati stessi (transizione interna)
    public void setState(OrderState state) {
        this.state = state;
        System.out.printf("[ORDER %s] Nuovo stato: %s%n", orderId, state.getStateName());
    }

    // Tutte le operazioni vengono delegate allo stato corrente
    public void confirm()     { state.confirm(this); }
    public void ship()        { state.ship(this); }
    public void deliver()     { state.deliver(this); }
    public void cancel()      { state.cancel(this); }
    public void returnOrder() { state.returnOrder(this); }

    public String getStateName() { return state.getStateName(); }
}

// Client
public class EcommerceApp {
    public static void main(String[] args) {
        Order order = new Order("ORD-001");

        order.ship();     // PENDING: impossibile spedire
        order.confirm();  // PENDING → CONFIRMED
        order.confirm();  // CONFIRMED: già confermato
        order.ship();     // CONFIRMED → SHIPPED
        order.cancel();   // SHIPPED: impossibile annullare
        order.deliver();  // SHIPPED → DELIVERED
        order.returnOrder(); // DELIVERED → RETURNED
    }
}
```

---

## Caso d'uso reale

**Contesto:** TCP Connection states in Java `java.net`.  
Una connessione TCP passa per stati: `CLOSED`, `LISTEN`, `SYN_SENT`, `SYN_RECEIVED`, `ESTABLISHED`, `FIN_WAIT_1/2`, `CLOSE_WAIT`, `TIME_WAIT`. Il comportamento di `send()`, `receive()`, `close()` è radicalmente diverso in ogni stato. Java NIO gestisce questo internamente con una macchina a stati. Anche i workflow di approvazione in sistemi BPM (Business Process Management) come Activiti sono State pattern.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **State** | OCP; ogni stato è testabile; transizioni esplicite | Proliferazione di classi |
| **switch/if sulla variabile di stato** | Semplice per 2-3 stati | Non scalabile; difficile da modificare; violazione OCP |
| **Enum + switch** | Compatto | Comportamento mescolato nell'enum; difficile aggiungere stati complessi |
| **State Machine framework** (StateMachine4j) | Esplicito; visualizzabile | Dipendenza esterna; overkill per casi semplici |

---

## Best practice

1. **Definire chiaramente le transizioni consentite** — ogni stato deve gestire esplicitamente le operazioni non consentite.
2. **Usare un framework di state machine** (Spring State Machine, Stateless4j) per macchine a stati complesse.
3. **Testare ogni stato isolatamente** — ogni classe di stato ha il proprio unit test.
4. **Documentare il diagramma degli stati** — un `stateDiagram` Mermaid è il modo migliore.
5. **Evitare la logica di business nei metodi di transizione** — le transizioni cambiano stato, non implementano regole.

---

## Anti-pattern e errori comuni

1. **Stato con riferimento al Context ma anche ad altri stati:** crea dipendenze tra stati difficili da mantenere.
2. **Transizioni non documentate:** senza un diagramma, il comportamento della macchina a stati diventa opaco.
3. **Confondere State e Strategy:** Strategy = algoritmo scelto dal client e non cambia da solo. State = l'oggetto cambia comportamento autonomamente al variare del proprio stato.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 305–313
- Spring State Machine — `spring-statemachine`
- TCP FSM — RFC 793 (definisce formalmente gli stati TCP)

---

## Riepilogo

- State incapsula il comportamento di ogni stato in una classe dedicata
- Il Context delega all'oggetto stato corrente — sembra cambiare classe
- Le transizioni sono esplicite e testabili; OCP rispettato per nuovi stati
- TCP connection, ordini e-commerce, workflow di approvazione sono casi reali
- Per macchine a stati complesse, usare un framework dedicato

---

## Domande di verifica

1. Qual è la differenza fondamentale tra State e Strategy?
2. Perché uno switch sulla variabile di stato diventa problematico con molti stati?
3. **(Scelta multipla)** Il ciclo di vita di un ordine e-commerce (PENDING → CONFIRMED → SHIPPED → DELIVERED) è un esempio di:
   - a) Command
   - b) Memento
   - c) State ✓
   - d) Chain of Responsibility
4. Aggiungi lo stato `PAYMENT_FAILED` alla macchina a stati dell'ordine: da quale stato si arriva e a quale si può andare?

<details>
<summary>Risposte attese</summary>

1. State: l'oggetto cambia il proprio comportamento *autonomamente* al variare dello stato interno — non c'è un selettore esterno. Le transizioni sono gestite internamente dagli oggetti stato. Strategy: il client seleziona *esplicitamente* quale algoritmo usare; l'oggetto non cambia strategia da solo. In Strategy, non esistono transizioni; in State, le transizioni fanno parte del dominio.
2. Con N stati, ogni operazione richiede un `switch` con N case. Se si aggiunge un nuovo stato: modificare N switch (violazione OCP), rischio di dimenticare un case. Se si aggiunge un'operazione: aggiungere un case a tutti gli switch. La complessità cresce come O(N × M) dove N = stati, M = operazioni.
3. c)
4. `PAYMENT_FAILED` si raggiunge da `PENDING` quando il tentativo di pagamento fallisce. Da `PAYMENT_FAILED` si può andare a: `CONFIRMED` (riprova pagamento riuscita) o `CANCELLED` (utente non riprova). Aggiornamento al diagramma: `PENDING → PAYMENT_FAILED` (pagamento rifiutato), `PAYMENT_FAILED → CONFIRMED` (retry riuscito), `PAYMENT_FAILED → CANCELLED` (nessun retry).

</details>
