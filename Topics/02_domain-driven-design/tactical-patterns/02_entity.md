# Entity

← [Tactical Patterns — Introduzione](01_introduzione.md) | [Value Object →](03_value-object.md)

---

## Introduzione e motivazioni

**Entity** è un oggetto del dominio che possiede un'**identità univoca** che persiste nel tempo, indipendentemente dai suoi attributi. Due Entity con gli stessi attributi ma ID diversi sono oggetti distinti. L'identità è la caratteristica definitoria.

**Problema risolto:** Nel dominio, alcuni oggetti devono essere tracciati individualmente attraverso il loro ciclo di vita: un Cliente, un Ordine, un Conto bancario. Il saldo di un conto cambia, l'indirizzo di un cliente cambia — ma rimangono "lo stesso" conto e "lo stesso" cliente. L'identità garantisce questa continuità.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Identity** | Identificatore univoco — non cambia mai durante il ciclo di vita |
| **Lifecycle** | Stato che evolve nel tempo tramite comportamenti |
| **Equality** | Due Entity sono uguali se e solo se hanno lo stesso ID |
| **Rich Model** | L'Entity espone comportamenti (metodi), non solo dati (getter/setter) |

---

## Come funziona

```mermaid
stateDiagram-v2
    [*] --> Active : Customer.register()
    Active --> Suspended : customer.suspend(reason)
    Suspended --> Active : customer.reactivate()
    Active --> Closed : customer.close()
    Suspended --> Closed : customer.close()
    Closed --> [*]

    note right of Active : Attributi possono cambiare\n(indirizzo, email)\nID rimane costante
```

---

## Esempi di codice

### Customer Entity con identità e comportamenti (Java)

```java
// *** Identity: tipo forte per l'ID — non un semplice String o Long ***
public record CustomerId(UUID value) {
    public CustomerId {
        Objects.requireNonNull(value, "CustomerId non può essere null");
    }
    public static CustomerId generate() { return new CustomerId(UUID.randomUUID()); }
    public static CustomerId of(String uuid) { return new CustomerId(UUID.fromString(uuid)); }
}

// *** Entity: Customer con identità, stato, e comportamenti di dominio ***
public class Customer {
    // Identità — mai cambia
    private final CustomerId id;

    // Stato — evolve nel tempo
    private CustomerName   fullName;
    private Email          email;
    private Address        address;
    private CustomerStatus status;
    private Instant        registeredAt;
    private Instant        lastModifiedAt;
    private List<DomainEvent> domainEvents = new ArrayList<>();

    // Costruttore privato — si usa una Factory o metodo statico
    private Customer(CustomerId id, CustomerName fullName, Email email) {
        this.id           = id;
        this.fullName     = fullName;
        this.email        = email;
        this.status       = CustomerStatus.ACTIVE;
        this.registeredAt = Instant.now();
        this.lastModifiedAt = this.registeredAt;
    }

    // Factory method — crea una nuova registrazione
    public static Customer register(CustomerName fullName, Email email) {
        Customer c = new Customer(CustomerId.generate(), fullName, email);
        c.domainEvents.add(new CustomerRegisteredEvent(c.id, fullName, email));
        return c;
    }

    // *** Comportamenti di dominio: cambiano lo stato + pubblicano eventi ***

    public void updateAddress(Address newAddress) {
        Objects.requireNonNull(newAddress, "Indirizzo non può essere null");
        this.address        = newAddress;
        this.lastModifiedAt = Instant.now();
        this.domainEvents.add(new CustomerAddressUpdatedEvent(this.id, newAddress));
    }

    public void suspend(SuspensionReason reason) {
        if (status != CustomerStatus.ACTIVE)
            throw new InvalidCustomerStateException(
                "Solo un Cliente ACTIVE può essere sospeso — stato attuale: " + status);
        this.status = CustomerStatus.SUSPENDED;
        this.domainEvents.add(new CustomerSuspendedEvent(this.id, reason));
    }

    public void reactivate() {
        if (status != CustomerStatus.SUSPENDED)
            throw new InvalidCustomerStateException("Solo un Cliente SUSPENDED può essere riattivato");
        this.status = CustomerStatus.ACTIVE;
        this.domainEvents.add(new CustomerReactivatedEvent(this.id));
    }

    public void close(ClosureReason reason) {
        if (status == CustomerStatus.CLOSED)
            throw new InvalidCustomerStateException("Il Cliente è già chiuso");
        this.status = CustomerStatus.CLOSED;
        this.domainEvents.add(new CustomerClosedEvent(this.id, reason));
    }

    public boolean isActive() { return status == CustomerStatus.ACTIVE; }

    // *** Equality: basata SOLO sull'ID ***
    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof Customer other)) return false;
        return id.equals(other.id);  // SOLO l'ID — non gli attributi
    }

    @Override
    public int hashCode() { return id.hashCode(); }

    // Accesso agli eventi (per l'Application Service)
    public List<DomainEvent> pullDomainEvents() {
        List<DomainEvent> events = List.copyOf(domainEvents);
        domainEvents.clear();
        return events;
    }

    // Getters (no setters pubblici — si usano i comportamenti)
    public CustomerId getId()       { return id; }
    public CustomerName getName()   { return fullName; }
    public Email getEmail()         { return email; }
    public CustomerStatus getStatus() { return status; }
}
```

