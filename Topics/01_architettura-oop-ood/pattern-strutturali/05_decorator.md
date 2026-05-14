# Decorator

← [Composite](04_composite.md) | [Façade →](06_facade.md)

---

## Introduzione e motivazioni

**Scopo:** Aggiungere responsabilità a un oggetto dinamicamente. I Decorator forniscono un'alternativa flessibile alla sottoclasse per estendere la funzionalità.

**Problema risolto:** Aggiungere funzionalità tramite ereditarietà è statico (determina a compile-time) e porta all'esplosione di sottoclassi se le funzionalità sono componibili. Decorator permette di combinare funzionalità a runtime impilando wrapper.

**Detto anche:** Wrapper (insieme ad Adapter — ma con scopo diverso).

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Component** | Interfaccia comune per componenti concreti e decoratori |
| **ConcreteComponent** | Oggetto di base a cui si aggiunge comportamento |
| **Decorator** | Classe astratta che implementa Component e mantiene riferimento a Component |
| **ConcreteDecorator** | Aggiunge comportamento prima e/o dopo la delega al Component |

---

## Come funziona

```mermaid
sequenceDiagram
    participant Client
    participant LoggingDecorator
    participant CachingDecorator
    participant ConcreteService

    Client->>LoggingDecorator: execute(request)
    LoggingDecorator->>LoggingDecorator: log("before")
    LoggingDecorator->>CachingDecorator: execute(request)
    CachingDecorator->>CachingDecorator: checkCache(request)
    CachingDecorator->>ConcreteService: execute(request)
    ConcreteService-->>CachingDecorator: result
    CachingDecorator->>CachingDecorator: storeInCache(result)
    CachingDecorator-->>LoggingDecorator: result
    LoggingDecorator->>LoggingDecorator: log("after", result)
    LoggingDecorator-->>Client: result
```

---

## Esempi di codice

### Scenario: pipeline di elaborazione dati con decorator (Java)

```java
// Component: interfaccia del servizio di recupero dati
public interface DataSource {
    String read();
    void write(String data);
}

// ConcreteComponent: sorgente dati base (file)
public class FileDataSource implements DataSource {
    private final String filename;
    private String data = "";

    public FileDataSource(String filename) { this.filename = filename; }

    @Override
    public void write(String data) {
        this.data = data;
        System.out.printf("[FILE] Scrittura su %s: %s%n", filename, data);
        // FileWriter / Files.write reali qui
    }

    @Override
    public String read() {
        System.out.printf("[FILE] Lettura da %s%n", filename);
        return data;
        // Files.readString(Path.of(filename)) reale qui
    }
}

// Decorator base: wrappa un Component, delega per default
public abstract class DataSourceDecorator implements DataSource {
    protected final DataSource wrapped;  // riferimento al componente avvolto

    public DataSourceDecorator(DataSource wrapped) {
        this.wrapped = wrapped;
    }

    // Di default: delega all'avvolto
    @Override public String read()              { return wrapped.read(); }
    @Override public void   write(String data)  { wrapped.write(data); }
}

// ConcreteDecorator 1: aggiunge compressione (simile a GZIP)
public class CompressionDecorator extends DataSourceDecorator {
    public CompressionDecorator(DataSource wrapped) { super(wrapped); }

    @Override
    public void write(String data) {
        String compressed = compress(data);
        System.out.printf("[COMPRESS] %d → %d chars%n", data.length(), compressed.length());
        wrapped.write(compressed);  // delega dopo aver compresso
    }

    @Override
    public String read() {
        String data = wrapped.read();  // delega prima
        return decompress(data);       // poi decomprime
    }

    private String compress(String data)   { return "COMPRESSED[" + data + "]"; }
    private String decompress(String data) {
        return data.replace("COMPRESSED[", "").replace("]", "");
    }
}

// ConcreteDecorator 2: aggiunge cifratura
public class EncryptionDecorator extends DataSourceDecorator {
    public EncryptionDecorator(DataSource wrapped) { super(wrapped); }

    @Override
    public void write(String data) {
        String encrypted = encrypt(data);
        System.out.printf("[ENCRYPT] Dati cifrati%n");
        wrapped.write(encrypted);  // delega dopo aver cifrato
    }

    @Override
    public String read() {
        String data = wrapped.read();
        return decrypt(data);
    }

    private String encrypt(String data)  { return "ENC{" + data + "}"; }
    private String decrypt(String data)  { return data.replace("ENC{","").replace("}",""); }
}

// ConcreteDecorator 3: aggiunge logging
public class LoggingDecorator extends DataSourceDecorator {
    public LoggingDecorator(DataSource wrapped) { super(wrapped); }

    @Override
    public void write(String data) {
        System.out.printf("[LOG] write chiamata con %d chars%n", data.length());
        long start = System.currentTimeMillis();
        wrapped.write(data);
        System.out.printf("[LOG] write completata in %dms%n", System.currentTimeMillis() - start);
    }

    @Override
    public String read() {
        System.out.printf("[LOG] read chiamata%n");
        String result = wrapped.read();
        System.out.printf("[LOG] read restituisce %d chars%n", result.length());
        return result;
    }
}

// Client: costruisce la pipeline impilando i decorator
public class Application {
    public static void main(String[] args) {
        // Pipeline: FileDataSource → Encryption → Compression → Logging
        // L'ordine conta: prima si logga, poi si comprime, poi si cifra, poi si scrive
        DataSource source = new LoggingDecorator(
            new CompressionDecorator(
                new EncryptionDecorator(
                    new FileDataSource("data.txt")
                )
            )
        );

        source.write("Dati sensibili dell'utente");
        System.out.println("Letto: " + source.read());

        // Configurazione alternativa senza cifratura — zero modifiche alle classi
        DataSource simpleSource = new LoggingDecorator(
            new FileDataSource("log.txt")
        );
        simpleSource.write("Log di sistema");
    }
}
```

