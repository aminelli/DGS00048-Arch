# Half-Sync/Half-Async

← [Active Object](03_active-object.md) | [Thread Pool →](05_thread-pool.md)

---

## Introduzione e motivazioni

**Scopo:** Separare l'elaborazione sincrona e asincrona in un sistema concorrente usando due layer distinti e una queue di comunicazione tra loro. Il layer asincrono gestisce eventi I/O non bloccanti; il layer sincrono elabora le richieste con codice semplice bloccante.

**Problema risolto:** I sistemi ad alto throughput (server web, gateway) devono gestire migliaia di connessioni I/O concorrenti senza creare un thread per connessione (eccessivo overhead). Ma la logica di business è più semplice da scrivere in modo sincrono. Half-Sync/Half-Async offre il meglio di entrambi: I/O efficiente asincrono + logica sincrona semplice.

---

## Concetti chiave

| Layer | Responsabilità |
|-------|----------------|
| **Async Layer** | Gestisce I/O non bloccante; riceve eventi; nessun blocking call |
| **Queue Layer** | Buffer thread-safe tra i due layer (Monitor Object internamente) |
| **Sync Layer** | Thread-pool di worker che elaborano le richieste in modo sincrono semplice |

---

## Come funziona

```mermaid
flowchart LR
    subgraph Clients
        C1[Client 1]
        C2[Client 2]
        C3[Client N]
    end

    subgraph "Async Layer (Event Loop)"
        EL[Event Loop\nNIO Selector]
    end

    subgraph "Queue Layer"
        Q[(Work Queue\nBlockingQueue)]
    end

    subgraph "Sync Layer (Thread Pool)"
        W1[Worker 1\nblocking sync]
        W2[Worker 2\nblocking sync]
        W3[Worker N\nblocking sync]
    end

    C1 -->|TCP connection| EL
    C2 -->|TCP connection| EL
    C3 -->|TCP connection| EL
    EL -->|enqueue request| Q
    Q -->|dequeue| W1
    Q -->|dequeue| W2
    Q -->|dequeue| W3
```

---

## Esempi di codice

### Server HTTP con NIO asincrono + worker sincroni (Java)

