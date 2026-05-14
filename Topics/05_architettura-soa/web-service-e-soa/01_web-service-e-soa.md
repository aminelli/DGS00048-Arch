# Web Service e SOA

← [Indice SOA](../00_indice.md) | [Caratteristiche SOA →](../caratteristiche/01_caratteristiche.md)

---

## Introduzione e motivazioni

La **Service-Oriented Architecture (SOA)** è un paradigma architetturale che struttura le applicazioni come un insieme di **servizi** interoperabili, comunicanti tramite protocolli standard (SOAP, WSDL). Nata negli anni 2000 per risolvere il problema dell'integrazione di sistemi eterogenei (mainframe, ERP, legacy), SOA introduce il concetto di **contratto formale** tra servizi.

**Problema risolto:** le grandi aziende degli anni '90 avevano sistemi legacy incompatibili — SAP in ABAP, mainframe in COBOL, applicazioni Java, sistemi .NET. SOA propone un'interfaccia comune basata su XML/SOAP per farli comunicare.

---

## Concetti chiave

| Concetto | Descrizione |
|----------|-------------|
| **Web Service** | Servizio raggiungibile via HTTP che espone operazioni in XML/SOAP |
| **WSDL** | Contratto formale che descrive le operazioni, i tipi e l'endpoint |
| **SOAP** | Protocollo di messaggistica XML con envelope, header e body |
| **ESB** | Enterprise Service Bus — middleware che orchestra i servizi |
| **UDDI** | Universal Description Discovery Integration — registro dei servizi |
| **Orchestrazione** | Un processo centrale coordina i web service |

---

## Come funziona

```mermaid
flowchart TB
    subgraph Client
        APP[Client Application]
    end

    subgraph ESB - Enterprise Service Bus
        ORK[Orchestration\nEngine]
        TR[Transformation\nXML ↔ XML]
        RUT[Routing\nRouter]
        MON[Monitoring\nAudit Log]
    end

    subgraph Servizi
        SVC1[CustomerService\nWSDL/SOAP]
        SVC2[OrderService\nWSDL/SOAP]
        SVC3[LegacyERP\nSOAP Adapter]
        SVC4[PaymentGateway\nSOAP]
    end

    subgraph Service Registry
        REG[(UDDI Registry\nService Catalog)]
    end

    APP -->|SOAP Request| ORK
    ORK --> TR --> RUT
    RUT --> SVC1 & SVC2 & SVC3 & SVC4
    ORK <--> REG
    MON -.->|Log| ORK

    style ESB - Enterprise Service Bus fill:#fff3cd
    style Service Registry fill:#d4edda
```

---

## Esempi di codice

