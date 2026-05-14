# Iterator

← [Command](03_command.md) | [Mediator →](05_mediator.md)

---

## Introduzione e motivazioni

**Scopo:** Fornire un modo per accedere sequenzialmente agli elementi di un aggregato senza esporre la sua rappresentazione interna.

**Problema risolto:** Se il client deve attraversare una struttura dati (lista, albero, grafo, file system), accoppiarlo all'implementazione concreta rende il codice fragile e non riusabile. Iterator separa il meccanismo di attraversamento dalla struttura.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Iterator** | Interfaccia con `hasNext()`, `next()`, opzionalmente `remove()` |
| **ConcreteIterator** | Mantiene la posizione corrente nell'aggregato |
| **Aggregate** | Interfaccia con `createIterator()` |
| **ConcreteAggregate** | La struttura dati concreta che crea il proprio ConcreteIterator |

---

## Come funziona

```mermaid
classDiagram
    class Iterator~T~ {
        <<interface>>
        +hasNext() boolean
        +next() T
    }
    class Iterable~T~ {
        <<interface>>
        +iterator() Iterator~T~
    }
    class FileSystem {
        -root: Directory
        +iterator() Iterator~FileNode~
    }
    class BfsIterator {
        -queue: Queue~FileNode~
        +hasNext() boolean
        +next() FileNode
    }
    class DfsIterator {
        -stack: Stack~FileNode~
        +hasNext() boolean
        +next() FileNode
    }

    Iterable <|.. FileSystem
    Iterator <|.. BfsIterator
    Iterator <|.. DfsIterator
    FileSystem --> BfsIterator : crea
    FileSystem --> DfsIterator : crea
    note for FileSystem "stessa struttura, due\nstrategie di visita"
```

---

## Esempi di codice

### File system iterator (Java)

```java
// Nodo del file system
public abstract class FileNode {
    protected final String name;
    protected final long   sizeBytes;

    public FileNode(String name, long sizeBytes) {
        this.name      = name;
        this.sizeBytes = sizeBytes;
    }

    public String getName()    { return name; }
    public long   getSizeKb()  { return sizeBytes / 1024; }
    public abstract boolean isDirectory();
}

public class FileLeaf extends FileNode {
    public FileLeaf(String name, long sizeBytes) { super(name, sizeBytes); }
    public boolean isDirectory() { return false; }
}

public class DirectoryNode extends FileNode implements Iterable<FileNode> {
    private final List<FileNode> children = new ArrayList<>();

    public DirectoryNode(String name) { super(name, 0); }

    public void add(FileNode node) { children.add(node); }
    public List<FileNode> getChildren() { return Collections.unmodifiableList(children); }
    public boolean isDirectory() { return true; }

    // Iterator DFS (depth-first, pre-order) per scorrere ricorsivamente il file system
    @Override
    public Iterator<FileNode> iterator() {
        return new DfsFileIterator(this);
    }
}

// Iterator DFS su file system — usa uno stack invece della ricorsione
public class DfsFileIterator implements Iterator<FileNode> {
    private final Deque<FileNode> stack = new ArrayDeque<>();

    public DfsFileIterator(DirectoryNode root) {
        stack.push(root);  // inizia dalla radice
    }

    @Override
    public boolean hasNext() {
        return !stack.isEmpty();
    }

    @Override
    public FileNode next() {
        if (!hasNext()) throw new NoSuchElementException();

        FileNode current = stack.pop();

        // Se è una directory, spinge i figli in ordine inverso (per mantenere l'ordine)
        if (current instanceof DirectoryNode dir) {
            List<FileNode> children = dir.getChildren();
            for (int i = children.size() - 1; i >= 0; i--) {
                stack.push(children.get(i));
            }
        }
        return current;
    }
}

// BFS iterator alternativo: stessa struttura, logica diversa (usa Queue)
public class BfsFileIterator implements Iterator<FileNode> {
    private final Queue<FileNode> queue = new LinkedList<>();

    public BfsFileIterator(DirectoryNode root) {
        queue.add(root);
    }

    @Override
    public boolean hasNext() { return !queue.isEmpty(); }

    @Override
    public FileNode next() {
        if (!hasNext()) throw new NoSuchElementException();
        FileNode current = queue.poll();
        if (current instanceof DirectoryNode dir) {
            queue.addAll(dir.getChildren());
        }
        return current;
    }
}

// Client: usa for-each grazie a Iterable — non conosce DfsFileIterator
public class FileSystemExplorer {
    public static void main(String[] args) {
        // Costruzione del file system di test
        DirectoryNode root = new DirectoryNode("/home");
        DirectoryNode docs = new DirectoryNode("docs");
        DirectoryNode pics = new DirectoryNode("pics");

        docs.add(new FileLeaf("relazione.docx", 512_000));
        docs.add(new FileLeaf("presentazione.pdf", 2_048_000));
        pics.add(new FileLeaf("vacanze.jpg", 4_096_000));
        pics.add(new FileLeaf("profilo.png", 256_000));
        root.add(docs);
        root.add(pics);
        root.add(new FileLeaf(".bashrc", 2_048));

        // DFS traversal con for-each (usa l'Iterator di default)
        System.out.println("=== DFS traversal ===");
        for (FileNode node : root) {
            System.out.printf("%-20s %8d KB  [%s]%n",
                node.getName(), node.getSizeKb(),
                node.isDirectory() ? "DIR" : "FILE");
        }

        // BFS traversal con iteratore esplicito
        System.out.println("\n=== BFS traversal ===");
        Iterator<FileNode> bfs = new BfsFileIterator(root);
        while (bfs.hasNext()) {
            FileNode node = bfs.next();
            System.out.printf("%-20s [%s]%n",
                node.getName(), node.isDirectory() ? "DIR" : "FILE");
        }
    }
}
```

