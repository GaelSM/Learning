## **Terminology**

> **Domain**. It is the real-world problem area or subject matter your application is built to handle. It is the specific industry, environment, or the field of activity that the software supports (e.g., healthcare, online retail, banking, logistics, flight booking). It matters, because your code should use the same language, rules, and logic that real-world experts in that industry use.
> 
> **Business Intent**. It is the ultimate goal, purpose, or reason why the software exists. It defines what business value the application delivers to it users or owners.
> 
> **Use Cases**. A use case is a specific action or task that a user (or another system) performs within the application to achieve a meaningful result. It represents a single business capability (e.g., `BookAppointment`, `CancelOrder`, `GenerateInvoice`, `RegisterNewPatient`).
> 
> **Business Rules**. They are the core logic, constraints, and calculations that govern how your business operates. They dictate how data is validated, processed, and transformed to ensure the business functions correctly and legally (e.g., calculating interest, validating an order minimum, checking age limits).

## **Screaming Architecture**
An architecture should visibly "scream" the ***domain*** and ***business intent of the application***, not the framework or tools used to build it. When looking at the top-level directory structure, you should immediately recognize whether the project is a healthcare system, and e-commerce store, or an accounting application rather than seeing a generic framework template. Architectures are not about frameworks; frameworks are choices to be deferred. The architecture should center on ***use cases*** so the system's purpose remains obvious.

## **Clean Architecture**
It is a unified architecture pattern that combines earlier architectures (Hexagonal Architecture, DCI, BCE) into a single concentric-ring model.

All those previous architectures are very similar, they all have the same objective, which is the separation of concerns, and each of them produces systems that have the following characteristics:

- **Independent of frameworks**. This allows you to use frameworks as tools, rather than forcing you to cram your system into their limited constraints.
- **Testable**. The business rules can be tested without the UI, database, web server, or any other external element.
- **Independent of the UI**. UI can change easily, without changing the rest of the system.
- **Independent of the database**. You can swap out DBMS.
- **Independent of any external agency**. In fact, your business rules don't know anything at all about the interfaces to the outside world.

![](../../assets/images/Pasted%20image%2020260810195803.png)
#### The dependency rule

> ***Dependency Rule**: Source code dependencies must point only inward, toward higher-level policies.*

The concentric circles represent different areas of software. The outermost circle consists of low-level concrete details. As you move inward, the software grows more abstract and encapsulates higher-level policies. The innermost circle is the most general and highest level.

In particular, the name of something declared in an outer circle must not be mentioned by the code in an inner circle (that includes functions, classes, variables, or any other named software entity).
#### Entities
Encapsulate ***enterprise-wide business rules*** (if you don't have an enterprise and are writing just a single application, then theses entities are the ***business objects of the application***). An entity can be an object with methods, or it can be a set of data structures and functions. They are the least likely to change when something external changes.
#### Use cases
It encapsulates and implements all of the ***use cases*** of the system. These use cases orchestrate the flow of data to and from the entities, and direct those entities to use their business rules to achieve goals of the use case.

We do not expect changes in this layer to affect the entities. We also do not expect this layer to be affected by changes to externalities (like database, UI, frameworks).
#### Interface adapters
It is a set of ***adapters that convert data*** from the format most convenient for the use cases and entities, to the format most convenient for some external agency (like database or the web) and vice versa.
#### Frameworks and drivers
It is generally composed of frameworks and tools (like database and the web framework). In this layer is where all the details go.

## **Screaming Architecture + Clean Architecture Files Structure**
```
src/
└── [feature-name]/ ──────────────────────────────────────────► [ SCREAMING FEATURE DOMAIN ]
    │                                                           (e.g., orders, catalog, billing)
    ├── domain/ ────────────────► Entities
    │   │                         (Enterprise Business Rules)
    │   ├── *.entity.ts
    │   └── *.repository.ts
    │
    ├── use-cases/ ─────────────► Use Cases
    │   │                         (Application Business Rules)
    │   └── *.usecase.ts
    │
    └── infrastructure/ ────────► Interface Adapters / Frameworks & Drivers
        ├── *.controller.ts       (Interface Adapters)
        ├── *.gateway.ts          (Interface Adapters)
        └── *.ui.tsx / *.db.ts    (Frameworks & Drivers)

```