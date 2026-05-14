# Messaging Pattern — Prerequisiti

← [Indice](./00_indice.md) | [Pipe and Filter →](./pipe-and-filter/01_pipe-and-filter.md)

---

## Conoscenze richieste

Prima di affrontare i Messaging Pattern è necessario avere:

### Fondamentali di messaggistica
- Differenza tra comunicazione **sincrona** (HTTP/RPC) e **asincrona** (message broker)
- Concetti di **Producer**, **Consumer**, **Broker**, **Queue**, **Topic**
- **Exactly-once**, **At-least-once**, **At-most-once** delivery semantics

### Tematiche precedenti consigliate
- [Architettura Event-Driven](../04_architettura-event-driven/00_indice.md) — basi di event bus e event streaming
- [Microservizi — Database Pattern](../06_architettura-microservices/database-pattern/01_introduzione.md) — CQRS e Saga usano messaging

### Strumenti
- Almeno uno tra: **Apache Kafka**, **RabbitMQ**, **Azure Service Bus**, **AWS SQS**
- Docker per eseguire Kafka o RabbitMQ in locale
