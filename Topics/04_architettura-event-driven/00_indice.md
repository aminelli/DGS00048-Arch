# 04 — Architettura Event-Driven

## Struttura del modulo

| # | File | Descrizione | Tempo |
|---|------|-------------|-------|
| 00 | [Prerequisiti](00_prerequisiti.md) | Conoscenze necessarie | — |
| **caratteristiche** | | | |
| 01 | [Caratteristiche principali](caratteristiche/01_caratteristiche-principali.md) | Disaccoppiamento, asincronia, reattività | 1.5h |
| **event-driven-pattern** | | | |
| 02 | [Panoramica pattern](event-driven-pattern/01_panoramica.md) | I 4 pattern event-driven | 1h |
| **event-mediator** | | | |
| 03 | [Event Mediator](event-mediator/01_event-mediator-pattern.md) | Orchestrazione centralizzata | 1.5h |
| **event-broker** | | | |
| 04 | [Event Broker](event-broker/01_event-broker-pattern.md) | Choreography via broker | 1.5h |
| **broadcast** | | | |
| 05 | [Broadcast](broadcast/01_broadcast-pattern.md) | Fan-out, pub/sub | 1h |
| **polling** | | | |
| 06 | [Polling](polling/01_polling-pattern.md) | Short polling, long polling, SSE | 1h |
| **tavola-comparativa** | | | |
| 07 | [Guida alla scelta](tavola-comparativa/01_guida-alla-scelta.md) | Criteri e decision tree | 1h |

**Totale stimato: ~8.5h**

---

## Obiettivi di apprendimento

Al termine di questo modulo saprai:

- Definire l'architettura event-driven e quando adottarla
- Distinguere Event Mediator da Event Broker
- Implementare pub/sub e broadcast in Java
- Scegliere il pattern corretto con un decision tree

---

## Percorso consigliato

```mermaid
flowchart LR
    A[Caratteristiche] --> B[Panoramica]
    B --> C[Mediator]
    B --> D[Broker]
    B --> E[Broadcast]
    B --> F[Polling]
    C & D & E & F --> G[Guida alla scelta]
```
