# Proxy

← [Flyweight](07_flyweight.md) | [Pattern Comportamentali — Introduzione →](../pattern-comportamentali/01_introduzione.md)

---

## Introduzione e motivazioni

**Scopo:** Fornire un surrogato o segnaposto per un altro oggetto per controllarne l'accesso.

**Problema risolto:** A volte è necessario aggiungere comportamento *prima* o *dopo* l'accesso a un oggetto (es. lazy loading, controllo accessi, logging, cache) senza modificare l'oggetto stesso e senza che il client sappia dell'intermediario.

---

## Concetti chiave

| Tipo di Proxy | Scopo | Esempio |
|---------------|-------|---------|
| **Virtual Proxy** | Lazy loading: crea l'oggetto reale solo quando necessario | Lazy-loading immagini in editor |
| **Protection Proxy** | Controllo accessi: verifica permessi prima di delegare | Wrapper su servizi con autorizzazione |
| **Remote Proxy** | Accesso trasparente a oggetti remoti | RMI, gRPC stub |
| **Cache Proxy** | Memorizza i risultati per richieste future | Cache HTTP, query cache |
| **Logging Proxy** | Registra le chiamate all'oggetto reale | AOP logging |

---

## Come funziona

```mermaid
classDiagram
    class Subject {
        <<interface>>
        +request() String
    }
    class RealSubject {
        +request() String
    }
    class Proxy {
        -realSubject: RealSubject
        +request() String
    }
    class Client {
        -subject: Subject
        +doWork() void
    }

    Subject <|.. RealSubject
    Subject <|.. Proxy
    Proxy --> RealSubject : delega a (lazy o eager)
    Client --> Subject : usa
    note for Proxy "può creare RealSubject <br> lazily, controllare accesso,\ncachare risultati"
```

---

## Esempi di codice

### Virtual Proxy + Cache Proxy (Java)

```java
// Subject: interfaccia comune per Real e Proxy
public interface ImageLoader {
    BufferedImage load(String path);
    int getWidth(String path);
    int getHeight(String path);
}

// RealSubject: caricamento reale (costoso: I/O disco, rete)
public class DiskImageLoader implements ImageLoader {
    @Override
    public BufferedImage load(String path) {
        System.out.printf("[DISK] Caricamento immagine: %s (lento...)%n", path);
        // simulazione caricamento costoso
        try { Thread.sleep(200); } catch (InterruptedException ignored) {}
        return new BufferedImage(800, 600, BufferedImage.TYPE_INT_RGB); // stub
    }

    @Override
    public int getWidth(String path)  { return 800; }
    @Override
    public int getHeight(String path) { return 600; }
}

// Cache Proxy: memoizza i risultati (evita ricaricamenti)
public class CachingImageProxy implements ImageLoader {
    private final ImageLoader       realLoader;
    private final Map<String, BufferedImage> cache = new HashMap<>();

    public CachingImageProxy(ImageLoader realLoader) {
        this.realLoader = realLoader;
    }

    @Override
    public BufferedImage load(String path) {
        // Controlla la cache prima di delegare al loader reale
        return cache.computeIfAbsent(path, key -> {
            System.out.printf("[CACHE] Miss per %s — delego al loader reale%n", path);
            return realLoader.load(key);
        });
        // Seconda chiamata: cache hit, nessun I/O
    }

    @Override
    public int getWidth(String path)  { return realLoader.getWidth(path); }
    @Override
    public int getHeight(String path) { return realLoader.getHeight(path); }
}

// Protection Proxy: verifica i permessi prima di delegare
public class SecureImageProxy implements ImageLoader {
    private final ImageLoader   realLoader;
    private final SecurityContext secCtx;

    public SecureImageProxy(ImageLoader realLoader, SecurityContext secCtx) {
        this.realLoader = realLoader;
        this.secCtx     = secCtx;
    }

    @Override
    public BufferedImage load(String path) {
        // Controllo accessi prima di delegare
        if (!secCtx.hasPermission("image:read")) {
            throw new SecurityException("Accesso negato: permesso 'image:read' mancante");
        }
        System.out.printf("[SECURITY] Accesso autorizzato per %s%n", path);
        return realLoader.load(path);
    }

    @Override
    public int getWidth(String path) {
        if (!secCtx.hasPermission("image:read"))
            throw new SecurityException("Accesso negato");
        return realLoader.getWidth(path);
    }
    @Override
    public int getHeight(String path) { return realLoader.getHeight(path); }
}

// Composizione di proxy (simile ai Decorator):
// Client → SecureProxy → CachingProxy → DiskLoader
public class ImageGallery {
    public static void main(String[] args) {
        SecurityContext ctx = new SecurityContext("alice", Set.of("image:read"));

        ImageLoader loader = new SecureImageProxy(
            new CachingImageProxy(new DiskImageLoader()),
            ctx
        );

        loader.load("foto1.jpg");   // miss cache: accesso disco
        loader.load("foto1.jpg");   // cache hit: nessun disco
        loader.load("foto2.jpg");   // miss cache: accesso disco
    }
}
```

### Dynamic Proxy (Java) — Logging trasparente

