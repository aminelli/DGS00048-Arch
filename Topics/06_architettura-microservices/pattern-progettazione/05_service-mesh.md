# Service Mesh

← [Sidecar](./04_sidecar.md) | [Database Pattern — Introduzione →](../database-pattern/01_introduzione.md)

---

## Introduzione e motivazioni

Il **Service Mesh** è un layer infrastrutturale dedicato alla gestione della **comunicazione service-to-service** in un'architettura a microservizi. Costruito sul Sidecar Pattern, il service mesh fornisce mTLS, traffic management, observability, e resilienza senza modificare il codice applicativo. È la risposta al problema: "Come gestisco in modo uniforme le comunicazioni tra 200+ microservizi?"

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **mTLS** | Mutual TLS — autenticazione bidirezionale tra servizi |
| **Traffic Management** | Routing, retry, timeout, circuit breaking configurabili |
| **Observability** | Metriche, distributed tracing e log generati automaticamente |
| **Istio** | Service mesh open source (CNCF) — il più diffuso |
| **Linkerd** | Service mesh leggero (CNCF) — alternativa a Istio |
| **xDS API** | API standard per la comunicazione control plane → sidecar |

---

## Come funziona

```mermaid
flowchart TB
    subgraph Control Plane - Istiod
        PILOT[Pilot\nService Discovery\n+ Traffic Rules]
        CITADEL[Citadel\nCertificati mTLS]
        GALLEY[Galley\nConfig Validation]
    end

    subgraph Pod Order Service
        OS[order-service\n:8080]
        OS_E[Envoy Sidecar\n:15001]
    end

    subgraph Pod Product Service
        PS[product-service\n:8080]
        PS_E[Envoy Sidecar\n:15001]
    end

    subgraph Observabilità
        PROM[Prometheus\nMetriche]
        JAEG[Jaeger\nTracing]
        GRAF[Grafana\nDashboard]
    end

    PILOT -.->|xDS config| OS_E & PS_E
    CITADEL -.->|certificati| OS_E & PS_E

    OS --> OS_E
    PS --> PS_E
    OS_E <-->|mTLS| PS_E

    OS_E -->|metrics + traces| PROM & JAEG
    PROM --> GRAF
```

---

## Esempi di codice

```java
// *** Configurazione Istio — Virtual Service con retry e timeout ***

// VIRTUAL SERVICE: definisce il comportamento del traffico verso un servizio
/*
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: product-service
spec:
  hosts:
  - product-service
  http:
  - route:
    - destination:
        host: product-service
    timeout: 3s                    ← timeout totale della richiesta
    retries:
      attempts: 3                  ← massimo 3 tentativi
      perTryTimeout: 1s            ← timeout per ogni tentativo
      retryOn: "5xx,reset,connect-failure"   ← quando fare retry
*/

// DESTINATION RULE: definisce circuit breaking e load balancing
/*
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: product-service
spec:
  host: product-service
  trafficPolicy:
    loadBalancer:
      simple: LEAST_CONN           ← round robin pesato per latenza
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 100
        http2MaxRequests: 1000
    outlierDetection:              ← circuit breaking / outlier detection
      consecutiveGatewayErrors: 5  ← 5 errori gateway consecutivi
      consecutive5xxErrors: 5      ← 5 errori HTTP 5xx consecutivi
      interval: 10s
      baseEjectionTime: 30s        ← 30 secondi fuori dal pool
      maxEjectionPercent: 100      ← può ejectare tutte le istanze
*/

// AUTHORIZATION POLICY: mTLS + autorizzazione service-to-service
/*
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: product-service-policy
  namespace: production
spec:
  selector:
    matchLabels:
      app: product-service
  rules:
  - from:
    - source:
        principals:
          # Solo order-service e bff-mobile possono chiamare product-service
          - "cluster.local/ns/production/sa/order-service"
          - "cluster.local/ns/production/sa/bff-mobile"
    to:
    - operation:
        methods: ["GET"]      ← solo lettura
        paths: ["/products/*"]
*/

// *** PEER AUTHENTICATION: forza mTLS per tutti i servizi nel namespace ***
/*
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT    ← STRICT = solo mTLS; PERMISSIVE = mTLS opzionale
*/

// Il codice applicativo non cambia nulla — tutto è gestito dal mesh
@RestController
public class OrderController {

    @Autowired private ProductServiceClient productClient;

    @GetMapping("/orders/{id}")
    public OrderDto getOrder(@PathVariable String id) {
        // Questa chiamata a productClient usa mTLS automaticamente (sidecar)
        // ha retry automatico (VirtualService)
        // ha circuit breaking automatico (DestinationRule)
        // genera span di tracing automaticamente (sidecar → Jaeger)
        // Il codice è pulito — zero infrastruttura qui
        return buildOrderResponse(id, productClient.getProducts(id));
    }
}
```

