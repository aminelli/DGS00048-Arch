# Abstract Factory

← [Factory Method](02_factory-method.md) | [Builder →](04_builder.md)

---

## Introduzione e motivazioni

**Scopo:** Fornire un'interfaccia per creare *famiglie* di oggetti correlati o dipendenti senza specificare le loro classi concrete.

**Problema risolto:** Un sistema deve essere indipendente da come i suoi prodotti vengono creati, e deve usare prodotti di una sola "famiglia" alla volta (es. stessa piattaforma UI, stesso vendor di DB, stesso cloud provider). Creare oggetti di famiglie miste porterebbe a incoerenze.

**Detto anche:** Kit.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **AbstractFactory** | Interfaccia con un metodo factory per ogni tipo di prodotto |
| **ConcreteFactory** | Implementazione che crea prodotti di una specifica famiglia |
| **AbstractProduct** | Interfaccia per un tipo di prodotto |
| **ConcreteProduct** | Implementazione specifica del prodotto per una famiglia |
| **Client** | Usa solo interfacce AbstractFactory e AbstractProduct |

---

## Come funziona

```mermaid
classDiagram
    class UIFactory {
        <<interface>>
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class WindowsFactory {
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class MacOSFactory {
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class Button {
        <<interface>>
        +render() void
        +onClick() void
    }
    class Checkbox {
        <<interface>>
        +render() void
        +onCheck() void
    }
    class WindowsButton { +render() void }
    class MacOSButton { +render() void }
    class WindowsCheckbox { +render() void }
    class MacOSCheckbox { +render() void }
    class Application {
        -factory: UIFactory
        +Application(UIFactory)
        +buildUI() void
    }

    UIFactory <|.. WindowsFactory
    UIFactory <|.. MacOSFactory
    Button <|.. WindowsButton
    Button <|.. MacOSButton
    Checkbox <|.. WindowsCheckbox
    Checkbox <|.. MacOSCheckbox
    WindowsFactory ..> WindowsButton : crea
    WindowsFactory ..> WindowsCheckbox : crea
    MacOSFactory ..> MacOSButton : crea
    MacOSFactory ..> MacOSCheckbox : crea
    Application --> UIFactory : usa
    Application --> Button : usa
    Application --> Checkbox : usa
```

---

## Esempi di codice

### Scenario: accesso a DB multi-provider (Java)

```java
// AbstractProduct A: connessione al DB
public interface DbConnection {
    void open();
    void close();
}

// AbstractProduct B: query parametrica
public interface DbCommand {
    void prepare(String sql);
    void setParameter(int index, Object value);
    void execute();
}

// AbstractFactory
public interface DatabaseFactory {
    DbConnection createConnection(String connectionString);
    DbCommand createCommand(DbConnection connection);
}

// ConcreteProduct A1: connessione PostgreSQL
public class PostgresConnection implements DbConnection {
    private final String url;
    public PostgresConnection(String url) { this.url = url; }

    @Override
    public void open() {
        System.out.println("Apertura connessione PostgreSQL: " + url);
        // Class.forName("org.postgresql.Driver"); new java.sql.Connection...
    }

    @Override
    public void close() { System.out.println("Chiusura connessione PostgreSQL"); }
}

// ConcreteProduct B1: command PostgreSQL
public class PostgresCommand implements DbCommand {
    private String sql;
    @Override public void prepare(String sql) { this.sql = sql; }
    @Override public void setParameter(int i, Object v) { /* bind param */ }
    @Override public void execute() { System.out.println("Esecuzione PG: " + sql); }
}

// ConcreteFactory 1: PostgreSQL
public class PostgresDatabaseFactory implements DatabaseFactory {
    @Override
    public DbConnection createConnection(String connectionString) {
        return new PostgresConnection(connectionString);  // crea prodotto A della famiglia PG
    }
    @Override
    public DbCommand createCommand(DbConnection connection) {
        return new PostgresCommand();  // crea prodotto B della famiglia PG
    }
}

// ConcreteProduct A2 + B2: SQLite (implementazione analoga, omessa per brevità)

// ConcreteFactory 2: SQLite
public class SqliteDatabaseFactory implements DatabaseFactory {
    @Override
    public DbConnection createConnection(String connectionString) {
        return new SqliteConnection(connectionString);
    }
    @Override
    public DbCommand createCommand(DbConnection connection) {
        return new SqliteCommand();
    }
}

// Client: usa solo interfacce, non conosce il vendor
public class UserRepository {
    private final DatabaseFactory factory;
    private final String connectionString;

    // Abstract Factory iniettata tramite DIP
    public UserRepository(DatabaseFactory factory, String connectionString) {
        this.factory = factory;
        this.connectionString = connectionString;
    }

    public User findById(long id) {
        DbConnection conn = factory.createConnection(connectionString);
        conn.open();

        DbCommand cmd = factory.createCommand(conn);
        cmd.prepare("SELECT * FROM users WHERE id = ?");
        cmd.setParameter(1, id);
        cmd.execute();

        conn.close();
        return new User(id, "Mario Rossi"); // risultato simulato
    }
}

// Configurazione (es. da properties file)
// DatabaseFactory factory = isProduction
//     ? new PostgresDatabaseFactory()
//     : new SqliteDatabaseFactory();   // test con in-memory SQLite
```

### Scenario: UI cross-platform (C#)

