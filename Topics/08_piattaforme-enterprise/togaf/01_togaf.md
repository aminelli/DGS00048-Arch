# TOGAF — The Open Group Architecture Framework

← [Prerequisiti](../00_prerequisiti.md) | [Zachman →](../zachman/01_zachman.md)

---

## Introduzione e motivazioni

**TOGAF** (The Open Group Architecture Framework) è il framework di architettura enterprise più adottato al mondo. Fornisce un **metodo strutturato** (l'ADM — Architecture Development Method) e un **vocabolario comune** per progettare, pianificare, implementare e governare l'architettura IT di un'organizzazione. Nasce dalla necessità di rispondere a una domanda ricorrente nelle grandi organizzazioni: "Come allineiamo la strategia di business con le scelte tecnologiche in modo sistematico e ripetibile?"

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **ADM** | Architecture Development Method — ciclo iterativo di 9 fasi |
| **Architecture Domain** | Uno dei 4 domini: Business, Data, Application, Technology |
| **Stakeholder** | Persona o gruppo con interesse nell'architettura |
| **Architecture Vision** | Descrizione di alto livello dello stato futuro desiderato |
| **Architecture Repository** | Repository centrale di artefatti architetturali riusabili |
| **EA Capability** | La capacità organizzativa di fare Enterprise Architecture |
| **Building Block** | Componente riusabile dell'architettura (ABB o SBB) |
| **Gap Analysis** | Confronto tra architettura AS-IS e TO-BE |

---

## Come funziona: il ciclo ADM

```mermaid
flowchart TD
    PRELIM([Fase Preliminare\nSetup EA Capability]) --> A

    A[Fase A\nArchitecture Vision\n'Dove vogliamo andare?'] --> B
    B[Fase B\nBusiness Architecture\n'Come funziona il business?'] --> C
    C[Fase C\nInformation Systems\nData + Application Architecture] --> D
    D[Fase D\nTechnology Architecture\n'Quale infrastruttura?'] --> E
    E[Fase E\nOpportunities & Solutions\n'Come ci arriviamo?'] --> F
    F[Fase F\nMigration Planning\n'Quando e in quale ordine?'] --> G
    G[Fase G\nImplementation Governance\n'Stiamo rispettando l\'architettura?'] --> H
    H[Fase H\nArchitecture Change Management\n'Come gestiamo i cambiamenti?'] --> RM

    RM[Requirements Management\n'asse centrale di tutto il ciclo'] -.->|alimenta e riceve da| A
    RM -.->|alimenta e riceve da| B
    RM -.->|alimenta e riceve da| C
    RM -.->|alimenta e riceve da| D

    H -->|ciclo successivo| A

    style RM fill:#f9f,stroke:#333
```

---

## I 4 Domini Architetturali

```mermaid
flowchart TD
    BA[Business Architecture\nProcessi, funzioni, organizzazione\nCapabilità di business\nFlussi di valore]
    DA[Data Architecture\nModelli dati, flussi informativi\nGestione master data\nData governance]
    AA[Application Architecture\nPortfolio applicativo\nInterazioni tra applicazioni\nServizi e API]
    TA[Technology Architecture\nInfrastruttura IT\nReti, server, cloud\nStandard tecnologici]

    BA --> DA
    BA --> AA
    DA --> TA
    AA --> TA
```

I 4 domini si leggono **dall'alto verso il basso**: la Business Architecture guida le scelte di Data e Application Architecture, che a loro volta determinano la Technology Architecture. La direzione opposta indica vincoli tecnologici che risalgono.

---

## Esempi di codice

```java
// TOGAF non produce codice diretto — produce Artefatti architetturali.
// Questo esempio mostra come TOGAF impatta la struttura del codice
// attraverso le sue decisioni architetturali.

// -----------------------------------------------------------------------
// ARTEFATTO TOGAF: Application Component Catalog (Fase C)
// Documenta le applicazioni e le loro responsabilità
// -----------------------------------------------------------------------

/**
 * TOGAF Application Component: OrderManagementSystem
 * Domain: Application Architecture
 * Owner: Commerce Business Unit
 * Classification: Core Business System
 * Interfaces: OrderAPI (REST), OrderEvents (Kafka)
 */
public interface OrderManagementSystem {

    // TOGAF Logical Service: CreateOrder
    // Consumer: CustomerPortal, MobileApp
    Order createOrder(CreateOrderRequest request);

    // TOGAF Logical Service: GetOrderStatus
    // Consumer: CustomerPortal, CustomerSupport
    OrderStatus getOrderStatus(String orderId);

    // TOGAF Integration Point: OrderCreated (Event)
    // Consumers: Inventory, Shipping, Notification, Analytics
    // Channel: Kafka topic 'order-events'
}

// -----------------------------------------------------------------------
// ARTEFATTO TOGAF: Gap Analysis (Fase E)
// Confronto AS-IS vs TO-BE
// -----------------------------------------------------------------------

/**
 * TOGAF Gap Analysis Output:
 *
 * AS-IS: OrderService chiama direttamente InventoryService via HTTP (tight coupling)
 * TO-BE: OrderService pubblica OrderCreatedEvent; InventoryService si iscrive
 *
 * Gap: Manca il message broker Kafka
 * Action: Fase F — Migration Plan Q2 2025, team Platform Engineering
 * Risk: Latenza aumenta da 5ms (HTTP) a 30ms (Kafka) — accettabile per questo dominio
 */

// -----------------------------------------------------------------------
// TOGAF Architecture Repository Pattern in codice:
// Building Blocks riusabili
// -----------------------------------------------------------------------

// Architecture Building Block (ABB): "Event-Driven Integration"
// Può essere istanziato come Solution Building Block (SBB) in ogni servizio

public abstract class EventDrivenService {

    // SBB standard per tutti i microservizi (da TOGAF SBB Catalog)
    protected final EventPublisher publisher;      // Kafka
    protected final MetricsRegistry metrics;       // Micrometer + Prometheus
    protected final DistributedTracer tracer;      // OpenTelemetry

    // Pattern TOGAF: ogni servizio segue le stesse convenzioni architetturali
    protected void publishEvent(DomainEvent event) {
        // Standard aziendale TOGAF: tutti gli eventi devono avere correlation ID
        String correlationId = tracer.currentSpan().getTraceId();
        publisher.publish(event.topic(), event.withCorrelationId(correlationId));
        metrics.increment("events.published", "type", event.eventType());
    }
}

// TOGAF Governance Check: Architecture Compliance Review
// Verifica che il codice rispetti i principi architetturali definiti in TOGAF
public class ArchitectureComplianceChecker {

    // Principio TOGAF #7: "Tutti i servizi devono esporre health check"
    public boolean checkHealthEndpointPresent(Class<?> serviceClass) {
        return Arrays.stream(serviceClass.getMethods())
            .anyMatch(m -> m.isAnnotationPresent(GetMapping.class) &&
                          m.getAnnotation(GetMapping.class).value()[0].equals("/health"));
    }

    // Principio TOGAF #12: "Nessuna dipendenza circolare tra moduli"
    public List<String> findCircularDependencies(DependencyGraph graph) {
        return graph.findCycles(); // Implementazione con DFS
    }
}
```

---

## Caso d'uso reale

**Contesto:** ING Bank — Trasformazione Agile con TOGAF.  
ING Bank ha usato TOGAF come framework di governance durante la sua trasformazione verso un modello Agile (Spotify Model con Squads e Tribes). Il problema: come garantire coerenza architetturale tra 350+ squad autonome? Soluzione TOGAF: (1) **Fase Preliminare** — definita l'EA Capability con un Architecture Board; (2) **Architecture Repository** — catalog di Building Blocks approvati (es. "ogni squad DEVE usare Kafka per eventi, Kubernetes per deployment, Prometheus per monitoring"); (3) **Fase G (Governance)** — Architecture Compliance Review automatizzata nei pipeline CI/CD: il codice che non rispetta gli standard viene bloccato prima del merge; (4) **Fase H** — le eccezioni alle regole vengono gestite tramite ADR (Architecture Decision Records) approvati dall'Architecture Board. Risultato: 350 team autonomi, coerenza architetturale garantita, nessun monolite di governance centrale.

---

## Confronto: TOGAF vs altri framework enterprise

| Framework | Focus | Origine | Punti di forza | Limiti |
|-----------|-------|---------|---------------|--------|
| **TOGAF** | Processo ADM + governance | The Open Group, 1995 | Adozione mondiale, flessibile | Complesso, pesante |
| **Zachman** | Ontologia (classificazione) | John Zachman, 1987 | Completezza concettuale | Non prescrive il processo |
| **ArchiMate** | Linguaggio di modellazione | The Open Group | Notazione formale, tool support | Curva di apprendimento |
| **SAFe (EA)** | Agile at Scale | Scaled Agile Inc. | Integrazione con Agile | Commerciale, prescrittivo |
| **ITIL** | IT Service Management | AXELOS | Maturità operativa | Non è un framework EA |

---

## Best practice

1. **Iniziare dalla Business Architecture** — le decisioni tecnologiche devono seguire la strategia di business, non precederla.
2. **Architecture Repository come asset strategico** — catalogo di Building Blocks approvati → le squad non reinventano la ruota, scelgono dal catalogo.
3. **Governance leggera** — TOGAF non deve diventare un collo di bottiglia; automatizzare la compliance (linting, policy-as-code) dove possibile.
4. **ADM iterativo, non waterfall** — applicare l'ADM in cicli brevi (trimestrale) invece di un unico ciclo pluriennale.
5. **Focus sulle decisioni, non sui documenti** — produrre Architecture Decision Records (ADR) leggibili, non template di 50 pagine.

---

## Anti-pattern e errori comuni

1. **TOGAF come burocrazia:** produrre tonnellate di documenti TOGAF senza che nessuno li legga → l'architettura vive solo sulla carta; soluzione: artefatti minimi e leggibili, direttamente nel repository di codice.
2. **Architecture Board come collo di bottiglia:** ogni decisione tecnica richiede approvazione → le squad si bloccano; soluzione: delegare le decisioni al livello più basso possibile (principio di sussidiarietà), l'Architecture Board solo per le eccezioni.
3. **Ignorare la Fase H:** dopo l'implementazione, non gestire il change management → l'architettura TO-BE diventa obsoleta in 6 mesi senza un processo di aggiornamento.

---

## Riferimenti

- TOGAF Standard, Version 9.2 — The Open Group (theOpenGroup.org)
- *TOGAF 9 Foundation Study Guide* — Rachel Harrison, Van Haren Publishing
- *Enterprise Architecture at Work* — Lankhorst et al., Springer 2017
- ING Engineering Blog — "Squads, Architecture, and TOGAF" (medium.com/ing-blog)

---

## Riepilogo

- TOGAF è il framework EA più adottato al mondo — fornisce metodo (ADM) e vocabolario comune
- L'ADM è un ciclo iterativo di 9 fasi: da Architecture Vision a Change Management
- I 4 domini (Business, Data, Application, Technology) si leggono dall'alto verso il basso
- La governance non deve essere un collo di bottiglia — automatizzare la compliance dove possibile
- TOGAF non produce codice: produce decisioni architetturali che influenzano come il codice viene scritto e organizzato

---

## Domande di verifica

1. Qual è la sequenza corretta dei 4 domini architetturali TOGAF e perché hanno questa gerarchia?
2. Cosa si intende per "Architecture Building Block" e come si differenzia da un "Solution Building Block"?
3. **(Scelta multipla)** In quale fase dell'ADM si svolge la Gap Analysis (confronto AS-IS vs TO-BE)?
   - a) Fase A — Architecture Vision
   - b) Fase B — Business Architecture
   - c) Fase E — Opportunities & Solutions ✓
   - d) Fase G — Implementation Governance
