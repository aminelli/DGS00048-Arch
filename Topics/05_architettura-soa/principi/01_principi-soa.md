# Principi SOA — Thomas Erl

← [Caratteristiche SOA](../caratteristiche/01_caratteristiche.md) | [SOA Design Pattern →](../design-pattern/01_soa-design-pattern.md)

---

## Introduzione e motivazioni

Thomas Erl ha formalizzato 8 principi di design del servizio nel libro *SOA: Principles of Service Design* (2007). Questi principi sono la **guida operativa** per progettare servizi SOA-compliant. A differenza delle caratteristiche (cosa deve essere un servizio), i principi stabiliscono **come progettarlo**.

---

## Concetti chiave

| Principio | Nome | Descrizione sintetica |
|-----------|------|-----------------------|
| 1 | **Standardized Service Contract** | Il servizio esprime capacità e vincoli tramite contratto formale |
| 2 | **Loose Coupling** | Le dipendenze tra servizi sono minimizzate |
| 3 | **Service Abstraction** | Solo le informazioni necessarie sono pubblicate nel contratto |
| 4 | **Service Reusability** | Il servizio è progettato per riuso, non per un singolo consumer |
| 5 | **Service Autonomy** | Il servizio controlla il proprio ambiente e le proprie risorse |
| 6 | **Service Statelessness** | Il servizio minimizza lo stato trattenuto tra invocazioni |
| 7 | **Service Discoverability** | Il servizio è pubblicato in modo da poter essere scoperto |
| 8 | **Service Composability** | I servizi possono essere combinati in composizioni |

---

## Come funziona

```mermaid
flowchart TB
    subgraph Principi Fondatori
        P1[1. Standardized\nContract]
        P2[2. Loose\nCoupling]
        P3[3. Abstraction]
    end

    subgraph Principi di Design
        P4[4. Reusability]
        P5[5. Autonomy]
        P6[6. Statelessness]
    end

    subgraph Principi di Ecosistema
        P7[7. Discoverability]
        P8[8. Composability]
    end

    P1 --> P4 & P7
    P2 --> P4 & P5
    P3 --> P2 & P6
    P5 --> P6
    P4 & P6 --> P8
    P7 --> P8

    style Principi Fondatori fill:#cce5ff
    style Principi di Design fill:#d4edda
    style Principi di Ecosistema fill:#fff3cd
```

---

## Esempi di codice

