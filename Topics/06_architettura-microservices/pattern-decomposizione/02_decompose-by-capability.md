# Decompose by Business Capability

← [Introduzione Decomposizione](./01_introduzione.md) | [Decompose by Subdomain →](./03_decompose-by-subdomain.md)

---

## Introduzione e motivazioni

**Decompose by Business Capability** è il pattern che identifica i microservizi a partire dalle **capacità di business**: le attività fondamentali che l'organizzazione deve svolgere per creare valore. Una business capability risponde alla domanda *"cosa fa il business?"* — non come lo fa tecnicamente.

Ogni business capability diventa un candidato microservizio con il proprio team, il proprio database e il proprio ciclo di deployment.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Business Capability** | Attività fondamentale dell'organizzazione (es. "gestire i pagamenti") |
| **Capability Map** | Struttura gerarchica delle capability di un'organizzazione |
| **Team ownership** | Un team possiede interamente una o più capability |
| **Domain Expert** | Chi conosce la capability di business (non il tecnico) |

---

## Come funziona

```mermaid
flowchart TB
    subgraph E-Commerce Business Capabilities
        direction TB

        subgraph Customer Management
            CM1[Customer Registration]
            CM2[Customer Authentication]
            CM3[Customer Profile]
        end

        subgraph Product Management
            PM1[Product Catalog]
            PM2[Pricing]
            PM3[Inventory]
        end

        subgraph Order Management
            OM1[Order Placement]
            OM2[Order Fulfillment]
            OM3[Returns & Refunds]
        end

        subgraph Payment
            PAY1[Payment Processing]
            PAY2[Fraud Detection]
            PAY3[Invoicing]
        end

        subgraph Delivery
            D1[Shipping]
            D2[Tracking]
            D3[Warehouse Mgmt]
        end
    end

    subgraph Microservizi
        direction LR
        S1[customer-service]
        S2[product-catalog-service]
        S3[pricing-service]
        S4[inventory-service]
        S5[order-service]
        S6[payment-service]
        S7[shipping-service]
    end

    CM1 & CM2 & CM3 --> S1
    PM1 --> S2
    PM2 --> S3
    PM3 --> S4
    OM1 & OM2 & OM3 --> S5
    PAY1 & PAY2 & PAY3 --> S6
    D1 & D2 & D3 --> S7
```

---

## Esempi di codice

