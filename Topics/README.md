# Corso di Architetture Software — Materiale Didattico

## Obiettivi del corso

Questo corso forma sviluppatori e tecnici senior nella valutazione, scelta e progettazione di architetture software moderne. Al termine del percorso, il partecipante sarà in grado di:

- Applicare i principi SOLID e i design pattern GoF in contesti reali
- Modellare un dominio con le tecniche di Domain-Driven Design
- Scegliere tra architetture SOA, Event-Driven e Microservices in base al contesto
- Progettare sistemi di comunicazione asincrona con i Messaging Pattern
- Orientarsi nei framework enterprise TOGAF e Zachman

**Pubblico:** sviluppatori senior con almeno 3 anni di esperienza OOP  
**Livello:** intermedio-avanzato  
**Formato:** corso in aula + dispense autosufficenti + laboratori con esempi di codice

---

## Struttura del corso

| # | Tematica | Topic principali | Ore stimate |
|---|----------|-----------------|-------------|
| 01 | [Architettura OOP/OOD](01_architettura-oop-ood/00_indice.md) | SOLID, GoF Patterns (23), Concorrenza | ~18h |
| 02 | [Domain-Driven Design](02_domain-driven-design/00_indice.md) | Principi, Tactical Patterns, Event Sourcing | ~8h |
| 03 | [Client/Server e Multi-tier](03_architetture-client-server/00_indice.md) | Two-tier, Three-tier, Confronto | ~3h |
| 04 | [Architettura Event-Driven](04_architettura-event-driven/00_indice.md) | Mediator, Broker, Broadcast, Polling | ~6h |
| 05 | [Architettura SOA](05_architettura-soa/00_indice.md) | Web Service, Principi Erl, Pattern SOA | ~6h |
| 06 | [Architettura Microservices](06_architettura-microservices/00_indice.md) | Decomposizione, Rilascio, Resilienza | ~10h |
| 07 | [Messaging Pattern](07_messaging-pattern/00_indice.md) | 10 pattern EIP, Guida alla scelta | ~8h |
| 08 | [Piattaforme Enterprise](08_piattaforme-enterprise/00_indice.md) | TOGAF, Zachman | ~3h |
| — | [Glossario](GLOSSARIO.md) | Tutti i termini e acronimi | riferimento |

**Durata totale stimata:** ~62 ore (lezioni + esercitazioni)

---

## Percorso di studio consigliato

```
01_OOP/OOD  ──►  02_DDD  ──►  03_Client/Server
                                    │
                                    ▼
                 05_SOA  ◄──  04_Event-Driven
                    │
                    ▼
             06_Microservices  ──►  07_Messaging
                                         │
                                         ▼
                                  08_Piattaforme Enterprise
```

> **Nota:** Le tematiche 04–07 sono in parte parallele e interconnesse. Si consiglia di completare OOP/OOD e DDD prima di affrontarle.

---

## Come usare il materiale

Ogni file di topic è **autosufficiente**: contiene teoria, diagrammi, codice, casi d'uso reali, best practice, anti-pattern e domande di verifica. I file sono navigabili tramite la barra `← Precedente | Successivo →` in cima a ogni documento.

### Convenzioni
- **Diagrammi:** formato Mermaid (renderizzabili su GitHub e VS Code con *Markdown Preview Enhanced*)
- **Codice:** Java o C# a seconda del contesto; sempre compilabile e commentato
- **Lingua:** italiano, salvo termini tecnici consolidati in inglese

---

## Riferimenti bibliografici generali

- *Design Patterns: Elements of Reusable Object-Oriented Software* — Gamma, Helm, Johnson, Vlissides (GoF)
- *Domain-Driven Design* — Eric Evans
- *Implementing Domain-Driven Design* — Vaughn Vernon
- *Enterprise Integration Patterns* — Gregor Hohpe, Bobby Woolf
- *Building Microservices* (2ª ed.) — Sam Newman
- *Microservices Patterns* — Chris Richardson
- *Service-Oriented Architecture: Concepts, Technology, and Design* — Thomas Erl
- *Software Architecture Patterns* — Mark Richards
- *Clean Architecture* — Robert C. Martin
