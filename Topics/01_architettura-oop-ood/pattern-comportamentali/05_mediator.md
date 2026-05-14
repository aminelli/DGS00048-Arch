# Mediator

← [Iterator](04_iterator.md) | [Memento →](06_memento.md)

---

## Introduzione e motivazioni

**Scopo:** Definire un oggetto che incapsula il modo in cui un insieme di oggetti interagisce. Il Mediator promuove il loose coupling evitando che gli oggetti si riferiscano esplicitamente l'un l'altro.

**Problema risolto:** In un sistema con N oggetti che si conoscono reciprocamente, le dipendenze crescono come N×(N-1) (grafo completo). Modificare un oggetto richiede di aggiornare tutti quelli che lo conoscono. Mediator centralizza tutta la logica di interazione in un unico punto, riducendo le dipendenze a N (ognuno conosce solo il Mediator).

---

## Concetti chiave

| Partecipante | Ruolo |
|--------------|-------|
| **Mediator** | Interfaccia che definisce come i componenti comunicano tra loro |
| **ConcreteMediator** | Implementa la logica di coordinamento tra i componenti |
| **Colleague** | Ogni componente conosce solo il Mediator, non gli altri componenti |

---

## Come funziona

```mermaid
flowchart LR
    subgraph "Senza Mediator — dipendenze N×N"
        A1[Comp A] <--> B1[Comp B]
        A1 <--> C1[Comp C]
        A1 <--> D1[Comp D]
        B1 <--> C1
        B1 <--> D1
        C1 <--> D1
    end

    subgraph "Con Mediator — dipendenze N"
        A2[Comp A] --> M[Mediator]
        B2[Comp B] --> M
        C2[Comp C] --> M
        D2[Comp D] --> M
        M --> A2
        M --> B2
        M --> C2
        M --> D2
    end

    style M fill:#4a90d9,color:#fff
```

---

## Esempi di codice

### Chat room (Java)

```java
// Interfaccia Mediator: la chat room
public interface ChatRoom {
    void register(User user);
    void sendMessage(String message, User from);
    void sendPrivateMessage(String message, User from, String toUsername);
}

// Colleague: utente della chat — conosce solo il Mediator (ChatRoom)
public class User {
    private final String   username;
    private       ChatRoom chatRoom;   // riferimento al Mediator

    public User(String username) {
        this.username = username;
    }

    public void joinRoom(ChatRoom room) {
        this.chatRoom = room;
        room.register(this);
    }

    // Invia messaggi tramite il Mediator — non conosce gli altri utenti
    public void send(String message) {
        System.out.printf("[%s] → [ROOM]: %s%n", username, message);
        chatRoom.sendMessage(message, this);
    }

    public void sendPrivate(String message, String toUsername) {
        System.out.printf("[%s] → [%s] (privato): %s%n", username, toUsername, message);
        chatRoom.sendPrivateMessage(message, this, toUsername);
    }

    // Riceve un messaggio dal Mediator
    public void receive(String message, String fromUsername) {
        System.out.printf("[%s] ← [%s]: %s%n", username, fromUsername, message);
    }

    public String getUsername() { return username; }
}

// ConcreteMediator: implementa tutta la logica di coordinamento
public class ChatRoomImpl implements ChatRoom {
    private final Map<String, User> participants = new LinkedHashMap<>();

    @Override
    public void register(User user) {
        participants.put(user.getUsername(), user);
        System.out.printf("[ROOM] %s si è unito/a alla chat%n", user.getUsername());
    }

    @Override
    public void sendMessage(String message, User from) {
        // Il Mediator decide chi riceve il messaggio (tutti tranne il mittente)
        participants.values().stream()
            .filter(u -> !u.getUsername().equals(from.getUsername()))
            .forEach(u -> u.receive(message, from.getUsername()));
    }

    @Override
    public void sendPrivateMessage(String message, User from, String toUsername) {
        User recipient = participants.get(toUsername);
        if (recipient == null) {
            System.out.printf("[ROOM] Utente '%s' non trovato%n", toUsername);
            return;
        }
        // Solo il destinatario riceve il messaggio privato
        recipient.receive(message + " [PRIVATO]", from.getUsername());
    }
}

// Client
public class ChatApp {
    public static void main(String[] args) {
        ChatRoom room = new ChatRoomImpl();

        User alice = new User("Alice");
        User bob   = new User("Bob");
        User carol = new User("Carol");

        alice.joinRoom(room);
        bob.joinRoom(room);
        carol.joinRoom(room);

        System.out.println("---");
        alice.send("Ciao a tutti!");            // Bob e Carol ricevono
        bob.sendPrivate("Ciao Alice!", "Alice"); // Solo Alice riceve
        carol.send("Come state?");              // Alice e Bob ricevono
    }
}
```

