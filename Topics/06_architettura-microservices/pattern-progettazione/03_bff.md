# Backend For Frontend (BFF)

← [API Gateway](./02_api-gateway.md) | [Sidecar →](./04_sidecar.md)

---

## Introduzione e motivazioni

Il **Backend For Frontend (BFF)** è un pattern dove si crea un **backend separato per ogni tipo di client** (mobile, web, TV, third party). Ogni BFF è ottimizzato per le esigenze specifiche del suo client: le app mobile hanno connessioni limitate e schermi piccoli; le web app hanno requisiti diversi; le integrazioni third party hanno ancora altre esigenze. Un API Gateway generico non può ottimizzare per tutti simultaneamente.

Il pattern è stato formalizzato da Sam Newman (2015) partendo dall'esperienza di SoundCloud.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **BFF** | Backend For Frontend — backend dedicato a un tipo di client |
| **Client-specific aggregation** | Ogni BFF aggrega solo i dati necessari per il suo client |
| **Data shaping** | Il BFF trasforma i dati nella forma ottimale per il client |
| **Team ownership** | Il BFF è owned dal team del frontend, non dal team backend |
| **Thin gateway** | L'API Gateway rimane generico; la logica specifica va nel BFF |

---

## Come funziona

```mermaid
flowchart TB
    subgraph Client Layer
        M[📱 Mobile App\niOS / Android]
        W[🖥️ Web SPA\nReact/Angular]
        T[🔧 Third Party\nAPI Partners]
    end

    subgraph BFF Layer
        BFF_M[Mobile BFF\nDati minimali\nOffline sync]
        BFF_W[Web BFF\nDati ricchi\nSSR support]
        BFF_T[Public API\nVersioning stretto\nDocumentazione]
    end

    subgraph Microservizi
        O[Order\nService]
        P[Product\nService]
        U[User\nService]
        I[Inventory\nService]
    end

    M --> BFF_M
    W --> BFF_W
    T --> BFF_T

    BFF_M & BFF_W & BFF_T --> O & P & U & I
```

---

## Esempi di codice

```java
// *** Mobile BFF — dati minimali, ottimizzati per connessioni mobili ***
@RestController
@RequestMapping("/mobile/v1")
public class MobileBffController {

    private final OrderServiceClient   orderClient;
    private final ProductServiceClient productClient;
    private final UserServiceClient    userClient;

    // Mobile: product list con dati minimi (solo id, name, price, thumbnail)
    // La web app ha bisogno di descrizione completa, immagini multiple, reviews
    @GetMapping("/products")
    public Mono<List<MobileProductDto>> getProductsForMobile(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {

        return productClient.findAll(page, size)
            .map(products -> products.stream()
                // Data shaping: solo i campi che la mobile app usa
                .map(p -> new MobileProductDto(
                    p.getId(),
                    p.getName(),
                    p.getPrice(),
                    p.getThumbnailUrl(),  // solo la thumbnail, non le 10 immagini
                    p.isInStock()
                ))
                .toList()
            );
    }

    // Mobile: ordine con dati aggregati in UNA sola chiamata
    // La mobile app non può fare 4-5 chiamate separate per mostrare l'ordine
    @GetMapping("/orders/{orderId}")
    public Mono<MobileOrderDetailDto> getOrderDetail(
            @PathVariable String orderId,
            @RequestHeader("X-User-Id") String userId) {

        // Chiamate parallele ai microservizi
        Mono<OrderDto>   orderMono = orderClient.getOrder(orderId);
        Mono<UserDto>    userMono  = userClient.getUser(userId);

        return orderMono.flatMap(order ->
            Mono.zip(
                userMono,
                // Arricchisce ogni item con il nome del prodotto
                Flux.fromIterable(order.getItems())
                    .flatMap(item -> productClient.getProduct(item.getProductId())
                        .map(product -> new MobileOrderItemDto(
                            item.getQuantity(),
                            product.getName(),
                            item.getUnitPrice()
                        )))
                    .collectList(),
                (user, items) -> MobileOrderDetailDto.builder()
                    .orderId(order.getId())
                    .status(order.getStatus())
                    .items(items)
                    .totalAmount(order.getTotalAmount())
                    .customerName(user.getFullName())
                    .shippingAddress(order.getShippingAddress())
                    .build()
            )
        );
    }
}

// *** Web BFF — dati più ricchi, supporto SSR, personalizzazione ***
@RestController
@RequestMapping("/web/v1")
public class WebBffController {

    // Web: product detail con TUTTI i dati (descrizione, immagini, reviews, inventory)
    @GetMapping("/products/{productId}")
    public Mono<WebProductDetailDto> getProductDetail(
            @PathVariable String productId,
            @RequestHeader(value = "X-User-Id", required = false) String userId) {

        Mono<ProductDto>        productMono    = productClient.getProduct(productId);
        Mono<List<ReviewDto>>   reviewsMono    = reviewClient.getReviews(productId);
        Mono<InventoryDto>      inventoryMono  = inventoryClient.getInventory(productId);

        // Se l'utente è autenticato, aggiungi dati di personalizzazione
        Mono<UserPreferencesDto> prefsMono = userId != null
            ? userClient.getPreferences(userId)
            : Mono.just(UserPreferencesDto.empty());

        return Mono.zip(productMono, reviewsMono, inventoryMono, prefsMono,
            (product, reviews, inventory, prefs) ->
                WebProductDetailDto.builder()
                    .product(product)             // oggetto completo con tutti i campi
                    .images(product.getAllImages()) // tutte le immagini
                    .description(product.getFullDescription())
                    .reviews(reviews)             // reviews complete con paginazione
                    .averageRating(calculateAvgRating(reviews))
                    .stockLevel(inventory.getQuantity())
                    .isWishlisted(prefs.isInWishlist(productId)) // personalizzazione
                    .build()
        );
    }
}
```

