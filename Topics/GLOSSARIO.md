# Glossario — Architetture Software

Glossario alfabetico di tutti i termini tecnici e acronimi usati nel corso.  
Per ogni termine è indicata la **tematica** di appartenenza e una **definizione** concisa.

---

## A

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Abstract Factory | — | Pattern creazionale che fornisce un'interfaccia per creare famiglie di oggetti correlati senza specificarne le classi concrete. | OOP |
| Adapter | — | Pattern strutturale che converte l'interfaccia di una classe in un'altra interfaccia attesa dal client. | OOP |
| Aggregate | — | In DDD, cluster di oggetti di dominio (Entity + Value Object) trattato come unità atomica di consistenza. | DDD |
| API Gateway | — | Punto di ingresso unico per i client in un'architettura Microservices; gestisce routing, autenticazione, rate limiting. | Microservices |
| Architecture Development Method | ADM | Metodo iterativo di TOGAF per sviluppare e gestire l'architettura enterprise attraverso fasi cicliche. | Enterprise |

## B

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Backend for Frontend | BFF | Pattern che prevede un API Gateway dedicato per ogni tipo di client (mobile, web, desktop). | Microservices |
| Blue-Green Deployment | — | Tecnica di rilascio che mantiene due ambienti identici (blue=prod, green=staging) per ridurre i downtime. | Microservices |
| Bounded Context | — | In DDD, confine esplicito entro cui un modello di dominio è valido e coerente; ogni BC ha il proprio ubiquitous language. | DDD |
| Bridge | — | Pattern strutturale che separa un'astrazione dalla sua implementazione, permettendo a entrambe di variare indipendentemente. | OOP |
| Broker | — | Intermediario che riceve messaggi da produttori e li instrada verso consumatori; tipico delle architetture Event-Driven. | Event-Driven / Messaging |
| Bulkhead | — | Pattern di resilienza che isola le risorse di ogni servizio in compartimenti stagni per evitare cascata di fallimenti. | Microservices |
| Builder | — | Pattern creazionale che separa la costruzione di un oggetto complesso dalla sua rappresentazione finale. | OOP |

## C

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Canary Release | — | Rilascio graduale di una nuova versione a un sottoinsieme di utenti per validarne il comportamento. | Microservices |
| Canonical Data Model | CDM | Schema di dati neutro condiviso tra i servizi SOA per evitare accoppiamenti stretti tra formati proprietari. | SOA |
| Chain of Responsibility | — | Pattern comportamentale che passa una richiesta lungo una catena di handler fino a quando uno la elabora. | OOP |
| Circuit Breaker | — | Pattern di resilienza che interrompe le chiamate verso un servizio non disponibile per evitare timeout a cascata. | Microservices |
| Command | — | Pattern comportamentale che incapsula una richiesta come oggetto, permettendo parametrizzazione, accodamento e undo. | OOP |
| Command Message | — | Tipo di messaggio che istruisce il ricevitore a eseguire un'azione. Differisce dall'Event Message in semantica e direzione. | Messaging |
| Composite | — | Pattern strutturale che tratta oggetti singoli e composizioni di oggetti in modo uniforme tramite strutture ad albero. | OOP |
| Context Map | — | In DDD, documento/diagramma che descrive le relazioni tra i Bounded Context di un sistema. | DDD |
| CQRS | Command Query Responsibility Segregation | Pattern architetturale che separa il modello di lettura (Query) da quello di scrittura (Command). | Microservices / DDD |

## D

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Decorator | — | Pattern strutturale che aggiunge responsabilità a un oggetto dinamicamente, come alternativa alla sottoclassificazione. | OOP |
| Dependency Inversion Principle | DIP | Principio SOLID: i moduli di alto livello non devono dipendere da quelli di basso livello; entrambi devono dipendere da astrazioni. | OOP |
| Domain Event | — | Evento che rappresenta qualcosa di rilevante accaduto nel dominio; usato in DDD per comunicare tra Bounded Context. | DDD |
| Domain Service | — | In DDD, servizio che contiene logica di dominio non appartenente naturalmente a nessuna Entity o Value Object. | DDD |

