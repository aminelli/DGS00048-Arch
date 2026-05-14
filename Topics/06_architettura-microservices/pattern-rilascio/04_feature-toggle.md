# Feature Toggle

← [Canary Release](./03_canary-release.md) | [Pattern Progettazione — Introduzione →](../pattern-progettazione/01_introduzione.md)

---

## Introduzione e motivazioni

Il **Feature Toggle** (o Feature Flag) è una tecnica che permette di **separare il deploy dal rilascio**: il codice di una nuova feature è in produzione ma disabilitato per default. L'attivazione avviene tramite configurazione, senza un nuovo deploy. Questo consente: deploy continuato senza blocchi (il codice incompiuto è dietro un toggle disabilitato), A/B testing, rollout graduale per specifici utenti o regioni.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Feature Toggle** | Flag on/off che abilita/disabilita una feature a runtime |
| **Release Toggle** | Toggle temporaneo per gestire il rilascio progressivo |
| **Experiment Toggle** | Toggle per A/B testing — A riceve la feature, B no |
| **Ops Toggle** | Toggle per disabilitare feature in caso di problemi operativi |
| **Toggle Point** | Punto nel codice dove si valuta il toggle |
| **Toggle Router** | Componente che valuta quale valore ha un toggle per un utente |

---

## Come funziona

```mermaid
flowchart LR
    subgraph Richiesta utente
        U[User X\nuserId=12345]
    end

    subgraph Toggle Router
        TR{Toggle\nRouter}
        TC[Toggle Config\nDB / Config Service]
        TR --> TC
    end

    subgraph Feature
        F_ON[🟢 New Checkout\nFlow v2]
        F_OFF[🔴 Old Checkout\nFlow v1]
    end

    U --> TR
    TR -->|userId in beta_group\nOR userId % 10 == 0| F_ON
    TR -->|tutti gli altri| F_OFF
```

---

## Esempi di codice

```java
// *** Feature Toggle Service — valutazione dei toggle ***

// MODELLO del toggle (configurazione in DB/Redis)
public record FeatureToggle(
    String   toggleId,      // "new-checkout-flow"
    boolean  globalEnabled, // true = abilitato per tutti
    Set<String> userIds,    // lista utenti specifici abilitati
    int      percentage,    // 0-100: percentuale di utenti
    Map<String, Boolean> regions   // per regione geografica
) {}

// SERVIZIO di valutazione toggle
@Service
public class FeatureToggleService {

    private final FeatureToggleRepository repository;

    // Valuta se un toggle è attivo per un utente specifico
    public boolean isEnabled(String toggleId, String userId) {
        FeatureToggle toggle = repository.findById(toggleId)
            .orElseThrow(() -> new ToggleNotFoundException(toggleId));

        // 1. Toggle disabilitato globalmente → sempre OFF
        if (!toggle.globalEnabled()) return false;

        // 2. Utente specificamente in lista → sempre ON
        if (toggle.userIds().contains(userId)) return true;

        // 3. Percentuale: hash deterministico dell'userId
        //    lo stesso utente vede sempre la stessa esperienza
        int userHash = Math.abs(userId.hashCode()) % 100;
        return userHash < toggle.percentage();
    }

    // Versione senza userId (toggle globale on/off)
    public boolean isEnabled(String toggleId) {
        return repository.findById(toggleId)
            .map(FeatureToggle::globalEnabled)
            .orElse(false);
    }
}

// *** ANNOTATION-BASED FEATURE FLAG ***

// Annotation personalizzata per i metodi
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface FeatureFlag {
    String value();       // toggleId
    String fallback() default "";  // metodo fallback se toggle OFF
}

// AOP Aspect che interpreta l'annotation
@Aspect
@Component
public class FeatureFlagAspect {

    @Autowired private FeatureToggleService toggleService;

    @Around("@annotation(featureFlag)")
    public Object aroundFeatureFlag(ProceedingJoinPoint pjp,
                                    FeatureFlag featureFlag) throws Throwable {
        // Estrae lo userId dal SecurityContext (o dal parametro del metodo)
        String userId = SecurityContextHolder.getContext()
            .getAuthentication().getName();

        if (toggleService.isEnabled(featureFlag.value(), userId)) {
            return pjp.proceed();  // esegue il metodo annotato (feature nuova)
        } else {
            // Se c'è un metodo fallback definito, lo invoca per reflection
            if (!featureFlag.fallback().isEmpty()) {
                Method fallbackMethod = pjp.getTarget().getClass()
                    .getMethod(featureFlag.fallback());
                return fallbackMethod.invoke(pjp.getTarget());
            }
            return null;
        }
    }
}

// *** USO DELL'ANNOTATION nel controller ***
@RestController
public class CheckoutController {

    // Nuovo flusso di checkout (v2) — abilitato solo per il 10% degli utenti
    @PostMapping("/checkout")
    @FeatureFlag(value = "new-checkout-flow", fallback = "legacyCheckout")
    public ResponseEntity<CheckoutResponse> newCheckout(
            @RequestBody CheckoutRequest request) {
        // Implementazione nuovo flusso con pagamenti dinamici
        return checkoutV2Service.process(request);
    }

    // Vecchio flusso — fallback quando il toggle è OFF
    public ResponseEntity<CheckoutResponse> legacyCheckout(
            @RequestBody CheckoutRequest request) {
        return checkoutV1Service.process(request);
    }
}

// *** PULIZIA dei toggle scaduti — tecnica igiene dei toggle ***
@Scheduled(cron = "0 0 0 * * MON")   // ogni lunedì mezzanotte
public class ToggleCleanupJob {

    public void cleanupExpiredToggles() {
        List<FeatureToggle> toRemove = repository.findAll().stream()
            .filter(t -> t.globalEnabled() && t.percentage() == 100)  // toggle al 100%
            .filter(t -> t.createdAt().isBefore(Instant.now().minus(30, DAYS)))
            .toList();

        // Segnala al team i toggle che possono essere rimossi dal codice
        toRemove.forEach(toggle ->
            jiraClient.createTicket(
                "Rimuovi Feature Toggle: " + toggle.toggleId(),
                "Toggle al 100% da 30+ giorni — rimuovere il toggle point dal codice"
            )
        );
    }
}
```

