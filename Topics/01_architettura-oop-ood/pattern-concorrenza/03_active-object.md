# Active Object

← [Monitor Object](02_monitor-object.md) | [Half-Sync/Half-Async →](04_half-sync-half-async.md)

---

## Introduzione e motivazioni

**Scopo:** Disaccoppiare l'invocazione di un metodo dalla sua esecuzione, permettendo al chiamante di continuare senza bloccarsi. Il metodo viene eseguito nel thread dell'oggetto attivo, non in quello del chiamante.

**Problema risolto:** Un client chiama un metodo su un oggetto ma non vuole aspettarne il completamento (es. richiesta HTTP, elaborazione di un file). Senza Active Object, il client si blocca durante l'esecuzione. Il pattern introduce un'indirezione: la chiamata diventa un messaggio in una coda; un thread dedicato esegue i messaggi in ordine.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Proxy** | Interfaccia pubblica del Active Object; riceve le chiamate e le mette in coda |
| **Activation Queue** | Coda thread-safe di richieste in attesa di esecuzione |
| **Servant** | Oggetto che contiene la vera implementazione dei metodi |
| **Scheduler** | Loop che estrae richieste dalla coda e le consegna al Servant |
| **Future / Promise** | Handle restituito al chiamante per ricevere il risultato quando disponibile |
| **Method Request** | Incapsula la chiamata (metodo + parametri) come oggetto |

---

## Come funziona

```mermaid
sequenceDiagram
    participant C as Client Thread
    participant P as ActiveObjectProxy
    participant Q as ActivationQueue
    participant S as Scheduler Thread
    participant Sv as Servant

    C->>P: computeAsync(data)
    P->>Q: enqueue(MethodRequest(computeAsync, data))
    P-->>C: Future<Result>  ← Client non si blocca

    Note over C: Client continua ad eseguire...

    S->>Q: dequeue()
    Q-->>S: MethodRequest
    S->>Sv: compute(data)
    Sv-->>S: Result
    S->>S: future.complete(result)

    C->>C: future.get() ← ora il risultato è disponibile
```

---

## Esempi di codice

### Active Object per elaborazione asincrona di immagini (Java)

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicBoolean;

// *** Method Request: incapsula una chiamata come oggetto ***
@FunctionalInterface
interface ImageTask {
    byte[] execute();
}

// *** Servant: logica di elaborazione (eseguita nel thread dell'Active Object) ***
class ImageProcessor {
    public byte[] resize(byte[] imageData, int width, int height) {
        System.out.printf("[Servant] Resize %dx%d nel thread: %s%n",
            width, height, Thread.currentThread().getName());
        simulateWork(200); // simulazione elaborazione
        return ("[RESIZED:" + width + "x" + height + "]").getBytes();
    }

    public byte[] applyFilter(byte[] imageData, String filterName) {
        System.out.printf("[Servant] Filtro '%s' nel thread: %s%n",
            filterName, Thread.currentThread().getName());
        simulateWork(300);
        return ("[FILTERED:" + filterName + "]").getBytes();
    }

    public byte[] compress(byte[] imageData, int quality) {
        System.out.printf("[Servant] Compressione qualità=%d nel thread: %s%n",
            quality, Thread.currentThread().getName());
        simulateWork(150);
        return ("[COMPRESSED:q" + quality + "]").getBytes();
    }

    private void simulateWork(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}

// *** Proxy: interfaccia pubblica — il client chiama questi metodi ***
public class ImageProcessingActiveObject {
    private final ImageProcessor        servant;          // logica reale
    private final BlockingQueue<Runnable> activationQueue; // coda di richieste
    private final ExecutorService       scheduler;        // thread del Active Object
    private final AtomicBoolean         running;

    public ImageProcessingActiveObject() {
        this.servant          = new ImageProcessor();
        this.activationQueue  = new LinkedBlockingQueue<>();  // Monitor Object internamente
        this.scheduler        = Executors.newSingleThreadExecutor(r -> {
            Thread t = new Thread(r, "ActiveObject-Scheduler");
            t.setDaemon(true);
            return t;
        });
        this.running = new AtomicBoolean(true);

        // Avvia il loop dello scheduler
        this.scheduler.submit(this::schedulerLoop);
    }

