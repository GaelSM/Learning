Architectural patterns are reusable solutions to common software architecture problems by providing proven templates for system design and structure.

## **Monolith**
Structures the application as a single deployable/executable component that uses a single database. The component contains all of the application's subdomains. Since there's a single component, all operations are local.
![Monolith Style](../../assets/images/ap-monolith.png)

## **Twelve Factor Apps**
Methodology for building software-as-a-service apps, this methodology can be applied to apps written in any programming language, and which use any combination of backing services.
#### 1. Codebase
One codebase tracked in revision control, many deploys.
![Codebase](../../assets/images/ap-codebase.png)

All assets related to an application are stored in a source code repository that is accessible to development, testing, and system administration staff, as well as to all automation scripts that are part of the CI/CD processes.
#### 2. Dependencies
Explicitly declare and isolate dependencies.
![Dependencies](../../assets/images/ap-dependencies.png)

External artifacts should be referenced in a dependencies manifest loaded into memory at development, testing, and production runtime. Avoid storing artifacts along with source code in the source code repository.
#### 3. Config
Store config in the environment.
![Config](../../assets/images/ap-config.png)

Configuration information is injected into the runtime environment as environment variables or as settings defined in an independent configuration file.
#### 4. Backing Services
Treat backing services as attached resources.
![Backing Services](../../assets/images/ap-backingServices.png)
#### 5. Build, Release, Run
Strictly separate build and run stages.
![Build, Release, Run](../../assets/images/ap-buildReleaseRun.png)

Breaks the deployment process down into three replicable stages that can be instantiated at any time.
-  **Build**. Code is retrieved from the source code manage system and built/compiled into artifacts stored in an artifact repository.
-  **Release**. Apply configurations.
-  **Run**. The application and its dependencies are deployed into the newly provisioned runtime environment.
#### 6. Processes
Execute the app as one or more stateless processes.
![](../../assets/images/Pasted%20image%2020260627184148.png)

Run the application as a collection of stateless processes. This means that no single process keeps track of the state of another process and that no process keeps track of information such as session or workflow status.
#### 7. Port binding
Export services via port binding.
![](../../assets/images/Pasted%20image%2020260627184248.png)

A service or application is identifiable to the network by port number, not a domain name.
#### 8. Concurrency
Scale-out via the process mode.
![](../../assets/images/Pasted%20image%2020260627184332.png)

Organize processes according to their purpose and then separate those processes so that they can be scaled up and down according to need.
#### 9. Disposability
Maximize robustness with fast startup and graceful shutdown.

Applications should start and stop gracefully. This means doing all the required "housekeeping" before an application is made accessible to consumers. For example, a graceful startup will ensure that all database connections and access to other network resources are operational. Also, any other configuration work that needs to take place has taken place.

In terms of shutdown, disposability advocates ensuring that all database connections and other network resources are terminated properly and that all shutdown activity is logged,
#### 10. Development/Production Parity
Keep development, staging, and production as similar as possible.
![](../../assets/images/Pasted%20image%2020260627185100.png)

All deployment paths are similar yet independent and that no deployment "leapfrogs" into another deployment target. The parity ensures the same deployment process for production as it does development.
#### 11. Logs
Treat logs as event streams.
![](../../assets/images/Pasted%20image%2020260627185736.png)

Sending log data in a stream that a variety of interested consumers can access. The process for routing log data needs to be separate from processing log data.
#### 12. Admin Processes
Run admin/management tasks as one-off processes.

## **Service-Oriented Architecture (SOA)**
Software development method that uses independent software components called **services** to build business applications.

- Each service provides a distinct business capability.
- Services can communicate with each other across different platforms and programming languages.
- The primary goal is re-usability, instead of rewriting code for common functions across multiple apps, developers create one service and reuse it.

#### Core Principles

- **Interoperability:** Services use standard description documents so they can be run by any system, regardless of the underlying platform or coding language.
- **Loose Coupling:** Services are designed with minimal dependencies on external resources and are ideally stateless (retaining no information from past sessions).
- **Abstraction:** The internal logic of a service is hidden. Users only need to know what it does and how to call it via its service contract.
- **Granularity:** Services should have an appropriate size and scope, ideally packing exactly one discrete business function per service.

