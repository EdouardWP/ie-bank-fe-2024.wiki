## Introduction

The IE Bank Account Management System is being developed to enhance the functionality of our banking platform and improve user experience, ensuring better control over bank accounts. The software upgrade aims to address both functional and technical requirements laid out by our business analysts and IT team. The current development focuses on expanding the capabilities of the system, all while also addressing technical debt to ensure smoother operations, better testability, and monitoring.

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

This upgrade is being done to align the bank's digital infrastructure with current technological trends and user requirements. The decision to add a new 'country' field, implement a UAT environment, and address various technical challenges comes from the need to create a scalable, maintainable, and user-friendly banking system. The introduction of Azure Application Insights will also provide better observability into system health, ensuring that the application can handle real-world banking demands with reliability and accuracy.



## Assumptions and Constrains

### Assumptions
The success of the IE Bank Account Management System relies on certain assumptions that influence the overall development and deployment. These assumptions are crucial to the project's requirements and will require adjustment if any of them change. The key assumptions include:

Availability of Hardware/Software Platform: It is assumed that the necessary cloud infrastructure, such as Azure, will be available to support the development, testing, and deployment environments (including the User Acceptance Testing (UAT) environment).
Developments in Technology: The assumption is that there will be no major disruptions in the technology stack being used (Node.js, Python, Flask, SQLAlchemy, SQLite). Future technological updates should be compatible with the current system to avoid any delays or major code refactoring.

Availability of Personnel: It is assumed that the required team members, such as developers, testers, and analysts, will be available throughout the development cycle, ensuring the timely completion of tasks.

Availability of Azure Services: The necessary hardware (developer laptops, testing environments) and software (development tools, testing suites) will be available and maintained throughout the project timeline.

### Constraints
Several external factors may limit the design and implementation of the system. These constraints must be considered during the development process:

Schedule: The project must be completed within the designated timeline set by the IT director. The UAT environment must be deployed promptly so that business analysts can begin testing before the system is released to production.

Budget: Development will need to remain within the pre-approved budget for licensing, cloud infrastructure, personnel costs, and tools.

Preferred Software Programming Languages: The project will be developed primarily using Node.js for the frontend and Python (Flask framework) for the backend, with SQLAlchemy as the ORM. These languages and tools are mandated by the organization's technical policies and cannot be substituted.

## General System Description

### System Context

### Infrastructure Architecture design

### Environments design

### Release strategy

## Functional requirements

## Non-functional requirements

### Security

### Availability and reliability

### Recoverability

### Business Continuity

### Cost management

### System maintenance and support

## Software modelling

### Use Case and Sequential model

### Entity relationship diagram

### Data flow diagram

## Software Quality Assurance (SQA) requirements

### Test plan