```java
// *** Decomposizione per business capability — e-commerce ***

// =========================================================
// CAPABILITY: "Payment Processing"
// Servizio: payment-service
// Responsabilità: tutto ciò che riguarda i pagamenti
// Team: "Team Payments" (4-6 persone, full-stack)
// DB: PostgreSQL dedicato — schema PAYMENTS
// =========================================================
@RestController
@RequestMapping("/api/v1/payments")
public class PaymentController {

    // Operazioni che appartengono alla capability "Payment Processing"
    @PostMapping
    public ResponseEntity<PaymentResponse> processPayment(
            @Valid @RequestBody ProcessPaymentRequest req) {
        PaymentResult result = paymentService.process(req);
        return ResponseEntity.ok(PaymentResponse.from(result));
    }

    @PostMapping("/{paymentId}/refund")
    public ResponseEntity<RefundResponse> refundPayment(
            @PathVariable String paymentId,
            @Valid @RequestBody RefundRequest req) {
        return ResponseEntity.ok(paymentService.refund(paymentId, req.getAmount()));
    }

    @GetMapping("/{paymentId}")
    public ResponseEntity<PaymentDto> getPayment(@PathVariable String paymentId) {
        return ResponseEntity.ok(paymentService.findById(paymentId));
    }
}

// =========================================================
// CAPABILITY: "Product Catalog"
// Servizio: product-catalog-service
// Responsabilità: descrizione prodotti, immagini, categorie
// NON gestisce prezzi (Pricing), NON gestisce stock (Inventory)
// =========================================================
@RestController
@RequestMapping("/api/v1/products")
public class ProductController {

    @GetMapping("/{productId}")
    public ProductDto getProduct(@PathVariable String productId) {
        return productQueryService.findById(productId);
    }

    @GetMapping("/search")
    public Page<ProductDto> searchProducts(
            @RequestParam String query,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {
        return productQueryService.search(query, PageRequest.of(page, size));
    }

    @PostMapping
    @PreAuthorize("hasRole('PRODUCT_MANAGER')")
    public ResponseEntity<ProductDto> createProduct(
            @Valid @RequestBody CreateProductCommand cmd) {
        String id = productCommandService.create(cmd);
        return ResponseEntity.created(URI.create("/api/v1/products/" + id)).build();
    }
}

// =========================================================
// CAPABILITY: "Pricing"
// SEPARATA da Product Catalog — perché?
// - I prezzi cambiano molto più spesso dei dati del prodotto
// - Il team Pricing ha logica complessa (sconti, promozioni, B2B pricing)
// - Scalabilità diversa: molti read di pricing durante Black Friday
// =========================================================
@RestController
@RequestMapping("/api/v1/prices")
public class PricingController {

    @GetMapping("/{productId}")
    public PriceResponse getPrice(
            @PathVariable String productId,
            @RequestParam(required = false) String customerId,
            @RequestParam(required = false) String promoCode) {

        // La logica di pricing è isolata: regole B2B, promozioni, loyality points
        PricingContext ctx = PricingContext.of(customerId, promoCode);
        return pricingService.calculatePrice(productId, ctx);
    }

    @GetMapping("/bulk")
    public Map<String, PriceResponse> getBulkPrices(
            @RequestParam List<String> productIds,
            @RequestParam(required = false) String customerId) {
        return pricingService.calculateBulkPrices(productIds, customerId);
    }
}

// =========================================================
// CLIENT: il frontend chiama più servizi per costruire la pagina prodotto
// In produzione: l'API Gateway o un BFF aggrega le chiamate
// =========================================================
public class ProductPageAggregator {

    private final ProductCatalogClient catalogClient;
    private final PricingClient        pricingClient;
    private final InventoryClient      inventoryClient;

    public ProductPageDto buildProductPage(String productId, String customerId) {
        // Chiamate parallele ai tre servizi indipendenti
        CompletableFuture<ProductDto>   product   = catalogClient.getProductAsync(productId);
        CompletableFuture<PriceResponse> price    = pricingClient.getPriceAsync(productId, customerId);
        CompletableFuture<Integer>      available = inventoryClient.getAvailabilityAsync(productId);

        // Aggrega i risultati dopo che tutti e tre hanno risposto
        return CompletableFuture.allOf(product, price, available)
            .thenApply(v -> ProductPageDto.builder()
                .product(product.join())
                .price(price.join())
                .availableQuantity(available.join())
                .build())
            .join();
    }
}
```

---

## Caso d'uso reale

**Contesto:** Zalando — Capability-based decomposition.  
Zalando (e-commerce fashion) ha applicato Decompose by Business Capability per costruire la propria piattaforma di 200+ microservizi. Le capability principali: `Catalog` (prodotti e foto), `Pricing` (prezzi dinamici per stagione e mercato), `Inventory` (stock nei magazzini europei), `Orders`, `Payments`, `Logistics`, `Customer`. Ogni capability ha un "team prodotto" autonomo. Il `Catalog` ha il suo ElasticSearch; `Pricing` usa Redis per le regole; `Inventory` usa PostgreSQL con partitioning. La separazione di `Pricing` da `Catalog` permette aggiornamenti massivi di prezzi (milioni durante i saldi) senza impattare le performance del catalogo.

---

## Confronto con decomposizione per sottodominio DDD

| Criterio | Decompose by Capability | Decompose by Subdomain |
|----------|------------------------|------------------------|
| **Punto di partenza** | Business: "cosa fa il business?" | Dominio: "qual è il linguaggio ubiquo?" |
| **Strumento** | Capability Map | Event Storming, Context Map |
| **Granularità** | Business function | Bounded Context |
| **Chi lo definisce** | Business analyst + architect | Domain expert + developer |
| **Quando usarlo** | Sistema nuovo, dominio chiaro | DDD già adottato |
| **Risultato** | Servizi allineati al org-chart | Servizi allineati al dominio |

---

## Best practice

1. **Capability Map con il business** — coinvolgere stakeholder di business nella definizione delle capability, non solo tecnici.
2. **Massimo 2-3 capability per servizio** — il raggruppamento di capability correlate è accettabile nelle prime fasi.
3. **Separare le capability con diverse cadenze di cambiamento** — Pricing cambia spesso; Product Catalog raramente → servizi separati.
4. **Un team per capability** — evitare che un team possieda 10 servizi; meglio un team per 1-3 capability correlate.
5. **Documentare la capability map** — la mappa è un artefatto architetturale da mantenere aggiornato.

---

## Anti-pattern e errori comuni

