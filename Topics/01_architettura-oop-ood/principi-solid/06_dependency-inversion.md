# Dependency Inversion Principle (DIP)

← [ISP](05_interface-segregation.md) | [OO Patterns — Introduzione →](../object-oriented-patterns/01_introduzione.md)

---

## Introduzione e motivazioni

**Definizione:** *"I moduli di alto livello non devono dipendere da moduli di basso livello. Entrambi devono dipendere da astrazioni. Le astrazioni non devono dipendere dai dettagli; sono i dettagli che devono dipendere dalle astrazioni."* — Robert C. Martin

DIP inverte la direzione naturale delle dipendenze nell'OOP classico. Senza DIP, il modulo di business logic (`OrderService`) istanzia direttamente `SqlOrderRepository`, accoppiandosi all'infrastruttura. Con DIP, entrambi dipendono da `IOrderRepository`: il business logic non sa nulla di SQL, e `SqlOrderRepository` dipende dall'interfaccia definita dal dominio.

DIP è il fondamento tecnico di tecniche come **Dependency Injection**, **Clean Architecture** e **Hexagonal Architecture (Ports & Adapters)**.

---

## Concetti chiave

| Termine | Definizione |
|---------|-------------|
| **Modulo di alto livello** | Contiene la logica di business/dominio; non deve sapere *come* vengono eseguite le operazioni di basso livello |
| **Modulo di basso livello** | Contiene dettagli implementativi (DB, HTTP, filesystem, email); può cambiare senza impattare il business logic |
| **Astrazione** | Interfaccia o classe astratta che definisce il contratto tra i due livelli; appartiene concettualmente al livello alto |
| **Dependency Injection (DI)** | Tecnica che realizza DIP: le dipendenze vengono fornite dall'esterno (costruttore, setter, parametro) invece di essere create internamente |
| **IoC Container** | Framework che automatizza la risoluzione e l'iniezione delle dipendenze (Spring, .NET DI, Guice) |
| **Stable abstraction** | Un'astrazione che cambia raramente; i moduli di alto livello devono dipendere solo da astrazioni stabili |

---

## Come funziona

```mermaid
flowchart LR
    subgraph "❌ Senza DIP"
        direction TB
        BL1[OrderService\nalto livello] -->|dipende da| DB1[SqlOrderRepository\nbasso livello]
        DB1 -->|dipende da| SQL1[(SQL Server)]
    end

    subgraph "✅ Con DIP"
        direction TB
        BL2[OrderService\nalto livello] -->|dipende da| IFACE[IOrderRepository\nastrazione]
        DB2[SqlOrderRepository\nbasso livello] -->|implementa| IFACE
        DB3[MongoOrderRepository\nbasso livello] -->|implementa| IFACE
        BL2 -.->|non conosce| DB2
        BL2 -.->|non conosce| DB3
    end
```

---

## Esempi di codice

### Violazione di DIP

```java
// ❌ OrderService dipende direttamente dall'implementazione concreta
public class OrderService {
    // ❌ Crea direttamente l'implementazione: accoppiamento forte con SQL
    private final SqlOrderRepository repository = new SqlOrderRepository();
    // ❌ Crea direttamente l'implementazione: accoppiamento forte con SMTP
    private final SmtpEmailService emailService = new SmtpEmailService("smtp.company.com");

    public void placeOrder(Order order) {
        // business logic
        order.validate();
        double total = order.calculateTotal();

        // ❌ Impossibile testare senza un DB SQL reale e un server SMTP reale
        repository.save(order);
        emailService.sendConfirmation(order.getCustomerEmail(), total);
    }
}
```

### Applicazione corretta di DIP

