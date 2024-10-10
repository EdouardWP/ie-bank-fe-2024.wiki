## Introduction

The IE Bank Account Management System is being developed to enhance the functionality of our banking platform and improve user experience, ensuring better control over bank accounts. The software upgrade aims to address both functional and technical requirements laid out by our business analysts and IT team. The current development focuses on expanding the capabilities of the system, all while also addressing technical debt to ensure smoother operations, better testability, and monitoring. This will be done and introduced to a User Acceptance Testing environment (UAT) so it can be tested before release.

#### Key Features and Capabilities
The key features of this software upgrade include:

* **Home Page:** Introduction of a home page at the root URL, providing users with a welcoming and informative entry point to the application.

* **Country Field Addition:** The ability to get a country field when creating new bank accounts, which enhances data collection.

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

<img width="516" alt="Screenshot 2024-10-01 at 21 26 31" src="https://github.com/user-attachments/assets/52fb5f6b-b5e9-4b79-ac82-325dbc3cbc86">


_Figure 1: Architecture Design for Environments_

Both scenarios are relatively similar, with the UAT model having more safety implementations such as a backup for the storage, so no data can be completely lost as this would be catastrophical. 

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

Branching Strategy: Developers work in feature branches created from the main branch in GitHub. Each new feature or bug fix is developed in isolation to minimize conflicts and streamline integration.

Code Deployment: Once code is merged into the main branch, a pipeline in Azure DevOps deploys the code to the UAT environment. Here, the deployment process will:

* Deploy the Frontend (Web App) and Backend (Web API) to Azure App Service within the UAT Azure Virtual Network.
* Use a UAT instance of Azure PostgreSQL to simulate production data without backups or high availability.
* Enable Application Insights for detailed performance and error tracking.

Testing and Validation: Business analysts and stakeholders perform functional and integration tests to ensure the new features meet the business requirements. Feedback is collected, and if issues arise, they are fixed and redeployed to UAT.

Approval for Production: Once the features pass all tests in UAT, the release is marked for deployment to the production environment.

## Functional requirements

FR-001: User Registration
Users can manually enter personal details to register a new account.
Input Validation: Email format, password complexity.
Output: Success message or validation error.

FR-002: User Login
Users provide credentials to access their account.
Processing: Checks against user data in the database.
Output: Access granted or error message.

FR-003: Create Bank Account
Users can create new bank accounts by entering account details.
Validation: Ensures valid data for name, account number, and country.
Output: Confirmation of account creation.

FR-004: View Account Information
Users can retrieve details of their accounts via manual input of account ID.
Input: Account ID.
Output: Account details displayed.

FR-005: Update Bank Account Information
Users can update their account details.
Input: Modified data.
Validation: Ensures the integrity of updates.
Output: Confirmation message.

FR-006: Delete Bank Account
Users can delete an account by providing the account ID.
Input: Account ID.
Processing: Validation and account removal.
Output: Deletion confirmation.

FR-007: View Transaction History (NOT NECESSARY ANYMORE)
Users can view transaction histories for their accounts.
Input: Account ID and date range.
Output: List of transactions.

FR-008: Make a Transaction
Users can manually initiate a transaction by entering the amount and recipient details.
Input: Transaction details.
Validation: Sufficient balance, correct recipient information.
Output: Transaction success or failure message.

FR-009: Retrieve Transaction by ID
Users can retrieve a specific transaction via transaction ID.
Input: Transaction ID.
Output: Transaction details displayed.

FR-010: Generate Account Summary Report (NOT NECESSARY)
System generates a summary of the user's account activity.
Output: A downloadable report in PDF or CSV format.

FR-011: Apply Interest to Savings Account (NOT NECESSARY)
System calculates and applies interest on savings accounts.
Input: Account balance and interest rate.
Processing: Periodic interest calculation.
Output: Updated account balance.

FR-012: Notification System (NOT NECESSARY)
Users receive notifications for important account activities.
Output: Email/SMS notifications for transactions or balance updates.

FR-013: Two-Factor Authentication (2FA) (NOT NECESSARY)
Users must verify their identity with 2FA during login.
Input: OTP (One-Time Password).
Output: Access granted after successful verification.

FR-014: Search for Account by Name
Admin users can search for accounts by the account holder's name.
Input: Name query.
Output: List of matching accounts.

FR-015: Admin Account Management
Admins can view, update, or delete any user account.
Input: Admin credentials and account ID.
Output: Admin interface for account management.

