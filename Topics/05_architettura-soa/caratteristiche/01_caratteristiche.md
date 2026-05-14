# Caratteristiche di SOA

← [Web Service e SOA](../web-service-e-soa/01_web-service-e-soa.md) | [Principi SOA →](../principi/01_principi-soa.md)

---

## Introduzione e motivazioni

Le caratteristiche fondamentali di SOA definiscono **quali proprietà** devono avere i servizi per essere considerati "SOA-compliant". Queste caratteristiche derivano dai principi di interoperabilità, riusabilità e composizione che distinguono SOA da una semplice architettura a componenti.

---

## Concetti chiave

| Caratteristica | Descrizione |
|----------------|-------------|
| **Contratto standardizzato** | Ogni servizio ha un'interfaccia formale (WSDL) indipendente dall'implementazione |
| **Accoppiamento lasco** | I servizi dipendono solo dal contratto, non dall'implementazione |
| **Astrazione** | I dettagli implementativi sono nascosti al consumatore |
| **Riusabilità** | Un servizio può essere consumato da più consumer |
| **Autonomia** | Il servizio controlla il proprio processo e le proprie risorse |
| **Statelessness** | Idealmente, nessuno stato client tra invocazioni consecutive |
| **Discoverability** | Il servizio è pubblicato in un registro (UDDI) e trovabile |
| **Composabilità** | I servizi possono essere combinati per costruire servizi di ordine superiore |

---

## Come funziona

```mermaid
flowchart TB
    subgraph Composizione
        COMP[OrderProcessing\nService composto]
    end

    subgraph Servizi Atomici
        CS[CustomerService\nAutonomo, stateless]
        IS[InventoryService\nAutonomo, stateless]
        PS[PaymentService\nAutonomo, stateless]
        NS[NotificationService\nAutonomo, stateless]
    end

    subgraph Registry
        REG[(Service Registry\nUDDI)]
    end

    COMP -->|Contratto WSDL| CS
    COMP -->|Contratto WSDL| IS
    COMP -->|Contratto WSDL| PS
    COMP -->|Contratto WSDL| NS

    CS -.->|Pubblica contratto| REG
    IS -.->|Pubblica contratto| REG
    COMP -.->|Cerca servizi| REG

    style Composizione fill:#cce5ff
    style Servizi Atomici fill:#d4edda
    style Registry fill:#fff3cd
```

---

## Esempi di codice