    // Loop dello scheduler: estrae e processa le richieste in ordine FIFO
    private void schedulerLoop() {
        while (running.get() || !activationQueue.isEmpty()) {
            try {
                Runnable task = activationQueue.poll(100, TimeUnit.MILLISECONDS);
                if (task != null) task.run();
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                break;
            }
        }
    }

    // *** Metodi proxy: enqueue il Method Request, restituiscono Future ***

    public CompletableFuture<byte[]> resizeAsync(byte[] data, int width, int height) {
        CompletableFuture<byte[]> future = new CompletableFuture<>();
        activationQueue.offer(() -> {   // Method Request come lambda
            try {
                future.complete(servant.resize(data, width, height));
            } catch (Exception e) {
                future.completeExceptionally(e);
            }
        });
        System.out.printf("[Proxy] resizeAsync enqueued (thread: %s)%n",
            Thread.currentThread().getName());
        return future; // restituito immediatamente — client non si blocca
    }

    public CompletableFuture<byte[]> applyFilterAsync(byte[] data, String filter) {
        CompletableFuture<byte[]> future = new CompletableFuture<>();
        activationQueue.offer(() -> {
            try {
                future.complete(servant.applyFilter(data, filter));
            } catch (Exception e) {
                future.completeExceptionally(e);
            }
        });
        return future;
    }

    public CompletableFuture<byte[]> compressAsync(byte[] data, int quality) {
        CompletableFuture<byte[]> future = new CompletableFuture<>();
        activationQueue.offer(() -> {
            try {
                future.complete(servant.compress(data, quality));
            } catch (Exception e) {
                future.completeExceptionally(e);
            }
        });
        return future;
    }

