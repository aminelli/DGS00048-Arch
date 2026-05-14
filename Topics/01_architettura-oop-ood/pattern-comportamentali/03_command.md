# Command

← [Chain of Responsibility](02_chain-of-responsibility.md) | [Iterator →](04_iterator.md)

---

## Introduzione e motivazioni

**Scopo:** Incapsulare una richiesta come oggetto, permettendo di parametrizzare i client, accodare operazioni, supportare undo/redo e implementare transazioni.

**Problema risolto:** Il chiamante deve poter invocare un'operazione senza sapere chi la eseguirà, né come. Inoltre, deve essere possibile annullare, ripetere, registrare o comporre operazioni in sequenza — tutte cose impossibili con semplici chiamate a metodi.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Command** | Interfaccia con `execute()` e (opzionalmente) `undo()` |
| **ConcreteCommand** | Implementa `execute()` delegando a un `Receiver`; memorizza lo stato per `undo()` |
| **Receiver** | Oggetto che sa eseguire l'operazione concreta |
| **Invoker** | Tiene il Command; chiama `execute()` al momento giusto |
| **Client** | Crea il ConcreteCommand, configura il Receiver, passa il Command all'Invoker |

---

## Come funziona

```mermaid
sequenceDiagram
    participant Client
    participant Invoker as Invoker (Editor)
    participant CMD as ConcreteCommand
    participant RCV as Receiver (TextBuffer)

    Client->>CMD: new BoldCommand(receiver, selection)
    Client->>Invoker: setCommand(cmd)
    Invoker->>CMD: execute()
    CMD->>RCV: applyBold(selection)
    CMD->>CMD: salva stato per undo

    Note over Invoker: L'utente preme Ctrl+Z

    Invoker->>CMD: undo()
    CMD->>RCV: removeBold(selection)
```

---

## Esempi di codice

### Editor di testo con undo/redo (Java)

```java
// Receiver: il documento che sa modificare il testo
public class TextDocument {
    private final StringBuilder content;

    public TextDocument(String initial) {
        this.content = new StringBuilder(initial);
    }

    public void insert(int position, String text) {
        content.insert(position, text);
        System.out.printf("[DOC] Insert '%s' at %d → '%s'%n", text, position, content);
    }

    public void delete(int start, int length) {
        content.delete(start, start + length);
        System.out.printf("[DOC] Delete [%d, %d] → '%s'%n", start, start + length, content);
    }

    public String getContent() { return content.toString(); }
}

// Command: interfaccia con execute e undo
public interface DocumentCommand {
    void execute();
    void undo();
    String getDescription();
}

// ConcreteCommand: inserimento testo
public class InsertTextCommand implements DocumentCommand {
    private final TextDocument document;
    private final int          position;
    private final String       text;

    public InsertTextCommand(TextDocument doc, int position, String text) {
        this.document = doc;
        this.position = position;
        this.text     = text;
    }

    @Override
    public void execute() {
        document.insert(position, text);
    }

    @Override
    public void undo() {
        // Per annullare un inserimento: cancellare il testo inserito
        document.delete(position, text.length());
    }

    @Override
    public String getDescription() {
        return String.format("Inserisci '%s' in posizione %d", text, position);
    }
}

// ConcreteCommand: cancellazione testo
public class DeleteTextCommand implements DocumentCommand {
    private final TextDocument document;
    private final int          start;
    private final int          length;
    private String             deletedText; // memorizza per undo

    public DeleteTextCommand(TextDocument doc, int start, int length) {
        this.document = doc;
        this.start    = start;
        this.length   = length;
    }

    @Override
    public void execute() {
        // Memorizza il testo da cancellare prima di cancellarlo (per undo)
        deletedText = document.getContent().substring(start, start + length);
        document.delete(start, length);
    }

    @Override
    public void undo() {
        // Reinserisce il testo precedentemente cancellato
        document.insert(start, deletedText);
    }

    @Override
    public String getDescription() {
        return String.format("Cancella %d caratteri da posizione %d", length, start);
    }
}

// Invoker: gestisce la history dei comandi per undo/redo
public class CommandHistory {
    private final Deque<DocumentCommand> undoStack = new ArrayDeque<>();
    private final Deque<DocumentCommand> redoStack = new ArrayDeque<>();

    public void execute(DocumentCommand command) {
        command.execute();
        undoStack.push(command);
        redoStack.clear(); // dopo un nuovo comando, il redo stack è invalidato
        System.out.printf("[HISTORY] Eseguito: %s%n", command.getDescription());
    }

    public void undo() {
        if (undoStack.isEmpty()) {
            System.out.println("[HISTORY] Niente da annullare");
            return;
        }
        DocumentCommand command = undoStack.pop();
        command.undo();
        redoStack.push(command);
        System.out.printf("[HISTORY] Annullato: %s%n", command.getDescription());
    }

    public void redo() {
        if (redoStack.isEmpty()) {
            System.out.println("[HISTORY] Niente da rifare");
            return;
        }
        DocumentCommand command = redoStack.pop();
        command.execute();
        undoStack.push(command);
        System.out.printf("[HISTORY] Rifatto: %s%n", command.getDescription());
    }
}

// Client: usa il documento tramite comandi
public class TextEditor {
    public static void main(String[] args) {
        TextDocument     doc     = new TextDocument("Ciao");
        CommandHistory   history = new CommandHistory();

        // Esecuzione comandi
        history.execute(new InsertTextCommand(doc, 4, " Mondo")); // "Ciao Mondo"
        history.execute(new InsertTextCommand(doc, 10, "!"));     // "Ciao Mondo!"
        history.execute(new DeleteTextCommand(doc, 0, 4));        // " Mondo!"

        System.out.println("Contenuto: " + doc.getContent());     // " Mondo!"

        // Undo x2
        history.undo(); // ripristina "Ciao Mondo!"
        history.undo(); // ripristina "Ciao Mondo"

        System.out.println("Dopo undo x2: " + doc.getContent()); // "Ciao Mondo"

        // Redo
        history.redo(); // ritorna a "Ciao Mondo!"
        System.out.println("Dopo redo: " + doc.getContent());     // "Ciao Mondo!"
    }
}
```

