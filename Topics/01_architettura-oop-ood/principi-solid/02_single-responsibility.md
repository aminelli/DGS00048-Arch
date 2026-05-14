# Single Responsibility Principle (SRP)

← [Introduzione SOLID](01_introduzione.md) | [Open/Closed Principle →](03_open-closed.md)

---

## Introduzione e motivazioni

**Definizione:** *"Una classe deve avere una sola ragione per cambiare."* — Robert C. Martin

Il problema che SRP risolve è il **God Object**: una classe che accumula nel tempo responsabilità diverse, diventando un punto di accoppiamento centrale. Quando cambia una responsabilità (es. il formato di un report), si rischia di rompere un'altra responsabilità (es. il calcolo dei dati del report) perché coesistono nella stessa classe.

SRP non dice che una classe deve fare una sola cosa in senso assoluto, ma che deve avere **un solo attore** (stakeholder, gruppo di utenti o sistema) interessato alle sue modifiche.

---

## Concetti chiave

| Termine | Definizione |
|---------|-------------|
| **Responsabilità** | Un'area di funzionalità assegnata a un componente; corrisponde a un "attore" che richiede modifiche |
| **Attore** | Un gruppo di utenti o sistemi che richiedono lo stesso tipo di cambiamento |
| **Coesione** | Misura di quanto i membri di una classe sono correlati; alta coesione = un'unica responsabilità |
| **Ragione per cambiare** | Un requisito esterno che impone una modifica alla classe; SRP dice che ce ne deve essere solo una |

---

## Come funziona

```mermaid
classDiagram
    class Employee_VIOLAZIONE {
        +calculatePay() : Money
        +reportHours() : Report
        +save() : void
    }
    note for Employee_VIOLAZIONE "❌ 3 attori: CFO, COO, DBA\nTre ragioni per cambiare"

    class Employee {
        -employeeData : EmployeeData
        +calculatePay() : Money
    }
    class HourReporter {
        +reportHours(emp: EmployeeData) : Report
    }
    class EmployeeRepository {
        +save(emp: EmployeeData) : void
    }
    class EmployeeData {
        +name : String
        +hoursWorked : double
    }
    Employee --> EmployeeData
    HourReporter --> EmployeeData
    EmployeeRepository --> EmployeeData
    note for Employee "✅ Attore: CFO"
    note for HourReporter "✅ Attore: COO"
    note for EmployeeRepository "✅ Attore: DBA"
```

---

## Esempi di codice

### Violazione di SRP

```java
// ❌ Questa classe ha tre ragioni per cambiare:
// 1. Il CFO cambia le regole di calcolo stipendio
// 2. Il COO cambia il formato del report ore
// 3. Il DBA cambia lo schema del database
public class Employee {
    private String name;
    private double hoursWorked;
    private double hourlyRate;

    // Responsabilità 1: calcolo stipendio (interessa il CFO)
    public double calculatePay() {
        return hoursWorked * hourlyRate;
    }

    // Responsabilità 2: report ore (interessa il COO)
    public String reportHours() {
        return String.format("Employee: %s, Hours: %.1f", name, hoursWorked);
    }

    // Responsabilità 3: persistenza (interessa il DBA)
    public void save() {
        // scrittura diretta su DB
        Database.execute("INSERT INTO employees VALUES ('" + name + "', " + hoursWorked + ")");
    }
}
```

### Applicazione corretta di SRP

```java
// ✅ Struttura dati condivisa: non ha comportamenti, solo dati
public class EmployeeData {
    public final String name;
    public final double hoursWorked;
    public final double hourlyRate;

    public EmployeeData(String name, double hoursWorked, double hourlyRate) {
        this.name = name;
        this.hoursWorked = hoursWorked;
        this.hourlyRate = hourlyRate;
    }
}

// ✅ Responsabilità 1: calcolo stipendio. Ragione di cambio: il CFO
public class PayCalculator {
    public double calculatePay(EmployeeData employee) {
        // regola attuale: pagamento lineare
        return employee.hoursWorked * employee.hourlyRate;
    }
}

// ✅ Responsabilità 2: report ore. Ragione di cambio: il COO
public class HourReporter {
    public String report(EmployeeData employee) {
        return String.format("Employee: %s | Hours worked: %.1f", employee.name, employee.hoursWorked);
    }
}

// ✅ Responsabilità 3: persistenza. Ragione di cambio: il DBA
public class EmployeeRepository {
    private final DataSource dataSource;

    public EmployeeRepository(DataSource dataSource) {
        this.dataSource = dataSource;  // dipendenza iniettata, non istanziata direttamente
    }

    public void save(EmployeeData employee) {
        // usa prepared statement per evitare SQL injection
        String sql = "INSERT INTO employees (name, hours_worked, hourly_rate) VALUES (?, ?, ?)";
        dataSource.execute(sql, employee.name, employee.hoursWorked, employee.hourlyRate);
    }
}

// ✅ Facade opzionale che coordina le tre responsabilità
public class EmployeeFacade {
    private final PayCalculator payCalculator;
    private final HourReporter hourReporter;
    private final EmployeeRepository repository;

    public EmployeeFacade(PayCalculator payCalculator, HourReporter hourReporter,
                          EmployeeRepository repository) {
        this.payCalculator = payCalculator;
        this.hourReporter = hourReporter;
        this.repository = repository;
    }

    public void processEmployee(EmployeeData employee) {
        System.out.println(hourReporter.report(employee));
        System.out.println("Pay: " + payCalculator.calculatePay(employee));
        repository.save(employee);
    }
}
```