1. **Capability troppo granulare:** `GetCustomerEmailService`, `UpdateCustomerPasswordService` — un microservizio per ogni endpoint REST → overhead insostenibile.
2. **Capability allineate alla struttura tecnica:** `frontend-service`, `backend-service`, `database-service` — decomposizione tecnica mascherata da business capability.
3. **Ignorare la Conway's Law:** disegnare capability che nessun team possiede interamente → ownership frammentata, deploy coordinati.

---

## Riferimenti

- *Building Microservices* — Sam Newman, O'Reilly 2021, cap. 2
- *Team Topologies* — Skelton & Pais, 2019
- *Microservices Patterns* — Chris Richardson, Manning 2018

---

## Riepilogo

- Business Capability = attività fondamentale che crea valore per l'organizzazione
- Ogni capability è un candidato microservizio con team, DB e deploy autonomi
- La Capability Map è l'artefatto di partenza — costruita con il business
- Separare le capability con diverse cadenze di cambiamento → autonomia di deployment
- Conway's Law: la struttura dei team deve rispecchiare la struttura dei servizi

---

## Domande di verifica

1. Come si identifica una "business capability" e in cosa differisce da una funzionalità tecnica?
2. Perché Zalando ha separato `Pricing` da `Product Catalog`?
3. **(Scelta multipla)** Un'azienda logistica ha: tracking GPS dei veicoli, pianificazione dei percorsi, gestione del magazzino, gestione dei driver, fatturazione clienti. Quante business capability principali sono identificabili?
   - a) 1
   - b) 3
   - c) 5 ✓
   - d) 10
4. Il tuo team ha identificato le capability: `User Authentication`, `User Profile`, `User Preferences`, `User Notifications`. Li mergeresti in un unico `user-service` o li manterresti separati? Giustifica la risposta con i principi del pattern.

<details>
<summary>Risposte attese</summary>

1. Una **business capability** risponde alla domanda "cosa fa il business per creare valore?" — è un'attività permanente dell'organizzazione, indipendente dalla tecnologia. Es: "gestire i pagamenti", "mantenere il catalogo prodotti", "spedire gli ordini". Una **funzionalità tecnica** risponde a "come lo facciamo tecnicamente?" — es: "servizio CRUD per tabella products", "layer di autenticazione JWT", "cache Redis per le sessioni". La differenza pratica: se cambio la tecnologia (da Oracle a PostgreSQL, da REST a gRPC), la business capability rimane la stessa; la funzionalità tecnica cambia completamente. Identificare le capability: intervistare stakeholder di business ("quali attività svolge il vostro dipartimento?"), costruire la capability map, poi mappare le capability ai servizi.
2. Zalando ha separato `Pricing` da `Product Catalog` per tre ragioni: (1) **Cadenza di cambiamento diversa** — i dati del catalogo (nome, descrizione, foto) cambiano raramente; i prezzi cambiano continuamente (ogni stagione, ogni mercato, promozioni flash, sconti personalizzati). Servizi separati → deploy indipendenti. (2) **Scalabilità diversa** — durante i saldi, il sistema di pricing riceve milioni di richieste per aggiornamenti e query; il catalogo ha traffico stabile. Con `Pricing` come servizio separato si scala solo quello. (3) **Logica di dominio diversa** — le regole di pricing sono complesse (prezzi B2B vs B2C, sconti per loyality, prezzi per paese) e gestite da un team specializzato; il catalogo è gestito dal team merchandising.
3. c)
4. Raccomandazione: **unire in un unico `user-service`**, almeno nelle fasi iniziali, per le seguenti ragioni: (1) **Cohesion:** tutte e quattro le capability riguardano lo stesso dominio "utente" — le entità principali sono `User` e `UserPreferences`, fortemente correlate; (2) **Team size:** mantenere 4 servizi separati richiede 4 pipeline CI/CD, 4 database, 4 configuration sets — overhead sproporzionato per un team piccolo; (3) **Coupling:** `User Authentication` ha bisogno dei dati di `User Profile` (es. email per il JWT claim); `User Notifications` ha bisogno delle `User Preferences` (es. "non inviare notifiche di notte"); separarli creerebbe chiamate sincrone costanti tra servizi. Eccezione: separare `User Notifications` se in futuro gestisce canali complessi (email + push + SMS) con un volume alto → diventerebbe una capability indipendente con il proprio team. Principio: *inizia coarse-grained, separa quando senti il dolore reale dell'accoppiamento*.

</details>
