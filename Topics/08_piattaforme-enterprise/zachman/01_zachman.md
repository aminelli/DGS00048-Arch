# Zachman Framework

← [TOGAF](../togaf/01_togaf.md) | [README del corso](../../README.md)

---

## Introduzione e motivazioni

Il **Zachman Framework** è un'**ontologia** dell'architettura enterprise — non un processo (come TOGAF) ma una **tassonomia** che classifica qualsiasi artefatto architetturale in una matrice 6×6. Creato da John Zachman nel 1987 (IBM Systems Journal), rimane il framework concettuale più influente nell'Enterprise Architecture. La sua domanda fondamentale: "Esiste un insieme completo e universale di categorie per descrivere un'architettura?"

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Ontologia** | Sistema di classificazione — non processo, non metodo |
| **Righe (Perspectives)** | 6 livelli organizzativi: da Executive a Implementor |
| **Colonne (Abstractions)** | 6 interrogativi fondamentali: What, How, Where, Who, When, Why |
| **Cella** | Intersezione riga × colonna — un artefatto specifico |
| **Primitivo** | Artefatto che risponde a UNO solo degli interrogativi (cella singola) |
| **Composito** | Artefatto che combina più primitive (più colonne) — es. un'applicazione |

---

## La Matrice 6×6

```mermaid
flowchart LR
    subgraph COLONNE["COLONNE — I 6 Interrogativi"]
        C1[What\nCosa\nEntità/Dati]
        C2[How\nCome\nFunzioni/Processi]
        C3[Where\nDove\nReti/Luoghi]
        C4[Who\nChi\nPersone/Ruoli]
        C5[When\nQuando\nCicli/Tempi]
        C6[Why\nPerché\nMotivazioni/Obiettivi]
    end

    subgraph RIGHE["RIGHE — I 6 Livelli (Perspectives)"]
        R1[Row 1 — Executive\nScope / Contesto]
        R2[Row 2 — Business Management\nBusiness Model]
        R3[Row 3 — Architect\nSystem Model]
        R4[Row 4 — Engineer\nTechnology Model]
        R5[Row 5 — Technician\nDetailed Representation]
        R6[Row 6 — Enterprise\nFunctioning Enterprise]
    end
```

---

## La Matrice Completa

| | **What** (Entità) | **How** (Funzioni) | **Where** (Reti) | **Who** (Persone) | **When** (Tempo) | **Why** (Motivazioni) |
|---|---|---|---|---|---|---|
| **R1 Executive** | Inventario delle cose importanti per il business | Lista dei processi di business | Lista delle sedi operative | Lista delle unità organizzative | Lista degli eventi di business | Lista degli obiettivi strategici |
| **R2 Business Mgmt** | Entity-Relationship semantico (concetti di business) | Diagramma BPMN dei processi | Diagramma della rete logistica | Diagramma org + ruoli | Diagramma del ciclo di vita del business | Business Plan, BSC |
| **R3 Architect** | Logical Data Model | DFD / Architettura Applicativa | Architettura Distribuita (nodi logici) | Architecture Security (ruoli e permessi) | Processing Structure (workflow, state machine) | Business Rule Model |
| **R4 Engineer** | Physical Data Model | Specifiche di sistema / Pseudocodice | Technology Architecture (LAN/WAN, cloud) | Human Interface Design | Control Structure (scheduler, timing) | Rule Specifications |
| **R5 Technician** | Definizioni dati (DDL, schema) | Programmi / Codice sorgente | Network Architecture (IP, protocolli) | Security Architecture (utenti, certificati) | Schedule / Timing definitivo | Rule Implementation |
| **R6 Enterprise** | Dati reali nel sistema in produzione | Funzioni in esecuzione | Nodi fisici operativi | Persone che usano il sistema | Risultati temporali reali | Obiettivi raggiunti |

---

## Esempi di codice

