# 03 — Architetture Client/Server

## Struttura del modulo

| # | File | Descrizione | Tempo |
|---|------|-------------|-------|
| 00 | [Prerequisiti](00_prerequisiti.md) | Conoscenze necessarie | — |
| **two-tier** | | | |
| 01 | [Architettura Two-Tier](two-tier/01_architettura-two-tier.md) | Client + Database Server | 1.5h |
| **three-tier** | | | |
| 02 | [Architettura Three-Tier](three-tier/01_architettura-three-tier.md) | Presentation + Business + Data | 2h |
| **confronto** | | | |
| 03 | [Confronto e Criteri di Scelta](confronto-modelli/01_confronto-e-criteri-di-scelta.md) | Quando usare quale modello | 1h |

**Totale stimato: ~4.5h**

---

## Obiettivi di apprendimento

Al termine di questo modulo saprai:

- Distinguere architettura two-tier da three-tier e n-tier
- Identificare i layer di una applicazione three-tier
- Scegliere il modello corretto in base ai requisiti
- Riconoscere i limiti e i trade-off di ogni modello

---

## Percorso consigliato

```mermaid
flowchart LR
    A[Two-Tier\nClient ↔ DB] --> B[Three-Tier\nUI + Logic + Data]
    B --> C[Confronto\nCriteri di scelta]
    C --> D[Event-Driven →]
```
