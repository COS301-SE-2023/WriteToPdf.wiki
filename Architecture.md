## Design strategy
The design strategy we will be following is generating test cases. This means that we will be employing test driven development throughout the life cycle of our project. This is done to ensure that all components of the system are always working as intended.  

## Strategies
### Client - server
In our application, we've adopted a client-server architectural strategy where our backend operates as the client, interacting with the AWS Textract service, which functions as the server. This design is a modern and scalable approach to building applications, promoting separation of concerns by delineating between data management tasks (handled by AWS Textract) and business logic or computational operations (managed by our backend). By leveraging AWS Textract, we harness the power and sophistication of cloud-based optical character recognition (OCR) and text extraction, ensuring high accuracy and efficiency. This delegation of specialised tasks to Textract allows our backend to remain lightweight, focused, and nimble, improving maintainability and scalability. Furthermore, by tapping into AWS's established infrastructure, we achieve higher reliability and uptime, while also benefiting from their continuous enhancements and updates to the Textract service.
![Client server final](https://github.com/COS301-SE-2023/WriteToPdf/assets/104741835/4a72f93d-adae-4192-ba7b-e3617bf68c82)

### REST
The client will communicate with the server via RESTful API calls which fall under the data flow style. This stateless method of communication reduces the load on the server and adds to the scalability of the application.  
![REST final](https://github.com/COS301-SE-2023/WriteToPdf/assets/104741835/9fb3a31b-4890-44fb-9adf-a2adf5fae32c)

### Multi-tiered
The system is separated into 3 layers: a presentation layer, a logic layer and a data access layer. These layers impose, both, a physical and logical structure on the system and enforce a separation of concerns between the various components of the system.
The presentation layer represents the client application: browser-side software that submits and receives requests on behalf of a user of the system.
The logic layer comprises the REST API, which routes requests from the presentation layer to the appropriate backend service/s, and the backend services that fulfil requests received from the REST API through interactions with external services, e.g. AWS S3.
Finally, the data access layer comprises a lightweight relational data store and a large object data storage entity that warehouses data too large to be stored in the relational database.  
![Multi tiered final](https://github.com/COS301-SE-2023/WriteToPdf/assets/104741835/6eb80067-048d-45ab-af52-3139e9350a6a)

### Model View Controller (MVC)
The MVC architecture is used in conjunction with the multi-tiered architecture as part of the logic and presentation layer. 
Within the presentation layer two facets of MVC are present, namely controller and view. The controller in this instance is the frontend services, which on a low level is made up of the typescript code which enables the user to control and manipulate the frontend UI. Then, the view in the MVC pattern is the frontend UI, which presents the end product of the angular code to the user. 
Lastly, the model part of the architecture, which is present in the logic layer in our instance, is represented as the backend services. In our case the model receives certain input parameters from the user, computes them and returns the appropriate output to the user. A typical sequence of events for retrieving a file is as follows:  
1. The user interacts with the UI (view) and requests a file to be loaded
2. The user’s input is passed to the frontend services (controller) which in turns passes the request to the backend
3. The backend (model) in turn supplies the frontend services with the appropriate file contents
4. The frontend services pass the file contents to the relevant UI components
5. And the file is then available to view on the UI.  
![MVC final](https://github.com/COS301-SE-2023/WriteToPdf/assets/104741835/5ff82f68-773c-4e32-a393-fb14931e764e)

### Overall architecture
![ArchitecturalDiagram final](https://github.com/COS301-SE-2023/WriteToPdf/assets/104741835/d77d9f1d-5a65-4089-8242-3c3909b5a495)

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

