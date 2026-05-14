# Object-Oriented Patterns — Panoramica e Classificazione

← [DIP](../principi-solid/06_dependency-inversion.md) | [Pattern Creazionali — Introduzione →](../pattern-creazionali/01_introduzione.md)

---

## Introduzione e motivazioni

Nel 1994, Erich Gamma, Richard Helm, Ralph Johnson e John Vlissides — la **Gang of Four (GoF)** — pubblicarono *"Design Patterns: Elements of Reusable Object-Oriented Software"*, catalogando **23 pattern** ricorrenti nella progettazione OO. Il libro risolse un problema critico: i programmatori reinventavano continuamente soluzioni a problemi già risolti, senza un vocabolario condiviso per comunicarle.

I design pattern non sono librerie né codice da copiare: sono **schemi di soluzione** a problemi ricorrenti di progettazione. Conoscerli permette di:
- Comunicare soluzioni in modo preciso ("usiamo un Observer qui" vs. spiegare tutto da zero)
- Evitare trappole note in soluzioni ingenue
- Leggere codice altrui più velocemente

---

## Concetti chiave

| Termine                | Definizione                                                                            |
| ---------------------- | -------------------------------------------------------------------------------------- |
| **Design Pattern**     | Soluzione riusabile e denominata a un problema ricorrente in un contesto specifico     |
| **Gang of Four (GoF)** | I 4 autori del libro fondamentale sui design pattern (Gamma, Helm, Johnson, Vlissides) |
| **Contesto**           | La situazione in cui il pattern è applicabile                                          |
| **Problema**           | La forza o la tensione di progettazione che il pattern risolve                         |
| **Soluzione**          | La struttura (classi, relazioni, collaborazioni) del pattern                           |
| **Conseguenze**        | Trade-off del pattern: cosa guadagni e cosa perdi applicandolo                         |

---

## Come funziona — Classificazione GoF

I 23 pattern sono divisi in **3 famiglie** in base allo **scopo**:

```mermaid
flowchart TD
    GoF[23 Pattern GoF] --> C[Creazionali\n5 pattern]
    GoF --> S[Strutturali\n7 pattern]
    GoF --> B[Comportamentali\n11 pattern]

    C --> FM[Factory Method]
    C --> AF[Abstract Factory]
    C --> BU[Builder]
    C --> PR[Prototype]
    C --> SI[Singleton]

    S --> AD[Adapter]
    S --> BR[Bridge]
    S --> CO[Composite]
    S --> DE[Decorator]
    S --> FA[Façade]
    S --> FL[Flyweight]
    S --> PX[Proxy]

    B --> CH[Chain of Responsibility]
    B --> CM[Command]
    B --> IT[Iterator]
    B --> ME[Mediator]
    B --> MM[Memento]
    B --> OB[Observer]
    B --> ST[State]
    B --> SY[Strategy]
    B --> TM[Template Method]
    B --> VI[Visitor]
    B --> IN[Interpreter]
```

### Tabella riepilogativa

| Famiglia            | Scopo                                                                       | Pattern                                                                                                                         |
| ------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Creazionali**     | Gestire la creazione degli oggetti, disaccoppiando chi crea da come si crea | Factory Method, Abstract Factory, Builder, Prototype, Singleton                                                                 |
| **Strutturali**     | Comporre classi e oggetti in strutture più grandi mantenendo flessibilità   | Adapter, Bridge, Composite, Decorator, Façade, Flyweight, Proxy                                                                 |
| **Comportamentali** | Definire comunicazioni e responsabilità tra oggetti                         | Chain of Responsibility, Command, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor, Interpreter |

---

## La struttura di ogni pattern GoF

Ogni pattern GoF è descritto secondo uno schema uniforme:

1. **Nome** e classificazione
2. **Scopo**: cosa fa il pattern in una frase
3. **Detto anche**: alias del pattern
4. **Motivazione**: scenario concreto che giustifica il pattern
5. **Applicabilità**: quando usarlo
6. **Struttura**: class diagram
7. **Partecipanti**: ruoli delle classi
8. **Collaborazioni**: come i partecipanti interagiscono
9. **Conseguenze**: pro e contro
10. **Implementazione**: note di realizzazione
11. **Codice di esempio**
12. **Usi noti**: esempi in librerie reali
13. **Pattern correlati**

---

## Caso d'uso reale

I pattern GoF sono ovunque nel codice che usiamo ogni giorno:

| Pattern        | Dove lo trovi                                                     |
| -------------- | ----------------------------------------------------------------- |
| Iterator       | `java.util.Iterator`, `IEnumerable<T>` in C#                      |
| Observer       | Event system di Java Swing, `IObservable<T>` in .NET Rx           |
| Decorator      | `java.io.InputStream` → `BufferedInputStream` → `DataInputStream` |
| Singleton      | `Runtime.getRuntime()` in Java                                    |
| Factory Method | `Calendar.getInstance()` in Java                                  |
| Proxy          | Spring AOP, Hibernate lazy loading                                |
| Command        | `Runnable`/`Callable` in Java, `ICommand` in WPF                  |
| Composite      | DOM HTML, `java.awt.Component`                                    |

