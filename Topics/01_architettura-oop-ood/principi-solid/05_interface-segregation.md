# Interface Segregation Principle (ISP)

← [LSP](04_liskov-substitution.md) | [DIP →](06_dependency-inversion.md)

---

## Introduzione e motivazioni

**Definizione:** *"I client non devono essere forzati a dipendere da metodi che non usano."* — Robert C. Martin

Il problema che ISP risolve è quello delle **interfacce "grasse"** (fat interfaces): interfacce con molti metodi che costringono le implementazioni a fare override di metodi inutili (spesso con `throw new UnsupportedOperationException()`). Questo crea dipendenze parassite: una classe che usa solo 2 dei 10 metodi di un'interfaccia deve comunque essere ricompilata quando cambiano gli altri 8.

ISP dice di spezzare le interfacce grasse in interfacce piccole e coese, ciascuna servente un gruppo specifico di client.

---

## Concetti chiave

| Termine | Definizione |
|---------|-------------|
| **Interfaccia grassa** | Interfaccia con molti metodi non correlati, che costringe le implementazioni a definire metodi che non usano |
| **Client** | In ISP, il *chiamante* dell'interfaccia, non l'implementatore |
| **Dipendenza parassite** | Dipendenza da metodi o moduli non usati; porta a ricompilazioni e test inutili |
| **Role Interface** | Interfaccia piccola e focalizzata che descrive il ruolo che un oggetto gioca in una collaborazione |

---

## Come funziona

```mermaid
classDiagram
    class MultifunctionDevice_VIOLAZIONE {
        <<interface>>
        +print(doc) void
        +scan(doc) Document
        +fax(doc) void
        +staple(doc) void
    }
    class SimplePrinter_VIOLAZIONE {
        +print(doc) void
        +scan(doc) ❌ NotSupported
        +fax(doc) ❌ NotSupported
        +staple(doc) ❌ NotSupported
    }
    MultifunctionDevice_VIOLAZIONE <|.. SimplePrinter_VIOLAZIONE

    class IPrinter {
        <<interface>>
        +print(doc) void
    }
    class IScanner {
        <<interface>>
        +scan(doc) Document
    }
    class IFax {
        <<interface>>
        +fax(doc) void
    }
    class SimplePrinter {
        +print(doc) void
    }
    class AllInOne {
        +print(doc) void
        +scan(doc) Document
        +fax(doc) void
    }
    IPrinter <|.. SimplePrinter : ✅ solo print
    IPrinter <|.. AllInOne : ✅
    IScanner <|.. AllInOne : ✅
    IFax <|.. AllInOne : ✅
```

---

## Esempi di codice

### Violazione di ISP

```java
// ❌ Interfaccia grassa: non tutti i device supportano tutte le operazioni
public interface MultifunctionDevice {
    void print(Document doc);
    Document scan(Document doc);
    void fax(Document doc);
    void staple(Document doc);
}

// ❌ SimplePrinter è costretta a implementare metodi che non supporta
public class SimplePrinter implements MultifunctionDevice {
    @Override
    public void print(Document doc) {
        System.out.println("Printing: " + doc.getContent());
    }

    @Override
    public Document scan(Document doc) {
        throw new UnsupportedOperationException("This printer cannot scan");  // ❌ Viola anche LSP
    }

    @Override
    public void fax(Document doc) {
        throw new UnsupportedOperationException("This printer cannot fax");  // ❌
    }

    @Override
    public void staple(Document doc) {
        throw new UnsupportedOperationException("This printer cannot staple");  // ❌
    }
}
```

### Applicazione corretta di ISP

```java
// ✅ Interfacce segregate per ruolo

public interface IPrinter {
    void print(Document doc);
}

public interface IScanner {
    Document scan();
}

public interface IFax {
    void fax(Document doc, String recipient);
}

public interface IStapler {
    void staple(List<Document> docs);
}

// ✅ SimplePrinter implementa solo ciò che sa fare
public class SimplePrinter implements IPrinter {
    @Override
    public void print(Document doc) {
        System.out.println("Printing: " + doc.getContent());
    }
}

// ✅ AllInOne implementa tutte le interfacce che supporta
public class AllInOnePrinter implements IPrinter, IScanner, IFax {
    @Override
    public void print(Document doc) { /* ... */ }

    @Override
    public Document scan() { /* ... */ return new Document(); }

    @Override
    public void fax(Document doc, String recipient) { /* ... */ }
    // Non implementa IStapler: questa macchina non ha punto a filo
}

// ✅ I client dipendono solo dall'interfaccia che usano
public class PrintService {
    private final IPrinter printer;  // Dipende solo da IPrinter, non dall'intera gerarchia

    public PrintService(IPrinter printer) {
        this.printer = printer;
    }

    public void printAll(List<Document> documents) {
        documents.forEach(printer::print);
    }
}

// ✅ DocumentArchiver usa solo IScanner e IPrinter
public class DocumentArchiver {
    private final IScanner scanner;
    private final IPrinter printer;

    public DocumentArchiver(IScanner scanner, IPrinter printer) {
        this.scanner = scanner;
        this.printer = printer;
    }

    public void archiveAndPrint() {
        Document scanned = scanner.scan();
        printer.print(scanned);
    }
}
```

### ISP in C# con interfacce esplicite

