# Guida alla Scelta dei Messaging Pattern

← [Message Filter](../message-filter/01_message-filter.md) | [Enterprise Integration →](../../08_piattaforme-enterprise/00_indice.md)

---

## Introduzione

Questa guida aiuta a scegliere il messaging pattern più adatto al proprio scenario. I 10 pattern della sezione non si escludono a vicenda — spesso la soluzione ottimale combina più pattern. La flowchart e le tabelle seguenti guidano nella scelta, prima identificando il tipo di problema, poi confrontando le opzioni disponibili.

---

## Albero decisionale

```mermaid
flowchart TD
    START([Nuovo requisito\ndi comunicazione]) --> Q1{Il mittente ha bisogno\ndella risposta per proseguire?}

    Q1 -->|Sì| Q2{Il sistema usa già\nun message broker?}
    Q1 -->|No - fire and forget| Q3{Un consumer o più?}

    Q2 -->|Sì| RR[Request-Reply\nsul broker]
    Q2 -->|No| HTTP[HTTP REST\npiù semplice]

    Q3 -->|Un consumer| Q4{Garantire processing\nuna volta sola?}
    Q3 -->|Più consumer| Q5{I consumer fanno\ncose diverse?}

    Q4 -->|Sì| P2P[Point-to-Point\nQueue]
    Q4 -->|No| EV[Event Message\nThin Event]

    Q5 -->|Sì, ogni uno elabora tutto| PS[Publish-Subscribe\nTopic con groupId diversi]
    Q5 -->|Sì, si dividono il carico| P2P2[Point-to-Point\nCompeting Consumers]
    Q5 -->|Sì, tramite un bus comune| MB[Message Bus\nastrazione su broker]

    P2P --> EXTRAS{Serve trasformazione\no routing?}
    PS --> EXTRAS

    EXTRAS -->|Routing per contenuto| MR[+ Message Router]
    EXTRAS -->|Trasformazione step| PF[+ Pipe and Filter]
    EXTRAS -->|Filtraggio subscriber| MF[+ Message Filter]
    EXTRAS -->|Disaccoppio complesso| ME[+ Message Endpoint]
    EXTRAS -->|Saga/compensazione| CM[+ Command Message]
```

---

## Tavola comparativa: tutti i 10 pattern

| Pattern               | Mittente | Destinatari    | Direzione | Risposta    | Caso d'uso tipico               |
| --------------------- | -------- | -------------- | --------- | ----------- | ------------------------------- |
| **Point-to-Point**    | 1        | 1 (del gruppo) | →         | No          | Task queue, work distribution   |
| **Publish-Subscribe** | 1        | N (tutti)      | →         | No          | Notifiche eventi di dominio     |
| **Message Bus**       | N        | N              | ↔         | No          | Integrazione sistemi eterogenei |
| **Command Message**   | 1        | 1              | →         | Facoltativa | Saga, operazioni compensabili   |
| **Event Message**     | 1        | N              | →         | No          | Domain events, audit, reazioni  |
| **Request-Reply**     | 1        | 1              | ⇄         | Sì          | Validazione, autenticazione     |
| **Message Router**    | 1        | 1 (scelto)     | →         | No          | Routing per tipo/contenuto      |
| **Message Filter**    | 1        | 0 o 1          | →         | No          | Subscriber selettivi            |
| **Message Endpoint**  | —        | 1              | —         | No          | Adattatore canale↔business      |
| **Pipe and Filter**   | 1        | 1              | →→→       | No          | ETL, validazione a step         |

---

## Matrice di selezione: asse Coupling × Latenza

```mermaid
quadrantChart
    title Coupling vs Latenza dei Pattern
    x-axis Bassa Latenza --> Alta Latenza
    y-axis Basso Coupling --> Alto Coupling

    quadrant-1 Semplice ma dipendente
    quadrant-2 Da evitare
    quadrant-3 Ideale
    quadrant-4 Resiliente ma complesso

    Point-to-Point: [0.25, 0.35]
    Publish-Subscribe: [0.3, 0.2]
    Message Bus: [0.35, 0.25]
    Command Message: [0.3, 0.4]
    Event Message: [0.3, 0.15]
    Request-Reply: [0.7, 0.45]
    Message Router: [0.45, 0.3]
    Message Filter: [0.2, 0.2]
    Pipe and Filter: [0.5, 0.3]
```

