# Memento

← [Mediator](05_mediator.md) | [Observer →](07_observer.md)

---

## Introduzione e motivazioni

**Scopo:** Senza violare l'incapsulamento, catturare e esternalizzare lo stato interno di un oggetto in modo da poterlo ripristinare in seguito.

**Problema risolto:** Per implementare undo/redo, checkpoint o snapshot, è necessario salvare lo stato di un oggetto. Ma rendere pubblici i campi interni viola l'encapsulation. Memento risolve il problema: l'oggetto stesso crea lo snapshot del proprio stato; il Caretaker lo memorizza e lo restituisce senza poterlo leggere o modificare.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Originator** | L'oggetto di cui si vuole salvare/ripristinare lo stato; crea e consuma i Memento |
| **Memento** | Snapshot dell'Originator; opaco al Caretaker (non espone il contenuto) |
| **Caretaker** | Custodisce i Memento; non può leggerne il contenuto; gestisce la history |

---

## Come funziona

```mermaid
sequenceDiagram
    participant Client
    participant Originator as TextEditor (Originator)
    participant Caretaker as UndoManager (Caretaker)
    participant M as Memento

    Client->>Originator: modifica testo
    Client->>Originator: createMemento()
    Originator->>M: new Memento(currentState)
    Originator-->>Client: memento
    Client->>Caretaker: save(memento)

    Note over Client: Utente preme Ctrl+Z

    Client->>Caretaker: getLastMemento()
    Caretaker-->>Client: memento
    Client->>Originator: restoreFromMemento(memento)
    Originator->>Originator: state = memento.getState()
```

---

## Esempi di codice

### Editor con cronologia degli stati (Java)

```java
// Originator: l'editor che sa creare e ripristinare i propri snapshot
public class TextEditor {
    private String text;
    private int    cursorPosition;
    private String fontStyle;  // es. "regular", "bold", "italic"

    public TextEditor() {
        this.text           = "";
        this.cursorPosition = 0;
        this.fontStyle      = "regular";
    }

    // Operazioni di editing
    public void type(String chars) {
        text = text.substring(0, cursorPosition) + chars + text.substring(cursorPosition);
        cursorPosition += chars.length();
    }

    public void setFontStyle(String style) {
        this.fontStyle = style;
    }

    public void moveCursor(int newPosition) {
        this.cursorPosition = Math.max(0, Math.min(newPosition, text.length()));
    }

    // *** Pattern Memento: crea uno snapshot dell'intero stato corrente ***
    public EditorMemento createMemento() {
        return new EditorMemento(text, cursorPosition, fontStyle);
    }

    // *** Pattern Memento: ripristina lo stato da uno snapshot ***
    public void restoreFromMemento(EditorMemento memento) {
        this.text           = memento.getText();
        this.cursorPosition = memento.getCursorPosition();
        this.fontStyle      = memento.getFontStyle();
    }

    public String getState() {
        return String.format("'%s' | cursor=%d | font=%s", text, cursorPosition, fontStyle);
    }
}

// Memento: snapshot immutabile dello stato dell'editor
// Il Caretaker può solo tenerlo — non può leggerne i campi (access opaco)
public final class EditorMemento {
    // I campi sono accessibili solo all'Originator (in Java si usa package-private o inner class)
    private final String text;
    private final int    cursorPosition;
    private final String fontStyle;
    private final long   timestamp;

    EditorMemento(String text, int cursorPosition, String fontStyle) {
        this.text           = text;
        this.cursorPosition = cursorPosition;
        this.fontStyle      = fontStyle;
        this.timestamp      = System.currentTimeMillis();
    }

    // Accessori visibili solo all'Originator (stessa package in produzione, o inner class)
    String getText()           { return text; }
    int    getCursorPosition() { return cursorPosition; }
    String getFontStyle()      { return fontStyle; }

    // Il Caretaker può vedere solo i metadati pubblici — non il contenuto
    public long getTimestamp() { return timestamp; }

    @Override
    public String toString() {
        return String.format("[Memento @%d: '%s'...]", timestamp, text.substring(0, Math.min(10, text.length())));
    }
}

// Caretaker: gestisce la cronologia degli snapshot (undo/redo stack)
public class UndoManager {
    private final Deque<EditorMemento> undoStack = new ArrayDeque<>();
    private final Deque<EditorMemento> redoStack = new ArrayDeque<>();
    private final int                  maxHistory;

    public UndoManager(int maxHistory) {
        this.maxHistory = maxHistory;
    }

    public void saveState(EditorMemento memento) {
        undoStack.push(memento);
        redoStack.clear();  // nuovo stato invalida il redo
        // Limite cronologia
        if (undoStack.size() > maxHistory) {
            // Rimuove il più vecchio (fondo dello stack)
            List<EditorMemento> list = new ArrayList<>(undoStack);
            list.remove(list.size() - 1);
            undoStack.clear();
            list.forEach(undoStack::addLast);
        }
        System.out.printf("[UNDO] Salvato: %s%n", memento);
    }

    public EditorMemento undo() {
        if (undoStack.isEmpty()) {
            System.out.println("[UNDO] Niente da annullare");
            return null;
        }
        EditorMemento memento = undoStack.pop();
        redoStack.push(memento);
        return undoStack.isEmpty() ? null : undoStack.peek();  // stato precedente
    }

    public EditorMemento redo() {
        if (redoStack.isEmpty()) {
            System.out.println("[UNDO] Niente da rifare");
            return null;
        }
        EditorMemento memento = redoStack.pop();
        undoStack.push(memento);
        return memento;
    }
}

// Client
public class EditorApp {
    public static void main(String[] args) {
        TextEditor  editor  = new TextEditor();
        UndoManager manager = new UndoManager(10);

        // Salva stato iniziale
        manager.saveState(editor.createMemento());

        // Operazioni con checkpoint
        editor.type("Ciao");
        manager.saveState(editor.createMemento());
        System.out.println("Dopo 'Ciao': " + editor.getState());

        editor.type(" Mondo");
        manager.saveState(editor.createMemento());
        System.out.println("Dopo ' Mondo': " + editor.getState());

        editor.setFontStyle("bold");
        manager.saveState(editor.createMemento());
        System.out.println("Dopo bold: " + editor.getState());

        // Undo: torna a "Ciao Mondo" (regular)
        EditorMemento prev = manager.undo();
        if (prev != null) editor.restoreFromMemento(prev);
        System.out.println("Dopo undo: " + editor.getState());

        // Undo: torna a "Ciao"
        prev = manager.undo();
        if (prev != null) editor.restoreFromMemento(prev);
        System.out.println("Dopo undo: " + editor.getState());
    }
}
```

