## Introduction

The IE Bank Account Management System is being developed to enhance the functionality of our banking platform and improve user experience, ensuring better control over bank accounts. The software upgrade aims to address both functional and technical requirements laid out by our business analysts and IT team. The current development focuses on expanding the capabilities of the system, all while also addressing technical debt to ensure smoother operations, better testability, and monitoring. This will be done and introduced to a User Acceptance Testing environment (UAT) so it can be tested before release.

#### Key Features and Capabilities
The key features of this software upgrade include:

* **Home Page:** Introduction of a home page at the root URL, providing users with a welcoming and informative entry point to the application.

* **Country Field Addition:** The ability to capture a country field when creating new bank accounts, which enhances data collection.

* **Comprehensive API Endpoints:** RESTful API capabilities to perform CRUD (Create, Read, Update, Delete) operations on bank account data.

#### Objectives
The primary objectives of this project are:

Enhanced Functionality: Provide the business team with the tools to manage additional account fields such as 'country', improving data granularity and usability.

* **Improved Testing:** Develop a User Acceptance Testing (UAT) environment to test the system comprehensively before deploying into production.

* **Monitoring and Stability:** Enable Azure Application Insights for real-time monitoring and analytics, ensuring that the system performs optimally in production environments.

* **Structured Workflow:** Implement GitHub Flow as the branch-based workflow strategy, improving code quality and version control.

* **Testing Framework:** Introduce both unit and functional tests to ensure backend reliability and adherence to the specifications.

#### Decision to Develop This Software

This upgrade is being done to modernise the bank with current technological trends and user requirements. The decision to add a new 'country' field, implement a UAT environment, and address various technical challenges comes from the need to create a scalable, maintainable, and user-friendly banking system. The introduction of Azure Application Insights will also provide better observability into system health, ensuring that the application can handle real-world banking demands with reliability and accuracy.



## Assumptions and Constrains

### Assumptions
The success of the IE Bank Account Management System relies on certain assumptions that influence the overall development and deployment. The key assumptions include:

Availability of Hardware/Software Platform: It is assumed that the necessary cloud infrastructure, such as Azure, will be available to support the development, testing, and deployment environments (including the User Acceptance Testing (UAT) environment).
Developments in Technology: The assumption is that there will be no major disruptions in the technology stack being used (Node.js, Python, Flask, SQLAlchemy, SQLite). Future technological updates should be compatible with the current system to avoid any delays or major code refactoring.

Availability of Azure Services: The necessary hardware (developer laptops, testing environments) and software (development tools, testing suites) will be available and maintained throughout the project timeline.

### Constraints
Several external factors may limit the design and implementation of the system. These constraints must be considered during the development process:

Schedule: The UAT environment must be deployed promptly so that business analysts can begin testing before the system is released to production.

Budget: Development will need to remain within the pre-approved budget for licensing, cloud infrastructure, personnel costs, and tools. 

Preferred Software Programming Languages: The project will be developed primarily using Node.js for the frontend and Python (Flask framework) for the backend, with SQLAlchemy as the ORM. These languages and tools are mandated by the organization's technical policies and cannot be substituted.

Required Development Tools: One of the most important factors to this is having access to the Microsoft Azure services. 

## General System Description

The IE Bank Account Management System interfaces with both the frontend (web application) and backend services, allowing users to perform CRUD (Create, Read, Update, Delete) operations on bank accounts through a RESTful API.

The system components are:

Frontend (Web Interface): Provides the user interface where users interact with the bank account management system. It communicates with the backend API to display account information and perform actions like creating new accounts or updating existing ones.
Backend (API Service): Implements the business logic for managing bank accounts. The backend handles incoming requests from the frontend, interacts with the database, and returns appropriate responses.

Database: Stores persistent data, including bank account details such as account number, holder’s name, country, and any other related attributes.

Azure Application Insights: Integrated to monitor system performance, capture logs, and provide real-time diagnostics.

The primary interfaces are:

API Interface: The RESTful API connects the frontend with the backend service to perform account management operations.
Database Interface: The backend service communicates with the SQLLite database using SQLAlchemy to read and write data.

### System Context

The system consists of three major components: the frontend (web interface), the backend (API and business logic), and the database (data storage). 

**The Frontend:** It is the user-facing component of the system and is a web-based application built using Node.js. It is responsible for providing the interface through which users interact with the system. Users can perform various actions such as creating, retrieving, updating, and deleting bank account information. It communicates with the backend using HTTP requests through RESTful API endpoints. The user actions in the frontend trigger API calls (such as GET, POST, PUT, DELETE) to the backend, which performs the necessary operations on the data.

* Displaying account information in a user-friendly manner.
* Providing forms for users to input account details, including new fields like the 'country'.
* Submitting data entered by users to the backend API for processing.

**The Backend:** Offers a set of RESTful API endpoints and also interfaces with the database using SQLAlchemy to read and write data that perform the following functions:

* GET /accounts: Retrieve all bank account information.
* POST /accounts: Create a new bank account by accepting user-provided data, including the new 'country' field.
* GET /accounts/{account_id}: Retrieve specific account details using the account ID.
* PUT /accounts/{account_id}: Update existing account information.
* DELETE /accounts/{account_id}: Remove a specific account from the database.

