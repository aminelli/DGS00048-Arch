# API Gateway

← [Introduzione Progettazione](./01_introduzione.md) | [Backend For Frontend →](./03_bff.md)

---

## Introduzione e motivazioni

L'**API Gateway** è il pattern che introduce un **punto di ingresso unico** per tutti i client esterni verso i microservizi interni. Senza un API Gateway, ogni client dovrebbe conoscere l'indirizzo di ogni microservizio, gestire l'autenticazione separatamente per ognuno, e implementare logiche come rate limiting e retry in ogni applicazione client. L'API Gateway centralizza questi cross-cutting concerns.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Edge Service** | L'API Gateway è un edge service — il confine tra esterno e interno |
| **Routing** | Instrada le richieste verso il microservizio corretto |
| **Authentication/Authorization** | Verifica token (JWT, OAuth2) prima di inviare al backend |
| **Rate Limiting** | Limita il numero di richieste per client/IP/API key |
| **Request Aggregation** | Raggruppa più chiamate backend in una risposta unica |
| **Circuit Breaker** | Blocca le richieste verso un servizio non disponibile |

---

## Come funziona

```mermaid
sequenceDiagram
    participant C as Client (Mobile)
    participant GW as API Gateway
    participant Auth as Auth Service
    participant O as Order Service
    participant P as Product Service

    C->>GW: GET /api/orders/123 + JWT token

    Note over GW: Cross-cutting concerns
    GW->>Auth: Valida JWT token
    Auth-->>GW: ✅ userId=789, roles=[customer]

    GW->>GW: Rate limit check (100 req/min)
    GW->>GW: Routing: /api/orders → order-service

    GW->>O: GET /orders/123 (internal)
    O-->>GW: OrderDto {id, items, status}

    Note over GW: Request Aggregation (opzionale)
    GW->>P: GET /products/456,789 (enrichment)
    P-->>GW: [ProductDto, ProductDto]

    GW-->>C: OrderDto + ProductDetails (aggregated)
```

---

## Esempi di codice

```java
// *** API Gateway con Spring Cloud Gateway ***

// CONFIGURAZIONE YAML — routing, auth, rate limit
/*
spring:
  cloud:
    gateway:
      routes:
        # Order Service — richiede autenticazione
        - id: order-service
          uri: lb://order-service         ← load balancing Kubernetes
          predicates:
            - Path=/api/orders/**
          filters:
            - name: JwtAuthFilter         ← filtro autenticazione
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 100   ← 100 req/sec
                redis-rate-limiter.burstCapacity:  200
            - StripPrefix=1               ← rimuove /api dal path interno

        # Product Catalog — pubblico (no auth)
        - id: product-catalog
          uri: lb://product-catalog-service
          predicates:
            - Path=/api/products/**
          filters:
            - StripPrefix=1

        # Admin API — richiede ruolo ADMIN
        - id: admin-api
          uri: lb://admin-service
          predicates:
            - Path=/api/admin/**
            - Header=X-Admin-Token, .+   ← richiede header specifico
          filters:
            - name: RoleAuthFilter
              args:
                requiredRole: ADMIN
*/

// FILTRO JWT — valida il token e arricchisce la richiesta
@Component
public class JwtAuthFilter implements GatewayFilter {

    private final JwtTokenValidator jwtValidator;

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String authHeader = exchange.getRequest().getHeaders()
            .getFirst(HttpHeaders.AUTHORIZATION);

        // Verifica presenza del token
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }

        String token = authHeader.substring(7);  // rimuove "Bearer "

        return jwtValidator.validateToken(token)
            .flatMap(claims -> {
                // Aggiunge userId e ruoli come header interni verso i backend
                ServerHttpRequest enrichedRequest = exchange.getRequest().mutate()
                    .header("X-User-Id",    claims.getSubject())
                    .header("X-User-Roles", String.join(",", claims.getRoles()))
                    .build();
                return chain.filter(exchange.mutate().request(enrichedRequest).build());
            })
            .onErrorResume(e -> {
                exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
                return exchange.getResponse().setComplete();
            });
    }
}

// *** REQUEST AGGREGATION nel Gateway ***
// L'API Gateway aggrega più chiamate backend in una singola risposta al client
@Component
public class OrderDetailAggregator {

    private final OrderServiceClient    orderClient;
    private final ProductServiceClient  productClient;
    private final UserServiceClient     userClient;

    // Una singola chiamata GET /api/orders/{id}/detail
    // aggrega dati da Order + Product + User in parallelo
    public Mono<OrderDetailResponse> getOrderDetail(String orderId, String userId) {
        Mono<OrderDto>       orderMono   = orderClient.getOrder(orderId);
        Mono<UserDto>        userMono    = userClient.getUser(userId);

        return orderMono.flatMap(order -> {
            // Carica i dettagli di tutti i prodotti nell'ordine in parallelo
            List<Mono<ProductDto>> productMonos = order.getItemIds().stream()
                .map(productClient::getProduct)
                .toList();

            return Mono.zip(
                userMono,
                Mono.zip(productMonos, products ->
                    Arrays.stream(products).map(p -> (ProductDto) p).toList()
                ),
                (user, products) -> OrderDetailResponse.builder()
                    .order(order)
                    .customer(user)
                    .products(products)
                    .build()
            );
        });
    }
}
```