```java
// Zachman non produce codice direttamente — classifica gli artefatti.
// Questo esempio mostra come applicare la lente Zachman a un sistema reale.

// -----------------------------------------------------------------------
// APPLICARE ZACHMAN: analisi di un sistema di e-commerce
// -----------------------------------------------------------------------

// RIGA 1 — EXECUTIVE (Scope)
// What: Ordini, Clienti, Prodotti, Pagamenti, Spedizioni
// How: Acquisizione ordine, Fulfillment, Gestione resi
// Who: Cliente, Operatore magazzino, Manager
// Why: Aumentare ricavi del 20% YoY, NPS > 60

// RIGA 2 — BUSINESS MANAGEMENT (Business Model)
// What: Entity-Relationship concettuale

/**
 * [ZACHMAN R2-WHAT] Entità di business:
 * Cliente --1:N-- Ordine --1:N-- Prodotto
 * Ordine --1:1-- Pagamento
 * Ordine --1:1-- Spedizione
 *
 * [ZACHMAN R2-HOW] Processo di business (BPMN):
 * Cliente sceglie prodotti → aggiunge al carrello → checkout
 * → verifica disponibilità → processa pagamento
 * → genera ordine → spedisce → notifica cliente
 *
 * [ZACHMAN R2-WHY] Regole di business:
 * - Sconto 10% per ordini > €100
 * - Reso gratuito entro 30 giorni
 * - Pagamento entro 48h o ordine cancellato
 */

// RIGA 3 — ARCHITECT (System Model)
// What: Logical Data Model

@Entity
@Table(name = "orders")
public class Order {  // [ZACHMAN R3-WHAT] Logical entity

    @Id
    private String id;

    @ManyToOne
    private Customer customer;  // Relazione logica, non SQL

    @OneToMany(cascade = CascadeType.ALL)
    private List<OrderLine> lines;

    @Enumerated(EnumType.STRING)
    private OrderStatus status;  // [ZACHMAN R3-WHEN] stati del ciclo di vita

    // [ZACHMAN R3-WHY] Business rule applicata nell'entità
    public boolean isEligibleForDiscount() {
        return totalAmount() > 100.0;
    }
}

// RIGA 4 — ENGINEER (Technology Model)
// How: Specifiche tecniche del sistema

/**
 * [ZACHMAN R4-HOW] Architettura applicativa:
 * OrderController (REST API) → OrderService → OrderRepository (JPA)
 * OrderService → KafkaTemplate (OrderCreatedEvent)
 * OrderService → PaymentGatewayClient (Stripe REST)
 *
 * [ZACHMAN R4-WHERE] Technology Architecture:
 * - Kubernetes cluster (3 nodi) su AWS EKS
 * - RDS PostgreSQL (Multi-AZ)
 * - Kafka su MSK (3 broker, eu-west-1)
 *
 * [ZACHMAN R4-WHO] Security model:
 * - OAuth 2.0 / JWT per autenticazione customer
 * - API Key per servizi interni
 * - RBAC: ROLE_CUSTOMER, ROLE_OPERATOR, ROLE_ADMIN
 */

// RIGA 5 — TECHNICIAN (Detailed Representation)
// What: Schema fisico del database

/**
 * [ZACHMAN R5-WHAT] DDL fisico:
 *
 * CREATE TABLE orders (
 *   id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
 *   customer_id UUID NOT NULL REFERENCES customers(id),
 *   status     VARCHAR(20) NOT NULL DEFAULT 'PENDING',
 *   created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
 *   total_cents INT NOT NULL CHECK (total_cents >= 0)
 * );
 * CREATE INDEX idx_orders_customer_id ON orders(customer_id);
 * CREATE INDEX idx_orders_status ON orders(status);
 */

// RIGA 6 — ENTERPRISE (Functioning Enterprise)
// Il sistema in produzione — non si documenta, si osserva!
// [ZACHMAN R6-WHAT] Il database PostgreSQL con i dati reali
// [ZACHMAN R6-HOW] I processi Java in esecuzione su Kubernetes
```

---

## Caso d'uso reale

**Contesto:** US Federal Government — Federal Enterprise Architecture Framework (FEAF).  
Il governo federale americano ha adottato Zachman come base per il FEAF (Federal Enterprise Architecture Framework) nella fine degli anni '90. Il problema: 200+ agenzie federali usavano sistemi incompatibili, con duplicazione massiva di infrastrutture. Usando la lente Zachman: (R1) **Executive** — mappatura delle funzioni federali (Defence, Treasury, Health, etc.); (R2) **Business** — processi comuni identificati tra agenzie (es. "gestione identità cittadino" è la stessa in 50 agenzie); (R3) **Architect** — modello dati condiviso tra agenzie; (R4) **Engineer** — Standard tecnologici comuni (es. SOA con Web Services); (R5) **Technician** — specifiche di interoperabilità. Risultato: identificazione di 200M$ di duplicazioni eliminabili; standard comuni di interoperabilità tra agenzie.

