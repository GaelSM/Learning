The Gang of Four (GoF) design patterns are a set of 23 design patterns for object-oriented software development that were first described in the book ***Design Patterns: Elements of Reusable Object-Oriented Software*** by Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides (also known as the Gang of Four).

## **Classification**
GoF Design Patterns are divided into three categories:

-  **Creational patterns.** Provide object creation mechanisms that increase flexibility and reuse of existing code.
-  **Structural patterns.** Explain how to assemble objects and classes into larger structures, while keeping these structures flexible and efficient.
-  **Behavioral patterns.** Take care of effective communication and the assignment of responsibilities between object.

## **Creational Design Patterns**

| **Pattern Name** | **Description**                                                                                                                                                                                          |
| :--------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Singleton        | Ensures that a class has _only one instance_ and provides a _global point of access_ to that instance. Useful for managing shared resources or configurations.                                           |
| Factory          | Defines an interface for creating an object, but lets _subclasses decide which class to instantiate_. It centralizes object creation while allowing flexibility for different product types.             |
| Abstract Factory | Provides an interface for creating _families of related or dependent objects_ without specifying their concrete classes. It’s a “factory of factories.”                                                  |
| Builder          | Separates the _construction of a complex object_ from its representation, allowing the _same construction process to create different representations_. Ideal for objects with many optional parameters. |
| Prototype        | Creates new objects by _copying an existing object_ (the prototype) instead of creating new instances from scratch. This is often more efficient for complex object creation.                            |
## **Structural Design Patterns**

| **Pattern Name** | **Description**                                                                                                                                                                   |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Adapter          | Allows _two incompatible interfaces to work together_ by wrapping one around the other. It acts as a bridge between disparate systems.                                            |
| Composite        | Composes objects into _tree structures to represent part-whole hierarchies_. Clients can treat individual objects and compositions of objects uniformly, simplifying client code. |
| Proxy            | Provides a _surrogate or placeholder for another object to control access to it_. This can be for security, lazy loading, remote access, or logging.                              |
| Flyweight        | Minimizes memory usage by _sharing as much data as possible with other similar objects_. It’s used for large numbers of fine-grained objects, like characters in a text editor.   |
| Facade           | Provides _simplified, high-level interface to a complex subsystem_. It hides the complexity of a system from the client.                                                          |
| Bridge           | _Decouples an abstraction from its implementation_, allowing them to vary independently. This is useful when both the abstraction and its implementation can change.              |
| Decorator        | _Attaches new responsibilities to an object dynamically_, providing a flexible alternative to subclassing for extending functionality. It wraps an object to add new behaviors.   |
## **Behavioral Design Patterns**

| **Pattern Name**        | **Description**                                                                                                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Template Method         | Defines the skeleton of _an algorithm in an operation_, deferring some steps to subclasses. It lets subclasses redefine certain steps without changing the algorithm’s structure.           |
| Mediator                | Defines an object that _encapsulates how a set of objects interact_, reducing direct dependencies between them. It promotes loose coupling by centralizing communication.                   |
| Chain of Responsibility | Avoids coupling the sender of a request to its receiver by giving _multiple objects a chance to handle the request_. The request is passed along a chain until an object handles it.        |
| Observer                | Defines a _one-to-many dependency_ between objects so that when one object changes state, all its dependents are notified and updated automatically. Key for event-driven systems.          |
| Strategy                | Defines a _family of algorithms_, encapsulates each one, and makes them interchangeable. It allows the algorithm to vary independently from clients that use it.                            |
| Command                 | Encapsulates a _request as an object_, thereby allowing for parameterization of clients with different requests, queuing, logging, or support for undoable operations.                      |
| State                   | Allows an object to alter its _behavior when its internal state changes_. The object will appear to change its class based on its state.                                                    |
| Visitor                 | Represents an _operation to be performed on the elements of an object structure_. It lets you define a new operation without changing the classes of the elements on which it operates.     |
| Interpreter             | Given a language, defines a representation for its _grammar_ along with an interpreter that uses the representation to interpret sentences in the language.                                 |
| Iterator                | Provides a _standard way to access the elements of an aggregate object sequentially_ without exposing its underlying representation.                                                        |
| Memento                 | Captures and _externalizes an object’s internal state_ without violating encapsulation, so that the object can be restored to this state later. Useful for undo mechanisms or saving states |