---

## Caso d'uso reale

**Contesto:** JDBC `ResultSet` in Java.  
`ResultSet` è un Iterator sulle righe restituite da una query SQL. `resultSet.next()` corrisponde a `iterator.next()`; controlla `hasNext()` implicitamente. Astrae completamente il meccanismo di cursor del database: il client non sa se i dati arrivano dal disco, dalla rete, o dalla cache. L'interfaccia `java.util.Iterator<T>` è il pattern Iterator nella JDK — ogni `Collection` lo implementa, abilitando il for-each.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Iterator** | Disaccoppiamento; più iteratori sulla stessa struttura; lazy evaluation | Un layer extra per strutture semplici |
| **for con indice** | Semplice per liste ad accesso random | Accoppiato all'implementazione; non funziona su grafi/alberi |
| **Stream (Java 8+)** | Lazy, parallelizzabile, API funzionale ricca | Meno intuitivo; overhead per casi semplici |
| **Visitor** | Operazioni multiple sulla struttura | Non supporta accesso lazy; richiede modifica della struttura |

---

## Best practice

1. **Implementare `Iterable<T>`** per abilitare il for-each — la JVM chiama `iterator()` automaticamente.
2. **Rendere l'Iterator fail-fast:** rilevare modifiche concorrenti alla struttura durante l'iterazione (`ConcurrentModificationException` in Java).
3. **Considerare Stream API** per operazioni funzionali su collezioni — è un Iterator potente con `filter`, `map`, `reduce`.
4. **Non rimuovere elementi durante l'iterazione** senza usare `Iterator.remove()` — causa `ConcurrentModificationException`.
5. **Supportare più Iterator simultanei** sulla stessa struttura — ogni `iterator()` crea una nuova istanza indipendente.

---

## Anti-pattern e errori comuni

1. **Iterator con stato globale:** un solo iteratore per struttura — non permette due iterazioni contemporanee.
2. **Modificare la struttura durante l'iterazione:** `ConcurrentModificationException` in Java — usare `Iterator.remove()` o raccogliere le modifiche e applicarle dopo.
3. **Restituire `null` da `next()`:** il client non può distinguere "fine" da "elemento null" — usare `hasNext()` o lanciare `NoSuchElementException`.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 257–271
- `java.util.Iterator<E>` — JDK 1.2+
- JDBC `java.sql.ResultSet` — Iterator su righe SQL

---

## Riepilogo

- Iterator separa il meccanismo di attraversamento dalla struttura dati
- Permette più strategie di visita (DFS, BFS) sulla stessa struttura
- `java.util.Iterator` e `Iterable` sono l'implementazione canonica in Java
- Stream API è l'evoluzione moderna per operazioni funzionali su sequenze
- Fail-fast detection protegge da modifiche concorrenti durante l'iterazione

---

## Domande di verifica

1. Perché Iterator viola il principio di fail-fast quando si modifica la struttura durante l'iterazione?
2. Qual è la differenza tra DFS e BFS iterator sulla stessa struttura dati?
3. **(Scelta multipla)** `java.sql.ResultSet` in JDBC è un esempio di:
   - a) Adapter
   - b) Proxy
   - c) Iterator ✓
   - d) Visitor
4. Come si implementa un `ReverseIterator` per una lista Java senza modificare la lista?

<details>
<summary>Risposte attese</summary>

1. Il `modCount` della struttura (es. `ArrayList`) viene incrementato a ogni modifica strutturale. L'Iterator memorizza il `modCount` al momento della creazione. In `next()`, confronta il `modCount` corrente con quello memorizzato — se diversi, lancia `ConcurrentModificationException`. Questo è fail-fast: rileva il problema il prima possibile invece di comportarsi in modo imprevedibile.
2. DFS (stack-based): visita in profondità — va fino in fondo a un ramo prima di tornare al livello superiore. Produce un ordinamento pre-order (nodo prima dei figli). BFS (queue-based): visita per livelli — prima tutti i nodi al livello 1, poi al livello 2, ecc. BFS garantisce di trovare il percorso più breve in un grafo non pesato.
3. c)
4. `class ReverseIterator<T> implements Iterator<T> { private final List<T> list; private int index; ReverseIterator(List<T> l) { list = l; index = l.size() - 1; } public boolean hasNext() { return index >= 0; } public T next() { return list.get(index--); } }` — oppure usare `listIterator(list.size())` e scorrere con `hasPrevious()`/`previous()`.

</details>