FR-016: API Access for External Services
External systems can access account data via API.
Input: API requests.
Output: JSON response with requested data.

FR-017: Export Transaction Data
Users can export transaction data to CSV or Excel.
Output: Downloadable file.

FR-018: Account Lockout After Failed Login Attempts (NOT NECESSARY)
After a set number of failed login attempts, accounts are locked.
Output: Lockout notification.

FR-019: Session Timeout
User sessions expire after a predefined period of inactivity.
Output: Auto logout after timeout.

FR-020: Transaction Rollback (NOT NECESSARY)
If a transaction fails due to network issues, the system rolls it back.
Processing: Reverts account balances.
Output: Rollback confirmation.

<img width="452" alt="Screenshot 2024-10-01 at 20 24 33" src="https://github.com/user-attachments/assets/8246dead-3fda-4d8a-8d5f-e1d5e9924fff">

_Figure 2: Requirements Traceability Matrix (RTM)_

## Non-functional requirements

### Security

Data Encryption: All sensitive data, including account details and user credentials, will be encrypted both in transit (via HTTPS) and at rest (within the database). This ensures that no sensitive data can be accessed by unauthorized parties.

Audit Logging: A logging mechanism will be implemented to record user actions such as account creation, update, or deletion. These logs will help detect and investigate potential security breaches.

Role-Based Access Control (RBAC): System must implement RBAC to restrict user actions based on roles.

Database Access Control: Only authorized services and admins should access the PostgreSQL database via the VNet.

### Availability and reliability

Availability: The system must ensure a high level of availability, especially during peak business hours (9 AM - 6 PM). Routine maintenance should be scheduled during off-peak hours to minimize disruptions. The goal is to achieve 99.9% uptime.

Maintenance Window: Maintenance on production environment can only be performed between 1 AM and 4 AM to avoid peak usage hours.

Reliability: The system is designed to process all requests correctly and completely without failure.

Autoscaling Enabled: The system must automatically scale during peak times to handle traffic surges.

Performance Monitoring: Continuous performance monitoring should be in place via Azure Application Insights.

### Recoverability

Backup and Restore: Regular backups of the database will be performed to ensure that in case of a failure, the system can restore data to a previous consistent state. These backups will be automated and stored in secure, geographically distributed cloud locations.

Recovery Time Objective (RTO): The system aims to be back online and operational within 2 hours following a failure.

Failover System: A failover system must be in place for immediate switch-over in case of server failure.

Data Replication: Database replication must be enabled across regions for disaster recovery.

Disaster Recovery Time: The system must be fully recoverable within 2 hours of a major failure.

### Business Continuity

Critical Services Available During Outage: critical services such viewing account balance must be available even during partial outages.

Azure Liability: As all of our data will be stored in azure storage and other services, it is their responsibility to ensure a 99.99% uptime and ensure easy scalability.

Periodic Testing: We will test periodically to ensure that in the event of an actual high traffic disaster, all procedures are up-to-date, and the system can handle them effectively.

Geographic Redundancy: Assuming we have customers in other continents, data and services should be replicated in multiple geographic regions for disaster recovery.

Emergency Mode: In the event of a disaster, the system should enter an emergency mode with limited functionality to ensure core services remain operational.

### Cost management

All costs will come from Azure. These include:

Possibility- SQL Database: As we are a bank and operations need to be performed quickly and well, we could use azure's business critical database system which offers the highest resilience to failures using several isolated replicas. This would come at a cost of $865.328USD per month, assuming we are purchasing the yearly subscription at 10.2GB of storage. Since we are a small bank, we don’t need more storage than that. 

PostGreSQL Database: This is going to the main option, and has a cost of $152.132USD per month in Spain for the same 10GB of storage. This makes the most sense and we will most likely use this.

Azure Application Insights: This may be free, however if the number of API usage is above 1000, it is $0.01USD. Assuming we have 7,000 API calls (7000 members in the bank) per day, the cost is $0.07.

Total Calculated Cost PER DAY: $5.14USD
Total Calculated Cost PER MONTH: $154.1USD

### System maintenance and support

Automated Monitoring and Alerting
Objective: The system must integrate with Azure Monitor and Azure Application Insights to automatically track performance metrics, errors, and system logs in real-time. Minimize downtime and manual monitoring by providing real-time alerts for issues such as system errors, resource exhaustion, or performance bottlenecks.
Support: Alerts are sent to the support team via email or SMS to ensure quick responses to any production issues.

