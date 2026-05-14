# Bridge

← [Adapter](02_adapter.md) | [Composite →](04_composite.md)

---

## Introduzione e motivazioni

**Scopo:** Disaccoppiare un'astrazione dalla sua implementazione in modo che le due possano variare indipendentemente.

**Problema risolto:** Senza Bridge, ogni combinazione di astrazione e implementazione richiede una classe separata — l'esplosione combinatoria. Con Bridge, le due gerarchie crescono indipendentemente.

**Esempio classico:** `Shape` (astrazione: Circle, Square) × `Renderer` (implementazione: VectorRenderer, RasterRenderer) = 4 classi invece di 2 + 2 = 4. Ma con 3 forme e 3 renderer: 9 classi vs 3 + 3 = 6.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Abstraction** | Interfaccia di alto livello; mantiene un riferimento all'Implementor |
| **RefinedAbstraction** | Estende Abstraction con funzionalità specifiche |
| **Implementor** | Interfaccia per le classi di implementazione (spesso più primitive dell'Abstraction) |
| **ConcreteImplementor** | Implementazione specifica dell'Implementor |

---

## Come funziona

```mermaid
classDiagram
    class Shape {
        <<abstract>>
        #renderer: Renderer
        +Shape(Renderer)
        +draw() void
        +resize(factor) void
    }
    class Circle {
        -radius: double
        +draw() void
    }
    class Square {
        -side: double
        +draw() void
    }
    class Renderer {
        <<interface>>
        +renderCircle(x, y, radius) void
        +renderRect(x, y, w, h) void
    }
    class VectorRenderer {
        +renderCircle(x,y,r) void
        +renderRect(x,y,w,h) void
    }
    class RasterRenderer {
        +renderCircle(x,y,r) void
        +renderRect(x,y,w,h) void
    }

    Shape <|-- Circle
    Shape <|-- Square
    Renderer <|.. VectorRenderer
    Renderer <|.. RasterRenderer
    Shape o--> Renderer : "Bridge →"
```

---

## Esempi di codice

### Scenario: notifiche multi-canale su più piattaforme (Java)

```java
// Implementor: astrazione del canale di comunicazione (tecnologia)
public interface MessageChannel {
    void sendMessage(String recipient, String subject, String body);
}

// ConcreteImplementor 1: canale Email
public class EmailChannel implements MessageChannel {
    @Override
    public void sendMessage(String recipient, String subject, String body) {
        System.out.printf("[EMAIL] To: %s | Subject: %s | Body: %s%n",
            recipient, subject, body);
        // logica SMTP reale
    }
}

// ConcreteImplementor 2: canale SMS
public class SmsChannel implements MessageChannel {
    @Override
    public void sendMessage(String recipient, String subject, String body) {
        // SMS: ignora subject, tronca il body
        String smsBody = body.length() > 160 ? body.substring(0, 160) + "..." : body;
        System.out.printf("[SMS] To: %s | %s%n", recipient, smsBody);
    }
}

// ConcreteImplementor 3: canale Slack
public class SlackChannel implements MessageChannel {
    private final String webhookUrl;
    public SlackChannel(String webhookUrl) { this.webhookUrl = webhookUrl; }

    @Override
    public void sendMessage(String recipient, String subject, String body) {
        System.out.printf("[SLACK] Channel: %s | *%s*: %s%n", recipient, subject, body);
        // HTTP POST al webhook Slack
    }
}

// Abstraction: tipo di notifica (livello concettuale/business)
public abstract class Notification {
    // Il Bridge: la notifica "usa" il canale senza conoscerne i dettagli
    protected final MessageChannel channel;
    protected final String recipient;

    public Notification(MessageChannel channel, String recipient) {
        this.channel   = channel;
        this.recipient = recipient;
    }

    // Metodo astratto: ogni tipo di notifica decide come formattare il messaggio
    public abstract void send(String content);
}

// RefinedAbstraction 1: Notifica urgente
public class UrgentNotification extends Notification {
    public UrgentNotification(MessageChannel channel, String recipient) {
        super(channel, recipient);
    }

    @Override
    public void send(String content) {
        // Formattazione specifica per urgenza: prefisso + maiuscolo
        channel.sendMessage(
            recipient,
            "⚠️ URGENTE",
            "ATTENZIONE: " + content.toUpperCase() + " [richiede risposta entro 1h]"
        );
    }
}

// RefinedAbstraction 2: Notifica di report giornaliero
public class DailyReportNotification extends Notification {
    private final String reportTitle;

    public DailyReportNotification(MessageChannel channel, String recipient, String reportTitle) {
        super(channel, recipient);
        this.reportTitle = reportTitle;
    }

    @Override
    public void send(String content) {
        channel.sendMessage(
            recipient,
            "Report giornaliero: " + reportTitle,
            "Gentile utente,\n\n" + content + "\n\nDistinti saluti, Il Sistema"
        );
    }
}

// Client: combina astrazione e implementazione liberamente
public class AlertManager {
    public static void main(String[] args) {
        // Combinazione 1: Notifica urgente via SMS
        Notification urgentSms = new UrgentNotification(
            new SmsChannel(), "+39 333 123456"
        );
        urgentSms.send("Server prod down");

        // Combinazione 2: Report via Email
        Notification dailyEmail = new DailyReportNotification(
            new EmailChannel(), "team@example.com", "Vendite Dicembre"
        );
        dailyEmail.send("Totale vendite: €125.000 (+15% YoY)");

        // Combinazione 3: Urgente via Slack — zero modifiche alle classi esistenti
        Notification urgentSlack = new UrgentNotification(
            new SlackChannel("https://hooks.slack.com/xyz"), "#ops-alerts"
        );
        urgentSlack.send("Database replica lag > 30s");

        // Nuovi canali o tipi di notifica: aggiungere classi, non modificarle (OCP)
    }
}
```

---

## Caso d'uso reale

**Contesto:** JDBC (Java Database Connectivity).  
JDBC è un esempio architettutale di Bridge: `Connection`, `Statement`, `ResultSet` sono le astrazioni. Ogni driver JDBC (PostgreSQL, Oracle, MySQL) è un ConcreteImplementor. Il codice applicativo usa le astrazioni JDBC; il driver specifico viene iniettato a runtime. Aggiungere il supporto a un nuovo DB non richiede modifiche al codice applicativo.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Bridge** | Le due gerarchie crescono indipendentemente; OCP rispettato | Più classi e interfacce rispetto alle soluzioni naive |
| **Ereditarietà diretta** | Semplice per poche combinazioni | Esplosione combinatoria con M astrazioni × N implementazioni |
| **Strategy** | Simile a Bridge per la struttura | Strategy si concentra sull'algoritmo interscambiabile; Bridge separa astrazione da implementazione |
| **Adapter** | Risolve incompatibilità di interfacce esistenti | Non progettato per far crescere le gerarchie indipendentemente |

---

## Best practice

1. **Applicare Bridge *prima* dell'esplosione combinatoria**, non dopo: è molto più costoso refactoring che progettazione.
2. **L'Implementor non deve essere identico all'interfaccia dell'Abstraction:** l'Implementor ha spesso un'interfaccia più primitiva.
3. **Combinare con DI:** iniettare l'Implementor nel costruttore dell'Abstraction permette di cambiarla a runtime.
4. **Bridge e Strategy sono strutturalmente simili:** scegliere Bridge quando si ha una gerarchia di astrazioni; Strategy quando si ha un singolo algoritmo interscambiabile.
5. **Non usare Bridge per una sola combinazione:** se esiste solo una implementazione, la complessità non è giustificata.

---

## Anti-pattern e errori comuni

1. **Confondere Bridge con Adapter:** Adapter risolve incompatibilità *post-hoc*; Bridge è progettato ab initio per la separazione delle gerarchie.
2. **Astrazione e Implementor con la stessa interfaccia:** perde il vantaggio del Bridge; meglio usare Strategy.
3. **Troppi livelli di astrazione:** RefinedAbstraction che estende RefinedAbstraction che estende Abstraction → difficile da capire.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 151–162
- JDBC API — `java.sql.Connection`, `java.sql.Driver` (esempio reale)

---

## Riepilogo

- Bridge disaccoppia astrazione e implementazione in due gerarchie separate
- Soluzione all'esplosione combinatoria M × N classi → M + N classi
- Il "ponte" è il riferimento che l'Abstraction mantiene verso l'Implementor
- Strutturalmente simile a Strategy ma con scopo diverso
- JDBC è l'esempio reale più citato

---

## Domande di verifica

1. Spiega il problema dell'esplosione combinatoria che Bridge risolve con un esempio numerico.
2. Qual è la differenza tra Bridge e Adapter?
3. **(Scelta multipla)** JDBC in Java è un esempio di:
   - a) Adapter
   - b) Bridge ✓
   - c) Factory Method
   - d) Decorator
4. Un sistema gestisce `Report` (Financial, Operational) e `Exporter` (PDF, Excel, CSV). Quante classi servono con ereditarietà diretta vs. con Bridge?

<details>
<summary>Risposte attese</summary>

1. Con ereditarietà diretta: per M tipi di Abstraction e N implementazioni servono M×N classi. Esempio: 3 forme (Circle, Square, Triangle) × 3 renderer (Vector, Raster, ASCII) = 9 classi. Con Bridge: 3 + 3 = 6 classi. Con 5×5: 25 vs 10.
2. Adapter risolve l'incompatibilità di interfacce tra classi *esistenti* che non erano progettate per lavorare insieme (soluzione post-hoc). Bridge è progettato *fin dall'inizio* per separare due gerarchie che devono evolvere indipendentemente.
3. b)
4. Ereditarietà diretta: FinancialPDF, FinancialExcel, FinancialCSV, OperationalPDF, OperationalExcel, OperationalCSV = 6 classi. Con Bridge: Report (Abstraction), FinancialReport, OperationalReport + Exporter (Implementor), PdfExporter, ExcelExporter, CsvExporter = 2 + 3 = 5 classi + 1 interfaccia. Con l'aggiunta di un terzo tipo di report: 9 vs 6.

</details>
