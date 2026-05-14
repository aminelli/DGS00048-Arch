# Liskov Substitution Principle (LSP)

← [OCP](03_open-closed.md) | [ISP →](05_interface-segregation.md)

---

## Introduzione e motivazioni

**Definizione formale (Barbara Liskov, 1987):** *"Se S è un sottotipo di T, allora gli oggetti di tipo T in un programma possono essere sostituiti con oggetti di tipo S senza alterare la correttezza del programma."*

LSP è il principio che dà alla parola "sottotipo" un significato preciso e corretto in OOP. Non basta che una sottoclasse erediti da una superclasse per essere un suo "vero" sottotipo: deve rispettare il **contratto comportamentale** definito dalla superclasse. Una violazione di LSP si manifesta quando il codice client deve fare controlli sul tipo concreto (`instanceof`) per gestire le eccezioni al contratto.

---

## Concetti chiave

| Termine | Definizione |
|---------|-------------|
| **Sostituibilità** | Un oggetto di una sottoclasse deve poter essere usato ovunque ci si aspetti un oggetto della superclasse |
| **Contratto** | Pre-condizioni, post-condizioni e invarianti di un metodo; la sottoclasse non può indebolire i post-contratti né rafforzare le pre-condizioni |
| **Pre-condizione** | Condizione che deve essere vera prima che un metodo venga eseguito |
| **Post-condizione** | Condizione che deve essere vera dopo che il metodo è stato eseguito |
| **Invariante** | Proprietà che rimane vera per tutta la vita dell'oggetto |
| **Design by Contract** | Tecnica (Bertrand Meyer) che formalizza pre-condizioni, post-condizioni e invarianti |

---

## Come funziona

```mermaid
classDiagram
    class Bird {
        +fly() void
        +eat() void
    }
    class Sparrow {
        +fly() void
        +eat() void
    }
    class Penguin_VIOLAZIONE {
        +fly() void
        +eat() void
    }
    Bird <|-- Sparrow : ✅ Sostituibile
    Bird <|-- Penguin_VIOLAZIONE : ❌ Viola LSP

    note for Penguin_VIOLAZIONE "fly() lancia\nNotSupportedException\nRompe il contratto di Bird"

    class FlyingBird {
        <<abstract>>
        +fly() void
    }
    class NonFlyingBird {
        <<abstract>>
    }
    class Sparrow2 {
        +fly() void
    }
    class Penguin {
        +swim() void
    }
    FlyingBird <|-- Sparrow2 : ✅
    NonFlyingBird <|-- Penguin : ✅
```

---

## Esempi di codice

### Violazione classica di LSP: il problema del pinguino

```java
// ❌ Violazione di LSP: Penguin non può volare, ma eredita fly()
public class Bird {
    public void fly() {
        System.out.println("Flying...");
    }
    public void eat() {
        System.out.println("Eating...");
    }
}

public class Sparrow extends Bird {
    @Override
    public void fly() {
        System.out.println("Sparrow flying");  // ✅ Rispetta il contratto
    }
}

public class Penguin extends Bird {
    @Override
    public void fly() {
        // ❌ Rompe il contratto di Bird: il chiamante si aspetta che l'uccello possa volare
        throw new UnsupportedOperationException("Penguins can't fly!");
    }
}

// Codice client: funziona con Sparrow, rompe con Penguin
public void makeFlockFly(List<Bird> flock) {
    for (Bird bird : flock) {
        bird.fly();  // ❌ Se nella lista c'è un Penguin, lancia eccezione
    }
}
```

### Soluzione corretta: gerarchia rispettosa di LSP

```java
// ✅ Interfacce che modellano comportamenti reali
public interface Animal {
    void eat();
}

public interface Flyable {
    void fly();
}

public interface Swimmable {
    void swim();
}

// ✅ Sparrow può volare: implementa Flyable
public class Sparrow implements Animal, Flyable {
    @Override
    public void eat() { System.out.println("Sparrow eating"); }

    @Override
    public void fly() { System.out.println("Sparrow flying"); }
}

// ✅ Penguin può nuotare ma non volare: non implementa Flyable
public class Penguin implements Animal, Swimmable {
    @Override
    public void eat() { System.out.println("Penguin eating"); }

    @Override
    public void swim() { System.out.println("Penguin swimming"); }
}

// ✅ Il cliente lavora solo con oggetti che dichiarano esplicitamente la capacità
public void makeFlockFly(List<Flyable> flyingAnimals) {
    for (Flyable animal : flyingAnimals) {
        animal.fly();  // ✅ Garanzia a compile-time: tutti possono volare
    }
}
```

### LSP nelle gerarchie di eccezioni (C#)

```csharp
// ✅ Regola LSP per le eccezioni:
// la sottoclasse non può lanciare eccezioni nuove non presenti nel contratto della superclasse

public abstract class FileParser
{
    // Contratto: lancia ParseException se il formato non è valido
    public abstract Document Parse(string filePath);
}

public class XmlParser : FileParser
{
    public override Document Parse(string filePath)
    {
        // ✅ Lancia ParseException (attesa dal contratto) se il file non è XML valido
        if (!IsValidXml(filePath))
            throw new ParseException("Invalid XML format");

        return ParseXmlInternal(filePath);
    }
}

public class JsonParser : FileParser
{
    public override Document Parse(string filePath)
    {
        // ❌ VIOLAZIONE: lancia un'eccezione NON nel contratto della superclasse
        // Il codice client che usa FileParser non si aspetta IOException
        // throw new IOException("File not found");  // ← da evitare

        // ✅ Corretto: wrappare in ParseException (contratto della superclasse)
        if (!File.Exists(filePath))
            throw new ParseException($"File not found: {filePath}");

        return ParseJsonInternal(filePath);
    }
}
```

