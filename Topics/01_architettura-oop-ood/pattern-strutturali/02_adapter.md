# Adapter

← [Introduzione Strutturali](01_introduzione.md) | [Bridge →](03_bridge.md)

---

## Introduzione e motivazioni

**Scopo:** Convertire l'interfaccia di una classe in un'altra interfaccia attesa dai client. Adapter permette a classi con interfacce incompatibili di lavorare insieme.

**Problema risolto:** Si vuole riusare una classe esistente (spesso di una libreria di terze parti) ma la sua interfaccia non è compatibile con quella attesa dal sistema. Riscrivere la libreria è impossibile o controproducente; Adapter introduce un "adattatore" che traduce.

**Detto anche:** Wrapper.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Target** | Interfaccia attesa dal client |
| **Adaptee** | Classe esistente con l'interfaccia incompatibile |
| **Adapter** | Implementa Target, delega a Adaptee traducendo le chiamate |
| **Client** | Usa solo l'interfaccia Target, non conosce Adaptee |

| Variante | Meccanismo | Quando usare |
|----------|-----------|-------------|
| **Object Adapter** | Composizione — Adapter contiene un riferimento ad Adaptee | Java, C# (no ereditarietà multipla); preferita |
| **Class Adapter** | Ereditarietà multipla — Adapter eredita da Target e Adaptee | Solo C++ o linguaggi con ereditarietà multipla |

---

## Come funziona

```mermaid
classDiagram
    class Target {
        <<interface>>
        +request() String
    }
    class Client {
        -target: Target
        +doWork() void
    }
    class Adaptee {
        +specificRequest() String
    }
    class Adapter {
        -adaptee: Adaptee
        +request() String
    }

    Target <|.. Adapter
    Client --> Target : usa
    Adapter --> Adaptee : delega a
    note for Adapter "traduce request() <br> in specificRequest()"
```

---

## Esempi di codice

### Scenario: integrazione con sistema di pagamento legacy (Java)

```java
// Target: interfaccia che il nostro sistema conosce e usa
public interface PaymentGateway {
    boolean charge(String customerId, double amount, String currency);
    boolean refund(String transactionId, double amount);
}

// Adaptee: SDK di pagamento di terze parti con interfaccia diversa (non modificabile)
public class StripeSDK {
    // interfaccia diversa: usa centesimi (integer), non decimali
    public String createCharge(String stripeCustomerId, long amountCents, String currency,
                               String description) {
        System.out.printf("Stripe: charge %d cents %s to %s%n",
            amountCents, currency, stripeCustomerId);
        return "ch_" + UUID.randomUUID().toString().substring(0, 8); // Stripe charge ID
    }

    public boolean createRefund(String chargeId, long amountCents) {
        System.out.printf("Stripe: refund %d cents for charge %s%n", amountCents, chargeId);
        return true;
    }
}

// Adapter: implementa Target, usa Adaptee internamente
public class StripePaymentAdapter implements PaymentGateway {
    private final StripeSDK stripeSDK;
    // mappa customerId → chargeId per i rimborsi
    private final Map<String, String> transactionMap = new HashMap<>();

    public StripePaymentAdapter(StripeSDK stripeSDK) {
        this.stripeSDK = stripeSDK;
    }

    @Override
    public boolean charge(String customerId, double amount, String currency) {
        // Traduzione: amount in euro (double) → centesimi (long)
        long amountCents = Math.round(amount * 100);
        String chargeId = stripeSDK.createCharge(
            customerId, amountCents, currency.toLowerCase(), "Order payment"
        );
        boolean success = chargeId != null && !chargeId.isEmpty();
        if (success) {
            // Salva il mapping per supportare i rimborsi tramite transactionId
            transactionMap.put(chargeId, chargeId);
        }
        return success;
    }

    @Override
    public boolean refund(String transactionId, double amount) {
        // Traduzione: transactionId interno → Stripe chargeId + amount in centesimi
        String chargeId = transactionMap.getOrDefault(transactionId, transactionId);
        long amountCents = Math.round(amount * 100);
        return stripeSDK.createRefund(chargeId, amountCents);
    }
}

// Client: usa solo PaymentGateway (Target), ignora completamente Stripe
public class OrderService {
    private final PaymentGateway paymentGateway;

    public OrderService(PaymentGateway paymentGateway) {
        this.paymentGateway = paymentGateway; // DIP: dipende dall'astrazione
    }

    public void processOrder(Order order) {
        boolean paid = paymentGateway.charge(
            order.getCustomerId(),
            order.getTotalAmount(),
            order.getCurrency()
        );

        if (!paid) throw new PaymentException("Pagamento fallito per ordine " + order.getId());
        System.out.println("Ordine " + order.getId() + " pagato con successo");
    }
}

// Configurazione — facile sostituire Stripe con PayPal/Braintree
// PaymentGateway gateway = new StripePaymentAdapter(new StripeSDK());
// PaymentGateway gateway = new PayPalAdapter(new PayPalClient());  // domani
```

### Adapter da Reader a InputStream (C#)

