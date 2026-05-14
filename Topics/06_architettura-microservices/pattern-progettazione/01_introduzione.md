# Introduzione ai Pattern di Progettazione per Microservizi

← [Feature Toggle](../pattern-rilascio/04_feature-toggle.md) | [API Gateway →](./02_api-gateway.md)

---

## Introduzione e motivazioni

I **pattern di progettazione per microservizi** risolvono le sfide architetturali che emergono quando decine o centinaia di servizi devono comunicare tra loro, esporre API ai client, e gestire cross-cutting concerns (sicurezza, observability, resilienza). Questi pattern non riguardano il deployment ma la **struttura** dei servizi e delle loro interazioni.

---

## Concetti chiave

| Pattern | Problema risolto |
|---------|-----------------|
| **API Gateway** | Punto di ingresso unico per i client esterni |
| **Backend For Frontend (BFF)** | API ottimizzate per tipo di client (mobile, web) |
| **Sidecar** | Cross-cutting concerns senza modificare il servizio |
| **Service Mesh** | Comunicazione service-to-service sicura e osservabile |

---

## Come funziona

```mermaid
flowchart TB
    subgraph Client
        M[📱 Mobile App]
        W[🖥️ Web App]
        T[🔧 Third Party]
    end

    subgraph API Layer
        BFF_M[BFF Mobile]
        BFF_W[BFF Web]
        GW[API Gateway\n+ Auth + Rate Limit]
    end

    subgraph Services
        direction LR
        S1[Order Service\n+ Sidecar Envoy]
        S2[Product Service\n+ Sidecar Envoy]
        S3[User Service\n+ Sidecar Envoy]
    end

    subgraph Service Mesh - Istio
        SM[mTLS + Traffic\nManagement + Tracing]
    end

    M --> BFF_M
    W --> BFF_W
    T --> GW
    BFF_M & BFF_W & GW --> S1 & S2 & S3
    S1 <--> SM
    S2 <--> SM
    S3 <--> SM
```

---

## Riferimenti

- *Building Microservices* — Sam Newman, O'Reilly 2021
- *Microservices Patterns* — Chris Richardson, Manning 2018
- *The Service Mesh: A Comprehensive Guide* — The New Stack, 2020
