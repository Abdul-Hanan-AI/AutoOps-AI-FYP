

# Software Requirements Specification (SRS)
## AutoOps AI — Multi-Agent Intelligent Workflow Automation System

### Document Information

| Field | Details |
|---|---|
| Project Title | AutoOps AI — Multi-Agent Intelligent Workflow Automation System |
| Project Domain | General Online Retail / E-commerce |
| Document Type | Software Requirements Specification (SRS) |
| Document Version | 1.1 — Revised Draft |
| Project Stage | FYP-I |
| Project Group | IntelliOps |
| Project Advisor | Usman Majeed |
| Document Status | Draft — Pending Requirements Review |

# 1. Introduction

## 1.1 Purpose

This Software Requirements Specification (SRS) defines the functional and non-functional requirements of AutoOps AI, a multi-agent workflow automation system designed to assist with selected routine activities in the general online retail domain.

The document establishes the expected system behaviour, intended users, supported workflows, operational boundaries, assumptions, constraints, and quality requirements before implementation. It provides a common reference for system analysis, design, development, and testing.

The requirements are based on the project scope and objectives established in Proposal v1. They describe the planned FYP-I functionality and distinguish it from advanced capabilities reserved for FYP-II.

## 1.2 Scope

AutoOps AI is intended to assist with three selected business workflow areas within the general online retail domain:

**1. Customer Support**

The Support Agent will assist with customer inquiries by retrieving relevant information from approved business documents through Retrieval-Augmented Generation (RAG).

**2. Sales Lead Management**

The Sales Agent will collect customer requirements, extract relevant lead information such as needs, budget, and timeline, apply defined lead qualification rules, and support the creation and storage of structured lead records.

**3. Operations Handling**

The Operations Agent will support selected return, request, and invoice-draft workflows. It will validate the information required for these workflows, manage request-related information and statuses, and prepare operational drafts using verified business information.

The system will provide a common frontend interface and a FastAPI-based backend. Basic task-routing logic will direct incoming requests to the appropriate specialized agent. PostgreSQL will maintain relevant structured application and workflow records.

During FYP-I, the system will be developed as a functional and testable foundation using controlled sample or synthetic data. Operational activities will be simulated and will not involve real financial transactions.

Advanced workflow orchestration, advanced state management, risk assessment, advanced guardrails, human approval, observability, and online deployment are planned as FYP-II extensions.

## 1.3 Intended Audience

This document is intended for:

- **Project Development Team:** Responsible for analysing, designing, implementing, and testing the system.
- **Project Advisor:** For reviewing the documented requirements and project scope.
- **System Analysts and Designers:** For preparing system models, architecture, database design, and interface specifications.
- **Testers and Evaluators:** For deriving test cases and verifying whether the implemented system satisfies its requirements.
- **Academic Reviewers:** For understanding the expected functionality and boundaries of the project.

## 1.4 Definitions and Acronyms

| Term | Definition |
|---|---|
| AutoOps AI | The proposed multi-agent workflow automation system. |
| AI | Artificial Intelligence. |
| LLM | Large Language Model. |
| RAG | Retrieval-Augmented Generation, a technique that retrieves relevant information from external knowledge sources to support generated responses. |
| Agent | A specialized software component assigned to a defined category of tasks. |
| Support Agent | The component responsible for assisting with customer inquiries using approved business information. |
| Sales Agent | The component responsible for collecting and organizing customer requirements and lead information. |
| Operations Agent | The component responsible for assisting with selected operational requests and preparing operational drafts. |
| API | Application Programming Interface. |
| REST | Representational State Transfer. |
| FastAPI | A Python framework used to develop the backend API. |
| PostgreSQL | A relational database management system used to store structured application data. |
| SRS | Software Requirements Specification. |
| POC | Proof of Concept. |
| MVP | Minimum Viable Product. |
| FYP-I | First stage of the Final Year Project. |
| FYP-II | Second stage of the Final Year Project. |
| Acceptance Criterion | A condition used to determine whether a requirement has been satisfied. |
| Traceability | The ability to connect a requirement with its related acceptance criteria and verification activities. |

# 2. Overall Description

## 2.1 Product Perspective

AutoOps AI is a standalone application designed to support selected customer-facing and operational workflows in the general online retail domain.

The system will use a frontend interface to receive user requests and a backend application to validate and process them. Basic task-routing logic will identify the relevant workflow category and direct the request to the Support, Sales, or Operations Agent.

The specialized agents will perform their assigned tasks using the relevant knowledge sources, business information, and backend services. Structured records will be maintained in PostgreSQL where required by the workflow.

The system is not intended to replace a complete e-commerce platform. It will operate as a separate application focused on assisting with the three defined workflow areas.

## 2.2 Major Product Functions

The major functions planned for AutoOps AI are:

