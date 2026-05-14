# Flyweight

← [Façade](06_facade.md) | [Proxy →](08_proxy.md)

---

## Introduzione e motivazioni

**Scopo:** Usare la condivisione per supportare efficientemente un grande numero di oggetti a grana fine.

**Problema risolto:** Creare milioni di oggetti (es. particelle, caratteri di testo, alberi in una foresta 3D) consuma troppa memoria se ogni oggetto contiene tutti i dati. Flyweight separa lo stato *intrinseco* (condiviso tra molti oggetti) dallo stato *estrinseco* (specifico per ogni "posizione" o contesto), memorizzando lo stato intrinseco una sola volta.

---

## Concetti chiave

| Termine | Definizione |
|---------|-------------|
| **Stato intrinseco** | Parte dell'oggetto condivisibile, indipendente dal contesto (es. colore, texture, glifo font) |
| **Stato estrinseco** | Parte dell'oggetto dipendente dal contesto; passata come parametro alle operazioni (es. coordinate x, y, rotazione) |
| **Flyweight** | Oggetto che memorizza solo lo stato intrinseco |
| **FlyweightFactory** | Cache che garantisce la condivisione dei Flyweight (uno per tipo unico di stato intrinseco) |
| **Context** | Memorizza lo stato estrinseco + riferimento al Flyweight |

---

## Come funziona

```mermaid
classDiagram
    class TreeType {
        -name: String
        -color: String
        -texture: byte[]
        +draw(canvas, x, y) void
    }
    class TreeFactory {
        -types: Map~String, TreeType~
        +getTreeType(name, color, texture) TreeType
    }
    class Tree {
        -x: int
        -y: int
        -type: TreeType
        +draw(canvas) void
    }
    class Forest {
        -trees: List~Tree~
        +plantTree(x, y, name, color, texture) void
        +draw(canvas) void
    }

    TreeFactory --> TreeType : crea e condivide
    Tree --> TreeType : riferimento condiviso
    Forest --> Tree : 1..*
    note for Tree "x, y = stato estrinseco <br> type = stato intrinseco condiviso"
```

---

## Esempi di codice

### Scenario: editor di testo con milioni di caratteri (Java)

```java
// Stato intrinseco: stile del carattere (condiviso tra tutti i caratteri con stesso stile)
public final class CharacterStyle {
    private final String fontFamily;    // es. "Arial"
    private final int    fontSize;      // es. 12
    private final String color;         // es. "#000000"
    private final boolean bold;
    private final boolean italic;

    public CharacterStyle(String fontFamily, int fontSize, String color,
                          boolean bold, boolean italic) {
        this.fontFamily = fontFamily;
        this.fontSize   = fontSize;
        this.color      = color;
        this.bold       = bold;
        this.italic     = italic;
    }

    // Flyweight operation: usa lo stato estrinseco (char, x, y) passato come parametro
    public void render(char character, int x, int y) {
        System.out.printf("Render '%c' at (%d,%d) [%s %dpx %s%s %s]%n",
            character, x, y, fontFamily, fontSize,
            bold ? "bold" : "", italic ? "italic" : "", color);
    }

    @Override
    public String toString() {
        return String.format("%s-%d-%s-%b-%b", fontFamily, fontSize, color, bold, italic);
    }
}

// FlyweightFactory: garantisce che esista un solo CharacterStyle per stile unico
public class CharacterStyleFactory {
    // Cache: chiave = rappresentazione stringa dello stile, valore = Flyweight
    private final Map<String, CharacterStyle> cache = new HashMap<>();

    public CharacterStyle getStyle(String fontFamily, int fontSize, String color,
                                   boolean bold, boolean italic) {
        // Chiave unica per questo stile
        String key = fontFamily + "-" + fontSize + "-" + color + "-" + bold + "-" + italic;
        return cache.computeIfAbsent(key,
            k -> {
                System.out.println("[FACTORY] Creazione nuovo stile: " + key);
                return new CharacterStyle(fontFamily, fontSize, color, bold, italic);
            }
        );
    }

    public int cachedStylesCount() { return cache.size(); }
}

// Context (oggetto leggero): memorizza stato estrinseco + riferimento al Flyweight
public class Character {
    private final char           character;   // stato estrinseco (specifico del carattere)
    private final int            x, y;        // stato estrinseco (posizione nella pagina)
    private final CharacterStyle style;       // riferimento al Flyweight condiviso

    public Character(char character, int x, int y, CharacterStyle style) {
        this.character = character;
        this.x         = x;
        this.y         = y;
        this.style     = style;
    }

    public void render() {
        style.render(character, x, y);  // lo stato estrinseco è passato al Flyweight
    }
}

// Client: costruisce un documento con milioni di caratteri
public class TextDocument {
    private final CharacterStyleFactory factory = new CharacterStyleFactory();
    private final List<Character> characters    = new ArrayList<>();

    public void addCharacter(char c, int x, int y,
                             String font, int size, String color, boolean bold, boolean italic) {
        // Lo stile viene riusato se già in cache
        CharacterStyle style = factory.getStyle(font, size, color, bold, italic);
        characters.add(new Character(c, x, y, style));
    }

    public void render() {
        characters.forEach(Character::render);
        System.out.printf("%nTotale caratteri: %d — Stili condivisi in memoria: %d%n",
            characters.size(), factory.cachedStylesCount());
    }

    public static void main(String[] args) {
        TextDocument doc = new TextDocument();

        // 6 caratteri, ma solo 2 stili in memoria
        doc.addCharacter('H', 0,0, "Arial", 12, "#000", false, false);
        doc.addCharacter('e', 8,0, "Arial", 12, "#000", false, false);  // stile condiviso
        doc.addCharacter('l', 16,0, "Arial", 12, "#000", false, false); // stile condiviso
        doc.addCharacter('l', 24,0, "Arial", 12, "#000", false, false); // stile condiviso
        doc.addCharacter('o', 32,0, "Arial", 12, "#000", false, false); // stile condiviso
        doc.addCharacter('!', 40,0, "Arial", 14, "#FF0000", true, false); // nuovo stile

        doc.render();
        // Output: Totale caratteri: 6 — Stili condivisi in memoria: 2
        // Con 1.000.000 di caratteri: ancora solo 2 stili in memoria
    }
}
```

