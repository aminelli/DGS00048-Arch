# Builder

← [Abstract Factory](03_abstract-factory.md) | [Prototype →](05_prototype.md)

---

## Introduzione e motivazioni

**Scopo:** Separare la costruzione di un oggetto complesso dalla sua rappresentazione, in modo che lo stesso processo di costruzione possa creare rappresentazioni diverse.

**Problema risolto:** Quando un oggetto richiede molti parametri opzionali, l'approccio dei costruttori telescopici (overloading con N costruttori per N combinazioni di parametri) diventa ingestibile. Il Builder risolve questo problema fornendo un'API fluente per costruire l'oggetto passo-passo.

**Detto anche:** Fluent Builder (nella variante moderna).

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Builder** | Interfaccia che dichiara i passi di costruzione del prodotto |
| **ConcreteBuilder** | Implementa i passi; tiene traccia del prodotto in costruzione |
| **Director** | (Opzionale) Definisce l'ordine in cui chiamare i passi del builder |
| **Product** | L'oggetto complesso risultante dalla costruzione |

---

## Come funziona

```mermaid
sequenceDiagram
    actor Client
    participant Director
    participant Builder as ConcreteBuilder
    participant Product

    Client->>Director: construct(builder)
    Director->>Builder: buildPartA()
    Director->>Builder: buildPartB()
    Director->>Builder: buildPartC()
    Director-->>Client: (ritorna il controllo)
    Client->>Builder: build()
    Builder-->>Client: Product (oggetto completato)
```

---

## Esempi di codice

### Scenario: costruzione di una richiesta HTTP (Java)

```java
// Product: oggetto immutabile con molti campi opzionali
public final class HttpRequest {
    // campi obbligatori
    private final String method;
    private final String url;
    // campi opzionali
    private final Map<String, String> headers;
    private final String body;
    private final int timeoutMs;
    private final boolean followRedirects;
    private final String authToken;

    // Costruttore privato: accessibile solo tramite il Builder
    private HttpRequest(Builder builder) {
        this.method          = builder.method;
        this.url             = builder.url;
        this.headers         = Collections.unmodifiableMap(builder.headers);
        this.body            = builder.body;
        this.timeoutMs       = builder.timeoutMs;
        this.followRedirects = builder.followRedirects;
        this.authToken       = builder.authToken;
    }

    public String getMethod()        { return method; }
    public String getUrl()           { return url; }
    public Map<String, String> getHeaders() { return headers; }
    public String getBody()          { return body; }
    public int getTimeoutMs()        { return timeoutMs; }
    public boolean isFollowRedirects(){ return followRedirects; }
    public String getAuthToken()     { return authToken; }

    @Override
    public String toString() {
        return String.format("%s %s [timeout=%dms, auth=%s]",
            method, url, timeoutMs, authToken != null ? "yes" : "no");
    }

    // *** Inner Builder: lo Static Nested Builder di Bloch (Effective Java Item 2) ***
    public static class Builder {
        // Campi obbligatori
        private final String method;
        private final String url;

        // Campi opzionali con valori di default
        private Map<String, String> headers = new HashMap<>();
        private String body         = null;
        private int    timeoutMs    = 30_000;  // default 30 secondi
        private boolean followRedirects = true;
        private String authToken    = null;

        // Il costruttore del Builder richiede solo i campi obbligatori
        public Builder(String method, String url) {
            if (method == null || method.isBlank())
                throw new IllegalArgumentException("method non può essere nullo");
            if (url == null || url.isBlank())
                throw new IllegalArgumentException("url non può essere nullo");
            this.method = method.toUpperCase();
            this.url    = url;
        }

        // Ogni setter restituisce this per il chaining fluente
        public Builder header(String name, String value) {
            this.headers.put(name, value);
            return this;
        }

        public Builder body(String body) {
            this.body = body;
            return this;
        }

        public Builder timeoutMs(int timeoutMs) {
            if (timeoutMs <= 0)
                throw new IllegalArgumentException("timeout deve essere > 0");
            this.timeoutMs = timeoutMs;
            return this;
        }

        public Builder noFollowRedirects() {
            this.followRedirects = false;
            return this;
        }

        public Builder bearerAuth(String token) {
            this.authToken = token;
            return this;
        }

        // Costruisce il Product — unico punto di validazione finale
        public HttpRequest build() {
            if ("POST".equals(method) || "PUT".equals(method)) {
                // validazione semantica: POST/PUT richiedono un body
                if (body == null || body.isBlank())
                    throw new IllegalStateException("POST/PUT richiede un body");
            }
            return new HttpRequest(this);  // Product immutabile
        }
    }
}

// Uso del Builder (API fluente — leggibile come prosa)
public class ApiClient {
    public void fetchUserProfile(String userId, String jwtToken) {
        HttpRequest request = new HttpRequest.Builder("GET", "https://api.example.com/users/" + userId)
            .header("Accept", "application/json")
            .header("X-Request-Id", UUID.randomUUID().toString())
            .bearerAuth(jwtToken)
            .timeoutMs(5_000)
            .build();

        System.out.println("Esecuzione: " + request);
    }

    public void createUser(User user, String jwtToken) {
        HttpRequest request = new HttpRequest.Builder("POST", "https://api.example.com/users")
            .header("Content-Type", "application/json")
            .bearerAuth(jwtToken)
            .body("{\"name\":\"" + user.getName() + "\"}")
            .timeoutMs(10_000)
            .noFollowRedirects()
            .build();

        System.out.println("Esecuzione: " + request);
    }
}
```