---

## Caso d'uso reale

**Contesto:** Lyft — Envoy Service Mesh in produzione.  
Lyft opera il più grande deployment di Envoy service mesh al mondo. Con oltre 200 microservizi che gestiscono milioni di corse al giorno: (1) mTLS abilitato per TUTTE le comunicazioni service-to-service — zero comunicazioni in chiaro all'interno del cluster; (2) traffic management centralizzato — i circuit breaker e i timeout sono configurati una volta nel control plane, applicati automaticamente a tutti i 200 servizi; (3) observability unificata — ogni chiamata genera automaticamente metriche (latenza, error rate, throughput) e trace senza una sola riga di codice di tracing in nessun servizio; (4) authorization policy — ogni servizio dichiara esplicitamente quali altri servizi possono chiamarlo. Prima del service mesh, Lyft aveva 47 implementazioni diverse di retry logic sparse nei vari servizi.

---

## Confronto Istio vs Linkerd

| Aspetto | Istio | Linkerd |
|---------|-------|---------|
| **Complessità** | Alta | Bassa |
| **Performance overhead** | ~5-10ms | ~1-2ms |
| **Feature set** | Completo | Essenziale |
| **Proxy** | Envoy (C++) | Linkerd2-proxy (Rust) |
| **Curva di apprendimento** | Ripida | Moderata |
| **Ideal for** | Large scale, feature-rich | Small-medium, low latency |

---

## Best practice

1. **Modalità PERMISSIVE prima di STRICT** — abilitare mTLS in modo permissivo prima di forzarlo; verificare che tutti i servizi supportino mTLS prima di passare a STRICT.
2. **Namespace isolation** — applicare le policy per namespace, non globalmente; ambienti diversi (dev, staging, prod) in namespace separati.
3. **Kiali per la visualizzazione** — usare Kiali (dashboard per Istio) per visualizzare la topology del service mesh e le metriche.
4. **Non duplicare la logica** — se il service mesh gestisce retry e circuit breaking, rimuoverli dal codice applicativo.
5. **Aggiornare il control plane in modo rolling** — gli aggiornamenti di Istiod devono essere backward-compatible con i sidecar esistenti.

---

## Anti-pattern e errori comuni

1. **Service mesh su un monolite:** installare Istio su un sistema con 5 servizi → overhead di complessità non giustificato; il service mesh è utile da 15+ servizi in poi.
2. **Permissive mTLS indefinitamente:** non migrare da PERMISSIVE a STRICT → le comunicazioni non-mTLS continuano ad essere consentite, annullando il beneficio di sicurezza.
3. **Trascurare l'overhead di CPU/Memoria:** ogni sidecar Envoy usa ~50-100MB di RAM; 200 Pod × 100MB = 20GB → pianificare il capacity del cluster.

---

## Riferimenti

- Istio documentation — istio.io/docs
- Linkerd documentation — linkerd.io/docs
- William Morgan, "What's a service mesh? And why do I need one?" — buoyant.io
- *The Service Mesh* — William Morgan, O'Reilly 2020

---

## Riepilogo

