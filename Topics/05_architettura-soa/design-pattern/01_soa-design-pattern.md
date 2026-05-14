# SOA Design Pattern

← [Principi SOA](../principi/01_principi-soa.md) | [SOA vs Microservizi →](../soa-vs-microservices/01_confronto.md)

---

## Introduzione e motivazioni

I design pattern SOA sono soluzioni ricorrenti a problemi architetturali specifici dell'ecosistema SOA. Thomas Erl ha catalogato oltre 80 pattern; qui trattiamo i 4 fondamentali: **Service Façade**, **Contract Centralization**, **ESB (Enterprise Service Bus)**, e **Service Orchestration/Choreography**.

---

## Concetti chiave

| Pattern | Problema risolto |
|---------|-----------------|
| **Service Façade** | Semplificare un'interfaccia complessa esposta ai consumer |
| **Contract Centralization** | Evitare la duplicazione e l'inconsistenza dei contratti WSDL |
| **ESB** | Integrazione, routing, trasformazione centralizzata tra servizi eterogenei |
| **Orchestration** | Coordinazione centralizzata di un flusso di servizi |

---

## Come funziona

```mermaid
flowchart TB
    subgraph Consumer
        C1[CRM Application]
        C2[Mobile App]
        C3[B2B Partner]
    end

    subgraph Service Façade Layer
        SF[CustomerFaçade\nService\nSemplifica interfaccia]
    end

    subgraph Internal Services
        CS[CustomerService\nCore]
        AS[AddressService]
        CS2[CreditService]
    end

    subgraph ESB
        RT[Routing Engine]
        TR[XML Transformer]
        SEC[WS-Security]
        LOG[Audit Logger]
    end

    subgraph Orchestration
        ORK[OrderWorkflow\nOrchestrator]
    end

    C1 & C2 & C3 -->|SOAP| SF
    SF --> CS & AS & CS2
    CS & AS & CS2 --> RT
    RT --> TR --> SEC --> LOG

    ORK --> CS & AS & CS2

    style Service Façade Layer fill:#cce5ff
    style ESB fill:#fff3cd
    style Orchestration fill:#d4edda
```

---

## Esempi di codice

