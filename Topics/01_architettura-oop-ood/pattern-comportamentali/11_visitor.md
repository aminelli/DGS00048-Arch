# Visitor

← [Template Method](10_template-method.md) | [Pattern Concorrenza — Introduzione →](../pattern-concorrenza/01_introduzione.md)

---

## Introduzione e motivazioni

**Scopo:** Rappresentare un'operazione da eseguire sugli elementi di una struttura ad oggetti. Visitor permette di definire nuove operazioni senza modificare le classi degli elementi su cui opera.

**Problema risolto:** Una struttura ad oggetti stabile (es. AST di un compilatore, documento XML, file system) deve supportare operazioni diverse: stampa, serializzazione, ottimizzazione, validazione. Aggiungere ogni operazione direttamente alle classi della struttura viola OCP. Visitor esternalizza le operazioni: si aggiunge un nuovo Visitor senza toccare la struttura.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Visitor** | Interfaccia con un metodo `visit()` per ogni tipo concreto della struttura |
| **ConcreteVisitor** | Implementa un'operazione su tutti i tipi della struttura |
| **Element** | Interfaccia con `accept(Visitor)` |
| **ConcreteElement** | Chiama `visitor.visit(this)` — double dispatch |
| **ObjectStructure** | Struttura che contiene gli Element; permette l'iterazione per i Visitor |

---

## Come funziona — Double Dispatch

```mermaid
sequenceDiagram
    participant Client
    participant OS as ObjectStructure
    participant V as XmlExportVisitor
    participant E1 as ProductElement
    participant E2 as CategoryElement

    Client->>V: new XmlExportVisitor()
    Client->>OS: accept(visitor)
    OS->>E1: accept(visitor)
    E1->>V: visit(this: ProductElement)
    V->>V: genera XML prodotto
    OS->>E2: accept(visitor)
    E2->>V: visit(this: CategoryElement)
    V->>V: genera XML categoria

    Note over E1,V: Double Dispatch:\n1. accept() seleziona l'elemento\n2. visit() seleziona l'operazione
```

---

## Esempi di codice

### AST (Abstract Syntax Tree) con più Visitor (Java)