```java
import java.io.*;
import java.nio.*;
import java.nio.channels.*;
import java.util.concurrent.*;

// *** Request: trasferisce il lavoro dal layer asincrono al sincrono ***
record HttpRequest(String method, String path, String body, SocketChannel channel) {}

// *** Sync Layer: handler di business logic — codice semplice bloccante ***
class RequestHandler implements Runnable {
    private final HttpRequest request;

    RequestHandler(HttpRequest request) {
        this.request = request;
    }

    @Override
    public void run() {
        System.out.printf("[SyncLayer] Thread %s gestisce: %s %s%n",
            Thread.currentThread().getName(), request.method(), request.path());

        try {
            // Elaborazione sincrona bloccante — codice semplice e leggibile
            String responseBody = routeRequest(request);
            String httpResponse = buildHttpResponse(200, responseBody);

            // Scrittura della risposta (bloccante — nel worker thread, non nell'event loop)
            ByteBuffer buf = ByteBuffer.wrap(httpResponse.getBytes());
            request.channel().write(buf);

        } catch (IOException e) {
            System.err.printf("[SyncLayer] Errore risposta: %s%n", e.getMessage());
        }
    }

    private String routeRequest(HttpRequest req) {
        // Routing sincrono semplice — può chiamare DB, servizi esterni, ecc.
        return switch (req.path()) {
            case "/health" -> "{\"status\":\"ok\"}";
            case "/users"  -> "[{\"id\":1,\"name\":\"Alice\"},{\"id\":2,\"name\":\"Bob\"}]";
            default        -> "{\"error\":\"Not Found\"}";
        };
    }

    private String buildHttpResponse(int status, String body) {
        return "HTTP/1.1 " + status + " OK\r\n" +
               "Content-Type: application/json\r\n" +
               "Content-Length: " + body.length() + "\r\n\r\n" +
               body;
    }
}

// *** Half-Sync/Half-Async Server ***
public class HalfSyncHalfAsyncServer {
    private final int                    port;
    private final int                    workerThreads;
    private final BlockingQueue<HttpRequest> workQueue;   // Queue Layer
    private final ExecutorService        syncLayer;       // Sync Layer (thread pool)

    public HalfSyncHalfAsyncServer(int port, int workerThreads, int queueCapacity) {
        this.port         = port;
        this.workerThreads = workerThreads;
        this.workQueue    = new ArrayBlockingQueue<>(queueCapacity);  // Monitor Object
        this.syncLayer    = new ThreadPoolExecutor(
            workerThreads, workerThreads, 0L, TimeUnit.MILLISECONDS,
            workQueue,                         // la work queue È la Queue Layer
            new ThreadPoolExecutor.CallerRunsPolicy()  // backpressure
        );
    }

    // *** Async Layer: event loop NIO — non si blocca mai ***
    public void start() throws IOException {
        Selector selector = Selector.open();
        ServerSocketChannel server = ServerSocketChannel.open();
        server.bind(new java.net.InetSocketAddress(port));
        server.configureBlocking(false);  // NIO non bloccante
        server.register(selector, SelectionKey.OP_ACCEPT);

        System.out.printf("[AsyncLayer] Server in ascolto su porta %d con %d worker%n",
            port, workerThreads);

        while (true) {
            // select() non bloccante — aspetta eventi I/O
            selector.select(100);

            for (SelectionKey key : selector.selectedKeys()) {
                if (key.isAcceptable()) {
                    // Nuovo client: accetta la connessione (non bloccante)
                    SocketChannel client = server.accept();
                    if (client != null) {
                        client.configureBlocking(false);
                        client.register(selector, SelectionKey.OP_READ);
                        System.out.println("[AsyncLayer] Nuova connessione: " + client.getRemoteAddress());
                    }
                } else if (key.isReadable()) {
                    // Dati disponibili: leggi la richiesta HTTP (non bloccante)
                    SocketChannel channel = (SocketChannel) key.channel();
                    ByteBuffer buf = ByteBuffer.allocate(4096);
                    int bytesRead = channel.read(buf);

                    if (bytesRead > 0) {
                        String raw = new String(buf.array(), 0, bytesRead);
                        HttpRequest request = parseRequest(raw, channel);

                        // *** Passaggio al Sync Layer tramite Queue Layer ***
                        // Il submit è non bloccante: mette nella coda e torna
                        syncLayer.submit(new RequestHandler(request));
                        System.out.println("[AsyncLayer] Richiesta enqueued: " + request.path());
                    } else if (bytesRead == -1) {
                        key.cancel();
                        channel.close();
                    }
                }
            }
            selector.selectedKeys().clear();
        }
    }

    private HttpRequest parseRequest(String raw, SocketChannel channel) {
        String[] lines = raw.split("\r\n");
        String[] firstLine = lines.length > 0 ? lines[0].split(" ") : new String[]{"GET", "/"};
        String method = firstLine.length > 0 ? firstLine[0] : "GET";
        String path   = firstLine.length > 1 ? firstLine[1] : "/";
        return new HttpRequest(method, path, "", channel);
    }

    public static void main(String[] args) throws IOException {
        new HalfSyncHalfAsyncServer(8080, 10, 500).start();
    }
}
```

---

## Caso d'uso reale

**Contesto:** Nginx e Tomcat NIO Connector.  
Nginx usa un singolo event loop asincrono (async layer) per accettare migliaia di connessioni; i worker process bloccanti gestiscono la logica HTTP. Tomcat NIO Connector usa `java.nio.channels.Selector` nel Acceptor thread (async) e un thread pool di executor (sync) — esatto schema Half-Sync/Half-Async. Node.js usa lo stesso principio: event loop asincrono + thread pool del libuv per I/O bloccante.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Half-Sync/Half-Async** | Scalabilità I/O + semplicità logica | Complessità di architettura; latenza della coda |
| **Thread per connessione** | Semplicità totale | Non scala oltre migliaia di thread (memoria, context switch) |
| **Full Async (Reactive)** | Massima scalabilità | Codice difficile; callback hell; curva di apprendimento |
| **Coroutine/Virtual Threads** | Codice sincrono + scalabilità async | Richiede Java 21+ o framework specifico |

