# Canary Release

← [Blue-Green](./02_blue-green.md) | [Feature Toggle →](./04_feature-toggle.md)

---

## Introduzione e motivazioni

Il **Canary Release** (nome ispirato ai canarini usati nelle miniere per rilevare gas tossico) è un pattern dove la nuova versione è rilasciata a una **piccola percentuale degli utenti** prima del rilascio completo. Se emergono problemi, si rollbacka prima di impattare tutti. Se tutto va bene, si aumenta progressivamente la percentuale.

Rispetto al Blue-Green, il Canary permette di testare la nuova versione con traffico reale minimizzando l'impatto.

---

## Concetti chiave

| Termine | Descrizione |
|---------|-------------|
| **Canary** | Istanze con la nuova versione che ricevono traffico limitato |
| **Baseline** | Istanze con la versione corrente (la maggioranza) |
| **Traffic splitting** | Divisione percentuale del traffico tra canary e baseline |
| **Automated rollback** | Rollback automatico se le metriche superano una soglia |
| **Progressive delivery** | Concetto più ampio che include Canary + Feature Toggle |

---

## Come funziona

```mermaid
flowchart TB
    subgraph Load Balancer / Istio
        LB[Traffic Splitting\nPeso configurabile]
    end

    subgraph Produzione v1.4 - Baseline
        B1[order-service v1.4\n istanza 1]
        B2[order-service v1.4\n istanza 2]
        B3[order-service v1.4\n istanza 3]
    end

    subgraph Canary v1.5
        C1[order-service v1.5\n istanza canary]
    end

    subgraph Monitoring
        M[Error Rate\nLatency P99\nBusiness Metrics]
        AR[Auto Rollback\nse errori > 1%]
    end

    LB -->|90%| B1 & B2 & B3
    LB -->|10%| C1

    C1 & B1 --> M
    M --> AR

    style Canary v1.5 fill:#fff3cd
    style Monitoring fill:#d4edda
```

---

## Esempi di codice

```java
// *** Canary Release con Istio (Service Mesh) ***

// VIRTUAL SERVICE — definisce lo split del traffico
/*
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: order-service
spec:
  hosts:
  - order-service
  http:
  - match:
    - headers:
        x-canary-user:
          exact: "true"      ← utenti beta: sempre sul canary
    route:
    - destination:
        host: order-service
        subset: v1-5
      weight: 100
  - route:                   ← tutti gli altri: 10% canary, 90% baseline
    - destination:
        host: order-service
        subset: v1-4
      weight: 90
    - destination:
        host: order-service
        subset: v1-5
      weight: 10

---
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: order-service
spec:
  host: order-service
  subsets:
  - name: v1-4
    labels:
      version: "1.4"
  - name: v1-5
    labels:
      version: "1.5"
*/

// *** AUTOMATED ROLLBACK — monitoraggio delle metriche canary ***
@Component
@Scheduled(fixedDelay = 60000)   // ogni 60 secondi
public class CanaryMonitor {

    private static final double ERROR_RATE_THRESHOLD = 0.01;   // 1%
    private static final double LATENCY_P99_THRESHOLD = 500.0; // 500ms

    @Autowired private IstioClient         istioClient;
    @Autowired private PrometheusClient    prometheusClient;
    @Autowired private AlertingService     alerting;

    public void checkCanaryHealth() {
        CanaryMetrics canary   = prometheusClient.getMetrics("order-service", "v1.5");
        CanaryMetrics baseline = prometheusClient.getMetrics("order-service", "v1.4");

        // Rollback automatico se error rate del canary supera la soglia
        if (canary.getErrorRate() > ERROR_RATE_THRESHOLD) {
            log.warn("Canary error rate {:.2f}% — soglia {:.2f}% — ROLLBACK automatico",
                canary.getErrorRate() * 100, ERROR_RATE_THRESHOLD * 100);
            rollbackCanary();
            alerting.sendAlert(AlertLevel.CRITICAL,
                "Canary v1.5 rollback: error rate " + canary.getErrorRate());
            return;
        }

        // Rollback se latenza P99 del canary è significativamente peggiore
        if (canary.getLatencyP99() > LATENCY_P99_THRESHOLD
                && canary.getLatencyP99() > baseline.getLatencyP99() * 1.2) {
            log.warn("Canary P99 latency {}ms vs baseline {}ms — ROLLBACK",
                canary.getLatencyP99(), baseline.getLatencyP99());
            rollbackCanary();
            return;
        }

        // Se le metriche sono buone da 30 min, aumenta progressivamente il traffico
        if (canary.isStableFor(Duration.ofMinutes(30))) {
            increaseCanaryTraffic();
        }
    }

    private void increaseCanaryTraffic() {
        // Aumento progressivo: 10% → 25% → 50% → 75% → 100%
        int currentWeight = istioClient.getCanaryWeight("order-service", "v1.5");
        int newWeight = Math.min(currentWeight + 15, 100);

        istioClient.updateTrafficWeight("order-service",
            Map.of("v1.4", 100 - newWeight, "v1.5", newWeight));

        log.info("Canary weight aumentato: {}% → {}%", currentWeight, newWeight);

        if (newWeight == 100) {
            log.info("Canary completato — v1.5 ora riceve 100% del traffico");
            cleanupOldVersion();
        }
    }

    private void rollbackCanary() {
        // Riporta tutto il traffico alla versione stabile
        istioClient.updateTrafficWeight("order-service",
            Map.of("v1.4", 100, "v1.5", 0));
        log.info("Rollback completato — 100% traffico su v1.4");
    }
}
```