Centralized Log Management
Objective: All system logs, including security, application, and infrastructure logs, must be collected and managed in Azure Log Analytics for efficient troubleshooting. Provide a centralized, searchable log repository to simplify the process of identifying, diagnosing, and fixing issues in production.
Support: Logs must be retained for at least 90 days, ensuring enough historical data is available for debugging and audits.

Scheduled Maintenance Windows
Objective: Minimize disruptions to users by scheduling maintenance during off-peak hours, ideally between 1 AM and 4 AM, and provide timely notifications.
Support: Ensure clear communication with end users regarding system updates, planned downtime, or performance degradation during maintenance.

Role-Based Access for Support and Maintenance Teams
Objective: Reduce the risk of unauthorized changes or accidental misconfigurations in the production environment.
Support: Permissions should be tightly controlled and audited regularly to maintain security during maintenance activities.

Self-Healing Mechanisms
Objective: Reduce the need for manual intervention by automatically resolving common issues (e.g., memory leaks, service crashes) and improving system resilience.
Support: If the self-healing fails, the system should escalate the issue via alerting mechanisms to the support team for manual resolution.

## Software modelling

### Use Case and Sequential model

<img src="https://github.com/user-attachments/assets/de516f21-b0df-48cd-9ec5-084324923818" alt="Diagram 1" width="400"/>

<img src="https://github.com/user-attachments/assets/db19b2cf-ebc7-4a8a-98f3-a48aa26fcf3f" alt="Diagram 2" width="400"/>

<img src="https://github.com/user-attachments/assets/70fa3f26-2970-4448-a1b2-ae5ac30661d1" alt="Diagram 3" width="400"/>

_Figure 3 - Use Case Models for 3 Different Situations_

This diagram depicts the steps required for creating an account, where the user provides an ID and password, selects their country, and optionally verifies the password, ensuring valid and complete account registration.

This diagram shows how a logged-in user retrieves their account balance by querying the database, with the option to create an account if they don't have one, ensuring easy access to account details.

This diagram outlines the process where a user logs in, selects source and destination accounts, verifies funds, confirms the transaction, and receives a confirmation notification, ensuring secure and validated fund transfers.


### Entity relationship diagram

<img src="https://github.com/user-attachments/assets/49e4f086-094e-4f34-a557-9a673822995c" alt="image" width="500"/>

_Figure 4 - Entity Relationship (ER) Diagram_

### Data flow diagram

<img src="https://github.com/user-attachments/assets/386a6a2e-63e3-4f6c-a3fc-8d47efc2898e" alt="IMG_48E73ABDD868-1" width="500"/>

_Figure 5 - Level 1 Data Flow Diagram (DFD)_

## Software Quality Assurance (SQA) requirements

### Test plan

Major Testing Activities:

Unit Testing: Each individual module (e.g., account creation, transaction processing, login) will be tested independently to validate that each function works correctly in isolation.

Integration Testing: Tests will focus on how different modules (e.g., the interaction between the user interface, backend API, and the database) work together and share data.

System Testing: The entire system will be tested end-to-end to ensure that all components work as a unified application, with particular focus on business rules and processes (e.g., transactions, notifications).

User Acceptance Testing (UAT): The system will be tested by end-users (business analysts) in a User Acceptance Testing environment that mimics the production system to ensure that the system meets real-world requirements.

Tests to be Performed

Unit Tests:

Account Creation: Test valid and invalid account creation scenarios (e.g., valid name, invalid country code).

User Login: Test login with valid credentials, invalid credentials, and blocked accounts.

Balance Check: Test balance retrieval for valid, inactive, and blocked accounts.

Integration & System Tests:

Account Creation & Database: Ensure that after account creation, the data is properly stored in the database and can be retrieved accurately.

Transaction Process: Test the process of making a transaction (transferring funds between accounts) to ensure data is updated both in the source and destination accounts.
Expected Outcome: The transaction should update balances correctly in both accounts, and logs should be recorded in the database.

Full Account Management: Simulate a user creating an account, logging in, checking their balance and making a transaction. 

Error Handling: Simulate system failures (e.g., database disconnection) and observe error handling mechanisms.

User Acceptance Tests (UAT):

Test Case: Users will create accounts and perform transactions within the UAT environment.
Expected Outcome: The system should meet all specified requirements, and users should be able to use the system as intended without any major issues.