    // Shutdown ordinato dello scheduler
    public void shutdown() throws InterruptedException {
        running.set(false);
        scheduler.shutdown();
        scheduler.awaitTermination(5, TimeUnit.SECONDS);
    }
}

// *** Client: non si blocca sulle chiamate asincrone ***
public class ImageServiceDemo {
    public static void main(String[] args) throws Exception {
        ImageProcessingActiveObject imgObj = new ImageProcessingActiveObject();
        byte[] imageData = "fake-image-bytes".getBytes();

        System.out.println("[Client] Invio richieste asincrone...");

        // Le chiamate ritornano immediatamente con un Future
        CompletableFuture<byte[]> resized   = imgObj.resizeAsync(imageData, 800, 600);
        CompletableFuture<byte[]> filtered  = imgObj.applyFilterAsync(imageData, "GRAYSCALE");
        CompletableFuture<byte[]> compressed = imgObj.compressAsync(imageData, 80);

        System.out.println("[Client] Richieste inviate, continuo ad eseguire...");

        // Composizione di Future: pipeline sequenziale
        CompletableFuture<byte[]> pipeline = resized
            .thenCompose(r -> imgObj.applyFilterAsync(r, "SHARPEN"))
            .thenCompose(r -> imgObj.compressAsync(r, 90));

        // Recupero risultati quando disponibili
        System.out.println("[Client] Resize result: "   + new String(resized.get()));
        System.out.println("[Client] Filter result: "   + new String(filtered.get()));
        System.out.println("[Client] Compress result: " + new String(compressed.get()));
        System.out.println("[Client] Pipeline result: " + new String(pipeline.get()));

        imgObj.shutdown();
    }
}
```

---

## Caso d'uso reale

**Contesto:** `java.util.concurrent.ExecutorService` + `Future<T>` / `CompletableFuture<T>`.  
`ExecutorService.submit(Callable)` è l'implementazione standard del Active Object in Java: la chiamata enqueue un task (Method Request), il pool di thread è lo scheduler, il `Future<T>` restituito è il handle per recuperare il risultato. `CompletableFuture.supplyAsync()` aggiunge composizione pipeline. Actor model di Akka e Project Loom Virtual Threads sono evoluzioni dirette del pattern.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Active Object** | Incapsula async; sequenzializzazione nell'Active Object | Overhead: coda, thread dedicato |
| **Callback** | Semplice; basso overhead | Callback hell; gestione errori complessa |
| **CompletableFuture diretto** | Idiomatico Java 8+; composizione | Nessun controllo sull'ordine di esecuzione |
| **Reactive (RxJava/Project Reactor)** | Backpressure; stream; composizione | Curva di apprendimento elevata |

---

## Best practice

1. **Dimensionare la coda** — una `LinkedBlockingQueue` illimitata può causare OOM sotto alta pressione.
2. **Gestire le eccezioni nel Future** — `completeExceptionally()` invece di inghiottire le eccezioni.
3. **Shutdown ordinato** — attendere il completamento delle richieste in coda prima di terminare.
4. **Usare `CompletableFuture`** per composizione di pipeline asincrone invece di `get()` bloccante.
5. **Un Active Object per risorsa o dominio** — non condividerne uno tra domini non correlati.

---

## Anti-pattern e errori comuni

1. **`future.get()` subito dopo l'invocazione:** annulla il beneficio del pattern — il client si blocca comunque.
2. **Coda illimitata con producer molto più veloce del consumer:** memory leak progressivo.
3. **Condivisione di stato mutabile tra Servant e client:** il Servant dovrebbe operare solo sui dati passati come parametri.

---

## Riferimenti

- *Pattern-Oriented Software Architecture, Vol. 2* — Schmidt et al., pag. 369–397
- `java.util.concurrent.ExecutorService` — implementazione standard
- Akka Actor model — evoluzione moderna del pattern

---

## Riepilogo

- Active Object disaccoppia invocazione ed esecuzione tramite coda di richieste
- Il Proxy riceve la chiamata, la incapsula e la mette in coda — ritorna un Future
- Lo Scheduler esegue le richieste in ordine nel thread dedicato del Servant
- `ExecutorService.submit(Callable)` è l'implementazione JDK del pattern
- Non chiamare `future.get()` immediatamente — annulla il beneficio dell'asincronia

---

## Domande di verifica

1. Quali sono i sei componenti del pattern Active Object e il loro ruolo?
2. Perché `future.get()` subito dopo la chiamata asincrona è un anti-pattern?
3. **(Scelta multipla)** `executorService.submit(() -> computeResult())` che ritorna un `Future` è un esempio di:
   - a) Monitor Object
   - b) Thread Pool
   - c) Active Object ✓
   - d) Half-Sync/Half-Async
4. Qual è la differenza tra Active Object e Command pattern?

<details>
<summary>Risposte attese</summary>

1. (1) Proxy: riceve le chiamate dal client, le trasforma in Method Request e le mette in coda. (2) Activation Queue: coda thread-safe di Method Request in attesa di esecuzione. (3) Servant: oggetto che implementa la vera logica dei metodi. (4) Scheduler: thread dedicato che estrae richieste dalla coda e le consegna al Servant. (5) Future/Promise: handle restituito al client per ricevere il risultato quando disponibile. (6) Method Request: oggetto che incapsula la chiamata (metodo + parametri).
2. `future.get()` blocca il thread chiamante fino al completamento. Se viene chiamato immediatamente dopo l'invocazione, il client si blocca esattamente come in una chiamata sincrona — nessun vantaggio. La potenza di Active Object si sfrutta facendo altre elaborazioni tra l'invocazione e il recupero del risultato, o componendo i Future in pipeline.
3. c)
4. Command pattern: incapsula una richiesta come oggetto per supportare undo/redo, logging, coda di operazioni. Si concentra sulla rappresentazione dell'operazione. Active Object: si concentra sul disaccoppiamento tra invocazione ed esecuzione per supportare la concorrenza asincrona. Le Method Request di Active Object sono simili a Command, ma il focus è il threading asincrono — Active Object usa Command internamente per rappresentare le richieste.

</details>