---

## Confronto: Zachman vs TOGAF

| Aspetto | Zachman | TOGAF |
|---------|---------|-------|
| **Natura** | Ontologia (classificazione) | Framework processuale |
| **Risponde a** | "Cosa è un'architettura?" | "Come si fa un'architettura?" |
| **Output** | Matrice di classificazione | Artefatti per fase ADM |
| **Processo** | Non prescrive un processo | ADM in 9 fasi |
| **Flessibilità** | Assoluta — classifica qualsiasi approccio | Strutturata ma adattabile |
| **Usare per** | Audit, completezza, comunicazione | Progetto EA end-to-end |
| **Combinare?** | Sì — Zachman classifica gli artefatti TOGAF | Sì — TOGAF usa Zachman come lente di completezza |

---

## Best practice

1. **Non compilare tutta la matrice** — 36 celle completate al 100% è un progetto da anni. Scegliere le celle strategiche per l'obiettivo corrente.
2. **Usare Zachman per gap analysis** — "Abbiamo documentato R3-What ma mai R3-Why (le business rules logiche) → gap critico".
3. **Rispettare la separazione delle colonne** — "How" descrive solo i processi, non i dati (quello è "What"). Confondere le colonne è l'errore più comune.
4. **Combinare con TOGAF** — Zachman classifica cosa produrre; TOGAF dice quando e come produrlo durante l'ADM.
5. **Leggere verticalmente** — leggere la colonna "What" dall'alto verso il basso mostra come il concetto business "Cliente" si trasforma in entità logica, poi in tabella fisica, poi in dati reali.

---

## Anti-pattern e errori comuni

1. **Confondere "colonne" con "domini":** trattare Zachman come se "What" = Data Architecture, "How" = Application Architecture → si mappa un solo livello (es. solo R4 Engineer) perdendo la dimensione verticale che è il valore principale del framework.
2. **Usare Zachman come checklist burocratica:** compilare tutte le 36 celle per ogni progetto → costo enorme senza valore proporzionale; usarlo come lente di analisi, non come template da riempire.
3. **Ignorare le righe alte (R1, R2):** iniziare da R3/R4 (tecnico) senza la visione Executive e Business → il sistema tecnico non è allineato alla strategia.

---

## Riferimenti

- John A. Zachman, "A Framework for Information Systems Architecture", IBM Systems Journal, Vol. 26, No. 3, 1987
- *Enterprise Architecture: The Business Value of Enterprise Architecture* — Scott Bernard, Authorhouse 2012
- Zachman International — zachman.com (ontologia ufficiale aggiornata)
- *TOGAF and Zachman: A Comparison* — The Open Group White Paper

---

## Riepilogo

- Zachman è un'ontologia (sistema di classificazione), non un processo come TOGAF
- La matrice 6×6: 6 interrogativi (What/How/Where/Who/When/Why) × 6 prospettive (Executive→Enterprise)
- Ogni cella è un "primitivo" — un artefatto che risponde a un solo interrogativo da una prospettiva specifica
- Non si compila tutta la matrice — si scelgono le celle rilevanti per l'obiettivo
- Zachman e TOGAF si complementano: Zachman classifica cosa produrre, TOGAF dice quando e come

---

## Domande di verifica

1. Qual è la differenza fondamentale tra un framework ontologico come Zachman e un framework processuale come TOGAF?
2. Perché la colonna "Why" (Motivazioni) è spesso la più trascurata in un'analisi enterprise e quali rischi comporta questa omissione?
3. **(Scelta multipla)** In quale cella della matrice Zachman si trova il DDL fisico di un database (CREATE TABLE...)?
   - a) R3 (Architect) - What
   - b) R4 (Engineer) - What
   - c) R5 (Technician) - What ✓
   - d) R6 (Enterprise) - What
4. Un team di architect deve verificare se l'architettura di un sistema legacy è completa e allineata al business. Descrivi come usare la matrice Zachman come strumento di gap analysis, specificando quali celle controllare e in quale ordine.

<details>
<summary>Risposte attese</summary>

