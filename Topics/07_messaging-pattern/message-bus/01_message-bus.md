# Message Bus

← [Publish-Subscribe](../publish-subscribe/01_publish-subscribe.md) | [Command Message →](../command-message/01_command-message.md)

---

## Introduzione e motivazioni

Il **Message Bus** è un'infrastruttura di comunicazione condivisa che permette a componenti eterogenei di comunicare attraverso un canale comune. È il backbone del sistema — tutti i componenti si connettono al bus e comunicano attraverso di esso. Il bus si occupa del routing, della trasformazione dei messaggi, e della garanzia di delivery, esonerando i componenti da queste responsabilità.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Message Bus** | Canale di comunicazione condiviso tra tutti i componenti |
| **ESB** | Enterprise Service Bus — implementazione enterprise del pattern |
| **Topic** | Canale logico sul bus per un tipo di messaggio |
| **Adapter** | Connettore che adatta un componente legacy al bus |
| **Message Broker** | Il software che implementa il bus (Kafka, RabbitMQ, etc.) |

---

## Come funziona

```mermaid
flowchart TD
    subgraph Message Bus
        BUS[Message Bus\nKafka / RabbitMQ\nAzure Service Bus]
    end

    OS[Order Service] <-->|order-events| BUS
    PS[Payment Service] <-->|payment-events| BUS
    IS[Inventory Service] <-->|inventory-events| BUS
    NS[Notification Service] <-->|consume all| BUS
    AS[Analytics Service] <-->|consume all| BUS
    LEG[Legacy ERP\n+ Adapter] <-->|order-events| BUS

    note1[Ogni componente\nconosce solo il bus\nnon gli altri\ncomponenti] -.-> BUS
```

---

## Esempi di codice

```java
// *** MESSAGE BUS con Spring Cloud Stream — astrazione sul broker ***

// CONFIGURAZIONE (application.yml) — si cambia il broker senza toccare il codice
/*
spring:
  cloud:
    stream:
      bindings:
        order-events-out:
          destination: order-events
          contentType: application/json
        payment-events-in:
          destination: payment-events
          group: order-service
      kafka:
        binder:
          brokers: kafka:9092
*/

// PRODUCER — pubblica sul bus senza conoscere i dettagli del broker
@Service
public class OrderBusPublisher {

    // StreamBridge è l'astrazione sul bus — funziona con Kafka, RabbitMQ, SQS
    @Autowired private StreamBridge streamBridge;

    public void publishOrderConfirmed(Order order) {
        OrderConfirmedEvent event = new OrderConfirmedEvent(
            order.getId(),
            order.getCustomerId(),
            order.getTotalAmount(),
            Instant.now()
        );
        // "order-events-out" è il binding — il broker è configurato esternamente
        streamBridge.send("order-events-out", event);
    }
}

// CONSUMER — si iscrive al bus tramite il binding
@Component
public class PaymentEventConsumer {

    // Function<Input, Output> — Spring Cloud Stream gestisce il ciclo di vita
    @Bean
    public Consumer<PaymentCompletedEvent> handlePaymentCompleted() {
        return event -> {
            log.info("Received payment completed for order {}", event.getOrderId());
            orderService.markPaymentCompleted(event.getOrderId(), event.getPaymentId());
        };
    }
}

// ADAPTER per sistema legacy — adatta il formato del vecchio ERP al bus
@Component
public class LegacyErpAdapter {

    @Autowired private StreamBridge streamBridge;

    // Riceve dal legacy ERP (file XML su FTP o chiamata SOAP)
    // Converte nel formato standard del bus
    @Scheduled(fixedDelay = 5000)
    public void pollErpAndPublish() {
        List<ErpOrderXml> erpOrders = erpConnector.pollNewOrders();

        for (ErpOrderXml xml : erpOrders) {
            // Converte dal formato legacy al formato del bus
            OrderCreatedEvent event = ErpOrderMapper.toEvent(xml);
            streamBridge.send("order-events-out", event);
            erpConnector.markAsProcessed(xml.getId());
        }
    }
}
```

---

## Caso d'uso reale

**Contesto:** Azure Service Bus in architetture enterprise ibride.  
Una grande banca italiana usa Azure Service Bus come Message Bus per integrare 15 sistemi eterogenei: core banking IBM (legacy COBOL), mobile banking app (microservizi Java), sistema anti-frode (C++ real-time), reporting regolatorio (Python batch), e partner di pagamento esterni (PSD2 API). Il bus gestisce 50.000 messaggi/secondo durante i picchi. L'adapter pattern permette di connettere il sistema COBOL (che non supporta Kafka) tramite un adapter che fa polling dal database COBOL e pubblica sul bus.

---

## Confronto: Message Bus vs Direct Communication

| Aspetto | Message Bus | Direct HTTP/RPC |
|---------|-------------|----------------|
| **Accoppiamento** | Minimo — solo al bus | Alto — ogni servizio conosce gli altri |
| **Resilienza** | Alta — il bus bufferizza | Bassa — crash a cascata |
| **Latenza** | Media-alta (asincrono) | Bassa (sincrono) |
| **Debugging** | Complesso (asincrono) | Semplice |
| **Ideal for** | Integrazione enterprise, sistemi eterogenei | API interne, bassa latenza |

---

## Best practice

