# Template Method

← [Strategy](09_strategy.md) | [Visitor →](11_visitor.md)

---

## Introduzione e motivazioni

**Scopo:** Definire lo scheletro di un algoritmo in un'operazione della classe base, lasciando alle sottoclassi la definizione di alcuni passi. Template Method permette alle sottoclassi di ridefinire certi passi dell'algoritmo senza cambiarne la struttura globale.

**Problema risolto:** Più classi condividono lo stesso algoritmo generico ma si differenziano in alcuni passi specifici. Duplicare lo scheletro dell'algoritmo in ogni sottoclasse viola DRY. Template Method centralizza lo scheletro nella classe base e delega i passi variabili alle sottoclassi.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **AbstractClass** | Definisce il template method (algoritmo scheletro); implementa i passi invariabili; dichiara i passi variabili come metodi astratti o hook |
| **ConcreteClass** | Implementa i passi variabili dichiarati dall'AbstractClass |
| **Template Method** | Il metodo che chiama i passi nell'ordine corretto — di solito `final` |
| **Hook Method** | Passo opzionale nella classe base con implementazione di default vuota |

---

## Come funziona

```mermaid
classDiagram
    class DataProcessor {
        <<abstract>>
        +process(source) void <<template>>
        #readData(source) List~Record~ <<abstract>>
        #validateData(records) List~Record~
        #transformData(records) List~Record~ <<abstract>>
        #saveData(records) void <<abstract>>
        #onSuccess() void <<hook>>
        #onError(ex) void <<hook>>
    }
    class CsvDataProcessor {
        +readData(source) List~Record~
        +transformData(records) List~Record~
        +saveData(records) void
    }
    class JsonDataProcessor {
        +readData(source) List~Record~
        +transformData(records) List~Record~
        +saveData(records) void
        +onSuccess() void
    }
    class XmlDataProcessor {
        +readData(source) List~Record~
        +transformData(records) List~Record~
        +saveData(records) void
    }

    DataProcessor <|-- CsvDataProcessor
    DataProcessor <|-- JsonDataProcessor
    DataProcessor <|-- XmlDataProcessor
```

---

## Esempi di codice

### ETL Pipeline (Extract-Transform-Load) (Java)

```java
// Record di dati generici
public record DataRecord(String id, Map<String, String> fields) {}

// AbstractClass: scheletro dell'algoritmo ETL — il template method è final
public abstract class DataProcessor {
    // *** TEMPLATE METHOD: definisce l'ordine fisso dei passi ***
    // Dichiarato final: le sottoclassi NON possono cambiare la struttura
    public final void process(String source) {
        System.out.printf("[ETL] Avvio elaborazione da: %s%n", source);
        try {
            // Passo 1: lettura (variabile per formato)
            List<DataRecord> rawData = readData(source);
            System.out.printf("[ETL] Letti %d record%n", rawData.size());

            // Passo 2: validazione (invariabile — logica base nella classe astratta)
            List<DataRecord> validData = validateData(rawData);
            System.out.printf("[ETL] Validi: %d / %d%n", validData.size(), rawData.size());

            // Passo 3: trasformazione (variabile per regole di business)
            List<DataRecord> transformed = transformData(validData);

            // Passo 4: salvataggio (variabile per destinazione)
            saveData(transformed);

            // Hook: callback opzionale al successo
            onSuccess();
            System.out.println("[ETL] Elaborazione completata");

        } catch (Exception e) {
            // Hook: callback opzionale all'errore
            onError(e);
            System.err.printf("[ETL] Errore: %s%n", e.getMessage());
        }
    }

    // *** Metodi astratti: le sottoclassi DEVONO implementarli ***
    protected abstract List<DataRecord> readData(String source);
    protected abstract List<DataRecord> transformData(List<DataRecord> records);
    protected abstract void             saveData(List<DataRecord> records);

    // *** Metodo concreto con logica comune (le sottoclassi possono sovrascrivere) ***
    protected List<DataRecord> validateData(List<DataRecord> records) {
        return records.stream()
            .filter(r -> r.id() != null && !r.id().isBlank())  // regola base
            .toList();
    }

    // *** Hook methods: implementazione di default vuota — le sottoclassi possono sovrascrivere ***
    protected void onSuccess() { /* no-op default */ }
    protected void onError(Exception e) { /* no-op default */ }
}

// ConcreteClass 1: ETL da CSV verso database
public class CsvToDatabaseProcessor extends DataProcessor {
    @Override
    protected List<DataRecord> readData(String source) {
        System.out.println("[CSV] Lettura file CSV: " + source);
        // Simulazione parsing CSV
        return List.of(
            new DataRecord("1", Map.of("name", "Alice", "salary", "50000")),
            new DataRecord("2", Map.of("name", "Bob",   "salary", "60000")),
            new DataRecord("",  Map.of("name", "Invalid"))  // record invalido
        );
    }

    @Override
    protected List<DataRecord> transformData(List<DataRecord> records) {
        System.out.println("[CSV] Normalizzazione campi...");
        return records.stream()
            .map(r -> new DataRecord(r.id(),
                Map.of("FULL_NAME", r.fields().get("name").toUpperCase(),
                       "ANNUAL_SALARY", r.fields().get("salary"))))
            .toList();
    }

    @Override
    protected void saveData(List<DataRecord> records) {
        System.out.printf("[CSV] Inserimento %d record in DATABASE%n", records.size());
    }

    @Override
    protected void onSuccess() {
        System.out.println("[CSV] Notifica inviata: importazione CSV completata");
    }
}

// ConcreteClass 2: ETL da JSON verso Elasticsearch
public class JsonToElasticProcessor extends DataProcessor {
    @Override
    protected List<DataRecord> readData(String source) {
        System.out.println("[JSON] Fetching da API JSON: " + source);
        return List.of(
            new DataRecord("prod-1", Map.of("sku", "LAPTOP-X1", "price", "999")),
            new DataRecord("prod-2", Map.of("sku", "MOUSE-RGB",  "price", "49"))
        );
    }

    @Override
    protected List<DataRecord> transformData(List<DataRecord> records) {
        System.out.println("[JSON] Arricchimento con timestamp...");
        String ts = String.valueOf(System.currentTimeMillis());
        return records.stream()
            .map(r -> {
                Map<String, String> enriched = new HashMap<>(r.fields());
                enriched.put("indexed_at", ts);
                return new DataRecord(r.id(), enriched);
            })
            .toList();
    }

    @Override
    protected void saveData(List<DataRecord> records) {
        System.out.printf("[JSON] Indicizzazione %d documenti su Elasticsearch%n", records.size());
    }
}

// Client
public class EtlRunner {
    public static void main(String[] args) {
        System.out.println("=== CSV Pipeline ===");
        new CsvToDatabaseProcessor().process("employees.csv");

        System.out.println("\n=== JSON Pipeline ===");
        new JsonToElasticProcessor().process("https://api.example.com/products");
    }
}
```

