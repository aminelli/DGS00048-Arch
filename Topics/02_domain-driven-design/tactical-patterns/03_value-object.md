# Value Object

← [Entity](02_entity.md) | [Aggregate →](04_aggregate.md)

---

## Introduzione e motivazioni

**Value Object** è un oggetto del dominio che descrive una caratteristica o misura, senza identità propria. Due Value Object con gli stessi attributi sono identici e intercambiabili. I Value Object sono **immutabili** — non hanno stato che cambia nel tempo.

**Problema risolto:** Quantità come "50 euro", "via Roma 1", "alice@email.com" non hanno identità — "50 euro" è "50 euro" ovunque. Modellarli come Entity con ID sarebbe un overhead inutile. Modellarli come primitive (`double amount`, `String email`) perde i vincoli di dominio e i comportamenti associati.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **No Identity** | Nessun ID — uguaglianza per valore di tutti gli attributi |
| **Immutability** | Non può essere modificato — si crea un nuovo VO per ogni "modifica" |
| **Self-Validation** | Valida i suoi invarianti nel costruttore — non può essere in stato invalido |
| **Side-Effect Free** | I metodi restituiscono nuovi VO — non modificano `this` |

---

## Come funziona

```mermaid
classDiagram
    class Money {
        -amount: BigDecimal
        -currency: Currency
        +Money(amount, currency)
        +add(Money) Money
        +subtract(Money) Money
        +multiply(int) Money
        +isGreaterThan(Money) bool
        +equals(Money) bool
        +hashCode() int
    }

    class Address {
        -street: String
        -city: String
        -postalCode: PostalCode
        -country: Country
        +withCity(String) Address
    }

    class Email {
        -value: String
        +Email(String)
        +domain() String
    }

    note for Money "Immutabile: add() restituisce <br> un nuovo Money"
    note for Address "withCity() restituisce <br> un nuovo Address"
```

---

## Esempi di codice

### Money, Address, Email come Value Object (Java)

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Currency;
import java.util.Objects;

// *** Value Object: Money — il classico esempio DDD ***
public final class Money {  // final: nessuna sottoclasse può rompere l'immutabilità
    private final BigDecimal amount;    // BigDecimal: no perdita di precisione
    private final Currency   currency;

    public Money(BigDecimal amount, Currency currency) {
        Objects.requireNonNull(amount,   "amount non può essere null");
        Objects.requireNonNull(currency, "currency non può essere null");
        if (amount.compareTo(BigDecimal.ZERO) < 0)
            throw new IllegalArgumentException("Money non può essere negativo: " + amount);
        // Normalizza a 2 decimali per la valuta
        this.amount   = amount.setScale(2, RoundingMode.HALF_EVEN);
        this.currency = currency;
    }

    public static Money of(double amount, String currencyCode) {
        return new Money(BigDecimal.valueOf(amount), Currency.getInstance(currencyCode));
    }

    public static Money zero(String currencyCode) {
        return new Money(BigDecimal.ZERO, Currency.getInstance(currencyCode));
    }

    // Side-effect free: restituisce un NUOVO Money — non modifica this
    public Money add(Money other) {
        assertSameCurrency(other);
        return new Money(this.amount.add(other.amount), this.currency);
    }

    public Money subtract(Money other) {
        assertSameCurrency(other);
        BigDecimal result = this.amount.subtract(other.amount);
        if (result.compareTo(BigDecimal.ZERO) < 0)
            throw new InsufficientFundsException(this, other);
        return new Money(result, this.currency);
    }

    public Money multiply(int factor) {
        if (factor < 0) throw new IllegalArgumentException("Fattore deve essere non negativo");
        return new Money(this.amount.multiply(BigDecimal.valueOf(factor)), this.currency);
    }

    public Money applyDiscount(double percentage) {
        // Sconto: 0.15 = 15%
        if (percentage < 0 || percentage > 1)
            throw new IllegalArgumentException("Percentuale deve essere tra 0 e 1");
        BigDecimal factor = BigDecimal.ONE.subtract(BigDecimal.valueOf(percentage));
        return new Money(this.amount.multiply(factor).setScale(2, RoundingMode.HALF_EVEN), currency);
    }

