# Blue-Green Deployment

← [Introduzione Rilascio](./01_introduzione.md) | [Canary Release →](./03_canary-release.md)

---

## Introduzione e motivazioni

Il **Blue-Green Deployment** è un pattern di rilascio in cui si mantengono **due ambienti di produzione identici** (Blue e Green). In ogni momento uno è attivo (serve il traffico) e l'altro è idle (staging). Per un rilascio, si deploya sulla versione idle, si testa, e poi si fa lo **switch istantaneo** del traffico. Il rollback è immediato: basta redirigere il traffico all'ambiente precedente.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Blue** | Ambiente attivo corrente (v1) |
| **Green** | Nuovo ambiente (v2) — deployato e testato |
| **Switch** | Reindirizzamento istantaneo del traffico da Blue a Green |
| **Cutover** | Momento dello switch — zero downtime |
| **Smoke Test** | Test rapido su Green prima dello switch |
| **Rollback** | Switch inverso — da Green a Blue |

---

## Come funziona

```mermaid
sequenceDiagram
    participant LB as Load Balancer
    participant B as Blue (v1 - attivo)
    participant G as Green (v2 - idle)
    participant QA as QA Pipeline

    Note over B,G: Stato iniziale: Blue attivo, Green idle
    LB->>B: 100% traffico produzione

    Note over G: FASE 1: Deploy v2 su Green
    QA->>G: Deploy v2
    QA->>G: Smoke test + integration test
    G-->>QA: ✅ Test passati

    Note over LB: FASE 2: Switch istantaneo
    LB->>G: 100% traffico produzione
    Note over B: Blue diventa idle (standby per rollback)

    Note over B,G: In caso di errore: rollback immediato
    LB->>B: Rollback — 100% torna a Blue
```

---

## Esempi di codice

```java
// *** Blue-Green con Kubernetes — deploy e switch ***

// DEPLOYMENT Blue (v1 — attivo)
/*
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service-blue
  labels:
    app: order-service
    version: blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: order-service
      version: blue
  template:
    metadata:
      labels:
        app: order-service
        version: blue
    spec:
      containers:
      - name: order-service
        image: order-service:1.4.2    ← versione corrente
        ports:
        - containerPort: 8080
*/

// DEPLOYMENT Green (v2 — nuovo)
/*
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service-green
  labels:
    app: order-service
    version: green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: order-service
      version: green
  template:
    metadata:
      labels:
        app: order-service
        version: green
    spec:
      containers:
      - name: order-service
        image: order-service:1.5.0    ← nuova versione
        ports:
        - containerPort: 8080
*/

// SERVICE — punta inizialmente a Blue
/*
apiVersion: v1
kind: Service
metadata:
  name: order-service
spec:
  selector:
    app: order-service
    version: blue   ← cambiare a "green" per lo switch
  ports:
  - port: 80
    targetPort: 8080
*/

// SCRIPT DI SWITCH (automazione CI/CD)
public class BlueGreenSwitchScript {

    public void switchToGreen() throws Exception {
        // Step 1: verifica che Green sia healthy
        boolean greenHealthy = healthCheckService.checkHealth("order-service-green");
        if (!greenHealthy) {
            throw new DeploymentException("Green environment is not healthy — aborting switch");
        }

        // Step 2: esegui smoke test su Green prima dello switch
        boolean smokeTestsPassed = smokeTestRunner.run("order-service-green");
        if (!smokeTestsPassed) {
            throw new DeploymentException("Smoke tests failed on Green — aborting switch");
        }

        // Step 3: switch istantaneo — modifica il selector del Service Kubernetes
        kubernetesClient.services()
            .inNamespace("production")
            .withName("order-service")
            .edit(service -> {
                service.getSpec().getSelector().put("version", "green");
                return service;
            });

        log.info("Switch completato: traffico ora su Green (v1.5.0)");

        // Step 4: monitora per 15 minuti dopo lo switch
        monitoringService.watchForAnomalies("order-service", Duration.ofMinutes(15));
    }

    public void rollbackToBlue() {
        // Rollback immediato — basta cambiare il selector
        kubernetesClient.services()
            .inNamespace("production")
            .withName("order-service")
            .edit(service -> {
                service.getSpec().getSelector().put("version", "blue");
                return service;
            });

        log.warn("ROLLBACK eseguito: traffico tornato su Blue (v1.4.2)");
    }
}

// *** PIPELINE CI/CD con Blue-Green ***
/*
Pipeline (GitHub Actions / GitLab CI):

stages:
  - build
  - test
  - deploy-green    ← deploya su Green senza impatto sul traffico
  - smoke-test      ← test rapidi su Green
  - switch          ← switch del selector (approvazione manuale o automatica)
  - monitor         ← monitoring post-switch per 15 min
  - cleanup         ← scala down Blue dopo stabilizzazione
*/
```

---

## Caso d'uso reale

**Contesto:** Netflix — Blue-Green per i microservizi core.  
Netflix deploya centinaia di volte al giorno usando Blue-Green con Spinnaker (il loro CD tool open source). Per il servizio `playback-service` (critico per lo streaming): due stack identici su AWS EC2/ECS; il DNS Weighted Routing di AWS Route 53 gestisce lo switch; smoke test automatici su staging Green prima dello switch; se il tasso di errore su Green supera una soglia configurata nei primi 10 minuti, Spinnaker fa il rollback automatico. Risultato: rollback in < 2 minuti, zero downtime, 300+ deployment al giorno sull'intero sistema.

