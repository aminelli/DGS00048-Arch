# 04 — Prerequisiti: Architettura Event-Driven

## Conoscenze richieste

| Area | Livello | Perché serve |
|------|---------|--------------|
| Three-Tier / Client-Server | Base | Il modello base da cui si evolve |
| OOP — interfacce, polimorfismo | Intermedio | Gli handler sono polimorfici |
| Concorrenza (Thread, CompletableFuture) | Base | Gli eventi sono processati in modo asincrono |
| Messaging di base (code, topic) | Concettuale | Pub/Sub, broker |
| DDD — Domain Events | Consigliato | Event-Driven si sposa con DDD |

## Terminologia preliminare

- **Evento:** fatto immutabile che è già accaduto nel sistema
- **Producer:** chi emette l'evento
- **Consumer:** chi lo riceve e lo elabora
- **Broker:** intermediario che disaccoppia producer e consumer
- **Choreography:** i servizi reagiscono autonomamente agli eventi
- **Orchestration:** un coordinatore centrale dirige il flusso

## Prerequisiti del corso

- ✅ Completato: [03 — Architetture Client/Server](../03_architetture-client-server/00_indice.md)
- ✅ Completato: [02 — Domain Driven Design](../02_domain-driven-design/00_indice.md)
