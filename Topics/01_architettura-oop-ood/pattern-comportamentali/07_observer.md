# Observer

← [Memento](06_memento.md) | [State →](08_state.md)

---

## Introduzione e motivazioni

**Scopo:** Definire una dipendenza uno-a-molti tra oggetti: quando un oggetto cambia stato, tutti i suoi dipendenti vengono notificati e aggiornati automaticamente.

**Problema risolto:** Il producer di dati non deve conoscere in anticipo i consumer. I consumer si registrano dinamicamente e ricevono notifiche senza polling continuo. Questo disaccoppia produttori e consumatori: si possono aggiungere nuovi consumer senza modificare il producer.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Subject (Observable)** | Mantiene la lista di Observer; notifica al cambio di stato |
| **Observer** | Interfaccia con `update()` — riceve la notifica |
| **ConcreteSubject** | Stato concreto; chiama `notifyObservers()` dopo ogni modifica |
| **ConcreteObserver** | Reagisce alla notifica aggiornando il proprio stato |

---

## Come funziona

```mermaid
sequenceDiagram
    participant S as StockMarket (Subject)
    participant O1 as MobileApp (Observer)
    participant O2 as WebDashboard (Observer)
    participant O3 as AlertService (Observer)

    O1->>S: subscribe(O1)
    O2->>S: subscribe(O2)
    O3->>S: subscribe(O3)

    Note over S: Prezzo AAPL cambia

    S->>S: setState(newPrice)
    S->>O1: update(AAPL, 182.50)
    S->>O2: update(AAPL, 182.50)
    S->>O3: update(AAPL, 182.50)
    O3->>O3: verifica soglia → invia alert
```

---

## Esempi di codice

### Sistema di monitoraggio mercato azionario (Java)

```java
// Observer: interfaccia generica per ricevere notifiche su eventi di tipo E
@FunctionalInterface
public interface StockObserver {
    void onPriceChange(String ticker, double oldPrice, double newPrice);
}

// Subject: azione in borsa — notifica tutti gli observer ad ogni cambio prezzo
public class Stock {
    private final String               ticker;
    private       double               price;
    // Lista thread-safe per supportare subscribe/unsubscribe concorrenti
    private final List<StockObserver>  observers = new CopyOnWriteArrayList<>();

    public Stock(String ticker, double initialPrice) {
        this.ticker = ticker;
        this.price  = initialPrice;
    }

    // Registrazione
    public void subscribe(StockObserver observer)   { observers.add(observer); }
    public void unsubscribe(StockObserver observer) { observers.remove(observer); }

    // Modifica stato + notifica automatica
    public void setPrice(double newPrice) {
        if (Double.compare(newPrice, this.price) == 0) return;  // no-op se invariato
        double oldPrice = this.price;
        this.price = newPrice;
        notifyObservers(oldPrice, newPrice);
    }

    // Notifica: push model (invia il valore nel callback)
    private void notifyObservers(double oldPrice, double newPrice) {
        observers.forEach(obs -> obs.onPriceChange(ticker, oldPrice, newPrice));
    }

    public String getTicker() { return ticker; }
    public double getPrice()  { return price; }
}

// ConcreteObserver 1: dashboard Web — aggiorna la UI
public class WebDashboard implements StockObserver {
    private final String name;

    public WebDashboard(String name) { this.name = name; }

    @Override
    public void onPriceChange(String ticker, double oldPrice, double newPrice) {
        double change = ((newPrice - oldPrice) / oldPrice) * 100;
        System.out.printf("[%s] %s: %.2f → %.2f (%.2f%%)%n",
            name, ticker, oldPrice, newPrice, change);
    }
}

// ConcreteObserver 2: servizio di alert — notifica se il cambio supera soglia
public class PriceAlertService implements StockObserver {
    private final double thresholdPct;  // soglia in percentuale
    private final String recipientEmail;

    public PriceAlertService(double thresholdPct, String email) {
        this.thresholdPct   = thresholdPct;
        this.recipientEmail = email;
    }

    @Override
    public void onPriceChange(String ticker, double oldPrice, double newPrice) {
        double changePct = Math.abs((newPrice - oldPrice) / oldPrice) * 100;
        if (changePct >= thresholdPct) {
            System.out.printf("[ALERT] Email a %s: %s ha variato del %.1f%% (%.2f → %.2f)%n",
                recipientEmail, ticker, changePct, oldPrice, newPrice);
        }
    }
}

// ConcreteObserver 3: app mobile — notifica push
public class MobileApp implements StockObserver {
    private final String userId;

    public MobileApp(String userId) { this.userId = userId; }

    @Override
    public void onPriceChange(String ticker, double oldPrice, double newPrice) {
        System.out.printf("[MOBILE %s] Push: %s ora vale %.2f%n", userId, ticker, newPrice);
    }
}

// Client: compone Subject e Observer
public class StockMonitor {
    public static void main(String[] args) {
        Stock apple  = new Stock("AAPL", 180.00);
        Stock google = new Stock("GOOG", 2800.00);

        // Observer registrati su Apple
        apple.subscribe(new WebDashboard("Dashboard Principale"));
        apple.subscribe(new PriceAlertService(2.0, "trader@example.com")); // alert se > 2%
        apple.subscribe(new MobileApp("user-42"));

        // Solo la dashboard su Google
        google.subscribe(new WebDashboard("Dashboard Principale"));

        System.out.println("=== Aggiornamenti AAPL ===");
        apple.setPrice(182.50);  // +1.39% — niente alert
        apple.setPrice(175.00);  // -4.12% — alert!

        System.out.println("\n=== Aggiornamento GOOG ===");
        google.setPrice(2750.00);  // solo la dashboard riceve

        // Unsubscribe dinamico
        StockObserver mobile = new MobileApp("user-99");
        apple.subscribe(mobile);
        apple.setPrice(176.00);
        apple.unsubscribe(mobile);  // si disconnette
        apple.setPrice(177.00);     // mobile non riceve più
    }
}
```

