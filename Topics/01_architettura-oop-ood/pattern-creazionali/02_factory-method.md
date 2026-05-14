# Factory Method

← [Introduzione Creazionali](01_introduzione.md) | [Abstract Factory →](03_abstract-factory.md)

---

## Introduzione e motivazioni

**Scopo:** Definire un'interfaccia per creare un oggetto, ma lasciare alle sottoclassi la decisione su quale classe concreta istanziare. Factory Method delega l'istanziazione alle sottoclassi.

**Problema risolto:** Un framework deve creare oggetti ma non può conoscere in anticipo le classi concrete che dovrà creare (lo sa solo l'applicazione che usa il framework). Usare `new ConcreteProduct()` nel framework creerebbe un accoppiamento rigido.

**Detto anche:** Virtual Constructor.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Product** | Interfaccia dell'oggetto che il factory method crea |
| **ConcreteProduct** | Implementazione specifica di Product |
| **Creator** | Classe astratta che dichiara il factory method |
| **ConcreteCreator** | Sottoclasse che implementa il factory method, scegliendo la ConcreteProduct |

---

## Come funziona

```mermaid
classDiagram
    class Creator {
        <<abstract>>
        +createProduct() Product
        +doSomething() void
    }
    class ConcreteCreatorA {
        +createProduct() Product
    }
    class ConcreteCreatorB {
        +createProduct() Product
    }
    class Product {
        <<interface>>
        +operation() String
    }
    class ConcreteProductA {
        +operation() String
    }
    class ConcreteProductB {
        +operation() String
    }

    Creator <|-- ConcreteCreatorA
    Creator <|-- ConcreteCreatorB
    Product <|.. ConcreteProductA
    Product <|.. ConcreteProductB
    ConcreteCreatorA ..> ConcreteProductA : crea
    ConcreteCreatorB ..> ConcreteProductB : crea
    Creator --> Product : usa
```

---

## Esempi di codice

### Scenario: sistema di notifiche (Java)

```java
// Product: interfaccia comune per tutti i notificatori
public interface Notifier {
    void send(String recipient, String message);
}

// ConcreteProduct A
public class EmailNotifier implements Notifier {
    @Override
    public void send(String recipient, String message) {
        System.out.printf("EMAIL to %s: %s%n", recipient, message);
        // logica SMTP reale qui
    }
}

// ConcreteProduct B
public class SmsNotifier implements Notifier {
    @Override
    public void send(String recipient, String message) {
        System.out.printf("SMS to %s: %s%n", recipient, message);
        // logica SMS gateway reale qui
    }
}

// ConcreteProduct C (aggiunto in futuro senza modificare il Creator)
public class PushNotifier implements Notifier {
    @Override
    public void send(String recipient, String message) {
        System.out.printf("PUSH to %s: %s%n", recipient, message);
    }
}

// Creator: definisce il factory method come astratto
public abstract class NotificationService {
    // Factory method: le sottoclassi decidono quale Notifier creare
    protected abstract Notifier createNotifier();

    // Business logic che usa il Product senza conoscerne il tipo concreto
    public void notifyUser(String userId, String message) {
        Notifier notifier = createNotifier();  // delegato alle sottoclassi
        String contact = resolveContact(userId);
        notifier.send(contact, message);
        logNotification(userId, message);
    }

    private String resolveContact(String userId) {
        // lookup del contatto utente
        return "contact@example.com";
    }

    private void logNotification(String userId, String message) {
        System.out.printf("Notification sent to user %s%n", userId);
    }
}

// ConcreteCreator A
public class EmailNotificationService extends NotificationService {
    @Override
    protected Notifier createNotifier() {
        return new EmailNotifier();  // la sottoclasse conosce il tipo concreto
    }
}

// ConcreteCreator B
public class SmsNotificationService extends NotificationService {
    @Override
    protected Notifier createNotifier() {
        return new SmsNotifier();
    }
}

// Client: usa il Creator astratto, non conosce il tipo concreto
public class OrderProcessor {
    private final NotificationService notificationService;

    public OrderProcessor(NotificationService notificationService) {
        this.notificationService = notificationService;  // DIP + Factory Method
    }

    public void processOrder(Order order) {
        // ... logica ordine ...
        notificationService.notifyUser(order.getCustomerId(), "Order confirmed!");
    }
}

// Configurazione (es. da properties file o DI container)
// NotificationService service = new EmailNotificationService();
// NotificationService service = new SmsNotificationService();
```

### Variante: Static Factory Method (C#)

```csharp
// In C#, lo Static Factory Method è una variante comune
// Non è il Factory Method GoF (che richiede ereditarietà), ma è molto usato nella pratica

public abstract class DbConnection
{
    // Static factory: crea la connessione giusta in base al tipo
    public static DbConnection Create(string connectionType, string connectionString)
    {
        return connectionType switch
        {
            "sqlserver" => new SqlServerConnection(connectionString),
            "postgres"  => new PostgresConnection(connectionString),
            "sqlite"    => new SQLiteConnection(connectionString),
            _           => throw new ArgumentException($"Unknown DB type: {connectionType}")
        };
    }

    public abstract void Open();
    public abstract IDbCommand CreateCommand();
    public abstract void Close();
}

// Uso
var conn = DbConnection.Create("postgres", "Host=localhost;Database=mydb");
conn.Open();
```

---

## Caso d'uso reale

**Contesto:** framework di logging (es. SLF4J in Java).  
**Problema:** SLF4J non può sapere a compile-time se l'applicazione userà Logback, Log4j2 o java.util.logging.  
**Soluzione:** `LoggerFactory.getLogger(Class)` è un Factory Method statico. Il binding concreto viene risolto a runtime dall'implementazione trovata sul classpath. L'applicazione usa solo `Logger` (Product); il factory si occupa di creare il logger concreto corretto. Questo permette di cambiare la libreria di logging modificando solo una dipendenza Maven/Gradle, senza toccare il codice applicativo.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Factory Method (GoF)** | Estendibile per sottoclassificazione; rispetta OCP | Richiede una gerarchia di Creator; un Creator per ogni tipo di prodotto |
| **Abstract Factory** | Crea famiglie di prodotti correlati | Più complesso; aggiungere un nuovo prodotto richiede modificare l'interfaccia factory |
| **Simple Factory (non GoF)** | Semplice; un solo punto di creazione | `switch` che viola OCP; non estendibile senza modifiche |
| **DI Container** | Automatico; configurable | Magia nascosta; non adatto per logica di creazione complessa |

---

## Best practice

1. **Usare Factory Method quando il Creator non conosce il tipo esatto del Product:** classico caso dei framework.
2. **Combinare con DIP:** il Creator dipende dall'interfaccia Product, non dalla classe concreta.
3. **Non forzare gerarchie profonde:** se il ConcreteCreator non ha altra logica oltre al factory method, considera Abstract Factory o DI.
4. **Documentare i tipi di prodotto supportati:** specialmente nelle static factory method, documentare i valori validi del discriminatore.
5. **Usare factory method per nascondere la complessità di inizializzazione:** se creare un oggetto richiede 10 passi, nasconderli nel factory method.

---

## Anti-pattern e errori comuni

1. **Confondere Simple Factory con Factory Method GoF:** Simple Factory è un oggetto con un metodo statico che crea tipi diversi tramite `switch`. Factory Method GoF usa il polimorfismo.
2. **Creator con troppi factory method:** se `Creator` ha `createProductA()`, `createProductB()`, `createProductC()`, probabilmente serve Abstract Factory.
3. **Logica di business nel factory method:** il factory method deve solo creare l'oggetto, non elaborarlo.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 107–116
- *Refactoring to Patterns* — Joshua Kerievsky, cap. "Replace Constructors with Creation Methods"
- *Effective Java* — Joshua Bloch, Item 1: "Consider static factory methods instead of constructors"

---

## Riepilogo

- Factory Method: la superclasse definisce il "quando" creare, le sottoclassi decidono il "cosa"
- Partecipanti: Product (interfaccia), ConcreteProduct, Creator (astratto), ConcreteCreator
- Rispetta OCP: aggiungere un nuovo prodotto = aggiungere un nuovo ConcreteCreator
- Usato nei framework per disaccoppiare l'astrazione dai dettagli concreti
- La variante Static Factory Method è comune nella pratica ma diversa dal GoF

---

## Domande di verifica

1. Qual è la differenza tra Factory Method GoF e Simple Factory?
2. In quale scenario Factory Method è preferibile ad Abstract Factory?
3. **(Scelta multipla)** `Calendar.getInstance()` in Java è un esempio di:
   - a) Abstract Factory
   - b) Builder
   - c) Static Factory Method ✓
   - d) Prototype
4. Scrivi uno schema Factory Method per un sistema che supporta report in PDF e in Excel, dove il tipo di report viene scelto dall'applicazione.

<details>
<summary>Risposte attese</summary>

1. Simple Factory: un oggetto (o metodo statico) con `switch/if` che crea il tipo richiesto — non è nel catalogo GoF, viola OCP. Factory Method GoF: usa il polimorfismo (ereditarietà/override); il tipo di prodotto è determinato dalla sottoclasse del Creator, non da un `switch`.
2. Factory Method è preferibile quando c'è solo un tipo di prodotto variabile e si vuole estendere per sottoclassificazione. Abstract Factory è preferibile quando si creano *famiglie* di prodotti correlati che devono essere usati insieme.
3. c)
4. `interface ReportGenerator { void generate(ReportData data); }` — `PdfReportGenerator implements ReportGenerator`, `ExcelReportGenerator implements ReportGenerator` — `abstract class ReportService { protected abstract ReportGenerator createGenerator(); public void createReport(ReportData d) { createGenerator().generate(d); } }` — `PdfReportService extends ReportService { createGenerator() { return new PdfReportGenerator(); } }`.

</details>