```java
// *** Dimostrazione delle 8 caratteristiche SOA in codice ***

// 1. CONTRATTO STANDARDIZZATO — il client conosce solo l'interfaccia, non l'implementazione
@WebService(targetNamespace = "http://services.example.com/inventory/v1")
public interface InventoryServiceContract {
    @WebMethod int checkAvailability(@WebParam(name="productId") String productId);
    @WebMethod boolean reserveStock(@WebParam(name="productId") String productId,
                                    @WebParam(name="quantity")  int quantity);
}

// 2. AUTONOMIA — l'implementazione gestisce le proprie risorse internamente
// Il consumatore non ha accesso al DB, all'implementazione, o allo stato interno
@WebService(endpointInterface = "com.example.InventoryServiceContract")
public class InventoryServiceImpl implements InventoryServiceContract {

    // Il consumer non sa che usiamo Oracle; potrebbe essere cambiato con MongoDB
    private final InventoryRepository repository;
    private final StockLockManager     lockManager;

    @Override
    public int checkAvailability(String productId) {
        // 3. STATELESSNESS — ogni chiamata è indipendente; nessuna sessione con il client
        //    Il servizio non ricorda chiamate precedenti dello stesso client
        return repository.findAvailableQuantity(productId);
    }

    @Override
    public boolean reserveStock(String productId, int quantity) {
        // 4. ASTRAZIONE — il lockManager è un dettaglio implementativo nascosto
        StockLock lock = lockManager.acquireLock(productId);
        try {
            int available = repository.findAvailableQuantity(productId);
            if (available < quantity) return false;
            repository.decreaseAvailability(productId, quantity);
            return true;
        } finally {
            lockManager.releaseLock(lock);
        }
    }
}

// 5. RIUSABILITÀ — lo stesso InventoryService è consumato da più applicazioni
// Consumer 1: processo di checkout dell'e-commerce
public class CheckoutService {
    private final InventoryServiceContract inventoryService;  // dal WSDL

    public OrderConfirmation checkout(Cart cart) {
        // Chiama lo stesso servizio InventoryService
        for (CartItem item : cart.getItems()) {
            boolean reserved = inventoryService.reserveStock(item.getProductId(), item.getQty());
            if (!reserved) throw new OutOfStockException(item.getProductId());
        }
        return orderService.createOrder(cart);
    }
}

// Consumer 2: sistema B2B per rivenditori
public class WholesaleOrderService {
    private final InventoryServiceContract inventoryService;  // stesso contratto, riuso

    public void processWholesaleOrder(WholesaleOrder order) {
        order.getLines().forEach(line ->
            inventoryService.reserveStock(line.getSku(), line.getQuantity()));
    }
}

// 6. COMPOSABILITÀ — l'OrderProcessingService compone più servizi atomici
@WebService(targetNamespace = "http://services.example.com/order/v1")
@WebService
public class OrderProcessingServiceImpl {

    // I servizi atomici sono iniettati come contratti (non implementazioni)
    private final CustomerServiceContract  customerService;
    private final InventoryServiceContract inventoryService;
    private final PaymentServiceContract   paymentService;
    private final NotificationServiceContract notificationService;

    @WebMethod
    public OrderResult processOrder(OrderRequest request) {
        // Orchestrazione: chiama i servizi atomici in sequenza
        Customer  customer  = customerService.getCustomer(request.getCustomerId());
        boolean   reserved  = inventoryService.reserveStock(request.getProductId(), request.getQty());
        PayResult payResult = paymentService.charge(customer.getPaymentMethod(), request.getAmount());
        notificationService.sendOrderConfirmation(customer.getEmail(), payResult.getTransactionId());

        return OrderResult.success(payResult.getTransactionId());
    }
}

// 7. DISCOVERABILITY — il servizio si registra nell'UDDI al deploy
@Component
public class ServiceRegistrar {
    @PostConstruct
    public void registerInUDDI() {
        UDDIBusinessService service = new UDDIBusinessService()
            .withName("InventoryService")
            .withDescription("Gestisce disponibilità e prenotazione stock")
            .withWsdlUrl("http://api.example.com/services/InventoryService?wsdl")
            .withVersion("1.0");
        uddiRegistry.publish(service);
    }
}
```

---

## Caso d'uso reale

**Contesto:** Alitalia (integrazione ERP/CRM pre-2010).  
Alitalia usava SOA per integrare sistemi eterogenei: il sistema di prenotazione Amadeus in COBOL espone un `ReservationService` SOAP; il CRM Siebel consuma il `CustomerService`; il sistema di gestione bagagli espone un `BaggageTrackingService`. L'ESB TIBCO BusinessWorks garantiva la composizione: `CheckInService` orchestrava `ReservationService`, `BaggageService` e `BoardingPassService` in un unico flusso. Ogni servizio era autonomo, il contratto WSDL congelato per anni per garantire compatibilità con i partner B2B (agenzie di viaggio).

---

## Confronto tra caratteristiche SOA e microservizi

| Caratteristica | SOA | Microservizi |
|----------------|-----|-------------|
| **Contratto** | WSDL formale | OpenAPI/Swagger |
| **Granularità** | Servizi coarse-grained | Servizi fine-grained |
| **Comunicazione** | SOAP/ESB | REST/gRPC/eventi |
| **Autonomia DB** | Spesso database condiviso | Database per servizio |
| **Deploy** | Deploy coordinati | Deploy indipendenti |
| **Riuso** | ✅ Massimo (obiettivo primario) | ✅ Ma non a scapito dell'autonomia |
| **Statelessness** | Raccomandata | Obbligatoria |

---

## Best practice

1. **Contratto first, implementation later** — il WSDL è il prodotto da rilasciare; l'implementazione è un dettaglio.
2. **Servizi stateless** — evitare sessioni HTTP-level; se necessario, usare token con stato lato client.
3. **Un servizio, una responsabilità** — un CustomerService non deve gestire anche l'inventario.
4. **Versioning nel namespace** — evoluzione del contratto senza rompere i consumer esistenti.
5. **Pubblicare nel registro UDDI** — la discoverability permette la governance centralizzata del catalogo servizi.