```java
// Java permette la creazione di proxy dinamici a runtime tramite java.lang.reflect.Proxy
// Utile per logging, timing, transazioni senza modificare le classi originali

public class LoggingProxyFactory {
    // Crea un proxy che logga tutte le chiamate all'oggetto target
    @SuppressWarnings("unchecked")
    public static <T> T createLoggingProxy(T target, Class<T> interfaceType) {
        return (T) Proxy.newProxyInstance(
            interfaceType.getClassLoader(),
            new Class<?>[]{ interfaceType },
            (proxy, method, args) -> {
                System.out.printf("[LOG] Chiamata: %s.%s(%s)%n",
                    interfaceType.getSimpleName(),
                    method.getName(),
                    args == null ? "" : Arrays.toString(args));
                long start = System.currentTimeMillis();
                try {
                    Object result = method.invoke(target, args);
                    System.out.printf("[LOG] %s completato in %dms → %s%n",
                        method.getName(), System.currentTimeMillis() - start, result);
                    return result;
                } catch (InvocationTargetException e) {
                    System.out.printf("[LOG] %s ha lanciato: %s%n",
                        method.getName(), e.getCause().getMessage());
                    throw e.getCause();
                }
            }
        );
    }
}

// Uso: il client non sa che sta usando un proxy
UserService service = LoggingProxyFactory.createLoggingProxy(
    new UserServiceImpl(), UserService.class
);
service.findById(42L);  // output: [LOG] Chiamata: UserService.findById([42]) ...
```

---

## Caso d'uso reale

**Contesto:** Hibernate (ORM Java) — Lazy Loading Proxy.  
Quando si carica un'entità con una relazione `@OneToMany` (es. `Order` con `List<OrderItem>`), Hibernate non carica i `OrderItem` subito. Restituisce invece un **Proxy** di `List<OrderItem>`. Solo quando il codice accede alla lista (`.size()`, `.get()`, iterazione) il Proxy esegue la query SQL. Il codice applicativo usa `order.getItems()` senza sapere se sta accedendo a dati reali o a un proxy.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Proxy** | Trasparente al client; rispetta OCP; componibile | Un layer extra; può nascondere comportamento sorprendente |
| **Decorator** | Struttura identica; aggiunge funzionalità | Scopo diverso: Decorator aggiunge; Proxy controlla |
| **AOP** | Zero boilerplate per cross-cutting concerns | Richiede framework; magia a compile/runtime |
| **Accesso diretto** | Semplice | Accoppiamento; violazione SRP se si aggiunge caching/security nell'oggetto |

---

## Best practice

1. **Documentare il tipo di proxy:** Virtual, Protection, Cache, Remote — il comportamento sorprendente deve essere documentato.
2. **Preferire i Dynamic Proxy per cross-cutting concerns** (logging, timing, transazioni) invece di proxy manuali per ogni interfaccia.
3. **Usare framework AOP** (Spring AOP, PostSharp) per proxy sistematici in codebase grandi.
4. **Stare attenti al Proxy con stato mutabile:** due client che ottengono lo stesso proxy ma si aspettano stato diverso.
5. **Considerare l'N+1 query problem con Lazy Proxy** (Hibernate): non caricare lazy all'interno di loop.

---

## Anti-pattern e errori comuni

1. **Proxy che nasconde N+1 query:** il Lazy Proxy di Hibernate sembra innocuo ma esegue una query per ogni elemento in un loop.
2. **Proxy che lancia eccezioni diverse dall'oggetto reale:** il client si aspetta `ServiceException`; il proxy lancia `ProxyException`.
3. **Confondere Proxy e Decorator:** stessa struttura, intenzioni diverse. Se stai *aggiungendo funzionalità* è Decorator; se stai *controllando l'accesso* è Proxy.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 207–217
- Hibernate ORM — Lazy Loading (Proxy reale in produzione)
- `java.lang.reflect.Proxy` — Dynamic Proxy nel JDK
- Spring Framework — AOP Proxy (`@Transactional`, `@Cacheable`)

---

## Riepilogo

- Proxy è un surrogato che controlla l'accesso a un oggetto reale
- Tipi principali: Virtual (lazy loading), Protection (autorizzazione), Cache, Remote, Logging
- Strutturalmente identico al Decorator — si distingue per l'intenzione
- Dynamic Proxy in Java e AOP frameworks eliminano il boilerplate per proxy sistematici
- Hibernate Lazy Loading è il caso d'uso reale più diffuso

---

## Domande di verifica

1. Qual è la differenza tra Proxy e Decorator? Come si distinguono guardando il codice?
2. Descrivi un caso in cui un Virtual Proxy (lazy loading) può causare problemi di performance.
3. **(Scelta multipla)** Il Lazy Loading di Hibernate è un esempio di:
   - a) Decorator
   - b) Adapter
   - c) Virtual Proxy ✓
   - d) Façade
4. Usando `java.lang.reflect.Proxy`, scrivi lo schema di un proxy che misura il tempo di esecuzione di ogni metodo di un'interfaccia `OrderService`.

<details>
<summary>Risposte attese</summary>

1. Strutturalmente identici: entrambi implementano l'interfaccia del soggetto e mantengono un riferimento a un altro oggetto che implementa la stessa interfaccia. Si distinguono per intenzione: Proxy *controlla l'accesso* (crea il reale lazily, verifica permessi, caching per performance). Decorator *aggiunge funzionalità* e richiede sempre il componente avvolto passato nel costruttore.
2. N+1 Query Problem: se si ha un elenco di 100 `Order` con Lazy `@OneToMany items`, fare `for (Order o : orders) { o.getItems().size(); }` esegue 1 query per gli ordini + 100 query per i dettagli = 101 query. La soluzione è un `JOIN FETCH` o `@EntityGraph` per caricare eager quando necessario.
3. c)
4. `Proxy.newProxyInstance(OrderService.class.getClassLoader(), new Class[]{OrderService.class}, (proxy, method, args) -> { long t = System.nanoTime(); Object r = method.invoke(realService, args); System.out.printf("%s: %d µs%n", method.getName(), (System.nanoTime()-t)/1000); return r; })`.

</details>