## E

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Entity | — | In DDD, oggetto di dominio con identità propria che persiste nel tempo; si distingue dal Value Object per avere un ID. | DDD |
| Event Broker | — | Componente che riceve eventi e li instrada verso i subscriber senza logica orchestrativa; tipico della coreografia. | Event-Driven |
| Event Mediator | — | Componente che riceve eventi e coordina attivamente le risposte verso altri servizi; tipico dell'orchestrazione. | Event-Driven |
| Event Message | — | Tipo di messaggio che notifica che qualcosa è accaduto. Non implica un'azione specifica nel ricevitore. | Messaging |
| Event Sourcing | — | Pattern in cui lo stato di un'entità è derivato da una sequenza immutabile di eventi storici. | DDD / Microservices |

## F

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Façade | — | Pattern strutturale che fornisce un'interfaccia semplificata a un sottosistema complesso. | OOP |
| Factory Method | — | Pattern creazionale che definisce un'interfaccia per creare un oggetto, lasciando alle sottoclassi la scelta della classe concreta. | OOP |
| Feature Toggle | — | Tecnica che permette di abilitare/disabilitare funzionalità a runtime senza rilasciare nuovo codice. | Microservices |
| Flyweight | — | Pattern strutturale che condivide efficientemente oggetti simili per ridurre l'uso di memoria. | OOP |

## I

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Interface Segregation Principle | ISP | Principio SOLID: i client non devono essere forzati a dipendere da metodi che non usano; meglio interfacce specifiche. | OOP |
| Iterator | — | Pattern comportamentale che fornisce un modo per accedere sequenzialmente agli elementi di una collezione senza esporne la struttura interna. | OOP |

## L

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Liskov Substitution Principle | LSP | Principio SOLID: gli oggetti di una sottoclasse devono poter sostituire quelli della superclasse senza alterare il comportamento del programma. | OOP |
| Loose Coupling | — | Caratteristica di un sistema in cui i componenti hanno dipendenze minime l'uno dall'altro; facilita modifiche e scalabilità indipendente. | Generale |

## M

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Mediator | — | Pattern comportamentale che centralizza le comunicazioni tra oggetti, riducendo le dipendenze dirette. | OOP |
| Memento | — | Pattern comportamentale che cattura lo stato interno di un oggetto per ripristinarlo in seguito, senza violare l'incapsulamento. | OOP |
| Message Bus | — | Canale condiviso che permette a più produttori e consumatori di comunicare senza conoscersi direttamente. | Messaging |
| Message Endpoint | — | Astrazione che rappresenta il punto di connessione di un'applicazione a un canale di messaggistica. | Messaging |
| Message Filter | — | Pattern che seleziona solo i messaggi di interesse per un consumatore, ignorando quelli non rilevanti. | Messaging |
| Message Router | — | Pattern che instrada i messaggi verso canali diversi in base al contenuto o al contesto del messaggio. | Messaging |
| Microservices | — | Stile architetturale che struttura un'applicazione come un insieme di servizi piccoli, indipendenti e deployabili separatamente. | Microservices |
| Monitor Object | — | Pattern di concorrenza che sincronizza l'esecuzione di metodi concorrenti su un oggetto, esponendo un'interfaccia thread-safe. | OOP |

## O

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Observer | — | Pattern comportamentale che definisce una dipendenza one-to-many tra oggetti: quando uno cambia stato, tutti i dipendenti vengono notificati. | OOP |
| Open/Closed Principle | OCP | Principio SOLID: le entità software devono essere aperte all'estensione ma chiuse alla modifica. | OOP |