```java
// *** Applicazione dei 8 principi di Erl in un PaymentService ***

// ======================================================
// PRINCIPIO 1: STANDARDIZED SERVICE CONTRACT
// Il contratto (interface + WSDL) è formale, esplicito, versionato
// ======================================================
@WebService(targetNamespace = "http://services.bank.com/payment/v2")
public interface PaymentServiceContract {

    @WebMethod
    @WebResult(name = "paymentResult")
    PaymentResult processPayment(
        @WebParam(name = "request") PaymentRequest request);

    @WebMethod
    @WebResult(name = "refundResult")
    RefundResult refundPayment(
        @WebParam(name = "transactionId") String transactionId,
        @WebParam(name = "amount")        BigDecimal amount);
}

// ======================================================
// PRINCIPIO 2: LOOSE COUPLING
// Il servizio dipende da ASTRAZIONI, non da implementazioni concrete
// ======================================================
@WebService(endpointInterface = "com.bank.PaymentServiceContract")
public class PaymentServiceImpl implements PaymentServiceContract {

    // Dipende dall'interfaccia, non dall'implementazione concreta del gateway
    private final PaymentGateway     gateway;      // interface
    private final FraudDetector      fraudDetector; // interface
    private final TransactionRepository repository; // interface

    // Nessuna dipendenza da Spring, Hibernate, o altri framework nel contratto WSDL

    // ======================================================
    // PRINCIPIO 3: SERVICE ABSTRACTION
    // Il contratto mostra SOLO ciò che il consumer deve sapere
    // I dettagli interni (gateway Stripe, DB Oracle) sono nascosti
    // ======================================================
    @Override
    public PaymentResult processPayment(PaymentRequest request) {
        // PRINCIPIO 6: STATELESSNESS
        // Ogni chiamata è autocontenuta — non usiamo sessioni HTTP
        // Il request porta tutto il necessario: amount, currency, paymentMethod

        // PRINCIPIO 5: AUTONOMY — gestiamo internamente antifrode e persistenza
        FraudCheckResult fraud = fraudDetector.check(request);
        if (fraud.isSuspicious()) {
            return PaymentResult.declined("FRAUD_SUSPECTED");
        }

        GatewayResponse gwResponse = gateway.charge(
            request.getPaymentMethod(),
            request.getAmount(),
            request.getCurrency());

        // Solo il PaymentService scrive nella tabella PAYMENTS — autonomia rispettata
        Transaction tx = repository.save(Transaction.from(request, gwResponse));

        return PaymentResult.success(tx.getId());
    }

    @Override
    public RefundResult refundPayment(String transactionId, BigDecimal amount) {
        Transaction tx = repository.findById(transactionId)
            .orElseThrow(() -> new TransactionNotFoundException(transactionId));

        GatewayResponse gwResponse = gateway.refund(tx.getGatewayId(), amount);
        return RefundResult.success(gwResponse.getRefundId());
    }
}

// ======================================================
// PRINCIPIO 4: SERVICE REUSABILITY
// Il PaymentService è usato da: checkout, abbonamenti, rimborsi B2B
// Non ha nessuna logica specifica del consumer — è generico per design
// ======================================================
public class SubscriptionService {
    private final PaymentServiceContract paymentService;  // riusa lo stesso contratto

    public void renewSubscription(Subscription sub) {
        PaymentRequest req = new PaymentRequest()
            .withAmount(sub.getMonthlyFee())
            .withCurrency("EUR")
            .withPaymentMethod(sub.getCustomer().getDefaultCard());
        paymentService.processPayment(req);
    }
}

// ======================================================
// PRINCIPIO 7: SERVICE DISCOVERABILITY
// Il servizio si pubblica automaticamente nel registro UDDI
// ======================================================
@Component
public class PaymentServiceRegistrar {
    @EventListener(ApplicationReadyEvent.class)
    public void registerInUDDI() {
        uddiClient.publish(ServiceDefinition.builder()
            .name("PaymentService")
            .version("2.0")
            .wsdlUrl("http://api.bank.com/services/PaymentService?wsdl")
            .description("Elaborazione pagamenti e rimborsi per sistemi interni e B2B")
            .tags("payment", "finance", "core-banking")
            .build());
    }
}

// ======================================================
// PRINCIPIO 8: SERVICE COMPOSABILITY
// Il CheckoutService compone PaymentService + InventoryService + NotificationService
// ======================================================
@WebService
public class CheckoutServiceImpl {
    private final PaymentServiceContract     paymentService;
    private final InventoryServiceContract   inventoryService;
    private final NotificationServiceContract notificationService;

    @WebMethod
    public CheckoutResult checkout(CheckoutRequest request) {
        // Composizione: tre servizi autonomi chiamati in sequenza
        boolean reserved = inventoryService.reserveStock(
            request.getProductId(), request.getQuantity());
        if (!reserved) return CheckoutResult.outOfStock();

        PaymentResult payment = paymentService.processPayment(
            PaymentRequest.from(request));
        if (!payment.isSuccess()) {
            inventoryService.releaseStock(request.getProductId(), request.getQuantity());
            return CheckoutResult.paymentFailed();
        }

        notificationService.sendConfirmation(request.getEmail(), payment.getTransactionId());
        return CheckoutResult.success(payment.getTransactionId());
    }
}
```

---

## Caso d'uso reale

**Contesto:** Accenture/SAP integrazione assicurativa.  
Una grande compagnia assicurativa europea (Generali, anni 2008-2015) adottò SOA per integrare i sistemi eterogenei: il mainframe attuariale, il CRM Siebel, il sistema di liquidazione sinistri, e il portale web. Accenture applicò i principi di Thomas Erl: `PolicyService`, `ClaimsService`, `CustomerService` con contratti WSDL congelati per 5 anni. Il `ClaimsProcessingService` componeva `PolicyService` (verifica copertura), `DamageAssessmentService` (stima danni), `PaymentService` (rimborso), `NotificationService` (lettera al cliente). La discoverability tramite UDDI permetteva agli sviluppatori di trovare e riutilizzare i servizi esistenti prima di crearne di nuovi.

---

## Confronto principi SOA vs principi SOLID

| Principio SOA | Principio SOLID corrispondente |
|---------------|-------------------------------|
| Standardized Contract | Interface Segregation (I) |
| Loose Coupling | Dependency Inversion (D) |
| Abstraction | Dependency Inversion (D) |
| Reusability | Open/Closed (O) |
| Autonomy | Single Responsibility (S) |
| Statelessness | (non diretto — performance/scalability) |
| Discoverability | (non diretto — governance) |
| Composability | Liskov + Open/Closed |

I principi SOA e SOLID condividono la stessa filosofia di design — SOA li applica alla scala dei servizi distribuiti.

---

## Best practice

1. **Autonomia prima della riusabilità** — un servizio dipendente da altri per completare operazioni basilari non è realmente autonomo.
2. **Contratto contrattuale (contratto-first)** — scrivere il WSDL prima dell'implementazione: disciplina il design.
3. **Statelessness tramite token** — se lo stato è necessario, farlo portare dal client (es. correlationId) invece che tenerlo lato server.
4. **Pubblicazione nel registro con metadati ricchi** — nome, versione, descrizione, tag, SLA, owner team.
5. **Composizioni di massimo 3-4 livelli** — composizioni troppo profonde degradano in catene di chiamate sincrone fragili.

---

