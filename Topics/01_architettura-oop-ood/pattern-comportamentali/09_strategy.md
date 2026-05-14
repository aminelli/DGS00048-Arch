# Strategy

← [State](08_state.md) | [Template Method →](10_template-method.md)

---

## Introduzione e motivazioni

**Scopo:** Definire una famiglia di algoritmi, incapsulare ciascuno e renderli intercambiabili. Strategy permette di variare l'algoritmo indipendentemente dai client che lo usano.

**Problema risolto:** Un oggetto ha bisogno di eseguire un'operazione in modi diversi a seconda del contesto, dell'utente o della configurazione. Codificare ogni variante con `if/else` o `switch` viola OCP e SRP. Strategy incapsula ogni algoritmo in una classe separata — si possono aggiungere nuove varianti senza toccare il codice esistente.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Strategy** | Interfaccia comune per tutti gli algoritmi della famiglia |
| **ConcreteStrategy** | Un algoritmo specifico |
| **Context** | Usa una Strategy; la delega al momento dell'esecuzione |

---

## Come funziona

```mermaid
classDiagram
    class SortingStrategy~T~ {
        <<interface>>
        +sort(List~T~ data) List~T~
        +getName() String
    }
    class BubbleSort {
        +sort(List data) List
        +getName() String
    }
    class QuickSort {
        +sort(List data) List
        +getName() String
    }
    class MergeSort {
        +sort(List data) List
        +getName() String
    }
    class DataProcessor {
        -strategy: SortingStrategy
        +setStrategy(SortingStrategy) void
        +process(List data) List
    }

    SortingStrategy <|.. BubbleSort
    SortingStrategy <|.. QuickSort
    SortingStrategy <|.. MergeSort
    DataProcessor --> SortingStrategy : usa
```

---

## Esempi di codice

### Sistema di pricing con strategie intercambiabili (Java)

```java
// Strategy: interfaccia di calcolo del prezzo
@FunctionalInterface
public interface PricingStrategy {
    /**
     * Calcola il prezzo finale.
     * @param basePrice  prezzo base del prodotto
     * @param quantity   quantità acquistata
     * @param customerId ID del cliente (per determinare tier, fidelity, ecc.)
     * @return prezzo finale
     */
    double calculate(double basePrice, int quantity, String customerId);
}

// ConcreteStrategy 1: prezzo pieno senza sconti
public class StandardPricing implements PricingStrategy {
    @Override
    public double calculate(double basePrice, int quantity, String customerId) {
        return basePrice * quantity;
    }
}

// ConcreteStrategy 2: sconto bulk per grandi quantità
public class BulkDiscountPricing implements PricingStrategy {
    private final int    minQuantity;   // soglia minima per lo sconto
    private final double discountRate;  // percentuale di sconto

    public BulkDiscountPricing(int minQuantity, double discountRate) {
        this.minQuantity  = minQuantity;
        this.discountRate = discountRate;
    }

    @Override
    public double calculate(double basePrice, int quantity, String customerId) {
        double total = basePrice * quantity;
        if (quantity >= minQuantity) {
            // Sconto applicato sull'intero ordine
            total = total * (1 - discountRate);
            System.out.printf("[BULK] Sconto %.0f%% applicato%n", discountRate * 100);
        }
        return total;
    }
}

// ConcreteStrategy 3: prezzo dinamico (surge pricing, come Uber/Airbnb)
public class DynamicPricing implements PricingStrategy {
    private final Supplier<Double> demandFactorSupplier;  // lambda: fattore di domanda corrente

    public DynamicPricing(Supplier<Double> demandFactorSupplier) {
        this.demandFactorSupplier = demandFactorSupplier;
    }

    @Override
    public double calculate(double basePrice, int quantity, String customerId) {
        double factor = demandFactorSupplier.get();  // es. 1.5 in peak hours
        System.out.printf("[DYNAMIC] Fattore domanda: %.2f%n", factor);
        return basePrice * quantity * factor;
    }
}

// ConcreteStrategy 4: pricing personalizzato per cliente premium
public class PremiumCustomerPricing implements PricingStrategy {
    private final Set<String> premiumCustomers;
    private final double      premiumDiscount;

    public PremiumCustomerPricing(Set<String> premiumCustomers, double discount) {
        this.premiumCustomers = premiumCustomers;
        this.premiumDiscount  = discount;
    }

    @Override
    public double calculate(double basePrice, int quantity, String customerId) {
        double total = basePrice * quantity;
        if (premiumCustomers.contains(customerId)) {
            total *= (1 - premiumDiscount);
            System.out.printf("[PREMIUM] Cliente %s: sconto %.0f%%%n",
                customerId, premiumDiscount * 100);
        }
        return total;
    }
}

// Context: ordine che usa la Strategy
public class OrderPricing {
    private PricingStrategy pricingStrategy;  // strategia corrente

    public OrderPricing(PricingStrategy strategy) {
        this.pricingStrategy = strategy;
    }

    // La strategia può essere cambiata a runtime
    public void setPricingStrategy(PricingStrategy strategy) {
        this.pricingStrategy = strategy;
    }

    public double calculateTotal(String productId, double basePrice,
                                  int quantity, String customerId) {
        double total = pricingStrategy.calculate(basePrice, quantity, customerId);
        System.out.printf("[ORDER] %s × %d → € %.2f%n", productId, quantity, total);
        return total;
    }
}

// Client: sceglie la strategia in base al contesto
public class CheckoutService {
    public static void main(String[] args) {
        // Strategia standard (lambda direttamente: Strategy è @FunctionalInterface)
        OrderPricing order = new OrderPricing(
            (basePrice, qty, cust) -> basePrice * qty
        );
        order.calculateTotal("LAPTOP-X1", 999.00, 1, "cust-001");

        // Cambio strategia a runtime: bulk discount
        order.setPricingStrategy(new BulkDiscountPricing(5, 0.15));
        order.calculateTotal("MOUSE-RGB", 49.99, 10, "cust-002"); // 10 >= 5 → -15%
        order.calculateTotal("MOUSE-RGB", 49.99, 3, "cust-002");  // 3 < 5 → no sconto

        // Dynamic pricing in peak hours
        order.setPricingStrategy(new DynamicPricing(() -> 1.8));  // domanda alta
        order.calculateTotal("HOTEL-ROOM", 120.00, 2, "cust-003");

        // Premium customer
        order.setPricingStrategy(new PremiumCustomerPricing(
            Set.of("cust-GOLD-001", "cust-GOLD-002"), 0.20
        ));
        order.calculateTotal("PHONE-PRO", 1200.00, 1, "cust-GOLD-001"); // -20%
        order.calculateTotal("PHONE-PRO", 1200.00, 1, "cust-001");       // nessuno sconto
    }
}
```

