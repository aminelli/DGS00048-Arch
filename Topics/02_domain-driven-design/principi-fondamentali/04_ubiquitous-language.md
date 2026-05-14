# Ubiquitous Language

← [Bounded Context](03_bounded-context.md) | [Context Map →](05_context-map.md)

---

## Introduzione e motivazioni

**Ubiquitous Language** (Linguaggio Onnipresente) è il linguaggio comune costruito collettivamente da sviluppatori e domain expert, usato pervasivamente sia nelle conversazioni che nel codice sorgente. Non è il gergo tecnico degli sviluppatori, né il gergo del business — è un linguaggio condiviso.

**Problema risolto:** Senza un linguaggio comune, i requisiti vengono persi nella traduzione: il business dice "Ordine confermato", il developer scrive `updateOrderStatus(5)`. Quando il requisito cambia, il developer deve capire che "stato 5" significa "confermato" — errori garantiti. L'Ubiquitous Language fa sì che `order.confirm()` nel codice corrisponda esattamente al concetto del business.

---

## Concetti chiave

| Aspetto | Descrizione |
|---------|-------------|
| **Pervasivo** | Usato in conversazioni, documenti, codice, test, database |
| **Preciso** | Ogni termine ha un significato esatto — no ambiguità |
| **Evolutivo** | Cambia quando la comprensione del dominio evolve |
| **Contestuale** | Valido dentro un Bounded Context specifico |

---

## Come funziona — Dal linguaggio al codice

```mermaid
flowchart LR
    subgraph Business["Domain Expert dice..."]
        B1["Un Ordine viene\nConfermato quando tutti\ni prodotti sono disponibili"]
        B2["Un Ordine Confermato\npuò essere Spedito\nma non Cancellato"]
    end

    subgraph Model["Modello nel codice"]
        M1["order.confirm()"]
        M2["order.ship()"]
        M3["class OrderConfirmed\nextends DomainEvent"]
    end

    subgraph Bad["❌ Senza UL"]
        X1["orderService\n.updateStatus(orderId, 5)"]
        X2["if (order.status == 5)\n  order.status = 7"]
    end

    Business --> Model
    Business -.->|traduzione persa| Bad
```

---

## Esempi di codice

### Ordine e-commerce con Ubiquitous Language (Java)

```java
// *** I termini del business nel codice: identici alle conversazioni ***

// Il domain expert parla di "confermare un ordine" — il codice usa confirm()
// Il domain expert parla di "spedire" — il codice usa ship()
// Il domain expert parla di "cancellare" — il codice usa cancel()
// Il domain expert parla di "rimborso" — il codice usa refund()

public class Order {
    // Stato dell'ordine — termini dal dominio, non numeri magici
    public enum OrderStatus {
        DRAFT,      // bozza: ordine iniziato ma non confermato
        CONFIRMED,  // confermato: prodotti verificati, pronto per spedizione
        SHIPPED,    // spedito
        DELIVERED,  // consegnato
        CANCELLED,  // cancellato
        REFUNDED    // rimborsato
    }

    private final OrderId           id;
    private final CustomerId        customerId;
    private final List<OrderLine>   orderLines;    // "righe d'ordine" — termine del business
    private       OrderStatus       status;
    private       ShippingAddress   deliveryAddress;
    private       TrackingCode      trackingCode;  // non "shipmentId" — il business dice "tracking"

    // confirm(): termine esatto usato dal business
    // Pre-condizione: tutte le righe devono avere disponibilità confermata
    public void confirm(InventoryConfirmation confirmation) {
        if (status != OrderStatus.DRAFT)
            throw new InvalidOrderStateException("Solo un Ordine in DRAFT può essere Confermato");
        if (!confirmation.coversAllLines(orderLines))
            throw new InsufficientInventoryException(this.id);

        this.status = OrderStatus.CONFIRMED;
        // Domain event — il nome rispecchia il linguaggio del business
        registerEvent(new OrderConfirmedEvent(this.id, this.customerId, this.orderLines));
    }

    // ship(): il business dice "l'ordine viene spedito con un codice tracking"
    public void ship(TrackingCode trackingCode) {
        if (status != OrderStatus.CONFIRMED)
            throw new InvalidOrderStateException("Solo un Ordine CONFIRMED può essere Spedito");

        this.trackingCode = trackingCode;
        this.status = OrderStatus.SHIPPED;
        registerEvent(new OrderShippedEvent(this.id, trackingCode));
    }

    // cancel(): il business parla di "cancellazione" — solo se non ancora spedito
    public void cancel(CancellationReason reason) {
        if (status == OrderStatus.SHIPPED || status == OrderStatus.DELIVERED)
            throw new InvalidOrderStateException("Un Ordine già Spedito non può essere Cancellato");
        if (status == OrderStatus.CANCELLED)
            throw new InvalidOrderStateException("L'Ordine è già Cancellato");

        this.status = OrderStatus.CANCELLED;
        registerEvent(new OrderCancelledEvent(this.id, reason));
    }

    // *** Value Object: LineItem usa termini del dominio ***
    public record OrderLine(
        ProductId productId,
        ProductName productName,    // snapshot al momento dell'ordine — il business lo sa
        Quantity quantity,
        UnitPrice unitPrice,
        Money lineTotal             // "importo riga" — termine del business
    ) {
        public OrderLine {
            Objects.requireNonNull(productId, "productId obbligatorio");
            if (quantity.value() <= 0) throw new IllegalArgumentException("Quantità deve essere positiva");
        }
    }
}

// *** Test: usa l'Ubiquitous Language anche nei test ***
class OrderTest {
    @Test
    void un_ordine_confermato_può_essere_spedito() {
        // I nomi dei test sono frasi del business
        Order order = buildDraftOrder();
        order.confirm(InventoryConfirmation.allAvailable());
        order.ship(new TrackingCode("TNT-12345"));
        assertThat(order.getStatus()).isEqualTo(OrderStatus.SHIPPED);
    }

    @Test
    void un_ordine_già_spedito_non_può_essere_cancellato() {
        Order order = buildShippedOrder();
        assertThatThrownBy(() -> order.cancel(CancellationReason.CUSTOMER_REQUEST))
            .isInstanceOf(InvalidOrderStateException.class);
    }
}
```

