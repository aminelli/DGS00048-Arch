# Sidecar Pattern

← [Backend For Frontend](./03_bff.md) | [Service Mesh →](./05_service-mesh.md)

---

## Introduzione e motivazioni

Il **Sidecar Pattern** è un pattern di deployment dove le funzionalità di **cross-cutting concern** (logging, tracing, sicurezza, service discovery) vengono estratte dal microservizio e delegate a un processo separato che esegue **nella stessa unità di deployment** (lo stesso Pod Kubernetes). Il sidecar è invisibile al codice applicativo ma arricchisce ogni comunicazione.

Il nome deriva dai sidecar delle motociclette — un contenitore laterale agganciato alla moto principale.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Sidecar** | Processo secondario nel Pod che gestisce cross-cutting concerns |
| **Proxy sidecar** | Il sidecar intercetta il traffico di rete in/out del microservizio |
| **Envoy** | Il proxy sidecar più usato (usato da Istio, AWS App Mesh) |
| **Control Plane** | Componente centrale che configura tutti i sidecar (es. Istio Pilot) |
| **Data Plane** | L'insieme di tutti i sidecar che gestiscono il traffico reale |
| **Pod** | Unità di deployment Kubernetes che contiene app + sidecar |

---

## Come funziona

```mermaid
flowchart LR
    subgraph Pod A - order-service
        A_APP[order-service\n:8080]
        A_SC[Envoy Sidecar\n:15001]
    end

    subgraph Pod B - product-service
        B_APP[product-service\n:8080]
        B_SC[Envoy Sidecar\n:15001]
    end

    subgraph Control Plane - Istio
        CP[Istiod\nPilot + Citadel\n+ Galley]
    end

    subgraph Osservabilità
        PR[Prometheus]
        JG[Jaeger]
    end

    A_SC <-->|mTLS| B_SC
    CP -.->|xDS config| A_SC & B_SC

    A_SC -->|metrics| PR
    A_SC -->|traces| JG

    A_APP -->|localhost:8080| A_SC
    note1[Il traffico passa sempre\nattraverso il sidecar]

    style A_SC fill:#fff3cd
    style B_SC fill:#fff3cd
```

---

## Esempi di codice

```java
// *** Configurazione Sidecar Envoy in Kubernetes ***

// DEPLOYMENT Kubernetes con sidecar iniettato da Istio
// (Istio inietta il sidecar automaticamente se il namespace è labellato)
/*
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: production
spec:
  template:
    metadata:
      annotations:
        # Istio inietta automaticamente il sidecar Envoy
        sidecar.istio.io/inject: "true"
        # Override della configurazione del sidecar
        sidecar.istio.io/proxyCPU: "100m"
        sidecar.istio.io/proxyMemory: "128Mi"
    spec:
      containers:
      - name: order-service          ← applicazione principale
        image: order-service:1.5.0
        ports:
        - containerPort: 8080
        env:
        - name: SPRING_PROFILES_ACTIVE
          value: kubernetes
      # Istio aggiunge automaticamente questo container:
      # - name: istio-proxy          ← sidecar Envoy
      #   image: docker.io/istio/proxyv2:1.17.0
*/

// CONFIGURAZIONE EnvoyFilter — personalizza il comportamento del sidecar
/*
apiVersion: networking.istio.io/v1alpha3
kind: EnvoyFilter
metadata:
  name: order-service-ratelimit
  namespace: production
spec:
  workloadSelector:
    labels:
      app: order-service
  configPatches:
  - applyTo: HTTP_FILTER
    match:
      context: SIDECAR_INBOUND    ← applica al traffico in ingresso
    patch:
      operation: INSERT_BEFORE
      value:
        name: envoy.filters.http.local_ratelimit
        typed_config:
          "@type": type.googleapis.com/udpa.type.v1.TypedStruct
          token_bucket:
            max_tokens: 1000           ← max 1000 richieste
            tokens_per_fill: 1000
            fill_interval: 1s          ← reset ogni secondo
*/

// *** Esempio di codice applicativo: il servizio NON sa del sidecar ***
// Il sidecar è completamente trasparente al codice applicativo
@RestController
@RequestMapping("/orders")
public class OrderController {

    // Questo codice non contiene nessuna logica di:
    // - retry automatico (gestito dal sidecar Envoy)
    // - mTLS (gestito dal sidecar)
    // - distributed tracing (sidecar propaga automaticamente gli header)
    // - circuit breaking (configurabile nel sidecar via DestinationRule)
    // - rate limiting (configurabile nell'EnvoyFilter)

    @Autowired private OrderService orderService;

    @GetMapping("/{orderId}")
    public ResponseEntity<OrderDto> getOrder(@PathVariable String orderId) {
        // Codice pulito — solo logica di business
        return orderService.findById(orderId)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }
}

// *** DESTINATION RULE — configura circuit breaking nel sidecar ***
/*
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: order-service
spec:
  host: order-service
  trafficPolicy:
    connectionPool:
      http:
        http1MaxPendingRequests: 100   ← max richieste pending
        http2MaxRequests: 1000         ← max connessioni HTTP/2
    outlierDetection:                  ← circuit breaking
      consecutiveGatewayErrors: 5      ← 5 errori consecutivi → eject
      interval: 10s                    ← finestra di analisi
      baseEjectionTime: 30s            ← tempo fuori dal pool
      maxEjectionPercent: 50           ← max 50% delle istanze ejettate
*/
```