1. **Ontologia vs Framework processuale**: Un'**ontologia** risponde alla domanda "Cosa è?" — fornisce un sistema di classificazione e un vocabolario per descrivere la realtà. Zachman dice: "Qualsiasi artefatto architetturale può essere classificato in una delle 36 celle della matrice". Non dice come produrlo, non prescrive un ordine, non specifica deliverable. È come la tavola periodica degli elementi: classifica tutto il possibile, ma non dice come fare chimica. Un **framework processuale** risponde alla domanda "Come si fa?" — prescrive un metodo, una sequenza di passi, dei deliverable per ogni fase. TOGAF dice: "Per fare Enterprise Architecture, segui queste 9 fasi ADM in questo ordine, producendo questi artefatti". **Implicazioni pratiche**: (a) Zachman può classificare gli artefatti prodotti da qualsiasi metodologia (TOGAF, SAFe, RUP) — è universale; (b) TOGAF non ti dice se hai documentato tutti gli aspetti (è Zachman a dirti questo); (c) si usano insieme: TOGAF per il processo, Zachman come checklist di completezza.
2. **Colonna "Why" trascurata — Rischi**: La colonna "Why" (Motivazioni) risponde alla domanda "Perché esiste questo sistema/processo/componente?". A livello R1 (Executive): obiettivi strategici. A livello R2 (Business): business rules e politiche. A livello R3 (Architect): business rule model (logica aziendale). A livello R4 (Engineer): specifiche delle regole. A livello R5 (Technician): implementazione delle regole nel codice. **Perché è trascurata**: è la più astratta e meno tangibile — non ha un diagramma standard come ER o BPMN; le business rules sono spesso implicite, nella testa dei key user, non documentate. **Rischi dell'omissione**: (a) **Regole nei silos**: le business rules finiscono sparse nel codice (if/else) senza essere documentate → impossibile auditare la logica di business; (b) **Disallineamento strategico**: il sistema fa quello che il programmatore ha capito, non quello che il business vuole → gap scoperto solo in produzione; (c) **Compliance risk**: in settori regolamentati (banking, healthcare), le business rules devono essere tracciabili dalla legge fino al codice → senza "Why" documentato, audit impossibile; (d) **Rigidità**: le regole hardcodate senza documentazione sono difficili da cambiare quando la strategia evolve.
3. c) — R5 (Technician) - What. La **Riga 5 (Technician)** contiene la rappresentazione dettagliata del sistema fisico — cioè le specifiche esatte di implementazione. La **colonna What** riguarda i dati/entità. Quindi R5-What = definizioni fisiche dei dati = DDL: CREATE TABLE, indici, constraint, tipi di dato specifici del DBMS. R3-What = Logical Data Model (entità logiche con relazioni, tipo UML class diagram senza tipi fisici). R4-What = Physical Data Model (schema con tipi fisici come VARCHAR(255), INT, ma ancora database-agnostico). R5-What = DDL specifico per il DBMS target (PostgreSQL, Oracle, MySQL con la loro sintassi specifica).
4. **Zachman come gap analysis per sistema legacy**: **Obiettivo**: verificare completezza e allineamento al business. **Ordine di analisi (top-down, poi cross-colonna)**: **Step 1 — Iniziare dalla colonna "Why" (motivazioni)**: R1-Why: gli obiettivi strategici attuali del business sono documentati? R2-Why: le business rules di business sono documentate e aggiornate? R3-Why: c'è un business rule model logico? SPESSO MISSING nel legacy → primo gap critico. **Step 2 — Colonna "What" (dati) dall'alto verso il basso**: R1-What: inventario delle entità di business (Cliente, Ordine, Prodotto) — esiste? R2-What: modello concettuale ER — esiste e corrisponde alla realtà? R3-What: logical data model — corrisponde al R2? R4-What/R5-What: schema fisico — corrisponde al R3? Gap frequente: R5-What (database fisico) non corrisponde a R2-What (concetti di business) → il database ha 200 tabelle per concetti che il business vede come 10 entità. **Step 3 — Colonna "Why" vs "What" (allineamento)**: le entità del sistema (What) esistono per supportare gli obiettivi (Why)? Se ci sono tabelle senza motivazione strategica → possibile legacy tecnico da rimuovere. **Step 4 — Riga per riga (R1 vs R6 — Executive vs Reality)**: confrontare gli obiettivi dichiarati (R1-Why) con il sistema in produzione (R6-*) → il sistema supporta davvero gli obiettivi strategici? **Output della gap analysis Zachman**: mappa delle 36 celle con stato: Verde (documentato e allineato), Giallo (documentato ma non allineato), Rosso (mancante), Grigio (non applicabile). Le celle rosse nelle righe R1-R3 sono le più critiche.

</details>
