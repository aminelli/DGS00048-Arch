# Broadcast Pattern (Pub/Sub Fan-out)

← [Event Broker](../event-broker/01_event-broker-pattern.md) | [Polling →](../polling/01_polling-pattern.md)

---

## Introduzione e motivazioni

Il **Broadcast Pattern** consegna un evento a *tutti* i subscriber simultaneamente — a differenza del Consumer Group Kafka dove ogni istanza riceve una partizione diversa, nel Broadcast *ogni* subscriber riceve una copia completa. È il modello **publish/subscribe** classico: il publisher non conosce i subscriber e ogni subscriber riceve tutti gli eventi del topic.

**Uso tipico:** cache invalidation, notifiche real-time, configurazione dinamica, dashboard live.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Publisher** | Pubblica l'evento su un canale/topic |
| **Subscriber** | Si iscrive al canale — riceve ogni evento pubblicato |
| **Fan-out** | Ogni evento viene consegnato a tutti i subscriber |
| **No persistence** | Redis pub/sub: messaggi non persistenti — se il subscriber è offline, perde il messaggio |
| **SSE / WebSocket** | Broadcast verso client browser in real-time |

---

## Come funziona

```mermaid
flowchart LR
    PUB[Publisher\nConfigService] -->|event| CH[Channel\nconfig.updated]

    CH --> S1[Subscriber\nApp Instance 1]
    CH --> S2[Subscriber\nApp Instance 2]
    CH --> S3[Subscriber\nApp Instance 3]
    CH --> S4[Subscriber\nDashboard Client]

    note1[Tutti ricevono\nla stessa copia]

    style CH fill:#fff3cd
    style S1 fill:#d4edda
    style S2 fill:#d4edda
    style S3 fill:#d4edda
    style S4 fill:#cce5ff
```

---

## Esempi di codice

```java
// *** Broadcast via Redis Pub/Sub — Cache Invalidation ***

// PUBLISHER: invalida la cache su tutte le istanze dell'applicazione
@Component
public class ConfigBroadcaster {
    private final RedisTemplate<String, String> redisTemplate;

    // Quando la configurazione cambia, notifica tutte le istanze
    public void broadcastConfigChange(String configKey) {
        ConfigChangedMessage msg = new ConfigChangedMessage(configKey, Instant.now());
        // publish invia a TUTTI i subscriber del canale "config.updated"
        redisTemplate.convertAndSend("config.updated", serialize(msg));
    }
}

// SUBSCRIBER: ogni istanza dell'app ascolta il canale
@Component
public class ConfigInvalidationSubscriber implements MessageListener {
    private final LocalConfigCache localCache;

    @Override
    public void onMessage(Message message, byte[] pattern) {
        ConfigChangedMessage msg = deserialize(message.getBody());
        // Invalida la cache locale su questa istanza
        localCache.invalidate(msg.configKey());
        log.info("Cache invalidata per: {}", msg.configKey());
    }
}

// Configurazione: registra il subscriber al canale Redis
@Configuration
public class RedisPubSubConfig {
    @Bean
    public RedisMessageListenerContainer container(
            RedisConnectionFactory factory,
            ConfigInvalidationSubscriber subscriber) {

        RedisMessageListenerContainer container = new RedisMessageListenerContainer();
        container.setConnectionFactory(factory);
        // Iscrizione al canale "config.updated"
        container.addMessageListener(subscriber,
            new PatternTopic("config.updated"));
        return container;
    }
}

// *** Broadcast verso client browser con Server-Sent Events (SSE) ***
@RestController
@RequestMapping("/api/v1/events")
public class NotificationStreamController {
    // SseEmitter per ogni client connesso
    private final Map<String, SseEmitter> emitters = new ConcurrentHashMap<>();

    // Il client si iscrive al suo stream SSE
    @GetMapping(value = "/stream/{userId}", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter subscribe(@PathVariable String userId) {
        SseEmitter emitter = new SseEmitter(Long.MAX_VALUE);  // timeout: mai
        emitters.put(userId, emitter);

        // Rimuovi il client quando si disconnette
        emitter.onCompletion(() -> emitters.remove(userId));
        emitter.onTimeout(    () -> emitters.remove(userId));
        return emitter;
    }

    // Broadcast: invia l'evento a tutti i client connessi
    @EventListener
    public void onOrderConfirmed(OrderConfirmedEvent event) {
        SseEmitter emitter = emitters.get(event.customerId());
        if (emitter != null) {
            try {
                emitter.send(SseEmitter.event()
                    .name("order-confirmed")
                    .data(OrderStatusDto.from(event)));
            } catch (IOException ex) {
                emitters.remove(event.customerId());
            }
        }
    }
}
```

---

## Caso d'uso reale

**Contesto:** Twitch — broadcast dello stato delle chat room.  
Quando un moderatore bannisce un utente o aggiunge un'emote alla chat, l'evento deve essere propagato immediatamente a tutti i client della chat room. Twitch usa un sistema Pub/Sub interno (basato su Redis e sistemi custom) per fare broadcast di questi eventi di configurazione a tutte le istanze di chat server attive. Ogni istanza aggiorna la sua cache locale senza dover interrogare un DB centralizzato.

---

## Broadcast vs Consumer Group (Kafka)

