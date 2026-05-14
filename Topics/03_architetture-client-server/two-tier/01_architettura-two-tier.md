# Architettura Two-Tier

← [Indice Client/Server](../00_indice.md) | [Three-Tier →](../three-tier/01_architettura-three-tier.md)

---

## Introduzione e motivazioni

L'architettura **two-tier** (o *fat client*) è il modello client/server nella sua forma più semplice: il **client** contiene sia la logica di presentazione sia la logica applicativa; il **server** è il database.

Nata negli anni '80 con le prime LAN aziendali, è ancora presente in applicazioni desktop legacy e strumenti interni. Comprenderne i limiti è essenziale per giustificare il passaggio a modelli più stratificati.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Tier 1 — Client** | Applicazione desktop con UI + business logic |
| **Tier 2 — Server** | Database Server (SQL Server, Oracle, PostgreSQL) |
| **Fat Client** | Tutta la logica risiede nel client |
| **Thin Server** | Il server espone solo SQL/dati |
| **ODBC/JDBC** | Protocolli di connessione client→DB |

---

## Come funziona

```mermaid
flowchart LR
    subgraph Tier 1 — Client
        UI[Presentation\nUI Forms/WPF]
        BL[Business Logic\nC# / VB.NET]
        DA[Data Access\nADO.NET / JDBC]
    end

    subgraph Tier 2 — Server
        DB[(Database Server\nSQL Server / Oracle)]
    end

    User([Utente]) --> UI
    UI --> BL --> DA
    DA <-->|JDBC / ODBC\nSQL Queries| DB
```

---

## Esempi di codice

```java
// *** Two-Tier: client desktop che accede direttamente al DB ***
// Il client contiene tutta la logica: UI + business rules + accesso dati

// Data Access — embedded nel client
public class CustomerRepository {
    // Stringa di connessione diretta al DB: problema di sicurezza!
    private static final String DB_URL    = "jdbc:sqlserver://db-server:1433;databaseName=CRM";
    private static final String DB_USER   = "app_user";
    private static final String DB_PASS   = "password";  // ⚠️ in produzione: KeyVault o env var

    public Optional<Customer> findById(int customerId) {
        String sql = "SELECT id, name, email, credit_limit FROM customers WHERE id = ?";
        try (Connection conn = DriverManager.getConnection(DB_URL, DB_USER, DB_PASS);
             PreparedStatement stmt = conn.prepareStatement(sql)) {

            stmt.setInt(1, customerId);
            try (ResultSet rs = stmt.executeQuery()) {
                if (rs.next()) {
                    return Optional.of(mapRow(rs));
                }
            }
        } catch (SQLException ex) {
            throw new DataAccessException("Errore lettura customer " + customerId, ex);
        }
        return Optional.empty();
    }

    // Business logic nel client: calcolo sconto embedded
    public BigDecimal calculateDiscount(Customer customer, BigDecimal orderAmount) {
        // Regola di business direttamente nel client: difficile da mantenere
        if (customer.getCreditLimit().compareTo(new BigDecimal("10000")) > 0) {
            return orderAmount.multiply(new BigDecimal("0.10")); // 10% sconto premium
        }
        return BigDecimal.ZERO;
    }

    private Customer mapRow(ResultSet rs) throws SQLException {
        return new Customer(
            rs.getInt("id"),
            rs.getString("name"),
            rs.getString("email"),
            rs.getBigDecimal("credit_limit")
        );
    }
}

// UI + chiamata diretta al repository — tutto nello stesso processo client
public class CustomerForm extends JFrame {
    private final CustomerRepository repo = new CustomerRepository();

    private void onSearchButtonClick() {
        int id = Integer.parseInt(txtCustomerId.getText());
        repo.findById(id).ifPresentOrElse(
            c -> lblName.setText(c.getName()),
            () -> JOptionPane.showMessageDialog(this, "Cliente non trovato")
        );
    }
}
```

---

## Caso d'uso reale

**Contesto:** sistemi gestionali legacy in PMI — anni '90/2000.  
Molte piccole e medie imprese usano tuttora applicazioni VB6 o Delphi two-tier: un'applicazione desktop si connette direttamente a SQL Server sulla LAN aziendale. La semplicità di sviluppo e deployment iniziale (nessun application server) era il vantaggio principale. Il limite emerge con la crescita: ogni cliente installa l'applicazione, ogni client apre connessioni DB, le regole di business vengono duplicate in stored procedures e nel client, l'aggiornamento richiede il re-deploy su ogni postazione.

---