---

## Scegliere in base al requisito

### Requisito: "Elabora ogni task una sola volta tra N worker"
→ **Point-to-Point** con consumer group e partitioning.  
Garantisce che un messaggio sia elaborato da un solo consumer del gruppo.

---

### Requisito: "Quando accade X, N servizi diversi devono reagire"
→ **Publish-Subscribe** + **Event Message**.  
Il publisher pubblica un Domain Event; ogni subscriber ha il proprio `groupId` e reagisce indipendentemente.

---

### Requisito: "Devo eseguire un'operazione in 5 step con compensazione"
→ **Command Message** + Saga Pattern.  
Ogni step invia un comando; se uno step fallisce, si inviano comandi di compensazione in ordine inverso.

---

### Requisito: "Devo integrare 3 sistemi legacy con schemi diversi"
→ **Message Bus** + **Message Router** + **Pipe and Filter**.  
Il Bus astrae il broker; il Router instrada ai sistemi giusti; la Pipeline trasforma i dati tra i formati.

---

### Requisito: "Ho bisogno della risposta prima di continuare"
→ **Request-Reply** (se già su broker) oppure **HTTP REST** (se non si ha un broker).  
Request-Reply su broker quando la resilienza del broker è necessaria; HTTP altrimenti.

---

### Requisito: "I miei consumer devono ricevere solo i messaggi rilevanti"
→ **Message Filter** + **RecordFilterStrategy** oppure **Kafka Streams filter()**.  
Filter lato broker per la massima efficienza; Interest Filter nell'applicazione per regole dinamiche.

---

## Combinazioni frequenti

| Scenario                   | Pattern combinati                                    |
| -------------------------- | ---------------------------------------------------- |
| Microservices event-driven | Event Message + Publish-Subscribe + Message Filter   |
| Saga orchestrata           | Command Message + Request-Reply (per i singoli step) |
| ETL pipeline               | Pipe and Filter + Message Router + Message Endpoint  |
| Bus di integrazione        | Message Bus + Message Router + Message Filter        |
| Competing consumers        | Point-to-Point + Message Endpoint                    |

---

## Criteri di selezione rapida

| Se hai bisogno di…                                         | Usa               |
| ---------------------------------------------------------- | ----------------- |
| Garantire che esattamente un consumer elabori il messaggio | Point-to-Point    |
| Notificare N sistemi senza conoscerli                      | Publish-Subscribe |
| Risposta sincrona su infrastruttura asincrona              | Request-Reply     |
| Notificare un fatto accaduto                               | Event Message     |
| Ordinare un'azione (con possibile compensazione)           | Command Message   |
| Trasformare in più step con sostituzione facile            | Pipe and Filter   |
| Scegliere il destinatario in base al contenuto             | Message Router    |
| Ricevere solo messaggi di interesse                        | Message Filter    |
| Disaccoppiare canale da business logic                     | Message Endpoint  |
| Integrare sistemi eterogenei tramite bus comune            | Message Bus       |

---

## Riferimenti

- *Enterprise Integration Patterns* — Gregor Hohpe, Bobby Woolf, Addison-Wesley 2003
- *Designing Event-Driven Systems* — Ben Stopford, O'Reilly 2018
- *Designing Distributed Systems* — Brendan Burns, O'Reilly 2018
- *Microservices Patterns* — Chris Richardson, Manning 2019

---

## Riepilogo della tematica 07 — Messaging Pattern

- I 10 pattern coprono le dimensioni fondamentali: canale (P2P, Pub/Sub, Bus), messaggio (Command, Event, Request-Reply), routing (Router, Filter), pipeline (Pipe and Filter) e endpoint (Message Endpoint)
- Point-to-Point e Publish-Subscribe sono i fondamentali — gli altri pattern si appoggiano su di essi
- Command vs Event: il comando ordina un'azione futura; l'evento notifica un fatto passato
- Request-Reply aggiunge semantica sincrona a un'infrastruttura asincrona — usare con consapevolezza del costo in latenza
- I pattern si combinano: non scegliere uno solo ma orchestrarli per soddisfare requisiti complessi