4. Un team di 5 architect deve applicare TOGAF in un'azienda di 200 sviluppatori divisi in 20 squad agili. Descrivi come evitare che TOGAF diventi un collo di bottiglia burocratico.

<details>
<summary>Risposte attese</summary>

1. **Sequenza e gerarchia dei 4 domini**: Business → Data → Application → Technology. **Perché questa gerarchia?** (a) **Business Architecture per prima** perché l'IT esiste per supportare il business, non viceversa. Prima si capisce cosa deve fare il business (processi, capabilities, flussi di valore), poi si decide come strutturare i dati e le applicazioni. Esempio: se la Business Architecture identifica che il processo "Gestione Resi" è strategico, questo guida la scelta di avere un'applicazione dedicata "Returns Management System" (Application Architecture) con un proprio dominio dati separato (Data Architecture) su infrastruttura cloud dedicata (Technology Architecture). (b) **Data Architecture prima di Application Architecture** perché le applicazioni sono strumenti per gestire i dati; la struttura dei dati determina le responsabilità delle applicazioni, non il contrario. (c) **Technology Architecture per ultima** perché è un enabler, non un driver — la scelta "Kubernetes o VM?" deve seguire i requisiti delle applicazioni, non essere fatta in anticipo. **Vincoli che risalgono**: anche se la sequenza logica è top-down, i vincoli tecnologici esistenti (legacy systems, contratti cloud) alimentano in senso inverso e creano constraint sulla Business e Application Architecture.
2. **Architecture Building Block (ABB) vs Solution Building Block (SBB)**: L'**ABB** (Architecture Building Block) è un componente architetturale definito a livello astratto/logico, indipendente da prodotti specifici. Risponde alla domanda "cosa deve fare" senza specificare "come". Esempio: ABB "Message Broker" — richiede publish/subscribe, persistence, replay; non specifica se è Kafka, RabbitMQ o Azure Service Bus. Gli ABB stanno nell'Architecture Repository come standard aziendali. L'**SBB** (Solution Building Block) è l'implementazione concreta di un ABB con un prodotto specifico. Risponde alla domanda "come" con scelte concrete. Esempio: SBB "Kafka 3.5 su Kubernetes con Strimzi Operator, 3 broker, replication factor 3". Gli SBB nascono dalla scelta di un prodotto specifico per soddisfare un ABB. **Relazione**: un ABB può essere soddisfatto da più SBB alternativi; l'organizzazione mantiene un catalogo di SBB approvati (pre-valutati per sicurezza, costo, supporto) tra cui le squad scelgono.
3. c) — La **Fase E (Opportunities & Solutions)** è dove si analizza il gap tra AS-IS (architettura corrente) e TO-BE (architettura target definita nelle Fasi B, C, D). La Gap Analysis produce: (a) lista delle componenti nuove da creare; (b) lista delle componenti esistenti da modificare; (c) lista delle componenti da eliminare (retired). Da questa analisi nascono i Work Packages e le Transition Architectures (architetture intermedie per arrivare al TO-BE in step progressivi).
4. **TOGAF leggero per 20 squad agili**: **Principio guida**: minimizzare le decisioni centralizzate, massimizzare le linee guida autonomamente applicabili. **Approccio**: (1) **Architecture Repository come Golden Path**: definire un catalogo di "tecnologie approvate" che le squad usano senza chiedere permesso (Kafka per messaging, PostgreSQL per database relazionale, Kubernetes per deployment, Prometheus per monitoring). Le squad scelgono dal menu — l'approvazione è implicita. (2) **Policy-as-Code per la governance**: le regole architetturali vengono codificate come check automatici nel CI/CD pipeline (es. "ogni servizio deve avere /health endpoint", "nessuna dipendenza circolare tra moduli", "immagini Docker approvate"). Il pipeline blocca il codice non conforme senza coinvolgere un Architecture Board. (3) **Architecture Decision Records (ADR) nel repository**: ogni squad documenta le proprie decisioni architetturali in file Markdown nel repository (es. `docs/adr/001-use-kafka-for-events.md`). Revisione asincrona da parte degli architect — non blocca il delivery. (4) **Architecture Board solo per eccezioni**: l'Architecture Board si riunisce solo quando una squad vuole deviare dagli standard. Turnaround massimo: 48h. (5) **ADM trimestrale**: ciclo ADM abbreviato ogni trimestre — 1 giornata di workshop con tech lead di ogni area per aggiornare l'architettura TO-BE in base ai cambiamenti del business.

</details>