---

## Caso d'uso reale

**Contesto:** Transazioni bancarie e CQRS.  
In un sistema bancario, ogni operazione (addebito, accredito, trasferimento) viene modellata come un `Command`. I command vengono messi in coda, possono essere annullati (storno), loggati in un audit trail, e replicati verso altri sistemi (CQRS: Command Query Responsibility Segregation separa i write command dai read query). Apache Kafka è spesso usato come "command bus" in sistemi distribuiti.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Command** | Undo/redo; accodamento; logging; OCP | Proliferazione di classi Command |
| **Chiamata diretta al metodo** | Semplice | Niente undo; accoppiamento forte |
| **Lambda/Function** | Meno boilerplate | Non supporta undo senza wrapper aggiuntivo |
| **Chain of Responsibility** | Handler selettivi | Non incapsula stato per undo |

---

## Best practice

1. **Rendere i Command immutabili** dopo la creazione — il loro stato non deve cambiare.
2. **Definire `undo()` contestualmente a `execute()`** — documentare le operazioni inverse.
3. **Limitare la dimensione dell'undo stack** (es. 100 elementi) per evitare memory leak.
4. **Comporre MacroCommand** da sequenze di command atomici per operazioni complesse.
5. **Usare Command come DTO** in sistemi distribuiti (CQRS) — serializzabili e registrabili.

---

## Anti-pattern e errori comuni

1. **Command con logica di business:** viola SRP — il Command orchestra, il Receiver implementa.
2. **Undo che modifica stato globale:** se `undo()` ha effetti collaterali imprevedibili, il pattern perde valore.
3. **Proliferazione di classi:** troppe classi Command simili — valutare se una classe parametrizzata o una lambda siano sufficienti.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 233–242
- *Implementing Domain-Driven Design* — Vaughn Vernon (Command + CQRS)
- Apache Kafka — message-based command bus

---

## Riepilogo

- Command incapsula una richiesta come oggetto — disaccoppia il chiamante dall'esecutore
- Abilita undo/redo memorizzando lo stato prima/dopo l'operazione
- Supporta accodamento, logging e transazioni
- CQRS in sistemi distribuiti è Command applicato su larga scala
- Ogni ConcreteCommand = operazione + stato per invertirla

---

## Domande di verifica

1. Perché il Command deve memorizzare lo stato prima dell'esecuzione per supportare `undo()`?
2. Qual è la differenza tra Command e Strategy?
3. **(Scelta multipla)** In CQRS, il lato "C" (Command) serve per:
   - a) Leggere dati ottimizzati per le query
   - b) Modificare lo stato del sistema tramite comandi espliciti ✓
   - c) Gestire la cache dei dati letti
   - d) Bilancio del carico tra microservizi
4. Implementa (schema) un `MacroCommand` che esegue una lista di comandi e supporta `undo()` nell'ordine inverso.

<details>
<summary>Risposte attese</summary>

1. Per annullare un'operazione, il comando deve poter riportare il sistema allo stato precedente. Se non viene memorizzato lo stato ante-operazione (es. il testo cancellato, il valore precedente di un campo), `undo()` non ha le informazioni necessarie per invertire la trasformazione.
2. Strategy è un algoritmo intercambiabile che il client seleziona in base alle esigenze. Command è un'operazione con stato che può essere eseguita, annullata, accodata e registrata. Strategy non ha `undo()`; Command può averlo. Strategy è senza stato o stateless per design; Command porta il suo contesto.
3. b)
4. `MacroCommand`: lista di `Command`, `execute()` li esegue nell'ordine; `undo()` li annulla nell'ordine inverso (pop-style). Esempio: `execute: for (cmd : commands) cmd.execute();` — `undo: for (int i = commands.size()-1; i>=0; i--) commands.get(i).undo();`

</details>