**Database:** It is implemented using SQLite, and it stores key information such as account ID, account number, account holder name, and the newly added 'country' field. The database ensures that the data is stored securely and is easily retrievable by the backend for processing. The database communicates with the backend through SQLAlchemy, an Object-Relational Mapping (ORM) tool. The backend performs CRUD operations (Create, Read, Update, Delete) on the data stored in the database via SQL queries generated through the ORM.

### Infrastructure Architecture design

![SystemArchitectureDevOps drawio](https://github.com/user-attachments/assets/448b8528-a8f1-4920-8dcd-138be6a2b475)


Both scenarios are relatively similar, with the production model having more safety implementations such as a backup for the storage, so no data can be completely lost as this would be catastrophical. 

Frontend (Web App): Basic scaling, connected to the backend via VNet.

Azure Load Balancer: Distributes traffic across multiple frontend instances.

Backend (Web API): Test instance with debugging enabled.

Azure PostgreSQL Database: Lower performance tier without backups, suitable for testing.

Monitoring (Application Insights): Enabled for detailed performance and error logging.

Automatic Backups: Enabled for regular data backups and disaster recovery.


### Environments design

Development Environment: Where developers build and test new features and fixes. The development environment includes local machines with appropriate IDEs (like Visual Studio Code) and debugging tools.

Testing Environment: This environment is used for running unit tests, functional tests, and integration tests to validate code changes before deployment. Includes automated test suites and continuous integration tools.

User Acceptance Testing (UAT) Environment: This environment mimics the production environment and is used by business analysts and stakeholders to perform user acceptance testing. It ensures that the features meet the business requirements.

Production Environment: The live system where the banking software is deployed and accessible to end users. Essentially, this is just a publicly accessbile UAT.

Modes of operation:

Normal Operation Mode: Where the system runs as expected, handling all user requests and processes efficiently.
Debug Mode: Used during development and testing phases to log detailed information and help identify and resolve issues.

### Release strategy

## Functional requirements

High-Level Functional Requirements:

Account Creation
Description: The system allows users to create a new bank account by submitting account details such as name, account number, and country.
Inputs: Data manually entered by the user through the frontend form.
Validation: Input fields such as account number must follow predefined formats (e.g., numeric, with specific length). The country field must be a valid country from a list of accepted countries.
Processing: The system validates the inputs, creates a new entry in the database, and assigns a unique account ID.
Outputs: Success message or error message if validation fails.

Account Retrieval
Description: The system retrieves account details for a specific account.
Inputs: Account ID or account number entered manually or provided through the URL.
Processing: The system fetches the account details from the database and returns them to the user.
Outputs: Account details (ID, account number, name, country) are displayed on the frontend or returned as a JSON response through the API.

Account Update
Description: The system allows users to update the details of an existing account.
Inputs: Modified account data entered by the user (name, country, etc.).
Validation: Similar validation as for account creation (e.g., ensuring valid data types and formats).
Processing: The system updates the existing account record in the database.
Outputs: Confirmation message on successful update or an error message if validation fails.

Account Deletion
Description: The system allows users to delete an existing account by providing the account ID.
Inputs: Account ID or account number provided through the API or frontend.
Processing: The system checks if the account exists and deletes it from the database.
Outputs: Success message or error message if the account ID is invalid.

## Non-functional requirements

### Security

Data Encryption: All sensitive data, including account details and user credentials, will be encrypted both in transit (via HTTPS) and at rest (within the database). This ensures that no sensitive data can be accessed by unauthorized parties.

Audit Logging: A logging mechanism will be implemented to record user actions such as account creation, update, or deletion. These logs will help detect and investigate potential security breaches.

### Availability and reliability

Availability: The system must ensure a high level of availability, especially during peak business hours (9 AM - 6 PM). Routine maintenance should be scheduled during off-peak hours (midnight to early morning) to minimize disruptions. The goal is to achieve 99.9% uptime, meaning the system should only be down for approximately 8.76 hours per year.

Reliability: The system is designed to process all requests correctly and completely without failure.

### Recoverability

Backup and Restore: Regular backups of the database will be performed to ensure that in case of a failure, the system can restore data to a previous consistent state. These backups will be automated and stored in secure, geographically distributed cloud locations.

Recovery Time Objective (RTO): The system aims to be back online and operational within 2 hours following a failure.

### Business Continuity

Azure Liability: As all of our data will be stored in azure storage and other services, it is their responsibility to ensure a 99.99% uptime and ensure easy scalability.

Periodic Testing: We will test periodically to ensure that in the event of an actual high traffic disaster, all procedures are up-to-date, and the system can handle them effectively.

### Cost management

All costs will come from Azure. These include:

Possibility- SQL Database: As we are a bank and operations need to be performed quickly and well, we could use azure's business critical database system which offers the highest resilience to failures using several isolated replicas. This would come at a cost of $865.328USD per month, assuming we are purchasing the yearly subscription at 10.2GB of storage. Since we are a small bank, we don’t need more storage than that. 

PostGreSQL Database: This is going to the main option, and has a cost of $152.132USD per month in Spain for the same 10GB of storage. This makes the most sense and we will most likely use this.

Azure Application Insights: This may be free, however if the number of API usage is above 1000, it is $0.01USD. Assuming we have 7,000 API calls (7000 members in the bank) per day, the cost is $0.07.

Total Calculated Cost PER DAY: $5.14USD
Total Calculated Cost PER MONTH: $154.1USD

### System maintenance and support



## Software modelling

### Use Case and Sequential model

### Entity relationship diagram

### Data flow diagram

## Software Quality Assurance (SQA) requirements

### Test plan