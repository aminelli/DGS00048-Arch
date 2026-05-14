# SOA vs Microservizi — Confronto e Criteri di Scelta

← [SOA Design Pattern](../design-pattern/01_soa-design-pattern.md) | [Microservizi — Indice →](../../06_architettura-microservices/00_indice.md)

---

## Introduzione e motivazioni

SOA e Microservizi condividono l'idea di decomporre il sistema in unità di servizio, ma differiscono profondamente nel **grado di accoppiamento**, nella **granularità**, nella **governance** e nella **tecnologia**. Comprendere quando usare SOA e quando usare i Microservizi è fondamentale per le scelte architetturali enterprise.

---

## Concetti chiave

| Dimensione | SOA | Microservizi |
|------------|-----|-------------|
| **Granularità** | Coarse-grained (domini ampi) | Fine-grained (capacità singole) |
| **Comunicazione** | SOAP/ESB | REST, gRPC, eventi async |
| **Contratto** | WSDL formale | OpenAPI + AsyncAPI |
| **DB** | Spesso condiviso (schema per servizio) | Database per servizio |
| **Deploy** | Coordinato (spesso monolitico) | Indipendente (CI/CD per servizio) |
| **Team** | Team centralizzato + team di dominio | Team prodotto autonomo (Conway's Law) |
| **Standard** | Centralizzati (ESB, WSDL) | Decentralizzati (best-of-breed) |
| **Principale beneficio** | Interoperabilità enterprise | Agilità e scalabilità indipendente |

---

## Come funziona

```mermaid
flowchart TB
    subgraph SOA
        direction TB
        ESB1[ESB centralizzato]
        S1[CustomerService\ncoarse-grained]
        S2[OrderService\ncoarse-grained]
        S3[PaymentService\ncoarse-grained]
        DB1[(Database\ncondiviso)]

        ESB1 --> S1 & S2 & S3
        S1 & S2 & S3 --> DB1
    end

    subgraph Microservizi
        direction TB
        GW[API Gateway]
        M1[customer-service\nfine-grained]
        M2[order-service\nfine-grained]
        M3[payment-service\nfine-grained]
        M4[notification-service]
        DB2[(DB clienti)]
        DB3[(DB ordini)]
        DB4[(DB pagamenti)]

        GW --> M1 & M2 & M3 & M4
        M1 --> DB2
        M2 --> DB3
        M3 --> DB4
    end

    style SOA fill:#fff3cd
    style Microservizi fill:#d4edda
```

---

## Esempi di codice

```java
// *** CONFRONTO: stesso dominio "Order" in SOA e Microservizi ***

// =====================================================
// SOA: OrderService coarse-grained
// Gestisce: creazione, modifica, cancellazione, ricerca, storico, spedizione
// Un solo WSDL, molte operazioni, DB condiviso
// =====================================================
@WebService(targetNamespace = "http://services.example.com/order/v1")
public interface OrderServiceContract {

    // Molte operazioni in un solo servizio
    @WebMethod OrderResponse    createOrder(OrderRequest request);
    @WebMethod OrderResponse    getOrder(String orderId);
    @WebMethod List<OrderResponse> searchOrders(OrderSearchCriteria criteria);
    @WebMethod void             updateOrderStatus(String orderId, OrderStatus status);
    @WebMethod void             cancelOrder(String orderId, String reason);
    @WebMethod ShipmentInfo     getShipmentInfo(String orderId);
    @WebMethod List<OrderResponse> getOrderHistory(String customerId, DateRange range);
    @WebMethod InvoiceResponse  generateInvoice(String orderId);

    // Tutto in un servizio — alto riuso, bassa coesione
}

// =====================================================
// MICROSERVIZI: decomposizione per singola capacità
// Ogni servizio ha UNO scopo, il proprio DB, il proprio team
// =====================================================

// order-service: solo lifecycle dell'ordine
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {
    @PostMapping   public ResponseEntity<OrderDto> createOrder(@RequestBody CreateOrderCommand cmd) { ... }
    @GetMapping("/{id}") public OrderDto getOrder(@PathVariable String id) { ... }
    @PatchMapping("/{id}/status") public void updateStatus(@PathVariable String id, @RequestBody StatusUpdate upd) { ... }
    @DeleteMapping("/{id}") public void cancelOrder(@PathVariable String id) { ... }
    // Nessuna logica di spedizione, fatturazione, storico ricerche
}

// shipment-service: solo gestione spedizioni (team separato, DB separato, CI/CD separato)
@RestController
@RequestMapping("/api/v1/shipments")
public class ShipmentController {
    @PostMapping public ShipmentDto createShipment(@RequestBody CreateShipmentCommand cmd) { ... }
    @GetMapping("/{orderId}/tracking") public TrackingInfo getTracking(@PathVariable String orderId) { ... }
}

// invoice-service: solo fatturazione
@RestController
@RequestMapping("/api/v1/invoices")
public class InvoiceController {
    @PostMapping("/generate/{orderId}") public InvoiceDto generateInvoice(@PathVariable String orderId) { ... }
}

// =====================================================
// MIGRAZIONE: da SOA a Microservizi (Strangler Fig Pattern)
// Si decompone progressivamente il servizio monolitico
// =====================================================
public class MigrationStrategy {

    // FASE 1: mettere un proxy davanti all'ESB
    // → Nuove richieste vanno al microservizio; legacy → ESB
    @RestController
    public class OrderProxyController {
        private final OrderMicroservice  newService;  // microservizio nuovo
        private final OrderServiceProxy  legacySoap;  // proxy SOAP verso ESB

        @GetMapping("/api/orders/{id}")
        public OrderDto getOrder(@PathVariable String id) {
            if (featureFlags.isNewOrderServiceEnabled()) {
                return newService.getOrder(id);              // nuovo microservizio
            }
            return OrderMapper.from(legacySoap.getOrder(id)); // legacy SOA via SOAP
        }
    }

    // FASE 2: migrare un'operazione alla volta dal servizio SOAP al microservizio REST
    // FASE 3: quando tutte le operazioni sono migrate, dismettere il SOAP service
    // FASE 4: estrarre il DB dal database condiviso → DB dedicato al microservizio
}
```

---

## Caso d'uso reale

**Contesto:** Amazon — da SOA a Microservizi.  
Nei primi anni 2000, Amazon aveva un'architettura SOA con servizi SOAP e un database condiviso Oracle. Con la crescita esponenziale del traffico, i servizi coarse-grained e il DB condiviso diventarono bottleneck. Jeff Bezos emise il famoso "API Mandate" (~2002): ogni team deve esporre i propri dati e funzionalità tramite interfacce di servizio; nessun accesso diretto ai database altrui; tecnologia scelta dal team. Questo impose la migrazione da SOA a Microservizi: ogni servizio aveva il proprio DB, il proprio team, il proprio deploy. Risultato: Amazon AWS nacque come astrazione pubblica di questa infrastruttura a microservizi interna.

---

## Confronto: quando scegliere cosa

| Scenario | SOA | Microservizi |
|----------|-----|-------------|
| Integrazione sistemi legacy eterogenei | ✅ | ❌ |
| Team piccolo (< 10 sviluppatori) | ✅ | ❌ |
| Contratti B2B con partner esterni | ✅ | ❌ |
| Scalabilità indipendente per funzionalità | ❌ | ✅ |
| Release frequenti (CD per servizio) | ❌ | ✅ |
| Autonomia di team prodotto | ❌ | ✅ |
| Budget IT limitato | ✅ (ESB richiede licenza) | ❌ (infrastruttura k8s) |
| Startup in crescita rapida | ❌ | ✅ |

---

## Best practice

1. **SOA per integrazione legacy** — quando si devono integrare sistemi ERP, mainframe, CRM esistenti senza riscriverli.
2. **Microservizi per nuovi prodotti** — un nuovo prodotto digitale beneficia della scalabilità e autonomia dei microservizi.
3. **Strangler Fig per la migrazione** — non riscrivere tutto da zero; decomporre progressivamente il servizio SOA in microservizi.
4. **Non usare ESB tra microservizi** — l'ESB è per integrazione legacy; tra microservizi usare API Gateway o event broker.
5. **Applicare Conway's Law** — la struttura dell'architettura deve rispecchiare la struttura del team (o viceversa).

---

## Anti-pattern e errori comuni

1. **SOA con DB totalmente condiviso:** tutti i servizi leggono e scrivono le stesse tabelle → accoppiamento nascosto, impossibile evolvere indipendentemente.
2. **Microservizi distribuiti-monolitici:** microservizi che si chiamano sincronamente in catena (A→B→C→D) → si comportano come un monolite distribuito; la latenza è cumulativa e un singolo failure abbatte il flusso.
3. **ESB in un sistema a microservizi:** aggiungere un ESB in un'architettura a microservizi introduce un collo di bottiglia centralizzato che vanifica l'obiettivo di autonomia.

---

## Riferimenti

- *Building Microservices* — Sam Newman, O'Reilly 2021 (cap. 1 "What Are Microservices?")
- *SOA vs. Microservices* — Martin Fowler, martinfowler.com
- Werner Vogels, "SOA at Amazon" — allthingsdistributed.com
- *Microservices Patterns* — Chris Richardson, Manning 2018

---

## Riepilogo

- SOA: coarse-grained, SOAP/ESB, contratti formali WSDL, integrazione legacy enterprise
- Microservizi: fine-grained, REST/eventi, DB per servizio, autonomia di team, CI/CD
- Il confine non è netto — molti sistemi combinano entrambi
- Strangler Fig Pattern per migrare progressivamente da SOA a Microservizi
- SOA e Microservizi condividono l'obiettivo di separazione dei concern a scale diverse

---

## Domande di verifica

1. Qual è la differenza principale tra un "servizio SOA" e un "microservizio"?
2. Perché avere un database condiviso tra servizi SOA rende difficile la migrazione a microservizi?
3. **(Scelta multipla)** Il pattern più adatto per migrare progressivamente da un monolite SOA a microservizi è:
   - a) Big Bang Rewrite
   - b) Strangler Fig ✓
   - c) Blue-Green Deployment
   - d) Feature Toggle
