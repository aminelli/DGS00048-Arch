# Introduzione ai Pattern di Decomposizione

← [Indice Microservizi](../00_indice.md) | [Decompose by Capability →](./02_decompose-by-capability.md)

---

## Introduzione e motivazioni

Il problema fondamentale nello sviluppo di microservizi è: **come decomponre il sistema?** Una cattiva decomposizione porta a microservizi accoppiati, API chatty, duplicazione di logica, e "micromonoliti". Una buona decomposizione porta ad autonomia di team, scalabilità indipendente, e release frequenti.

I pattern di decomposizione forniscono criteri sistematici per rispondere alla domanda: *quali confini tracciare tra i servizi?*

---

## Concetti chiave

| Pattern | Criterio di decomposizione |
|---------|---------------------------|
| **Decompose by Business Capability** | Una capacità = un servizio (cosa fa il business) |
| **Decompose by Subdomain (DDD)** | Un Bounded Context = un servizio |
| **Strangler Fig** | Migrazione progressiva senza Big Bang Rewrite |
| **Bulkhead** | Isolare risorse per evitare failure a cascata |

---

## Come funziona

```mermaid
flowchart TB
    subgraph Punto di partenza
        MONO[Monolite]
    end

    subgraph Fase 1 - Analisi
        BC[Identifica\nBounded Context\nDDD]
        CAP[Mappa Business\nCapabilities]
    end

    subgraph Fase 2 - Strategia
        SF[Strangler Fig\nMigrazione graduale]
        OR[Big Bang\nRe-write completo]
    end

    subgraph Risultato
        MS1[service-a]
        MS2[service-b]
        MS3[service-c]
    end

    MONO --> BC & CAP
    BC & CAP --> SF
    BC & CAP --> OR

    SF -->|Preferito| MS1 & MS2 & MS3
    OR -->|Rischioso| MS1 & MS2 & MS3
```

---

## Principi guida

```java
// *** Checklist per valutare una decomposizione ***

public class DecompositionChecklist {

    // ✅ Ogni servizio ha una singola responsabilità di business
    //    DOMANDA: se cambio una regola di business, quanti servizi devo modificare?
    //    RISPOSTA ATTESA: 1

    // ✅ I servizi comunicano via API, non via database condiviso
    //    DOMANDA: posso cambiare il DB di service-A senza toccare service-B?
    //    RISPOSTA ATTESA: sì

    // ✅ Ogni servizio può essere deployato indipendentemente
    //    DOMANDA: se voglio rilasciare service-A, devo coordinare con altri team?
    //    RISPOSTA ATTESA: no

    // ✅ I team di sviluppo corrispondono ai servizi (Conway's Law)
    //    DOMANDA: chi possiede service-A? Chi lo deploya? Chi è reperibile?
    //    RISPOSTA ATTESA: un team specifico con piena ownership

    // ✅ I servizi falliscono in modo isolato
    //    DOMANDA: se service-A è down, service-B continua a funzionare?
    //    RISPOSTA ATTESA: sì (con degraded mode)

    // ❌ Segnali di cattiva decomposizione:
    //    - Ogni richiesta HTTP richiede chiamate a 5+ servizi
    //    - Un cambio di schema DB richiede modifiche a 3 servizi
    //    - I deploy sono sempre coordinati tra più team
    //    - Un servizio chiama sempre e solo un altro servizio specifico
    //      (potenziale monolite distribuito)
}
```

---

## Caso d'uso reale

**Contesto:** Netflix — da monolite a 700+ microservizi.  
Netflix iniziò come monolite Java (DVD-by-mail). Tra il 2008 e il 2011 migrò progressivamente a microservizi. La decomposizione seguì le business capability: `RecommendationService`, `StreamingService`, `BillingService`, `SearchService`, `UserProfileService`. Oggi ha 700+ microservizi. La chiave del successo fu la migrazione graduale (Strangler Fig), non una riscrittura completa; e la cultura dell'autonomia di team: ogni team possiede il proprio microservizio end-to-end (dal codice al deploy al monitoring).

---

## Confronto tra strategie di decomposizione

| Strategia | Quando usarla | Rischio |
|-----------|--------------|---------|
| **Decompose by Capability** | Sistema nuovo, dominio ben noto | Basso |
| **Decompose by Subdomain** | DDD già adottato | Basso |
| **Strangler Fig** | Migrazione da monolite esistente | Medio |
| **Big Bang Rewrite** | Mai — solo casi estremi | Alto |

---

## Best practice

