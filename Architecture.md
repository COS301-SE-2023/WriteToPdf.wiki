## Design strategy
The design strategy we will be following is generating test cases. This means that we will be employing test driven development throughout the life cycle of our project. This is done to ensure that all components of the system are always working as intended.  

## Strategies
### Component
Our frontend is designed with a component based architecture, such that different components can be reused in different places to reduce repetition of code and improve the uniformity of the program. This ties into the structural style and the test driven architecture by having each component be testable in isolation.  
![Component](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/9516d542-0476-417b-90d0-faea493e9880)

### Client - server
Our system is designed as a client - server architecture, with the frontend acting as a client that requests data from the server and the backend being the server providing content to multiple clients. This is done to separate the frontend and backend components and have the two function independently of each other which makes testing of a single component easier thanks to loose coupling.  
![Client server](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/73434f78-4927-4274-a611-559899cd9318)

### REST
The client will communicate with the server via RESTful API calls which fall under the data flow style. This stateless method of communication reduces the load on the server and adds to the scalability of the application.  
![REST](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/46efa75d-caac-4c79-a1ca-bd58aab90f95)

### Pipe - filter
The pipe-filter pattern falls under the data-flow style, where the conversion of images to markdown will happen in different phases with different processing being performed on the data before it is passed on to the next module.  
![Pipe filter](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/7f31694a-8748-45d7-83f8-9c8a1c448c70)

### Multi-tiered
The system is separated into 4 layers: presentation layer, security layer, logic layer and data access layer. These layers impose structure on the system and force a separation of concerns between the different components of the system. The presentation layer will represent the client application, with the security layer acting as the middleman for all communication between the client and server. The server is split up into a logic layer which handles user requests and the data access layer which communicates with the database.  
![Multi tiered](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/edfcff30-578e-43cf-9b48-ea6b4c697e27)

### Model View Controller (MVC)
The Angular framework used in the frontend already implements the MVC pattern and so it will be applied throughout the client application. The model in the pattern is implemented using services and data models to perform business logic. The view is represented by templates which provide a basic structure and can be updated dynamically. The controller is represented by the components in the frontend which manage user interactions and update the model and view.  
![MVC](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/666d3eed-e1d7-4d57-a4b9-9c8240fb6d7b)

### Overall architecture
![ArchitecturalDiagram](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/7d6f8faf-98df-4caf-a3a5-fc00a16ee37a)

## Quality requirements

### Scalability
* Stimulus Source: Significant increases in the number of requests and responses to, and from, the WriteToPdf deployed system.
* Stimulus: Development team needs to conduct:
    * Database create, read, update and remove operations.
    * Client requests to the artificial intelligence system.
    * System responses delivered to the client.
* System Response:
    * Efficiently process client requests.
    * Promptly dispatch responses to clients.
* Statistical Measure of Efficacy:
    * Average API response time of less than a second.
    * Average database latency of less than two seconds.
* Environment: The deployed WriteToPdf system
* Artefact:
    * AWS EC2 server instance.
    * AWS RDS MariaDB database instance.

From the beginning, the xParadigm developers have considered how the WriteToPdf system will fare under potential increases in traffic to the app. If multiple users from different countries attempt to access the application’s resources concurrently, the system must be able to, seamlessly, service their requests if it hopes to gain a loyal following of users.

### Maintainability
* Stimulus Source:
    * Ever-changing business requirements
    * Handing over system to be maintained by new developers
* Stimulus:
    * Ever-changing team of developers
    * Changing business requirements prompting system modification
* System Response:
    * Well-documented system
    * Prioritisation of code-simplicity
    * Prioritisation of code-modularity
* Statistical Measure of Efficacy:
    * Code Maintainability Index score of 75 or higher,
* Environment: The deployed WriteToPdf system.
* Artefact:
    * Codebase
    * Documentation
    * Configuration files

Developing a system is not only about what the end-user experiences but also what the ever-changing development team experiences while learning and maintaining the codebase. Is there a steep learning curve for new software engineers when they first read the source code, or is it well documented and easy to explain? Maintainability is a key consideration, and requirement, for the development process because it ensures that the application does not depend on a finite number of founding developers, but rather, on a much larger set of developers who can easily understand the inner workings of the system.

### Usability
* Stimulus Source: User interaction with the deployed WriteToPdf application.
* Stimulus: User creates, stores, retrieves, edits and shares documents from a WriteToPdf account that they have logged into.
* System Response:
   * System:
       * responds to user requests in a timely manner.
       * presents information in clear and understandable terms.
       * provides clear feedback to users.
* Statistical Measure of Efficacy:
    * Common user tasks such as scanning and editing should be completed within an average time of 10 seconds or less. User feedback response time should be under 2 seconds for any action performed within the app.
    * User satisfaction survey scores of greater than 80%.
* Environment: The deployed WriteToPdf system.
* Artefact: User interface (front-end of the WriteToPdf application) as well as the backend that services requests.

A focus on making the system usable from the beginning ensures that the system is not only functioning from a systems engineering standpoint but also from a consumer product standpoint. This is important to consider because an application with an appealing user-experience will be better able to generate revenue to sustain current and future development of the application versus one that frustrates users.

### Availability
* Stimulus Source: End users and business stakeholders submitting requests and expecting responses.
* Stimulus: Request and response packets
* System Response: Provide consistent and reliable access to application’s functionality
* Statistical Measure of Efficacy:
    * The app should maintain a minimum uptime of 99.9% over a period of one month, allowing for a maximum downtime of 43.2 minutes per month. Availability should be calculated based on a 24/7 service, excluding scheduled maintenance windows.
    * Mean time to repair (MTTR) of less than five hours.
    * Mean time before failure (MTBF) of less than 24 hours.
* Environment: The deployed WriteToPdf system.
* Artefact: System architecture and design.

Without a highly reliable and consistently available system, WriteToPdf would be unable to build trust with its users and would, ultimately, fail to generate revenue sufficient to keep the development operation running. 

### Testability
* Stimulus Source: Need for verifiable system correctness and safety.
* Stimulus: Development team needs to conduct:
    * Unit testing
    * Integration testing
    * Regression testing
* System Response:
    * Focus on modular design throughout the system.
    * Focus on creating tests continuously throughout the development process.
* Statistical Measure of Efficacy:
    * Test code coverage of greater than, or equal to, 80%.
* Environment: Non-deployed WriteToPdf system on a local machine.
* Artefact: A replica of the currently deployed WriteToPdf codebase.

Testability is a critical quality requirement as it mitigates the risk user’s being exposed to system errors that can impact the security of their data and the quality of their user experience. A focus on designing and developing a testable system will ensure that WriteToPdf’s development team can efficiently ensure the safety of the users using and interacting with the system.

## Constraints
### Cost Management
Since the system uses many AWS services, it is important to monitor and manage these services to ensure that there are no unexpected or exorbitant costs. This affects how the system is deployed, with the frontend, backend, database and AI being hosted separately to ensure we use free services wherever possible.

### Maintainability
Since the team working on this project is not very large, it is important that the system is split up into components or modules wherever possible. This is done to streamline maintenance of the system by making each component easily understandable by someone other than the creator of that component.

### Security
Since possibly sensitive information such as images from the client as well as the contents of documents together with user information will be handled by the system, the architecture must allow for secure communication and storage of data. This is why RESTful API calls are used in conjunction with an extra security layer in the form of end to end encryption between the client and server.