---

## Caso d'uso reale

**Contesto:** Lyft — pioniere di Envoy.  
Lyft ha **creato Envoy** (poi donato alla CNCF) proprio per risolvere il problema dei cross-cutting concerns nei loro 200+ microservizi. Prima di Envoy, ogni team re-implementava retry logic, circuit breaking, service discovery in ogni linguaggio (Python, Go, Java, Node.js) e ogni volta in modo diverso. Envoy come sidecar ha standardizzato questi comportamenti: tutti i servizi ottengono automaticamente retry, circuit breaking, rate limiting e tracing configurati centralmente, indipendentemente dal linguaggio di implementazione. Lyft ha così eliminato migliaia di righe di codice di infrastruttura dai propri microservizi.

---

## Confronto Sidecar vs Library

| Aspetto | Sidecar (Envoy) | Library (Resilience4j) |
|---------|----------------|----------------------|
| **Linguaggio-agnostico** | ✅ Sì | ❌ Solo JVM |
| **Overhead** | Basso (network hop locale) | Minimo (in-process) |
| **Aggiornamento** | Indipendente dall'app | Richiede rebuild dell'app |
| **Visibilità** | Centralizzata | Per servizio |
| **Latenza** | +1ms (hop sidecar) | ~0 (in-process) |
| **Complessità** | Alta (K8s, Istio) | Bassa |

---

## Best practice

1. **Iniezione automatica** — usare l'iniezione automatica del sidecar via label del namespace Kubernetes.
2. **Resource limits espliciti** — configurare CPU/memoria del sidecar per evitare che il proxy consumi risorse dell'applicazione.
3. **Graceful shutdown** — configurare `terminationDrainDuration` per permettere al sidecar di completare le richieste in corso durante lo scaling down.
4. **Aggiornare il sidecar separatamente** — il vantaggio del sidecar è che si aggiorna senza toccare l'applicazione; sfruttarlo.
5. **Monitoring del sidecar** — le metriche del sidecar (Envoy stats) sono spesso più ricche di quelle dell'applicazione.

---

## Anti-pattern e errori comuni

1. **Sidecar per logica di business:** usare il sidecar per trasformazioni dei dati o logica applicativa → viola la separazione delle responsabilità.
2. **Trascurare il resource overhead:** ogni Pod con sidecar usa ~50-100MB di memoria extra; su 100 Pod = 5-10GB → pianificare il capacity.
3. **Doppio retry (sidecar + applicazione):** se il codice applicativo ha già retry logic E il sidecar è configurato per retry → retry storm su un servizio degradato.

---

## Riferimenti

- Envoy Proxy documentation — envoyproxy.io
- Istio Sidecar documentation — istio.io/docs/reference/config/networking/sidecar/
- *The Kubernetes Book* — Nigel Poulton, 2023
- Matt Klein (Lyft), "Envoy: C++ L7 proxy and communication bus" — medium.com

---

## Riepilogo

