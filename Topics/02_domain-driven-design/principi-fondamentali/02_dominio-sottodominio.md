# Dominio e Sottodomini

← [Introduzione DDD](01_introduzione.md) | [Bounded Context →](03_bounded-context.md)

---

## Introduzione e motivazioni

**Dominio** è l'area di attività che il software automatizza. In un'azienda e-commerce, il dominio è la gestione degli ordini, dei prodotti, dei pagamenti, della logistica. Il dominio non è la tecnologia: non è il database, non è il framework — è il problema di business.

Un dominio grande si decompone in **sottodomini** per gestirne la complessità. DDD classifica i sottodomini in tre tipi con implicazioni architetturali diverse.

---

## Concetti chiave

| Tipo di sottodominio | Descrizione | Strategia di build |
|---------------------|-------------|-------------------|
| **Core Domain** | Differenziatore competitivo — il cuore del business | Build internamente; massimo investimento DDD |
| **Supporting Subdomain** | Supporta il Core ma non è differenziante | Build internamente con meno rigore DDD |
| **Generic Subdomain** | Funzionalità generica presente in ogni azienda | Buy (SaaS) o Open Source |

---

## Come funziona — Mappa dei sottodomini

```mermaid
flowchart TB
    subgraph Core["Core Domain (differenziante)"]
        REC[Sistema di\nRaccomandazione]
        PRICE[Dynamic\nPricing Engine]
    end

    subgraph Supporting["Supporting Subdomain"]
        INV[Gestione\nInventario]
        SHIP[Logistica\nSpedizioni]
        REVIEW[Recensioni\nProdotti]
    end

    subgraph Generic["Generic Subdomain (buy/OSS)"]
        AUTH[Autenticazione\nSSO / OAuth2]
        NOTIFY[Notifiche\nemail/SMS]
        PAYMENT[Pagamenti\nStripe/PayPal]
    end

    Core --> Supporting
    Supporting --> Generic

    style Core fill:#ff6b6b,color:#fff
    style Supporting fill:#4ecdc4,color:#fff
    style Generic fill:#95a5a6,color:#fff
```

---

## Esempi di codice

### Modello del dominio e-commerce — classificazione dei package (Java)

```java
// *** Core Domain: algoritmo di raccomandazione — massima cura del modello ***
// Questo è il cuore competitivo di Amazon — tutto il DDD completo qui
package com.ecommerce.core.recommendation;

public class RecommendationEngine {
    // Regole di business complesse, modello ricco
    // Entity, Aggregate, Value Object, Domain Service completi

    public List<ProductRecommendation> recommend(CustomerId customerId,
                                                  BrowsingHistory history,
                                                  PurchaseContext context) {
        // Logica proprietaria e differenziante
        // ...
        return List.of(); // implementazione reale omessa
    }
}

// *** Supporting Subdomain: gestione inventario — modello più semplice ***
// Importante ma non differenziante — build interno con meno rigore
package com.ecommerce.supporting.inventory;

public class InventoryService {
    // Entity e Value Object essenziali — meno raffinamento
    public boolean isAvailable(ProductId productId, Quantity quantity) {
        return stockRepository.findByProductId(productId)
            .map(s -> s.getQuantity().isAtLeast(quantity))
            .orElse(false);
    }

    public void reserve(ProductId productId, Quantity quantity, OrderId orderId) {
        Stock stock = stockRepository.findByProductId(productId)
            .orElseThrow(() -> new StockNotFoundException(productId));
        stock.reserve(quantity, orderId); // può lanciare InsufficientStockException
        stockRepository.save(stock);
    }
}

// *** Generic Subdomain: notifiche — usare un SaaS (SendGrid, Twilio) ***
// Non costruire — comprare. Avvolto da un'interfaccia anti-corruption
package com.ecommerce.generic.notification;

// Anti-corruption layer: isola il dominio dall'API esterna
public interface NotificationService {
    void sendOrderConfirmation(OrderId orderId, CustomerEmail email);
    void sendShippingUpdate(OrderId orderId, TrackingCode trackingCode);
}

// Implementazione che chiama SendGrid — nel layer infrastruttura
public class SendGridNotificationService implements NotificationService {
    private final SendGridClient sendGrid; // libreria esterna

    @Override
    public void sendOrderConfirmation(OrderId orderId, CustomerEmail email) {
        // Trasformazione dal modello di dominio all'API SendGrid
        sendGrid.send(new SendGridEmail(email.value(), "Ordine confermato: " + orderId.value()));
    }

    @Override
    public void sendShippingUpdate(OrderId orderId, TrackingCode trackingCode) {
        sendGrid.send(new SendGridEmail(/* ... */));
    }
}
```

