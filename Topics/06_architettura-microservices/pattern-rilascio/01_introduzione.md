# Introduzione ai Pattern di Rilascio

← [Strangler Fig](../pattern-decomposizione/04_strangler-fig.md) | [Blue-Green →](./02_blue-green.md)

---

## Introduzione e motivazioni

I **pattern di rilascio** risolvono il problema di deployare software in produzione **senza downtime** e con **capacità di rollback rapido**. In un'architettura a microservizi, ogni servizio può essere deployato indipendentemente — ma ogni deployment porta rischi. I pattern di rilascio controllano come il traffico è instradato verso la nuova versione.

---

## Concetti chiave

| Pattern | Strategia |
|---------|-----------|
| **Blue-Green** | Due ambienti identici, switch istantaneo |
| **Canary Release** | Rilascio progressivo a una percentuale crescente |
| **Feature Toggle** | Separare deploy da attivazione della feature |
| **Rolling Update** | Aggiornamento graduale delle istanze |

---

## Come funziona

```mermaid
flowchart LR
    subgraph Strategie di rilascio
        BG[Blue-Green\nSwitch istantaneo]
        CR[Canary\nProgressive rollout]
        FT[Feature Toggle\nDeploy ≠ Release]
        RU[Rolling Update\nInstance by instance]
    end

    subgraph Rischio vs Velocità
        R1[Alto rischio\nAlta velocità]
        R2[Basso rischio\nBassa velocità]
    end

    BG --> R1
    RU --> R2
    CR & FT --> R2
```

---

## Riferimenti

- *Continuous Delivery* — Humble & Farley, Addison-Wesley 2010
- *Release It!* — Michael Nygard, Pragmatic Programmer 2018
- *Accelerate* — Forsgren, Humble, Kim, 2018
