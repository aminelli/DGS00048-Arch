# Pattern di Concorrenza — Introduzione

← [Visitor](../pattern-comportamentali/11_visitor.md) | [Monitor Object →](02_monitor-object.md)

---

## Introduzione e motivazioni

I **pattern di concorrenza** (Concurrency Patterns) affrontano le sfide dell'esecuzione parallela e multithreaded: race condition, deadlock, starvation, gestione del pool di risorse, separazione tra codice sincrono e asincrono.

Emergono dai lavori seminali di **Douglas Schmidt** (POSA2 — Pattern-Oriented Software Architecture, Vol. 2) e si applicano quando:
- Più thread accedono a risorse condivise simultaneamente
- Si vuole isolare la logica di business dalla complessità della concorrenza
- È necessario limitare/gestire pool di thread o connessioni
- Il codice sincrono deve coesistere con elaborazioni asincrone

---

## Panoramica dei pattern trattati

| # | Pattern | Intento | Problema risolto |
|---|---------|---------|------------------|
| 1 | **Monitor Object** | Sincronizza l'esecuzione di metodi concorrenti in un oggetto | Race condition su dati condivisi |
| 2 | **Active Object** | Disaccoppia chiamata al metodo dalla sua esecuzione | Invocazioni asincrone con gestione delle risposte |
| 3 | **Half-Sync/Half-Async** | Separa elaborazione sincrona e asincrona | Semplicità di codifica + I/O non bloccante |
| 4 | **Thread Pool** | Gestisce un pool pre-allocato di thread riutilizzabili | Overhead di creazione thread; contesa delle risorse |

---

## Come funziona — Albero decisionale

```mermaid
flowchart TD
    A[Problema di concorrenza] --> B{Dati condivisi tra thread?}
    B -->|Sì| C{Necessità di sincronizzazione?}
    C -->|Sì| D[Monitor Object]
    C -->|Solo lettura| E[Nessun pattern — variabili final/volatile]

    B -->|No| F{Chiamata asincrona con risultato futuro?}
    F -->|Sì| G[Active Object]
    F -->|No| H{Separare sincrono da asincrono?}
    H -->|Sì| I[Half-Sync / Half-Async]
    H -->|No| J{Limitare numero di thread?}
    J -->|Sì| K[Thread Pool]
    J -->|No| L[CompletableFuture / Reactive]
```

---

## Concetti fondamentali

### Thread Safety

Un oggetto è **thread-safe** se si comporta correttamente quando vi si accede da più thread concorrentemente, senza necessità di sincronizzazione aggiuntiva da parte del client.

![alt text](Thread-Safety.png)

### Race Condition

Si verifica quando il risultato di un'operazione dipende dall'ordine relativo di scheduling dei thread. Esempio: due thread leggono un contatore, lo incrementano, lo riscrivono — uno dei due incrementi viene perso.

### Deadlock

Situazione in cui due o più thread si bloccano reciprocamente aspettando un lock che l'altro possiede.

```mermaid
stateDiagram-v2
    state "Thread A" as A
    state "Thread B" as B
    state "Lock X" as X
    state "Lock Y" as Y

    A --> X : acquisisce
    A --> Y : aspetta
    B --> Y : acquisisce
    B --> X : aspetta
    note right of A : DEADLOCK
```

---

## Riferimenti tematici

- *Pattern-Oriented Software Architecture, Vol. 2* — Douglas Schmidt et al.
- `java.util.concurrent` — package JDK con implementazioni di tutti i pattern trattati
- *Java Concurrency in Practice* — Brian Goetz

---

## Riepilogo

- I pattern di concorrenza nascono dal POSA2 di Schmidt et al.
- Monitor Object protegge risorse condivise con sincronizzazione interna
- Active Object disaccoppia interfaccia da implementazione per chiamate asincrone
- Half-Sync/Half-Async separa elaborazioni sincrone e asincrone su layer distinti
- Thread Pool evita l'overhead di creazione thread e controlla l'uso delle risorse

---

## Domande di verifica

1. Cos'è una race condition e in quale situazione si manifesta?
2. Quali sono le quattro condizioni necessarie per un deadlock?
3. Perché i pattern di concorrenza sono categorizzati separatamente dai pattern GoF?

<details>
<summary>Risposte attese</summary>

1. Una race condition si manifesta quando due o più thread accedono a una risorsa condivisa senza sincronizzazione e almeno uno scrive. Il risultato dipende dall'ordine di scheduling — non deterministico. Esempio classico: `counter++` non è atomico (read-modify-write), quindi due thread che lo eseguono concorrentemente possono perdere un incremento.
2. Le quattro condizioni di Coffman per il deadlock: (1) Mutual Exclusion — la risorsa può essere detenuta da un solo thread; (2) Hold and Wait — un thread mantiene un lock mentre aspetta un altro; (3) No Preemption — il lock non può essere revocato forzatamente; (4) Circular Wait — c'è un ciclo di dipendenze (A aspetta B, B aspetta A).
3. I pattern GoF sono pattern di *design* per la struttura e il comportamento degli oggetti in esecuzione singola. I pattern di concorrenza affrontano problemi che emergono specificamente dall'esecuzione parallela e multithreaded — sono un dominio separato con sfide proprie (atomicità, visibilità di memoria, deadlock) che non si manifestano in ambienti single-thread.

</details>
