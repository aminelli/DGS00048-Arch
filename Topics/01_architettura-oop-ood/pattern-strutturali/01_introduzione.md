# Pattern Strutturali — Panoramica

← [Singleton](../pattern-creazionali/06_singleton.md) | [Adapter →](02_adapter.md)

---

## Introduzione e motivazioni

I **pattern strutturali** si occupano di come classi e oggetti vengono **composti** per formare strutture più grandi. L'obiettivo è raggiungere una composizione flessibile ed efficiente, permettendo al sistema di evolvere senza riscrivere le parti coinvolte.

Mentre i pattern creazionali rispondono alla domanda *"come creo gli oggetti?"*, i pattern strutturali rispondono a *"come li assemblo?"*.

---

## Concetti chiave

| Pattern | Problema risolto | Meccanismo |
|---------|-----------------|------------|
| **Adapter** | Interfacce incompatibili tra classi esistenti | Wrapper che traduce un'interfaccia in un'altra |
| **Bridge** | Disaccoppiare astrazione da implementazione per farle evolvere indipendentemente | Due gerarchie separate collegate da composizione |
| **Composite** | Trattare oggetti singoli e compositi uniformemente | Struttura ad albero con interfaccia comune |
| **Decorator** | Aggiungere responsabilità dinamicamente senza ereditarietà | Wrapper che aggiunge comportamento prima/dopo |
| **Façade** | Semplificare un sottosistema complesso con un'interfaccia semplificata | Oggetto façade che delega ai componenti interni |
| **Flyweight** | Ridurre l'uso di memoria condividendo stato tra molti oggetti simili | Separazione stato intrinseco (condiviso) da estrinseco (per-istanza) |
| **Proxy** | Controllare l'accesso a un oggetto con un surrogato | Oggetto proxy con la stessa interfaccia dell'originale |

---

## Come funziona — Albero decisionale

```mermaid
flowchart TD
    A[Ho bisogno di comporre oggetti] --> B{Qual è il problema?}
    B -->|Interfaccia incompatibile con libreria esistente| C[Adapter]
    B -->|Astrazione e implementazione devono evolvere indipendentemente| D[Bridge]
    B -->|Gerarchie parte-tutto, trattare foglie e nodi uniformemente| E[Composite]
    B -->|Aggiungere funzionalità senza subclassing| F[Decorator]
    B -->|Nascondere complessità di un sottosistema| G[Façade]
    B -->|Milioni di oggetti simili, troppa memoria| H[Flyweight]
    B -->|Controllare, ritardare o monitorare accesso a un oggetto| I[Proxy]
```

---

## Caso d'uso reale — Pattern strutturali in Java I/O

La libreria `java.io` di Java è un esempio didattico perfetto di pattern strutturali combinati:

```
FileInputStream (Component base)
  └── BufferedInputStream    ← Decorator (aggiunge buffering)
        └── DataInputStream  ← Decorator (aggiunge lettura di tipi primitivi)
```

- `BufferedInputStream(new FileInputStream("file.bin"))` → **Decorator**
- `InputStreamReader(socket.getInputStream(), "UTF-8")` → **Adapter** (InputStream → Reader)

---

## Riferimenti

- *Design Patterns* — GoF, cap. 4 (Structural Patterns)
- *Head First Design Patterns* — cap. 3 (Decorator), cap. 7 (Adapter & Façade)