### Director pattern (C#) — costruzione guidata

```csharp
// Product
public record Pizza(string Size, string Crust, List<string> Toppings, bool ExtraCheese);

// Builder interface
public interface IPizzaBuilder
{
    IPizzaBuilder SetSize(string size);
    IPizzaBuilder SetCrust(string crust);
    IPizzaBuilder AddTopping(string topping);
    IPizzaBuilder WithExtraCheese(bool extra = true);
    Pizza Build();
}

// ConcreteBuilder
public class PizzaBuilder : IPizzaBuilder
{
    private string _size     = "medium";
    private string _crust    = "thin";
    private readonly List<string> _toppings = new();
    private bool _extraCheese = false;

    public IPizzaBuilder SetSize(string size)       { _size = size; return this; }
    public IPizzaBuilder SetCrust(string crust)     { _crust = crust; return this; }
    public IPizzaBuilder AddTopping(string topping) { _toppings.Add(topping); return this; }
    public IPizzaBuilder WithExtraCheese(bool extra){ _extraCheese = extra; return this; }
    public Pizza Build() => new Pizza(_size, _crust, [.._toppings], _extraCheese);
}

// Director: incapsula ricette predefinite
public class PizzaDirector
{
    private readonly IPizzaBuilder _builder;
    public PizzaDirector(IPizzaBuilder builder) => _builder = builder;

    // Ricetta "Margherita classica"
    public Pizza BuildMargherita() =>
        _builder.SetSize("large").SetCrust("thin")
                .AddTopping("mozzarella").AddTopping("pomodoro")
                .Build();

    // Ricetta "Quattro Formaggi"
    public Pizza BuildQuattroFormaggi() =>
        _builder.SetSize("large").SetCrust("thick")
                .AddTopping("mozzarella").AddTopping("gorgonzola")
                .AddTopping("parmigiano").AddTopping("fontina")
                .WithExtraCheese()
                .Build();
}

// Uso
var director = new PizzaDirector(new PizzaBuilder());
var pizza1 = director.BuildMargherita();
// oppure costruzione custom senza Director:
var pizza2 = new PizzaBuilder()
    .SetSize("small").SetCrust("gluten-free")
    .AddTopping("funghi").Build();
```

---

## Caso d'uso reale

