# 06 — Architettura Microservizi

## Struttura del modulo

| # | File | Descrizione | Tempo |
|---|------|-------------|-------|
| 00 | [Prerequisiti](00_prerequisiti.md) | Conoscenze necessarie | — |
| **pattern-decomposizione** | | | |
| 01 | [Introduzione](pattern-decomposizione/01_introduzione.md) | Principi di decomposizione | 1h |
| 02 | [Decompose by Capability](pattern-decomposizione/02_decompose-by-capability.md) | Decomposizione per capacità di business | 1h |
| 03 | [Decompose by Subdomain](pattern-decomposizione/03_decompose-by-subdomain.md) | Decomposizione per sottodominio DDD | 1h |
| 04 | [Strangler Fig](pattern-decomposizione/04_strangler-fig.md) | Migrazione progressiva da monolite | 1h |
| **pattern-rilascio** | | | |
| 05 | [Introduzione Rilascio](pattern-rilascio/01_introduzione.md) | Pattern di deployment | 0.5h |
| 06 | [Blue-Green](pattern-rilascio/02_blue-green.md) | Zero-downtime deployment | 1h |
| 07 | [Canary Release](pattern-rilascio/03_canary-release.md) | Rilascio progressivo con rollback | 1h |
| 08 | [Feature Toggle](pattern-rilascio/04_feature-toggle.md) | Separazione deploy da release | 1h |
| **pattern-progettazione** | | | |
| 09 | [Introduzione Progettazione](pattern-progettazione/01_introduzione.md) | Pattern di comunicazione | 0.5h |
| 10 | [API Gateway](pattern-progettazione/02_api-gateway.md) | Entry point unificato | 1h |
| 11 | [BFF](pattern-progettazione/03_bff.md) | Backend For Frontend | 1h |
| 12 | [Sidecar](pattern-progettazione/04_sidecar.md) | Proxy sidecar per cross-cutting concerns | 1h |
| 13 | [Service Mesh](pattern-progettazione/05_service-mesh.md) | Infrastruttura di comunicazione | 1h |
| **database-pattern** | | | |
| 14 | [Introduzione DB](database-pattern/01_introduzione.md) | Gestione dati in microservizi | 0.5h |
| 15 | [Database per Service](database-pattern/02_database-per-service.md) | Isolamento dei dati | 1h |
| 16 | [Shared Database](database-pattern/03_shared-database.md) | Anti-pattern e casi d'uso | 0.5h |
| 17 | [CQRS](database-pattern/04_cqrs.md) | Command Query Responsibility Segregation | 1.5h |
| 18 | [Saga](database-pattern/05_saga.md) | Transazioni distribuite | 1.5h |
| **sfide-operative** | | | |
| 19 | [Resilienza](sfide-operative/01_resilienza.md) | Circuit Breaker, Retry, Bulkhead | 1h |
| 20 | [Observability](sfide-operative/02_observability.md) | Logs, Metrics, Traces | 1h |
| 21 | [Distributed Tracing](sfide-operative/03_distributed-tracing.md) | OpenTelemetry, Jaeger | 1h |

**Totale stimato: ~20h**

---

## Percorso consigliato

```mermaid
flowchart LR
    A[Decomposizione] --> B[Rilascio]
    B --> C[Progettazione]
    C --> D[Database]
    D --> E[Sfide Operative]
```