```java
// *** SOAP Web Service in Java (JAX-WS) ***
// Il contratto WSDL viene generato automaticamente dalle annotazioni

@WebService(
    serviceName     = "CustomerService",
    portName        = "CustomerPort",
    targetNamespace = "http://services.example.com/customer"
)
public class CustomerServiceImpl {

    // Ogni metodo annotato diventa un'operazione nel WSDL
    @WebMethod(operationName = "getCustomerById")
    @WebResult(name = "customer")
    public CustomerResponse getCustomerById(
            @WebParam(name = "customerId") String customerId) {

        // La logica di business è qui — l'interfaccia SOAP è un wrapper
        Customer customer = customerRepository.findById(customerId)
            .orElseThrow(() -> new CustomerNotFoundException(customerId));

        return CustomerResponse.from(customer);
    }

    @WebMethod(operationName = "updateCustomerAddress")
    public void updateCustomerAddress(
            @WebParam(name = "customerId") String customerId,
            @WebParam(name = "address")    AddressRequest newAddress) {

        customerService.updateAddress(customerId, Address.of(newAddress));
    }
}

// *** WSDL generato (estratto) — definisce il contratto formale ***
/*
<wsdl:definitions xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/"
                  targetNamespace="http://services.example.com/customer">

  <!-- Tipi di dati XSD -->
  <wsdl:types>
    <xs:schema>
      <xs:element name="getCustomerById">
        <xs:complexType>
          <xs:sequence>
            <xs:element name="customerId" type="xs:string"/>
          </xs:sequence>
        </xs:complexType>
      </xs:element>
    </xs:schema>
  </wsdl:types>

  <!-- Messaggi: request + response -->
  <wsdl:message name="getCustomerByIdRequest">
    <wsdl:part name="parameters" element="tns:getCustomerById"/>
  </wsdl:message>

  <!-- Port Type: interfaccia astratta delle operazioni -->
  <wsdl:portType name="CustomerPortType">
    <wsdl:operation name="getCustomerById">
      <wsdl:input  message="tns:getCustomerByIdRequest"/>
      <wsdl:output message="tns:getCustomerByIdResponse"/>
    </wsdl:operation>
  </wsdl:portType>

  <!-- Binding: protocollo concreto (SOAP 1.1) -->
  <wsdl:binding name="CustomerPortBinding" type="tns:CustomerPortType">
    <soap:binding style="document" transport="http://schemas.xmlsoap.org/soap/http"/>
  </wsdl:binding>

  <!-- Endpoint fisico -->
  <wsdl:service name="CustomerService">
    <wsdl:port name="CustomerPort" binding="tns:CustomerPortBinding">
      <soap:address location="http://api.example.com/services/CustomerService"/>
    </wsdl:port>
  </wsdl:service>
</wsdl:definitions>
*/

// *** Client SOAP generato da WSDL (JAX-WS) ***
// wsimport genera automaticamente le classi client dal WSDL
public class CustomerServiceClient {

    public CustomerResponse getCustomer(String customerId) {
        // JAX-WS gestisce la serializzazione SOAP XML automaticamente
        CustomerService service = new CustomerService(
            new URL("http://api.example.com/services/CustomerService?wsdl"));
        CustomerPortType port = service.getCustomerPort();

        return port.getCustomerById(customerId);  // transparent SOAP call
    }
}
```

---

## Caso d'uso reale

**Contesto:** integrazione bancaria core — anni 2000/2010.  
Le banche italiane degli anni 2000 usavano SOA per integrare sistemi eterogenei: il core banking IBM in COBOL esponeva i dati dei conti tramite un SOAP Adapter sull'ESB; il sistema CRM (Siebel) consumava il CustomerService; il sistema di bonifici chiamava il TransactionService. L'ESB (IBM WebSphere MQ, TIBCO BusinessWorks) orchestrava i flussi, trasformava i messaggi XML tra i diversi formati e garantiva l'audit trail di ogni operazione. Migliaia di messaggi SOAP al giorno, reliability garantita dall'ESB.

---

## Confronto SOAP/SOA vs REST/API

| Aspetto | SOAP/SOA | REST/HTTP+JSON |
|---------|----------|----------------|
| **Contratto** | WSDL formale e validato | OpenAPI/Swagger (informale) |
| **Protocollo** | SOAP su HTTP, JMS, SMTP | HTTP |
| **Formato** | XML verboso | JSON leggero |
| **Tool gen.** | wsimport, axis2 | OpenAPI generators |
| **Interoperabilità** | ✅ Massima (WS-*) | ✅ Buona (standard HTTP) |
| **Performance** | ❌ Overhead XML | ✅ Leggero |
| **Security** | WS-Security (ricco) | JWT/OAuth2 |
| **Use case** | Enterprise legacy, B2B | Web, mobile, microservizi |

---

## Best practice

1. **Contratto WSDL first** — definire il WSDL prima di scrivere il codice.
2. **Versioning del contratto** — usare namespace versionati (`v1`, `v2`) per evoluzione retrocompatibile.
3. **Separare interfaccia da implementazione** — il WSDL è il contratto; l'implementazione è nascosta.
4. **WS-Security per autenticazione** — UsernameToken o X.509 certificate per servizi B2B.
5. **Timeout e retry nel client** — un web service lento non deve bloccare il client indefinitamente.