1. **Schema condiviso per i messaggi** — tutti i componenti sul bus devono accordarsi sullo schema dei messaggi (Schema Registry).
2. **Versioning dei messaggi** — i messaggi devono essere versionati per supportare l'evoluzione senza rompere i consumer.
3. **Ownership dei topic** — ogni topic deve avere un chiaro owner che ne gestisce lo schema e la retention.
4. **Monitoring del bus** — monitorare: lag dei consumer, dead letter queue, throughput per topic.
5. **Non usare il bus per comunicazione sincrona request-reply** — il bus è asincrono; per request-reply usare il pattern apposito (Request-Reply su bus con correlation ID).

---

## Anti-pattern e errori comuni

1. **God bus:** usare un singolo bus per tutto — anche per comunicazione intra-service che dovrebbe essere diretta → collo di bottiglia, accoppiamento a un singolo punto di failure.
2. **Messaggi con logica:** inserire business logic nel bus (routing logic nel broker) invece che nei consumer → il broker diventa un'applicazione, non un'infrastruttura.
3. **Nessun governance degli schemi:** chiunque può pubblicare messaggi in qualsiasi formato → i consumer si rompono a ogni cambio → chaos.

---

## Riferimenti

- *Enterprise Integration Patterns* — Gregor Hohpe, Bobby Woolf, "Message Bus"
- *Building Microservices* — Sam Newman, O'Reilly 2021, cap. 4
- Azure Service Bus documentation — docs.microsoft.com/azure/service-bus

---

## Riepilogo

- Message Bus: backbone condiviso — tutti i componenti comunicano attraverso di esso
- Disaccoppiamento massimo: i componenti conoscono solo il bus, non gli altri componenti
- Adapter pattern per integrare sistemi legacy che non supportano il bus nativamente
- Schema Registry per la governance degli schemi condivisi
- Non usare il bus per tutto — per comunicazioni intra-service dirette usare HTTP

---

## Domande di verifica

1. Qual è la differenza tra un Message Bus e un Message Router?
2. Quando è appropriato usare un ESB (Enterprise Service Bus) e quando è preferibile Kafka?
3. **(Scelta multipla)** Un componente legacy non supporta Kafka. Come si integra nel Message Bus?
   - a) Si riscrive il componente legacy per supportare Kafka
   - b) Si crea un Adapter che fa da bridge tra il legacy e il bus ✓
   - c) Il componente legacy non può essere integrato
   - d) Si usa HTTP invece del bus per quel componente
4. Progetta il Message Bus per un sistema ospedaliero: 6 sistemi da integrare (cartella clinica, laboratorio, farmacia, radiologia, fatturazione, pronto soccorso). Definisci i topic principali, i publisher e subscriber per ogni topic.

<details>
<summary>Risposte attese</summary>

1. **Message Bus** è l'infrastruttura — il canale condiviso attraverso cui tutti i componenti comunicano; è implementato da un software broker (Kafka, RabbitMQ, etc.) e si occupa di trasporto, buffering, e garanzia di delivery; non contiene logica applicativa. **Message Router** è un componente applicativo che decide **dove** instradare un messaggio in base al suo contenuto; vive sopra il bus — usa il bus come infrastruttura di trasporto; contiene logica di routing (regole, condizioni). In sintesi: il bus è il trasporto; il router è la logica di instradamento che usa il trasporto. Un Message Router può essere un consumer che legge da un topic del bus e pubblica su topic diversi in base al contenuto del messaggio.
2. **ESB (Enterprise Service Bus)** è appropriato quando: (1) si devono integrare sistemi legacy eterogenei (SOAP, EDI, flat files, proprietario) che richiedono trasformazione dei messaggi; (2) si lavora in un contesto enterprise con governance centralizzata, audit, e SLA contrattuali; (3) il numero di sistemi da integrare è limitato (10-50); (4) la latenza non è critica (secondi, non millisecondi). **Kafka** è preferibile quando: (1) si ha un'architettura a microservizi moderna con servizi che parlano già JSON/Avro; (2) il throughput è alto (milioni di messaggi/secondo); (3) si ha bisogno di event sourcing o replay degli eventi; (4) la latenza deve essere bassa (millisecondi); (5) si vuole scalabilità orizzontale massiva. Molte architetture ibride usano entrambi: ESB per i sistemi legacy, Kafka per i microservizi moderni.
3. b)
4. Message Bus per sistema ospedaliero: **Topic 1: `patient-admission`** — Publisher: Pronto Soccorso (nuova ammissione), Admin (pianificata); Subscriber: Cartella Clinica (crea record paziente), Fatturazione (crea pratica amministrativa), Farmacia (prepara profilo paziente). **Topic 2: `lab-results`** — Publisher: Laboratorio (risultati esami); Subscriber: Cartella Clinica (aggiorna cartella), Medico responsabile (notifica alert se fuori range), Farmacia (rivalutazione terapia se necessario). **Topic 3: `prescription-created`** — Publisher: Cartella Clinica (medico prescrive farmaco); Subscriber: Farmacia (prepara e valida disponibilità), Laboratorio (se prescrizione include esami). **Topic 4: `radiology-report`** — Publisher: Radiologia (referto disponibile); Subscriber: Cartella Clinica (aggiunge referto), Medico (notifica referto pronto). **Topic 5: `patient-discharge`** — Publisher: Reparto (dimissione); Subscriber: Farmacia (chiude prescrizioni attive), Laboratorio (chiude richieste pendenti), Fatturazione (avvia processo di fatturazione), Cartella Clinica (chiude episodio). **Topic 6: `billing-events`** — Publisher: Fatturazione (fattura emessa, pagamento ricevuto); Subscriber: Cartella Clinica (aggiorna stato amministrativo), Admin (report). **Adapter per sistemi legacy**: i sistemi legacy (cartella clinica spesso è su AS/400 o sistemi proprietari) richiedono adapter custom.

</details>
