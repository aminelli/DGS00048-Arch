# Thread Pool

← [Half-Sync/Half-Async](04_half-sync-half-async.md) | [DDD — Introduzione →](../../02_domain-driven-design/principi-fondamentali/01_introduzione.md)

---

## Introduzione e motivazioni

**Scopo:** Gestire un pool pre-allocato di thread riutilizzabili per eseguire task in modo efficiente, evitando l'overhead di creazione/distruzione dei thread per ogni richiesta.

**Problema risolto:** Creare un nuovo thread per ogni richiesta è costoso (allocazione stack, registrazione OS) e non scalabile. Senza controllo, il numero di thread può crescere senza limite, esaurendo la memoria. Thread Pool risolve entrambi i problemi: pre-alloca thread riutilizzabili e limita la concorrenza massima.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Core Pool Size** | Numero minimo di thread sempre mantenuti attivi |
| **Max Pool Size** | Numero massimo di thread concorrenti |
| **Work Queue** | Coda di task in attesa (Monitor Object internamente) |
| **Keep-Alive Time** | Tempo dopo cui thread extra (oltre il core) vengono terminati |
| **Rejection Policy** | Comportamento quando coda e pool sono pieni |
| **Thread Factory** | Creazione dei thread (naming, daemon, priorità) |

---

## Come funziona

```mermaid
stateDiagram-v2
    [*] --> Idle : thread creato (core pool)
    Idle --> Executing : task assegnato dalla queue
    Executing --> Idle : task completato
    Idle --> [*] : keep-alive scaduto (extra thread)

    state "Task Submit" as TS
    TS --> CorePool : core threads disponibili
    TS --> WorkQueue : core pool pieno
    TS --> ExtraThread : core pool pieno + queue piena
    TS --> RejectionPolicy : max pool + queue pieni

    note right of WorkQueue : LinkedBlockingQueue <br> ArrayBlockingQueue <br> SynchronousQueue
```

---

## Esempi di codice

### ThreadPoolExecutor configurato manualmente (Java)

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

// *** Custom ThreadFactory: thread denominati per monitoraggio ***
class NamedThreadFactory implements ThreadFactory {
    private final String        prefix;
    private final AtomicInteger counter = new AtomicInteger(0);

    NamedThreadFactory(String prefix) { this.prefix = prefix; }

    @Override
    public Thread newThread(Runnable r) {
        Thread t = new Thread(r, prefix + "-" + counter.incrementAndGet());
        t.setDaemon(true);  // non blocca la JVM allo shutdown
        System.out.println("[ThreadFactory] Creato: " + t.getName());
        return t;
    }
}

// *** Rejection Policy personalizzata: log + scarto ***
class LogAndDiscardPolicy implements RejectedExecutionHandler {
    @Override
    public void rejectedExecution(Runnable r, ThreadPoolExecutor executor) {
        System.err.printf("[REJECTED] Task scartato! QueueSize=%d, ActiveThreads=%d%n",
            executor.getQueue().size(), executor.getActiveCount());
        // Metriche/alert qui in produzione
    }
}

// *** Configurazione ThreadPoolExecutor per un servizio di elaborazione dati ***
public class DataProcessingThreadPool {
    // Regola generale:
    // - CPU-bound: corePoolSize = Runtime.getRuntime().availableProcessors()
    // - I/O-bound: corePoolSize = N * (1 + Twait/Tcompute) — più thread per compensare l'attesa
    private static final int CORE_POOL  = Runtime.getRuntime().availableProcessors();
    private static final int MAX_POOL   = CORE_POOL * 4;  // I/O-bound: più thread
    private static final int QUEUE_SIZE = 200;

    private final ThreadPoolExecutor executor;