- Receive business-related requests through a common user interface.
- Validate incoming request data through backend validation.
- Identify the appropriate supported workflow category.
- Route requests to the relevant specialized agent.
- Retrieve information from approved business documents for customer support.
- Collect and organize customer requirements and sales lead information.
- Apply the defined lead qualification rules.
- Support selected return, request, and invoice-draft workflows.
- Use verified business information when preparing operational drafts.
- Store relevant structured records in PostgreSQL.
- Maintain relevant operational request information and status.
- Return processing results or appropriate error messages through the application interface.
- Support testing of implemented workflows using controlled sample or synthetic data.

## 2.3 User Classes and Characteristics

The system is intended to support the following user categories.

**Customer / Business User**

A person who submits a customer inquiry, sales-related request, or supported operational request through the application interface. The user is expected to provide the information required for the selected workflow.

**Business Staff**

Personnel who may use the system to assist with customer support, sales lead management, or operational request handling. Their interaction depends on the workflow being performed.

The requirements do not assume that separate staff accounts, role-based permissions, or a complete authentication system are included in FYP-I.

**Internal Software Components**

The Support, Sales, and Operations Agents are internal software components. They perform specialized processing tasks and are not separate human user classes.

The project team may configure, maintain, test, and demonstrate the application during development. Such development activities do not establish a separate runtime business-user role.

## 2.4 Operating Environment

The planned FYP-I operating environment includes:

| Component | Planned Technology / Approach |
|---|---|
| Backend | Python with FastAPI |
| Data Validation | Pydantic |
| Database | PostgreSQL |
| Database Interaction | SQLAlchemy |
| Database Migrations | Alembic |
| Frontend | Basic web-based user interface or demonstration interface |
| AI Components | LLM-based approach for specialized agent tasks |
| Support Knowledge Retrieval | RAG using approved sample business documents |
| Testing | Pytest and relevant API, integration, and negative-input tests |
| Development Environment | Local development setup using selected project tools |

The implementation will prioritize tools and services that can be used within the project's zero-cost FYP-I target.

The exact AI model, provider, and supporting retrieval implementation will be selected during technical design and implementation planning.

## 2.5 Design and Implementation Constraints

The following constraints apply to the project.

| Constraint ID | Constraint |
|---|---|
| CON-01 | **Approved Project Scope:** The implementation must remain within the three defined workflow areas: customer support, sales lead management, and operations handling. |
| CON-02 | **Technology Stack:** The FYP-I backend will use Python and FastAPI, with PostgreSQL as the relational database. |
| CON-03 | **Data Sources:** Support responses must use the approved business documents provided for the project demonstration. |
| CON-04 | **Operational Actions:** Operational activities will be simulated and must not execute real payments, refunds, bank transfers, or other real financial transactions. |
| CON-05 | **FYP-I/FYP-II Boundary:** Advanced orchestration, advanced state management, risk assessment, advanced guardrails, human approval, and online deployment remain planned FYP-II capabilities. |
| CON-06 | **Demonstration Data:** FYP-I development and demonstrations will use controlled sample or synthetic data rather than real sensitive customer or financial records. |
| CON-07 | **Cost Constraint:** The FYP-I implementation must target zero mandatory paid API, model, hosting, or software-service costs. |

## 2.6 Assumptions

The requirements are based on the following assumptions.

| Assumption ID | Assumption |
|---|---|
| ASM-01 | Users will provide the information needed to process their selected requests. |
| ASM-02 | Approved sample business documents will be available for the Support Agent's knowledge retrieval. |
| ASM-03 | Relevant sample product, service, and operational information will be available for planned demonstrations. |
| ASM-04 | The project team will define the required lead information fields and qualification rules before implementation. |
| ASM-05 | The business rules required for operational draft preparation will be documented and made available to the application. |
| ASM-06 | The selected AI model or inference mechanism will be accessible through an approach that complies with the zero-cost FYP-I target. |
| ASM-07 | PostgreSQL will be available in the development and testing environment. |
| ASM-08 | Sample or synthetic records will be sufficient to demonstrate and test the selected workflows. |

## 2.7 Dependencies

The expected system behaviour depends on:

- Availability of the configured backend and PostgreSQL database.
- Availability of approved sample business documents for RAG-based support.
- Availability of the selected AI model or inference mechanism.
- Availability of the required sample business information and configured rules.
- Successful communication between the frontend, backend, database, and AI components.

A failure in an external or internal dependency must not be represented as a successful workflow result.

## 2.8 Exclusions

The following capabilities are outside the planned FYP-I scope unless they are formally introduced through a documented project-scope change:

- Complete e-commerce store functionality.
- Real payment processing and financial transactions.
- Actual refunds and bank transfers.
- Production order fulfilment or inventory management.
- A complete CRM platform.
- A complete authentication and role-based access-control system.
- Advanced workflow orchestration and advanced state management.
- Risk assessment and human approval workflows.
- Advanced guardrails and prompt-injection testing.
- Online deployment and production hosting.

# 3. System Overview

## 3.1 General Workflow

AutoOps AI will follow a structured request-processing workflow:

1. A user submits a business-related request through the frontend.
2. The backend receives the request through the defined API interface.
3. The backend validates the submitted input.
4. Basic task-routing logic identifies the relevant workflow category.
5. The request is directed to the appropriate specialized agent.
6. The selected agent processes the request using the relevant knowledge source, business information, or backend service.
7. Required structured information is validated and stored where applicable.
8. The backend prepares the processing result or an appropriate error response.
9. The frontend displays the result to the user.

If the request is invalid, unsupported, or cannot be processed because of a dependency failure, the system must return an appropriate response rather than presenting the operation as successfully completed.

## 3.2 Specialized Agent Responsibilities

**Support Agent**

The Support Agent assists with customer inquiries by retrieving relevant information from approved sample business documents through a Retrieval-Augmented Generation approach.

Its purpose is to provide responses supported by the available project knowledge sources. If the available information is insufficient, the system should communicate the limitation rather than present unsupported business information as verified fact.

**Sales Agent**

The Sales Agent assists with collecting customer requirements and extracting relevant lead information, such as customer needs, budget, and timeline.

It applies the lead qualification rules defined for the project and supports storing the resulting information as structured lead records.

**Operations Agent**

The Operations Agent assists with selected return, request, and invoice-draft workflows.

It validates the information required for these workflows, manages request-related information and statuses, and prepares operational drafts using verified business information.

The resulting operational activities are simulated during FYP-I. The agent does not execute real payments, refunds, bank transfers, or other real financial transactions.

## 3.3 System Boundary

The FYP-I system boundary includes:

- Basic frontend or demonstration interface.
- FastAPI backend and REST API interfaces.
- Request validation and basic error handling.
- Basic task-routing logic.
- Support, Sales, and Operations Agents.
- PostgreSQL integration.
- Approved sample knowledge documents.
- Relevant sample business information.
- Simulated operational workflows.
- Testing of the implemented components and workflows.

The system boundary excludes real financial transactions, payment gateway processing, actual refunds, bank transfers, and production e-commerce operations.

Advanced orchestration, advanced state management, risk assessment, advanced guardrails, human approval, observability, and online deployment are planned for FYP-II.

# 4. Actors

Actors represent external users or entities that interact with the system. The specialized AI agents are internal system components and are not treated as external human actors.

| Actor ID | Actor | Description | Main Interaction |
|---|---|---|---|
| ACT-01 | Customer / Business User | Submits customer inquiries, sales-related requests, or supported operational requests. | Request submission and result viewing. |
| ACT-02 | Business Staff | Uses the application to assist with customer support, lead management, and operational request handling. | Workflow interaction and review of relevant results or records. |

The actor definitions describe intended interaction categories. They do not imply that a complete login, authentication, or role-based access-control system is included in FYP-I.

The project administrator or developer is treated as a development and maintenance role rather than a normal runtime actor.

# 5. Use Cases

This section describes the main interactions between external actors and AutoOps AI. These use cases provide a functional view of the supported workflows and form a basis for subsequent system analysis and design.

## 5.1 UC-01 — Submit a Business Request

| Field | Description |
|---|---|
| Use Case ID | UC-01 |
| Primary Actor | Customer / Business User |
| Supporting Actor | Business Staff |
| Goal | Submit a request related to one of the supported business workflows. |
| Preconditions | The application interface is available. |
| Trigger | The user enters and submits a business-related request. |

**Main Flow**

1. The user opens the application interface.
2. The user enters a request related to customer support, sales, or operations.
3. The user submits the request.
4. The backend receives the request through the defined API interface.
5. The backend validates the submitted information.
6. The system identifies the relevant workflow category.
7. The system passes the request to the relevant processing component.

**Alternative and Error Flows**

- If required input is missing or invalid, the system returns a validation response.
- If the request is outside the supported workflows, the system returns an unsupported-request response.
- If a required processing dependency is unavailable, the system returns an appropriate failure response.

**Postconditions**

- A valid request is passed to the relevant workflow for processing.
- An invalid or unsupported request is not represented as successfully processed.

## 5.2 UC-02 — Process a Customer Support Inquiry

| Field | Description |
|---|---|
| Use Case ID | UC-02 |
| Primary Actor | Customer / Business User |
| Supporting Actor | Business Staff |
| Goal | Obtain an answer to a supported customer inquiry using approved business information. |
| Preconditions | The request interface and Support Agent are available, and approved sample knowledge documents are configured. |
| Trigger | The user submits a customer support inquiry. |

**Main Flow**

1. The user submits a customer inquiry.
2. The backend validates the request.
3. The request is identified as a support workflow.
4. The Support Agent retrieves relevant information from the approved knowledge sources.
5. The agent prepares a response using the submitted inquiry and retrieved information.
6. The backend returns the response.
7. The frontend displays the result to the user.

**Alternative and Error Flows**

- If no relevant information is found, the system communicates that the available knowledge is insufficient.
- If the AI inference service or knowledge retrieval component is unavailable, the system returns an appropriate processing failure response.
- Invalid input is rejected before normal processing.

**Postconditions**

- A response supported by the available approved information is returned, or
- An appropriate limitation or failure response is displayed.