### Decorator in C# (HttpClient middleware)

```csharp
// Component
public interface IHttpClient
{
    Task<HttpResponseMessage> SendAsync(HttpRequestMessage request);
}

// ConcreteComponent
public class SimpleHttpClient : IHttpClient
{
    private readonly HttpClient _client = new();
    public Task<HttpResponseMessage> SendAsync(HttpRequestMessage request)
        => _client.SendAsync(request);
}

// Decorator: aggiunge retry automatico
public class RetryHttpClient : IHttpClient
{
    private readonly IHttpClient _inner;
    private readonly int _maxRetries;

    public RetryHttpClient(IHttpClient inner, int maxRetries = 3)
    {
        _inner = inner;
        _maxRetries = maxRetries;
    }

    public async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request)
    {
        for (int attempt = 1; attempt <= _maxRetries; attempt++)
        {
            try
            {
                var response = await _inner.SendAsync(request);
                if (response.IsSuccessStatusCode) return response;
            }
            catch (HttpRequestException) when (attempt < _maxRetries)
            {
                await Task.Delay(TimeSpan.FromSeconds(Math.Pow(2, attempt))); // backoff
            }
        }
        return await _inner.SendAsync(request); // ultimo tentativo
    }
}
```

---

## Caso d'uso reale

**Contesto:** `java.io` — la libreria I/O di Java è il testo canonico dei Decorator.  
`InputStream` è il Component. `FileInputStream` è il ConcreteComponent. `FilterInputStream` è il Decorator base. `BufferedInputStream`, `DataInputStream`, `GZIPInputStream` sono ConcreteDecorator.

```java
InputStream is = new DataInputStream(
    new BufferedInputStream(
        new GZIPInputStream(
            new FileInputStream("archive.gz")
        )
    )
);
```

Ogni livello aggiunge una funzionalità; si possono combinare liberamente senza moltiplicare le classi.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Decorator** | Composizione a runtime; OCP; combinazioni libere | Molte piccole classi; debug di stack di decorator difficile |
| **Ereditarietà** | Semplice per casi fissi | Esplosione di classi; statico (compile-time) |
| **Aspect-Oriented Programming** | Meno boilerplate; cross-cutting concerns separati | Richiede framework AOP; "magia" a compile o runtime |
| **Mixin / Extension Methods** | Meno verboso | Non disponibile in tutti i linguaggi; non supporta stato |

---

## Best practice

1. **Mantenere i Decorator leggeri:** ogni Decorator deve aggiungere *una* responsabilità.
2. **L'ordine di impilamento conta:** Logging(Caching(Real)) vs Caching(Logging(Real)) hanno comportamenti diversi.
3. **Documentare le dipendenze tra Decorator:** alcuni Decorator devono essere usati in un ordine specifico (es. decompressione prima di decifratura).
4. **Usare interface, non classi astratte, come Component:** più flessibile per i ConcreteComponent.
5. **Considerare AOP frameworks** (Spring AOP, PostSharp) per cross-cutting concerns sistemici (logging, security, transazioni) invece di Decorator manuali.

---

## Anti-pattern e errori comuni

1. **Stack di Decorator troppo profondo:** più di 4-5 livelli diventa incomprensibile; valutare pipeline pattern o refactoring.
2. **Decorator che dipendono l'uno dall'altro in modo implicito:** rende l'ordine obbligatorio senza documentazione.
3. **Confondere Decorator con Proxy:** Decorator aggiunge funzionalità; Proxy controlla l'accesso. Strutturalmente identici ma intenti diversi.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 175–184
- *Head First Design Patterns* — cap. 3 (il capitolo canonico sul Decorator con esempi coffee)
- `java.io.FilterInputStream` — l'intera gerarchia I/O Java

---

## Riepilogo

- Decorator aggiunge responsabilità a un oggetto dinamicamente impilando wrapper
- Strutturalmente: Decorator implementa Component e tiene un riferimento a Component
- Alternativa all'ereditarietà per la composizione di funzionalità
- L'ordine di impilamento determina il comportamento — documentare sempre
- `java.io` è il caso d'uso reale più famoso

---

## Domande di verifica

1. Come Decorator differisce dall'ereditarietà per aggiungere funzionalità?
2. Perché l'ordine di impilamento dei Decorator è importante? Porta un esempio.
3. **(Scelta multipla)** `new BufferedInputStream(new FileInputStream("f"))` è un esempio di:
   - a) Adapter
   - b) Proxy
   - c) Decorator ✓
   - d) Composite
4. Come distingueresti un Decorator da un Proxy guardando il codice?

<details>
<summary>Risposte attese</summary>

1. Ereditarietà: statica, definita a compile-time; M funzionalità opzionali → 2^M sottoclassi possibili. Decorator: dinamico, definito a runtime impilando istanze; M funzionalità = M classi Decorator combinabili liberamente.
2. Esempio: `LoggingDecorator(CachingDecorator(Real))` → logga tutte le chiamate (incluse quelle servite dalla cache). `CachingDecorator(LoggingDecorator(Real))` → logga solo le chiamate che attraversano fino all'oggetto reale; le cache hit non vengono loggata. Lo stesso comportamento dipende dall'ordine.
3. c)
4. Decorator: la sua costruzione richiede sempre un Component (dipendenza obbligatoria); il suo scopo è aggiungere funzionalità. Proxy: può creare l'oggetto reale internamente (lazy proxy, virtual proxy); il suo scopo è controllare l'accesso (sicurezza, lazy loading, remote, caching in certi contesti). Strutturalmente identici; si distinguono per intenzione e per chi crea l'oggetto wrappato.

</details>