---

## Anti-pattern e errori comuni

1. **God Service:** un singolo web service con 50 operazioni — violazione del Single Responsibility.
2. **ESB come collo di bottiglia:** tutto il traffico passa per l'ESB → single point of failure e bottleneck di performance.
3. **Dipendenza dal WSDL concreto:** client che dipende dai dettagli implementativi del WSDL invece dell'interfaccia astratta → fragilità ai cambiamenti.

---

## Riferimenti

- W3C WSDL 2.0 Specification — w3.org/TR/wsdl20
- JAX-WS Reference Implementation — metro.java.net
- *SOA: Principles of Service Design* — Thomas Erl, Prentice Hall
- IBM Redbooks — "WebSphere ESB"

---

## Riepilogo

- SOA: architettura a servizi con contratti formali WSDL/SOAP
- ESB: orchestratore centralizzato per routing, trasformazione, monitoring
- WSDL: contratto formale che descrive operazioni, tipi e endpoint
- SOAP: protocollo XML su HTTP/JMS — verboso ma ricco di funzionalità enterprise
- Nato per integrare sistemi legacy eterogenei; oggi superato in parte da REST/microservizi

---

## Domande di verifica

1. Qual è il ruolo del WSDL in un'architettura SOA?
2. Perché l'ESB può diventare un anti-pattern se mal utilizzato?
3. **(Scelta multipla)** Il formato dei messaggi in SOAP è:
   - a) JSON
   - b) XML con struttura Envelope/Header/Body ✓
   - c) Protobuf
   - d) Plain text
4. Un sistema bancario legacy usa SOAP per esporre il saldo dei conti. Il team vuole aggiungere una nuova operazione `getTransactionHistory` senza rompere i client esistenti. Come gestiresti il versioning del contratto WSDL?

<details>
<summary>Risposte attese</summary>

1. Il WSDL (Web Services Description Language) è il **contratto formale** di un web service. Descrive: (1) le **operazioni** disponibili (es. `getCustomerById`, `updateAddress`); (2) i **tipi di dati** degli input e output (XSD schema); (3) il **binding** — come le operazioni si mappano al protocollo (SOAP 1.1 o 1.2); (4) l'**endpoint** fisico del servizio (URL). Il WSDL permette a strumenti come `wsimport` di generare automaticamente le classi client — il consumatore del servizio non deve conoscere l'implementazione, solo il contratto. È l'equivalente dell'interfaccia Java ma per sistemi distribuiti e cross-platform.
2. L'ESB centralizza routing, trasformazione, orchestrazione e monitoring. Se mal progettato: (1) tutto il traffico passa per l'ESB → bottleneck di performance; (2) ogni cambio di routing o trasformazione richiede un deploy dell'ESB → release lente; (3) logic di business finisce nell'ESB invece che nei servizi → violazione della separazione delle responsabilità; (4) single point of failure — se l'ESB va down, tutto il sistema si ferma. L'ESB è utile per integrazione legacy; diventa un problema quando viene usato come "orchestratore di tutto" anche per servizi che potrebbero comunicare direttamente.
3. b)
4. Strategia di versioning WSDL: (1) **Namespace versionato:** creare il nuovo contratto con namespace `http://services.bank.com/account/v2` invece di modificare `v1`. I client `v1` continuano a funzionare inalterati. (2) **Nuovo endpoint** (opzionale): `http://api.bank.com/services/AccountService_v2` oppure mantenere lo stesso endpoint e gestire la versione nel namespace. (3) **WSDL v2** aggiunge solo `getTransactionHistory` — retrocompatibile. (4) Piano di deprecazione: mantenere entrambe le versioni per un periodo definito (es. 12 mesi), documentare la data di dismissione di `v1`, contattare i team che la usano per la migrazione. (5) WS-Policy: aggiungere una policy di deprecazione nel WSDL `v1` per avvisare automaticamente i client.

</details>
