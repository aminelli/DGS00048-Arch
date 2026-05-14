# Composite

← [Bridge](03_bridge.md) | [Decorator →](05_decorator.md)

---

## Introduzione e motivazioni

**Scopo:** Comporre oggetti in strutture ad albero per rappresentare gerarchie parte-tutto. Composite permette ai client di trattare uniformemente oggetti singoli e composizioni di oggetti.

**Problema risolto:** Un client deve operare su elementi semplici (foglie) e su contenitori di elementi (nodi compositi) in modo uniforme, senza dover distinguere i due casi con `if (element instanceof Leaf)`.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Component** | Interfaccia comune per foglie e compositi |
| **Leaf** | Elemento senza figli; implementa il comportamento di base |
| **Composite** | Elemento con figli; delega alle operazioni ai figli; aggiunge/rimuove figli |
| **Client** | Lavora con Component — non distingue Leaf da Composite |

---

## Come funziona

```mermaid
classDiagram
    class FileSystemNode {
        <<interface>>
        +getName() String
        +getSize() long
        +print(indent) void
    }
    class File {
        -name: String
        -size: long
        +getName() String
        +getSize() long
        +print(indent) void
    }
    class Directory {
        -name: String
        -children: List~FileSystemNode~
        +getName() String
        +getSize() long
        +print(indent) void
        +add(FileSystemNode) void
        +remove(FileSystemNode) void
    }

    FileSystemNode <|.. File
    FileSystemNode <|.. Directory
    Directory o--> "0..*" FileSystemNode : children
```

---

## Esempi di codice

### Scenario: filesystem gerarchico (Java)

```java
// Component: interfaccia comune per file e directory
public interface FileSystemNode {
    String getName();
    long getSize();           // ricorsiva nei compositi
    void print(String indent);
}

// Leaf: file senza figli
public class File implements FileSystemNode {
    private final String name;
    private final long   size; // in bytes

    public File(String name, long size) {
        this.name = name;
        this.size = size;
    }

    @Override public String getName() { return name; }
    @Override public long   getSize() { return size; }

    @Override
    public void print(String indent) {
        System.out.printf("%s📄 %s (%d bytes)%n", indent, name, size);
    }
}

// Composite: directory che può contenere file o altre directory
public class Directory implements FileSystemNode {
    private final String name;
    private final List<FileSystemNode> children = new ArrayList<>();

    public Directory(String name) { this.name = name; }

    // Gestione figli
    public void add(FileSystemNode node)    { children.add(node); }
    public void remove(FileSystemNode node) { children.remove(node); }

    @Override public String getName() { return name; }

    // Dimensione ricorsiva: somma di tutti i figli
    @Override
    public long getSize() {
        return children.stream()
            .mapToLong(FileSystemNode::getSize)
            .sum();
    }

    // Stampa gerarchica: ogni livello aumenta l'indent
    @Override
    public void print(String indent) {
        System.out.printf("%s📁 %s/ (%d bytes)%n", indent, name, getSize());
        for (FileSystemNode child : children) {
            child.print(indent + "  "); // ricorsione — funziona su qualsiasi profondità
        }
    }
}

// Client: opera su FileSystemNode senza distinguere File da Directory
public class DiskAnalyzer {
    // Conta tutti i file (foglie) ricorsivamente
    public int countFiles(FileSystemNode node) {
        if (node instanceof File) return 1;  // foglia: conta 1
        // composito: somma dei conti dei figli
        return ((Directory) node).getChildren().stream()
            .mapToInt(this::countFiles)
            .sum();
    }

    // Trova tutti i file più grandi di una soglia — indipendentemente dalla profondità
    public List<FileSystemNode> findLargerThan(FileSystemNode node, long threshold) {
        List<FileSystemNode> result = new ArrayList<>();
        if (node.getSize() > threshold && node instanceof File) {
            result.add(node);
        }
        if (node instanceof Directory dir) {
            for (FileSystemNode child : dir.getChildren()) {
                result.addAll(findLargerThan(child, threshold));
            }
        }
        return result;
    }

    public static void main(String[] args) {
        // Costruzione della struttura ad albero
        Directory root = new Directory("root");
        Directory src  = new Directory("src");
        Directory test = new Directory("test");

        src.add(new File("Main.java",       2048));
        src.add(new File("Service.java",    4096));
        src.add(new File("Repository.java", 1024));

        test.add(new File("ServiceTest.java", 3072));

        Directory resources = new Directory("resources");
        resources.add(new File("app.properties", 512));
        resources.add(new File("logback.xml",     256));

        root.add(src);
        root.add(test);
        root.add(resources);
        root.add(new File("pom.xml", 8192));

        // Stampa ricorsiva — funziona su tutta la gerarchia
        root.print("");

        // Il client usa la stessa operazione su nodi diversi
        System.out.println("\nDimensione /src: " + src.getSize() + " bytes");
        System.out.println("Dimensione totale: " + root.getSize() + " bytes");
    }
}
```

### Composite per menu UI (C#)

