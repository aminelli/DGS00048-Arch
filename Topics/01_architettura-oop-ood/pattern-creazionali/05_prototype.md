# Prototype

← [Builder](04_builder.md) | [Singleton →](06_singleton.md)

---

## Introduzione e motivazioni

**Scopo:** Specificare il tipo di oggetti da creare usando un'istanza prototipo, e creare nuovi oggetti copiando questo prototipo.

**Problema risolto:** In alcuni scenari, creare un oggetto da zero è costoso (richiede I/O, calcoli, inizializzazione complessa) o scomodo (la classe concreta dell'oggetto non è nota). Il Prototype permette di clonare un oggetto esistente, pagando solo il costo della copia.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Prototype** | Interfaccia con il metodo `clone()` |
| **ConcretePrototype** | Implementa `clone()`, copiando se stesso |
| **Client** | Crea nuovi oggetti chiamando `clone()` sul prototipo |

| Termine | Definizione |
|---------|-------------|
| **Shallow copy** | Copia solo i riferimenti agli oggetti annidati (non i loro valori) |
| **Deep copy** | Copia ricorsivamente tutti gli oggetti annidati — oggetti completamente indipendenti |
| **Prototype Registry** | Cache di prototipi denominati; il client li recupera per nome e li clona |

---

## Come funziona

```mermaid
classDiagram
    class Prototype {
        <<interface>>
        +clone() Prototype
    }
    class ConcretePrototype1 {
        -field1: String
        -nested: NestedObject
        +clone() Prototype
    }
    class ConcretePrototype2 {
        -field2: int
        +clone() Prototype
    }
    class PrototypeRegistry {
        -prototypes: Map~String, Prototype~
        +register(name, prototype)
        +create(name) Prototype
    }
    class Client {
        +makeClone(Prototype) Prototype
    }

    Prototype <|.. ConcretePrototype1
    Prototype <|.. ConcretePrototype2
    PrototypeRegistry --> Prototype : gestisce
    Client --> Prototype : clona
```

---

## Esempi di codice

### Scenario: editor grafico con forme duplicabili (Java)

```java
// Prototype interface
public interface Shape extends Cloneable {
    Shape clone();           // deep copy dell'oggetto
    void draw();
    void move(int dx, int dy);
}

// Classe helper per la posizione
public class Point {
    public int x, y;
    public Point(int x, int y) { this.x = x; this.y = y; }
    public Point copy() { return new Point(x, y); }  // copia esplicita
}

// ConcretePrototype: Rettangolo
public class Rectangle implements Shape {
    private Point topLeft;      // oggetto annidato — richiede deep copy
    private int width;
    private int height;
    private String color;

    public Rectangle(Point topLeft, int width, int height, String color) {
        this.topLeft = topLeft;
        this.width   = width;
        this.height  = height;
        this.color   = color;
    }

    // Deep copy: topLeft viene copiato, non condiviso
    @Override
    public Shape clone() {
        return new Rectangle(
            topLeft.copy(),   // deep copy dell'oggetto annidato
            width, height, color
        );
    }

    @Override
    public void move(int dx, int dy) {
        topLeft.x += dx;
        topLeft.y += dy;
    }

    @Override
    public void draw() {
        System.out.printf("Rectangle [%d,%d] %dx%d %s%n",
            topLeft.x, topLeft.y, width, height, color);
    }
}

// ConcretePrototype: Cerchio (deep copy semplice — Point è l'unico oggetto annidato)
public class Circle implements Shape {
    private Point center;
    private int radius;
    private String color;

    public Circle(Point center, int radius, String color) {
        this.center = center;
        this.radius = radius;
        this.color  = color;
    }

    @Override
    public Shape clone() {
        return new Circle(center.copy(), radius, color);
    }

    @Override
    public void move(int dx, int dy) { center.x += dx; center.y += dy; }

    @Override
    public void draw() {
        System.out.printf("Circle [%d,%d] r=%d %s%n", center.x, center.y, radius, color);
    }
}

// Prototype Registry: catalogo di forme preconfigurate
public class ShapeRegistry {
    private final Map<String, Shape> prototypes = new HashMap<>();

    public void register(String name, Shape shape) {
        prototypes.put(name, shape);
    }

    // Restituisce una copia fresca del prototipo registrato
    public Shape create(String name) {
        Shape proto = prototypes.get(name);
        if (proto == null) throw new IllegalArgumentException("Shape non trovata: " + name);
        return proto.clone();  // clone del prototipo, non il prototipo stesso
    }
}

// Uso: editor grafico
public class GraphicEditor {
    public static void main(String[] args) {
        // Inizializzazione del registry con forme "template"
        ShapeRegistry registry = new ShapeRegistry();
        registry.register("small-red-rect",
            new Rectangle(new Point(0,0), 50, 30, "red"));
        registry.register("large-blue-circle",
            new Circle(new Point(100,100), 80, "blue"));

        // Operazione "Duplicate" — clone economico
        Shape copy1 = registry.create("small-red-rect");
        copy1.move(200, 150);  // spostamento indipendente — non modifica il prototipo
        copy1.draw();          // Rectangle [200,150] 50x30 red

        Shape copy2 = registry.create("small-red-rect");
        copy2.move(10, 20);
        copy2.draw();          // Rectangle [10,20] 50x30 red

        // I due oggetti sono indipendenti: modifica di copy1 non tocca copy2
    }
}
```

### Serializzazione come deep copy (C#)

```csharp
// Tecnica alternativa per deep copy complessa in C#: serializzazione
using System.Text.Json;

public static class DeepCopyHelper
{
    // Deep copy generica tramite serializzazione JSON
    // Funziona con qualsiasi classe serializzabile
    public static T DeepCopy<T>(T obj)
    {
        var json = JsonSerializer.Serialize(obj);
        return JsonSerializer.Deserialize<T>(json)!;
    }
}

// Product con oggetti annidati complessi
public class DocumentTemplate
{
    public string Title     { get; set; } = "";
    public List<Section> Sections { get; set; } = new();
    public Metadata Meta    { get; set; } = new();

    // "Clone" tramite deep copy via serializzazione
    public DocumentTemplate Clone() => DeepCopyHelper.DeepCopy(this);
}

// Uso
var template = new DocumentTemplate { Title = "Template fattura", /* ... */ };
var fattura1  = template.Clone();
fattura1.Title = "Fattura 2024-001";   // non modifica il template
```

---

## Caso d'uso reale

**Contesto:** sistemi di gioco video (game engines).  
**Problema:** creare 1000 nemici identici con la stessa mesh 3D, texture, AI state machine — crearli da zero uno per uno sarebbe lento.  
**Soluzione:** si crea un "prefab" (prototipo) di ogni tipo di nemico, completamente inizializzato. Alla spawn di un nuovo nemico, si clona il prefab. Solo posizione e seed RNG vengono modificati dopo la clonazione. Unity Engine usa esattamente questo approccio con `Instantiate(prefab)`.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Prototype** | Clozione economica; indipendente dal tipo concreto | Implementare deep copy è complesso per grafici di oggetti profondi; problemi con riferimenti circolari |
| **Factory Method** | Più esplicito sulla costruzione | Richiede logica di inizializzazione ogni volta; nessun risparmio se l'init è costosa |
| **Serializzazione** | Deep copy universale | Lenta; non tutti gli oggetti sono serializzabili |
| **Copy constructor** | Esplicito e sicuro | Non polimorfico; il client deve conoscere il tipo concreto |

---

## Best practice

1. **Distinguere sempre shallow da deep copy:** il default di Java `Object.clone()` è shallow — è quasi sempre sbagliato usarlo direttamente senza override.
2. **Usare Prototype Registry** per gestire insiemi di prototipi pre-configurati accessibili per nome.
3. **Documentare la semantica di clone():** specificare esplicitamente se è shallow o deep, e quali campi vengono copiati o condivisi.
4. **Considerare la serializzazione come deep copy universale** per oggetti complessi in C# o con librerie come Jackson in Java.
5. **Attenzione ai riferimenti circolari:** la deep copy ricorsiva può andare in stack overflow su grafi di oggetti con cicli.

---

## Anti-pattern e errori comuni

1. **Shallow copy spacciata per deep copy:** i due "cloni" condividono oggetti annidati; la modifica di uno modifica l'altro — bug sottile.
2. **Dimenticare di aggiornare `clone()` dopo l'aggiunta di nuovi campi:** il clone perde i nuovi dati.
3. **Clonare oggetti con stato non clonabile** (thread, connessioni DB, file handle) — produce oggetti inutilizzabili.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 117–126
- *Effective Java* — Joshua Bloch, Item 13: "Override clone judiciously"
- *Unity Manual* — `Object.Instantiate` (esempio reale di Prototype in game engine)

---

## Riepilogo

- Prototype crea nuovi oggetti copiando un prototipo esistente invece di costruirli da zero
- Utile quando la creazione è costosa o quando la classe concreta non è nota
- Shallow copy: solo riferimenti. Deep copy: oggetti completamente indipendenti
- Prototype Registry: cache di prototipi denominati per accesso rapido
- La deep copy corretta è più difficile da implementare del clone superficiale

---

## Domande di verifica

1. Qual è la differenza tra shallow copy e deep copy? Fai un esempio.
2. Quando è preferibile usare Prototype rispetto a Factory Method?
3. **(Scelta multipla)** In Java, `Object.clone()` esegue di default:
   - a) Deep copy
   - b) Shallow copy ✓
   - c) Copia per serializzazione
   - d) Nessuna copia — restituisce l'oggetto stesso
4. Un oggetto `Order` ha un `List<OrderItem>`. Implementa un metodo `clone()` che garantisca deep copy.

<details>
<summary>Risposte attese</summary>

1. Shallow copy: copia i valori primitivi e i *riferimenti* agli oggetti. Se `A` ha un campo `List<X>`, la shallow copy di `A` condivide la stessa lista. Deep copy: crea nuove istanze di tutti gli oggetti annidati. Modificare la lista nella copia non tocca l'originale.
2. Prototype è preferibile quando: (a) la creazione è costosa e il costo della copia è minore; (b) il tipo concreto non è noto a compile-time; (c) si vuole partire da uno stato pre-configurato.
3. b)
4. `public Order clone() { Order copy = new Order(this.id, this.customerId); copy.items = new ArrayList<>(); for (OrderItem item : this.items) { copy.items.add(item.clone()); } return copy; }` — ogni `OrderItem` deve a sua volta implementare `clone()` per garantire la deep copy ricorsiva.

</details>