---

## Caso d'uso reale

**Contesto:** sistema di pagamenti con più gateway (Visa, PayPal, Stripe).  
**Problema:** `StripeGateway` estendeva `AbstractPaymentGateway` ma il metodo `refund()` lanciava `UnsupportedOperationException` perché Stripe in quel momento non supportava i rimborsi tramite quella API. Il codice di fatturazione aveva un `try/catch` specifico per Stripe.  
**Soluzione:** separazione dell'interfaccia in `IPaymentGateway` (solo `charge()`) e `IRefundableGateway` (aggiunge `refund()`). Stripe implementa solo `IPaymentGateway`; il codice di rimborso lavora con `IRefundableGateway`. Nessun `instanceof`, nessuna eccezione inattesa.

---

## Confronto con approcci alternativi

| Approccio | Conseguenze |
|-----------|-------------|
| **LSP rispettato** | Polimorfismo funziona senza sorprese; no `instanceof`; testabile per sostituzione |
| **LSP violato + `instanceof`** | Fragile, rigido; ogni nuova sottoclasse richiede modifiche al codice client |
| **Composizione invece di ereditarietà** | Evita il problema alla radice: non ereditare se non c'è vera sostituibilità |

---

## Best practice

1. **Preferire composizione all'ereditarietà** quando non c'è vera relazione "is-a" comportamentale (non solo strutturale).
2. **Non fare override per lanciare `UnsupportedOperationException`:** è il segnale più chiaro di violazione di LSP.
3. **Rispettare le pre/post-condizioni:** la sottoclasse non può richiedere *più* della superclasse (pre-condizioni più forti) né garantire *meno* (post-condizioni più deboli).
4. **Usare interfacce segregate:** se una sottoclasse non può implementare tutti i metodi di una gerarchia, probabilmente serve una gerarchia più granulare (vedi ISP).
5. **Testare la sostituibilità:** i test della superclasse devono passare su tutte le sottoclassi senza modifiche — questa è la verifica diretta di LSP.

---

## Anti-pattern e errori comuni

1. **Relazione "is-a" basata sulla struttura, non sul comportamento:** un `Square` "è-un" `Rectangle` geometricamente, ma se `Rectangle.setWidth()` non cambia l'altezza e `Square.setWidth()` cambia entrambe, la sostituzione rompe il codice client.
2. **`throw new NotImplementedException()` negli override:** ogni override che lancia questa eccezione è una violazione di LSP.
3. **Test speciali per tipi concreti:** se nel codice client compaiono `if (obj instanceof ConcreteType)`, LSP è stato violato da qualche parte nella gerarchia.

---

## Riferimenti

- Liskov, B. — *"Data Abstraction and Hierarchy"* (SIGPLAN Notices, 1988)
- *Agile Software Development, Principles, Patterns, and Practices* — Robert C. Martin, cap. 10
- Meyer, B. — *Object-Oriented Software Construction* — Design by Contract

---

## Riepilogo

- LSP: un sottotipo deve essere sostituibile al suo supertipo senza alterare la correttezza del programma
- La sostituibilità è comportamentale, non solo strutturale
- Viola LSP: override che lancia `UnsupportedOperationException`, pre-condizioni più forti, post-condizioni più deboli
- Il problema del pinguino è l'esempio classico: soluzione = gerarchia più granulare
- I test della superclasse devono passare su tutte le sottoclassi: questo è il test di LSP
- Preferire composizione a ereditarietà quando non c'è vera relazione "is-a"

---

## Domande di verifica

1. Un `Square` che estende `Rectangle` può violare LSP? In quale caso?
2. Come verificheresti sperimentalmente che una gerarchia rispetta LSP?
3. **(Scelta multipla)** Quale delle seguenti è una violazione di LSP?
   - a) Una sottoclasse aggiunge un metodo non presente nella superclasse
   - b) Una sottoclasse implementa un metodo astratto
   - c) Una sottoclasse fa override di un metodo lanciando `UnsupportedOperationException` ✓
   - d) Una sottoclasse ridefinisce il costruttore
4. Risolvi il problema del `Square`/`Rectangle` usando la composizione invece dell'ereditarietà.

<details>
<summary>Risposte attese</summary>

1. Sì. Se il codice client si aspetta che `setWidth(w)` mantenga l'altezza invariata (come in Rectangle), Square viola questa aspettativa impostando entrambe le dimensioni. Codice come `rect.setWidth(5); rect.setHeight(3); assert(rect.area() == 15)` fallisce con uno Square.
2. Applicando il "Liskov Test": prendere la suite di test della superclasse e eseguirla passando un'istanza della sottoclasse. Se tutti i test passano senza modifiche, LSP è rispettato.
3. c)
4. Composizione: `Square` contiene un `side` (lato) e non eredita da `Rectangle`. Entrambi implementano un'interfaccia comune `Shape` con `area()`. Non c'è relazione di ereditarietà, quindi nessun contratto da rispettare.

</details>
