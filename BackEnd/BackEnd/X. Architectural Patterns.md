Architectural patterns are reusable solutions to common software architecture problems by providing proven templates for system design and structure.
## **Monolith**
Structures the application as a single deploy-able/executable component that uses a single database. The component contains all of the application's subdomains. Since there's a single component, all operations are local.
![Monolith Style](Learning/assets/images/ap-monolith.png)
## **Twelve Factor Apps**
Methodology for building software-as-a-service apps, this methodology can be applied to apps written in any programming language, and which use any combination of backing services.
#### 1. Codebase
One codebase tracked in revision control, many deploys.
![Codebase](Learning/assets/images/ap-codebase.png)
The codebase principle states that all assets related to an application are stored in a source code repository that is accessible to development, testing, and system administration staff. The source code repository is also accessible to all automation scripts that are part of the Continuous Integration/Continuous Delivery (CI/CD) processes.
