# Domain Service

← [Repository](05_repository.md) | [Factory →](07_factory.md)

---

## Introduzione e motivazioni

**Domain Service** è un oggetto stateless che contiene logica di dominio che non appartiene naturalmente a un'Entity o un Value Object. Quando un'operazione coinvolge più Aggregate o Value Object e non si può attribuire a nessuno di essi, si crea un Domain Service.

**Problema risolto:** Non tutta la logica di business si incapsula facilmente in un'Entity. Calcolare il prezzo di un ordine considerando sconti del cliente, promozioni attive e regole di pricing richiede informazioni da più Aggregate — non appartiene a uno solo. Un Domain Service porta questa logica nel layer di dominio, non nei Service applicativi.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Stateless** | Nessuno stato interno — solo comportamento |
| **Linguaggio del dominio** | Nome e metodi riflettono concetti UL |
| **Dipende dal dominio** | Usa Entity, VO, Repository (interfacce) |
| **Non è Application Service** | Non orchestra use case, non gestisce transazioni |

---

## Come funziona

```mermaid
flowchart LR
    AS[Application Service <br> Orchestra gli use case]
    DS[PricingDomainService\n<<Domain Service>>]
    OR[Order Aggregate]
    CU[Customer Entity]
    PR[PromotionRepository\n<<interface>>]
    PO[PricingPolicy VO]

    AS --> DS
    DS --> OR
    DS --> CU
    DS --> PR
    DS --> PO

    style DS fill:#d4edda
    style AS fill:#fff3cd
```

---

## Esempi di codice

### PricingDomainService e TransferService (Java)

```java
// *** Domain Service 1: Calcolo prezzo — coinvolge Order, Customer, Promotions ***
// Stateless: nessun campo di stato, metodi puri
public class PricingDomainService {
    private final PromotionRepository promotionRepository;  // Repository interface — no JPA diretto
    private final TaxCalculator       taxCalculator;        // altro Service di dominio

    public PricingDomainService(PromotionRepository promotionRepository,
                                TaxCalculator taxCalculator) {
        this.promotionRepository = promotionRepository;
        this.taxCalculator       = taxCalculator;
    }

    // Calcola il prezzo finale dell'ordine — logica che non appartiene a Order né a Customer
    public PricedOrder calculateFinalPrice(Order order, Customer customer) {
        // 1. Prezzo base: somma delle righe
        Money basePrice = order.calculateTotal();

        // 2. Sconto fedeltà: dipende dal tier del cliente (Silver/Gold/Platinum)
        Money loyaltyDiscount = applyLoyaltyDiscount(basePrice, customer.getLoyaltyTier());

        // 3. Promozioni attive: dipende dal repository promozioni
        List<Promotion> activePromotions = promotionRepository.findActiveForOrder(order);
        Money promotionDiscount = applyPromotions(basePrice.subtract(loyaltyDiscount), activePromotions);

        // 4. Prezzo netto = base - loyalty - promotions
        Money netPrice = basePrice.subtract(loyaltyDiscount).subtract(promotionDiscount);

        // 5. Tasse: dipende dall'indirizzo di spedizione
        Money taxes = taxCalculator.calculate(netPrice, order.getShippingAddress());

        // 6. Prezzo finale
        Money finalPrice = netPrice.add(taxes);

        return new PricedOrder(order.getId(), basePrice, loyaltyDiscount,
                               promotionDiscount, taxes, finalPrice);
    }

    private Money applyLoyaltyDiscount(Money basePrice, LoyaltyTier tier) {
        double discountRate = switch (tier) {
            case SILVER   -> 0.05;   // 5%
            case GOLD     -> 0.10;   // 10%
            case PLATINUM -> 0.15;   // 15%
            default       -> 0.0;    // STANDARD — no sconto
        };
        return basePrice.multiply((int)(discountRate * 100)).multiply(1); // semplificato
    }

    private Money applyPromotions(Money price, List<Promotion> promotions) {
        // Applica la promozione con sconto maggiore (no stacking)
        return promotions.stream()
            .map(p -> p.calculateDiscount(price))
            .max(Comparator.comparing(Money::getAmount))
            .orElse(Money.zero(price.getCurrency().getCurrencyCode()));
    }
}

// *** Domain Service 2: Trasferimento fondi — coinvolge due BankAccount Aggregate ***
// Classico esempio: non appartiene a nessuno dei due conti
public class MoneyTransferDomainService {
    private final ExchangeRateService exchangeRateService;  // recupera tassi di cambio

    public MoneyTransferDomainService(ExchangeRateService exchangeRateService) {
        this.exchangeRateService = exchangeRateService;
    }

    // Trasferisce denaro tra due BankAccount — non appartiene né a sourceAccount né a targetAccount
    public TransferResult transfer(BankAccount sourceAccount,
                                   BankAccount targetAccount,
                                   Money amount) {
        // 1. Verifica che il conto sorgente non sia frozen
        if (!sourceAccount.canWithdraw())
            throw new AccountNotAvailableException(sourceAccount.getId(), "Account sorgente non disponibile");

        // 2. Verifica capienza
        if (!sourceAccount.hasSufficientFunds(amount))
            throw new InsufficientFundsException(sourceAccount.getId(), amount);

        // 3. Conversione valuta se necessario
        Money targetAmount = amount;
        if (!amount.getCurrency().equals(targetAccount.getCurrency())) {
            ExchangeRate rate = exchangeRateService.getRate(
                amount.getCurrency(), targetAccount.getCurrency());
            targetAmount = rate.convert(amount);
        }

        // 4. Esegue il trasferimento — modifica entrambi gli Aggregate
        sourceAccount.debit(amount);
        targetAccount.credit(targetAmount);

        return new TransferResult(sourceAccount.getId(), targetAccount.getId(),
                                  amount, targetAmount, Instant.now());
    }
}

// *** Application Service: usa il Domain Service ***
@Service
public class OrderPricingApplicationService {
    private final OrderRepository      orderRepository;
    private final CustomerRepository   customerRepository;
    private final PricingDomainService pricingDomainService;

    @Transactional(readOnly = true)
    public PricedOrder getOrderPrice(OrderId orderId, CustomerId customerId) {
        Order    order    = orderRepository.findById(orderId).orElseThrow(...);
        Customer customer = customerRepository.findById(customerId).orElseThrow(...);

        // Delega la logica di dominio al Domain Service
        return pricingDomainService.calculateFinalPrice(order, customer);
    }
}
```