---

## Caso d'uso reale

**Contesto:** rendering di una foresta in un videogioco (Unity/Unreal).  
**Problema:** una foresta con 100.000 alberi, ciascuno con mesh 3D (50MB) e texture (20MB) → 7 TB di RAM.  
**Soluzione Flyweight:** si crea un `TreeType` (mesh + texture) per ogni *tipo* di albero (quercia, pino, betulla). I 100.000 oggetti `Tree` memorizzano solo posizione (x, y, z), rotazione e scala — pochi byte ciascuno. Le mesh vengono caricate una volta sola. Unity chiama questo concetto "GPU Instancing" — è esattamente Flyweight.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Flyweight** | Riduzione drastica della memoria; performance | Complessità; stato estrinseco deve essere passato a ogni operazione |
| **Oggetto completo per istanza** | Semplice | Esplosione di memoria con milioni di istanze |
| **Array of Structures (AoS)** | Semplice | Cache locality peggiore in accesso per tipo |
| **Object Pool** | Riduce allocazioni; riusa oggetti | Non condivide stato — ogni istanza è distinta |

---

## Best practice

1. **Applicare Flyweight solo quando il profiling indica un problema di memoria reale** — non come ottimizzazione prematura.
2. **Rendere il Flyweight immutabile:** lo stato condiviso non deve essere modificabile — sarebbe modificato per tutti gli usi.
3. **La FlyweightFactory deve essere thread-safe** se il sistema è multi-thread: `ConcurrentHashMap.computeIfAbsent` in Java.
4. **Documentare chiaramente cosa è intrinseco e cosa è estrinseco** — è la decisione di design più critica.
5. **Valutare String interning e Integer cache di Java** come esempi di Flyweight built-in.

---

## Anti-pattern e errori comuni

1. **Flyweight mutabile:** se lo stato intrinseco può essere modificato, tutti gli usi vengono alterati — bug catastrofico.
2. **Mettere stato estrinseco nel Flyweight:** perde tutti i benefici della condivisione.
3. **Usare Flyweight senza profiling:** aggiunge complessità per un problema che potrebbe non esistere.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 195–206
- Unity Manual — "GPU Instancing" (Flyweight applicato al rendering 3D)
- `java.lang.Integer.valueOf()` — cache per valori -128..127 (Flyweight built-in JDK)

---

## Riepilogo

- Flyweight riduce l'uso di memoria condividendo stato intrinseco tra molti oggetti
- Separazione fondamentale: stato intrinseco (condiviso) vs. estrinseco (per-istanza)
- FlyweightFactory garantisce che un solo Flyweight esista per tipo di stato intrinseco
- Il Flyweight deve essere immutabile
- Applicare solo dopo aver identificato un problema reale di memoria

---

## Domande di verifica

1. Qual è la differenza tra stato intrinseco e estrinseco nel Flyweight?
2. Perché un Flyweight deve essere immutabile?
3. **(Scelta multipla)** `Integer.valueOf(127)` in Java restituisce sempre la stessa istanza perché:
   - a) È un Singleton
   - b) Usa un Prototype Registry
   - c) Usa una cache Flyweight per valori -128..127 ✓
   - d) Integer è immutabile
4. In un gioco con 500.000 particelle di fuoco (ogni particella ha: x, y, velocità, colore rosso/arancione, texture fiamma, durata rimanente), identifica lo stato intrinseco e quello estrinseco.

<details>
<summary>Risposte attese</summary>

1. Stato intrinseco: indipendente dal contesto d'uso, uguale per molti oggetti (es. font, texture, mesh 3D). Viene memorizzato nel Flyweight e condiviso. Stato estrinseco: dipende dal contesto, unico per ogni "istanza logica" (es. posizione, rotazione, durata). Viene passato come parametro alle operazioni del Flyweight.
2. Se lo stato intrinseco fosse modificabile, cambiarlo per un Flyweight lo cambierebbe per *tutte* le istanze che lo condividono — comportamento inatteso e difficile da debuggare. L'immutabilità è la garanzia di correttezza della condivisione.
3. c)
4. **Stato intrinseco** (condivisibile): colore (rosso/arancione — 2 varianti), texture fiamma (la stessa per tutte le particelle rosse). **Stato estrinseco** (per-particella): x, y (posizione), velocità (vx, vy), durata rimanente. Con 2 Flyweight (rosso, arancione) invece di 500.000 oggetti completi, la memoria per texture/mesh è ridotta a 2 copie invece di 500.000.

</details>
