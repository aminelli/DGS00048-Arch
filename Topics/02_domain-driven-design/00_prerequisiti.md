# Prerequisiti — Domain-Driven Design

## Conoscenze richieste

| Area | Livello richiesto | Dove approfondire |
|------|-------------------|-------------------|
| OOP e principi SOLID | Avanzato | `../01_architettura-oop-ood/` |
| Design Pattern GoF (Creazionali, Strutturali) | Intermedio | `../01_architettura-oop-ood/` |
| UML: class diagram, sequence diagram | Base | Qualsiasi manuale UML 2.x |
| Architettura layered (UI/Service/Domain/Infrastructure) | Base | — |
| Concetto di transazione ACID | Base | — |

## Concetti da padroneggiare prima di iniziare

- **Separation of Concerns:** la logica di business deve essere separata dall'infrastruttura
- **Immutabilità:** Value Object e Domain Event sono immutabili — capire perché è importante
- **Invarianti:** condizioni che devono sempre essere vere per un oggetto (Aggregate le garantisce)
- **Interfacce vs implementazioni:** Repository è un'interfaccia nel domain layer

## Strumenti utili

- Java 17+ o C# 10+ per il codice degli esempi
- Diagrammi UML (PlantUML o draw.io) per visualizzare i Bounded Context
- *Domain-Driven Design* — Eric Evans (il "Blue Book") come riferimento principale