---

## Caso d'uso reale

**Contesto:** Facebook — Gatekeeper per canary release.  
Facebook usa un sistema interno chiamato **Gatekeeper** per gestire i canary release. Quando viene deployato il nuovo algoritmo del News Feed: (1) 0.01% degli utenti riceve la nuova versione (gli ingegneri interni per primi); (2) se le metriche (engagement, error rate, latenza) sono nella norma dopo 24h → aumenta all'1%; (3) poi 5%, 10%, 25%, 50%, 100% — ognuno con un periodo di osservazione di 24-48h; (4) le metriche di business (click-through rate, time-on-site) sono monitorate insieme alle metriche tecniche; (5) se anche una sola metrica di business peggiora > 0.1% → rollback automatico. Il processo per una modifica all'algoritmo di News Feed richiede 2-3 settimane, non ore.

---

## Confronto Canary vs Blue-Green

| Aspetto | Canary | Blue-Green |
|---------|--------|-----------|
| **Traffico misto v1+v2** | ✅ Sì (per design) | ❌ No (switch netto) |
| **Velocità di rollback** | Media (rerouting) | Istantanea |
| **Costo infrastruttura** | Basso (poche istanze canary) | Alto (doppio ambiente) |
| **Validazione con utenti reali** | ✅ Sì | ❌ Solo smoke test |
| **Complessità** | Alta (monitoring, auto-rollback) | Media |
| **Ideal for** | Feature nuove, algoritmi | Hotfix, release urgenti |

---

## Best practice

1. **Iniziare dal 1-5%** — non più del 5% inizialmente, soprattutto per modifiche critiche.
2. **Metriche di business oltre alle tecniche** — error rate e latenza non bastano; monitorare conversion rate, abbandono carrello, etc.
3. **Utenti beta come primo canary** — gli utenti opt-in per il beta program ricevono sempre la nuova versione.
4. **Automated rollback con soglie conservative** — meglio rollback falso-positivo che lasciare in produzione una versione problematica.
5. **Periodo di osservazione sufficiente** — non aumentare la percentuale ogni ora; ogni step dovrebbe durare almeno 24h per cogliere pattern giornalieri.

---

## Anti-pattern e errori comuni

1. **Canary troppo veloce:** aumentare da 10% a 100% in poche ore senza sufficiente osservazione → problemi rari (es. una specifica timezone, un caso edge) emergono solo quando è troppo tardi.
2. **Solo metriche tecniche:** un canary con 0% error rate ma -5% di conversion rate → il codice funziona ma il business sta perdendo soldi.
3. **Canary senza feature parity:** alcune feature non sono state portate nel canary → gli utenti sul canary hanno un'esperienza degradata.