1. **Iniziare dal monolite** — un monolite ben strutturato è più facile da decomporre di uno mal strutturato.
2. **Bounded Context come unità di decomposizione** — DDD fornisce i confini naturali dei microservizi.
3. **Evitare la decomposizione tecnica** — non separare "database layer" da "business layer"; separare per dominio.
4. **Misurare il coupling** — se due servizi cambiano sempre insieme, probabilmente sono uno solo.
5. **Team topology prima dell'architettura** — definire come saranno organizzati i team prima di disegnare i servizi.

---

## Anti-pattern e errori comuni

1. **Decomposizione prematura:** decomponrsi in microservizi prima di capire il dominio → confini sbagliati difficili da correggere.
2. **Decomposizione tecnica:** `data-access-service`, `business-logic-service`, `presentation-service` — viola la coesione.
3. **Microservizi nano:** un servizio che espone una sola funzione (es. `getCustomerEmailService`) → overhead di rete, deploy, infrastruttura sproporzionato.

---

## Riferimenti

- *Building Microservices* — Sam Newman, O'Reilly 2021
- *Microservices Patterns* — Chris Richardson, Manning 2018
- Martin Fowler, "Microservices" — martinfowler.com

---

## Riepilogo

- La decomposizione è la decisione architetturale più critica nei microservizi
- Business Capability e Bounded Context (DDD) sono i criteri più efficaci
- Strangler Fig per migrare progressivamente — evitare il Big Bang Rewrite
- Misurare il coupling per validare la decomposizione scelta
- I confini dei team devono rispecchiare i confini dei servizi (Conway's Law)

---

## Domande di verifica

1. Qual è la differenza tra decomposizione per capability e decomposizione tecnica?
2. Come si applica la Conway's Law alla decomposizione in microservizi?
3. **(Scelta multipla)** Un sistema con 20 microservizi dove ogni deployment richiede coordinazione tra 5 team è probabilmente:
   - a) Ben decomposto
   - b) Un monolite distribuito ✓
   - c) Un'architettura event-driven
   - d) Un SOA moderno
4. Hai un monolite e-commerce con moduli: Users, Products, Orders, Payments, Shipping, Notifications, Analytics. Proponi una strategia di decomposizione in microservizi con la priorità di migrazione.

<details>
<summary>Risposte attese</summary>

1. La **decomposizione per capability** traccia i confini attorno a *cosa fa il business*: `OrderService` gestisce tutto ciò che riguarda il ciclo di vita di un ordine (dalla creazione alla cancellazione), `InventoryService` gestisce la disponibilità dei prodotti. La **decomposizione tecnica** traccia i confini attorno alla *tecnologia*: `DatabaseAccessService`, `BusinessLogicService`, `APILayer`. La decomposizione tecnica viola la coesione perché ogni funzionalità è spezzata tra layer — per aggiungere "create order" devo modificare tutti e tre i livelli. La decomposizione per capability massimizza la coesione: tutto ciò che riguarda un ordine è nello stesso servizio.
2. La **Conway's Law** (1967): "le organizzazioni che progettano sistemi producono sistemi che copiano le strutture di comunicazione di tali organizzazioni". Applicata ai microservizi: se un team possiede `order-service`, quel team deve avere tutte le competenze per svilupparlo, testarlo, deployarlo e monitorarlo (full-stack). Se due team devono coordinare ogni deploy, i loro servizi sono probabilmente troppo accoppiati — o i servizi devono essere separati più nettamente, o i team devono essere unificati. In pratica: prima definire la struttura dei team, poi disegnare i microservizi di conseguenza (Team Topologies di Skelton/Pais).
3. b)
4. Strategia di decomposizione con priorità: **Priorità 1 (alta, basso rischio):** `notification-service` — tipicamente il modulo più indipendente; riceve eventi (OrderCreated, PaymentDone) e invia email/SMS. Nessuna dipendenza critica. `analytics-service` — consumer di eventi per metriche; scollegabile immediatamente. **Priorità 2 (media, prerequisiti per Payments):** `user-service` — gestisce autenticazione e profilo; dipendenza comune ma stabile. `product-service` — catalogo prodotti; letto da Orders ma non scrive su altri servizi. **Priorità 3 (alta complessità, alto valore):** `payment-service` — critico per il business; isolare su DB separato; WS-Security/PCI-DSS; attenzione alle transazioni con Orders. `shipping-service` — dipende da Orders; separabile dopo Payment. **Ultimo:** `order-service` — il monolite residuo fino alla fine; è il più accoppiato con tutto il resto. Strangler Fig: ogni fase usa un proxy (Facade) davanti al monolite per reindirizzare gradualmente il traffico al nuovo microservizio.

</details>