---

## Anti-pattern e errori comuni

1. **Servizio con stato implicito:** il servizio usa variabili statiche o sessioni HTTP tra chiamate → viola la statelessness → errori in cluster.
2. **Contratto troppo generico:** un servizio che accetta un XML generico invece di tipi forti nel WSDL → perde il vantaggio del contratto formale.
3. **Composizione profonda:** `ServiceA` chiama `ServiceB` che chiama `ServiceC` che chiama `ServiceD` → latenza cumulativa e difficoltà di debugging.

---

## Riferimenti

- *SOA: Principles of Service Design* — Thomas Erl, Prentice Hall 2008
- W3C Web Services Architecture — w3.org/TR/ws-arch
- OASIS SOA Reference Model — docs.oasis-open.org

---

## Riepilogo

- 8 caratteristiche fondamentali: contratto, accoppiamento lasco, astrazione, riuso, autonomia, statelessness, discoverability, composabilità
- Il contratto WSDL è il fulcro di SOA — stabile e versionato
- La composabilità permette di costruire orchestrazioni complesse da servizi atomici
- La statelessness garantisce scalabilità orizzontale dei servizi
- La discoverability tramite UDDI abilita la governance del catalogo aziendale

---

## Domande di verifica

1. Spiega la differenza tra autonomia e statelessness in SOA.
2. Perché la composabilità è una caratteristica "emergente" — derivata dalle altre?
3. **(Scelta multipla)** Un servizio SOA che mantiene la sessione del cliente tra chiamate viola:
   - a) L'autonomia
   - b) La statelessness ✓
   - c) La discoverability
   - d) L'astrazione
4. Un team ha costruito un `CustomerService` che contiene anche la logica di calcolo del credito e la gestione degli indirizzi di spedizione. Quale caratteristica SOA sta violando? Come correggeresti il design?

<details>
<summary>Risposte attese</summary>

1. **Autonomia:** il servizio è il solo responsabile del proprio dominio e delle proprie risorse. Nessun attore esterno può accedere direttamente al suo database o modificare il suo stato interno. L'autonomia riguarda il **controllo sulle risorse**. **Statelessness:** il servizio non mantiene lo stato della sessione con un cliente specifico tra chiamate consecutive. Ogni richiesta è autocontenuta — porta tutte le informazioni necessarie per essere elaborata. La statelessness riguarda la **memoria tra invocazioni**. Esempio pratico: un servizio può essere autonomo (controlla il suo DB) ma NON stateless (mantiene una sessione apertura/chiusura ordine). Per SOA ideale, deve essere entrambi.
2. La composabilità è "emergente" perché è possibile solo se le altre caratteristiche sono soddisfatte: (1) il contratto standardizzato permette a un servizio composto di chiamare servizi atomici senza conoscerne l'implementazione; (2) l'accoppiamento lasco permette di sostituire un servizio atomico senza riscrivere il servizio composto; (3) la statelessness permette di comporre servizi in sequenza senza gestire sessioni distribuite; (4) l'autonomia permette a ogni servizio atomico di scalare indipendentemente anche se incluso in una composizione; (5) la discoverability permette al servizio composto di trovare dinamicamente i servizi atomici nel registro.
3. b)
4. Sta violando la caratteristica di **responsabilità singola**, derivata dall'accoppiamento lasco e dalla composabilità. Il `CustomerService` "fat" viola anche il principio SOA di servizio coarse-grained ma non monolitico. Correzione: decomporre in tre servizi atomici: (1) `CustomerService` — anagrafica cliente (nome, email, contatti); (2) `CreditService` (o `RiskService`) — calcolo del credito, scoring; (3) `ShippingAddressService` — gestione indirizzi di spedizione. Ogni servizio ha il proprio WSDL, il proprio DB (o schema DB separato) e la propria release cadence. I client che prima usavano il `CustomerService` fat vengono aggiornati per chiamare i tre servizi appropriati. In alternativa, si può creare un `CustomerProfileService` di composizione che coordina i tre servizi atomici per i consumer che hanno bisogno di tutti i dati in una chiamata.

</details>