## Confronto con approcci alternativi

| Aspetto | Two-Tier | Three-Tier |
|---------|----------|-----------|
| **Semplicità iniziale** | ✅ Alta | ⚠️ Media |
| **Scalabilità** | ❌ Bassa — N client = N connessioni DB | ✅ Application server pooling |
| **Manutenibilità** | ❌ Business logic duplicata | ✅ Business logic centralizzata |
| **Sicurezza** | ❌ Credenziali DB distribuite ai client | ✅ DB non esposto ai client |
| **Deployment** | ❌ Re-deploy su ogni client | ✅ Deploy centralizzato del server |
| **Uso ideale** | Tool interni, prototipi, piccoli team | Applicazioni multi-utente, web |

---

## Best practice

1. **Non esporre direttamente le credenziali DB** ai client — usare environment variables o vault.
2. **Usare Stored Procedure** per incapsulare logica sul server e ridurre il traffico SQL.
3. **Connection pooling** — anche nel two-tier, limitare il numero massimo di connessioni concorrenti.
4. **Separare almeno logicamente** UI da business logic nel codice client — facilita la migrazione futura.
5. **Usare two-tier solo per uso monoutente o LAN chiusa** — mai esporre un two-tier su Internet.

---

## Anti-pattern e errori comuni

1. **SQL injection nel client:** `"SELECT * FROM users WHERE name = '" + input + "'"` — usare sempre PreparedStatement.
2. **Business rules in stored procedures:** regole di business sparse tra client e stored procedures → impossibile testare e refactoring.
3. **Migrazione ignorata:** sistemi two-tier legacy mantenuti in produzione crescendo in complessità → debito tecnico incontrollabile.

---

## Riferimenti

- *Patterns of Enterprise Application Architecture* — Martin Fowler, cap. 1
- *Software Architecture Patterns* — Mark Richards, O'Reilly
- Microsoft Docs — "N-tier architecture style"

---

## Riepilogo

- Two-tier: client contiene UI + business logic; server è il DB
- Semplice da sviluppare inizialmente, non scalabile con la crescita
- Limiti: sicurezza (credenziali al client), manutenibilità, scalabilità
- Ideale solo per tool interni/monoutente su LAN chiusa
- Il passaggio a three-tier separa la business logic in un layer server dedicato

---

## Domande di verifica

1. Qual è la differenza tra "tier" e "layer"?
2. Perché il two-tier presenta problemi di sicurezza?
3. **(Scelta multipla)** In un'architettura two-tier, la business logic risiede tipicamente:
   - a) Nel database server
   - b) Nel client ✓
   - c) In un application server separato
   - d) Nel browser
4. Un collega propone di costruire un gestionale web per 500 utenti in architettura two-tier (React + query dirette al DB). Quali problemi prevedi?

<details>
<summary>Risposte attese</summary>

1. **Tier** è un livello fisico di deployment: macchine diverse, processi diversi (client PC, application server, database server). **Layer** è un livello logico nel codice: separazione di responsabilità all'interno di un unico processo o codebase (presentation layer, business layer, data access layer). Un single-tier può avere più layer (es. un'app monolitica con layer separati ma deployata su una sola macchina). Un two-tier ha due tier fisici ma il client può avere internamente più layer logici.
2. Il client accede direttamente al database: deve possedere le credenziali di connessione (username, password, host, database name). Queste credenziali devono essere distribuite a ogni client installato — possono essere estratte dal binario, lette dalla configurazione, o intercettate sulla rete. Inoltre, ogni utente client ha accesso diretto al DB — non c'è un layer intermedio che possa applicare autorizzazioni applicative, rate limiting, validazioni server-side. Un client compromesso ha pieno accesso al DB.
3. b)
4. Problemi: (1) **Connessioni DB:** 500 client con connessioni dirette al DB — la maggior parte dei DBMS ha un limite di connessioni concorrenti; PostgreSQL, ad esempio, consiglia max ~100-200 connessioni per istanza senza pooler. 500 connessioni costanti saturerebbero il DB. (2) **Sicurezza:** le credenziali DB devono essere nei client (o nel bundle React distribuito) → esposizione. Il DB sarebbe direttamente esposto su Internet. (3) **Business logic:** distribuita nei client — ogni volta che una regola cambia, tutti i 500 client devono essere aggiornati. (4) **CORS / accesso diretto:** un'app web non può aprire connessioni JDBC/ODBC native — richiederebbe una WebSocket o API al DB, che equivale già a un application server → il modello diventa implicitamente three-tier.

</details>