- Sidecar: processo separato nel Pod che gestisce cross-cutting concerns trasparentemente
- Envoy è il proxy sidecar di riferimento nell'ecosistema cloud-native
- Il codice applicativo rimane pulito — non sa del sidecar
- Vantaggio rispetto alle library: linguaggio-agnostico, aggiornamento indipendente
- Attenzione all'overhead di memoria e al doppio retry

---

## Domande di verifica

1. Qual è il vantaggio del Sidecar rispetto a una library come Resilience4j per i cross-cutting concerns?
2. Cosa si intende per "data plane" e "control plane" nel contesto del Sidecar Pattern?
3. **(Scelta multipla)** In quale scenario il Sidecar Pattern è particolarmente utile?
   - a) Un sistema con microservizi scritti in un unico linguaggio (es. tutti Java)
   - b) Un sistema con microservizi scritti in linguaggi diversi (Java, Python, Go, Node.js) ✓
   - c) Un monolite che si vuole ottimizzare
   - d) Un sistema serverless basato su AWS Lambda
4. Il tuo `payment-service` ha già retry logic implementata con Resilience4j, e stai aggiungendo un sidecar Envoy configurato con retry. Qual è il rischio e come lo mitighi?

<details>
<summary>Risposte attese</summary>

1. Il vantaggio principale del Sidecar rispetto a Resilience4j (o simili) è la **language-agnostic nature**: (1) **Poliglotta** — in un sistema con microservizi scritti in Java, Python, Go, Node.js, una library come Resilience4j funziona solo su JVM; ogni linguaggio dovrebbe avere la propria library (Hystrix per Java, Polly per .NET, etc.); il sidecar Envoy funziona con qualsiasi linguaggio perché intercetta il traffico di rete; (2) **Aggiornamento indipendente** — se emerge una vulnerability o un miglioramento nel circuit breaking, con Resilience4j bisogna aggiornare la dipendenza in ogni progetto e re-deployare tutti i servizi; con il sidecar si aggiorna solo il sidecar, senza toccare l'applicazione; (3) **Standardizzazione** — tutti i servizi hanno esattamente la stessa configurazione di retry, timeout, circuit breaking gestita centralmente; con le library ogni team può configurare in modo diverso; (4) **Osservabilità unificata** — le metriche di tutti i sidecar vengono raccolte da Prometheus in modo standardizzato.
2. Nel contesto del Sidecar Pattern (e di Istio): **Data Plane** è l'insieme di tutti i sidecar Envoy deployati in tutti i Pod del cluster. I sidecar gestiscono il traffico di rete reale (le request/response tra servizi). Il data plane è distribuito — ogni Pod ha il suo sidecar. È chiamato "data plane" perché gestisce il flusso dei dati. **Control Plane** (in Istio: Istiod) è il componente centralizzato che configura tutti i sidecar. Istiod distribuisce ai sidecar le regole di: routing (VirtualService, DestinationRule), sicurezza (certificati mTLS via Citadel), service discovery (xDS API). Il control plane non tocca il traffico reale — comunica solo configurazione ai sidecar.
3. b)
4. **Rischio: Retry Storm / Exponential Retry Amplification.** Se il `payment-service` ha Resilience4j configurato per 3 retry, e il sidecar Envoy è configurato per 3 retry, una singola richiesta fallita dal client verso `payment-service` può generare: 1 richiesta originale × 3 retry Envoy × 3 retry Resilience4j = fino a 9 tentativi verso il servizio a valle — amplificando enormemente il carico su un servizio già in difficoltà. Questo può trasformare un degradazione parziale in un outage totale. **Mitigazione:** (1) Opzione A (consigliata) — rimuovere il retry da Resilience4j e delegare completamente al sidecar Envoy; (2) Opzione B — disabilitare il retry nel sidecar e mantenere solo Resilience4j; (3) se si tiene entrambi: configurare il retry solo per errori diversi (es. Envoy fa retry su 503, Resilience4j su connection timeout) oppure limitare il numero totale a massimo 2 retry totali. Regola generale: in un sistema con sidecar, preferire di spostare il più possibile i cross-cutting concerns nel sidecar e rimuoverli dal codice applicativo.

</details>
