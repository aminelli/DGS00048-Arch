# Chain of Responsibility

← [Introduzione](01_introduzione.md) | [Command →](03_command.md)

---

## Introduzione e motivazioni

**Scopo:** Evitare di accoppiare il mittente di una richiesta al suo destinatario, dando a più oggetti la possibilità di gestirla. I potenziali handler vengono concatenati e la richiesta scorre lungo la catena finché un handler la gestisce.

**Problema risolto:** Il client non sa a priori quale handler deve gestire la richiesta. Hardcodare la logica di smistamento nel client viola SRP e OCP. Con Chain of Responsibility, il client invia la richiesta al primo handler e non si preoccupa del routing.

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Handler** | Interfaccia per gestire le richieste + riferimento al successore |
| **ConcreteHandler** | Gestisce le richieste di propria competenza; delega il resto al successore |
| **Client** | Invia la richiesta al primo handler della catena |

---

## Come funziona

```mermaid
sequenceDiagram
    participant Client
    participant H1 as AuthHandler
    participant H2 as RateLimitHandler
    participant H3 as LoggingHandler
    participant H4 as BusinessHandler

    Client->>H1: handle(request)
    H1->>H1: verifica token JWT
    H1->>H2: handle(request)
    H2->>H2: verifica rate limit
    H2->>H3: handle(request)
    H3->>H3: logga richiesta
    H3->>H4: handle(request)
    H4->>H4: esegue logica di business
    H4-->>Client: response
```

---

## Esempi di codice

### HTTP middleware pipeline (Java)

```java
// Richiesta che scorre attraverso la catena
public class HttpRequest {
    private final String method;
    private final String path;
    private final String token;
    private final Map<String, String> headers;

    public HttpRequest(String method, String path, String token) {
        this.method  = method;
        this.path    = path;
        this.token   = token;
        this.headers = new HashMap<>();
    }

    public String getToken()  { return token; }
    public String getPath()   { return path; }
    public String getMethod() { return method; }
}

// Handler base: definisce la catena e il contratto
public abstract class Middleware {
    private Middleware next;

    // Fluent API per costruire la catena
    public Middleware linkWith(Middleware next) {
        this.next = next;
        return next;  // restituisce next per consentire il chaining fluente
    }

    // Template Method: logica di base della catena
    protected boolean passToNext(HttpRequest request) {
        if (next != null) {
            return next.handle(request);
        }
        // Fine catena senza handler esplicito — richiesta accettata di default
        return true;
    }

    public abstract boolean handle(HttpRequest request);
}

// Handler 1: verifica autenticazione JWT
public class AuthMiddleware extends Middleware {
    private final Set<String> validTokens = Set.of("token-alice", "token-bob");

    @Override
    public boolean handle(HttpRequest request) {
        System.out.println("[AUTH] Verifica token: " + request.getToken());
        if (!validTokens.contains(request.getToken())) {
            System.out.println("[AUTH] Token non valido — richiesta rifiutata");
            return false;  // interrompe la catena
        }
        System.out.println("[AUTH] Token valido — passo al successivo");
        return passToNext(request);  // delega al prossimo handler
    }
}

// Handler 2: rate limiting per IP/utente
public class RateLimitMiddleware extends Middleware {
    private final Map<String, Integer> callCount = new HashMap<>();
    private final int maxCallsPerMinute;

    public RateLimitMiddleware(int maxCallsPerMinute) {
        this.maxCallsPerMinute = maxCallsPerMinute;
    }

    @Override
    public boolean handle(HttpRequest request) {
        int count = callCount.merge(request.getToken(), 1, Integer::sum);
        System.out.printf("[RATE] Token %s: %d chiamate (max %d)%n",
            request.getToken(), count, maxCallsPerMinute);
        if (count > maxCallsPerMinute) {
            System.out.println("[RATE] Rate limit superato — richiesta rifiutata");
            return false;
        }
        return passToNext(request);
    }
}

// Handler 3: logging delle richieste
public class LoggingMiddleware extends Middleware {
    @Override
    public boolean handle(HttpRequest request) {
        System.out.printf("[LOG] %s %s%n", request.getMethod(), request.getPath());
        boolean result = passToNext(request);
        System.out.printf("[LOG] Risultato: %s%n", result ? "OK" : "RIFIUTATO");
        return result;
    }
}

// Handler 4: handler finale di business
public class BusinessHandler extends Middleware {
    @Override
    public boolean handle(HttpRequest request) {
        System.out.printf("[BUSINESS] Elaborazione %s %s%n",
            request.getMethod(), request.getPath());
        return true;
    }
}

// Composizione della catena nel client
public class ApiServer {
    private final Middleware pipeline;

    public ApiServer() {
        // Costruzione della catena: Auth → RateLimit → Logging → Business
        Middleware auth      = new AuthMiddleware();
        Middleware rateLimit = new RateLimitMiddleware(3);
        Middleware logging   = new LoggingMiddleware();
        Middleware business  = new BusinessHandler();

        // Fluent chaining
        auth.linkWith(rateLimit).linkWith(logging).linkWith(business);
        this.pipeline = auth;
    }

    public boolean handleRequest(HttpRequest request) {
        return pipeline.handle(request);
    }

    public static void main(String[] args) {
        ApiServer server = new ApiServer();

        // Richiesta valida
        server.handleRequest(new HttpRequest("GET", "/api/orders", "token-alice"));

        System.out.println("---");

        // Token non valido: si ferma al primo handler
        server.handleRequest(new HttpRequest("POST", "/api/orders", "token-hacker"));
    }
}
```

