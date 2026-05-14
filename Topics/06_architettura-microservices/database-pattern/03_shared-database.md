# Shared Database (Anti-pattern)

← [Database per Service](./02_database-per-service.md) | [CQRS →](./04_cqrs.md)

---

## Introduzione e motivazioni

Il **Shared Database** è il pattern (o anti-pattern) in cui più microservizi condividono lo stesso database. È il contrario del pattern Database per Service. Viene spesso adottato per semplicità o come prima fase di una migrazione da monolite, ma introduce problemi significativi di coupling e scalabilità. Capire perché è un anti-pattern è fondamentale per evitarlo; esistono però casi legittimi in cui può essere accettato temporaneamente.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Integration Database** | Shared Database in cui i servizi comunicano tramite le tabelle |
| **Schema coupling** | Dipendenza dal schema DB di un altro servizio |
| **Deployment coupling** | Impossibilità di deployare un servizio senza coordinare tutti |
| **Migration strangler** | Uso temporaneo accettabile durante la migrazione dal monolite |

---

## Come funziona (il problema)

```mermaid
flowchart TB
    subgraph Database condiviso
        DB[(Shared Database)]
        T1[[tabella: orders]]
        T2[[tabella: users]]
        T3[[tabella: products]]
        T4[[tabella: inventory]]
        DB --- T1 & T2 & T3 & T4
    end

    subgraph Microservizi
        S1[order-service]
        S2[product-service]
        S3[inventory-service]
        S4[user-service]
    end

    S1 -->|legge/scrive| T1 & T2 & T3
    S2 -->|legge/scrive| T2 & T3
    S3 -->|legge/scrive| T3 & T4
    S4 -->|legge/scrive| T1 & T2

    note1[❌ PROBLEMA: ogni servizio\nlegge le tabelle degli altri]

    style Database condiviso fill:#ffcccc
```

---

## Esempi di codice

```java
// *** ANTI-PATTERN: order-service che accede alle tabelle di altri servizi ***

// SBAGLIATO: query che fa join tra tabelle di tre diversi "servizi"
@Repository
public class BadOrderRepository {

    @PersistenceContext
    private EntityManager em;

    // Questa query attraversa i confini di tre bounded context:
    // orders (Order Service), users (User Service), products (Product Service)
    @Query("""
        SELECT o.id, u.name, u.email, p.name as productName, oi.quantity, oi.price
        FROM orders o
        JOIN users u ON o.customer_id = u.id     ← accede alla tabella di user-service
        JOIN order_items oi ON oi.order_id = o.id
        JOIN products p ON oi.product_id = p.id  ← accede alla tabella di product-service
        WHERE o.status = 'CONFIRMED'
        """)
    List<OrderSummaryRow> findConfirmedOrdersWithDetails();

    // Problema: se il team di user-service rinomina la colonna "name" in "full_name",
    // questa query si rompe. order-service dipende dallo schema di user-service.
}

// *** CORRETTO: ogni servizio ha la propria repository sul proprio schema ***

// order-service accede SOLO alle proprie tabelle
@Repository
public interface OrderRepository extends JpaRepository<Order, String> {
    List<Order> findByStatus(String status);
    // customerId è solo un ID — non si fa join con la tabella users
}

// Per il report, si usa un Read Model che aggrega tramite eventi
// (vedi pattern CQRS e Database per Service)

// *** CASO LEGITTIMO: Shared Database durante la migrazione Strangler Fig ***
// Durante la transizione monolite → microservizi, il nuovo servizio
// può condividere temporaneamente il DB del monolite
@Configuration
@ConditionalOnProperty("migration.shared-db.enabled")  // ← flag temporaneo
public class MigrationDatabaseConfig {

    // Configurazione del datasource del monolite — TEMPORANEA
    @Bean
    @Primary
    public DataSource sharedMonolithDataSource() {
        return DataSourceBuilder.create()
            .url(env.getProperty("monolith.datasource.url"))
            .username(env.getProperty("monolith.datasource.username"))
            .build();
    }

    // Questo è accettabile SOLO come fase transitoria con un piano di migrazione
    // Il ticket di rimozione deve essere già creato: "Migrate to own DB by Q2 2025"
}
```

---

## Caso d'uso reale (migrazione accettabile)

**Contesto:** Shopify — migrazione graduale con Shared Database temporaneo.  
Shopify ha usato il Shared Database come fase transitoria durante la migrazione dal monolite Rails a microservizi. Il nuovo servizio `inventory-service` inizialmente condivideva il database Rails con il monolite, leggendo/scrivendo le tabelle di inventory esistenti. Questo ha permesso di: deployare e testare il nuovo servizio in produzione senza dover prima migrare i dati; validare la logica del servizio con dati reali; ridurre il rischio della migrazione. Dopo 3 mesi, una volta validato il `inventory-service`, hanno eseguito la migrazione dei dati al DB isolato e rimosso l'accesso condiviso.

---

## Confronto: quando usare Shared Database

| Scenario | Shared DB | DB per Service |
|----------|-----------|----------------|
| **Produzione stabile** | ❌ Anti-pattern | ✅ Raccomandato |
| **Fase di migrazione** | ✅ Temporaneo accettabile | Target da raggiungere |
| **Prototipo/POC** | ✅ Accettabile | Non necessario |
| **Sistema con 2 servizi** | ⚠️ Valutare | ✅ Preferibile |
| **Join complessi necessari** | ❌ Riprogettare | Usare CQRS |