- Service Mesh: layer infrastrutturale per la comunicazione service-to-service
- mTLS automatico: tutte le comunicazioni interne sono cifrate e autenticate
- Traffic management: retry, timeout, circuit breaking configurati centralmente
- Observability automatica: metriche e trace senza modificare il codice
- Istio (feature-rich) e Linkerd (leggero) sono le due opzioni principali

---

## Domande di verifica

1. Qual è la differenza tra mTLS e TLS standard nel contesto del service mesh?
2. Perché un service mesh è consigliato solo da un certo numero di microservizi in poi?
3. **(Scelta multipla)** Quale componente di Istio è responsabile della distribuzione dei certificati mTLS ai sidecar?
   - a) Pilot
   - b) Galley
   - c) Citadel ✓
   - d) Envoy
4. Il tuo sistema ha 8 microservizi in Java con Resilience4j per circuit breaking e Sleuth/Zipkin per tracing. Il team propone di adottare Istio. Quali vantaggi porta Istio che non avete già, e quali svantaggi bisogna considerare?

<details>
<summary>Risposte attese</summary>

1. **TLS standard (one-way TLS):** solo il server si autentica al client tramite certificato; il client verifica che il server sia chi dice di essere (es. quando il browser visita https://bank.com, verifica il certificato del server); il client non si autentica al server tramite certificato (al massimo si autentica con username/password a livello applicativo). **mTLS (Mutual TLS):** ENTRAMBI i partecipanti si autenticano tramite certificato; il server verifica il certificato del client e il client verifica il certificato del server; nel service mesh, ogni microservizio ha un certificato rilasciato dal control plane (Citadel); quando `order-service` chiama `product-service`, entrambi verificano l'identità dell'altro tramite certificato prima di comunicare; questo garantisce che solo servizi autorizzati con certificato valido possano comunicare — un attaccante che riesce ad entrare nel cluster non può impersonare un servizio senza il certificato.
2. Un service mesh introduce overhead significativo: (1) **Infrastruttura** — Istiod, Prometheus, Jaeger, Kiali richiedono risorse di cluster; (2) **Ogni Pod** ottiene un sidecar (50-100MB RAM extra); (3) **Complessità operativa** — Istio ha centinaia di custom resource definitions; la curva di apprendimento è ripida; il debugging si complica; (4) **Latenza aggiuntiva** — ogni chiamata passa attraverso due sidecar (+2-5ms). Con 5-8 microservizi, questi overhead raramente sono giustificati; ci sono pochi servizi da gestire e la complessità si gestisce con convention e library. Da 15-20+ servizi, i cross-cutting concerns iniziano a diventare un problema: 15 implementazioni diverse di retry, 15 team che configurano i circuit breaker diversamente, nessuna visibilità centralizzata — il service mesh diventa conveniente.
3. c)
4. **Vantaggi che Istio porterebbe (non già coperti):** (1) **mTLS automatico** — Resilience4j non offre sicurezza TLS; con Istio, tutte le comunicazioni interne sono automaticamente cifrate e autenticate a livello di servizio, senza cambiare una riga di codice; (2) **Observability per tutti i linguaggi** — Sleuth/Zipkin funziona solo su JVM; se in futuro si introduce un servizio Python o Go, con Istio il tracing è automatico anche per quelli; (3) **Traffic management centralizzato** — routing canary, A/B testing, fault injection per test di resilienza, tutto senza modificare il codice; (4) **Authorization policy** — controllo fine-grained di quale servizio può chiamare quale, con policy dichiarative. **Svantaggi da considerare:** (1) **Doppia logica** — Resilience4j già fa circuit breaking; con Istio si crea ridondanza; pianificare la rimozione di Resilience4j dopo la migrazione; (2) **Complessità operativa** — 8 servizi Java ben conosciuti vs Istio con CRD, sidecar, control plane; il team deve imparare Istio; (3) **Overhead risorse** — 8 Pod × 100MB = ~800MB extra per i sidecar; (4) **Debugging più complesso** — quando qualcosa non funziona, capire se il problema è nell'applicazione o nel sidecar richiede competenze specifiche.

</details>
