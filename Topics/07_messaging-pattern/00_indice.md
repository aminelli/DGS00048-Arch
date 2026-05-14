# Messaging Pattern — Indice

← [Distributed Tracing](../06_architettura-microservices/sfide-operative/03_distributed-tracing.md) | [Prerequisiti →](./00_prerequisiti.md)

---

## Panoramica della tematica

I **Messaging Pattern** sono i mattoni fondamentali della comunicazione asincrona tra componenti software. Derivano dal lavoro seminale di Gregor Hohpe e Bobby Woolf (*Enterprise Integration Patterns*, 2003) e sono applicabili a qualsiasi sistema che usi code di messaggi, event bus, o broker (Kafka, RabbitMQ, Azure Service Bus, AWS SQS).

---

## Struttura del modulo

| # | Argomento | Descrizione | Tempo stimato |
|---|-----------|-------------|--------------|
| 01 | [Pipe and Filter](./pipe-and-filter/01_pipe-and-filter.md) | Catena di elaborazione componibile | 1.5h |
| 02 | [Message Router](./message-router/01_message-router.md) | Instradamento messaggi in base al contenuto | 1.5h |
| 03 | [Message Endpoint](./message-endpoint/01_message-endpoint.md) | Interfaccia tra applicazione e messaging system | 1h |
| 04 | [Point-to-Point Channel](./point-to-point/01_point-to-point.md) | Canale con singolo consumer | 1h |
| 05 | [Publish-Subscribe](./publish-subscribe/01_publish-subscribe.md) | Canale con multipli consumer | 1.5h |
| 06 | [Message Bus](./message-bus/01_message-bus.md) | Backbone di integrazione condivisa | 1.5h |
| 07 | [Command Message](./command-message/01_command-message.md) | Messaggio che richiede un'azione | 1h |
| 08 | [Event Message](./event-message/01_event-message.md) | Messaggio che notifica un fatto accaduto | 1h |
| 09 | [Request-Reply](./request-reply/01_request-reply.md) | Comunicazione sincrona asincrona | 1.5h |
| 10 | [Message Filter](./message-filter/01_message-filter.md) | Selezione messaggi per interesse | 1h |
| 11 | [Guida alla scelta](./tavola-comparativa/01_guida-alla-scelta.md) | Quando usare quale pattern | 1h |

**Durata totale stimata:** ~13 ore

---

## Mappa concettuale

```mermaid
flowchart TD
    MSG[Messaging System] --> CHANNEL[Channel Patterns]
    MSG --> ROUTING[Routing Patterns]
    MSG --> CONSTRUCTION[Construction Patterns]
    MSG --> ENDPOINT[Endpoint Patterns]

    CHANNEL --> P2P[Point-to-Point]
    CHANNEL --> PUBSUB[Publish-Subscribe]
    CHANNEL --> BUS[Message Bus]

    ROUTING --> ROUTER[Message Router]
    ROUTING --> FILTER[Message Filter]
    ROUTING --> PIPE[Pipe and Filter]

    CONSTRUCTION --> CMD[Command Message]
    CONSTRUCTION --> EVT[Event Message]
    CONSTRUCTION --> REQ[Request-Reply]

    ENDPOINT --> EP[Message Endpoint]
```

---

## Prerequisiti

- Conoscenza dei principi base di messaging asincrono
- Esperienza con almeno un broker (Kafka, RabbitMQ, o simili)
- Completamento della tematica [Architettura Event-Driven](../04_architettura-event-driven/00_indice.md)

---

## Riferimenti bibliografici

- *Enterprise Integration Patterns* — Gregor Hohpe, Bobby Woolf, Addison-Wesley 2003
- Apache Kafka documentation — kafka.apache.org
- RabbitMQ documentation — rabbitmq.com