## 5.3 UC-03 — Collect and Qualify Sales Lead Information

| Field | Description |
|---|---|
| Use Case ID | UC-03 |
| Primary Actor | Customer / Business User |
| Supporting Actor | Business Staff |
| Goal | Collect customer requirements and prepare a structured, qualified lead record. |
| Preconditions | The Sales Agent and required lead qualification rules are available. |
| Trigger | The user submits a sales-related request or customer requirements. |

**Main Flow**

1. The user submits a sales-related request.
2. The backend validates the submitted input.
3. The request is routed to the Sales Agent.
4. The Sales Agent identifies relevant customer requirements.
5. The agent extracts applicable lead information, such as needs, budget, and timeline.
6. The agent checks the collected information against the defined lead qualification rules.
7. The system prepares a structured lead record.
8. The backend stores a valid lead record in PostgreSQL.
9. The system returns the processing result.

**Alternative and Error Flows**

- If required lead information is missing, the system identifies the missing information.
- The system must not treat an incomplete lead as a complete qualified record.
- If the database is unavailable, the system reports that the record could not be stored.
- If the submitted request is not a supported sales request, the system returns an appropriate response.

**Postconditions**

- A valid lead record is stored, or
- Missing information or a processing failure is communicated to the user.

## 5.4 UC-04 — Process a Supported Operational Request

| Field | Description |
|---|---|
| Use Case ID | UC-04 |
| Primary Actor | Customer / Business User |
| Supporting Actor | Business Staff |
| Goal | Process a supported operational request through the simulated FYP-I workflow. |
| Preconditions | The Operations Agent and relevant sample business information are available. |
| Trigger | The user submits a supported return or operational request. |

**Main Flow**

1. The user submits a supported operational request.
2. The backend validates the submitted information.
3. The request is routed to the Operations Agent.
4. The agent identifies the relevant supported operational workflow.
5. The system checks whether the required information is available.
6. The system processes the request within the simulated FYP-I scope.
7. The system maintains the relevant request information and status.
8. The backend returns the processing result.
9. The frontend displays the result.

**Alternative and Error Flows**

- If required information is missing, the system identifies the missing information.
- If the request is outside the selected operational workflows, the system returns an unsupported-request response.
- If a required dependency is unavailable, the system reports the failure.
- If the Operations Agent encounters a processing failure, the system returns an appropriate failure response and does not represent the operation as completed.
- The system must not execute a real refund, payment, or bank transfer.

**Postconditions**

- The supported operational request is represented through the simulated workflow, or
- An appropriate validation, limitation, or failure response is returned.

## 5.5 UC-05 — Prepare an Invoice Draft

| Field | Description |
|---|---|
| Use Case ID | UC-05 |
| Primary Actor | Customer / Business User |
| Supporting Actor | Business Staff |
| Goal | Prepare an invoice draft using available verified business information. |
| Preconditions | The Operations Agent and relevant verified sample business information are available. |
| Trigger | The user submits a request for an invoice draft. |

**Main Flow**

1. The user submits an invoice-draft request.
2. The backend validates the submitted information.
3. The request is routed to the Operations Agent.
4. The agent identifies the information required for the draft.
5. The system checks the availability of relevant verified business information.
6. The Operations Agent prepares an invoice draft using the available verified information.
7. The backend returns the draft result.
8. The frontend displays the result.

**Alternative and Error Flows**

- If required information is missing, the system identifies the missing information.
- If verified business information is unavailable, the system must not invent authoritative business values.
- If a required dependency is unavailable, the system returns an appropriate failure response.
- If the Operations Agent encounters a processing failure, the system returns an appropriate failure response and does not represent the draft as successfully prepared.

**Postconditions**

- An invoice draft is prepared using available verified business information, or
- The system communicates why the draft could not be prepared.

The output is a draft only. This use case does not represent actual invoice issuance, payment collection, or financial transaction processing.

## 5.6 UC-06 — View Processing Result

| Field | Description |
|---|---|
| Use Case ID | UC-06 |
| Primary Actor | Customer / Business User |
| Supporting Actor | Business Staff |
| Goal | View the result of a submitted request. |
| Preconditions | A request has been submitted to the application. |
| Trigger | The backend returns a processing result or error response. |

**Main Flow**

1. The backend prepares a processing result or an appropriate error response.
2. The frontend receives the returned response.
3. The frontend presents the result in an understandable format.
4. The user reviews the displayed information.

**Alternative and Error Flows**

- If the backend returns a validation error, the frontend displays the relevant error information.
- If the backend reports a dependency or processing failure, the frontend displays an appropriate failure message.
- The frontend must not display an unsuccessful operation as completed.

**Postconditions**

The user can view the returned processing result or an appropriate error message.

# 6. Functional Requirements

Functional requirements describe the services and operations that the system is expected to provide. Each requirement has a unique identifier to support implementation planning, acceptance testing, and traceability.

## 6.1 Request Submission and Validation

**FR-01 — Request Submission**

The system shall provide a frontend interface through which a user can submit a request related to one of the supported business workflows.

