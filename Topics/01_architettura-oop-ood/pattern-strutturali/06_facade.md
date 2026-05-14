# Façade

← [Decorator](05_decorator.md) | [Flyweight →](07_flyweight.md)

---

## Introduzione e motivazioni

**Scopo:** Fornire un'interfaccia semplificata a un sottosistema complesso composto da molte classi.

**Problema risolto:** I client devono interagire con un sottosistema complesso di molte classi interdipendenti. La complessità interna è esposta al client, che deve conoscere l'ordine esatto delle operazioni, le dipendenze tra classi e i dettagli interni. Façade nasconde tutto questo dietro un'interfaccia semplice e coerente.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Façade** | Classe con interfaccia semplificata che delega al sottosistema |
| **Subsystem classes** | Classi del sottosistema — complesse, interdipendenti, non modificate |
| **Client** | Usa solo la Façade, non interagisce con le classi del sottosistema |

---

## Come funziona

```mermaid
flowchart LR
    Client --> Facade

    subgraph Sottosistema
        A[VideoDecoder]
        B[AudioDecoder]
        C[BufferManager]
        D[Renderer]
        E[SyncManager]
    end

    Facade --> A
    Facade --> B
    Facade --> C
    Facade --> D
    Facade --> E

    style Facade fill:#4a90d9,color:#fff
```

---

## Esempi di codice

### Scenario: sistema di elaborazione video (Java)

```java
// Classi del sottosistema — complesse, con dipendenze interne

public class VideoDecoder {
    public VideoStream decode(String filePath, String codec) {
        System.out.printf("[VideoDecoder] Decodifica %s con codec %s%n", filePath, codec);
        return new VideoStream(filePath);
    }
    public void setResolution(VideoStream stream, int width, int height) {
        System.out.printf("[VideoDecoder] Risoluzione %dx%d%n", width, height);
    }
}

public class AudioDecoder {
    public AudioStream decode(String filePath) {
        System.out.printf("[AudioDecoder] Decodifica audio da %s%n", filePath);
        return new AudioStream(filePath);
    }
    public void setSampleRate(AudioStream stream, int hz) {
        System.out.printf("[AudioDecoder] Sample rate %d Hz%n", hz);
    }
}

public class BufferManager {
    public Buffer allocate(int sizeKb) {
        System.out.printf("[BufferManager] Allocazione buffer %d KB%n", sizeKb);
        return new Buffer(sizeKb);
    }
    public void preload(Buffer buffer, VideoStream video, AudioStream audio) {
        System.out.println("[BufferManager] Pre-caricamento buffer");
    }
}

public class Renderer {
    public void initialize(String outputDevice) {
        System.out.printf("[Renderer] Inizializzazione su %s%n", outputDevice);
    }
    public void render(Buffer buffer) {
        System.out.println("[Renderer] Rendering del buffer");
    }
    public void teardown() {
        System.out.println("[Renderer] Teardown renderer");
    }
}

public class SyncManager {
    public void sync(VideoStream video, AudioStream audio) {
        System.out.println("[SyncManager] Sincronizzazione audio-video");
    }
}

// *** FAÇADE: interfaccia semplificata per i client ***
// Il client non deve sapere nulla delle classi sopra
public class VideoPlayerFacade {
    // Composizione dei componenti del sottosistema
    private final VideoDecoder  videoDecoder  = new VideoDecoder();
    private final AudioDecoder  audioDecoder  = new AudioDecoder();
    private final BufferManager bufferManager = new BufferManager();
    private final Renderer      renderer      = new Renderer();
    private final SyncManager   syncManager   = new SyncManager();

    // API semplificata: il client chiama play() e stop(), nulla di più
    public void play(String filePath) {
        System.out.println("=== Avvio riproduzione: " + filePath + " ===");

        // 1. Decodifica video e audio
        VideoStream video = videoDecoder.decode(filePath, "H.264");
        videoDecoder.setResolution(video, 1920, 1080);

        AudioStream audio = audioDecoder.decode(filePath);
        audioDecoder.setSampleRate(audio, 44100);

        // 2. Sincronizza audio e video
        syncManager.sync(video, audio);

        // 3. Alloca e precarica il buffer
        Buffer buffer = bufferManager.allocate(512);
        bufferManager.preload(buffer, video, audio);

        // 4. Inizializza e avvia il renderer
        renderer.initialize("HDMI");
        renderer.render(buffer);

        System.out.println("=== Riproduzione avviata ===");
    }

    public void stop() {
        renderer.teardown();
        System.out.println("=== Riproduzione fermata ===");
    }
}

// Client: usa solo VideoPlayerFacade — 2 righe invece di 12+
public class MediaApp {
    public static void main(String[] args) {
        VideoPlayerFacade player = new VideoPlayerFacade();
        player.play("film.mp4");   // tutta la complessità nascosta
        // ... altri 120 minuti dopo...
        player.stop();
    }
}
```

### Façade per sistema di ordini e-commerce (C#)

