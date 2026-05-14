# Principi SOLID — Introduzione

← [Prerequisiti](../00_prerequisiti.md) | [SRP →](02_single-responsibility.md)

---

## Introduzione e motivazioni

Negli anni '90, lo sviluppo software OOP era spesso afflitto da codice rigido, fragile e difficile da mantenere: una modifica in un punto del sistema rompeva tutto il resto, aggiungere funzionalità richiedeva di toccare decine di classi, e i test erano praticamente impossibili.

Robert C. Martin ("Uncle Bob") ha formalizzato 5 principi di progettazione — raccolti nell'acronimo **SOLID** — che, se applicati insieme, producono sistemi:
- **Facili da modificare** (un cambiamento tocca pochi punti)
- **Facili da estendere** (si aggiunge comportamento senza toccare il codice esistente)
- **Facili da testare** (le dipendenze sono invertite e iniettabili)
- **Facili da capire** (ogni componente ha un'unica, chiara responsabilità)

---

## Concetti chiave

| Acronimo | Principio | Autore originale |
|----------|-----------|-----------------|
| **S** | Single Responsibility Principle | Robert C. Martin |
| **O** | Open/Closed Principle | Bertrand Meyer (1988) |
| **L** | Liskov Substitution Principle | Barbara Liskov (1987) |
| **I** | Interface Segregation Principle | Robert C. Martin |
| **D** | Dependency Inversion Principle | Robert C. Martin |

> L'acronimo SOLID è stato formalizzato da Robert C. Martin nell'articolo *"Design Principles and Design Patterns"* (2000) e poi nel libro *Agile Software Development, Principles, Patterns, and Practices* (2002).

---

## Come funziona

I 5 principi non sono regole da applicare meccanicamente, ma **linee guida complementari** che si rinforzano a vicenda. Violare uno spesso porta a violare gli altri.

```mermaid
flowchart TD
    S[SRP\nUna sola responsabilità] --> manutenibilità
    O[OCP\nAperto/Chiuso] --> estendibilità
    L[LSP\nSostituzione di Liskov] --> correttezza
    I[ISP\nSegregazione interfacce] --> flessibilità
    D[DIP\nInversione dipendenze] --> testabilità

    manutenibilità --> SOLID_design[Sistema SOLID]
    estendibilità --> SOLID_design
    correttezza --> SOLID_design
    flessibilità --> SOLID_design
    testabilità --> SOLID_design
```

---

## Caso d'uso reale

**Contesto:** un team di sviluppo in una fintech mantiene un sistema di pagamenti cresciuto organicamente in 5 anni. Ogni nuova funzionalità richiede settimane di lavoro perché il codice è rigidamente accoppiato: la classe `PaymentProcessor` è responsabile di validazione, calcolo commissioni, notifiche email, scrittura su DB e logging.

**Problema:** un cambio nel provider email ha richiesto di modificare `PaymentProcessor`, causando regressioni nel calcolo commissioni non correlate.

**Soluzione:** applicando SOLID, il team ha decomposto `PaymentProcessor` in classi specializzate (`PaymentValidator`, `FeeCalculator`, `NotificationService`, `PaymentRepository`), ciascuna con una singola responsabilità e dipendente da astrazioni. Il tempo di sviluppo di nuove feature si è ridotto del 40%.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **SOLID** | Design modulare, testabile, estendibile | Richiede disciplina; può portare a over-engineering se applicato rigidamente |
| **GRASP** (General Responsibility Assignment Software Patterns) | Più orientato all'assegnazione di responsabilità nel design OO | Meno noto, meno tooling |
| **Pragmatic OOP** (nessun principio esplicito) | Veloce inizialmente | Debito tecnico elevato, difficile manutenzione nel lungo periodo |

---

## Best practice

1. **Applicare SOLID gradualmente:** non riscrivere tutto; applicare i principi man mano che si modificano le classi esistenti (Boy Scout Rule).
2. **Non usare SOLID come dogma:** in sistemi piccoli o script usa-e-getta, la rigidità di SOLID può essere controproducente.
3. **Usare i principi come checklist di review:** durante la code review, verificare sistematicamente se una classe viola uno dei 5 principi.
4. **Combinare con i pattern GoF:** i design pattern sono l'implementazione concreta dei principi SOLID (es. Strategy implementa OCP, Abstract Factory implementa DIP).
5. **Scrivere test prima (TDD):** i principi SOLID emergono naturalmente dal Test-Driven Development, perché il codice non testabile è quasi sempre un segnale di violazione di DIP o SRP.

---

## Anti-pattern e errori comuni

1. **God Class (viola SRP):** una singola classe che sa fare tutto. Sintomi: nomi come `Manager`, `Utility`, `Helper`; metodi non correlati tra loro; file da migliaia di righe.
2. **Ereditarietà forzata (viola LSP):** sottoclassi che fanno override di metodi base rompendo il contratto. Sintomi: `throw new NotImplementedException()` negli override.
3. **Dipendenze concrete ovunque (viola DIP):** `new ConcreteService()` nel costruttore invece di ricevere un'interfaccia. Rende impossibile il mocking nei test.

---

## Riferimenti

- *Agile Software Development, Principles, Patterns, and Practices* — Robert C. Martin (2002)
- *Clean Architecture* — Robert C. Martin (2017)
- Martin, R.C. — *"Design Principles and Design Patterns"* (2000): https://staff.cs.utu.fi/~jounsmed/doos_06/material/DesignPrinciplesAndPatterns.pdf
- *Effective Java* (3ª ed.) — Joshua Bloch, cap. 4

---

## Riepilogo

- SOLID è un acronimo di 5 principi di progettazione OOP formulati da Robert C. Martin
- I principi mirano a produrre codice manutenibile, estendibile, testabile e comprensibile
- Ogni principio è complementare agli altri: violare uno porta spesso a violare gli altri
- SOLID non è un dogma: va applicato con giudizio in base al contesto
- I design pattern GoF sono le implementazioni concrete dei principi SOLID
- TDD e SOLID si rinforzano a vicenda

---

## Domande di verifica

1. Qual è l'obiettivo principale dei principi SOLID?
2. Un programmatore dice: "SOLID serve solo per sistemi grandi". Sei d'accordo? Argomenta la risposta.
3. Quale principio SOLID viene violato da una classe che gestisce sia la logica di business che la scrittura su database?
4. **(Scelta multipla)** L'acronimo SOLID è stato formalizzato da:
   - a) Barbara Liskov
   - b) Robert C. Martin ✓
   - c) Erich Gamma
   - d) Bertrand Meyer

<details>
<summary>Risposte attese</summary>

1. Produrre sistemi software manutenibili, estendibili, testabili e comprensibili nel tempo, riducendo il costo delle modifiche.
2. Non del tutto: SOLID è più critico in sistemi grandi e longevi, ma anche nei sistemi piccoli un'applicazione almeno di SRP e DIP riduce il debito tecnico. Nei sistemi usa-e-getta può invece essere eccessivo.
3. Il **Single Responsibility Principle (SRP)**: la classe ha più di una ragione per cambiare (cambio regole di business + cambio schema DB).
4. b) Robert C. Martin

</details>