    public boolean isGreaterThan(Money other) {
        assertSameCurrency(other);
        return this.amount.compareTo(other.amount) > 0;
    }

    public boolean isZero() {
        return amount.compareTo(BigDecimal.ZERO) == 0;
    }

    private void assertSameCurrency(Money other) {
        if (!this.currency.equals(other.currency))
            throw new CurrencyMismatchException(this.currency, other.currency);
    }

    // *** Equality: tutti gli attributi — no ID ***
    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof Money other)) return false;
        return amount.compareTo(other.amount) == 0 &&  // compareTo per BigDecimal (ignora trailing zeros)
               currency.equals(other.currency);
    }

    @Override
    public int hashCode() { return Objects.hash(amount.stripTrailingZeros(), currency); }

    @Override
    public String toString() { return currency.getSymbol() + " " + amount.toPlainString(); }

    public BigDecimal getAmount() { return amount; }
    public Currency getCurrency() { return currency; }
}

// *** Value Object: Address — immutabile con "wither" method ***
public final class Address {
    private final String     street;
    private final String     city;
    private final PostalCode postalCode;
    private final Country    country;

    public Address(String street, String city, PostalCode postalCode, Country country) {
        this.street     = Objects.requireNonNull(street.strip(), "street obbligatoria");
        this.city       = Objects.requireNonNull(city.strip(), "city obbligatoria");
        this.postalCode = Objects.requireNonNull(postalCode, "postalCode obbligatorio");
        this.country    = Objects.requireNonNull(country, "country obbligatoria");
        if (street.isBlank()) throw new IllegalArgumentException("street non può essere vuota");
    }

    // "Wither" method: restituisce un NUOVO Address con il campo modificato
    public Address withCity(String newCity) {
        return new Address(this.street, newCity, this.postalCode, this.country);
    }

    public Address withStreet(String newStreet) {
        return new Address(newStreet, this.city, this.postalCode, this.country);
    }

    @Override
    public boolean equals(Object obj) {
        if (!(obj instanceof Address other)) return false;
        return street.equals(other.street) && city.equals(other.city)
            && postalCode.equals(other.postalCode) && country.equals(other.country);
    }

    @Override
    public int hashCode() { return Objects.hash(street, city, postalCode, country); }
}

// *** Value Object: Email — self-validante ***
public final class Email {
    private static final java.util.regex.Pattern PATTERN =
        java.util.regex.Pattern.compile("^[^@]+@[^@]+\\.[^@]+$");
    private final String value;

    public Email(String value) {
        Objects.requireNonNull(value, "email non può essere null");
        String normalized = value.strip().toLowerCase();
        if (!PATTERN.matcher(normalized).matches())
            throw new IllegalArgumentException("Email non valida: " + value);
        this.value = normalized;
    }

    public String domain() { return value.substring(value.indexOf('@') + 1); }