---

## Caso d'uso reale

**Contesto:** Git e database transaction savepoint.  
`git commit` è un Memento: crea uno snapshot dello stato del repository che può essere ripristinato (`git checkout`, `git reset`). SQL `SAVEPOINT` è un Memento a livello di transazione: permette di fare rollback parziale. I sistemi di checkpoint nei videogiochi ("salva partita") usano esattamente Memento.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Memento** | Rispetta l'encapsulation; Caretaker non accede ai dati interni | Memoria: uno snapshot per ogni stato salvato |
| **Copia pubblica dei campi** | Semplice | Viola encapsulation; il Caretaker conosce i dettagli interni |
| **Serializzazione** | Universale; facile implementazione | Serializza tutto; overhead; non sempre reversibile selettivamente |
| **Event Sourcing** | Ricostruisce lo stato da eventi atomici | Complessità molto maggiore |

---

## Best practice

1. **Limitare la dimensione della history** per evitare memory leak (es. max 50 snapshot).
2. **Rendere il Memento immutabile** — dopo la creazione, non deve cambiare.
3. **Usare inner class o package-private** per rendere il Memento opaco al Caretaker in Java.
4. **Salvare snapshot prima di operazioni potenzialmente pericolose**, non dopo ogni singola modifica.
5. **Valutare diff-based Memento** per strutture grandi: memorizzare solo la differenza rispetto allo stato precedente.

---

## Anti-pattern e errori comuni

1. **Memento che espone stato pubblico:** il Caretaker può modificare o leggere l'interno — violazione dell'encapsulation e dello scopo del pattern.
2. **Snapshot troppo frequenti:** salvare uno snapshot ad ogni keystroke per un documento da 100MB — memory leak garantito.
3. **Confondere Memento e Command:** Memento salva *stato*; Command salva *operazioni*. Possono coesistere (es. editor usa entrambi).

---

## Riferimenti

- *Design Patterns* — GoF, pag. 283–291
- Git internals — "git commit" come snapshot (object database)
- SQL SAVEPOINT — `SAVEPOINT sp1; ... ROLLBACK TO sp1;`

---

## Riepilogo

- Memento cattura lo stato interno dell'Originator senza esporre i dettagli
- Il Caretaker custodisce i Memento ma non può accedere al loro contenuto
- Abilita undo/redo, checkpoint e rollback rispettando l'encapsulation
- Git commit e SQL SAVEPOINT sono le implementazioni reali più note
- Attenzione al consumo di memoria: limitare la dimensione della history

---

## Domande di verifica

1. Come garantisce Memento che il Caretaker non acceda allo stato interno dell'Originator?
2. Qual è la differenza tra Memento e Command per implementare undo?
3. **(Scelta multipla)** `SAVEPOINT` in SQL è un esempio di:
   - a) Command
   - b) Strategy
   - c) Memento ✓
   - d) Observer
4. Stai salvando lo stato di un documento Word da 50MB ogni 5 secondi. Quali ottimizzazioni applicheresti al pattern Memento?

<details>
<summary>Risposte attese</summary>

1. In Java, i campi del Memento sono visibili solo alla stessa package (package-private) oppure il Memento è un'inner class dell'Originator. Il Caretaker, trovandosi in un'altra package o non potendo accedere all'inner class privata, può solo ricevere e restituire il Memento come oggetto opaco. Riesce a vedere solo i metadati pubblici (es. timestamp), non lo stato interno.
2. Command salva le *operazioni* (es. "inserisci 'A' in posizione 5") e `undo()` esegue l'operazione inversa. Memento salva lo *stato completo* e ripristina direttamente. Command: undo esatto e leggero. Memento: undo semplice ma costoso in memoria. Spesso si usano entrambi: Command per operazioni semplici, Memento per snapshot completi.
3. c)
4. Ottimizzazioni: (1) **Diff-based**: salvare solo la differenza rispetto al precedente snapshot invece dello stato completo (come Git fa con delta compression). (2) **Snapshot radi**: salvare uno snapshot completo ogni 10 operazioni, operazioni singole come diff. (3) **Compressione**: comprimere il Memento prima di memorizzarlo (es. GZIP). (4) **Max snapshots**: limitare a N snapshot in memoria; serializzare i più vecchi su disco. (5) **Lazy snapshot**: creare il Memento in background (thread separato) invece di bloccare l'editor.

</details>