## Anti-pattern e errori comuni

1. **Principio 5 violato (Autonomia):** un servizio che chiama direttamente il DB di un altro servizio → accoppiamento nascosto, impossibile evolvere indipendentemente.
2. **Principio 6 violato (Statelessness):** usare sessioni HTTP lato server per correlate le chiamate → non scalabile, problemi in cluster multi-instance.
3. **Principio 4 mal applicato (Riusabilità):** costruire un servizio "universale" che tenta di soddisfare tutti i consumer → God Service anti-pattern, violazione di SRP.

---

## Riferimenti

- *SOA: Principles of Service Design* — Thomas Erl, Prentice Hall 2007
- *Service-Oriented Architecture: Analysis and Design for Services and Microservices* — Thomas Erl, Prentice Hall 2016
- SOA Manifesto — soa-manifesto.org

---

## Riepilogo

- 8 principi di Thomas Erl: contratto, accoppiamento lasco, astrazione, riuso, autonomia, statelessness, discoverability, composabilità
- I principi SOA e SOLID sono complementari: stessa filosofia a scale diverse
- L'autonomia è il principio più difficile da rispettare — richiede database segregati per servizio
- La composabilità emerge dagli altri principi — non può essere aggiunta a posteriori
- Il contratto standardizzato è il fulcro: stabile, versionato, formale

---

## Domande di verifica

1. Perché Thomas Erl mette il "Standardized Service Contract" al primo posto nei suoi principi?
2. Come si collega il principio di Service Statelessness alla scalabilità orizzontale?
3. **(Scelta multipla)** Un `CustomerService` che legge direttamente la tabella `ORDERS` del `OrderService` viola:
   - a) Service Composability
   - b) Service Abstraction
   - c) Service Autonomy ✓
   - d) Service Discoverability
4. Un team deve progettare un `InvoiceService`. Applica i principi 1, 2, 4 e 8 di Thomas Erl e descrive le decisioni di design per ciascuno.

<details>
<summary>Risposte attese</summary>

1. Il "Standardized Service Contract" è al primo posto perché è il **fondamento di tutti gli altri principi**. Senza un contratto formale e standardizzato: (1) **Loose Coupling è impossibile** — senza contratto esplicito, il consumer si accoppia all'implementazione; (2) **Reusability è impossibile** — un consumer non può riutilizzare un servizio che non ha un'interfaccia stabile; (3) **Discoverability è impossibile** — non c'è nulla da pubblicare nel registro se non esiste un contratto; (4) **Composability è impossibile** — non si possono comporre servizi senza conoscere le loro interfacce. Il contratto è il "punto di accordo" tra consumer e provider — tutto il resto del sistema si basa sulla sua stabilità e standardizzazione (WSDL + XSD).
2. La statelessness abilita la scalabilità orizzontale perché: se un servizio non mantiene stato lato server tra chiamate, **qualsiasi istanza del cluster può rispondere a qualsiasi richiesta** — non esiste affinità di sessione. In pratica: con statelessness, si possono aggiungere N istanze del servizio dietro un load balancer e ogni richiesta può andare a qualsiasi nodo; senza statelessness (sessioni server-side), ogni client deve sempre tornare alla stessa istanza (sticky session) → impossibile bilanciare liberamente → scala con difficoltà. In Kubernetes: con stateless, si fa `kubectl scale deployment payment-service --replicas=10` senza problemi; con statefull, ogni Pod deve condividere lo stesso stato → richiede storage condiviso o sticky routing.
3. c)
4. Applicazione dei principi a `InvoiceService`: **Principio 1 (Standardized Contract):** definire il WSDL `v1` con operazioni `createInvoice(InvoiceRequest): InvoiceResponse`, `getInvoice(invoiceId): Invoice`, `voidInvoice(invoiceId): VoidResult`. I tipi XSD sono precisi: `InvoiceRequest` ha `customerId`, `lineItems[]`, `currency`, `dueDate`. Il namespace è `http://services.company.com/invoice/v1`. **Principio 2 (Loose Coupling):** `InvoiceService` espone l'operazione `createInvoice` che accetta `customerId` — non ha bisogno dei dettagli del cliente, solo dell'ID. Non dipende dall'implementazione di `CustomerService`. **Principio 4 (Reusability):** `InvoiceService` è generico per tutti i consumer: e-commerce (fatture ordini), SaaS (fatture abbonamenti), B2B (fatture contratti). Non ha logica specifica di un singolo consumer. Le operazioni sono "primitive" (create, get, void, list, search) non "composite" (createAndSendInvoiceForEcommerceOrder). **Principio 8 (Composability):** `InvoiceService` è componibile: `OrderFulfillmentService` compone `InvoiceService.createInvoice()` + `CustomerService.getAddress()` + `EmailService.sendPDF()`; `MonthlyBillingService` compone `InvoiceService.listInvoices()` + `PaymentService.batchCharge()`.

</details>