---

## Caso d'uso reale

**Contesto:** Netflix — Zuul e successivamente Zuul2.  
Netflix fu uno dei pionieri del pattern API Gateway con **Zuul** (poi Zuul2 con I/O asincrono). Il loro gateway gestisce: (1) autenticazione e autorizzazione di miliardi di richieste al giorno; (2) routing verso 700+ microservizi interni; (3) A/B testing tramite header injection; (4) resilienza con circuit breaker verso i microservizi; (5) rate limiting per proteggere i servizi di backend; (6) canary routing — una percentuale delle richieste è mandata a versioni sperimentali dei servizi. Zuul è poi stato reso open source e divenne la base di Spring Cloud Gateway.

---

## Confronto API Gateway vs Service Mesh

| Aspetto | API Gateway | Service Mesh |
|---------|------------|--------------|
| **Perimetro** | North-South (client → servizi) | East-West (servizio → servizio) |
| **Auth** | OAuth2, JWT, API Key | mTLS service-to-service |
| **Rate Limiting** | Per client/API key | Non tipicamente |
| **Posizione** | Edge del cluster | Sidecar di ogni pod |
| **Esempi** | Kong, AWS API Gateway, Zuul | Istio, Linkerd, Consul Connect |

---

## Best practice

1. **Non mettere business logic nel Gateway** — il Gateway è un proxy intelligente, non un microservizio.
2. **Timeout aggressivi** — configurare timeout brevi verso i servizi di backend; un backend lento non deve bloccare il Gateway.
3. **Circuit Breaker nel Gateway** — se un servizio backend è giù, restituire risposte cached o errori gestiti.
4. **Versioning delle API** — gestire `/api/v1/` e `/api/v2/` nel Gateway, non in ogni servizio.
5. **Logging e tracing nel Gateway** — ogni richiesta deve generare un correlation ID propagato verso i backend.

---

## Anti-pattern e errori comuni

1. **God Gateway:** inserire business logic nel gateway (trasformazioni dati complesse, orchestrazioni) → il gateway diventa un monolite.
2. **Single point of failure:** un API Gateway senza alta disponibilità è un SPOF per l'intero sistema — necessario deploy multi-istanza con load balancer.
3. **Chatty client tramite aggregation:** fare 20 chiamate backend per servire una singola richiesta client → latenza elevata; preferire BFF per ottimizzazioni specifiche.

---

## Riferimenti

- *Building Microservices* — Sam Newman, O'Reilly 2021, cap. "API Gateways"
- Kong Gateway documentation — docs.konghq.com
- AWS API Gateway — docs.aws.amazon.com/apigateway
- Spring Cloud Gateway — spring.io/projects/spring-cloud-gateway

---

## Riepilogo