```java
// *** Gerarchia Element: struttura stabile dell'AST ***

public interface AstNode {
    // Accept: meccanismo di double dispatch
    <R> R accept(AstVisitor<R> visitor);
}

// Nodi concreti dell'AST
public record NumberNode(double value) implements AstNode {
    @Override
    public <R> R accept(AstVisitor<R> visitor) {
        return visitor.visitNumber(this);  // dispatch al metodo specifico
    }
}

public record BinaryOpNode(AstNode left, String operator, AstNode right) implements AstNode {
    @Override
    public <R> R accept(AstVisitor<R> visitor) {
        return visitor.visitBinaryOp(this);
    }
}

public record UnaryOpNode(String operator, AstNode operand) implements AstNode {
    @Override
    public <R> R accept(AstVisitor<R> visitor) {
        return visitor.visitUnaryOp(this);
    }
}

public record VariableNode(String name) implements AstNode {
    @Override
    public <R> R accept(AstVisitor<R> visitor) {
        return visitor.visitVariable(this);
    }
}

// *** Interfaccia Visitor generica (tipo R = tipo del risultato) ***
public interface AstVisitor<R> {
    R visitNumber(NumberNode node);
    R visitBinaryOp(BinaryOpNode node);
    R visitUnaryOp(UnaryOpNode node);
    R visitVariable(VariableNode node);
}

// *** ConcreteVisitor 1: valutazione dell'AST ***
// Nessuna modifica all'AST — aggiunta come Visitor separato
public class EvaluatorVisitor implements AstVisitor<Double> {
    private final Map<String, Double> variables;

    public EvaluatorVisitor(Map<String, Double> variables) {
        this.variables = variables;
    }

    @Override
    public Double visitNumber(NumberNode node) {
        return node.value();
    }

    @Override
    public Double visitBinaryOp(BinaryOpNode node) {
        double left  = node.left().accept(this);   // ricorsione tramite accept
        double right = node.right().accept(this);
        return switch (node.operator()) {
            case "+" -> left + right;
            case "-" -> left - right;
            case "*" -> left * right;
            case "/" -> {
                if (right == 0) throw new ArithmeticException("Divisione per zero");
                yield left / right;
            }
            default -> throw new IllegalArgumentException("Operatore sconosciuto: " + node.operator());
        };
    }

    @Override
    public Double visitUnaryOp(UnaryOpNode node) {
        double operand = node.operand().accept(this);
        return node.operator().equals("-") ? -operand : operand;
    }

    @Override
    public Double visitVariable(VariableNode node) {
        if (!variables.containsKey(node.name()))
            throw new IllegalArgumentException("Variabile non definita: " + node.name());
        return variables.get(node.name());
    }
}

// *** ConcreteVisitor 2: pretty printer (senza modificare i nodi AST) ***
public class PrettyPrintVisitor implements AstVisitor<String> {
    @Override
    public String visitNumber(NumberNode node) {
        return node.value() % 1 == 0
            ? String.valueOf((long) node.value())
            : String.valueOf(node.value());
    }

    @Override
    public String visitBinaryOp(BinaryOpNode node) {
        return "(" + node.left().accept(this) + " " + node.operator() + " " + node.right().accept(this) + ")";
    }

    @Override
    public String visitUnaryOp(UnaryOpNode node) {
        return node.operator() + node.operand().accept(this);
    }

    @Override
    public String visitVariable(VariableNode node) {
        return node.name();
    }
}

// *** ConcreteVisitor 3: conta nodi dell'AST (analisi strutturale) ***
public class NodeCountVisitor implements AstVisitor<Integer> {
    @Override
    public Integer visitNumber(NumberNode node)   { return 1; }
    @Override
    public Integer visitVariable(VariableNode node) { return 1; }
    @Override
    public Integer visitUnaryOp(UnaryOpNode node) {
        return 1 + node.operand().accept(this);
    }
    @Override
    public Integer visitBinaryOp(BinaryOpNode node) {
        return 1 + node.left().accept(this) + node.right().accept(this);
    }
}

// Client: stessa struttura AST, tre Visitor diversi
public class ExpressionEngine {
    public static void main(String[] args) {
        // Costruzione AST per: (x + 2) * (y - 1)
        AstNode ast = new BinaryOpNode(
            new BinaryOpNode(new VariableNode("x"), "+", new NumberNode(2)),
            "*",
            new BinaryOpNode(new VariableNode("y"), "-", new NumberNode(1))
        );

        // Visitor 1: stampa l'espressione
        PrettyPrintVisitor printer = new PrettyPrintVisitor();
        System.out.println("Espressione: " + ast.accept(printer));

        // Visitor 2: valutazione con x=3, y=5
        EvaluatorVisitor eval = new EvaluatorVisitor(Map.of("x", 3.0, "y", 5.0));
        System.out.println("Risultato (x=3, y=5): " + ast.accept(eval));  // (3+2)*(5-1) = 20

        // Visitor 3: conta i nodi
        NodeCountVisitor counter = new NodeCountVisitor();
        System.out.println("Nodi nell'AST: " + ast.accept(counter));  // 7 nodi
    }
}
```

---

## Caso d'uso reale

**Contesto:** Compilatori e analisi statica del codice.  
I compilatori moderni (GCC, LLVM, javac) rappresentano il programma come un AST e usano una serie di Visitor per: parsing, semantic analysis, type checking, ottimizzazione, code generation. PMD e Checkstyle in Java attraversano l'AST del sorgente con Visitor per rilevare violazioni di stile e bug. `javax.xml.xpath.XPath` usa il Visitor pattern per attraversare i nodi del DOM XML.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Visitor** | Aggiunta di operazioni senza modificare la struttura; OCP | Aggiungere un nuovo tipo di nodo richiede modifica a tutti i Visitor |
| **Instanceof + cast** | Semplice; nessuna gerarchia Visitor | Violazione OCP; codice sparso; errori a runtime |
| **Metodi virtuali** | Dispatch automatico | L'operazione è incapsulata nel nodo — violazione SRP |
| **Pattern Matching (Java 21+)** | Sealed classes + switch — simile al Visitor senza boilerplate | Disponibile solo da Java 17+ con sealed classes |