    public DataProcessingThreadPool() {
        this.executor = new ThreadPoolExecutor(
            CORE_POOL,                              // thread sempre attivi
            MAX_POOL,                               // massimo thread concorrenti
            60L, TimeUnit.SECONDS,                  // keep-alive per thread extra
            new ArrayBlockingQueue<>(QUEUE_SIZE),   // coda bounded (backpressure)
            new NamedThreadFactory("data-worker"),  // thread con nome significativo
            new LogAndDiscardPolicy()               // policy di rifiuto
        );

        // Prewarm: avvia immediatamente tutti i core thread (non aspettare il primo task)
        executor.prestartAllCoreThreads();
        System.out.printf("[Pool] Avviato con %d core thread, max=%d, queue=%d%n",
            CORE_POOL, MAX_POOL, QUEUE_SIZE);
    }

    // Sottomissione di task con ritorno di Future
    public <T> Future<T> submit(Callable<T> task) {
        return executor.submit(task);
    }

    // Sottomissione fire-and-forget
    public void execute(Runnable task) {
        executor.execute(task);
    }

    // Metriche del pool
    public void printStats() {
        System.out.printf("[Stats] Active=%d, Pool=%d, Queue=%d, Completed=%d%n",
            executor.getActiveCount(),
            executor.getPoolSize(),
            executor.getQueue().size(),
            executor.getCompletedTaskCount());
    }

    // Shutdown ordinato: completa i task in coda, poi termina
    public void shutdown() throws InterruptedException {
        System.out.println("[Pool] Shutdown: attendo completamento task in coda...");
        executor.shutdown();
        if (!executor.awaitTermination(30, TimeUnit.SECONDS)) {
            System.err.println("[Pool] Timeout shutdown — forzo terminazione");
            executor.shutdownNow();
        }
        System.out.println("[Pool] Terminato");
    }
}