---

## Caso d'uso reale

**Contesto:** GUI controller in MVC/MVP.  
In un form con 10 widget (textfield, checkbox, dropdown, button), ogni widget che aggiorna il proprio stato potrebbe dover aggiornare altri 9. Il Controller in MVC è un Mediator: raccoglie gli eventi dai widget e aggiorna gli altri di conseguenza. `java.awt.event.ActionListener` + il controller del form è un'implementazione classica. Nelle GUI moderne, Redux (React) è un Mediator centralizzato per lo stato UI.

---

## Confronto con approcci alternativi

| Approccio | Pro | Contro |
|-----------|-----|--------|
| **Mediator** | Riduce dipendenze N×N a N; unico punto di cambiamento | Il Mediator può diventare God Object |
| **Observer** | Broadcast 1-a-N senza conoscere i destinatari | Non adatto a logiche di coordinamento complesse |
| **Dipendenze dirette** | Semplicità immediata | Accoppiamento; grafo di dipendenze esplosivo con N grande |
| **Event Bus** | Anonimato totale (publisher non conosce subscriber) | Debug difficile; nessun contratto esplicito |

---

## Best practice

1. **Evitare che il Mediator diventi un God Object:** se supera 300 righe, dividere in più Mediator per sotto-dominio.
2. **Definire l'interfaccia Mediator per il testing:** permette di mockare il Mediator nei test dei Colleague.
3. **Usare Mediator quando le dipendenze tra componenti sono realmente M×N** — non applicarlo quando 2-3 componenti si conoscono direttamente senza problemi.
4. **Documentare quali eventi il Mediator gestisce** — il contratto deve essere esplicito.
5. **Considerare un Event Bus** come Mediator anonimo per disaccoppiamento totale in sistemi grandi.

---

## Anti-pattern e errori comuni

1. **Mediator che contiene logica di dominio:** deve coordinare, non implementare business logic.
2. **Accoppiamento circolare:** il Mediator conosce i Colleague, ma i Colleague non devono dipendere tra loro tramite il Mediator in modo implicito.
3. **Usare Mediator per ogni comunicazione:** per due oggetti semplici, la dipendenza diretta è più chiara.

---

## Riferimenti

- *Design Patterns* — GoF, pag. 273–282
- Redux (React) — store come Mediator centralizzato per stato UI
- MVC Controller — Mediator tra View e Model

---

## Riepilogo

- Mediator centralizza le interazioni tra N oggetti, riducendo le dipendenze da N×N a N
- I Colleague comunicano solo attraverso il Mediator, non direttamente tra loro
- Rischio principale: il Mediator diventa un God Object se non si rispetta SRP
- Redux e MVC Controller sono implementazioni moderne del pattern
- Da preferire a Observer quando la logica di coordinamento è complessa

---

## Domande di verifica

1. Qual è la differenza tra Mediator e Observer?
2. Come si evita che il Mediator diventi un God Object?
3. **(Scelta multipla)** In una UI React, Redux store centralizza gli aggiornamenti di stato. Questo è un esempio di:
   - a) Observer
   - b) Singleton
   - c) Mediator ✓
   - d) Façade
4. Hai un sistema di controllo del traffico aereo con 20 aerei. Senza Mediator, quante coppie di comunicazione potenziali esistono? Con Mediator?

<details>
<summary>Risposte attese</summary>

1. Observer: un soggetto notifica i propri subscriber quando cambia stato — relazione 1-a-N. I subscriber ricevono la notifica ma non interagiscono tra loro tramite il soggetto. Mediator: oggetti multipli comunicano *attraverso* il Mediator che ha la logica di routing e coordinamento. Il Mediator può ricevere da A e decidere di notificare B, C e D con messaggi diversi.
2. Suddividere le responsabilità: un Mediator per sotto-dominio (es. `FlightCoordinator`, `GateManager`, `BaggageCoordinator` invece di un unico `AirportMediator`). Applicare SRP: il Mediator coordina, non implementa business logic. Estrarre logiche complesse in classi separate invocate dal Mediator.
3. c)
4. Senza Mediator: ogni aereo comunica con tutti gli altri → N×(N-1)/2 = 20×19/2 = **190 coppie**. Con Mediator (torre di controllo): ogni aereo comunica solo con la torre → **20 connessioni** (una per aereo). La torre gestisce tutta la coordinazione.

</details>
