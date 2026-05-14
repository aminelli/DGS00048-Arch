# Singleton

← [Prototype](05_prototype.md) | [Pattern Strutturali — Introduzione →](../pattern-strutturali/01_introduzione.md)

---

## Introduzione e motivazioni

**Scopo:** Garantire che una classe abbia una sola istanza e fornire un punto di accesso globale a essa.

**Problema risolto:** Alcune risorse devono esistere in una sola copia nel sistema: connection pool, logger, registro di configurazione. Il Singleton previene la creazione accidentale di istanze multiple.

**Nota:** Il Singleton è il pattern più discusso (e criticato) dei 23 GoF. Sezione "Anti-pattern" dedicata.

---

## Concetti chiave

| Termine | Definizione |
|---------|-------------|
| **Istanza singola** | Una sola istanza per JVM (o per AppDomain in .NET) |
| **Costruttore privato** | Impedisce la creazione diretta con `new` dall'esterno |
| **Accesso globale** | Punto di accesso statico `getInstance()` / proprietà `Instance` |
| **Lazy initialization** | L'istanza viene creata al primo accesso, non al caricamento della classe |
| **Eager initialization** | L'istanza viene creata al caricamento della classe — thread-safe per costruzione |

---

## Come funziona

```mermaid
classDiagram
    class Singleton {
        -instance: Singleton$
        -Singleton()
        +getInstance()$ Singleton
        +businessOperation() void
    }

    class Client1 {
        +doWork() void
    }
    class Client2 {
        +doWork() void
    }

    Client1 --> Singleton : getInstance()
    Client2 --> Singleton : getInstance()
    note for Singleton "costruttore privato <br> istanza unica condivisa"
```

---

## Esempi di codice

### Implementazione thread-safe in Java

```java
// Variante 1: Eager initialization (più semplice, thread-safe)
// Svantaggio: l'istanza viene creata anche se non usata
public final class AppConfig {
    // Creata al caricamento della classe — thread-safe per definizione JLS
    private static final AppConfig INSTANCE = new AppConfig();

    private final Map<String, String> config;

    private AppConfig() {
        // Costruttore privato: nessuno può fare new AppConfig()
        this.config = loadFromFile("application.properties");
    }

    public static AppConfig getInstance() {
        return INSTANCE;
    }

    public String get(String key) {
        return config.getOrDefault(key, "");
    }

    private Map<String, String> loadFromFile(String filename) {
        // simulazione lettura properties
        Map<String, String> props = new HashMap<>();
        props.put("db.url", "jdbc:postgresql://localhost/mydb");
        props.put("server.port", "8080");
        return props;
    }
}

// Variante 2: Initialization-on-demand holder (lazy + thread-safe — PREFERITA in Java)
public final class ConnectionPool {
    private final List<Connection> pool;
    private final int maxSize;

    private ConnectionPool() {
        this.maxSize = 10;
        this.pool = new ArrayList<>(maxSize);
        // inizializzazione costosa (apertura connessioni)
        for (int i = 0; i < maxSize; i++) {
            pool.add(createConnection());
        }
        System.out.println("ConnectionPool inizializzato con " + maxSize + " connessioni");
    }

    // Classe holder: viene caricata (e l'istanza creata) solo quando acceduta
    private static class Holder {
        static final ConnectionPool INSTANCE = new ConnectionPool();
    }

    public static ConnectionPool getInstance() {
        return Holder.INSTANCE;  // lazy + thread-safe senza synchronized
    }

    public Connection acquire() {
        if (pool.isEmpty()) throw new RuntimeException("Pool esaurito");
        return pool.remove(pool.size() - 1);
    }

    public void release(Connection conn) {
        pool.add(conn);
    }

    private Connection createConnection() {
        return new ConnectionStub(); // placeholder
    }
}

// Variante 3: Enum Singleton (Bloch — la più robusta in Java)
// Pro: thread-safe, serialization-safe, reflection-safe
// Contro: non supporta lazy init, non estendibile
public enum DatabaseSingleton {
    INSTANCE;

    private final DataSource dataSource;

    // Il costruttore dell'enum è sempre privato
    DatabaseSingleton() {
        this.dataSource = initDataSource();
    }

    private DataSource initDataSource() {
        // configurazione del datasource
        return new EmbeddedDatabaseBuilder()
            .setType(EmbeddedDatabaseType.H2)
            .build();
    }

    public DataSource getDataSource() { return dataSource; }
}
// Uso: DatabaseSingleton.INSTANCE.getDataSource()
```

### Double-checked locking (C#) — per completezza

```csharp
// C# supporta il Lazy<T> built-in — molto più semplice e corretto
public sealed class Logger
{
    // Lazy<T>: lazy init thread-safe garantita dal runtime
    private static readonly Lazy<Logger> _instance =
        new Lazy<Logger>(() => new Logger(), LazyThreadSafetyMode.ExecutionAndPublication);

    private readonly string _logFile;

    private Logger()
    {
        _logFile = "app.log";
        Console.WriteLine("Logger inizializzato");
    }

    // Punto di accesso globale
    public static Logger Instance => _instance.Value;

    public void Log(string level, string message)
    {
        var entry = $"[{DateTime.UtcNow:O}] [{level}] {message}";
        Console.WriteLine(entry);
        // File.AppendAllText(_logFile, entry + Environment.NewLine);
    }
}

// Uso
Logger.Instance.Log("INFO", "Applicazione avviata");
Logger.Instance.Log("ERROR", "Errore connessione DB");
// Logger.Instance è sempre lo stesso oggetto
```