**Contesto:** `java.lang.ProcessBuilder` (JDK standard).  
Il costruttore di processi del JDK è un classico Builder: si impostano command, directory, environment variables, redirect degli stream di I/O, e alla fine si chiama `start()` (equivalente di `build()`). Il `Process` risultante è l'oggetto complesso costruito. Senza Builder, il costruttore di `Process` avrebbe dovuto gestire tutte le combinazioni di quei parametri opzionali.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Builder** | API leggibile; oggetto immutabile; validazione nel `build()`; step opzionali | Boilerplate (classi builder separate); non adatto a oggetti semplici |
| **Telescoping Constructor** | Nessun boilerplate | Illeggibile con >4 parametri; errori difficili da scovare (parametri scambiati) |
| **JavaBeans (setter)** | Semplice | Oggetto mutabile; stato inconsistente finché non completato |
| **Named Parameters (Kotlin/C#)** | Zero boilerplate; compile-time safe | Non disponibile in Java; non garantisce invarianti |

---

## Best practice

1. **Rendere il Product immutabile:** il costruttore del Product è privato, l'oggetto non ha setter — solo getter.
2. **Validare le invarianti nel `build()`**, non nei singoli setter: è il momento in cui si ha la visione completa dei parametri impostati.
3. **Dichiarare campi obbligatori nel costruttore del Builder**, non come setter: questo porta a errori a compile-time invece che a runtime.
4. **Usare il Director solo se ci sono configurazioni ricorrenti "standard":** evitarlo se le combinazioni sono tutte custom.
5. **Considerare record + static factory method per oggetti con pochi campi opzionali:** Builder ha un costo di boilerplate che si giustifica solo oltre un certo numero di parametri (generalmente ≥ 4).

---

## Anti-pattern e errori comuni

1. **Builder mutabile:** il Product risultante ha setter pubblici. Annulla i vantaggi principali del pattern.
2. **Validazione distribuita tra setter e build():** rende la validazione incoerente e difficile da capire.
3. **Builder usato per oggetti semplici con 2-3 parametri:** overkill; crea boilerplate inutile.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 97–106
- *Effective Java* (3ª ed.) — Joshua Bloch, Item 2: "Consider a builder when faced with many constructor parameters"
- `java.lang.ProcessBuilder`, `java.net.http.HttpRequest` — esempi reali JDK 11+

---

## Riepilogo

- Builder separa la costruzione step-by-step di oggetti complessi dalla loro rappresentazione
- L'API fluente (`method().method().method().build()`) è leggibile e sicura
- Il Product è tipicamente immutabile, costruito solo al `build()` finale
- Il Director è opzionale: utile per ricette predefinite, non per costruzioni custom
- Giustificato per oggetti con ≥ 4 parametri, soprattutto se molti sono opzionali

---

## Domande di verifica

1. Perché il costruttore del Product è privato nel pattern Builder?
2. Qual è il ruolo del Director e quando è opzionale?
3. **(Scelta multipla)** `new HttpRequest.Builder("GET", url).header("Accept","json").timeoutMs(5000).build()` è un esempio di:
   - a) Factory Method
   - b) Prototype
   - c) Builder con API fluente ✓
   - d) Abstract Factory
4. Elenca le differenze tra Builder e il pattern Telescoping Constructor per la gestione di oggetti con molti parametri.

<details>
<summary>Risposte attese</summary>

1. Per garantire che il Product sia costruito *solo* attraverso il Builder, evitando la creazione di istanze parzialmente inizializzate. Il costruttore privato + Builder = oggetto sempre in stato valido e coerente.
2. Il Director definisce l'ordine e la combinazione dei passi del Builder per ricette predefinite (es. "Margherita", "sessione HTTP standard"). È opzionale quando il chiamante costruisce configurazioni custom direttamente sul Builder.
3. c)
4. Telescoping: N costruttori per N combinazioni di parametri opzionali; difficile da leggere; ordine dei parametri causa bug silenti; non scala. Builder: un solo metodo `build()`; ogni parametro ha un nome esplicito nel setter; aggiungere un parametro non rompe nulla; validazione centralizzata; oggetto immutabile. Svantaggio Builder: più boilerplate.

</details>
