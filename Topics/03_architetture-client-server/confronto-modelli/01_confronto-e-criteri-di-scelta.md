# Confronto Modelli Client/Server e Criteri di Scelta

← [Three-Tier](../three-tier/01_architettura-three-tier.md) | [Event-Driven — Indice →](../../04_architettura-event-driven/00_indice.md)

---

## Introduzione e motivazioni

Non esiste un'architettura "migliore in assoluto": la scelta dipende dai requisiti di scalabilità, dimensione del team, complessità del dominio, vincoli di sicurezza e budget. Questo file fornisce una guida pratica per scegliere tra i modelli client/server principali.

---

## Concetti chiave

| Modello | Tier | Caratteristica distintiva |
|---------|------|--------------------------|
| **Two-Tier** | 2 | Client fat + DB server |
| **Three-Tier** | 3 | Presentation + Logic + Data separati |
| **N-Tier** | 4+ | Ulteriore separazione (es. integration layer) |
| **Microservizi** | N (distribuiti) | BC indipendenti, DB per servizio |

---

## Tabella comparativa completa

```mermaid
quadrantChart
    title Complessità vs Scalabilità dei modelli
    x-axis Complessità bassa --> Complessità alta
    y-axis Scalabilità bassa --> Scalabilità alta
    Two-Tier: [0.15, 0.15]
    Three-Tier: [0.45, 0.55]
    N-Tier: [0.65, 0.70]
    Microservizi: [0.90, 0.90]
```

| Criterio | Two-Tier | Three-Tier | N-Tier | Microservizi |
|----------|----------|-----------|--------|-------------|
| **Scalabilità** | ❌ Bassa | ✅ Buona | ✅ Buona | ✅✅ Ottima |
| **Manutenibilità** | ❌ | ✅ | ✅✅ | ✅✅ (per servizio) |
| **Sicurezza** | ❌ DB esposto | ✅ DB protetto | ✅✅ | ✅✅ Zero Trust |
| **Team size** | 1–3 dev | 3–20 dev | 10–50 dev | 50+ dev |
| **Deployment** | Semplice | Moderato | Complesso | Molto complesso |
| **Tempo al market** | ✅✅ Veloce | ✅ Veloce | ⚠️ Medio | ❌ Lento all'inizio |
| **Costo infrastruttura** | ✅ Basso | ✅ Medio | ⚠️ Alto | ❌ Molto alto |

---

## Esempi di codice

```java
// *** Decision Framework: criteri di selezione architettura ***
// Pseudocodice concettuale — non eseguibile, ma utile come checklist mentale

public class ArchitectureDecisionGuide {

    // Criterio 1: Numero utenti concorrenti
    public static String byUsers(int concurrentUsers) {
        if (concurrentUsers < 10)   return "Two-Tier — tool interno/LAN";
        if (concurrentUsers < 500)  return "Three-Tier — web/mobile enterprise";
        if (concurrentUsers < 5000) return "Three-Tier con load balancing orizzontale";
        return "N-Tier o Microservizi — scalabilità differenziata per servizio";
    }

    // Criterio 2: Complessità del dominio
    public static String byDomainComplexity(DomainComplexity complexity) {
        return switch (complexity) {
            case LOW    -> "Two-Tier o Three-Tier semplice";
            case MEDIUM -> "Three-Tier con layer DDD (Service, Repository)";
            case HIGH   -> "N-Tier o Microservizi per BC separati";
        };
    }

    // Criterio 3: Requisiti di sicurezza e compliance
    public static String bySecurity(SecurityRequirement req) {
        return switch (req) {
            case INTERNAL_ONLY -> "Two-Tier su LAN chiusa";
            case STANDARD_WEB  -> "Three-Tier con HTTPS + autenticazione";
            case PCI_DSS, HIPAA, GDPR ->
                "Three-Tier o N-Tier con: crittografia in transit e at rest, " +
                "audit log, network segmentation, WAF";
        };
    }

    // Criterio 4: Team e organizzazione
    public static String byTeam(int teamSize, boolean multipleTeams) {
        if (teamSize <= 3 && !multipleTeams) return "Two-Tier o Three-Tier semplice";
        if (teamSize <= 20)                  return "Three-Tier monolito modulare";
        if (multipleTeams)                   return "Microservizi per team ownership";
        return "N-Tier con team dedicati per layer";
    }
}

// *** Migration Path: da Two-Tier a Three-Tier ***
// Step 1: Estrai la Business Logic dal client in un Application Server
// Step 2: Sostituisci le connessioni JDBC dirette con chiamate REST all'AppServer
// Step 3: Il client diventa solo Presentation Tier

// PRIMA (Two-Tier)
// CustomerClient → JDBC → PostgreSQL

// DOPO (Three-Tier)
// CustomerClient → REST/HTTPS → CustomerService (Spring Boot) → JDBC → PostgreSQL

@RestController
@RequestMapping("/api/v1/customers")
public class CustomerController {
    private final CustomerService service;

    // Questo endpoint sostituisce le query JDBC dirette del client Two-Tier
    @GetMapping("/{id}")
    public ResponseEntity<CustomerDto> getCustomer(@PathVariable Long id) {
        return service.findById(id)
            .map(c -> ResponseEntity.ok(CustomerDto.from(c)))
            .orElse(ResponseEntity.notFound().build());
    }
}
```

---

## Caso d'uso reale