    @Override
    public boolean equals(Object obj) {
        return obj instanceof Email other && value.equals(other.value);
    }
    @Override public int hashCode() { return value.hashCode(); }
    @Override public String toString() { return value; }
    public String getValue() { return value; }
}
```

---

## Caso d'uso reale

**Contesto:** `java.time.LocalDate`, `java.time.Duration` nella JDK Java 8+.  
`LocalDate` è un Value Object: immutabile, equality per valore, side-effect free (`plusDays()` restituisce un nuovo `LocalDate`). Analogamente, le classi `Money` di Joda-Money e JSR-354, e `jakarta.validation` constraints sulle Email sono esempi di Value Object usati in produzione in milioni di applicazioni Java enterprise.

---

## Confronto Value Object vs Primitive

| Aspetto | Primitiva (`double amount`) | Value Object (`Money`) |
|---------|---------------------------|----------------------|
| **Validazione** | Nessuna — valori negativi possibili | Nel costruttore — sempre valido |
| **Comportamento** | Nessuno — solo operatori | `add()`, `multiply()`, `applyDiscount()` |
| **Type Safety** | Nessuna — `double price = customerId;` compila | `Money` ≠ `CustomerId` — errore a compile time |
| **Semantica** | Persa — che valuta? che formato? | Esplicita — `Money(EUR)`, `Email(validated)` |

---

## Best practice

1. **Immutabilità totale:** nessun setter, campi `final`, classe `final`.
2. **Self-validation nel costruttore:** se la validazione fallisce, l'oggetto non viene creato.
3. **Usare `record` Java 16+** per Value Object semplici — boilerplate eliminato.
4. **Preferire VO alle primitive** per concetti di dominio: `Email`, `Money`, `Quantity`, `PhoneNumber`.
5. **Side-effect free:** ogni operazione restituisce un nuovo VO — mai modificare `this`.

---

## Anti-pattern e errori comuni

1. **Value Object mutabile:** aggiungere setter a Money — viola l'immutabilità e può causare bug sottili in liste condivise.
2. **Primitive Obsession:** usare `String email`, `double price`, `int quantity` invece di Value Object — perde validazione, comportamenti, e type safety.
3. **Value Object con ID:** aggiungere un ID a un VO lo trasforma logicamente in Entity — scegliere quale è corretto per il dominio.

---

## Riferimenti

- *Domain-Driven Design* — Eric Evans, cap. 5 (Value Objects)
- *Implementing Domain-Driven Design* — Vaughn Vernon, cap. 6
- `java.time.LocalDate` — esempio Value Object nella JDK

---

## Riepilogo

- Value Object: nessuna identità, immutabile, equality per valore
- Self-validation nel costruttore — mai in stato invalido
- Side-effect free: i metodi restituiscono nuovi VO
- Java `record` è lo strumento idiomatico per VO semplici
- Preferire VO alle primitive per concetti di dominio (Primitive Obsession)

---

## Domande di verifica

1. Perché `Money` dovrebbe usare `BigDecimal` invece di `double`?
2. Cosa si intende per "side-effect free" in un Value Object?
3. **(Scelta multipla)** `LocalDate.plusDays(1)` che restituisce un nuovo `LocalDate` è:
   - a) Violazione di immutabilità
   - b) Side-effect free ✓
   - c) Factory Method
   - d) Template Method
4. Hai un `Address` con street, city, postalCode, country. È un Entity o un Value Object? Giustifica. E se il dominio richiedesse tracciare la storia degli indirizzi di un cliente?

<details>
<summary>Risposte attese</summary>

1. `double` è in virgola mobile binaria — non rappresenta esattamente molti valori decimali (es. 0.1 + 0.2 = 0.30000000000000004 in `double`). In ambito finanziario, questi errori di arrotondamento si accumulano e producono discrepanze nelle somme. `BigDecimal` rappresenta i decimali con precisione arbitraria e supporta modalità di arrotondamento esplicite (es. `HALF_EVEN` per arrotondamento bancario). Regola: usare sempre `BigDecimal` per valori monetari.
2. Side-effect free: un metodo che non modifica lo stato del proprio oggetto (né di altri oggetti condivisi) ma restituisce un nuovo oggetto con il risultato. Es. `money.add(other)` non modifica `money` né `other` — crea e restituisce un nuovo `Money`. Vantaggi: sicuro da condividere tra thread senza sincronizzazione; facile da ragionare (nessun effetto nascosto); supporta composizione funzionale.
3. b)
4. Address è un Value Object: non ha identità propria — due indirizzi con stessa via e città sono identici; può essere sostituito; non ha ciclo di vita proprio. Se però il dominio richiede tracciare la storia degli indirizzi (es. "il cliente viveva a Milano fino a 2023, poi si è trasferito a Roma"), allora serve una Entity `AddressRecord` con `addressId`, `validFrom`, `validTo`, e `Address` come VO all'interno. La stessa struttura fisica (via, città, ecc.) rimane VO; la registrazione storica diventa Entity.

</details>