---

## Caso d'uso reale

**Contesto:** Spring Application Events e RxJava/Project Reactor.  
Spring `ApplicationEventPublisher` è un Observer bus: i componenti pubblicano eventi (`applicationEventPublisher.publishEvent(event)`) e i listener registrati con `@EventListener` ricevono la notifica. In sistemi reattivi, RxJava `Observable` e Project Reactor `Flux`/`Mono` sono Observer pattern asincroni: il `Subscriber` riceve eventi dal `Publisher` (Subject) senza polling, con backpressure.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Observer (sync)** | Semplice; immediato; type-safe | Accoppiamento temporale: subscriber devono essere pronti |
| **Reactive Streams (RxJava)** | Async; backpressure; composizione | Curva di apprendimento; overhead per casi semplici |
| **Event Bus (Guava)** | Anonimato; riflection-based | Debug difficile; nessun tipo statico |
| **Polling** | Semplice | Inefficiente; latenza; spreco di risorse |

---

## Best practice

1. **Usare `CopyOnWriteArrayList`** per la lista degli observer in ambienti multi-thread: evita `ConcurrentModificationException` durante la notifica.
2. **Preferire il push model** (passare i dati nel callback) al pull model (l'observer legge dal subject) per ridurre l'accoppiamento.
3. **Evitare logiche pesanti nel callback `update()`:** le notifiche sono sincrone per default — elaborazioni lente bloccano tutti gli observer successivi.
4. **Supportare l'unsubscribe** per evitare memory leak (observer "zombie" che rimangono registrati dopo il ciclo di vita del componente).
5. **Specificare l'ordinamento delle notifiche** se gli observer hanno dipendenze tra loro.

---

## Anti-pattern e errori comuni

1. **Memory leak da observer non rimossi:** widget UI registrati come observer che rimangono in memoria dopo la chiusura della finestra.
2. **Cascata di notifiche:** `update()` di un observer modifica il Subject, che notifica di nuovo → loop infinito.
3. **Observer che conosce troppo il Subject:** accoppiamento eccessivo che vanifica il disaccoppiamento del pattern.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 293–303
- `java.util.Observable` / `java.util.Observer` (deprecato in Java 9 — usare `PropertyChangeSupport` o Reactive Streams)
- Spring `ApplicationEventPublisher` e `@EventListener`
- RxJava 3 / Project Reactor — Observer asincrono con backpressure

---

## Riepilogo

- Observer definisce una dipendenza uno-a-molti: un Subject notifica N Observer
- Disaccoppia produttori e consumatori — si aggiungono observer senza modificare il subject
- Push model vs pull model: push è più disaccoppiato
- Memory leak e cascate di notifiche sono i rischi principali
- Reactive Streams è l'evoluzione asincrona moderna dell'Observer

---

## Domande di verifica

1. Qual è la differenza tra push model e pull model nel pattern Observer?
2. Perché `java.util.Observable` è stato deprecato in Java 9?
3. **(Scelta multipla)** `@EventListener` di Spring è un esempio di:
   - a) Chain of Responsibility
   - b) Observer ✓
   - c) Mediator
   - d) Command
4. Hai un Observer che riceve aggiornamenti di prezzo e li scrive su un database. La scrittura impiega 200ms. Che problema si crea e come lo risolveresti?

<details>
<summary>Risposte attese</summary>

1. Push model: il Subject passa i nuovi dati direttamente nell'`update()` (es. `update(ticker, oldPrice, newPrice)`). L'Observer non deve interrogare il Subject. Pull model: `update()` riceve solo la notifica "qualcosa è cambiato"; l'Observer poi chiama il Subject per ottenere i dati (`subject.getPrice()`). Push: meno accoppiamento, i dati sono già nel callback. Pull: più flessibile quando l'Observer ha bisogno solo di parte dei dati.
2. Problemi principali: (1) `Observable` è una classe, non un'interfaccia — impossibile estenderla se si estende già un'altra classe. (2) Metodi non thread-safe. (3) API poco espressiva. La JDK 9 raccomanda `java.beans.PropertyChangeSupport`, `java.util.concurrent.Flow` (Reactive Streams), o framework come RxJava.
3. b)
4. Problema: la notifica è sincrona — 200ms di scrittura DB blocca la pipeline di notifiche per tutti gli observer successivi. Se arrivano 100 aggiornamenti al secondo, si accumula un backlog. Soluzione: rendere il callback asincrono. Opzioni: (a) l'Observer mette l'evento in una `BlockingQueue` e un thread separato scrive nel DB. (b) Usare `@Async` in Spring. (c) Usare Reactive Streams con `publishOn(Schedulers.boundedElastic())` per eseguire la scrittura su un thread pool dedicato senza bloccare il publisher.

</details>