```java
// ✅ Le astrazioni appartengono al livello del dominio (non all'infrastruttura)

// Definita nel package di dominio/business
public interface IOrderRepository {
    void save(Order order);
    Optional<Order> findById(OrderId id);
}

// Definita nel package di dominio/business
public interface IEmailService {
    void sendConfirmation(String email, double amount);
}

// ✅ OrderService dipende SOLO da astrazioni; non sa nulla di SQL né di SMTP
public class OrderService {
    private final IOrderRepository repository;   // iniettata dall'esterno
    private final IEmailService emailService;    // iniettata dall'esterno

    // ✅ Constructor injection: le dipendenze sono esplicite e testabili
    public OrderService(IOrderRepository repository, IEmailService emailService) {
        this.repository = repository;
        this.emailService = emailService;
    }

    public void placeOrder(Order order) {
        order.validate();
        double total = order.calculateTotal();
        repository.save(order);                               // chiama l'astrazione
        emailService.sendConfirmation(order.getCustomerEmail(), total);  // chiama l'astrazione
    }
}

// ✅ Implementazione concreta nell'infrastruttura (package separato)
public class SqlOrderRepository implements IOrderRepository {
    private final DataSource dataSource;

    public SqlOrderRepository(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    @Override
    public void save(Order order) {
        // SQL specifico qui
    }

    @Override
    public Optional<Order> findById(OrderId id) {
        // SQL specifico qui
        return Optional.empty();
    }
}

// ✅ In test, si usa un'implementazione in memoria
public class InMemoryOrderRepository implements IOrderRepository {
    private final Map<OrderId, Order> store = new HashMap<>();

    @Override
    public void save(Order order) { store.put(order.getId(), order); }

    @Override
    public Optional<Order> findById(OrderId id) { return Optional.ofNullable(store.get(id)); }
}

// ✅ Test unitario senza infrastruttura reale
public class OrderServiceTest {
    @Test
    public void placeOrder_savesOrderAndSendsEmail() {
        InMemoryOrderRepository fakeRepo = new InMemoryOrderRepository();
        FakeEmailService fakeEmail = new FakeEmailService();
        OrderService service = new OrderService(fakeRepo, fakeEmail);

        Order order = new Order(/* ... */);
        service.placeOrder(order);

        assertNotNull(fakeRepo.findById(order.getId()).orElse(null));
        assertTrue(fakeEmail.wasConfirmationSent());
    }
}
```

### DIP con IoC Container in C#

```csharp
// ✅ Registrazione nel DI container di .NET (Program.cs / Startup.cs)
var builder = WebApplication.CreateBuilder(args);

// I moduli di basso livello vengono registrati e iniettati automaticamente
builder.Services.AddScoped<IOrderRepository, SqlOrderRepository>();
builder.Services.AddScoped<IEmailService, SendGridEmailService>();
builder.Services.AddScoped<OrderService>();  // dipende dalle astrazioni sopra

var app = builder.Build();

// ✅ OrderService viene costruito automaticamente con le dipendenze corrette
// In fase di test, si registrano le implementazioni fake nel test container
```

---

## Caso d'uso reale

**Contesto:** architettura Hexagonal (Ports & Adapters) di un sistema bancario.  
**Problema:** il core del sistema di bonifici (`TransferService`) era scritto accoppiato a un database COBOL legacy. Migrare a PostgreSQL significava riscrivere il core.  
**Soluzione:** DIP ha permesso di definire `ITransferPort` nel dominio. Il "COBOL adapter" e il "PostgreSQL adapter" implementano entrambi la stessa interfaccia. La migrazione è avvenuta cambiando solo l'adapter, senza toccare una riga di `TransferService`. Il core era testato completamente con un adapter in-memory.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **DIP + Constructor Injection** | Dipendenze esplicite, testabili, sostituibili | Richiede disciplina; boilerplate per la configurazione |
| **Service Locator** | Centralizza la risoluzione | Anti-pattern: dipendenze implicite; difficile da testare |
| **`new` diretto nelle classi** | Semplice inizialmente | Accoppiamento forte; impossibile testare senza infrastruttura reale |
| **IoC Container** | Automatizza DI in sistemi grandi | Magia nascosta; debug più complesso |

---

## Best practice