---

## Caso d'uso reale

**Contesto:** `javax.servlet.HttpServlet` in Java EE.  
`HttpServlet.service(req, res)` è un template method: verifica il metodo HTTP (`GET`, `POST`, `PUT`, `DELETE`) e delega a `doGet()`, `doPost()`, `doPut()`, `doDelete()` — tutti hook da implementare nelle sottoclassi. Il framework gestisce il protocollo HTTP; l'applicazione implementa solo la logica di business. Analogamente, JUnit `TestCase.runTest()` chiama `setUp()` + test + `tearDown()` — esatto schema Template Method.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Template Method** | DRY; struttura garantita; riuso; Hollywood Principle | Accoppiamento per ereditarietà; difficile cambiare struttura a runtime |
| **Strategy** | Intercambiabile a runtime; composizione su ereditarietà | Scheletro duplicato se molte varianti condividono passi comuni |
| **Decorator** | Aggiunge comportamento dinamicamente | Non garantisce l'ordine fisso dei passi |
| **Duplicazione** | Nessuna astrazione necessaria | Violazione DRY; bug identici in classi diverse |

---

## Best practice

1. **Dichiarare il template method `final`** — le sottoclassi non devono poter cambiare la struttura dell'algoritmo.
2. **Limitare i metodi astratti** — troppe variazioni da implementare rendono il pattern difficile da usare.
3. **Documentare l'ordine dei passi** e il contratto di ogni hook.
4. **Preferire Strategy a Template Method** quando la variazione deve essere selezionabile a runtime — l'ereditarietà è statica.
5. **Principio di Hollywood:** "Don't call us, we'll call you" — la classe base chiama i metodi della sottoclasse, non viceversa.

---

## Anti-pattern e errori comuni

1. **Template Method non `final`:** una sottoclasse ridefinisce il template e cambia l'ordine dei passi — comportamento imprevedibile.
2. **Troppi hook opzionali:** il metodo template ha 10 hook — la classe astratta diventa difficile da capire.
3. **Logica di business nei metodi astratti:** le sottoclassi devono implementare COSA fare, non decidere QUANDO.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 325–330
- `javax.servlet.HttpServlet` — `service()` come template method
- JUnit 3 `TestCase.runTest()` — setUp/tearDown come hook

---

## Riepilogo

- Template Method definisce lo scheletro dell'algoritmo nella classe base
- Le sottoclassi implementano i passi variabili senza cambiare la struttura
- Il template method è tipicamente `final` — garantisce l'ordine invariabile
- `HttpServlet.service()` e JUnit `runTest()` sono i casi reali più noti
- Preferire Strategy quando la variazione deve essere selezionabile a runtime

---

## Domande di verifica

1. Perché il template method dovrebbe essere dichiarato `final`?
2. Qual è la differenza tra un metodo astratto e un hook in Template Method?
3. **(Scelta multipla)** `HttpServlet.service()` che chiama `doGet()` o `doPost()` è un esempio di:
   - a) Strategy
   - b) Command
   - c) Template Method ✓
   - d) Chain of Responsibility
4. Hai un framework per generare report in formati diversi (PDF, HTML, CSV). Lo scheletro è: apertura, intestazione, corpo, piè di pagina, chiusura. Progetta la gerarchia Template Method.

<details>
<summary>Risposte attese</summary>

1. Se il template method non è `final`, una sottoclasse può sovrascriverlo e cambiare l'ordine dei passi (es. saltare la validazione, invertire la scrittura con la lettura). Questo rompe la garanzia centrale del pattern: che tutti gli usi seguano la stessa struttura algorit­mica. `final` è il contratto che la struttura è invariabile.
2. Metodo astratto: non ha implementazione nella classe base — la sottoclasse DEVE implementarlo. Hook: ha un'implementazione di default (spesso vuota) nella classe base — la sottoclasse PUÒ sovrascriverlo ma non è obbligata. Regola: usare astratto per i passi *necessari* all'algoritmo; hook per passi *opzionali* come callback di successo/errore.
3. c)
4. Classe astratta `ReportGenerator { final void generate(data) { open(); writeHeader(); writeBody(data); writeFooter(); close(); onComplete(); } abstract void writeHeader(); abstract void writeBody(data); abstract void writeFooter(); void open() { ... } void close() { ... } void onComplete() {} }` — `PdfReportGenerator`, `HtmlReportGenerator`, `CsvReportGenerator` implementano i 3 metodi astratti. `open()` e `close()` sono concreti (es. gestione buffer), `onComplete()` è un hook opzionale.

</details>