---

## Caso d'uso reale

**Contesto:** Spotify.  
Il team di Spotify che gestisce le playlist usa termini precisi: "Seguire" una playlist (non "iscriversi"), "Salvare" un brano (non "aggiungere ai preferiti"), "Coda" di riproduzione (non "queue"). Questi termini sono usati nell'interfaccia utente, nei ticket Jira, nelle PR, e nel codice. Quando un designer, un product manager, e uno sviluppatore parlano di "seguire una playlist", tutti intendono la stessa operazione. Il codice ha `playlist.follow(userId)`, non `updatePlaylistUserRelation(userId, playlistId, "FOLLOW")`.

---

## Confronto: Codice con vs senza Ubiquitous Language

| Senza UL | Con UL | Differenza |
|----------|--------|------------|
| `updateOrderStatus(orderId, 5)` | `order.confirm(confirmation)` | Intento chiaro |
| `if (user.type == 2)` | `if (customer.isPremium())` | Auto-documentante |
| `processItem(itemId, "PROC")` | `shipment.dispatch()` | Dominio visibile |
| `userProductRelation.save(userId, prodId, "STAR")` | `product.addToWishlist(customerId)` | Business language |

---

## Best practice

1. **Glossario vivo:** tenere un documento aggiornato con tutti i termini dell'UL e le loro definizioni precise.
2. **Refactoring quando il linguaggio cambia:** se il business rinomina un concetto, il codice va aggiornato — il debito si accumula.
3. **Evitare sinonimi nel codice:** se il business usa "Ordine", non usare anche "Richiesta", "Acquisto", "Transazione" per la stessa cosa.
4. **Nomi dei test in UL:** i test sono documentazione — usare frasi del dominio nei nomi.
5. **UL diverso per BC diverso:** "Account" in banking ≠ "Account" in IAM — normale, non cercare di unificare.

---

## Anti-pattern e errori comuni

1. **Terminologia tecnica nel dominio:** `UserRepository.findByStatusCode(5)` invece di `CustomerRepository.findActive()`.
2. **Sinonimi proliferano:** metà del codice usa "Order", l'altra metà "Purchase" per lo stesso concetto — confusione totale.
3. **UL creato solo dagli sviluppatori:** senza il domain expert, il linguaggio rispecchia la visione tecnica, non il business.

---

## Riferimenti

- *Domain-Driven Design* — Eric Evans, cap. 2 (Communication and the Use of Language)
- *Domain-Driven Design Distilled* — Vaughn Vernon, cap. 2

---

## Riepilogo

- Ubiquitous Language è il linguaggio condiviso tra sviluppatori e domain expert
- Pervasivo: usato in conversazioni, codice, test, documenti, database
- Elimina la traduzione tra business e IT — riduce gli errori
- Valido dentro un Bounded Context — può differire tra BC diversi
- Evolve con la comprensione del dominio: il refactoring del codice segue il refactoring del linguaggio

---

## Domande di verifica

1. Perché l'Ubiquitous Language non può essere creato solo dagli sviluppatori?
2. Cosa succede al codice quando l'Ubiquitous Language evolve?
3. **(Scelta multipla)** Nel codice `order.confirm()` invece di `updateOrderStatus(orderId, "CONFIRMED")`, il vantaggio principale è:
   - a) Performance migliore
   - b) Corrispondenza con il linguaggio del business ✓
   - c) Meno righe di codice
   - d) Thread safety
4. Un team usa indifferentemente "Utente", "Cliente", "Account" nel codice per lo stesso concetto. Quali problemi crea e come si risolve?

<details>
<summary>Risposte attese</summary>

1. Se l'UL viene creato solo dagli sviluppatori, rispecchia la visione tecnica del sistema (tabelle, procedure, entità di persistenza) invece del dominio di business. Il risultato è che il codice non corrisponde a come il business pensa il problema. Quando arrivano nuovi requisiti espressi nel linguaggio del business, c'è sempre una traduzione mentale da fare — errori, fraintendimenti, rallentamenti. L'UL richiede sessioni collaborative (Event Storming, Domain Storytelling) dove sviluppatori e domain expert costruiscono insieme il vocabolario.
2. Quando l'UL evolve (il business rinomina "Ordine" in "Contratto", o distingue "Ordine Diretto" da "Ordine Ricorrente"), il codice deve essere aggiornato tramite refactoring: rinomina di classi, metodi, variabili, test. Se non si aggiorna, il codice usa vecchi termini che non corrispondono più al business — debito tecnico di comprensibilità. La regola DDD è: quando il linguaggio cambia, il codice cambia immediatamente.
3. b)
4. Problemi: (1) Ambiguità — un nuovo sviluppatore non sa se "Utente", "Cliente" e "Account" sono la stessa cosa o concetti distinti. (2) Manutenzione — chi cerca "Cliente" nella codebase non trova il codice che usa "Utente". (3) Conversazioni confuse — il business usa "Cliente" ma il codice usa "Utente" — traduzione costante. Soluzione: (1) organizzare un workshop con il team per decidere il termine canonico (es. "Cliente" se il business lo usa). (2) Refactoring: rinominare tutte le classi/variabili/metodi al termine canonico. (3) Aggiornare il Glossario UL. (4) Code review future: bloccare i sinonimi.

</details>