---

## Riferimenti

- *Continuous Delivery* — Humble & Farley, Addison-Wesley 2010
- Istio Traffic Management documentation — istio.io
- Argo Rollouts — argoproj.github.io/argo-rollouts
- *Progressive Delivery* — James Governor, RedMonk

---

## Riepilogo

- Canary: rilascio progressivo a percentuali crescenti di utenti con metriche reali
- Automated rollback se le metriche superano soglie configurate
- Validazione con traffico reale — più sicuro del solo Blue-Green
- Periodo di osservazione per ogni step prima di aumentare la percentuale
- Metriche di business (non solo tecniche) per decisioni di rollback

---

## Domande di verifica

1. Perché il Canary Release è più adatto per il rilascio di nuovi algoritmi rispetto al Blue-Green?
2. Quali metriche dovresti monitorare in un canary release per un e-commerce?
3. **(Scelta multipla)** In quale scenario il Canary Release è preferito al Blue-Green?
   - a) Hotfix urgente di un bug critico
   - b) Rilascio di un nuovo algoritmo di raccomandazione prodotti ✓
   - c) Cambio di configurazione dell'infrastruttura
   - d) Rollout di una patch di sicurezza
4. Progetta una strategia Canary per il rilascio di un nuovo algoritmo di pricing dinamico (modifica che potrebbe impattare il fatturato). Definisci: percentuali, metriche di rollback, durata degli step.

<details>
<summary>Risposte attese</summary>

1. Il Canary è più adatto per nuovi algoritmi perché: (1) un algoritmo non ha un comportamento binario (funziona/non funziona) — può funzionare tecnicamente ma produrre risultati subottimali che emergono solo con traffico reale e su un campione statisticamente significativo; (2) le metriche di business (conversion rate, revenue per user, click-through rate) possono essere misurate solo con utenti reali; (3) i bias degli A/B test emergono nel tempo — alcuni problemi si manifestano solo con pattern d'uso reali (es. utenti che tornano al sito il giorno dopo); (4) il rollback Blue-Green è possibile anche dopo il Canary se si mantiene la versione precedente attiva. Il Blue-Green è preferito per hotfix dove il comportamento è chiaramente corretto/errato e si vuole il rollback più rapido possibile.
2. Metriche per un canary e-commerce: **Tecniche:** error rate (target < 0.1%), latenza P95 e P99 (target: non peggiorare > 10% rispetto alla baseline), tasso di eccezioni nei log. **Business:** conversion rate (% visitatori che completano un acquisto), valore medio del carrello (AOV — Average Order Value), tasso di abbandono del checkout, revenue per sessione. **UX:** tempo di caricamento pagine, Core Web Vitals (LCP, CLS), tasso di errori lato client (4xx). **Operativi:** CPU/Memory usage delle istanze canary, numero di circuit breaker aperti, consumer lag Kafka.
3. b)
4. Strategia Canary per algoritmo di pricing dinamico: **Step 0 (Giorno 1-3) — Internal canary:** solo gli utenti interni (dipendenti) e beta testers (0.1% opt-in) ricevono il nuovo pricing. Obiettivo: verificare che i prezzi calcolati siano ragionevoli, nessun prezzo a 0 o negativo. **Step 1 (Giorno 4-10) — 1% traffico reale:** metriche di rollback: revenue per session canary < 95% di baseline (→ rollback immediato), conversion rate < 97% di baseline, error rate > 0.5%. Durata: 7 giorni — necessario per catturare pattern settimanali (es. il weekend ha comportamenti diversi dal lunedì). **Step 2 (Giorno 11-17) — 10% traffico:** stesse soglie. Analisi statistica A/B: il campione a 10% fornisce dati statisticamente significativi. **Step 3 (Giorno 18-21) — 50%:** se tutte le metriche sono stabili o migliorative. **Step 4 (Giorno 22+) — 100%:** solo dopo almeno 3 giorni di stabilità al 50%. Rollback automatico: implementare in Argo Rollouts con soglie configurate. Rollback manuale: disponibile in < 5 minuti via dashboard.

</details>