---

## Caso d'uso reale

**Contesto:** Conto corrente bancario in un sistema di core banking.  
Un `BankAccount` è un'Entity con `AccountId` immutabile. Il saldo cambia con ogni transazione, il titolare può cambiare (conto cointestato), ma l'account rimane "lo stesso" per tutto il suo ciclo di vita. Le operazioni sono comportamenti di dominio: `deposit()`, `withdraw()` (con verifica saldo), `freeze()`, `close()`. Un cliente con 3 conti ha 3 Entity distinte anche se appartengono alla stessa persona.

---

## Confronto Entity vs Value Object

| Criterio | Entity | Value Object |
|----------|--------|-------------|
| **Identità** | ID univoco | Nessuna identità propria |
| **Uguaglianza** | Per ID | Per valore (tutti gli attributi) |
| **Mutabilità** | Sì (stato evolve) | No (immutabile) |
| **Esempi** | Cliente, Ordine, Conto | Money, Indirizzo, Email |
| **Sostituzione** | Non intercambiabile | Intercambiabile se stessi valori |

---

## Best practice

1. **Usare tipi forti per gli ID** (`CustomerId` invece di `String`) — previene confusione tra ID di tipi diversi.
2. **Rich model:** l'Entity espone comportamenti, non getter/setter — evitare l'Anemic Domain Model.
3. **Equals e hashCode basati SOLO sull'ID** — mai sugli attributi.
4. **Proteggere le invarianti nel costruttore** — un'Entity non deve mai essere in stato invalido.
5. **Pubblicare Domain Event** per ogni cambio di stato rilevante.

---

## Anti-pattern e errori comuni

1. **Anemic Domain Model:** Entity con solo getter/setter e logica nei Service — viola l'OOP e il DDD.
2. **Equals per attributi:** due Entity con stesso nome ma ID diversi appaiono "uguali" — bug sottili in collezioni.
3. **ID generato dall'infrastruttura:** aspettare che il DB generi l'ID significa che l'Entity non può esistere senza DB — usare UUID generati nel dominio.

---

## Riferimenti

- *Domain-Driven Design* — Eric Evans, cap. 5 (Entities)
- *Implementing Domain-Driven Design* — Vaughn Vernon, cap. 5

---

## Riepilogo

- Entity = oggetto con identità univoca + ciclo di vita + comportamenti
- Equality basata sull'ID, non sugli attributi
- Rich model: comportamenti nel dominio, non getter/setter
- Tipi forti per gli ID: `CustomerId` non `String`
- Domain Event per ogni transizione di stato rilevante

---

## Domande di verifica

1. Perché l'`equals()` di una Entity deve basarsi solo sull'ID?
2. Cos'è l'Anemic Domain Model e perché è un anti-pattern DDD?
3. **(Scelta multipla)** Una `Quantity(int value)` con soli attributi e nessun ID è:
   - a) Entity
   - b) Value Object ✓
   - c) Aggregate
   - d) Domain Service
4. Progetta una Entity `BankAccount` con operazioni `deposit()`, `withdraw()`, `freeze()`. Quali invarianti deve garantire?

<details>
<summary>Risposte attese</summary>

1. Perché l'identità di una Entity non è definita dai suoi attributi ma dall'ID. Se `equals()` usasse gli attributi, due clienti con lo stesso nome e email ma ID diversi risulterebbero "uguali" — errato. Peggio: se un attributo cambia (es. il cliente aggiorna l'indirizzo), l'oggetto cambierebbe il suo hashCode, diventando irrecuperabile da HashMap/HashSet. Con `equals` basato sull'ID, l'Entity è stabile nelle collezioni indipendentemente dai cambiamenti di stato.
2. Anemic Domain Model (Martin Fowler): le Entity hanno solo dati (getter/setter) e nessuna logica di business. Tutta la logica è nei Service class. È un anti-pattern DDD perché: (1) viola l'OOP — gli oggetti dovrebbero encapsulare comportamento, non solo dati; (2) le invarianti non sono protette — chiunque può chiamare `setStatus()` direttamente senza rispettare le regole; (3) la logica è dispersa nei Service invece che nel modello — difficile trovare dove vive una regola di business; (4) i test del dominio testano i Service, non il modello.
3. b)
4. `class BankAccount { private final AccountId id; private Money balance; private AccountStatus status; private List<Transaction> transactions; public void deposit(Money amount) { if (status == FROZEN) throw new AccountFrozenException(); if (amount.isNegative()) throw new IllegalArgumentException(); balance = balance.add(amount); } public void withdraw(Money amount) { if (status == FROZEN) throw new AccountFrozenException(); if (amount.isNegative()) throw new IllegalArgumentException(); if (balance.isLessThan(amount)) throw new InsufficientFundsException(); balance = balance.subtract(amount); } public void freeze() { if (status == CLOSED) throw new InvalidStateException(); status = FROZEN; } }` Invarianti: balance >= 0 sempre; nessuna operazione su account frozen o closed; amount sempre positivo.

</details>
