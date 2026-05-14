# Pattern Comportamentali — Introduzione

← [Proxy](../pattern-strutturali/08_proxy.md) | [Chain of Responsibility →](02_chain-of-responsibility.md)

---

## Introduzione e motivazioni

I **Pattern Comportamentali** (Behavioral Patterns) affrontano la comunicazione, la collaborazione e l'assegnazione di responsabilità tra oggetti. Rispetto ai creazionali (come creare) e strutturali (come comporre), i comportamentali si occupano di *come gli oggetti interagiscono e si dividono il lavoro a runtime*.

Il GoF ne identifica 11. La domanda guida è: **chi fa cosa, e come lo comunica agli altri?**

---

## Concetti chiave

| Pattern | Intenzione sintetica |
|---------|---------------------|
| **Chain of Responsibility** | Passa la richiesta lungo una catena finché qualcuno la gestisce |
| **Command** | Incapsula una richiesta come oggetto; supporta undo/redo, queue |
| **Iterator** | Accesso sequenziale agli elementi di una collezione senza esporne la struttura |
| **Mediator** | Centralizza le interazioni tra oggetti riducendo le dipendenze many-to-many |
| **Memento** | Cattura e ripristina lo stato interno di un oggetto senza violare l'encapsulation |
| **Observer** | Notifica automatica dei dipendenti quando l'oggetto osservato cambia stato |
| **State** | Varia il comportamento di un oggetto al variare del suo stato interno |
| **Strategy** | Famiglia di algoritmi intercambiabili; il client sceglie quale usare |
| **Template Method** | Scheletro dell'algoritmo nella classe base; passi variabili nelle sottoclassi |
| **Visitor** | Aggiunge operazioni a strutture di oggetti senza modificarle |

---

## Come funziona — albero decisionale

```mermaid
flowchart TD
    Start([Problema comportamentale]) --> Q1{Passare una richiesta\na più handler?}
    Q1 -->|Sì| CoR[Chain of Responsibility]
    Q1 -->|No| Q2{Salvare/annullare\noperazioni?}
    Q2 -->|Sì| CMD[Command + Memento]
    Q2 -->|No| Q3{Notificare cambio\ndi stato?}
    Q3 -->|Sì| OBS[Observer]
    Q3 -->|No| Q4{Comportamento\ncambia con lo stato?}
    Q4 -->|Sì| STA[State]
    Q4 -->|No| Q5{Algoritmo\nintercambiabile?}
    Q5 -->|Sì| STR[Strategy]
    Q5 -->|No| Q6{Scorrere una\ncollezione?}
    Q6 -->|Sì| ITE[Iterator]
    Q6 -->|No| Q7{Ridurre dipendenze\nN-a-N?}
    Q7 -->|Sì| MED[Mediator]
    Q7 -->|No| Q8{Operazione su struttura\nsenza modificarla?}
    Q8 -->|Sì| VIS[Visitor]
    Q8 -->|No| Q9{Schema fisso + passi\nvariabili?}
    Q9 -->|Sì| TMP[Template Method]
    Q9 -->|No| OTH[Nessun match — rivedere i requisiti]
```

---

## Famiglie di interazione

```mermaid
graph LR
    subgraph Push-Based
        OBS2[Observer]
        MED2[Mediator]
    end
    subgraph Command-Based
        CMD2[Command]
        CHN2[Chain of Responsibility]
        MEM2[Memento]
    end
    subgraph Algorithm-Based
        STR2[Strategy]
        TMP2[Template Method]
        ITE2[Iterator]
    end
    subgraph State-Based
        STA2[State]
        VIS2[Visitor]
    end
```

---

## Casi d'uso di riferimento per ciascun pattern

| Pattern | Uso reale emblematico |
|---------|-----------------------|
| Chain of Responsibility | Servlet Filter chain in Java EE; middleware Express.js |
| Command | Undo/redo in editor (VSCode, Word); transazioni bancarie |
| Iterator | `java.util.Iterator`, LINQ in C#, Python `for…in` |
| Mediator | Chat room; GUI con molti widget interdipendenti |
| Memento | Punto di ripristino in editor di testo; savepoint DB |
| Observer | Event listener del DOM; `java.util.Observable`; RxJava/Reactor |
| State | Distributore automatico; semaforo; ordine e-commerce |
| Strategy | Algoritmi di sorting intercambiabili; politiche di pricing |
| Template Method | `HttpServlet.service()` in Java EE; framework test (setUp/tearDown) |
| Visitor | AST traversal nei compilatori; export in formati diversi |

---

## Best practice generali

1. **Preferire Strategy a if/switch a cascata** quando si ha un comportamento variabile selezionato a runtime.
2. **Usare Observer per disaccoppiare** produttori e consumatori di eventi — ma attenzione alle dipendenze circolari.
3. **Command è il pattern giusto per undo/redo** — ogni Command memorizza il "controcambiamento".
4. **Non confondere State e Strategy:** State cambia il comportamento dell'oggetto *da solo* al variare dello stato; Strategy è selezionata *dal client*.
5. **Iterator è già built-in** in Java e C# — capirne l'implementazione è utile per creare iteratori custom.

---

## Riferimenti

- *Design Patterns* — GoF, cap. 5 (pag. 221–395)
- *Head First Design Patterns* — cap. 1, 4, 5, 6, 8, 9, 10

---

## Riepilogo

- I pattern comportamentali definiscono la comunicazione e la collaborazione tra oggetti
- 11 pattern GoF, dalla catena di handler alla visita di strutture
- La scelta dipende da: chi deve sapere cosa, quando, e se l'operazione è reversibile
- Molti sono già built-in nelle API standard (Iterator, Observer/EventListener)
- Observer, Strategy e Command sono i più frequenti nella pratica

---

## Domande di verifica

1. Qual è la differenza tra State e Strategy?
2. In quale situazione useresti Mediator invece di Observer?
3. Elenca tre pattern comportamentali che supportano il principio Open/Closed.
4. **(Scelta multipla)** Il `java.util.Iterator` è un'implementazione del pattern:
   - a) Visitor
   - b) Iterator ✓
   - c) Template Method
   - d) Composite

<details>
<summary>Risposte attese</summary>

1. State: il comportamento cambia automaticamente in base allo stato interno dell'oggetto stesso (la transizione è gestita internamente). Strategy: il client sceglie esplicitamente quale algoritmo/comportamento usare, e l'oggetto non cambia strategia da solo.
2. Mediator è preferibile quando molti oggetti si conoscono reciprocamente e le interazioni diventano una rete intricata M×N. Observer è più adatto per notifiche uno-a-molti dove il soggetto non deve conoscere gli observer. In una chat con 50 utenti che possono messaggiarsi a vicenda, Mediator centralizza la logica; in un sistema di eventi dove un ordine notifica spedizione, email, contabilità, Observer è più naturale.
3. Strategy (nuovi algoritmi senza modificare il client), Command (nuovi comandi senza modificare il chiamante), Visitor (nuove operazioni su strutture esistenti senza modificare le classi).
4. b)

</details>