| Aspetto | Broadcast (Pub/Sub) | Consumer Group (Kafka) |
|---------|--------------------|-----------------------|
| **Delivery** | Ogni subscriber riceve tutto | Le partizioni sono divise tra le istanze |
| **Uso tipico** | Cache invalidation, notifiche UI | Processamento distribuito del carico |
| **Persistenza** | Redis: non persistente | Kafka: log persistente con offset |
| **Scaling** | Ogni istanza elabora tutto | Ogni istanza elabora una parte |
| **Offline consumer** | Redis: perde i messaggi | Kafka: rilegge dall'offset salvato |

---

## Best practice

1. **Redis Pub/Sub per messaggi non critici** — nessuna persistenza; usare Kafka per eventi critici.
2. **SSE per browser** — più semplice di WebSocket per flussi unidirezionali server→client.
3. **Limitare la dimensione del payload broadcast** — tutti i subscriber elaborano ogni messaggio.
4. **Heartbeat** — inviare periodicamente un messaggio di keep-alive agli emitter SSE per rilevare client disconnessi.
5. **Cluster-safe** — in un cluster di app (più istanze), usare Redis Pub/Sub (non un `HashMap` locale) per il broadcast inter-istanza.

---

## Anti-pattern e errori comuni

1. **Broadcast per dati critici su Redis:** Redis pub/sub non ha persistenza → se un subscriber è offline, perde il messaggio → perdita dati.
2. **SSE senza timeout management:** emitter non rimossi alla disconnessione → memory leak.
3. **Broadcast con payload enorme:** inviare l'intero oggetto invece di un evento minimo (ID + tipo) → overhead su tutti i subscriber.

---

## Riferimenti

- Redis Pub/Sub Documentation — redis.io/docs/manual/pubsub
- MDN Web Docs — Server-Sent Events
- *Enterprise Integration Patterns* — Hohpe & Woolf, "Publish-Subscribe Channel"

---

## Riepilogo

- Broadcast: ogni subscriber riceve una copia di ogni evento (fan-out totale)
- Redis Pub/Sub: semplice, veloce, non persistente — per cache invalidation
- SSE: broadcast server→browser in real-time su HTTP
- Differenza da Kafka Consumer Group: nel CG le partizioni sono divise; nel Broadcast tutti ricevono tutto
- Usare Kafka per eventi critici che non si devono perdere

---

## Domande di verifica

1. Qual è la differenza tra Redis Pub/Sub e un Kafka Consumer Group in termini di delivery?
2. Perché SSE è preferibile a WebSocket per notifiche server→client unidirezionali?
3. **(Scelta multipla)** In un sistema con 3 istanze dell'applicazione che usano Redis Pub/Sub per invalidare la cache locale, se un'istanza è temporaneamente offline:
   - a) Riceverà i messaggi persi al riavvio grazie all'offset Kafka
   - b) Perderà i messaggi pubblicati durante l'offline — la sua cache sarà stale ✓
   - c) Redis invierà i messaggi in coda automaticamente
   - d) Le altre istanze compenseranno per quella offline
4. Hai 5 istanze di un'applicazione Spring Boot che mantengono in memoria una cache delle configurazioni di prodotto. Quando un admin aggiorna il prezzo di un prodotto, tutte le istanze devono invalidare la loro cache entro 1 secondo. Come implementeresti la soluzione?

<details>
<summary>Risposte attese</summary>

1. **Redis Pub/Sub:** quando un messaggio viene pubblicato, viene consegnato in quel preciso istante a tutti i subscriber attivi — nessuna persistenza, nessun offset. Se un subscriber è offline o lento, perde il messaggio. Tutti i subscriber ricevono una copia completa. **Kafka Consumer Group:** i messaggi sono persistiti nel log. Le partizioni vengono assegnate tra le istanze del gruppo — ogni messaggio è processato da una sola istanza del gruppo (load sharing). Se un'istanza va offline, le sue partizioni sono riassegnate alle altre. Al riavvio, riprende dall'ultimo offset committato. In sintesi: Redis Pub/Sub = broadcast non persistente; Kafka CG = processamento distribuito persistente.
2. SSE (Server-Sent Events): (1) usa HTTP standard — nessun upgrade di protocollo, funziona con load balancer e proxy standard senza configurazioni speciali; (2) unidirezionale server→client — più semplice da implementare per notifiche; (3) reconnection automatica built-in nel browser (l'EventSource riconnette automaticamente); (4) nessuna libreria client necessaria — `new EventSource('/api/events/stream/userId')` basta. WebSocket è preferibile quando serve comunicazione bidirezionale (chat, gaming), ma per notifiche unidirezionali SSE è più semplice, standard e robusto.
3. b)
4. Soluzione con Redis Pub/Sub: (1) Nella classe `ProductService.updatePrice()`, dopo aver salvato il nuovo prezzo su DB, pubblicare: `redisTemplate.convertAndSend("cache.invalidate.product", productId)`. (2) Creare un `MessageListener` che ascolta `cache.invalidate.product` e chiama `localProductCache.invalidate(productId)`. (3) Configurare `RedisMessageListenerContainer` con `PatternTopic("cache.invalidate.product")`. (4) Tutte e 5 le istanze hanno lo stesso listener registrato → tutte ricevono il messaggio e invalidano la loro cache locale entro pochi millisecondi. Considerazioni: le istanze offline durante l'evento avranno cache stale al riavvio → aggiungere un TTL alla cache locale (es. 5 minuti) come safety net; oppure al riavvio, invalidare/ricaricare tutta la cache.

</details>