**Contesto:** migrazione da Two-Tier a Three-Tier in una catena retail.  
Un sistema di gestione ordini in VB6/SQL Server Two-Tier con 50 negozi necessitava di apertura al canale e-commerce. La migrazione è avvenuta in fasi: (1) strangler fig — nuovo Three-Tier (Spring Boot + React) costruito accanto al legacy; (2) routing graduale del traffico verso il nuovo sistema; (3) dismissione del client Two-Tier. Risultato: da 50 installazioni client da aggiornare manualmente a un unico deployment centralizzato; accesso web da qualsiasi dispositivo; scalabilità per 10.000 utenti concorrenti nel picco natalizio.

---

## Albero decisionale

```mermaid
flowchart TD
    A{Quanti utenti\nconcorrenti?} -->|< 10| B[Two-Tier\nTool interno LAN]
    A -->|10–5000| C{Complessità\ndominio?}
    A -->|> 5000| D[N-Tier o Microservizi]

    C -->|Bassa/Media| E[Three-Tier\nMonolito modulare]
    C -->|Alta o BC multipli| F{Team\nmultipli?}

    F -->|No| G[N-Tier modulare\ncon DDD]
    F -->|Sì| H[Microservizi\nallineati ai BC]

    style B fill:#fff3cd
    style E fill:#d4edda
    style D fill:#cce5ff
    style G fill:#cce5ff
    style H fill:#f8d7da
```

---

## Best practice

1. **Non scegliere i microservizi per default** — il three-tier è sufficiente per la maggior parte dei sistemi.
2. **Iniziare semplice, evolvere** — un monolite three-tier ben strutturato può essere decomposto in microservizi in un secondo momento.
3. **Il modello deve seguire l'organizzazione del team** (Conway's Law) — un team piccolo non può gestire 20 microservizi.
4. **Misurare prima di scalare** — non aggiungere tier per "scalabilità futura" mai verificata.
5. **Documentare le decisioni architetturali** con Architecture Decision Records (ADR).

---

## Anti-pattern e errori comuni

1. **Premature decomposition:** decomporre in microservizi al primo giorno senza conoscere il dominio.
2. **Distributed Monolith:** three-tier apparente ma con dipendenze forti tra servizi → worst of both worlds.
3. **Ignorare i vincoli di team:** scegliere microservizi con un team di 3 persone → overhead operativo insostenibile.

---

## Riferimenti

- *Building Microservices* — Sam Newman (cap. 1: "Microservices at Scale")
- *Software Architecture Patterns* — Mark Richards, O'Reilly
- Martin Fowler, "MonolithFirst" — martinfowler.com/bliki/MonolithFirst.html
- Microsoft Azure Architecture Center — "N-tier architecture"

---

## Riepilogo

- Two-tier: semplice, insicuro, per tool interni/LAN
- Three-tier: buon default per web/mobile enterprise fino a migliaia di utenti
- N-Tier e Microservizi: per domini complessi, team multipli, scalabilità differenziata
- Regola d'oro: iniziare semplice, misurare, evolvere
- La scelta dipende da: utenti, complessità dominio, team, budget, compliance

---

## Domande di verifica

1. Cos'è Conway's Law e come influenza la scelta dell'architettura?
2. Perché "MonolithFirst" è una strategia consigliata da Martin Fowler?
3. **(Scelta multipla)** Un team di 5 sviluppatori sta costruendo un SaaS B2B con 200 clienti aziendali e dominio di complessità media. Quale architettura è più appropriata?
   - a) Two-Tier per semplicità
   - b) Three-Tier monolito modulare ✓
   - c) 15 microservizi per ogni entità del dominio
   - d) N-Tier con 5 layer separati
4. Elenca 3 segnali che indicano che è giunto il momento di migrare da Three-Tier a Microservizi.

<details>
<summary>Risposte attese</summary>

1. Conway's Law (Melvin Conway, 1967): "Le organizzazioni che progettano sistemi sono vincolate a produrre design che sono copie delle strutture comunicative di queste organizzazioni." In pratica: se hai 3 team separati (Frontend, Backend, DBA), tenderai a produrre un'architettura a 3 layer separati. Se hai team cross-funzionali organizzati per business capability (Team Orders, Team Payment, Team Catalog), tenderai verso microservizi. La scelta dell'architettura deve quindi tenere conto dell'organizzazione del team — o viceversa, ridisegnare l'organizzazione per abilitare l'architettura desiderata (Reverse Conway Maneuver).
2. "MonolithFirst" suggerisce di iniziare con un monolite (three-tier o modulare) e decomporre in microservizi solo quando i confini del dominio sono ben compresi. Motivo: i confini sbagliati in un microservizio sono molto costosi da correggere (cambio di API, DB migration, orchestrazione distribuita). In un monolite, refactoring dei confini è un rename/move package. Solo dopo aver operato con il sistema reale per mesi/anni si capisce dove i confini naturali del dominio si trovano. Fowler stesso afferma: "quasi ogni storia di microservizi di successo inizia con un monolite che è diventato troppo grande."
3. b)
4. Segnali per migrare a Microservizi: (1) **Deployment coupling:** un cambiamento in un modulo richiede il re-deploy e ri-test dell'intero sistema — i team si bloccano a vicenda; (2) **Scaling disomogeneo:** un modulo (es. ricerca) richiede 20x le risorse di un altro (es. admin) ma non si può scalare indipendentemente; (3) **Team multipli sullo stesso codebase:** 3+ team che modificano lo stesso monolite — merge conflicts frequenti, integrazione dolorosa, ownership ambigua dei moduli; (4) Opzionale: requisiti di isolamento fault — un crash in un modulo abbatte tutto il sistema; (5) Opzionale: tecnologie diverse per BC diversi (il modulo ML deve essere Python, il modulo payment vuole Go per latenza).

</details>