---

## Caso d'uso reale

**Contesto:** Java Servlet Filter Chain.  
In Java EE / Jakarta EE, i `Filter` formano esattamente una Chain of Responsibility. `FilterChain.doFilter(request, response)` è l'equivalente di `passToNext()`. Ogni filter può: (1) pre-processare la request, (2) chiamare `chain.doFilter()` per passare al prossimo, (3) post-processare la response. Spring Security implementa l'autenticazione e autorizzazione HTTP come una catena di `SecurityFilterChain` — ogni `Filter` gestisce un aspetto: CSRF, CORS, autenticazione JWT, autorizzazione.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Chain of Responsibility** | Ordine configurabile; handler intercambiabili; OCP | Debug difficile se la catena è lunga; una richiesta potrebbe non essere gestita |
| **if/else annidato** | Semplice | Non scalabile; viola OCP e SRP |
| **Command + Dispatcher** | Routing esplicito | Richiede conoscenza del destinatario nel dispatcher |
| **Observer** | Broadcast a tutti | Tutti gli observer ricevono — non si "ferma" alla prima corrispondenza |

---

## Best practice

1. **Definire un handler di default** alla fine della catena per le richieste non gestite.
2. **Evitare catene troppo lunghe** (> 10 handler): aumentano la latenza e rendono il debug difficile.
3. **Rendere la costruzione della catena configurabile** (es. da file di configurazione) per modificarla senza ricompilare.
4. **Loggare l'ID della richiesta** in ogni handler per il tracing.
5. **Non modificare la richiesta nei handler intermedi** a meno che non sia esplicito nel contratto.

---

## Anti-pattern e errori comuni

1. **Catena interrotta silenziosamente:** un handler non chiama `passToNext()` e non gestisce la richiesta — la richiesta svanisce senza risposta.
2. **Handler che modifica la richiesta per handler successivi:** crea dipendenze implicite tra handler.
3. **Catena ciclica:** un handler reindirizza al predecessore, causando loop infinito.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 223–232
- Jakarta EE — `javax.servlet.Filter` e `FilterChain`
- Spring Security — `SecurityFilterChain`

---

## Riepilogo

- Chain of Responsibility passa la richiesta lungo una catena di handler finché una viene gestita
- Disaccoppia mittente e destinatario — il client non sa chi gestirà
- Ogni handler decide: gestisce o delega al successore
- Java Servlet Filter Chain è il caso d'uso reale più diffuso
- Attenzione: richieste non gestite e catene troppo lunghe

---

## Domande di verifica

1. Qual è la differenza tra Chain of Responsibility e Observer?
2. Come garantiresti che ogni richiesta venga sempre gestita?
3. **(Scelta multipla)** `FilterChain.doFilter()` in Java EE è un esempio di:
   - a) Command
   - b) Chain of Responsibility ✓
   - c) Proxy
   - d) Decorator
4. Progetta una catena di validazione per un form di registrazione (nome, email, password) con almeno 3 handler.

<details>
<summary>Risposte attese</summary>

1. In Chain of Responsibility, la richiesta scorre finché *un solo* handler la gestisce (o nessuno). In Observer, la notifica va a *tutti* gli observer registrati. CoR è selettivo e ordinato; Observer è broadcast.
2. Aggiungere un handler di default alla fine della catena (es. `DefaultHandler`) che gestisce qualsiasi richiesta non catturata dagli handler precedenti, loggando un warning o restituendo un errore appropriato.
3. b)
4. Catena: `NameValidationHandler` (lunghezza 2-50, solo lettere) → `EmailValidationHandler` (regex RFC 5322, unicità) → `PasswordStrengthHandler` (minimo 8 char, maiuscola, numero, simbolo) → `DefaultRejectHandler` (se nessuno ha accettato, rifiuta). Ogni handler chiama `passToNext` solo se la propria validazione passa.

</details>
