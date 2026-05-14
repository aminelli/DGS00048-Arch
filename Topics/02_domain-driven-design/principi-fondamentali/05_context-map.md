# Context Map

← [Ubiquitous Language](04_ubiquitous-language.md) | [Tactical Patterns — Introduzione →](../tactical-patterns/01_introduzione.md)

---

## Introduzione e motivazioni

**Context Map** è la rappresentazione delle relazioni tra Bounded Context: chi dipende da chi, come si traducono i modelli alla frontiera, e quali dinamiche organizzative esistono tra i team. È lo strumento di Strategic Design che mostra il "territorio" del sistema.

**Problema risolto:** Sapere che esistono Bounded Context separati non basta — bisogna capire come comunicano, come si traducono i modelli, e quali sono i rischi di dipendenza. La Context Map rende esplicite queste relazioni e i loro pattern di integrazione.

---

## Concetti chiave — Pattern di relazione tra BC

| Pattern | Acronimo | Descrizione |
|---------|----------|-------------|
| **Shared Kernel** | SK | Due BC condividono un sottoinsieme del modello — coordinazione richiesta |
| **Customer/Supplier** | C/S | BC a valle consuma il BC a monte — a valle ha potere contrattuale |
| **Conformist** | CF | BC a valle adotta il modello del BC a monte senza modifiche |
| **Anti-Corruption Layer** | ACL | Strato di traduzione che protegge il modello del BC dalle API esterne |
| **Open Host Service** | OHS | BC espone API pubblica con protocollo definito per i consumatori |
| **Published Language** | PL | Linguaggio condiviso e documentato per l'integrazione (es. JSON schema, Protobuf) |
| **Separate Ways** | SW | Due BC non si integrano — soluzioni indipendenti |

---

## Come funziona — Context Map e-commerce

```mermaid
flowchart TB
    CAT[Catalog BC\n🛍️ Prodotti]
    INV[Inventory BC\n📦 Stock]
    ORD[Orders BC\n🛒 Ordini]
    PAY[Payment BC\n💳 Pagamenti]
    SHIP[Shipping BC\n🚚 Spedizioni]
    NOTIF[Notification BC\n📧 Email/SMS]
    AUTH[Auth BC\n🔐 Autenticazione\nexternal: Keycloak]

    CAT -->|OHS + PL\nREST API| ORD
    INV -->|C/S upstream\nReserve stock| ORD
    PAY -->|ACL\nStripe/PayPal\nexternal| ORD
    ORD -->|OHS + PL\nDomain Events| SHIP
    ORD -->|CF\nConformist| NOTIF
    AUTH -->|ACL\nOAuth2 JWT| ORD

    style AUTH fill:#95a5a6
    style PAY fill:#95a5a6
```

---

## Esempi di codice

### Anti-Corruption Layer per integrazione con sistema legacy (Java)