```java
// ===================================================
// PATTERN 1: SERVICE FAÇADE
// Problema: il consumer deve chiamare 3 servizi (Customer, Address, Credit)
//           per costruire il profilo cliente completo
// Soluzione: una façade aggrega i dati in una sola chiamata SOAP
// ===================================================
@WebService(targetNamespace = "http://services.example.com/customer-facade/v1")
public class CustomerFacadeService {

    // Dipende dai servizi atomici interni
    private final CustomerServiceContract customerService;
    private final AddressServiceContract  addressService;
    private final CreditServiceContract   creditService;

    // Il consumer chiama UNA sola operazione invece di tre
    @WebMethod
    public CustomerProfileResponse getFullCustomerProfile(
            @WebParam(name = "customerId") String customerId) {

        // La façade aggrega internamente le tre chiamate
        Customer customer = customerService.getCustomer(customerId);
        Address  address  = addressService.getPrimaryAddress(customerId);
        Credit   credit   = creditService.getCreditScore(customerId);

        return CustomerProfileResponse.builder()
            .customer(customer)
            .address(address)
            .creditScore(credit.getScore())
            .build();
    }
}

// ===================================================
// PATTERN 2: CONTRACT CENTRALIZATION
// Problema: i tipi XSD sono duplicati in ogni WSDL → inconsistenza
// Soluzione: un repository centralizzato di tipi condivisi
// ===================================================
/*
  Struttura file:
  /wsdl-repository/
    /common-types/
      customer.xsd          ← tipo Customer condiviso da tutti i servizi
      address.xsd           ← tipo Address condiviso
      money.xsd             ← tipo Money/Currency condiviso
    /services/
      CustomerService.wsdl  ← importa customer.xsd
      OrderService.wsdl     ← importa customer.xsd + money.xsd
      PaymentService.wsdl   ← importa money.xsd

  Nel WSDL:
  <wsdl:types>
    <xs:schema>
      <!-- Import del tipo condiviso invece di ridefinirlo -->
      <xs:import namespace="http://types.example.com/customer/v1"
                 schemaLocation="http://types.example.com/schemas/customer.xsd"/>
    </xs:schema>
  </wsdl:types>
*/

// ===================================================
// PATTERN 3: ORCHESTRATION
// Problema: il checkout richiede di coordinare 4 servizi in sequenza
//           con compensazioni in caso di fallimento
// Soluzione: un orchestratore centralizzato gestisce il flusso
// ===================================================
@WebService(targetNamespace = "http://services.example.com/checkout/v1")
public class CheckoutOrchestrator {

    private final InventoryServiceContract   inventoryService;
    private final PaymentServiceContract     paymentService;
    private final ShipmentServiceContract    shipmentService;
    private final NotificationServiceContract notificationService;

    @WebMethod
    public CheckoutResult orchestrateCheckout(CheckoutRequest request) {
        // Step 1: riserva l'inventario
        boolean reserved = inventoryService.reserveStock(
            request.getProductId(), request.getQuantity());
        if (!reserved) return CheckoutResult.outOfStock();

        // Step 2: processa il pagamento
        PaymentResult payment = paymentService.processPayment(
            PaymentRequest.from(request));
        if (!payment.isSuccess()) {
            // COMPENSAZIONE: rilascia lo stock se il pagamento fallisce
            inventoryService.releaseStock(request.getProductId(), request.getQuantity());
            return CheckoutResult.paymentFailed(payment.getErrorCode());
        }

        // Step 3: crea la spedizione
        ShipmentResult shipment = shipmentService.createShipment(
            ShipmentRequest.from(request, payment.getTransactionId()));
        if (!shipment.isSuccess()) {
            // COMPENSAZIONE a cascata
            paymentService.refundPayment(payment.getTransactionId(), request.getAmount());
            inventoryService.releaseStock(request.getProductId(), request.getQuantity());
            return CheckoutResult.shipmentFailed();
        }

        // Step 4: notifica il cliente (best-effort, non compensata)
        try {
            notificationService.sendOrderConfirmation(
                request.getEmail(),
                payment.getTransactionId(),
                shipment.getTrackingNumber());
        } catch (Exception e) {
            // la notifica non è critica — logga e continua
            log.warn("Notifica fallita per ordine {}", payment.getTransactionId(), e);
        }

        return CheckoutResult.success(payment.getTransactionId(), shipment.getTrackingNumber());
    }
}

// ===================================================
// PATTERN 4: ESB CONFIGURATION (concettuale — Spring Integration)
// L'ESB definisce routing, trasformazione e WS-Security
// ===================================================
/*
  Esempio di configurazione ESB (Spring Integration XML):

  <!-- Canale di ingresso dal consumer -->
  <int:channel id="inboundSoapChannel"/>

  <!-- WS-Security: autentica la richiesta prima del routing -->
  <ws:interceptors>
    <bean class="org.springframework.ws.soap.security.wss4j.Wss4jSecurityInterceptor">
      <property name="validationActions" value="UsernameToken"/>
    </bean>
  </ws:interceptors>

  <!-- Router: smista i messaggi al servizio corretto in base al tipo -->
  <int:header-value-router input-channel="inboundSoapChannel"
                           header-name="serviceType">
    <int:mapping value="CUSTOMER"  channel="customerServiceChannel"/>
    <int:mapping value="PAYMENT"   channel="paymentServiceChannel"/>
    <int:mapping value="INVENTORY" channel="inventoryServiceChannel"/>
  </int:header-value-router>

  <!-- Transformer: converte XML v1 → XML v2 per backward compatibility -->
  <int:transformer input-channel="customerServiceChannel"
                   ref="customerXmlTransformer"
                   method="transformV1toV2"/>
*/
```

---

## Caso d'uso reale

**Contesto:** Poste Italiane — integrazione canali.  
Poste Italiane ha adottato SOA tra il 2010 e il 2018 per integrare: il sistema postale legacy (COBOL), il CRM (Siebel), il sistema di pagamento (BancoPosta), il portale web, e l'app mobile. L'ESB IBM WebSphere MQ gestiva il routing dei messaggi tra i sistemi; un `AccountFaçadeService` aggregava dati da `PostalService` + `BancoPostaService` + `InsuranceService` per il portale del cliente; il `CheckoutOrchestrator` (basato su BPEL) coordinava il flusso di acquisto dei prodotti finanziari. Contract Centralization garantiva che tutti i WSDL usassero gli stessi tipi `Address`, `Customer`, `Amount` definiti centralmente.

---

## Confronto pattern SOA

| Pattern | Dove usarlo | Complessità | Vantaggio principale |
|---------|-------------|-------------|---------------------|
| **Service Façade** | API Gateway per consumer | Bassa | Meno roundtrip, interfaccia semplice |
| **Contract Centralization** | Repository aziendale | Media | Consistenza dei tipi |
| **ESB** | Integrazione legacy | Alta | Routing, trasformazione, sicurezza |
| **Orchestration** | Flussi multi-step | Media | Visibilità e compensazione |

---

## Best practice

1. **Façade per ogni consumer type** — una façade per web, una per mobile, una per B2B (simile al BFF pattern).
2. **Contract repository versionato** — usare Git per il repository di tipi XSD condivisi.
3. **ESB solo per integrazione legacy** — non usare ESB tra servizi moderni già su HTTP/REST.
4. **Orchestrazione con timeout espliciti** — ogni step dell'orchestratore deve avere un timeout configurato.
5. **Separare orchestrazione da choreography** — usare orchestrazione per flussi critici con compensazione; choreography per eventi non critici.