4. Un'azienda retail ha un `ProductService` SOAP con 12 operazioni (catalogo, prezzi, stock, promozioni, recensioni, raccomandazioni, ricerca, categorie). Come decomporresti questo servizio in microservizi applicando i criteri corretti?

<details>
<summary>Risposte attese</summary>

1. Differenze principali: (1) **Granularità:** un servizio SOA è coarse-grained (es. `CustomerService` gestisce tutto ciò che riguarda il cliente); un microservizio è fine-grained (es. `customer-profile-service` gestisce solo il profilo anagrafico). (2) **Database:** SOA spesso ha un DB condiviso tra servizi (o schema condiviso); i microservizi hanno ciascuno il proprio DB isolato. (3) **Deploy:** SOA ha deploy coordinati (spesso con il monolite o il bundle ESB); i microservizi hanno CI/CD indipendente per servizio. (4) **Comunicazione:** SOA usa SOAP su ESB; microservizi usano REST, gRPC o eventi asincroni. (5) **Team:** SOA ha team centralizzati (team ESB, team database); microservizi hanno team prodotto autonomi che possiedono l'intero stack (Conway's Law).
2. Un database condiviso crea **accoppiamento strutturale** tra i servizi: le tabelle sono usate da più servizi → cambiarle richiede coordinazione tra tutti i team che le usano. Per migrare a microservizi occorre: (1) identificare quali tabelle appartengono a quale servizio; (2) eliminare le join cross-service (spesso usate in SOA per aggregare dati); (3) duplicare i dati necessari in ogni microservizio (data consistency eventual invece di immediate); (4) riscrivere le query che accedono a dati di altri servizi in chiamate API. Questo processo è lungo e rischioso — il DB condiviso è il principale ostacolo tecnico alla migrazione da SOA a microservizi.
3. b)
4. Decomposizione per singola capacità di business (Decompose by Business Capability): `product-catalog-service` (nome, descrizione, immagini, categorie) → `pricing-service` (prezzi base, sconti, currency) → `inventory-service` (stock, warehouse, disponibilità) → `promotions-service` (promozioni attive, coupon, flash sales) → `review-service` (recensioni, rating, moderazione) → `recommendation-service` (ML-based, "altri hanno acquistato") → `search-service` (ElasticSearch, full-text, filtri) → `category-service` (albero categorie, navigazione). Criteri applicati: (1) ogni servizio ha una singola responsabilità; (2) ogni servizio ha il proprio DB ottimizzato per il suo caso d'uso (`pricing-service` → Redis per cache prezzi; `search-service` → ElasticSearch; `catalog-service` → PostgreSQL); (3) team prodotto autonomi: team Pricing gestisce `pricing-service`, team Discovery gestisce `search-service` + `recommendation-service`; (4) deploy indipendenti: il team Promotions può fare 10 deploy al giorno durante Black Friday senza toccare il catalogo.

</details>