---

## Domande di verifica finali

1. Un team deve implementare un flusso dove: (a) un ordine viene creato; (b) il magazzino verifica la disponibilità; (c) se disponibile, si avvia la spedizione; (d) se non disponibile, si notifica il cliente. Quale combinazione di pattern useresti?
2. Quando è preferibile usare HTTP REST invece di Request-Reply su messaging?
3. **(Scelta multipla)** Qual è la differenza principale tra Event Message e Command Message?
   - a) L'Event Message ha un payload più grande
   - b) Il Command Message richiede una risposta, l'Event Message no
   - c) L'Event Message descrive un fatto passato; il Command Message richiede un'azione futura ✓
   - d) Non c'è differenza pratica
4. Il tuo sistema usa Publish-Subscribe ma alcuni subscriber ricevono il 95% dei messaggi che non li interessano. Come miglioreresti l'architettura?

<details>
<summary>Risposte attese</summary>

1. **Flusso ordine con verifica disponibilità**: Pattern combination: (a) **Event Message** — `OrderCreatedEvent` pubblicato dopo la creazione dell'ordine; (b) **Request-Reply** — l'orchestratore richiede la verifica disponibilità al magazzino e aspetta la risposta (necessaria per decidere il passo successivo); oppure **Command Message** — `CheckInventoryCommand` al magazzino, risposta come evento (`InventoryAvailableEvent` o `InventoryUnavailableEvent`); (c) **Command Message** — `InitiateShipmentCommand` al servizio spedizioni se disponibile; (d) **Event Message** + **Publish-Subscribe** — `InventoryUnavailableEvent` al Notification Service per la notifica al cliente. Schema Saga: OrderService → CheckInventoryCommand → [InventoryAvailableEvent → InitiateShipmentCommand] o [InventoryUnavailableEvent → NotifyCustomerCommand].
2. **HTTP REST vs Request-Reply su messaging**: Preferire **HTTP REST** quando: (a) la latenza è critica (< 100ms) — HTTP locale è 5-10ms, messaging è 20-50ms+; (b) non si ha già un message broker nell'infrastruttura — aggiungere un broker solo per Request-Reply è overhead eccessivo; (c) l'API è esposta a client esterni (mobile, web, terze parti) — HTTP è lo standard universale; (d) il team non ha esperienza con messaging — la complessità operativa di Kafka/RabbitMQ è alta; (e) le operazioni sono semplici CRUD senza necessità di buffering. Preferire **Request-Reply su messaging** quando: (a) si ha già un broker e si vuole evitare un secondo protocollo; (b) la resilienza del broker è necessaria (il receiver può essere temporaneamente down — il broker bufferizza); (c) si vuole osservabilità unificata (tutti i messaggi nel broker sono tracciabili).
3. c)
4. **Ottimizzare Pub/Sub con subscriber che scartano il 95%**: Causa del problema: topic troppo generico con troppi tipi di evento mescolati. **Soluzione 1 — Topic separation**: dividere `all-events` in topic per tipo: `order-events`, `user-events`, `inventory-events`. Ogni subscriber si iscrive solo al topic rilevante → nessun filtering applicativo. **Soluzione 2 — Message Filter lato broker (Kafka Streams)**: aggiungere un layer di Kafka Streams che filtra e pubblica su topic dedicati prima che i subscriber finali consumino. **Soluzione 3 — RecordFilterStrategy**: se non si può cambiare la topologia dei topic, configurare un RecordFilterStrategy per ogni consumer group → il filtering avviene nel consumer thread (ma il messaggio ha già attraversato la rete). **Raccomandazione**: 95% di scarto è molto alto → la priorità è evitare il trasferimento di rete. Topic separation o Kafka Streams filter sono le soluzioni corrette. RecordFilterStrategy è un palliativo.

</details>