---

## Caso d'uso reale

**Contesto:** sistema di e-commerce (es. Amazon Marketplace).  
**Problema:** la classe `Order` conteneva la logica per calcolare il prezzo totale, formattare l'email di conferma, scrivere su DB e generare il PDF della ricevuta. Ogni iterazione del team fiscale, UX o infrastruttura rompeva le altre funzionalità.  
**Soluzione:** decomposizione in `OrderPricingService`, `OrderNotificationService`, `OrderRepository`, `InvoicePdfGenerator`. Ciascun servizio è ora mantenuto da un team diverso senza interferenze. I test di regressione sono scesi da 4 ore a 20 minuti per tematica.

---

## Confronto con approcci alternativi

| Approccio | Descrizione | Quando sceglierlo |
|-----------|-------------|-------------------|
| **SRP** | Una responsabilità per classe | Sempre, in sistemi soggetti a cambiamento |
| **Procedural (monolitico)** | Tutto in una funzione o classe | Solo per script usa-e-getta o prototipi |
| **Package-by-layer** | Separazione per tipo tecnico (DAO, Service, Controller) | Non equivale a SRP; non separa per attore |
| **Package-by-feature** + SRP | Separazione per dominio + SRP all'interno | Best practice in sistemi medio-grandi |

---

## Best practice

1. **Nomina le classi con un sostantivo singolo preciso:** se non riesci a dare un nome preciso, probabilmente la classe fa troppe cose (`OrderProcessorAndNotifier` è un segnale).
2. **Identifica gli attori prima di progettare:** chi userà questa funzionalità? Chi la farà cambiare? Se la risposta è "più persone per ragioni diverse", separa.
3. **Dimensione non è criterio:** una classe piccola può violare SRP; una grande può rispettarlo. Conta le *responsabilità*, non le righe.
4. **Usa la regola "and" nel nome o nella descrizione:** se descrivi una classe con "fa X **e** Y", probabilmente viola SRP.
5. **Scrivi test unitari per ogni responsabilità:** se per testare `calculatePay()` devi configurare anche la connessione al DB, la classe viola SRP.

---

## Anti-pattern e errori comuni

1. **Confondere SRP con "una sola funzione":** SRP riguarda le ragioni di cambiamento, non il numero di metodi. Una classe `Invoice` con metodi `addItem()`, `removeItem()`, `calculateTotal()` rispetta SRP perché ha un solo attore (il dominio della fattura).
2. **Over-segregation:** spingere SRP all'estremo producendo classi da 1 metodo crea proliferazione di oggetti difficile da navigare. Trovare il giusto livello di granularità è un'arte.
3. **Separare per tipo tecnico invece che per attore:** dividere in `UserService` (business logic), `UserDAO` (DB), `UserController` (HTTP) non è automaticamente SRP se `UserService` contiene logica per CFO, COO e DBA.

---

## Riferimenti

- *Clean Architecture* — Robert C. Martin, cap. 7 ("SRP: The Single Responsibility Principle")
- *Agile Software Development, Principles, Patterns, and Practices* — Robert C. Martin, cap. 8
- *Clean Code* — Robert C. Martin, cap. 10 ("Classes")

---

## Riepilogo

- SRP: una classe deve avere una sola ragione per cambiare
- "Ragione per cambiare" corrisponde a un "attore" (stakeholder specifico)
- Violarlo produce God Object: fragili, difficili da testare, impossibili da mantenere
- La soluzione è scomporre per attore, usando strutture dati condivise (Data Transfer Object)
- Una Facade opzionale può aggregare le responsabilità per i client che ne hanno bisogno
- Non confondere SRP con "classe con un solo metodo": conta la coesione rispetto all'attore

---

## Domande di verifica

1. Qual è la differenza tra "una sola cosa" e "una sola ragione per cambiare"?
2. Una classe `ReportGenerator` genera report in PDF, Excel e HTML. Viola SRP? Motiva la risposta.
3. **(Scelta multipla)** Quale dei seguenti sintomi indica una violazione di SRP?
   - a) Una classe con 20 metodi pubblici
   - b) Una classe chiamata `DataManagerHelperUtility` ✓
   - c) Una classe che implementa due interfacce
   - d) Una classe con un costruttore con 5 parametri
4. Come riscriveresti una classe `UserService` che gestisce autenticazione, profilo utente e invio email in modo da rispettare SRP?

<details>
<summary>Risposte attese</summary>

1. "Una sola cosa" è ambiguo: può significare metodi, responsabilità tecniche, funzionalità. "Una sola ragione per cambiare" è preciso: una classe cambia solo quando cambia il requisito del suo unico attore. Una classe può avere molti metodi e rispettare SRP se tutti servono lo stesso attore.
2. Dipende dagli attori. Se tutti i formati sono decisi dallo stesso stakeholder (es. il team reporting), potrebbe rispettare SRP. Se PDF è richiesto dal team legale, Excel dal team finanza e HTML dal team marketing, allora viola SRP.
3. b) Il nome composito suggerisce responsabilità multiple.
4. Decomposizione: `AuthenticationService` (attore: team sicurezza), `UserProfileService` (attore: team prodotto), `EmailNotificationService` (attore: team CRM). Ciascuno dipende da interfacce, non da implementazioni concrete.

</details>