```csharp
// AbstractFactory
public interface IUIFactory
{
    IButton CreateButton(string label);
    ITextInput CreateTextInput(string placeholder);
}

// ConcreteFactory per WPF
public class WpfUIFactory : IUIFactory
{
    public IButton CreateButton(string label) => new WpfButton(label);
    public ITextInput CreateTextInput(string ph) => new WpfTextInput(ph);
}

// ConcreteFactory per Avalonia (cross-platform)
public class AvaloniaUIFactory : IUIFactory
{
    public IButton CreateButton(string label) => new AvaloniaButton(label);
    public ITextInput CreateTextInput(string ph) => new AvaloniaTextInput(ph);
}

// Client: form di login che usa la factory
public class LoginForm
{
    private readonly IButton _loginButton;
    private readonly ITextInput _usernameField;

    public LoginForm(IUIFactory factory)
    {
        _loginButton   = factory.CreateButton("Login");
        _usernameField = factory.CreateTextInput("Username");
    }

    public void Render()
    {
        _usernameField.Render();
        _loginButton.Render();
    }
}
```

---

## Caso d'uso reale

**Contesto:** Amazon AWS SDK for Java.  
**Pattern applicato:** L'SDK espone client factory per ogni servizio (S3, DynamoDB, SQS…). In test, si sostituisce la factory reale con una `MockClientFactory` che restituisce client locali (LocalStack). Il codice applicativo usa solo `S3Client`, `DynamoDbClient` ecc. (AbstractProduct) senza mai dipendere dalle implementazioni concrete AWS.

**Risultato:** stessa suite di test che gira in locale con container Docker (LocalStack) e in produzione con AWS reale, senza modificare una riga del codice applicativo.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Abstract Factory** | Garantisce coerenza tra prodotti della stessa famiglia; OCP rispettato | Aggiungere un nuovo tipo di prodotto richiede modifica dell'interfaccia e di tutte le factory |
| **Factory Method** | Più semplice; un solo tipo di prodotto variabile | Non gestisce famiglie di prodotti |
| **DI Container** | Zero boilerplate; configurabile externamente | Non adatto quando la logica di creazione è complessa o dipende dal runtime |
| **Service Locator** | Flessibile | Anti-pattern: nasconde le dipendenze |

---

## Best practice

1. **Una ConcreteFactory per ogni "variante" del sistema** (produzione, test, staging, cloud provider A/B).
2. **Usare con DIP:** iniettare l'AbstractFactory nel costruttore del client, mai crearla dentro il client.
3. **Aggiungere metodi alla factory solo quando strettamente necessario:** ogni nuovo metodo rompe tutte le ConcreteFactory esistenti.
4. **Documentare la coerenza delle famiglie:** chiarire nel codice perché non si devono mescolare prodotti di factory diverse.
5. **Valutare DI container come alternativa semplificata** nei sistemi in cui il DI gestisce già il lifecycle degli oggetti.

---

## Anti-pattern e errori comuni

1. **Factory monolitica con 20 metodi:** diventa ingestibile. Dividi in factory specializzate o valuta altri pattern.
2. **Mescolare prodotti di factory diverse:** es. creare `PostgresConnection` ma usare `SqliteCommand` — produce errori runtime oscuri.
3. **ConcreteFactory con dipendenze sbagliate:** la factory non deve avere logica di business; il suo solo compito è creare prodotti.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 87–105
- *Growing Object-Oriented Software, Guided by Tests* — Freeman & Pryce: uso di factory nei test
- AWS SDK for Java — `software.amazon.awssdk.services.*` (esempi reali)

---

## Riepilogo

- Abstract Factory crea *famiglie* di prodotti correlati in modo coerente
- Il client dipende solo da interfacce AbstractFactory e AbstractProduct
- Rispetta OCP: nuove famiglie = nuova ConcreteFactory, zero modifiche al client
- La maggiore complessità rispetto a Factory Method è giustificata solo da varianti multiple del sistema
- Ideale per sistemi portabili (multi-cloud, multi-DB, multi-platform UI)

---

## Domande di verifica

1. Qual è la differenza principale tra Abstract Factory e Factory Method?
2. Perché aggiungere un nuovo tipo di prodotto a una Abstract Factory è costoso?
3. **(Scelta multipla)** In un sistema cross-cloud che deve supportare AWS e Azure, quale pattern è più adatto per creare client dei servizi storage, queue e database?
   - a) Factory Method
   - b) Abstract Factory ✓
   - c) Builder
   - d) Prototype
4. Come si garantisce che i prodotti di una famiglia siano usati insieme e non mescolati con un'altra famiglia?

<details>
<summary>Risposte attese</summary>

1. Factory Method: gestisce UN tipo di prodotto, la variazione avviene per ereditarietà del Creator. Abstract Factory: gestisce FAMIGLIE di prodotti correlati, la variazione avviene per sostituzione dell'intera factory.
2. Perché aggiungere un metodo a `AbstractFactory` obbliga tutte le ConcreteFactory esistenti ad implementarlo — breaking change. Questo viola OCP per l'interfaccia factory stessa.
3. b) Abstract Factory: si crea `CloudFactory` con `createStorageClient()`, `createQueueClient()`, `createDatabaseClient()`. `AwsCloudFactory` e `AzureCloudFactory` sono le ConcreteFactory.
4. Il meccanismo principale è architetturale: iniettare una sola factory per contesto applicativo, configurata all'avvio. Se si vuole garanzia a compile-time, usare tipi generici parametrizzati sulla famiglia: `Application<F extends CloudFactory>` — ma in pratica la DI container con scoping corretto è sufficiente.

</details>
