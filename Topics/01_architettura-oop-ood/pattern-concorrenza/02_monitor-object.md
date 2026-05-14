# Monitor Object

← [Introduzione Concorrenza](01_introduzione.md) | [Active Object →](03_active-object.md)

---

## Introduzione e motivazioni

**Scopo:** Sincronizzare l'esecuzione dei metodi concorrenti di un oggetto per garantire che un solo metodo venga eseguito per volta, e permettere ai thread di aspettare il soddisfacimento di condizioni invarianti dell'oggetto.

**Problema risolto:** Più thread accedono agli stessi dati condivisi (es. coda, cache, pool). Senza sincronizzazione si hanno race condition e stati inconsistenti. Monitor Object incapsula la sincronizzazione nell'oggetto stesso — il client non deve gestire lock espliciti.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Monitor Lock** | Lock implicito dell'oggetto — un solo thread alla volta può eseguire metodi sincronizzati |
| **Condition Variable** | Meccanismo per attendere/notificare condizioni interne (`wait()`/`notify()`) |
| **Monitor Interface** | I metodi pubblici dell'oggetto — tutti sincronizzati sul monitor lock |
| **Monitor State** | Le variabili di istanza protette dal monitor |

---

## Come funziona

```mermaid
sequenceDiagram
    participant T1 as Thread 1 (Producer)
    participant T2 as Thread 2 (Consumer)
    participant M as BoundedQueue (Monitor)

    T1->>M: put("item-1")
    Note over M: acquisisce lock
    M->>M: queue.add("item-1")
    M-->>T1: return (rilascia lock)

    T2->>M: take()
    Note over M: acquisisce lock
    M->>M: return queue.poll()
    M-->>T2: "item-1" (rilascia lock)

    T2->>M: take() [coda vuota]
    Note over M: acquisisce lock
    M->>M: wait() — rilascia lock temporaneamente
    T1->>M: put("item-2")
    Note over M: lock libero; T1 acquisisce
    M->>M: queue.add("item-2")
    M->>M: notifyAll() — sveglia T2
    M-->>T1: return
    M->>M: T2 riacquisisce lock
    M-->>T2: "item-2"
```

---

## Esempi di codice

### BoundedQueue thread-safe (Java) — implementazione manuale del Monitor

```java
import java.util.LinkedList;
import java.util.Queue;

/**
 * Coda bounded thread-safe che implementa il pattern Monitor Object.
 * - Un solo thread alla volta può eseguire put() o take()
 * - put() aspetta se la coda è piena
 * - take() aspetta se la coda è vuota
 */
public class BoundedQueue<T> {
    private final Queue<T> queue    = new LinkedList<>();  // stato del monitor
    private final int      capacity;                       // invariante immutabile

    public BoundedQueue(int capacity) {
        if (capacity <= 0) throw new IllegalArgumentException("capacity deve essere > 0");
        this.capacity = capacity;
    }

    // Metodo sincronizzato sul monitor lock dell'oggetto
    public synchronized void put(T item) throws InterruptedException {
        // Attesa su condition variable: coda piena
        // Uso di while (non if) per protezione da spurious wakeup
        while (queue.size() == capacity) {
            System.out.printf("[PUT] Coda piena (%d/%d), thread %s in attesa%n",
                queue.size(), capacity, Thread.currentThread().getName());
            wait();  // rilascia il lock e sospende il thread
        }
        queue.add(item);
        System.out.printf("[PUT] Inserito: %s (dimensione: %d)%n", item, queue.size());
        notifyAll();  // sveglia tutti i thread in wait (consumatori + produttori)
    }

    // Metodo sincronizzato: take aspetta se la coda è vuota
    public synchronized T take() throws InterruptedException {
        while (queue.isEmpty()) {
            System.out.printf("[TAKE] Coda vuota, thread %s in attesa%n",
                Thread.currentThread().getName());
            wait();  // rilascia il lock e sospende il thread
        }
        T item = queue.poll();
        System.out.printf("[TAKE] Estratto: %s (dimensione: %d)%n", item, queue.size());
        notifyAll();  // sveglia eventuali produttori in attesa di spazio
        return item;
    }

    // Metodo sincronizzato: lettura sicura della dimensione corrente
    public synchronized int size() {
        return queue.size();
    }
}

// Alternativa idiomatica JDK: ArrayBlockingQueue (già implementa Monitor Object)
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

public class ProducerConsumerDemo {
    public static void main(String[] args) throws InterruptedException {
        // ArrayBlockingQueue è l'implementazione JDK del Monitor Object per code bounded
        BlockingQueue<String> queue = new ArrayBlockingQueue<>(5);

        // Producer thread
        Thread producer = new Thread(() -> {
            try {
                for (int i = 1; i <= 10; i++) {
                    queue.put("task-" + i);  // blocca se la coda è piena
                    System.out.printf("[Producer] Inserito task-%d%n", i);
                    Thread.sleep(100);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "Producer-1");

        // Consumer thread
        Thread consumer = new Thread(() -> {
            try {
                for (int i = 1; i <= 10; i++) {
                    String task = queue.take();  // blocca se la coda è vuota
                    System.out.printf("[Consumer] Elaborato: %s%n", task);
                    Thread.sleep(300);  // elaborazione più lenta del producer
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "Consumer-1");

        producer.start();
        consumer.start();
        producer.join();
        consumer.join();
        System.out.println("Elaborazione completata");
    }
}
```