---

## Best practice

1. **Dimensionare il worker pool** in base alla latenza delle operazioni sync — più sono lente, più thread servono.
2. **Limitare la queue** — `ArrayBlockingQueue` con capacità finita applica backpressure al layer asincrono.
3. **Non fare blocking I/O nel layer asincrono** — annullerebbe il beneficio del pattern.
4. **Monitorare la profondità della coda** — un coda che cresce indica che il sync layer è il bottleneck.
5. **Usare `CallerRunsPolicy`** come policy di rifiuto per backpressure naturale.

---

## Anti-pattern e errori comuni

1. **Chiamate bloccanti nel layer asincrono:** letture DB, HTTP client bloccanti nell'event loop — degrada l'intera scalabilità.
2. **Queue illimitata:** il layer asincrono acumula richieste senza limite — OOM sotto picco.
3. **Worker pool troppo piccolo:** la coda cresce indefinitamente; la latenza aumenta linearmente.

---

## Riferimenti

- *Pattern-Oriented Software Architecture, Vol. 2* — Schmidt et al., pag. 441–470
- Nginx Architecture — event loop + worker processes
- Java NIO `Selector` — implementazione dell'async layer

---

## Riepilogo

- Half-Sync/Half-Async separa I/O asincrono (event loop) da logica sincrona (thread pool)
- La Queue Layer (BlockingQueue) disaccoppia i due layer
- Nginx, Tomcat NIO, Node.js usano questo schema architetturale
- Il layer asincrono non deve mai bloccarsi
- Dimensionare correttamente coda e worker pool è critico per la scalabilità

---

## Domande di verifica

1. Perché non si possono fare chiamate bloccanti nel layer asincrono?
2. Qual è il ruolo della Queue Layer tra i due livelli?
3. **(Scelta multipla)** Tomcat NIO Connector con Acceptor thread + Executor thread pool è un esempio di:
   - a) Monitor Object
   - b) Active Object
   - c) Half-Sync/Half-Async ✓
   - d) Thread Pool
4. Confronta Half-Sync/Half-Async con i Virtual Threads di Java 21. Quando è ancora preferibile il pattern classico?

<details>
<summary>Risposte attese</summary>

1. Il layer asincrono è un singolo thread (event loop) che gestisce migliaia di connessioni concorrenti tramite I/O non bloccante. Una sola chiamata bloccante (es. lettura DB sincrona, `Thread.sleep()`) blocca l'intero event loop — nessuna delle altre connessioni viene servita durante quel tempo. Questo degrada la scalabilità da O(N connessioni) a O(1 connessione alla volta) durante il blocco.
2. La Queue Layer (tipicamente `BlockingQueue`) ha tre ruoli: (1) **Disaccoppiamento**: separa la produzione di eventi (async) dal consumo (sync) — i due layer non si conoscono; (2) **Buffering**: assorbe picchi di traffico — il layer sync può elaborare a un ritmo diverso; (3) **Backpressure**: con una coda bounded, quando è piena il layer asincrono rallenta (o applica backpressure ai client), evitando OOM.
3. c)
4. Java 21 Virtual Threads (`Thread.ofVirtual()`) permettono di scrivere codice sincrono bloccante che internamente viene smontato in fibre cooperative su un pool di carrier thread. Si elimina la necessità dell'async layer esplicito — il JVM gestisce il blocking I/O in modo non bloccante per i carrier thread. Half-Sync/Half-Async è ancora preferibile quando: si usa Java < 21; si ha controllo preciso sulla priorità/scheduling delle richieste tramite la queue; si vuole separazione esplicita tra I/O handling e business logic per modularità; si usano framework che non supportano virtual threads.

</details>
