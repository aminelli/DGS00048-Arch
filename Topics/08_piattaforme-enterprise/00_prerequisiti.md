# Prerequisiti — Piattaforme Enterprise

← [Indice](./00_indice.md) | [TOGAF →](./togaf/01_togaf.md)

---

## Conoscenze richieste

Prima di affrontare questa tematica, lo studente deve conoscere:

- **Architettura Software di base** — differenza tra pattern architetturale e design pattern; layered architecture, microservizi
- **Business Process** — comprensione dei processi aziendali e dei flussi di valore
- **IT Governance** — concetti base di governance IT (ITIL, COBIT sono un plus)
- **UML** — saper leggere diagrammi di classe, sequenza e componenti

## Conoscenze consigliate

- Esperienza in progetti di integrazione tra sistemi eterogenei
- Familiarità con concetti di Data Architecture (database, data warehouse, MDM)
- Conoscenza base di BPMN per la modellazione dei processi business

## A chi è rivolto

Questa tematica è pensata per:

- **Enterprise Architect** o aspiranti tali
- **Solution Architect** che lavorano in organizzazioni medio-grandi
- **Tech Lead** coinvolti in programmi di trasformazione digitale
- **CTO / VP Engineering** che devono comunicare con il business

---

## Contestualizzazione nel corso

```mermaid
flowchart LR
    OOP[01 OOP/OOD] --> DDD[02 DDD]
    DDD --> MS[06 Microservices]
    MS --> MSG[07 Messaging]
    MSG --> ENT[08 Enterprise\n← Sei qui]

    ENT -.->|"TOGAF guida la\ngovernance di tutti\ni layer precedenti"| OOP
```

I framework enterprise non sostituiscono le architetture software studiate nelle tematiche precedenti — le **inquadrano** in un contesto organizzativo e strategico più ampio.