```csharp
// Sottosistema complesso
public class InventoryService  { public bool CheckStock(string sku, int qty) => true; }
public class PricingService    { public decimal GetPrice(string sku) => 29.99m; }
public class PaymentService    { public bool Charge(string customerId, decimal amount) => true; }
public class ShippingService   { public string CreateShipment(string orderId) => "SHP-001"; }
public class NotificationService{ public void NotifyOrderConfirmed(string customerId, string orderId) { } }

// Façade: orchestrazione completa dell'ordine in un unico metodo
public class OrderFacade
{
    private readonly InventoryService   _inventory    = new();
    private readonly PricingService     _pricing      = new();
    private readonly PaymentService     _payment      = new();
    private readonly ShippingService    _shipping     = new();
    private readonly NotificationService _notification = new();

    public record OrderResult(bool Success, string? OrderId, string? ShipmentId, string? Error);

    public OrderResult PlaceOrder(string customerId, string sku, int quantity)
    {
        // 1. Controlla disponibilità
        if (!_inventory.CheckStock(sku, quantity))
            return new OrderResult(false, null, null, "Prodotto non disponibile");

        // 2. Calcola totale
        var total = _pricing.GetPrice(sku) * quantity;

        // 3. Addebita pagamento
        if (!_payment.Charge(customerId, total))
            return new OrderResult(false, null, null, "Pagamento rifiutato");

        // 4. Crea ordine e spedizione
        var orderId  = $"ORD-{Guid.NewGuid():N}"[..12];
        var shipment = _shipping.CreateShipment(orderId);

        // 5. Notifica cliente
        _notification.NotifyOrderConfirmed(customerId, orderId);

        return new OrderResult(true, orderId, shipment, null);
    }
}

// Client: una sola chiamata
var facade = new OrderFacade();
var result = facade.PlaceOrder("CUST-123", "SKU-BOOK-42", 2);
Console.WriteLine(result.Success ? $"Ordine {result.OrderId}" : result.Error);
```

---

## Caso d'uso reale

**Contesto:** SLF4J (Simple Logging Facade for Java).  
Il nome stesso dice tutto: SLF4J è *letteralmente* una Façade. `LoggerFactory.getLogger()` restituisce un `Logger` che internamente delega a Logback, Log4j2, o java.util.logging. Il client usa solo `logger.info()`, `logger.error()` — la complessità dell'implementazione di logging è nascosta.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Façade** | Semplifica l'uso; disaccoppia client dal sottosistema; miglioramento progressivo | Non impedisce accesso diretto al sottosistema; può diventare God Object |
| **Accesso diretto** | Flessibilità totale | Accoppiamento; il client deve conoscere tutti i dettagli |
| **Mediator** | Riduce le dipendenze tra componenti del sottosistema | Più complesso; i componenti devono conoscere il mediator |
| **Abstract Factory** | Crea oggetti del sottosistema senza esporli | Non gestisce l'orchestrazione delle operazioni |

---

## Best practice

1. **Façade non deve essere il solo punto di accesso** se i client avanzati hanno bisogno di flessibilità — lasciare accessibile il sottosistema.
2. **Evitare che la Façade diventi un God Object:** se supera 200 righe, probabilmente sta facendo troppo.
3. **Una Façade per sotto-dominio**, non una Façade per tutto il sistema.
4. **Non spostare logica di business nella Façade:** orchestra le chiamate, non implementa regole.
5. **Testare la Façade con integration test** (testa l'orchestrazione); testare il sottosistema con unit test.

---

## Anti-pattern e errori comuni

1. **Façade God Object:** accumula metodi per ogni operazione del sistema — viola SRP.
2. **Façade che bypassa il sottosistema:** riduplica la logica del sottosistema invece di delegare.
3. **Nascondere il sottosistema completamente con `private`:** i client avanzati non possono accedere alle funzionalità fine-grained quando necessario.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 185–193
- *Head First Design Patterns* — cap. 7 (insieme ad Adapter)
- SLF4J — `org.slf4j.Logger` e `org.slf4j.LoggerFactory`

---

## Riepilogo

- Façade fornisce un'interfaccia semplificata a un sottosistema complesso
- Non aggiunge funzionalità: orchestra e delega
- Migliora l'usabilità senza violare OCP sul sottosistema
- Rischio: diventare God Object se non si rispetta SRP
- SLF4J è il caso d'uso reale più noto

---

## Domande di verifica

1. Qual è la differenza tra Façade e Adapter?
2. Perché una Façade non dovrebbe contenere logica di business?
3. **(Scelta multipla)** SLF4J (Simple Logging Facade for Java) è un esempio di:
   - a) Adapter
   - b) Proxy
   - c) Façade ✓
   - d) Bridge
4. Una Façade per un sistema di prenotazione hotel espone `bookRoom(guestId, roomType, dates)`. Elenca i componenti del sottosistema che probabilmente coordina.

<details>
<summary>Risposte attese</summary>

1. Façade semplifica un'interfaccia complessa *pre-esistente e funzionante* (nessun problema di incompatibilità). Adapter *traduce* un'interfaccia incompatibile in un'altra. Façade: "rendilo più semplice da usare". Adapter: "rendilo compatibile".
2. Se la Façade contiene logica di business, viola SRP (è sia orchestratore che dominio), diventa difficile da testare unitariamente, e duplica logica che dovrebbe essere nel sottosistema. La Façade deve solo *orchestrare* le chiamate nell'ordine corretto.
3. c)
4. Componenti probabili: `RoomAvailabilityService` (verifica disponibilità), `PricingEngine` (calcola tariffa dinamica), `GuestService` (recupera/crea profilo ospite), `ReservationRepository` (persiste prenotazione), `PaymentGateway` (addebito), `NotificationService` (email conferma), `LoyaltyService` (aggiornamento punti fedeltà), `CleaningScheduler` (aggiorna calendario pulizie).

</details>