---

## Best practice

1. **Usare Visitor quando la struttura è stabile ma le operazioni variano** — se i tipi cambiano frequentemente, Visitor è costoso.
2. **Preferire Visitor generici** (con tipo di ritorno parametrizzato `<R>`) per evitare effetti collaterali.
3. **Documentare il double dispatch:** non è intuitivo — un commento che spiega `accept(visitor)` → `visitor.visit(this)` è essenziale.
4. **Valutare Java 21 sealed classes + pattern matching** come alternativa moderna a Visitor per strutture chiuse.
5. **Non usare Visitor per attraversamenti semplici** — spesso Iterator è più leggibile.

---

## Anti-pattern e errori comuni

1. **Visitor con stato mutabile condiviso:** se il Visitor mantiene stato tra `visit()` diverse, non è riutilizzabile.
2. **Aggiungere un nuovo tipo di nodo:** rompe tutti i Visitor esistenti — il contrario di OCP sul lato degli elementi.
3. **Double dispatch implicito:** usare `instanceof` dentro `visit()` — nega il vantaggio del double dispatch.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 331–344
- PMD/Checkstyle — analisi AST Java tramite Visitor
- Java 21 sealed classes + pattern matching — alternativa moderna

---

## Riepilogo

- Visitor esternalizza operazioni da una struttura ad oggetti stabile
- Double dispatch: `element.accept(visitor)` → `visitor.visit(element)` — seleziona sia il tipo dell'elemento che l'operazione
- OCP per le operazioni: si aggiungono nuovi Visitor senza toccare la struttura
- Costo: aggiungere un nuovo tipo di nodo richiede la modifica di ogni Visitor
- Compilatori e analizzatori statici sono i casi d'uso reali più importanti

---

## Domande di verifica

1. Cos'è il "double dispatch" e perché è necessario nel pattern Visitor?
2. Qual è il trade-off fondamentale del pattern Visitor?
3. **(Scelta multipla)** PMD che analizza l'AST del codice Java per trovare violazioni è un esempio di:
   - a) Iterator
   - b) Composite
   - c) Visitor ✓
   - d) Template Method
4. Aggiungi un `TypeCheckingVisitor` alla gerarchia AST dell'esempio. Quali metodi deve implementare e che tipo di risultato restituisce?

<details>
<summary>Risposte attese</summary>

1. Quando si chiama `visitor.visit(element)`, Java usa il tipo statico del parametro — se tutti gli elementi implementano `AstNode`, viene sempre chiamato `visit(AstNode)`. Double dispatch risolve questo: (1) `element.accept(visitor)` — primo dispatch: seleziona il metodo `accept` in base al tipo concreto dell'elemento; (2) dentro `accept`, `visitor.visit(this)` — secondo dispatch: `this` ha il tipo concreto, quindi viene selezionato il metodo `visit(NumberNode)`, `visit(BinaryOpNode)`, ecc. Due dispatch polimorfici per selezionare sia il tipo dell'elemento che l'operazione.
2. Trade-off: Visitor rispetta OCP per le *operazioni* (si aggiungono nuovi Visitor senza modificare la struttura) ma viola OCP per i *tipi* (aggiungere un nuovo tipo di nodo all'AST richiede modificare tutti i Visitor esistenti). È ideale quando la struttura è stabile e le operazioni variano; inadatto quando la struttura evolve frequentemente.
3. c)
4. `TypeCheckingVisitor implements AstVisitor<Type>` dove `Type` è un enum `{NUMBER, BOOLEAN, STRING, UNKNOWN}`. `visitNumber(n)` → `Type.NUMBER`. `visitVariable(v)` → cerca nel symbol table il tipo della variabile. `visitBinaryOp(op)` → visita sinistra e destra, verifica che i tipi siano compatibili con l'operatore (es. `+` richiede entrambi NUMBER, restituisce NUMBER). `visitUnaryOp(op)` → visita l'operando, verifica che `-` sia applicato a NUMBER. Restituisce `UNKNOWN` e registra un errore se i tipi sono incompatibili.

</details>