**FR-02 — Request Reception**

The backend shall receive requests submitted through the application interface using the defined API structure.

**FR-03 — Input Validation**

The backend shall validate incoming request data against the applicable input requirements before passing it to the relevant processing component.

**FR-04 — Invalid Input Handling**

The system shall reject requests containing missing or invalid required information and return an appropriate validation response.

## 6.2 Task Classification and Routing

**FR-05 — Task Classification**

The system shall identify the appropriate workflow category for a valid incoming request based on the supported task categories: customer support, sales lead management, and operations handling.

**FR-06 — Specialized Agent Routing**

The system shall route a valid request to the relevant Support, Sales, or Operations Agent according to its identified category.

**FR-07 — Unsupported Request Handling**

The system shall return an appropriate response when a submitted request falls outside the supported project workflows.

## 6.3 Support Agent Requirements

**FR-08 — Knowledge-Based Inquiry Processing**

The Support Agent shall process supported customer inquiries using information retrieved from the approved business knowledge sources.

**FR-09 — Relevant Information Retrieval**

The Support Agent shall retrieve relevant information from the available approved sample business documents to support the response-generation process.

**FR-10 — Response Generation**

The Support Agent shall generate a response using the relevant retrieved information and the submitted inquiry.

**FR-11 — Insufficient Information Handling**

When the available approved knowledge sources do not contain sufficient information to address an inquiry, the system shall communicate the limitation and shall not present unsupported business information as verified fact.

## 6.4 Sales Agent Requirements

**FR-12 — Customer Requirement Collection**

The Sales Agent shall support the collection of customer requirements relevant to a sales inquiry.

**FR-13 — Lead Information Extraction**

The Sales Agent shall extract relevant lead information from the submitted details, including applicable fields such as customer needs, budget, and timeline.

**FR-14 — Lead Qualification**

The Sales Agent shall apply the lead qualification rules defined for the project to the collected information.

**FR-15 — Structured Lead Record Creation**

The system shall prepare a structured lead record from the information collected during the sales workflow.

**FR-16 — Lead Record Storage**

The backend shall store valid lead records in the PostgreSQL database.

**FR-17 — Incomplete Lead Information**

When required lead information is missing, the system shall identify the missing information and shall not treat the lead record as complete.

## 6.5 Operations Agent Requirements

**FR-18 — Operational Request Processing**

The Operations Agent shall support the selected operational workflows defined in the project scope, specifically return requests and other defined operational requests.

**FR-19 — Operational Input Validation**

The system shall validate the required information for a supported operational workflow before preparing its operational result or draft.

**FR-20 — Operational Request Status**

The system shall maintain the relevant status of supported operational requests during the simulated FYP-I workflow and make the applicable status available with the corresponding processing result.

The exact status values and permitted status transitions shall be documented in the relevant workflow design before implementation. The implemented system shall maintain and return request statuses according to that documented workflow model.

**FR-21 — Invoice-Draft Preparation**

The Operations Agent shall support the preparation of invoice drafts using verified business information available to the system.

**FR-22 — Verified Business Information**

The system shall use available verified business information when preparing operational drafts and shall not treat unverified generated values as authoritative business records.

**FR-23 — Simulated Operational Actions**

The system shall represent operational actions as simulated activities during FYP-I. It shall not execute real financial transactions, payments, refunds, or bank transfers.

## 6.6 Data Management and Application Integration

**FR-24 — Structured Data Persistence**

The backend shall store relevant application and workflow records in the PostgreSQL database according to the data requirements of the supported workflows.

**FR-25 — Conversation and Message Records**

Where conversation and message history is required by the implemented application workflow, the system shall maintain the corresponding records in the database.

**FR-26 — Workflow Record Retrieval**

For each stored lead or operational request, the system shall retain the record information necessary to identify and retrieve the corresponding workflow record and its relevant processing status.

**FR-27 — Frontend and Backend Communication**

The frontend shall communicate with the backend through the defined API interfaces to submit requests and receive processing results.

**FR-28 — Result Presentation**

The frontend shall display the processing result or an appropriate error response returned by the backend.

**FR-29 — Processing Error Handling**

The backend shall handle relevant validation, unsupported-request, agent-processing, and dependency errors and return an appropriate response instead of reporting an unsuccessful operation as completed.

# 7. Non-Functional Requirements

Non-functional requirements define the quality characteristics and operational expectations of AutoOps AI.

## 7.1 Usability

**NFR-01 — Ease of Use**

The application interface shall present the supported workflows in a clear and understandable manner so that users can submit requests and view their results without requiring knowledge of the internal agent architecture.

Verification shall use representative request-submission and result-viewing tasks.

## 7.2 Reliability

**NFR-02 — Reliable Request Processing**

The system shall handle valid and invalid requests consistently and shall provide an appropriate response when a supported operation cannot be completed.

Verification shall use repeated valid, invalid, and supported-workflow scenarios.

**NFR-03 — Dependency Failure Handling**

If a required dependency, such as the database or AI inference service, becomes unavailable, the system shall report the failure appropriately rather than presenting an unverified result as successful.