---

## Caso d'uso reale

**Contesto:** applicazioni Spring Boot.  
**Interessante:** Spring gestisce il Singleton pattern a livello di container. I bean con `@Scope("singleton")` (il default) sono istanze uniche per ApplicationContext — non per JVM. Questo risolve il problema principale del Singleton GoF: con il DI container, l'unicità è garantita *senza* costruttori privati e metodi statici, rendendo i bean testabili (sostituibili con mock nel test context).

---

## Confronto: implementazioni Singleton

| Variante | Lazy | Thread-safe | Serialization-safe | Testabile |
|----------|------|-------------|-------------------|-----------|
| Eager field statico | No | ✓ | ✗ | ✗ |
| Holder idiom | ✓ | ✓ | ✗ | ✗ |
| Enum (Bloch) | No | ✓ | ✓ | ✗ |
| `Lazy<T>` (.NET) | ✓ | ✓ | Dipende | ✗ |
| **DI container (Spring, .NET DI)** | Configurable | ✓ | N/A | ✓ ✓ |

---

## Best practice

1. **Preferire DI container al Singleton GoF:** Spring, .NET DI, Guice gestiscono il ciclo di vita e la singola istanza senza costruttori privati, mantenendo la testabilità.
2. **Se devi usare Singleton GoF, usare Enum in Java o `Lazy<T>` in C#:** sono le implementazioni più corrette.
3. **Non usare Singleton per stato mutabile condiviso:** porta a race condition; preferire immutabilità o strutture concorrenti esplicite.
4. **Non usare Singleton come Service Locator:** `MySingleton.getInstance()` nei metodi nasconde le dipendenze.
5. **Documentare chiaramente il lifetime:** se "singleton" significa "una per JVM", "una per thread" o "una per request" — questi sono concetti diversi.

---

## Anti-pattern e errori comuni

1. **Singleton come variabile globale OO:** nasconde dipendenze, rende il codice difficile da testare (non si può iniettare un mock), crea accoppiamento globale implicito.
2. **Double-checked locking scritto a mano (Java < 5):** prima di Java 5 il modello di memoria non garantiva la corretta visibilità. Da Java 5+ il campo deve essere `volatile`. Meglio usare l'Holder idiom.
3. **Singleton con stato mutabile non sincronizzato:** più thread accedono allo stesso oggetto → race condition.
4. **Abusare del Singleton:** non ogni classe deve esistere in una sola istanza. Usarlo solo dove l'unicità è un requisito del dominio, non una scorciatoia di design.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 127–136
- *Effective Java* (3ª ed.) — Joshua Bloch, Item 3: "Enforce the singleton property with a private constructor or an enum type"
- *Clean Code* — Robert C. Martin: critiche al Singleton come anti-pattern

---

## Riepilogo

- Singleton garantisce una sola istanza per VM con punto di accesso globale
- Le implementazioni naive non sono thread-safe; esistono varianti corrette (Holder, Enum, Lazy)
- Il problema principale del Singleton è la scarsa testabilità e l'accoppiamento implicito
- La soluzione moderna preferita è il DI container con scoping singleton
- Usarlo con parsimonia e documentare sempre il motivo dell'unicità

---

## Domande di verifica

1. Perché il Singleton standard è difficile da testare con unit test?
2. Spiega il Holder idiom in Java: perché garantisce lazy initialization e thread-safety?
3. **(Scelta multipla)** Quale implementazione Singleton è immune a reflection e serialization attacks in Java?
   - a) Eager field statico
   - b) Holder idiom
   - c) Enum Singleton ✓
   - d) Double-checked locking
4. Un team vuole un logger unico nell'applicazione. Proponi due soluzioni: una con Singleton GoF e una con DI container, evidenziando pro e contro di ciascuna.

<details>
<summary>Risposte attese</summary>

1. Il Singleton usa un costruttore privato e un metodo statico. Nei test non si può sostituire l'istanza con un mock (a meno di framework come PowerMock che modificano il bytecode). Ogni test che accede al Singleton condivide lo stesso stato — i test diventano interdipendenti e fragili.
2. L'Holder idiom sfrutta la garanzia JLS: una classe statica annidata viene inizializzata solo quando si accede a uno dei suoi membri. `Holder.INSTANCE` viene acceduto solo nella prima chiamata a `getInstance()` → lazy. Il class loader JVM garantisce che la `static final` sia inizializzata una sola volta e visibile a tutti i thread → thread-safe senza `synchronized`.
3. c) — L'Enum in Java non può essere istanziato con `Constructor.newInstance()` (lancia eccezione) e il meccanismo di serializzazione dell'Enum garantisce che venga deserializzato come l'istanza esistente.
4. **GoF Singleton**: costruttore privato + `INSTANCE` statico. Pro: semplice, nessuna dipendenza da framework. Contro: non testabile, stato globale, accoppiamento. **DI Container (es. Spring `@Bean` con scope singleton o default)**: si dichiara `@Component` o `@Bean` il logger; il container garantisce un'istanza per ApplicationContext e la inietta dove serve. Pro: testabile (sostituibile con mock nel test), esplicito nelle dipendenze. Contro: richiede un container.

</details>