1. **Preferire Constructor Injection:** rende le dipendenze esplicite, visibili e obbligatorie. Facilita il TDD.
2. **Le astrazioni appartengono al modulo di alto livello:** `IOrderRepository` è definita nel package di dominio, non in quello dell'infrastruttura.
3. **Non iniettare IoC Container nelle classi:** passare il container come dipendenza è il pattern Service Locator, che viola DIP.
4. **Legge di Stabile delle Dipendenze:** i moduli instabili (che cambiano spesso) devono dipendere da moduli stabili. Le astrazioni sono stabili; i dettagli sono instabili.
5. **Evitare "new" nelle classi di dominio (eccetto Value Object):** ogni `new ConcreteService()` in una classe di dominio è un segnale di violazione di DIP.

---

## Anti-pattern e errori comuni

1. **Service Locator:** `ServiceLocator.get(IOrderRepository.class)` nasconde le dipendenze; i test devono configurare il locator globale; difficile capire da cosa dipende una classe.
2. **Dependency Injection parziale:** si inietta `IOrderRepository` ma si istanzia direttamente `SmtpEmailService`. Metà del beneficio di DIP viene perso.
3. **Astrazioni instabili:** definire un'interfaccia `ISqlOrderRepository` che espone metodi specifici di SQL (es. `executeRawQuery()`) — l'astrazione è contaminata dai dettagli dell'implementazione.

---

## Riferimenti

- *Agile Software Development, Principles, Patterns, and Practices* — Robert C. Martin, cap. 11
- *Clean Architecture* — Robert C. Martin, cap. 11 ("The Dependency Rule")
- Fowler, M. — *"Inversion of Control Containers and the Dependency Injection pattern"* (2004): https://martinfowler.com/articles/injection.html
- *Dependency Injection Principles, Practices, and Patterns* — Mark Seemann, Steven van Deursen

---

## Riepilogo

- DIP: i moduli di alto livello dipendono da astrazioni, non da implementazioni concrete
- Le astrazioni (interfacce) appartengono concettualmente al modulo di alto livello
- DIP è il fondamento di Dependency Injection, Clean Architecture e Hexagonal Architecture
- Constructor Injection è la tecnica preferita: dipendenze esplicite e testabili
- Gli IoC Container automatizzano DI ma non sostituiscono la comprensione del principio
- Segnale di violazione: `new ConcreteService()` dentro una classe di dominio/business

---

## Domande di verifica

1. Qual è la differenza tra Dependency Inversion Principle e Dependency Injection?
2. Perché l'interfaccia `IOrderRepository` deve essere definita nel package di dominio e non in quello dell'infrastruttura?
3. **(Scelta multipla)** Quale tecnica realizza DIP nella pratica?
   - a) Ereditarietà multipla
   - b) Constructor Injection ✓
   - c) Pattern Singleton
   - d) Reflection
4. Un collega dice: "Usare un IoC Container significa che sto applicando DIP". È corretto? Argomenta.

<details>
<summary>Risposte attese</summary>

1. DIP è il *principio* (le dipendenze devono andare verso le astrazioni). Dependency Injection è la *tecnica* che realizza il principio fornendo le dipendenze dall'esterno invece di crearle internamente. DIP dice *cosa* fare; DI dice *come* farlo.
2. Perché se l'interfaccia fosse nel package infrastruttura, il dominio dovrebbe importare il package infrastruttura per usarla — invertendo di nuovo la direzione della dipendenza. Con l'interfaccia nel dominio, è l'infrastruttura che dipende dal dominio, non viceversa.
3. b)
4. Non completamente. Un IoC Container *automatizza* la risoluzione delle dipendenze, ma DIP richiede anche che le astrazioni siano nel posto corretto (modulo di alto livello) e che le implementazioni dipendano da esse. Si può usare un container e violare DIP (es. registrando classi concrete che dipendono da altri dettagli concreti). Container e DIP sono strumenti diversi: il container è un mezzo, DIP è il principio.

</details>
