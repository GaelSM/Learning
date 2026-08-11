``` mermaid
graph TD
    classDef mainHeader fill:#FFEA00,stroke:#333,stroke-width:2px,color:#000,font-weight:bold;
    classDef subNode fill:#FFE599,stroke:#333,stroke-width:1px,color:#000;
    classDef altNode fill:#EFEFEF,stroke:#333,stroke-width:1px,color:#000;

    %% NODO PRINCIPAL 1: PRINCIPIOS
    AP[Architectural Principles]:::mainHeader
    AP --> P1[Component Principles]:::subNode
    AP --> P2[Policy vs Detail]:::subNode
    AP --> P3[Coupling and Cohesion]:::subNode
    AP --> P4[Boundaries]:::subNode

    %% NODO PRINCIPAL 2: CLEAN ARCHITECTURE / DDD
    ADA[Application & Domain Architecture]:::mainHeader
    ADA --> CleanArch[Clean Architecture / Hexagonal]:::subNode
    ADA --> DDD[Domain-Driven Design]:::subNode
    ADA --> MVC[Model-View Controller]:::subNode

    %% NODO PRINCIPAL 3: ENTERPRISE PATTERNS
    EP[Enterprise Patterns]:::mainHeader
    EP --> EP1[DTOs]:::subNode
    EP --> EP2[Identity Maps]:::subNode
    EP --> EP3[Usecases]:::subNode
    EP --> EP4[Repositories]:::subNode
    EP --> EP5[Mappers]:::subNode
    EP --> EP6[Transaction Script]:::subNode
    EP --> EP7[Commands / Queries]:::subNode
    EP --> EP8[Value Objects]:::subNode
    EP --> EP9[Domain Models]:::subNode

    %% NODO PRINCIPAL 4: POSA & PATRONES ARQUITECTÓNICOS
    POSA[Architectural Patterns & POSA]:::mainHeader
    POSA --> AP1[Layered / Monolithic]:::subNode
    POSA --> AP2[Microkernel]:::subNode
    POSA --> AP3[Blackboard Pattern]:::subNode
    POSA --> AP4[CQRS]:::subNode
    POSA --> AP5[Event Sourcing]:::subNode

    %% NODO PRINCIPAL 5: ESTILOS Y SISTEMAS DISTRIBUIDOS
    AS[Architectural Styles & Distributed Systems]:::mainHeader
    AS --> AS1[Client-Server]:::subNode
    AS --> AS2[Event-Driven / Pub-Sub]:::subNode
    AS --> AS3[Microservices]:::subNode
    AS --> AS4[Serverless Architecture]:::subNode
    AS --> AS5[SOA]:::subNode
    AS --> AS6[Message Queues / Streams]:::subNode
    AS --> AS7[Peer-to-Peer]:::subNode

    %% RELACIONES ENTRE NIVELES (FLUJO RECOMENDADO)
    AP ==> ADA
    ADA ==> EP
    EP ==> POSA
    POSA ==> AS
```




