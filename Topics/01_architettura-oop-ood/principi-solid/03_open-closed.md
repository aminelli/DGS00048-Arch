# Open/Closed Principle (OCP)

← [SRP](02_single-responsibility.md) | [LSP →](04_liskov-substitution.md)

---

## Introduzione e motivazioni

**Definizione:** *"Le entità software (classi, moduli, funzioni) devono essere aperte all'estensione ma chiuse alla modifica."* — Bertrand Meyer (1988), ripreso da Robert C. Martin

Il problema che OCP risolve è il **change-cascade**: ogni volta che si aggiunge una nuova variante di comportamento, si modifica codice esistente già testato e funzionante, rischiando regressioni. Un sistema che rispetta OCP permette di aggiungere nuove funzionalità **senza toccare il codice già scritto**, ma solo aggiungendo nuovo codice.

Il meccanismo è la **dipendenza da astrazioni**: il componente di alto livello dipende da un'interfaccia/classe astratta; le varianti di comportamento sono implementazioni di quella astrazione.

---

## Concetti chiave

| Termine | Definizione |
|---------|-------------|
| **Aperto all'estensione** | Il comportamento della classe può essere arricchito aggiungendo nuove implementazioni |
| **Chiuso alla modifica** | Il codice sorgente della classe non viene modificato quando si aggiunge una nuova estensione |
| **Astrazione** | Interfaccia o classe astratta che stabilisce il contratto; il codice di alto livello dipende da essa, non dalle implementazioni concrete |
| **Polimorfismo** | Meccanismo OOP che permette al codice client di invocare il comportamento corretto senza conoscere il tipo concreto |

---

## Come funziona

```mermaid
classDiagram
    class Shape {
        <<interface>>
        +area() double
    }
    class Circle {
        -radius: double
        +area() double
    }
    class Rectangle {
        -width: double
        -height: double
        +area() double
    }
    class Triangle {
        -base: double
        -height: double
        +area() double
    }
    class AreaCalculator {
        +totalArea(shapes: List~Shape~) double
    }

    Shape <|.. Circle
    Shape <|.. Rectangle
    Shape <|.. Triangle
    AreaCalculator --> Shape : dipende dall'astrazione

    note for AreaCalculator "✅ Aperto a nuove Shape -   Chiuso alla modifica"
    note for Triangle "✅ Nuova shape aggiunta\n   senza modificare AreaCalculator"
```

---

## Esempi di codice

### Violazione di OCP

```java
// ❌ Ogni nuova forma richiede di modificare AreaCalculator
public class AreaCalculator {
    public double totalArea(List<Object> shapes) {
        double total = 0;
        for (Object shape : shapes) {
            if (shape instanceof Circle) {
                Circle c = (Circle) shape;
                total += Math.PI * c.getRadius() * c.getRadius();
            } else if (shape instanceof Rectangle) {
                Rectangle r = (Rectangle) shape;
                total += r.getWidth() * r.getHeight();
            }
            // ❌ Aggiungere Triangle richiede modificare questo metodo
        }
        return total;
    }
}
```

### Applicazione corretta di OCP

```java
// ✅ Astrazione: ogni Shape sa calcolare la propria area
public interface Shape {
    double area();
}

// ✅ Ogni implementazione è isolata e indipendente
public class Circle implements Shape {
    private final double radius;

    public Circle(double radius) { this.radius = radius; }

    @Override
    public double area() {
        return Math.PI * radius * radius;
    }
}

public class Rectangle implements Shape {
    private final double width;
    private final double height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    @Override
    public double area() {
        return width * height;
    }
}

// ✅ Nuova shape aggiunta SENZA modificare AreaCalculator
public class Triangle implements Shape {
    private final double base;
    private final double height;

    public Triangle(double base, double height) {
        this.base = base;
        this.height = height;
    }

    @Override
    public double area() {
        return 0.5 * base * height;
    }
}

// ✅ AreaCalculator è chiuso alla modifica, aperto all'estensione
public class AreaCalculator {
    // Questo metodo non cambia mai, indipendentemente da quante Shape si aggiungono
    public double totalArea(List<Shape> shapes) {
        return shapes.stream()
                     .mapToDouble(Shape::area)
                     .sum();
    }
}
```

### OCP con Strategy Pattern — esempio C#

```csharp
// ✅ OCP applicato a un sistema di sconti tramite Strategy Pattern
public interface IDiscountStrategy
{
    decimal ApplyDiscount(decimal price);
}

public class NoDiscount : IDiscountStrategy
{
    public decimal ApplyDiscount(decimal price) => price;
}

public class PercentageDiscount : IDiscountStrategy
{
    private readonly decimal _percentage;
    public PercentageDiscount(decimal percentage) { _percentage = percentage; }

    public decimal ApplyDiscount(decimal price) => price * (1 - _percentage / 100);
}

// Nuova strategia aggiunta senza modificare OrderService
public class BuyOneGetOneDiscount : IDiscountStrategy
{
    public decimal ApplyDiscount(decimal price) => price / 2;
}

// OrderService è chiuso alla modifica
public class OrderService
{
    private readonly IDiscountStrategy _discountStrategy;

    public OrderService(IDiscountStrategy discountStrategy)
    {
        _discountStrategy = discountStrategy;  // iniettato, non istanziato
    }

    public decimal CalculateTotal(decimal basePrice)
    {
        return _discountStrategy.ApplyDiscount(basePrice);
    }
}
```

