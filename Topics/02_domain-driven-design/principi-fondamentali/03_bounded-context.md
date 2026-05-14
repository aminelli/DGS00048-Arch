# Bounded Context

← [Dominio e Sottodomini](02_dominio-sottodominio.md) | [Ubiquitous Language →](04_ubiquitous-language.md)

---

## Introduzione e motivazioni

**Bounded Context** è il confine esplicito entro cui un modello di dominio è definito e applicabile. Fuori da quel confine, le stesse parole possono avere significati diversi. Il BC è il cuore dello Strategic Design DDD.

**Problema risolto:** In un sistema enterprise, il concetto di "Cliente" nel CRM è diverso dal "Cliente" nella fatturazione, che è diverso dal "Cliente" nel sistema di spedizioni. Forzare un unico modello unificato porta a un modello gonfiato e confuso. Il Bounded Context delimita dove un termine ha un significato preciso e immutabile.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Bounded Context** | Confine esplicito — linguaggio, modello, persistenza separati |
| **Context Boundary** | Separazione implementativa (package, servizio, database) |
| **Ubiquitous Language** | Linguaggio valido e preciso *dentro* il BC |
| **Model Integrity** | Garanzia che il modello interno sia consistente e non contaminato |

---

## Come funziona — Un termine, più modelli

```mermaid
classDiagram
    namespace OrderContext {
        class Customer_Order {
            +customerId: CustomerId
            +shippingAddress: Address
            +preferredPayment: PaymentMethod
            +placeOrder()
        }
    }

    namespace BillingContext {
        class Customer_Billing {
            +taxId: TaxId
            +billingAddress: Address
            +vatExempt: boolean
            +generateInvoice()
        }
    }

    namespace SupportContext {
        class Customer_Support {
            +tier: SupportTier
            +openTickets: int
            +sla: SLAPolicy
            +createTicket()
        }
    }
```

Lo stesso "Cliente" ha modelli completamente diversi in tre Bounded Context — e va bene così.

---

## Esempi di codice

### Bounded Context separati per "Prodotto" (Java)

```java
// *** BC Catalogo Prodotti: vista del marketing ***
// Dominio: descrizione, immagini, categorizzazione
package com.ecommerce.catalog;

public class Product {                    // "Prodotto" nel contesto Catalogo
    private final ProductId     id;
    private final ProductName   name;
    private final Description   description;
    private final List<ImageUrl> images;
    private final Category      category;
    private final Set<Tag>      tags;

    // Comportamenti tipici di questo BC
    public void updateDescription(Description newDesc) { /* ... */ }
    public void addImage(ImageUrl url) { /* ... */ }
    public boolean isPublished() { /* ... */ return true; }
}

// *** BC Inventario: vista del magazzino ***
// Dominio: disponibilità, ubicazione, soglie di riordino
package com.ecommerce.inventory;

public class Product {                    // STESSO termine, modello COMPLETAMENTE diverso
    private final ProductId     id;       // stessa chiave — serve per correlazione
    private final StockQuantity quantity;
    private final WarehouseLocation location;
    private final ReorderThreshold  reorderAt;
    private boolean             reserved;

    // Comportamenti del BC inventario
    public void reserve(Quantity qty, OrderId orderId) { /* ... */ }
    public void release(OrderId orderId) { /* ... */ }
    public boolean needsReorder() {
        return quantity.isLessThan(reorderAt.getThreshold());
    }
}

// *** BC Pricing: vista della politica prezzi ***
package com.ecommerce.pricing;

public class Product {                    // Ancora lo stesso termine, terzo modello
    private final ProductId      id;
    private final Money          basePrice;
    private final PricingTier    tier;
    private final List<Discount> applicableDiscounts;
    private final TaxCategory    taxCategory;

    public Money calculatePrice(Quantity qty, CustomerId customerId) {
        Money price = basePrice.multiply(qty.value());
        for (Discount d : applicableDiscounts) {
            if (d.appliesTo(customerId, qty)) price = d.apply(price);
        }
        return price;
    }
}

// *** Traduzione tra BC: application service che coordina i tre BC ***
// Questo non è nel domain layer — è nel layer applicativo
package com.ecommerce.ordering.application;

public class CheckoutApplicationService {
    private final catalog.ProductRepository  catalogRepo;    // BC Catalogo
    private final inventory.StockRepository  inventoryRepo;  // BC Inventario
    private final pricing.PriceCalculator    priceCalc;     // BC Pricing

    public OrderConfirmation checkout(OrderRequest request) {
        // 1. Verifica che il prodotto esista e sia pubblicato (BC Catalogo)
        catalog.Product catalogProduct = catalogRepo.findById(request.productId())
            .orElseThrow(() -> new ProductNotFoundException(request.productId()));
        if (!catalogProduct.isPublished())
            throw new ProductNotAvailableException(request.productId());

        // 2. Verifica disponibilità e riserva (BC Inventario)
        inventory.Product inventoryProduct = inventoryRepo.findById(request.productId())
            .orElseThrow(() -> new StockNotFoundException(request.productId()));
        inventoryProduct.reserve(request.quantity(), request.orderId());

        // 3. Calcola il prezzo (BC Pricing)
        Money price = priceCalc.calculatePrice(request.productId(),
            request.quantity(), request.customerId());

        return new OrderConfirmation(request.orderId(), price, /* ... */);
    }
}
```