## P

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Pipe and Filter | — | Pattern architetturale che struttura il processing come una catena di filtri collegati da canali (pipe). | Messaging |
| Point-to-Point Channel | — | Canale di messaggistica che garantisce che un messaggio venga consegnato a un solo consumatore. | Messaging |
| Prototype | — | Pattern creazionale che crea nuovi oggetti copiando un'istanza esistente (prototipo). | OOP |
| Proxy | — | Pattern strutturale che fornisce un surrogato o segnaposto per un altro oggetto per controllarne l'accesso. | OOP |
| Publish-Subscribe | Pub/Sub | Pattern in cui i produttori pubblicano messaggi su un canale e tutti i subscriber registrati li ricevono. | Messaging / Event-Driven |

## R

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Repository | — | In DDD, astrazione che simula una collezione in-memory di oggetti di dominio, nascondendo i dettagli di persistenza. | DDD |
| Request-Reply | — | Pattern di messaggistica che simula una comunicazione sincrona su canali asincroni tramite un correlation ID. | Messaging |

## S

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Saga | — | Pattern per gestire le transazioni distribuite in Microservices tramite una sequenza di transazioni locali compensabili. | Microservices |
| Service Mesh | — | Infrastruttura che gestisce la comunicazione tra microservizi (load balancing, discovery, sicurezza, osservabilità) a livello di piattaforma. | Microservices |
| Sidecar | — | Pattern in cui un container aggiuntivo affianca il container principale per fornire funzionalità trasversali (logging, proxy, config). | Microservices |
| Singleton | — | Pattern creazionale che garantisce che una classe abbia una sola istanza e fornisce un punto di accesso globale. | OOP |
| Single Responsibility Principle | SRP | Principio SOLID: una classe deve avere una sola ragione per cambiare, ovvero un'unica responsabilità. | OOP |
| SOA | Service-Oriented Architecture | Stile architetturale che struttura l'applicazione come un insieme di servizi interoperabili e riusabili, esposti tramite interfacce standard. | SOA |
| SOLID | — | Acronimo dei 5 principi OOP di Robert C. Martin: SRP, OCP, LSP, ISP, DIP. | OOP |
| State | — | Pattern comportamentale che permette a un oggetto di cambiare il proprio comportamento quando il suo stato interno cambia. | OOP |
| Strategy | — | Pattern comportamentale che definisce una famiglia di algoritmi intercambiabili, incapsulando ciascuno in una classe separata. | OOP |
| Strangler Fig | — | Pattern di migrazione che sostituisce progressivamente un sistema legacy con nuovi servizi, avvolgendolo come una pianta rampicante. | Microservices |

## T

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Template Method | — | Pattern comportamentale che definisce lo scheletro di un algoritmo in una classe base, lasciando alle sottoclassi l'implementazione di alcuni passi. | OOP |
| Thread Pool | — | Pattern di concorrenza che gestisce un pool di thread riusabili per eseguire task, evitando il costo di creazione/distruzione ripetuta. | OOP |
| TOGAF | The Open Group Architecture Framework | Framework enterprise per lo sviluppo, gestione e governance dell'architettura IT di un'organizzazione; si basa sull'ADM. | Enterprise |

## U

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Ubiquitous Language | — | In DDD, linguaggio condiviso tra sviluppatori e domain expert, usato nel codice, nei documenti e nelle conversazioni all'interno di un Bounded Context. | DDD |
| UDDI | Universal Description, Discovery and Integration | Standard per la pubblicazione e la scoperta di Web Service in un registro centralizzato; usato in architetture SOA. | SOA |

## V

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Value Object | — | In DDD, oggetto di dominio senza identità propria; è definito dai suoi attributi e deve essere immutabile. | DDD |
| Visitor | — | Pattern comportamentale che permette di aggiungere operazioni a una gerarchia di oggetti senza modificarla. | OOP |

## W

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| WSDL | Web Services Description Language | Linguaggio XML per descrivere le interfacce di un Web Service SOAP: operazioni, messaggi, tipi di dati e binding. | SOA |

## Z

| Termine | Acronimo | Definizione | Tematica |
|---------|----------|-------------|----------|
| Zachman Framework | — | Framework enterprise che organizza la descrizione dell'architettura in una matrice bidimensionale: 6 interrogative (What, How, Where, Who, When, Why) × 6 livelli di stakeholder. | Enterprise |