- API Gateway: punto di ingresso unico per i client verso i microservizi
- Centralizza: autenticazione, rate limiting, routing, SSL termination
- Non deve contenere business logic (God Gateway anti-pattern)
- Complementare al Service Mesh: API Gateway per North-South, Service Mesh per East-West
- Netflix Zuul è l'esempio di riferimento dell'industria

---

## Domande di verifica

1. Qual è la differenza tra API Gateway e Service Mesh in termini di perimetro di applicazione?
2. Perché inserire business logic nell'API Gateway è considerato un anti-pattern?
3. **(Scelta multipla)** La feature che permette all'API Gateway di combinare le risposte di più microservizi in una singola risposta al client si chiama:
   - a) Request routing
   - b) Request aggregation ✓
   - c) Rate limiting
   - d) Circuit breaking
4. Progetta la configurazione di un API Gateway per un sistema e-commerce con: (a) endpoint pubblici per il catalogo prodotti; (b) endpoint autenticati per ordini e profilo utente; (c) endpoint admin per la gestione del backoffice. Definisci routing, autenticazione, e rate limits per ogni gruppo.

<details>
<summary>Risposte attese</summary>

1. **API Gateway (North-South):** si posiziona al perimetro del sistema, gestisce il traffico in ingresso dai client esterni (browser, mobile app, API partner). Si occupa di: autenticazione del client esterno (JWT, OAuth2, API key), rate limiting per proteggere i backend, routing verso il microservizio corretto, SSL termination, aggregazione delle risposte. **Service Mesh (East-West):** si posiziona all'interno del cluster, gestisce la comunicazione da servizio a servizio. Si occupa di: mTLS per autenticare e cifrare le comunicazioni interne, load balancing tra istanze del servizio, circuit breaking, distributed tracing delle chiamate interne, traffic management (canary, retry, timeout). I due pattern sono complementari: spesso si usano entrambi nella stessa architettura.
2. Inserire business logic nell'API Gateway è un anti-pattern per questi motivi: (1) **Violazione della separazione delle responsabilità** — il Gateway è un componente infrastrutturale, non di dominio; (2) **God Gateway** — esattamente come il monolite che si sta cercando di evitare, il Gateway diventa un collo di bottiglia; (3) **Scalabilità** — il Gateway deve scalare indipendentemente dai servizi; se contiene business logic deve essere scalato per ragioni di business, non solo di traffico; (4) **Testing** — la business logic nel Gateway è difficile da testare isolatamente; (5) **Deployment** — ogni modifica alla business logic richiede il deploy del Gateway, un componente critico; (6) **Ownership** — la business logic dovrebbe essere owned dal team del microservizio, non dal team che gestisce l'infrastruttura del Gateway.
3. b)
4. Configurazione API Gateway e-commerce: **Gruppo A — Catalogo prodotti (pubblico):** Path: `/api/products/**`, `/api/categories/**`; Auth: nessuna (pubblico); Rate limit: 1000 req/min per IP (protezione DDoS); Cache: HTTP cache headers 5 min; Backend: `product-catalog-service`. **Gruppo B — Ordini e profilo (autenticato):** Path: `/api/orders/**`, `/api/users/**`, `/api/cart/**`; Auth: JWT Bearer token obbligatorio (validazione con Auth Service); Rate limit: 100 req/min per userId autenticato; Header enrichment: aggiungere `X-User-Id` e `X-User-Roles` estratti dal JWT; Backend: routing verso `order-service` e `user-service` in base al path. **Gruppo C — Admin (admin-only):** Path: `/api/admin/**`; Auth: JWT + verifica ruolo ADMIN; Network policy: allowlist degli IP dell'ufficio (es. `X-Forwarded-For` check); Rate limit: 500 req/min per admin user; Audit log: ogni richiesta loggata con userId e body; Backend: `admin-service`. **Trasversali per tutti i gruppi:** Correlation ID (`X-Request-Id`) generato se mancante; Distributed tracing header propagation; Circuit breaker verso tutti i backend (500ms timeout, 50% error threshold); HTTPS-only, redirect HTTP→HTTPS; CORS policy configurata per le origini consentite.

</details>