---

## Confronto con altri cataloghi di pattern

| Catalogo                                           | Ambito                              | Riferimento                          |
| -------------------------------------------------- | ----------------------------------- | ------------------------------------ |
| **GoF**                                            | Design OO a livello di classe       | *Design Patterns* (1994)             |
| **POSA** (Pattern-Oriented Software Architecture)  | Pattern architetturali e di sistema | Buschmann et al. (1996)              |
| **EIP** (Enterprise Integration Patterns)          | Integrazione e messaggistica        | Hohpe & Woolf (2003)                 |
| **PEAA** (Patterns of Enterprise App Architecture) | Architetture applicative enterprise | Martin Fowler (2002)                 |
| **Cloud Design Patterns**                          | Sistemi cloud e microservices       | Microsoft (aggiornato continuamente) |

---

## Best practice

1. **Impara il problema prima del pattern:** non applicare un pattern perché "si usa"; applicalo perché risolve un problema specifico che hai davanti.
2. **Conosci i pattern correlati:** spesso due pattern si usano insieme (es. Composite + Iterator, Command + Memento per undo/redo).
3. **Non usare i pattern come obiettivo:** "voglio usare un Observer qui" è l'approccio sbagliato. L'approccio corretto è "ho un problema di notifica one-to-many → potrebbe servire un Observer".
4. **Adatta il pattern al linguaggio:** i pattern GoF nascono dal C++; in Java e C# alcuni si implementano in modo diverso (es. Singleton con `enum` in Java).
5. **Leggi le "conseguenze" di ogni pattern:** ogni pattern ha trade-off. Scegliere uno implica accettare i suoi svantaggi.

---

## Anti-pattern e errori comuni

1. **Pattern mania (patternitis):** usare pattern ovunque per dimostrare conoscenza. Un `if` semplice è meglio di un Command + Chain of Responsibility se il problema non lo giustifica.
2. **Ignorare le conseguenze:** applicare un Singleton senza considerare i problemi di testing e stato globale.
3. **Confondere i livelli:** usare pattern GoF (design) per risolvere problemi architetturali (che richiedono pattern architetturali come MVC, CQRS, ecc.).

---

## Riferimenti

- *Design Patterns: Elements of Reusable Object-Oriented Software* — Gamma, Helm, Johnson, Vlissides (GoF, 1994)
- *Head First Design Patterns* (2ª ed.) — Freeman & Robson (2020) — versione più accessibile
- *Refactoring to Patterns* — Joshua Kerievsky (2004)

---

## Riepilogo

- I 23 pattern GoF sono il catalogo di riferimento per il design OO
- Divisi in 3 famiglie: Creazionali (5), Strutturali (7), Comportamentali (11)
- Un pattern è una soluzione a un problema ricorrente in un contesto specifico
- I pattern GoF sono ovunque nelle librerie standard di Java e .NET
- Ogni pattern ha conseguenze: pro e contro da valutare
- L'obiettivo è risolvere problemi, non applicare pattern

---

## Domande di verifica

1. Quali sono le 3 famiglie di pattern GoF e cosa distingue ciascuna?
2. Perché i design pattern non sono librerie di codice?
3. **(Scelta multipla)** Quale pattern GoF trovi nell'implementazione di `java.io.BufferedInputStream`?
   - a) Proxy
   - b) Adapter
   - c) Decorator ✓
   - d) Composite
4. Un collega propone di "usare il pattern Singleton per il logger". Quali conseguenze dovresti discutere prima di accettare?

<details>
<summary>Risposte attese</summary>

1. **Creazionali**: gestiscono la creazione degli oggetti, disaccoppiando chi crea da come si crea. **Strutturali**: compongono classi e oggetti in strutture più grandi. **Comportamentali**: definiscono comunicazioni e responsabilità tra oggetti a runtime.
2. Perché un pattern è uno schema concettuale (struttura di classi, relazioni, dinamiche di collaborazione) applicabile a un contesto. Non è codice copiabile: va adattato al problema specifico, al linguaggio e ai vincoli del sistema.
3. c) `BufferedInputStream` avvolge un `InputStream` aggiungendo buffering senza modificare l'interfaccia originale — è Decorator.
4. Conseguenze da discutere: difficoltà di testing (stato globale, impossibile mockare senza DI); accoppiamento implicito; problemi in ambienti multi-classloader (Java); problemi di thread safety se non gestiti. Alternativa: iniettare il logger tramite DIP.

</details>
