# 06 — Prerequisiti: Architettura Microservizi

## Conoscenze richieste

| Area | Livello | Perché serve |
|------|---------|--------------|
| REST API | Intermedio | I microservizi comunicano via REST/HTTP |
| Docker / container | Base | I microservizi girano in container |
| DDD — Bounded Context | Intermedio | Guida la decomposizione in microservizi |
| Event-Driven Architecture | Base | Comunicazione asincrona tra microservizi |
| SOA | Base | Confronto e differenze con microservizi |

## Terminologia preliminare

- **Microservizio:** servizio fine-grained con singola responsabilità, DB isolato, deploy indipendente
- **API Gateway:** entry point unificato per i client
- **Service Mesh:** infrastruttura di rete per comunicazione tra microservizi
- **Resilience:** capacità di tollerare i failure parziali
- **Observability:** logs + metrics + traces per comprendere lo stato del sistema

## Prerequisiti del corso

- ✅ Completato: [02 — DDD](../02_domain-driven-design/00_indice.md)
- ✅ Completato: [04 — Event-Driven](../04_architettura-event-driven/00_indice.md)
- ✅ Completato: [05 — SOA](../05_architettura-soa/00_indice.md)