---

## Caso d'uso reale

**Contesto:** `java.util.concurrent.ArrayBlockingQueue` e `LinkedBlockingQueue` nella JDK.  
`ArrayBlockingQueue` è un'implementazione diretta del Monitor Object pattern: usa `ReentrantLock` con due `Condition` (`notFull`, `notEmpty`) per proteggere lo stato interno e implementare l'attesa condizionale. È usata internamente da `ThreadPoolExecutor` come work queue. `synchronized` keyword in Java e `lock/unlock` di `ReentrantLock` sono i mattoni del pattern.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Monitor Object** | Incapsula sync; client ignora lock | Granularità grossa; possibile bottleneck |
| **Lock esplicito (ReentrantLock)** | Più controllo; tryLock; timeout | Complessità; rischio di dimenticare unlock |
| **Atomic variables** | Lock-free; alte performance su variabili semplici | Solo per singole variabili primitive |
| **CopyOnWrite** | Thread-safe senza lock in lettura | Alto costo in scrittura; memoria |

---

## Best practice

1. **Usare `while` invece di `if`** prima di `wait()` — protezione da spurious wakeup.
2. **Preferire `notifyAll()` a `notify()`** quando ci sono condizioni diverse — più sicuro con più tipi di thread.
3. **Incapsulare sempre la sincronizzazione** — mai richiedere al client di acquisire lock esterni.
4. **Preferire le classi `java.util.concurrent`** (`ArrayBlockingQueue`, `Semaphore`, `CountDownLatch`) alle implementazioni manuali.
5. **Evitare chiamate a metodi esterni dentro `synchronized`** — rischio di deadlock.

---

## Anti-pattern e errori comuni

1. **Uso di `if` invece di `while` per `wait()`:** spurious wakeup può riattivare il thread prima che la condizione sia vera.
2. **Lock troppo ampio:** sincronizzare un metodo intero che include I/O o operazioni lente — degrada il throughput.
3. **Deadlock per lock annidati:** thread A acquisisce lock X poi Y; thread B acquisisce lock Y poi X → deadlock.

---

## Riferimenti

- *Pattern-Oriented Software Architecture, Vol. 2* — Schmidt et al., pag. 399–440
- *Java Concurrency in Practice* — Brian Goetz, cap. 4
- `java.util.concurrent.ArrayBlockingQueue` — implementazione di riferimento

---

## Riepilogo

- Monitor Object incapsula la sincronizzazione nell'oggetto — il client non gestisce lock
- Il monitor lock garantisce mutua esclusione sui metodi sincronizzati
- `wait()/notifyAll()` implementano le condition variables per attesa condizionale
- `ArrayBlockingQueue` e `LinkedBlockingQueue` sono la versione JDK del pattern
- Sempre `while` prima di `wait()` per protezione da spurious wakeup

---

## Domande di verifica

1. Perché si usa `while` invece di `if` prima di `wait()`?
2. Qual è la differenza tra `notify()` e `notifyAll()`?
3. **(Scelta multipla)** `ArrayBlockingQueue.put()` che si blocca quando la coda è piena è un esempio di:
   - a) Active Object
   - b) Monitor Object ✓
   - c) Thread Pool
   - d) Half-Sync/Half-Async
4. Implementa un `ReadWriteLock` semplificato usando Monitor Object: i lettori possono accedere concorrentemente, ma uno scrittore ha accesso esclusivo.

<details>
<summary>Risposte attese</summary>

1. Spurious wakeup: la JVM può risvegliare un thread da `wait()` senza che `notify()` sia stato chiamato. Con `if`, il thread procederebbe senza verificare nuovamente la condizione — potrebbe trovare lo stato ancora invalido (es. coda ancora vuota). Con `while`, dopo ogni risveglio la condizione viene riverificata — se non è soddisfatta, si torna in `wait()`. Questo è il pattern corretto secondo la documentazione di `Object.wait()`.
2. `notify()`: sveglia un solo thread in attesa (scelto arbitrariamente dalla JVM). Se il thread svegliato non può procedere (condizione ancora falsa), nessun altro thread viene svegliato — potenziale starvation. `notifyAll()`: sveglia tutti i thread in attesa — tutti verificano la condizione e solo quelli che possono procedere continuano. È più sicuro ma più costoso. Regola: usare `notifyAll()` quando ci sono thread in attesa su condizioni diverse; `notify()` solo se tutti i thread aspettano la stessa condizione e una sola unità di lavoro è disponibile per risveglio.
3. b)
4. `class SimpleReadWriteLock { private int readers = 0; private boolean writing = false; public synchronized void acquireRead() throws InterruptedException { while (writing) wait(); readers++; } public synchronized void releaseRead() { readers--; if (readers == 0) notifyAll(); } public synchronized void acquireWrite() throws InterruptedException { while (writing || readers > 0) wait(); writing = true; } public synchronized void releaseWrite() { writing = false; notifyAll(); } }`

</details>