Verification shall include controlled dependency-failure scenarios.

## 7.3 Data Integrity

**NFR-04 — Data Consistency**

The system shall validate structured data before storing it and shall maintain consistency between the submitted information and the corresponding records saved in the database.

Verification shall compare submitted test data with the resulting database records.

## 7.4 Security and Demonstration Data

**NFR-05 — Protection of Application Configuration**

Sensitive configuration values, credentials, and API keys shall not be hard-coded into publicly shared source files or committed to the project repository.

Verification shall include a review of source files and repository configuration.

**NFR-06 — Controlled Demonstration Data**

The FYP-I system shall use controlled sample or synthetic data for development, testing, and demonstration. Real sensitive customer and financial information shall remain outside the FYP-I demonstration scope.

Verification shall include a review of the data used in development and demonstration scenarios.

## 7.5 Maintainability

**NFR-07 — Modular Implementation**

The application shall maintain a logical separation between the frontend, backend services, request validation, task-routing logic, specialized agents, and database operations to support maintenance and future development.

Verification shall include a review of the implemented module structure and responsibilities.

## 7.6 Scalability and Extensibility

**NFR-08 — Future Extension Support**

The system structure shall allow the FYP-I foundation to be extended with the advanced capabilities planned for FYP-II without requiring the current three-workflow scope to be redefined.

Verification shall include an architecture and design review against the planned FYP-II extensions.

## 7.7 Performance

**NFR-09 — Responsive Processing**

The system shall process supported requests within the capabilities of the selected development and demonstration environment.

Actual response times shall be measured and recorded during testing under a documented environment. Quantitative performance targets shall only be introduced when justified by project requirements and available resources.

## 7.8 Compatibility

**NFR-10 — Application Compatibility**

The application shall support communication between its frontend and backend through the defined API interfaces and shall operate within the selected development and demonstration environment.

Verification shall include frontend-backend integration testing in that environment.

## 7.9 Error Reporting

**NFR-11 — Understandable Error Responses**

The system shall provide clear and relevant error responses for invalid inputs, unsupported requests, and processing failures without unnecessarily exposing internal implementation details.

Verification shall include review of responses produced by the relevant error scenarios.

## 7.10 Testability

**NFR-12 — Verifiable Behaviour**

The system components and supported workflows shall be structured so that their expected behaviour can be verified through unit, API, integration, and negative-input testing.

Verification shall include a review of test cases, test execution records, and requirement coverage.

# 8. Constraints, Assumptions, Dependencies, and Exclusions

The detailed constraints, assumptions, dependencies, and exclusions are defined in Sections 2.5 to 2.8.

For traceability, their identifiers are:

| Category | Identifier Range | Purpose |
|---|---|---|
| Constraints | CON-01 to CON-07 | Define implementation, cost, data, and project-scope limitations. |
| Assumptions | ASM-01 to ASM-08 | Record the conditions on which the requirements are based. |
| Dependencies | Section 2.7 | Identify the services, information, and components required for expected system behaviour. |
| Exclusions | Section 2.8 | Identify capabilities outside the planned FYP-I scope. |

These items must be considered during system design and implementation. If an assumption or dependency changes, its effect on the requirements shall be reviewed and documented.

# 9. Acceptance Criteria

Acceptance criteria define observable conditions that must be satisfied to consider a requirement successfully implemented and verified.

The criteria below describe planned FYP-I verification conditions. They do not claim that implementation or testing has already been completed.