---

## Caso d'uso reale

**Contesto:** SoundCloud — l'origine del pattern BFF.  
SoundCloud ha sviluppato il pattern BFF (documentato da Sam Newman) perché il loro team mobile aveva bisogno di API molto diverse da quelle del team web. Il monolite Rails aveva API progettate per la web app; l'app mobile doveva fare 10+ chiamate per ottenere i dati per una sola schermata (un brano + dettagli artista + playlist + likes + commenti). La soluzione fu creare un BFF mobile owned dal team iOS/Android: questo team poteva modificare le API mobile senza coordinamento con il team web, aggregare i dati nel BFF invece che nel client, e ottimizzare per la latenza mobile. Il team web continuò ad avere le proprie API ottimizzate per il browser.

---

## Confronto BFF vs API Gateway generico

| Aspetto | BFF | API Gateway generico |
|---------|-----|---------------------|
| **Ottimizzazione** | Per singolo client | Generica per tutti |
| **Data shaping** | ✅ Specifica per client | ❌ Risposta generica |
| **Team ownership** | Frontend team | Platform/Infra team |
| **Numero di istanze** | Uno per tipo di client | Uno per tutti |
| **Flessibilità** | Alta | Bassa |
| **Complessità** | Alta (più servizi da gestire) | Media |

---

## Best practice

1. **Ownership al team frontend** — il team che possiede il client deve possedere il BFF.
2. **Un BFF per tipo di client, non per team** — un BFF per mobile (iOS + Android condividono), non uno per iOS e uno per Android.
3. **Il BFF non è un microservizio di dominio** — non deve contenere business logic; trasformazione dei dati solo.
4. **Shared libraries per codice comune** — autenticazione, error handling, logging condivisi tra BFF tramite librerie, non duplicati.
5. **Thin API Gateway** — il Gateway fa solo routing e auth; tutta la logica di aggregazione va nei BFF.

---

## Anti-pattern e errori comuni

1. **BFF troppo intelligente:** inserire regole di business nel BFF → diventa un microservizio mascherato che bypassa il dominio.
2. **BFF unico condiviso:** un solo BFF per tutti i client → si perde il vantaggio dell'ottimizzazione per client; si torna al problema originale.
3. **Codice duplicato tra BFF:** ogni BFF re-implementa autenticazione, logging, error handling → usare shared libraries.