// *** Esempio d'uso: elaborazione parallela di record ***
public class BatchProcessingDemo {
    public static void main(String[] args) throws Exception {
        DataProcessingThreadPool pool = new DataProcessingThreadPool();
        List<Future<String>> futures  = new ArrayList<>();

        // Sottomissione di 50 task di elaborazione
        for (int i = 1; i <= 50; i++) {
            final int taskId = i;
            Future<String> f = pool.submit(() -> {
                // Simulazione elaborazione I/O-bound
                Thread.sleep(100 + (long)(Math.random() * 400));
                return "result-" + taskId;
            });
            futures.add(f);
        }

        System.out.println("[Main] Tutti i task sottomessi");
        pool.printStats();

        // Raccolta risultati
        int completed = 0;
        for (Future<String> f : futures) {
            try {
                f.get(5, TimeUnit.SECONDS);
                completed++;
            } catch (TimeoutException e) {
                System.err.println("Task timeout");
            } catch (ExecutionException e) {
                System.err.println("Task fallito: " + e.getCause().getMessage());
            }
        }

        System.out.printf("[Main] Completati: %d / %d%n", completed, futures.size());
        pool.printStats();
        pool.shutdown();
    }
}
```

---

## Caso d'uso reale

**Contesto:** `java.util.concurrent.Executors` e Spring `ThreadPoolTaskExecutor`.  
`Executors.newFixedThreadPool(n)` crea un `ThreadPoolExecutor` con `corePoolSize == maxPoolSize` e coda unbounded — adatto per task stabili e prevedibili. Spring `ThreadPoolTaskExecutor` è la configurazione standard dei backend REST: ogni HTTP request è un task gestito dal servlet container thread pool (Tomcat default: 200 thread). `ForkJoinPool.commonPool()` usato da `CompletableFuture` e parallel streams è una variante work-stealing del Thread Pool.

---

## Confronto tra policy di rifiuto

| Policy | Comportamento | Quando usarla |
|--------|---------------|---------------|
| **AbortPolicy** (default) | Lancia `RejectedExecutionException` | Quando il client deve gestire il rifiuto |
| **CallerRunsPolicy** | Esegue il task nel thread chiamante | Backpressure naturale; rallenta il producer |
| **DiscardPolicy** | Scarta silenziosamente il task | Solo per task non critici |
| **DiscardOldestPolicy** | Scarta il task più vecchio in coda | Quando i task recenti sono più importanti |

---

## Best practice

1. **CPU-bound:** `corePoolSize = availableProcessors()`; I/O-bound: `corePoolSize = N * (1 + Twait/Tcompute)`.
2. **Mai `Executors.newCachedThreadPool()` in produzione** — crea thread illimitati, rischio OOM.
3. **Usare una coda bounded** (`ArrayBlockingQueue`) per applicare backpressure.
4. **Denominare i thread** con `ThreadFactory` — essenziale per diagnostica e thread dump.
5. **Shutdown ordinato** sempre — `shutdown()` + `awaitTermination()` per non perdere task.

---

## Anti-pattern e errori comuni

1. **`newCachedThreadPool()` sotto carico:** crea N thread per N richieste simultanee — identico al "thread per richiesta" senza limite.
2. **Coda unbounded con task lenti:** i task si accumulano senza mai essere rifiutati — memory leak e latenza infinita.
3. **Ignorare `RejectedExecutionException`:** se la policy lancia eccezione, il chiamante deve gestirla; ignorarla = perdita di task silenziosa.

---

## Riferimenti

- *Pattern-Oriented Software Architecture, Vol. 2* — Schmidt et al., pag. 471–510
- `java.util.concurrent.ThreadPoolExecutor` — documentazione JDK
- *Java Concurrency in Practice* — Brian Goetz, cap. 8 (Applying Thread Pools)

---

## Riepilogo

- Thread Pool pre-alloca thread riutilizzabili — elimina overhead di creazione per ogni task
- `ThreadPoolExecutor` è la classe Java di riferimento con 6 parametri configurabili
- CPU-bound: thread = CPU; I/O-bound: thread = CPU × (1 + Twait/Tcompute)
- Coda bounded + CallerRunsPolicy = backpressure naturale
- Mai `newCachedThreadPool()` in produzione; sempre shutdown ordinato

---

## Domande di verifica

1. Quale formula si usa per dimensionare un thread pool I/O-bound?
2. Quando si usa `CallerRunsPolicy` e qual è il suo effetto?
3. **(Scelta multipla)** `Executors.newFixedThreadPool(10)` crea:
   - a) 10 thread con coda illimitata ✓
   - b) 10 thread con coda di 10 elementi
   - c) Thread illimitati con timeout 60s
   - d) Un ForkJoinPool
4. Un servizio riceve 1000 richieste/secondo, ognuna richiede 200ms di I/O e 50ms di CPU. Hai 8 core. Quanti thread dovresti configurare nel pool?

<details>
<summary>Risposte attese</summary>

1. Formula di Little per thread pool I/O-bound: `N = Ncpu × Ucpu × (1 + Twait/Tcompute)` dove Ncpu = numero di core CPU, Ucpu = utilizzo target (es. 0.8 = 80%), Twait = tempo medio di attesa I/O, Tcompute = tempo medio di CPU. Per task puri I/O (Tcompute ≈ 0), la formula diverge — si usa un limite pratico basato su memoria e test di carico.
2. `CallerRunsPolicy`: quando sia la coda che il pool sono pieni, il task viene eseguito nel thread che ha chiamato `submit()` (tipicamente il thread del producer). Effetto: il producer si blocca durante l'esecuzione del task — non può sottomettere nuovi task. Questo rallenta automaticamente il producer, applicando backpressure senza eccezioni. Si usa quando i task non possono essere scartati e si vuole che il sistema si autoregoli sotto carico.
3. a) — `newFixedThreadPool(n)` crea un `ThreadPoolExecutor(n, n, 0L, ..., new LinkedBlockingQueue<>())` — la `LinkedBlockingQueue` senza capacità è praticamente unbounded (Integer.MAX_VALUE).
4. Twait = 200ms, Tcompute = 50ms, Ncpu = 8, Ucpu = 0.8 (target 80%). N = 8 × 0.8 × (1 + 200/50) = 8 × 0.8 × 5 = 32 thread. A 1000 req/sec con 250ms totali, Little's Law: throughput = N/Tlatency → 32/0.25 = 128 req/sec per pool. Per 1000 req/sec servono 1000 × 0.25 = 250 thread nel teorico — ma in pratica si valida con load testing e si parte da 32, monitorando la queue depth.

</details>