---

## Anti-pattern e errori comuni

1. **Smart ESB con business logic:** inserire regole di business nell'ESB invece che nei servizi → accoppiamento architetturale, testing difficile.
2. **Façade troppo larga:** una façade che aggrega 8-10 servizi → latenza cumulativa, un singolo servizio lento blocca tutta la risposta.
3. **Orchestrazione sincrona profonda:** orchestratore che chiama servizio A, che chiama B, che chiama C → latenza O(n), fragilità a cascata.

---

## Riferimenti

- *SOA Design Patterns* — Thomas Erl, Prentice Hall 2009
- *Enterprise Integration Patterns* — Hohpe & Woolf, cap. ESB
- IBM Redbooks — "SOA Design and Implementation with WebSphere"

---

## Riepilogo

- Service Façade: semplifica l'interfaccia aggregando più servizi per il consumer
- Contract Centralization: repository condiviso di tipi XSD per evitare inconsistenze
- ESB: orchestratore di integrazione per routing, trasformazione, sicurezza
- Orchestration: coordinazione centralizzata con visibilità del flusso e compensazioni
- ESB va usato solo per integrazione legacy; tra servizi moderni è overkill

---

## Domande di verifica

1. Qual è la differenza tra una Service Façade e un ESB?
2. Perché è un anti-pattern inserire business logic nell'ESB?
3. **(Scelta multipla)** Il pattern che risolve il problema della duplicazione dei tipi XSD tra WSDL è:
   - a) Service Façade
   - b) Orchestration
   - c) Contract Centralization ✓
   - d) Service Autonomy
4. Un'azienda ha 5 servizi SOAP legacy. Deve costruire un'app mobile che mostra in una singola schermata: profilo cliente, ultimi 3 ordini, saldo credito. Quale combinazione di pattern SOA consiglieresti?

<details>
<summary>Risposte attese</summary>

1. La **Service Façade** è un servizio applicativo che aggrega la logica di più servizi per semplificare l'interfaccia esposta a un consumer specifico. Risiede a livello applicativo, è scritto in codice, espone un WSDL semplificato. L'**ESB (Enterprise Service Bus)** è un'infrastruttura middleware che gestisce: routing dei messaggi tra servizi, trasformazione XML tra formati diversi, sicurezza (WS-Security), audit/logging, protocol bridging (SOAP su JMS ↔ SOAP su HTTP). La Façade *contiene logica*; l'ESB *gestisce il flusso e la comunicazione* senza (idealmente) business logic. In pratica: la Façade è il "cosa fare"; l'ESB è il "come recapitare il messaggio".
2. Inserire business logic nell'ESB è un anti-pattern perché: (1) l'ESB diventa un **collo di bottiglia** sia di performance (tutto il traffico lo attraversa) sia di deployment (ogni cambio di regola richiede un deploy dell'ESB); (2) la **testabilità** è drasticamente ridotta — le regole nell'ESB sono spesso scriptate in linguaggi proprietari (XSLT, Mule DSL, Camel XML) difficili da testare con unit test standard; (3) la **governance** è violata — le regole di business appartengono ai team che posseggono i servizi, non al team che gestisce l'ESB; (4) diventa un **God Object distribuito** — accumula responsabilità di routing, trasformazione, sicurezza E business logic → impossibile capire dove sta ogni regola.
3. c)
4. Pattern consigliati: **(1) Service Façade** — creare un `MobileDashboardFacadeService` che, in una singola chiamata SOAP, aggrega: `CustomerService.getProfile(customerId)` + `OrderService.getLastOrders(customerId, 3)` + `CreditService.getBalance(customerId)` → restituisce `DashboardResponse` al mobile. Vantaggi: una sola chiamata di rete dal mobile, aggregazione server-side, il mobile non gestisce 3 richieste separate. **(2) ESB** — poiché i 5 servizi sono legacy (possibilmente su JMS, protocolli diversi), l'ESB gestisce il protocol bridging tra il mobile (SOAP/HTTP) e i legacy (SOAP/JMS, SOAP/MQ). L'ESB non contiene business logic — solo routing e trasformazione protocollo. **(3) Contract Centralization (opzionale)** — se i tipi `Customer`, `Order`, `Credit` sono ridefiniti in ogni WSDL legacy, un'operazione di refactoring con Contract Centralization migliora la manutenibilità. Flusso finale: Mobile → HTTPS → ESB (sicurezza + protocol bridge) → `MobileDashboardFacade` → ESB interno → 3 servizi legacy.

</details>