---

## Caso d'uso reale

**Contesto:** Facebook — Feature Flags per il News Feed.  
Facebook sviluppa tutte le nuove feature del News Feed dietro feature flags (il loro sistema si chiama Gatekeeper). Un ingegnere può fare commit e push del codice con la nuova feature disabilitata per default. Le feature vengono attivate inizialmente per gli ingegneri del team, poi per il 10% degli utenti interni Facebook, poi per l'1% degli utenti reali, ecc. Questo ha permesso a Facebook di passare al **continuous deployment** — nessun "release day", il codice è sempre in produzione. La disciplina nell'eliminare i toggle scaduti è critica: Facebook ha team dedicati al cleanup dei toggle obsoleti.

---

## Confronto tipi di Toggle

| Tipo | Scopo | Durata | Esempio |
|------|-------|--------|---------|
| **Release Toggle** | Rilascio progressivo | Settimane | `new-checkout-v2` |
| **Experiment Toggle** | A/B testing | Settimane–Mesi | `recommendation-algo-v3` |
| **Ops Toggle** | Circuit breaker operativo | Ore–Giorni | `disable-recommendation-svc` |
| **Permission Toggle** | Feature per ruolo/piano | Permanente | `premium-analytics-dashboard` |

---

## Best practice

1. **Nomi descrittivi** — `new-checkout-flow` non `FLAG_42`; il nome deve essere self-documenting.
2. **TTL (Time-To-Live) esplicito** — ogni toggle ha una data di scadenza configurata; allarme se non viene rimosso.
3. **Toggle al 100% → rimuovere il codice** — un toggle al 100% da 30 giorni è debito tecnico: rimuoverlo dal codice è obbligatorio.
4. **Hashing deterministico per l'utente** — lo stesso utente vede sempre la stessa versione; non cambiare esperienza a metà sessione.
5. **Audit log** — ogni cambio di toggle deve essere tracciato: chi ha cambiato, quando, da quale valore a quale valore.

---

## Anti-pattern e errori comuni