| Acceptance ID | Acceptance Criterion | Verification Method |
|---|---|---|
| AC-01 | A user can submit a request related to one of the supported workflows through the frontend interface. | Functional testing |
| AC-02 | The backend receives a submitted request through the defined API interface. | API testing |
| AC-03 | The backend validates submitted request data against the applicable input requirements. | API and validation testing |
| AC-04 | Invalid or incomplete required request data is rejected with an appropriate validation response. | Negative-input testing |
| AC-05 | A valid supported request is classified into the appropriate workflow category. | Functional and integration testing |
| AC-06 | A classified request is directed to the relevant Support, Sales, or Operations Agent. | Integration testing |
| AC-07 | A request outside the supported project workflows receives an appropriate unsupported-request response. | Negative-input testing |
| AC-08 | The Support Agent retrieves relevant information from approved sample knowledge documents for a supported inquiry. | Functional and retrieval testing |
| AC-09 | The Support Agent uses relevant retrieved information when preparing a supported response. | Scenario-based testing |
| AC-10 | When approved knowledge sources are insufficient, the system communicates the limitation and does not present unsupported business information as verified fact. | Scenario-based testing |
| AC-11 | The Sales Agent collects and extracts applicable lead information from a supported sales request. | Functional testing |
| AC-12 | The Sales Agent applies the configured lead qualification rules to the collected information. | Rule-based test cases |
| AC-13 | The system prepares a structured lead record from the collected information. | Functional and data-validation testing |
| AC-14 | A valid lead record is stored in PostgreSQL and can be identified in the resulting database records. | Database verification |
| AC-15 | The system identifies missing required lead information rather than treating an incomplete lead as a complete qualified record. | Negative-input testing |
| AC-16 | The Operations Agent processes a supported return or operational request scenario using the required input information. | Functional testing |
| AC-17 | The system maintains the relevant status of a supported operational request and makes it available with the processing result. | Workflow and database testing |
| AC-18 | The Operations Agent prepares an invoice draft or another supported operational draft using the available verified business information relevant to that workflow. | Scenario-based testing and business-information validation |
| AC-19 | Operational activities remain simulated and do not execute real payments, refunds, or bank transfers. | Workflow and boundary verification |
| AC-20 | Relevant application and workflow records are stored consistently in PostgreSQL according to the implemented data requirements. | Database and integration testing |
| AC-21 | Where conversation and message history is required by the implemented workflow, the corresponding records are maintained. | Database verification |
| AC-22 | A stored lead or operational request can be identified and retrieved with its relevant workflow information. | Database and API testing |
| AC-23 | The frontend communicates with the backend through the defined API interfaces. | Integration testing |
| AC-24 | The frontend displays the processing result or an appropriate error response returned by the backend. | End-to-end testing |
| AC-25 | The system handles a relevant database or AI-service failure without reporting the unsuccessful operation as completed. | Dependency-failure testing |
| AC-26 | Sensitive configuration values and credentials are not exposed in publicly shared source files or committed repository content. | Repository and configuration review |
| AC-27 | The implemented application can be demonstrated using controlled sample or synthetic data. | Demonstration verification |
| AC-28 | When a supported agent encounters a processing failure, the backend returns an appropriate failure response and does not represent the unsuccessful operation as completed. | Controlled agent-processing failure testing |
| AC-29 | When required information for a supported operational workflow is missing or invalid, the system identifies the validation issue and does not present the operational request or draft as successfully processed. | Negative-input and workflow testing |

Acceptance will be based on actual implementation and test evidence. A requirement will not be considered satisfied solely because it is described in this document.

# 10. Requirement Identification and Traceability

## 10.1 Requirement Identification Scheme

Unique identifiers are used to make requirements easier to reference during design, development, review, and testing.

| Prefix | Meaning |
|---|---|
| FR | Functional Requirement |
| NFR | Non-Functional Requirement |
| ACT | Actor |
| UC | Use Case |
| CON | Constraint |
| ASM | Assumption |
| AC | Acceptance Criterion |
| TC | Test Case |
| RV | Requirement Verification Reference |

Each identifier is intended to remain consistent across related project documentation unless a documented requirement change is made.

## 10.2 Functional Requirement Traceability Matrix

The following matrix connects each functional requirement to its corresponding acceptance criterion and planned verification test.

The TC identifiers are test-case references for future test preparation and execution. They do not indicate that the tests have already been performed.

| Requirement ID | Related Acceptance Criteria | Planned Test ID |
|---|---|---|
| FR-01 | AC-01 | TC-01 |
| FR-02 | AC-02 | TC-02 |
| FR-03 | AC-03 | TC-03 |
| FR-04 | AC-04 | TC-04 |
| FR-05 | AC-05 | TC-05 |
| FR-06 | AC-06 | TC-06 |
| FR-07 | AC-07 | TC-07 |
| FR-08 | AC-08 | TC-08 |
| FR-09 | AC-08 | TC-09 |
| FR-10 | AC-09 | TC-10 |
| FR-11 | AC-10 | TC-11 |
| FR-12 | AC-11 | TC-12 |
| FR-13 | AC-11 | TC-13 |
| FR-14 | AC-12 | TC-14 |
| FR-15 | AC-13 | TC-15 |
| FR-16 | AC-14 | TC-16 |
| FR-17 | AC-15 | TC-17 |
| FR-18 | AC-16 | TC-18 |
| FR-19 | AC-16, AC-29 | TC-19 |
| FR-20 | AC-17 | TC-20 |
| FR-21 | AC-18 | TC-21 |
| FR-22 | AC-18 | TC-22 |
| FR-23 | AC-19 | TC-23 |
| FR-24 | AC-20 | TC-24 |
| FR-25 | AC-21 | TC-25 |
| FR-26 | AC-22 | TC-26 |
| FR-27 | AC-23 | TC-27 |
| FR-28 | AC-24 | TC-28 |
| FR-29 | AC-04, AC-07, AC-25, AC-28, AC-29 | TC-29 |

## 10.3 Non-Functional Requirement Traceability Matrix