```java
// Scenario: il BC Orders deve integrarsi con un sistema legacy di pagamenti
// che ha un modello incompatibile (XML, termini obsoleti)

// *** Modello legacy (fuori controllo del team) ***
// Il sistema legacy usa "TxAmount" invece di "Money", "CustRef" invece di "CustomerId"
public class LegacyPaymentRequest {
    public String custRef;         // "cust_ref" nel legacy
    public double txAmount;        // importo in double (anti-pattern — no BigDecimal)
    public String currencyCode;
    public String merchantCode;
    public int    txType;          // 1=charge, 2=refund, 3=partial — numeri magici
}

public class LegacyPaymentResponse {
    public int    statusCode;      // 0=ok, 1=declined, 2=error, 3=pending — numeri magici
    public String txRef;           // riferimento della transazione
    public String errorMsg;
}

// *** Modello di dominio del BC Orders (pulito, UL corretto) ***
public record PaymentRequest(CustomerId customerId, Money amount, OrderId orderId) {}

public enum PaymentResult { ACCEPTED, DECLINED, PENDING, ERROR }
public record PaymentConfirmation(PaymentId paymentId, PaymentResult result) {}

// *** Anti-Corruption Layer: traduce tra il dominio e il sistema legacy ***
@Component
public class LegacyPaymentGatewayACL {
    private static final String MERCHANT_CODE = "ECOM-01";
    private final LegacyPaymentClient legacyClient;  // client del sistema legacy

    public LegacyPaymentGatewayACL(LegacyPaymentClient legacyClient) {
        this.legacyClient = legacyClient;
    }

    // Metodo esposto al dominio — usa il linguaggio del dominio
    public PaymentConfirmation charge(PaymentRequest request) {
        // Traduzione: modello dominio → modello legacy
        LegacyPaymentRequest legacyReq = tolegacyRequest(request);

        // Chiamata al sistema legacy
        LegacyPaymentResponse legacyResp = legacyClient.submitTransaction(legacyReq);

        // Traduzione: risposta legacy → modello dominio
        return fromLegacyResponse(legacyResp);
    }

    // *** Traduzione outbound: dominio → legacy ***
    private LegacyPaymentRequest tolegacyRequest(PaymentRequest req) {
        LegacyPaymentRequest legacyReq = new LegacyPaymentRequest();
        legacyReq.custRef      = req.customerId().value();           // CustomerId → custRef
        legacyReq.txAmount     = req.amount().amountAsDouble();      // Money → double
        legacyReq.currencyCode = req.amount().currency().isoCode();
        legacyReq.merchantCode = MERCHANT_CODE;
        legacyReq.txType       = 1;  // 1 = charge
        return legacyReq;
    }

    // *** Traduzione inbound: legacy → dominio ***
    private PaymentConfirmation fromLegacyResponse(LegacyPaymentResponse resp) {
        PaymentId paymentId = new PaymentId(resp.txRef);
        PaymentResult result = switch (resp.statusCode) {
            case 0  -> PaymentResult.ACCEPTED;   // 0 = ok → ACCEPTED
            case 1  -> PaymentResult.DECLINED;   // 1 = declined → DECLINED
            case 3  -> PaymentResult.PENDING;    // 3 = pending → PENDING
            default -> {
                System.err.println("[ACL] Status legacy sconosciuto: " + resp.statusCode
                    + " - " + resp.errorMsg);
                yield PaymentResult.ERROR;
            }
        };
        return new PaymentConfirmation(paymentId, result);
    }
}

// Il BC Orders usa solo il modello pulito — non conosce il legacy
public class OrderPaymentService {
    private final LegacyPaymentGatewayACL paymentGateway;

    public void processPayment(Order order) {
        PaymentRequest req = new PaymentRequest(
            order.getCustomerId(),
            order.getTotal(),
            order.getId()
        );

        // Il dominio non sa nulla del sistema legacy
        PaymentConfirmation confirmation = paymentGateway.charge(req);

        if (confirmation.result() == PaymentResult.ACCEPTED) {
            order.markAsPaid(confirmation.paymentId());
        } else {
            order.markPaymentFailed(confirmation.result());
        }
    }
}
```

---

## Caso d'uso reale

**Contesto:** Netflix — Context Map tra BC principali.  
Netflix ha un BC Content (catalogo film/serie) upstream che serve come Open Host Service con Published Language (JSON API). Il BC Recommendations consuma il catalogo come Conformist (adotta il modello del Content BC). Il BC Billing usa un ACL verso Stripe (pagamenti esterni). Il BC Streaming (riproduzione video) è Customer/Supplier con il Content BC — il team Streaming ha potere contrattuale sul team Content per i requisiti di delivery.

---

## Pattern di relazione — quando usarli

| Situazione | Pattern consigliato |
|------------|---------------------|
| BC esterno non modificabile (Stripe, legacy) | ACL |
| BC interno con molti consumatori | OHS + PL |
| Team in rapporto gerarchico | Customer/Supplier |
| Vendor o sistema esterno senza potere contrattuale | Conformist |
| Due team con coordinazione stretta | Shared Kernel (con cautela) |
| Funzionalità completamente indipendenti | Separate Ways |