---

## Confronto Blue-Green vs Rolling Update

| Aspetto | Blue-Green | Rolling Update |
|---------|-----------|---------------|
| **Costo infrastruttura** | Doppio (due ambienti) | Normale |
| **Rollback** | Istantaneo (< 1 min) | Lento (re-deploy) |
| **Downtime** | Zero | Zero |
| **Traffico misto v1+v2** | ❌ No | ✅ Sì (transitorio) |
| **Test pre-switch** | ✅ Completi su Green | ❌ Limitati |
| **Complessità** | Media | Bassa |

---

## Best practice

1. **Smoke test automatici su Green** — non fare mai lo switch senza test post-deploy.
2. **Monitoraggio post-switch** — tenere dashboard di error rate e latency aperti per 15-30 minuti.
3. **Mantenere Blue attivo per 24-48h** — non dismettere il vecchio ambiente subito; tenerlo pronto per rollback.
4. **Database migrations backward-compatible** — la v2 deve funzionare con lo schema DB della v1 (espansione prima della contrazione).
5. **Automatizzare tutto** — lo switch manuale è soggetto a errori; pipeline CI/CD con approvazione.

---

## Anti-pattern e errori comuni

1. **DB migration distruttiva:** la v2 cambia lo schema DB in modo incompatibile con la v1 → impossibile fare rollback a Blue.
2. **Switch senza smoke test:** passare direttamente allo switch senza verificare che Green risponda correttamente → problemi in produzione.
3. **Dismettere Blue troppo presto:** problemi rari (es. caching, sessioni attive) emergono ore dopo lo switch.

---

## Riferimenti

- *Continuous Delivery* — Humble & Farley, Addison-Wesley 2010, cap. 10
- Spinnaker documentation — spinnaker.io
- Martin Fowler, "BlueGreenDeployment" — martinfowler.com

---

## Riepilogo

- Blue-Green: due ambienti identici, switch istantaneo del traffico
- Zero downtime e rollback immediato sono i principali vantaggi
- Costo: doppia infrastruttura per i periodi di switch
- Database migration deve essere backward-compatible per abilitare il rollback
- Automazione della pipeline CI/CD è essenziale

---

## Domande di verifica

1. Perché le database migration devono essere backward-compatible in un Blue-Green deployment?
2. Qual è la differenza temporale nel rollback tra Blue-Green e Rolling Update?
3. **(Scelta multipla)** In un Blue-Green deployment, cosa indica il termine "cutover"?
   - a) Il deploy della nuova versione sull'ambiente idle
   - b) Lo switch istantaneo del traffico da Blue a Green ✓
   - c) Il rollback a Blue
   - d) I smoke test su Green
4. Il tuo `payment-service` v1.4 usa la tabella `payments` con colonna `amount DECIMAL(10,2)`. La v1.5 aggiunge la colonna `currency VARCHAR(3)`. Come gestiresti questa migration in modo compatibile con Blue-Green?

<details>
<summary>Risposte attese</summary>

1. Le database migration devono essere backward-compatible perché dopo lo switch Blue→Green, la v2 (Green) scrive nel DB. Se si deve fare rollback e tornare a Blue (v1), la v1 deve essere in grado di leggere e scrivere i dati nel DB nella forma lasciata dalla v2. Se la v2 ha eliminato una colonna o cambiato un tipo di dato in modo incompatibile con la v1, il rollback è impossibile — la v1 otterrebbe errori di schema. Strategia "expand-contract": (1) Expand: la v2 aggiunge la nuova struttura senza rimuovere quella vecchia; (2) sia v1 che v2 funzionano con lo schema intermedio; (3) dopo la stabilizzazione di v2 (giorni/settimane), una successiva release rimuove la struttura vecchia (Contract).
2. **Blue-Green:** rollback < 1 minuto — è sufficiente cambiare il selector del Service Kubernetes o il DNS weighting da `100% Green` a `100% Blue`. Non richiede nessun deploy. **Rolling Update:** rollback richiede un nuovo deploy della versione precedente — si effettua `kubectl rollout undo deployment/order-service` che triggera un nuovo rolling update dalla v2 alla v1; questo richiede alcuni minuti (proporzionale al numero di istanze e al tempo di startup del container). In scenari critici (es. pagamento rotto), la differenza tra 30 secondi e 5 minuti di rollback è significativa.
3. b)
4. Strategia Expand-Contract per Blue-Green: **FASE 1 — Expand (prima release):** aggiungere la colonna `currency` con valore di default `ALTER TABLE payments ADD COLUMN currency VARCHAR(3) DEFAULT 'EUR'`. La v1.4 (Blue) continua a funzionare — non sa della colonna ma non è impattata. La v1.5 (Green) scrive sia `amount` che `currency`. **FASE 2 — Switch:** passa tutto il traffico a v1.5 (Green). Se serve rollback, v1.4 (Blue) può ancora scrivere nel DB — la colonna `currency` è nullable/default. **FASE 3 — Contract (release successiva v1.6):** dopo 1-2 settimane di stabilità, rendere `currency` NOT NULL e rimuovere il default, oppure aggiungere validazioni. Questa fase può essere fatta solo quando si è certi che non si tornerà mai a v1.4.

</details>