```csharp
// ✅ ISP con interfacce Role in un sistema di repository
public interface IReadRepository<T>
{
    T GetById(Guid id);
    IEnumerable<T> GetAll();
}

public interface IWriteRepository<T>
{
    void Add(T entity);
    void Update(T entity);
    void Delete(Guid id);
}

// Interfaccia completa per chi usa entrambe
public interface IRepository<T> : IReadRepository<T>, IWriteRepository<T> { }

// Report service: solo lettura — non dipende da IWriteRepository
public class OrderReportService
{
    private readonly IReadRepository<Order> _orderRepo;

    public OrderReportService(IReadRepository<Order> orderRepo)
    {
        _orderRepo = orderRepo;
    }

    public IEnumerable<Order> GetPendingOrders()
        => _orderRepo.GetAll().Where(o => o.Status == OrderStatus.Pending);
}
```

---

## Caso d'uso reale

**Contesto:** sistema di autenticazione multi-provider (OAuth2, SAML, LDAP, API Key).  
**Problema:** l'interfaccia `IAuthProvider` aveva metodi `AuthenticateWithOAuth()`, `AuthenticateWithSAML()`, `AuthenticateWithLDAP()`, `AuthenticateWithApiKey()`. Ogni provider implementava solo 1 metodo e lanciava eccezioni negli altri 3.  
**Soluzione:** 4 interfacce separate (`IOAuthProvider`, `ISAMLProvider`, `ILDAPProvider`, `IApiKeyProvider`). Il middleware di autenticazione usa un registry che mappa il tipo di credenziale all'interfaccia corretta. Aggiungere un nuovo provider (es. WebAuthn) richiede solo una nuova interfaccia e una nuova implementazione, senza toccare il codice esistente.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **ISP (interfacce segregate)** | Dipendenze minimali; ricompilazioni ridotte; testabilità aumentata | Più interfacce da gestire |
| **Interfaccia unica grassa** | Una sola astrazione da ricordare | Dipendenze parassite; violare LSP nelle implementazioni parziali |
| **Classi astratte con metodi default** | Riduce implementazioni vuote | Accoppia l'implementazione alla gerarchia di classi |

---

## Best practice

1. **Progetta le interfacce dal punto di vista del client:** chiedi "chi usa questa interfaccia?" e crea una interfaccia per ogni gruppo omogeneo di client.
2. **Regola empirica:** se un'implementazione dell'interfaccia ha metodi che lanciano `UnsupportedOperationException`, l'interfaccia viola ISP.
3. **Le interfacce segregate possono essere combinate:** `IRepository<T>` che estende `IReadRepository<T>` e `IWriteRepository<T>` è un pattern comune e corretto.
4. **Attenzione al numero di interfacce:** ISP non dice di avere un'interfaccia per ogni metodo. La granularità corretta è quella del *ruolo* nel dominio.
5. **Applica ISP ai moduli, non solo alle classi:** in sistemi modulari, un modulo non deve dipendere da altri moduli più grandi del necessario.

---

## Anti-pattern e errori comuni

1. **"Marker interface" vuote usate come tag:** non violano ISP tecnicamente, ma sono un abuso delle interfacce (meglio usare annotazioni/attributi).
2. **Interfacce che raggruppano per convenienza tecnica:** es. `ICrudService` con `Create`, `Read`, `Update`, `Delete`. Se certi client non fanno mai `Delete`, ISP suggerisce di segregare.
3. **Over-segregation:** creare un'interfaccia per ogni singolo metodo porta a proliferazione e codice impossibile da navigare. Trovare il giusto equilibrio è la parte difficile.

---

## Riferimenti

- *Agile Software Development, Principles, Patterns, and Practices* — Robert C. Martin, cap. 12
- Martin, R.C. — *"The Interface Segregation Principle"* (C++ Report, 1996)
- *Clean Architecture* — Robert C. Martin, cap. 10

---

## Riepilogo

- ISP: i client non devono dipendere da metodi che non usano
- Interfacce grasse creano dipendenze parassite e violano spesso anche LSP
- La soluzione è progettare interfacce per *ruolo*, dal punto di vista del client
- Le interfacce segregate possono essere composte tramite ereditarietà di interfacce
- Segnale di violazione: `UnsupportedOperationException` negli override
- La granularità corretta è quella del ruolo, non del singolo metodo

---

## Domande di verifica

1. Qual è la differenza tra ISP e SRP?
2. Un'interfaccia `IAnimal` con metodi `fly()`, `swim()`, `run()` viola ISP? Come la risolveresti?
3. **(Scelta multipla)** ISP si applica principalmente al punto di vista:
   - a) Dell'implementatore dell'interfaccia
   - b) Del client che usa l'interfaccia ✓
   - c) Del compilatore
   - d) Del framework di dependency injection
4. Nel pattern Repository, perché separare `IReadRepository` da `IWriteRepository` è una buona pratica ISP?

<details>
<summary>Risposte attese</summary>

1. SRP riguarda le *classi*: una classe deve avere una sola ragione per cambiare (un solo attore). ISP riguarda le *interfacce*: un client non deve dipendere da metodi che non usa. Sono complementari: SRP si applica a chi implementa, ISP a chi usa.
2. Sì. Soluzione: interfacce `IFlyable`, `ISwimmable`, `IRunnable`. Le classi implementano solo ciò che sanno fare (`Eagle implements IFlyable, IRunnable`; `Fish implements ISwimmable`). Il codice client usa solo l'interfaccia di cui ha bisogno.
3. b)
4. Perché molti client (es. servizi di reporting, query) hanno bisogno solo della lettura e non devono dipendere da `Add`, `Update`, `Delete`. Questo riduce il surface di dipendenza, semplifica il mocking nei test (basta implementare 2 metodi invece di 5) e permette ottimizzazioni (read-only repository su DB replica).

</details>