---

## Riferimenti

- Sam Newman, "Pattern: Backends For Frontends" — samnewman.io (2015)
- *Building Microservices* — Sam Newman, O'Reilly 2021
- Phil Calçado, "The BFF Pattern" — philcalcado.com

---

## Riepilogo

- BFF: backend dedicato e ottimizzato per ogni tipo di client
- Data shaping: il BFF trasforma i dati nella forma ottimale per il client
- Ownership: il BFF appartiene al team del frontend
- Evitare BFF condivisi — si perde il vantaggio dell'ottimizzazione
- Complementare all'API Gateway: Gateway per cross-cutting concerns, BFF per logica client-specifica

---

## Domande di verifica

1. Perché il BFF è preferibile a un'API generica per i client mobile?
2. Qual è la regola di ownership del BFF secondo il pattern originale di Sam Newman?
3. **(Scelta multipla)** Un'API `GET /products/{id}` che restituisce tutti i campi del prodotto (descrizione, immagini, reviews, inventory, varianti) viene consumata sia dall'app mobile che dalla web app. Applicando il pattern BFF, cosa cambia?
   - a) Si crea un endpoint diverso nel Product Service per mobile e web
   - b) Si crea un BFF mobile che chiama il Product Service e restituisce solo i campi necessari per mobile ✓
   - c) Si aggiunge un query parameter `?client=mobile` al Product Service
   - d) Si usano due API Gateway distinti
4. Il team iOS e il team Android hanno esigenze diverse: iOS usa GraphQL, Android usa REST. Dovrebbero avere BFF separati?

<details>
<summary>Risposte attese</summary>

1. Il BFF è preferibile per i client mobile per questi motivi: (1) **Banda limitata** — i dispositivi mobile hanno connessioni più lente; un BFF riduce il payload eliminando i campi non necessari (data shaping); (2) **Numero di chiamate** — i client mobile non possono fare 5-6 chiamate separate per costruire una schermata (latenza additiva, consumo batteria); il BFF aggrega i dati in una sola risposta; (3) **Offline support** — i BFF mobile possono includere logica per delta sync e gestione dei dati offline che non hanno senso per la web app; (4) **Versioning indipendente** — il team mobile ha cicli di rilascio diversi dal web (App Store review richiede settimane); il BFF può mantenere versioni API vecchie per app vecchie ancora installate; (5) **Evoluzione indipendente** — il team mobile può modificare le API senza dover coordinare con il team web.
2. Secondo Sam Newman, la regola di ownership è: **il team che possiede il client deve possedere il BFF**. Questo significa che il team iOS/Android possiede il Mobile BFF, il team web frontend possiede il Web BFF, e il team dei partner possiede il Public API BFF. Questo ownership garantisce: (1) il team può modificare il BFF in autonomia quando cambiano i requisiti del client; (2) nessun coordination overhead con altri team; (3) il BFF è deployed in modo indipendente; (4) il team ha visibilità completa su come i dati vengono consumati.
3. b)
4. Risposta articolata: **Scelta consigliata: un solo Mobile BFF** — iOS e Android condividono le stesse esigenze di business (stesse schermate, stesse funzionalità, stessa struttura dati logica). La tecnologia del protocollo (GraphQL vs REST) non è una ragione sufficiente per avere BFF separati. Soluzione migliore: (1) il Mobile BFF espone **entrambi** — un endpoint GraphQL (consumato da iOS) e un endpoint REST (consumato da Android) — con la stessa logica di aggregazione e data shaping sottostante; (2) oppure: convincere uno dei team ad allinearsi sull'altro protocollo (preferibilmente REST o GraphQL per entrambi). **Eccezione — BFF separati se:** iOS e Android hanno funzionalità diverse (es. iOS ha feature esclusive non disponibili su Android), il traffico è molto elevato e si vuole scalare indipendentemente, i due team sono completamente autonomi e non si coordinano mai. **Non consigliato:** avere due BFF che contengono la stessa logica duplicata solo per usare protocolli diversi → viola il principio DRY e raddoppia il costo di manutenzione.

</details>