| Requirement ID | Quality Attribute | Verification Criterion | Planned Verification ID |
|---|---|---|---|
| NFR-01 | Usability | Representative users can complete request-submission and result-viewing tasks using the interface. | RV-01 |
| NFR-02 | Reliability | Valid and invalid scenarios produce consistent and appropriate outcomes. | RV-02 |
| NFR-03 | Dependency Failure Handling | Controlled database and AI-service failure scenarios produce appropriate failure responses. | RV-03 |
| NFR-04 | Data Integrity | Stored records are consistent with the validated submitted information. | RV-04 |
| NFR-05 | Configuration Security | Source files and repository content do not expose sensitive configuration values. | RV-05 |
| NFR-06 | Demonstration Data Protection | Development and demonstration datasets use controlled sample or synthetic information. | RV-06 |
| NFR-07 | Maintainability | Implemented components have clear responsibilities and logical module separation. | RV-07 |
| NFR-08 | Extensibility | The architecture can accommodate the planned FYP-II extensions without redefining the three FYP-I workflows. | RV-08 |
| NFR-09 | Performance | Response times are measured and recorded under a documented development and demonstration environment. | RV-09 |
| NFR-10 | Compatibility | Frontend-backend communication works through the defined API interfaces in the selected environment. | RV-10 |
| NFR-11 | Error Reporting | Invalid-input, unsupported-request, and failure responses are understandable and do not expose unnecessary internal details. | RV-11 |
| NFR-12 | Testability | Unit, API, integration, and negative-input tests can be prepared and executed for the supported components and workflows. | RV-12 |

## 10.4 Use Case Traceability

| Use Case ID | Main Related Functional Requirements | Related Acceptance Criteria |
|---|---|---|
| UC-01 — Submit a Business Request | FR-01 to FR-07 | AC-01 to AC-07 |
| UC-02 — Process a Customer Support Inquiry | FR-08 to FR-11 | AC-08 to AC-10 |
| UC-03 — Collect and Qualify Sales Lead Information | FR-12 to FR-17 | AC-11 to AC-15 |
| UC-04 — Process a Supported Operational Request | FR-18 to FR-20, FR-23, FR-29 | AC-04, AC-07, AC-16, AC-17, AC-19, AC-25, AC-28, AC-29 |
| UC-05 — Prepare an Invoice Draft | FR-19, FR-21 to FR-23, FR-29 | AC-04, AC-18, AC-19, AC-25, AC-28, AC-29 |
| UC-06 — View Processing Result | FR-27 to FR-29 | AC-23 to AC-25, AC-28 |

## 10.5 Traceability and Change Control

Any change to a documented requirement shall be reviewed against the established project scope, Proposal v1, and relevant project decisions.

When a requirement is added, modified, or removed:

- Its unique identifier shall be maintained or updated appropriately.
- Its impact on related requirements and acceptance criteria shall be reviewed.
- Relevant use cases and test-case references shall be updated where necessary.
- Relevant design and implementation documents shall be updated where necessary.
- The reason for the change shall be recorded in the SRS review record.

This approach will help maintain consistency between requirements, system design, implementation, and testing documentation.

# 11. Project Scope Boundaries

## 11.1 Included in FYP-I

The FYP-I implementation is limited to the following planned capabilities:

- A basic frontend or demonstration interface.
- FastAPI backend with REST API interfaces.
- Request validation and basic error handling.
- Basic task-routing logic for the three supported workflows.
- Support Agent using RAG with approved sample business documents.
- Sales Agent for customer requirement collection and structured lead information.
- Defined lead qualification rules and structured lead storage.
- Operations Agent for selected return, request, and invoice-draft workflows.
- PostgreSQL integration for relevant structured records.
- Simulated operational actions using controlled sample data.
- Unit, API, integration, and negative-input testing.

## 11.2 Reserved for FYP-II

The following capabilities are planned as FYP-II extensions:

- LangGraph-based workflow orchestration.
- Advanced state management.
- An orchestrator for coordinating specialized agents and workflow execution.
- Extended tool integration and task-related context management.
- Advanced guardrails, input/output safety checks, and prompt-injection testing.
- Risk assessment mechanisms.
- Human approval and rejection workflows.
- Observability, structured logging, and execution tracing.
- Dedicated evaluation datasets and comparative evaluation.
- Complete frontend development and integration.
- Docker-based containerization and online deployment.
- Further integration, performance, and final system testing.

## 11.3 Explicit Exclusions

AutoOps AI is not intended to function as a complete e-commerce platform.

The project does not include real payment processing, actual refunds, bank transfers, or production financial operations.

FYP-I demonstrations will use controlled sample or synthetic data, and operational activities will remain simulated.

# 12. Conclusion

This Software Requirements Specification establishes the functional requirements, non-functional requirements, actors, use cases, constraints, assumptions, acceptance criteria, and traceability structure for AutoOps AI.

The document defines the expected FYP-I system as a functional and testable foundation for three selected general online retail workflows: customer support, sales lead management, and operations handling.

The requirements provide a consistent basis for subsequent system analysis, process design, architecture, database design, API development, implementation, and testing.

The requirements will be reviewed and maintained as the project progresses. Any future changes will be recorded and assessed against the established project scope and development roadmap.

---

**Document Status:** Draft — Pending Requirements Review

**Document Version:** 1.1 — Revised Draft

**Project:** AutoOps AI — Multi-Agent Intelligent Workflow Automation System

**Project Group:** IntelliOps

**Project Advisor:** Sir Usman Majeed