---

## Best practice

1. **Disegnare la Context Map all'inizio del progetto** — rende visibili le dipendenze prima di scrivere codice.
2. **Preferire OHS + PL** per i BC che hanno molti consumatori — l'API pubblica con schema definito riduce l'accoppiamento.
3. **ACL sempre verso sistemi esterni** — mai far entrare il modello esterno nel dominio.
4. **Evitare Shared Kernel** se possibile — la coordinazione richiesta tra team è costosa.
5. **Aggiornare la Context Map** quando cambiano le relazioni — è documentazione vivente.

---

## Anti-pattern e errori comuni

1. **Shared Kernel non coordinato:** due team modificano il kernel condiviso indipendentemente — conflitti, breaking changes.
2. **Conformist involontario:** il team adotta il modello upstream senza scelta consapevole — perde autonomia del modello.
3. **Context Map non documentata:** le relazioni esistono ma non sono esplicite — impossibile ragionare sull'impatto dei cambiamenti.

---

## Riferimenti

- *Domain-Driven Design* — Eric Evans, cap. 14
- *Implementing Domain-Driven Design* — Vaughn Vernon, cap. 3
- DDD Reference (free PDF) — Eric Evans, 2015

---

## Riepilogo

- Context Map mostra le relazioni tra Bounded Context e i loro pattern di integrazione
- ACL protegge il modello dai sistemi esterni o legacy
- OHS + PL è lo standard per BC con molti consumatori
- Customer/Supplier formalizza il rapporto di dipendenza tra BC
- La Context Map è documentazione vivente — va aggiornata col sistema

---

## Domande di verifica

1. Cos'è un Anti-Corruption Layer e quando è necessario?
2. Qual è la differenza tra Conformist e Customer/Supplier?
3. **(Scelta multipla)** Un BC che espone un'API REST con JSON Schema documentato applica:
   - a) Shared Kernel
   - b) Open Host Service + Published Language ✓
   - c) Anti-Corruption Layer
   - d) Conformist
4. Disegna (a parole o con Mermaid) la Context Map di un sistema bancario con BC: Conti Correnti, Prestiti, Carte di Credito, Autenticazione (IAM esterno), Notifiche (SaaS).

<details>
<summary>Risposte attese</summary>

1. ACL è uno strato di traduzione che separa il modello del BC interno dal modello di un sistema esterno o legacy. È necessario quando: (1) si integra un sistema esterno con API/modello non modificabile (Stripe, sistemi legacy); (2) il modello esterno usa termini diversi dall'UL del BC; (3) si vuole isolare il dominio da futuri cambiamenti dell'API esterna. L'ACL traduce bidirezionalmente: modello dominio → formato API esterna (outbound) e risposta API esterna → modello dominio (inbound).
2. Conformist: il BC a valle adotta completamente il modello del BC a monte senza modifiche né potere contrattuale. Il team a valle non ha voce in capitolo sui cambiamenti. Customer/Supplier: il BC a valle (Customer) ha potere contrattuale — può richiedere modifiche al BC a monte (Supplier), che si impegna a soddisfare le esigenze del consumatore. C/S è preferibile quando i team sono nella stessa organizzazione; Conformist si usa quando non si ha alcun controllo sull'upstream (vendor, sistema esterno).
3. b)
4. Conti Correnti (core) → Prestiti: Customer/Supplier (Prestiti dipende dai Conti per i pagamenti delle rate). Conti Correnti → Carte di Credito: Customer/Supplier (Carte dipende dai Conti per l'addebito). IAM (Autenticazione, esterno) → tutti i BC: ACL (ogni BC ha il proprio strato di traduzione JWT → identità interna). Notifiche (SaaS, es. Twilio) → da Conti e Carte: ACL (i BC invocano l'API Twilio tramite ACL). Conti Correnti: OHS + PL (espone API pubblica per i BC interni). Carte ↔ Prestiti: Separate Ways (non si integrano direttamente).

</details>