```csharp
// Target: interfaccia che il nostro codice usa
public interface IDataReader
{
    string ReadLine();
    bool HasMore { get; }
}

// Adaptee: classe legacy che legge da byte array
public class LegacyByteReader
{
    private readonly byte[] _data;
    private int _position;
    public LegacyByteReader(byte[] data) { _data = data; _position = 0; }
    public byte[] ReadBytes(int count)
    {
        var result = _data[_position..Math.Min(_position + count, _data.Length)];
        _position += result.Length;
        return result;
    }
    public bool IsExhausted => _position >= _data.Length;
}

// Adapter: adatta LegacyByteReader → IDataReader
public class ByteReaderAdapter : IDataReader
{
    private readonly LegacyByteReader _legacyReader;
    private readonly Encoding _encoding;

    public ByteReaderAdapter(LegacyByteReader legacyReader, Encoding? encoding = null)
    {
        _legacyReader = legacyReader;
        _encoding     = encoding ?? Encoding.UTF8;
    }

    public bool HasMore => !_legacyReader.IsExhausted;

    public string ReadLine()
    {
        // Legge blocchi da 256 byte cercando newline — semplificato
        var bytes = _legacyReader.ReadBytes(256);
        return _encoding.GetString(bytes).TrimEnd('\r', '\n', '\0');
    }
}
```

---

## Caso d'uso reale

**Contesto:** migrazione da Oracle a PostgreSQL in un sistema bancario.  
**Problema:** il sistema usava le stored procedures Oracle attraverso un `OracleCallableStatement`. Il nuovo DB usa funzioni PostgreSQL con firma diversa.  
**Soluzione:** si implementa `StoredProcAdapter` che implementa l'interfaccia `IStoredProcCaller` interna al sistema, e internamente usa il driver PostgreSQL. Il codice applicativo non sa che il DB è cambiato — vede solo `IStoredProcCaller`.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Adapter** | Riusa codice esistente; Client invariato; sostituibile | Layer extra; debugging più difficile |
| **Riscrivere l'Adaptee** | Interfaccia ideale | Impossibile su librerie di terze parti; rischio regressioni |
| **Modificare il Client** | Nessun layer extra | Accoppiamento diretto al vendor; modifica a catena se cambia vendor |
| **Façade** | Semplifica l'interfaccia | Non traduce interfacce incompatibili — usa l'interfaccia esistente |

---

## Best practice

1. **Preferire Object Adapter a Class Adapter:** la composizione è più flessibile dell'ereditarietà e funziona in Java/C# dove non c'è ereditarietà multipla.
2. **Mantenere l'Adapter sottile:** l'Adapter deve solo tradurre, non aggiungere logica di business.
3. **Usare Adapter per librerie di terze parti, non per il proprio codice:** se il tuo codice ha interfacce incompatibili, il problema è di design — correggilo alla fonte.
4. **Documentare la traduzione:** commenta cosa viene mappato e perché (es. "da euro a centesimi").
5. **Testare l'Adapter con integration test:** unit test sul Adapter verificano la traduzione; integration test verificano che l'Adaptee risponda correttamente.

---

## Anti-pattern e errori comuni

1. **Adapter con logica di business:** l'Adapter inizia come traduttore e accumula logica dominio — diventa un God Object.
2. **Catene di Adapter:** Adapter1 → Adapter2 → Adapter3 → Adaptee. Ogni layer aggiunge complessità.
3. **Dimenticare di mappare errori/eccezioni:** l'Adaptee lancia `StripeException`; il Client si aspetta `PaymentException`. L'Adapter deve tradurre anche le eccezioni.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 139–150
- *Head First Design Patterns* — cap. 7
- `java.io.InputStreamReader` — Object Adapter (InputStream → Reader) nel JDK

---

## Riepilogo

- Adapter traduce l'interfaccia di una classe in quella attesa dal client
- Partecipanti: Target (attesa), Adaptee (esistente), Adapter (traduttore), Client
- Object Adapter (composizione) è la variante preferita in Java/C#
- Fondamentale per l'integrazione con librerie di terze parti e sistemi legacy
- L'Adapter deve essere sottile: solo traduzione, zero logica di business

---

## Domande di verifica

1. Qual è la differenza tra Object Adapter e Class Adapter?
2. Quando è preferibile usare Adapter invece di riscrivere l'Adaptee?
3. **(Scelta multipla)** `java.io.InputStreamReader` è un esempio di:
   - a) Decorator
   - b) Proxy
   - c) Adapter ✓
   - d) Bridge
4. Implementa lo scheletro di un Adapter che converte una libreria di SMS con metodo `sendSms(to, from, text)` nell'interfaccia `MessageService.send(recipientId, message)` usata dal tuo sistema.

<details>
<summary>Risposte attese</summary>

1. Object Adapter usa la composizione (tiene un riferimento all'Adaptee come campo); può adattare anche sottoclassi di Adaptee. Class Adapter usa l'ereditarietà multipla (eredita da Adaptee e implementa Target); disponibile solo in linguaggi con ereditarietà multipla (C++). In Java/C# si usa quasi sempre Object Adapter.
2. Quando l'Adaptee è una libreria di terze parti (non modificabile), quando è un sistema legacy documentato e stabile, quando la riscrittura comporterebbe regressioni non gestibili, o quando la coesistenza temporanea durante la migrazione è necessaria.
3. c)
4. `public class SmsAdapter implements MessageService { private final SmsLibrary sms; private final String senderNumber; public SmsAdapter(SmsLibrary sms, String senderNumber) { this.sms = sms; this.senderNumber = senderNumber; } @Override public void send(String recipientId, String message) { String phoneNumber = lookupPhoneNumber(recipientId); sms.sendSms(phoneNumber, senderNumber, message); } }`.

</details>