#### Key Components

- **Service:** The basic building block. It contains the implementation (the code), the contract (the terms, cost, and rules), and the interface (how other systems connect to it).
- **Service Provider:** The entity that creates, maintains, and hosts the service.
- **Service Consumer:** The system, application, or other service that requests and uses the service.
- **Service Registry:** A network directory where providers store service descriptions so consumers can easily discover them.

#### Enterprise Service Bus (ESB)
Centralized software tool used in SOA to handle communication between multiple services and consumers. It routes requests to the correct service and transforms data into formats compatible with different underlying technologies.

#### Limitations

- Limited scalability when services share too many resources.
- High complexity due to growing inter-dependencies.
- Single point of failure, if a centralized ESB goes down, the entire system's communication breaks.

#### SOA vs Microservices
Microservices architecture is an evolution of SOA designed for modern cloud environments.

- **Granularity.** Microservices are much smaller and more fine-grained than SOA services.
- **Data Sharing.** SOA favors sharing resources/databases, whereas microservices favor data duplication so each service is completely independent.
- **Decentralization.** Microservices communicate directly through lightweight APIs, removing the need for a centralized ESB (eliminating that single point of failure).

## **Microservices**
Structures the application as a collection of small, independently deployable and loosely coupled services. The application is split by business capabilities (subdomains). Each service consists of one or more subdomains. Each subdomain is part of a single service except for shared library subdomains that are used by multiple services. A service is owned by the team (or teams).
![](../../assets/images/Pasted%20image%2020260627210606.png)

An API Gateway is typically the application's entry point. Some system operations will be local to a single service, while others will be distributed across multiple services. A distributed system operation is implemented using the service collaboration patterns.

#### Core Operational Pillars
To successfully run a microservices architecture, there are several absolute requirements:

- **Database per Service:** To maintain strict loose coupling, each microservice must own its private database. No outside service can read or write to another service's database directly; they must interact strictly via APIs.
- **API Gateway:** Acting as the single point of entry for clients, the API gateway accepts incoming requests and routes them to the correct downstream backend microservices.
- **Independent CI/CD Pipelines:** Each service must live in its own source code repository and have its own automated deployment pipeline. Teams should be able to push updates to production multiple times a day without coordinating with other teams.

#### Benefits

- **Team Autonomy:** Small, cross-functional teams take full ownership of one or a few services. They can develop, test, and deploy independently, drastically increasing engineering velocity.
- **Polyglot Technology Stacks:** Teams are free to choose the best programming language, database system, or framework for their specific service's workload.
- **Granular Scalability & Isolation:** If a single feature experiences a massive surge in traffic, you can scale up only that service, rather than duplication of the entire application. It also improves fault isolation, if one services fails, others are still working,

#### Complexities and Drawbacks
While microservices solve organizational scale problems, they introduce major distributed systems challenges:

- **Data Consistency & Complex Transactions:** Because each service has its own database, you lose traditional database ACID transactions across the app. Complex operations spanning multiple services must rely on complex patterns like Sagas (a sequence of local transactions using asynchronous messaging) to achieve eventual consistency.
- **Network & Runtime Coupling:** Microservices rely heavily on the network to talk to each other (via REST APIs, gRPC, or message brokers). This introduces network latency, security considerations, and complex debugging scenarios when an error spans across 5 different services.
- **Operational Overhead:** Managing dozens or hundreds of moving parts requires heavy investment in cloud-native infrastructure, automated testing, container orchestration (like Kubernetes), and robust observability tools (log aggregation, distributed tracing, and metrics).

## **Assemblage: Microservice Architecture Definition Process**
The input to the architecture definition process consists of the application’s requirements (user stories/scenarios), non-functional requirements, wireframes, etc. The output of the process is a service architecture, which consists of the services, and their responsibilities, APIs, and collaborations.
![Assemble](../../assets/images/ap-assemble.png)

The architecture definition process consists of the following steps:
#### 1.Discovering system operations
#### 2.Defining subdomains
#### 3.Designing services and their collaborations
#### 4.Evaluating a microservice architecture
#### 5.Refactoring a microservice architecture