---

## Caso d'uso reale

**Contesto:** Amazon.  
Il Core Domain di Amazon è il motore di raccomandazione e il pricing dinamico — sviluppati internamente con centinaia di ingegneri. L'inventario (Supporting) è build interno ma con meno ingegneria sofisticata. L'autenticazione (Cognito per clienti esterni), i pagamenti, e le email (SES/SNS) sono Generic — offerti come servizi riutilizzabili anche ad altre aziende via AWS.

---

## Confronto Core vs Supporting vs Generic

| Criterio | Core | Supporting | Generic |
|----------|------|------------|---------|
| **Vantaggio competitivo** | Diretto | Indiretto | Nessuno |
| **Complessità modello** | Alta | Media | Bassa |
| **Build vs Buy** | Build | Build | Buy/OSS |
| **Investimento DDD** | Massimo | Medio | Minimo |
| **Team ownership** | Senior engineers | Qualsiasi | Vendor |

---

## Best practice

1. **Identificare il Core Domain prima di tutto** — è dove il team senior deve concentrarsi.
2. **Non applicare DDD completo al Generic Subdomain** — spreco di risorse.
3. **Usare Anti-Corruption Layer** per i Generic Subdomain acquistati — protegge il modello di dominio dalle API esterne.
4. **Rivalutare periodicamente** cosa è Core: ieri era differenziante, oggi è commodity?
5. **Coinvolgere i domain expert** nell'identificazione — spesso lo sviluppo sbaglia la classificazione.

---

## Anti-pattern e errori comuni

1. **Tutto Core:** investire DDD completo su funzionalità generiche come autenticazione — waste massiccio.
2. **Comprare il Core Domain:** usare un CRM preconfezionato per il cuore del business — perdi il differenziatore competitivo.
3. **Supporting che diventa Core:** un sottodominio di supporto cresce e diventa critico senza che il team se ne accorga — rivedere regolarmente.

---

## Riferimenti

- *Domain-Driven Design Distilled* — Vaughn Vernon, cap. 2
- *Strategic Monoliths and Microservices* — Vaughn Vernon, 2021

---

## Riepilogo

- Il dominio si decompone in sottodomini: Core, Supporting, Generic
- Core Domain = differenziatore competitivo → massimo investimento DDD
- Supporting Subdomain → build interno con meno rigore
- Generic Subdomain → Buy o Open Source + Anti-Corruption Layer
- Identificare correttamente la classificazione è il primo passo strategico

---

## Domande di verifica

1. Quali sono i tre tipi di sottodominio e come si differenziano?
2. Perché è importante l'Anti-Corruption Layer per i Generic Subdomain?
3. **(Scelta multipla)** Un'azienda fintech che usa Stripe per i pagamenti applica:
   - a) Core Domain strategy
   - b) Generic Subdomain strategy ✓
   - c) Supporting Subdomain strategy
   - d) Nessuna strategia DDD
4. Come evolve la classificazione Core/Supporting/Generic nel tempo? Fai un esempio.

<details>
<summary>Risposte attese</summary>

1. Core Domain: differenziatore competitivo, unico per l'azienda, build interno con massimo investimento DDD (es. algoritmo di raccomandazione di Netflix). Supporting Subdomain: supporta il Core ma non è differenziante, build interno con meno rigore DDD (es. gestione catalogazione prodotti). Generic Subdomain: funzionalità presente in ogni azienda, nessun valore competitivo, Buy/OSS (es. autenticazione, pagamenti, email). La differenza chiave: il Core genera il business, il Supporting lo abilita, il Generic è commodity.
2. Senza Anti-Corruption Layer, il modello di dominio si inquina con i concetti e le strutture dell'API esterna. Es. Stripe usa `PaymentIntent`, `Charge`, `Customer` — questi termini non appartengono al Ubiquitous Language dell'azienda. Se il codice di dominio usa `StripeCustomer` invece di `Customer`, diventa accoppiato all'implementazione. Se domani si cambia da Stripe a Adyen, bisogna modificare il dominio invece dell'infrastruttura. ACL traduce tra il modello esterno e quello interno.
3. b)
4. Esempio: Le mappe stradali erano Core per Nokia/TomTom (differenziatore). Quando Google Maps è diventato disponibile via API, le mappe sono diventate Generic — molte aziende usano Google Maps API invece di costruire la propria. Oggi il Core della navigazione si è spostato su dati real-time, predizione del traffico, integrazione con sistemi locali. Periodicità di revisione consigliata: ogni 6-12 mesi, specialmente nei mercati tech dove il panorama dei servizi SaaS evolve rapidamente.

</details>