1. **Toggle accumulation:** aggiungere toggle senza mai rimuoverli → codice pieno di rami `if (featureEnabled)` non mantenibili (Pete Hodgson chiama questo "toggle debt").
2. **Toggle interazione:** due toggle interdipendenti che non sono documentati → combinazioni di stati inaspettate (4 toggle = 16 combinazioni possibili).
3. **Toggle senza test:** non testare entrambi i percorsi (toggle ON e toggle OFF) → bug nel percorso non testato emerge in produzione.

---

## Riferimenti

- Pete Hodgson, "Feature Toggles (aka Feature Flags)" — martinfowler.com
- *Continuous Delivery* — Humble & Farley, Addison-Wesley 2010
- LaunchDarkly documentation — docs.launchdarkly.com
- Unleash — open-source feature management

---

## Riepilogo

- Feature Toggle: separare il deploy dal rilascio — il codice è in produzione ma disabilitato
- Quattro tipi principali: Release, Experiment, Ops, Permission Toggle
- Hashing deterministico per consistenza dell'esperienza utente
- Il "toggle debt" è il principale rischio — discipline di cleanup obbligatoria
- Audit log per tracciabilità delle modifiche ai toggle

---

## Domande di verifica

1. Qual è la differenza fondamentale tra Feature Toggle e Canary Release?
2. Perché è importante usare un hash deterministico dell'userId per valutare i toggle, invece di un numero casuale?
3. **(Scelta multipla)** Un toggle che viene mantenuto permanentemente per distinguere le funzionalità tra piano Free e Premium si chiama:
   - a) Release Toggle
   - b) Experiment Toggle
   - c) Ops Toggle
   - d) Permission Toggle ✓
4. Il tuo sistema ha accumulato 47 feature toggle nel corso di 2 anni. Progetta una strategia di cleanup.

<details>
<summary>Risposte attese</summary>

1. La differenza fondamentale: **Canary Release** è una strategia di **deployment** — si mantengono due versioni del servizio in produzione contemporaneamente (v1 e v2) e si instrada il traffico verso l'una o l'altra a livello infrastrutturale (Load Balancer, Service Mesh). Il codice della v1 e della v2 è separato fisicamente. **Feature Toggle** è una strategia di **codice** — c'è un solo deployment, una sola versione del codice in produzione, ma il comportamento cambia in base alla configurazione del toggle. I due pattern sono complementari e spesso usati insieme: si fa il Canary Release del codice con il toggle, e poi si attiva il toggle progressivamente.
2. L'hashing deterministico è fondamentale per la **consistenza dell'esperienza utente**: (1) senza determinismo, lo stesso utente potrebbe vedere la versione A a una visita e la versione B alla visita successiva → esperienza incoerente, confusione, possibile corruzione dei dati; (2) con hashing (`userId.hashCode() % 100 < percentage`), lo stesso utente vede sempre la stessa versione per tutto il periodo del test; (3) questo è fondamentale per l'A/B testing — l'utente deve essere nel gruppo A o nel gruppo B per l'intera durata del test, altrimenti i dati statistici sono invalidi; (4) il cambio di percentuale (es. da 10% a 20%) deve essere gestito con attenzione — aggiungere nuovi utenti alla coorte, non spostare utenti già assegnati.
3. d)
4. Strategia di cleanup per 47 toggle: **FASE 1 — Inventario e classificazione (1 settimana):** creare un registro di tutti i 47 toggle con: tipo (Release/Experiment/Ops/Permission), data di creazione, stato attuale (percentuale/enabled), team owner, data di ultima modifica. **FASE 2 — Identificazione candidati alla rimozione (1 settimana):** (1) Toggle Release al 100% da > 30 giorni → candidati immediati al cleanup (probabilmente 15-20 toggle su 47); (2) Toggle Experiment scaduti (esperimento già concluso) → candidati; (3) Toggle Ops non usati da mesi → candidati. **FASE 3 — Rimozione graduale:** per ogni toggle candidato: (a) notificare il team owner; (b) creare ticket Jira con label "toggle-cleanup"; (c) rimuovere il codice del percorso "toggle OFF" e poi il toggle stesso; (d) test CI/CD per verificare che il percorso rimasto funzioni correttamente. **FASE 4 — Prevenzione (processo ongoing):** ogni nuovo toggle DEVE avere: nome descrittivo, owner esplicito, TTL (data di scadenza), ticket di cleanup già creato. Automated check settimanale che segnala toggle scaduti.

</details>