---

## Best practice (se si usa temporaneamente)

1. **Schema isolation** — anche con lo stesso database engine, usare schema separati con utenti DB distinti per ogni servizio.
2. **Read-only cross-schema** — se il servizio A deve leggere dati del servizio B, creare una vista read-only invece di accesso diretto alla tabella.
3. **Piano di uscita esplicito** — documentare la data target per la migrazione al DB isolato; non lasciare il Shared DB senza un piano.
4. **Ownership chiara** — definire quale servizio è il "writer" di ogni tabella; gli altri possono essere solo reader.
5. **Migration strategy documentata** — la sequenza di passi per separare i DB deve essere pianificata prima di iniziare il Shared DB.

---

## Anti-pattern e errori comuni

1. **Permanent Shared DB:** iniziare con Shared DB durante la migrazione e non completare mai la separazione → il coupling rimane per anni.
2. **Cross-service write:** il servizio A scrive nelle tabelle del servizio B → nessuno sa chi possiede i dati; invariant del dominio violate.
3. **Shared sequence/auto-increment:** usare le stesse sequenze ID tra servizi → conflitti di ID quando si separano i DB.

---

## Riferimenti

- *Microservices Patterns* — Chris Richardson, Manning 2018
- Martin Fowler, "IntegrationDatabase" — martinfowler.com
- Sam Newman, "Don't share databases" — Building Microservices, O'Reilly 2021

---

## Riepilogo

- Shared Database è un anti-pattern in produzione stabile — introduce coupling allo schema
- Accettabile temporaneamente durante la migrazione Strangler Fig con piano di uscita
- Schema isolation minima: anche con stesso engine, schemi e utenti DB separati
- Il "writer" di ogni tabella deve essere definito chiaramente
- Il rischio principale: il "temporaneo" diventa permanente

---

## Domande di verifica

1. Perché il Shared Database è incompatibile con il principio di deployment indipendente dei microservizi?
2. In quale scenario il Shared Database può essere accettabile e con quali vincoli?
3. **(Scelta multipla)** Il team di `payment-service` deve rinominare la colonna `amount` in `total_amount`. Il database è condiviso con `order-service` e `invoice-service`. Qual è il problema principale?
   - a) Non si può rinominare le colonne in SQL
   - b) La migration richiede coordinamento tra i tre team per evitare un'interruzione di servizio ✓
   - c) Il nome della colonna non impatta il comportamento
   - d) PostgreSQL non supporta il rename delle colonne
4. Il tuo `notification-service` ha bisogno del nome e email dell'utente per inviare email. L'`user-service` ha questi dati. Come lo implementeresti senza Shared Database?

<details>
<summary>Risposte attese</summary>

1. Il Shared Database è incompatibile con il deployment indipendente perché: quando il team A vuole fare una schema migration (aggiungere colonna NOT NULL, rinominare colonna, cambiare tipo di dato), deve verificare che nessun altro servizio che accede a quella tabella si rompa. Nella pratica: (1) il team A identifica i servizi che accedono alla tabella; (2) deve coordinare con tutti quei team per verificare la compatibilità; (3) deve deployare i cambiamenti nei servizi nell'ordine corretto (prima i servizi che tollerano entrambe le versioni, poi la migration, poi i servizi che richiedono la nuova versione); (4) se qualcosa va male, il rollback impatta tutti i servizi. Con Database per Service, il team A modifica il proprio schema senza coordinamento con nessun altro team — questo è il deployment indipendente.
2. Il Shared Database è accettabile durante la **migrazione Strangler Fig** come fase transitoria con questi vincoli obbligatori: (1) **Piano di uscita** — data target esplicita per la migrazione al DB isolato, documento nel backlog; (2) **Durata massima** — massimo 3-6 mesi; non deve diventare permanente; (3) **Schema isolation** — anche con lo stesso DB, usare schema separati e utenti DB distinti; (4) **Ownership delle tabelle** — definire quale servizio è il "writer" di ogni tabella; (5) **No cross-service writes** — il nuovo servizio può leggere le tabelle del monolite, non scrivere nelle tabelle di altri servizi; (6) **Monitoring** — tracciare le query cross-schema per pianificare la migrazione.
3. b)
4. Implementazione senza Shared Database — tre approcci: **Approccio 1 (consigliato) — Dati nell'evento:** il `notification-service` riceve un evento che contiene già i dati necessari. Quando `order-service` pubblica `OrderConfirmedEvent`, include nel payload: `orderId`, `customerId`, `customerName`, `customerEmail`, `orderItems`. Il `notification-service` usa direttamente quei dati senza chiamare `user-service`. Vantaggio: zero dipendenza da `user-service` a runtime. **Approccio 2 — Chiamata API sincrona:** `notification-service` chiama `GET /api/users/{customerId}` per ottenere nome e email al momento dell'invio. Vantaggio: dati sempre aggiornati. Svantaggio: dipendenza temporale — se `user-service` è down, `notification-service` non riesce a inviare le email. **Approccio 3 — Copia locale con eventi:** `notification-service` si sottoscrive a `UserRegisteredEvent` e `UserUpdatedEvent` e mantiene una tabella locale `user_contacts(userId, name, email)` aggiornata tramite eventi. Vantaggio: zero dipendenza a runtime. Svantaggio: dati potenzialmente stale se l'email cambia e l'evento non arriva.

</details>