---

## Caso d'uso reale

**Contesto:** `java.util.Comparator` — la Strategy della JDK.  
`Collections.sort(list, comparator)` e `list.sort(comparator)` prendono una `Comparator<T>` che è esattamente una Strategy: l'algoritmo di confronto è intercambiabile senza modificare il sorting framework. In Java 8, ogni lambda `(a, b) -> a.compareTo(b)` è una Strategy. Analogamente, `Comparator.comparing().thenComparing()` compone strategie. Spring Security `AuthenticationStrategy`, Hibernate `IdentifierGenerationStrategy` sono altri esempi framework-level.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Strategy (classe)** | Type-safe; testabile; riusabile | Più classi |
| **Strategy (lambda)** | Conciso; meno boilerplate | Meno esplicito; non riusabile se complessa |
| **switch/if** | Zero classi extra | Violazione OCP; difficile da testare; non intercambiabile |
| **Template Method** | Variazione tramite ereditarietà | Accoppiamento forte; meno flessibile a runtime |

---

## Best practice

1. **Preferire `@FunctionalInterface`** per strategie semplici — una lambda è più concisa di una classe.
2. **Rendere la Strategy senza stato** (stateless) quando possibile: permette la condivisione dell'istanza.
3. **Non passare il Context alla Strategy** se si può evitare — aumenta l'accoppiamento.
4. **Usare Factory o Registry** per selezionare la Strategy dinamicamente (es. da configurazione o tipo utente).
5. **Testare ogni ConcreteStrategy isolatamente** — sono classi indipendenti con un contratto chiaro.

---

## Anti-pattern e errori comuni

1. **Strategy con stato condiviso:** se due client usano la stessa istanza di una Strategy con stato, le modifiche di uno influenzano l'altro.
2. **Troppe Strategy simili:** se differiscono per una sola costante, usare una Strategy parametrizzata invece di N classi.
3. **Client che conosce tutti i ConcreteStrategy:** il vantaggio del pattern si perde — usare una Factory.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 315–323
- `java.util.Comparator<T>` — Strategy in JDK
- Spring Security `AuthenticationManagerBuilder` — composizione di strategie di autenticazione

---

## Riepilogo

- Strategy definisce una famiglia di algoritmi intercambiabili
- Il Context delega l'esecuzione alla Strategy senza conoscerne i dettagli
- `Comparator<T>` è la Strategy più usata in Java
- Lambda e `@FunctionalInterface` rendono Strategy idiomatica in Java 8+
- Non usare switch/if quando le varianti crescono — Strategy rispetta OCP

---

## Domande di verifica

1. Qual è la differenza tra Strategy e State?
2. Perché `Comparator<T>` è un esempio di Strategy?
3. **(Scelta multipla)** `list.sort((a, b) -> a.getName().compareTo(b.getName()))` è un esempio di:
   - a) Template Method
   - b) Strategy ✓
   - c) Command
   - d) Visitor
4. Hai un sistema di compressione con tre algoritmi (ZIP, GZIP, LZ4). Progetta la gerarchia Strategy e un `Compressor` Context che seleziona l'algoritmo da un enum.

<details>
<summary>Risposte attese</summary>

1. State: l'oggetto cambia autonomamente il proprio comportamento quando lo stato interno varia — le transizioni sono interne. Il client non seleziona lo stato. Strategy: il client seleziona esplicitamente quale algoritmo usare; l'oggetto non cambia strategia da solo.
2. `Comparator<T>` definisce una sola famiglia di algoritmi (la logica di confronto tra due elementi), che può essere implementata in infiniti modi (per nome, età, salario, ordine inverso...). Il Context (`Collections.sort`, `List.sort`) non conosce l'implementazione concreta — usa solo `compare(a, b)`. È possibile sostituire il Comparator a runtime senza modificare l'algoritmo di sorting. Questa è esattamente la definizione di Strategy.
3. b)
4. `interface CompressionStrategy { byte[] compress(byte[] data); byte[] decompress(byte[] data); }` — `class ZipStrategy implements CompressionStrategy {...}` — `class GzipStrategy implements CompressionStrategy {...}` — `class Lz4Strategy implements CompressionStrategy {...}` — `enum CompressionType { ZIP, GZIP, LZ4 }` — `class Compressor { private final Map<CompressionType, CompressionStrategy> strategies = Map.of(ZIP, new ZipStrategy(), GZIP, new GzipStrategy(), LZ4, new Lz4Strategy()); public byte[] compress(byte[] data, CompressionType type) { return strategies.get(type).compress(data); } }`.

</details>
