# Pattern Creazionali — Panoramica

← [OO Patterns Introduzione](../object-oriented-patterns/01_introduzione.md) | [Factory Method →](02_factory-method.md)

---

## Introduzione e motivazioni

I **pattern creazionali** affrontano il problema della **creazione degli oggetti**. In un sistema naive, le classi client creano direttamente le istanze con `new ConcreteClass()`, accoppiandosi rigidamente alle classi concrete. Ogni cambiamento nella classe concreta (nome, costruttore, dipendenze) si propaga a tutti i client.

I pattern creazionali risolvono questo problema disaccoppiando il client dal *come* e dal *quale* oggetto viene creato, rendendo il sistema più flessibile e manutenibile.

---

## Concetti chiave

| Pattern | Problema risolto | Meccanismo |
|---------|-----------------|------------|
| **Factory Method** | La sottoclasse decide quale oggetto concreto creare | Override di un metodo factory nella sottoclasse |
| **Abstract Factory** | Creare famiglie di oggetti correlati senza specificare le classi concrete | Interfaccia factory con metodi per ogni tipo di prodotto |
| **Builder** | Costruire un oggetto complesso passo-passo | Separazione del processo di costruzione dalla rappresentazione finale |
| **Prototype** | Creare nuovi oggetti copiando un prototipo esistente | Clonazione (shallow o deep copy) |
| **Singleton** | Garantire che esista una sola istanza di una classe | Costruttore privato + metodo di accesso statico |

---

## Come funziona — Albero decisionale

```mermaid
flowchart TD
    A[Ho bisogno di \n creare oggetti] --> B{Quanti tipi di oggetti?}
    B -->|Uno, variante scelta \n dalla sottoclasse| C[Factory Method]
    B -->|Più tipi correlati, \n famiglie intercambiabili| D[Abstract Factory]
    B -->|Un oggetto complesso con \n molti parametri opzionali| E[Builder]
    B -->|Copia di un oggetto \n esistente| F[Prototype]
    B -->|Esattamente uno in \n tutto il sistema| G[Singleton]
```

---

## Caso d'uso reale

I pattern creazionali sono alla base dei framework moderni:

| Pattern | Framework / Libreria |
|---------|---------------------|
| Factory Method | `Calendar.getInstance()`, `Connection.createStatement()` JDBC |
| Abstract Factory | UI toolkit cross-platform (Swing L&F, Qt), driver di DB |
| Builder | `StringBuilder`, `HttpClient.Builder`, `AlertDialog.Builder` (Android) |
| Prototype | `Object.clone()` in Java, `ICloneable` in C# |
| Singleton | `Runtime.getRuntime()`, Spring beans in scope `singleton` |

---

## Best practice generali per i pattern creazionali

1. **Preferire factory a `new` nei client:** il client non deve sapere quale classe concreta viene istanziata.
2. **Usare Builder per oggetti con ≥ 4 parametri opzionali:** il telescoping constructor anti-pattern è la motivazione principale.
3. **Evitare Singleton se possibile:** preferire DI + scoping gestito dal container.
4. **Abstract Factory per la portabilità tra ambienti:** DB, cloud provider, UI platform.
5. **Prototype per oggetti costosi da inizializzare:** quando la copia è più economica della creazione da zero.

## Riferimenti

- *Design Patterns* — GoF, cap. 3 (Creational Patterns)
- *Effective Java* (3ª ed.) — Joshua Bloch, item 1 ("Consider static factory methods instead of constructors")