---

## Caso d'uso reale

**Contesto:** sistema di pagamenti di Stripe.  
**Problema:** il sistema doveva supportare nuovi metodi di pagamento (carta, SEPA, PayPal, Apple Pay, criptovalute) senza modificare il core del processore di transazioni.  
**Soluzione:** OCP tramite interfaccia `PaymentMethod` con metodo `processPayment()`. Ogni nuovo provider implementa l'interfaccia. Il `PaymentProcessor` (core) non viene mai modificato; vengono solo aggiunte nuove implementazioni. Questo permette a Stripe di aggiungere ~10 nuovi metodi di pagamento all'anno senza regressioni nel core.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **OCP con interfacce/polimorfismo** | Estendibile senza modifiche; testabile per sostituzione | Richiede progettazione anticipata delle astrazioni |
| **if/switch sulle varianti** | Semplice da scrivere inizialmente | Viola OCP; ogni variante richiede modifica; impossibile da estendere dall'esterno |
| **Decoratori** | Estensione componibile a runtime | Più complesso; adatto per comportamenti trasversali (logging, caching) |
| **Plugin architecture** | Massima apertura all'estensione esterna | Complessità elevata; adatto a framework e piattaforme |

---

## Best practice

1. **Stabilisci l'astrazione giusta:** il punto di variazione deve essere identificato prima di astrarlo. Non astrarre tutto preventivamente (YAGNI — You Ain't Gonna Need It).
2. **Usa il Pattern Strategy per algoritmi intercambiabili:** è l'implementazione diretta di OCP per comportamenti variabili.
3. **Usa il Pattern Template Method per varianti di scheletro fisso:** il "come" varia, ma la sequenza dei passi è stabile.
4. **Applica OCP solo dove ci sono variazioni reali:** astrarre un comportamento che non cambierà mai è over-engineering.
5. **Testa ogni implementazione concreta in isolamento:** una delle garanzie di OCP è che ogni nuova implementazione è testabile indipendentemente senza toccare i test esistenti.

---

## Anti-pattern e errori comuni

1. **Astrazione prematura:** creare interfacce per tutto senza che ci sia una ragione reale di estensione. Risultato: codice verboso senza benefici.
2. **OCP violato con `instanceof` o pattern `switch`/`match`:** ogni `instanceof` è un segnale che il polimorfismo non è stato applicato.
3. **Interfacce "dio":** creare un'unica interfaccia con 15 metodi per coprire tutti i casi d'uso possibili. Il risultato è che le implementazioni devono implementare metodi che non usano (viola anche ISP).

---

## Riferimenti

- Meyer, B. — *Object-Oriented Software Construction* (1988): introduzione originale del principio
- *Agile Software Development, Principles, Patterns, and Practices* — Robert C. Martin, cap. 9
- *Design Patterns: Elements of Reusable Object-Oriented Software* — GoF, Pattern Strategy e Template Method

---

## Riepilogo

- OCP: aperto all'estensione, chiuso alla modifica
- Il meccanismo è la dipendenza da astrazioni (interfacce/classi astratte)
- Le varianti di comportamento sono implementazioni concrete dell'astrazione
- Il codice client dipende dall'astrazione, non dalle implementazioni
- Strategy e Template Method sono le implementazioni GoF di OCP
- Non astrarre preventivamente: OCP si applica dove ci sono variazioni reali

---

## Domande di verifica

1. Cosa significa che un modulo è "chiuso alla modifica"?
2. Un sistema ha un metodo `renderReport(type: String)` con un `switch` su `"PDF"`, `"EXCEL"`, `"HTML"`. Viola OCP? Come lo risolveresti?
3. **(Scelta multipla)** Quale pattern GoF è la realizzazione più diretta di OCP per algoritmi intercambiabili?
   - a) Singleton
   - b) Strategy ✓
   - c) Facade
   - d) Observer
4. OCP e YAGNI sembrano in contraddizione. Come li riconcilieresti nella pratica?

<details>
<summary>Risposte attese</summary>

1. Significa che il codice sorgente di quel modulo non deve essere modificato quando si aggiunge una nuova funzionalità. Le modifiche avvengono aggiungendo nuovo codice (nuove implementazioni), non cambiando quello esistente.
2. Sì, viola OCP: aggiungere `"CSV"` richiede modificare il metodo. Soluzione: interfaccia `ReportRenderer` con metodo `render(data)`; implementazioni `PdfReportRenderer`, `ExcelReportRenderer`, `HtmlReportRenderer`. Il metodo `renderReport` riceve un `ReportRenderer` iniettato.
3. b) Strategy
4. La riconciliazione avviene identificando i *punti di variazione reali*: si astrae solo ciò che varia già o che ha alta probabilità di variare (basandosi su requisiti concreti, non su speculazioni). YAGNI dice di non astrarre speculativamente; OCP dice di astrarre i punti di variazione noti.

</details>