```csharp
// Component
public interface IMenuComponent
{
    string Name { get; }
    void Render(int depth = 0);
    decimal? Price { get; }  // null per i menù (non hanno prezzo diretto)
}

// Leaf: voce di menu finale
public record MenuItem(string Name, string Description, decimal Price)
    : IMenuComponent
{
    decimal? IMenuComponent.Price => Price;

    public void Render(int depth = 0)
    {
        var indent = new string(' ', depth * 2);
        Console.WriteLine($"{indent}• {Name} - {Price:C} ({Description})");
    }
}

// Composite: sottomenu che contiene voci o altri sottomenu
public class SubMenu : IMenuComponent
{
    private readonly List<IMenuComponent> _items = new();
    public string Name { get; }
    public decimal? Price => null;  // i menu non hanno prezzo diretto

    public SubMenu(string name) => Name = name;

    public void Add(IMenuComponent item) => _items.Add(item);

    public void Render(int depth = 0)
    {
        var indent = new string(' ', depth * 2);
        Console.WriteLine($"{indent}▼ {Name}");
        foreach (var item in _items)
            item.Render(depth + 1);
    }
}
```

---

## Caso d'uso reale

**Contesto:** DOM HTML e `java.awt.Component`.  
Il Document Object Model (DOM) è Composite: `Document`, `Element`, `TextNode` implementano tutti l'interfaccia `Node`. JavaScript opera su `Node` senza distinguere tra nodi foglia e nodi con figli. `element.childNodes` restituisce altri `Node`. `element.textContent` ricorsivamente concatena il testo di tutta la gerarchia — tipica operazione Composite.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Composite** | Client uniforme su gerarchie qualsiasi; OCP (aggiungere foglie/compositi) | Il tipo del nodo non è chiaro a compile-time; difficile limitare alcune operazioni alle foglie |
| **`instanceof` + cast** | Esplicito | Viola OCP; fragile a nuovi tipi |
| **Visitor** | Aggiunge operazioni senza modificare la gerarchia | Più complesso; rende difficile aggiungere nuovi tipi |

---

## Best practice

1. **Rendere l'interfaccia Component il più uniforme possibile:** le operazioni di gestione figli (`add`, `remove`, `getChildren`) possono vivere nel Component con implementazione di default (no-op) nelle foglie, o nel solo Composite.
2. **Considerare se le foglie devono supportare le operazioni sui figli:** in GoF esistono due varianti; la scelta dipende dalla trasparenza vs. sicurezza.
3. **Usare Composite con Iterator o Visitor per operazioni complesse** sull'intera struttura.
4. **Attenzione alle strutture circolari:** un nodo non deve essere proprio discendente — prevenire a runtime.
5. **Usare per gerarchie naturalmente ricorsive:** filesystem, organigrammi, menu UI, AST (Abstract Syntax Tree), BOM (Bill of Materials).

---

## Anti-pattern e errori comuni

1. **Aggiungere operazioni specifiche alle foglie nell'interfaccia Component:** gonfia l'interfaccia con metodi che solo i compositi implementano; le foglie lanciano `UnsupportedOperationException`.
2. **Composite con figli eterogenei incompatibili:** aggiungere sottotipi di foglie con operazioni incompatibili spezza l'uniformità.
3. **Non gestire la profondità massima:** strutture molto profonde causano stack overflow nella ricorsione.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 163–173
- DOM Level 3 Core Specification (W3C) — `org.w3c.dom.Node`
- `java.awt.Component` / `java.awt.Container` — esempi reali Swing

---

## Riepilogo

- Composite organizza oggetti in alberi parte-tutto con interfaccia uniforme
- Partecipanti: Component (interfaccia), Leaf (foglia), Composite (nodo con figli)
- Il client tratta foglie e compositi in modo identico — nessun `instanceof`
- Operazioni ricorsive (getSize, print, render) sono il punto di forza
- Esempi ovunque: DOM, filesystem, menu UI, organigrammi

---

## Domande di verifica

1. Perché Composite permette di eliminare i controlli `instanceof` nel client?
2. Quali sono le due varianti di Composite in GoF riguardo al posizionamento dei metodi per gestire i figli?
3. **(Scelta multipla)** Il DOM HTML è un esempio di:
   - a) Decorator
   - b) Composite ✓
   - c) Flyweight
   - d) Chain of Responsibility
4. Implementa uno schema Composite per un sistema di calcolo del prezzo di un ordine con: `SingleItem` (prodotto singolo con prezzo) e `Bundle` (insieme di item con sconto percentuale).

<details>
<summary>Risposte attese</summary>

1. Perché foglie e compositi implementano la stessa interfaccia Component. Il client chiama `component.getSize()` o `component.print()` senza sapere se sta operando su una foglia o su un intero sottoalbero. L'operazione è polimorfica.
2. (a) **Transparency variant**: i metodi `add/remove/getChildren` sono nell'interfaccia Component; le foglie li implementano come no-op o lancia eccezione → il client è uniforme ma perde type safety. (b) **Safety variant**: i metodi di gestione figli sono solo nel Composite → maggiore type safety, ma il client deve fare cast quando vuole aggiungere figli.
3. b)
4. `interface PriceComponent { double getPrice(); }` — `class SingleItem implements PriceComponent { private final double price; public double getPrice() { return price; } }` — `class Bundle implements PriceComponent { private final List<PriceComponent> items = new ArrayList<>(); private final double discountPct; public void add(PriceComponent c) { items.add(c); } public double getPrice() { double total = items.stream().mapToDouble(PriceComponent::getPrice).sum(); return total * (1 - discountPct / 100); } }`.

</details>