---

## Caso d'uso reale

**Contesto:** Calcolo pricing in un sistema e-commerce multi-tenant (es. Shopify).  
Il prezzo finale di un prodotto dipende da: prezzo base del prodotto, tier del cliente (wholesale/retail), promozioni attive nel tenant, regole fiscali per la giurisdizione dell'indirizzo di spedizione. Questa logica coinvolge `Product`, `Customer`, `Promotion`, `TaxRule` — non appartiene a nessuno di essi. Un `PricingDomainService` stateless incapsula le regole, è testabile con mock, e può essere usato da multiple Application Services (checkout, cart preview, quote generation).

---

## Domain Service vs Application Service

| Aspetto | Domain Service | Application Service |
|---------|----------------|---------------------|
| **Layer** | Domain | Application |
| **Stato** | Stateless | Stateless |
| **Scopo** | Logica di business | Orchestrazione use case |
| **Conosce** | Entity, VO, Repository (interfacce) | Domain Service, Repository, eventi |
| **Transazioni** | Non gestisce | Gestisce |
| **Esempio** | `PricingDomainService` | `CheckoutApplicationService` |

---

## Best practice

1. **Stateless:** nessun campo di stato — solo comportamento + dipendenze iniettate.
2. **Nome descrittivo UL:** `PricingDomainService`, `MoneyTransferDomainService` — non generico.
3. **Usare solo quando necessario:** se la logica appartiene a un'Entity, metterla lì.
4. **Testare in isolamento:** mock dei Repository — no database nei test del Domain Service.
5. **Distinguere da Application Service:** no gestione transazioni, no HTTP, no messaggi.

---

## Anti-pattern e errori comuni

1. **Domain Service come "svuota entità":** spostare tutta la logica fuori dalle Entity nel Domain Service — genera Anemic Domain Model.
2. **Application Service spacciato per Domain Service:** gestisce transazioni, chiama API esterne, pubblica messaggi — non è un Domain Service.
3. **Stateful Domain Service:** campo `currentPromotion` nello stato — viola l'apatridia, problemi in ambienti multi-thread.

---

## Riferimenti

- *Domain-Driven Design* — Eric Evans, cap. 5 (Services)
- *Implementing Domain-Driven Design* — Vaughn Vernon, cap. 7

---

## Riepilogo

- Domain Service per logica che non appartiene a un'Entity/VO singola
- Stateless: solo comportamento, zero stato interno
- Nel Domain Layer, usa UL per nome e metodi
- Distinguerlo dall'Application Service: no transazioni, no orchestrazione
- Usarlo solo quando necessario — non per svuotare le Entity

---

## Domande di verifica

1. Come si decide se una logica va in un'Entity o in un Domain Service?
2. Qual è la differenza tra Domain Service e Application Service?
3. **(Scelta multipla)** Un `CheckoutService` che chiama orderRepo, notifica email, pubblica evento Kafka e gestisce la transazione è:
   - a) Domain Service
   - b) Application Service ✓
   - c) Repository
   - d) Factory
4. Hai un sistema bancario. `transferFunds(BankAccount source, BankAccount target, Money amount)` — Entity method o Domain Service? Motiva.

<details>
<summary>Risposte attese</summary>

1. Il test è: "A quale Entity appartiene naturalmente questa logica?" Se un'operazione usa solo i dati/stato di una singola Entity, appartiene a quella Entity. Se coinvolge due o più Entity/Aggregate, o richiede accesso a servizi/repository esterni, e non è più naturale attribuirla a una sola Entity — allora è un Domain Service. Esempi: `order.calculateTotal()` appartiene a Order; `pricingService.calculateFinalPrice(order, customer)` coinvolge due Aggregate + regole esterne → Domain Service. Regola euristica: se il metodo deve prendere due Entity come parametri, è probabilmente un Domain Service.
2. Domain Service: nel Domain Layer; contiene regole di business che non appartengono a un'Entity; stateless; usa UL; non gestisce transazioni; non conosce Application Layer. Application Service: nell'Application Layer; orchestra un use case (sequenza di operazioni per rispondere a un comando); gestisce transazioni (@Transactional); chiama Domain Service, Repository, pubblica eventi; converte tra DTO e Domain Model. Analogia: il Domain Service è come un esperto di dominio che sa come calcolare il prezzo; l'Application Service è il direttore d'orchestra che coordina il processo di checkout.
3. b)
4. `transferFunds` è un Domain Service. Motivo: l'operazione coinvolge due `BankAccount` Aggregate distinti — non può stare in uno solo dei due senza che quello "conosca" l'altro (accoppiamento diretto). Se mettessimo il metodo in `BankAccount.transferTo(other)`, `BankAccount` dovrebbe ricevere un altro `BankAccount` come parametro e modificarlo — cosa inconsueta per un'Entity. Inoltre la logica include potenzialmente conversione di valuta (terzo servizio) e validazioni cross-account. `MoneyTransferDomainService.transfer(source, target, amount)` è la soluzione DDD corretta.

</details>