---

## Caso d'uso reale

**Contesto:** Amazon / Netflix.  
Amazon ha Bounded Context separati per: Catalog (ricerca prodotti), Orders (gestione ordini), Fulfillment (spedizioni), Billing (fatturazione), Reviews (recensioni). Un prodotto nel Catalog ha migliaia di attributi di marketing; lo stesso prodotto nel Fulfillment è solo un SKU con peso e dimensioni. Netflix ha BC separati per: Content (film e serie), Recommendations, Billing, User Profiles, Streaming. Ogni BC ha il suo team, il suo database, il suo deployment.

---

## Confronto: Un modello vs Bounded Context

| Aspetto | Unico modello globale | Bounded Context separati |
|---------|----------------------|--------------------------|
| **Semplicità iniziale** | Alta | Bassa |
| **Scalabilità del team** | Bassa — tutti cambiano lo stesso modello | Alta — team autonomi |
| **Chiarezza del modello** | Bassa — modello gonfiato | Alta — modello preciso per contesto |
| **Deployment** | Monolitico | Indipendente per BC |
| **Complessità di integrazione** | Bassa | Media-alta (Context Map) |

---

## Best practice

1. **Un BC per team** (Conway's Law) — il team possiede il BC e il suo modello.
2. **Database separato per BC** — nessun join tra tabelle di BC diversi.
3. **Comunicazione tra BC tramite messaggi o API** — mai shared database.
4. **Definire esplicitamente i confini** — documentare cosa è dentro e fuori ogni BC.
5. **Anti-Corruption Layer** alla frontiera tra BC quando i modelli sono molto diversi.

---

## Anti-pattern e errori comuni

1. **God Context:** un unico BC per tutto il sistema — equivale a un monolite senza confini.
2. **Database condiviso tra BC:** un BC modifica direttamente le tabelle di un altro — violazione del confine.
3. **Confini troppo granulari:** un BC per ogni Entity — overhead di comunicazione eccessivo.

---

## Riferimenti

- *Domain-Driven Design* — Eric Evans, cap. 14 (Maintaining Model Integrity)
- *Implementing Domain-Driven Design* — Vaughn Vernon, cap. 2

---

## Riepilogo

- Bounded Context definisce il confine di validità di un modello
- Lo stesso termine può avere significati diversi in BC diversi — è corretto
- Separazione: package separati, database separati, team separati
- Comunicazione tra BC tramite API o messaggi, mai database condiviso
- Conway's Law: la struttura dei BC tende a rispecchiare la struttura del team

---

## Domande di verifica

1. Perché lo stesso concetto ("Prodotto") può avere modelli diversi in BC diversi?
2. Cos'è la Conway's Law e come si relaziona ai Bounded Context?
3. **(Scelta multipla)** Due BC che condividono lo stesso database violano:
   - a) Single Responsibility Principle
   - b) L'isolamento del Bounded Context ✓
   - c) Il principio di Ubiquitous Language
   - d) Il pattern Repository
4. Un'azienda ha un sistema di gestione HR. Identifica almeno 3 Bounded Context e descrivi come "Dipendente" è modellato diversamente in ciascuno.

<details>
<summary>Risposte attese</summary>

1. Ogni Bounded Context ha uno scopo diverso e quindi ha bisogno di attributi e comportamenti diversi dello stesso concetto. Un "Prodotto" nel catalogo deve avere descrizioni, immagini, SEO — tutto ciò che serve al marketing. Nel magazzino, interessa solo la quantità, la posizione fisica, il codice SKU. Nel pricing, interessa il prezzo base, le categorie fiscali, gli sconti applicabili. Forzare un unico modello significherebbe avere una classe con decine di attributi, la maggior parte null in ogni contesto. Ogni BC ha il proprio modello che è ricco esattamente per il suo scopo e nulla più.
2. Conway's Law (Melvin Conway, 1968): "Le organizzazioni che progettano sistemi sono vincolate a produrre design che rispecchiano le strutture di comunicazione di quelle organizzazioni." In DDD: se tre team lavorano su tre BC separati, l'architettura risultante avrà naturalmente tre componenti separati. L'inverso (Inverse Conway Maneuver): si decide prima l'architettura dei BC desiderata, poi si organizza il team di conseguenza. Un BC per team è la regola pratica: il team è il full owner del modello, del codice, e del deployment.
3. b)
4. BC Payroll (busta paga): Dipendente = {matricola, livello contrattuale, RAL, CCNL, ore lavorate, detrazioni fiscali, IBAN}. BC Performance Management: Dipendente = {obiettivi, KPI, valutazioni, feedback 360°, piano di carriera}. BC Access Control: Dipendente = {username, ruoli, permessi, gruppi, badge ID, orari di accesso}. In ciascuno, "Dipendente" ha attributi completamente diversi e nessun campo è condiviso tranne l'identificativo (matricola) che serve per la correlazione tra BC.

</details>
