

# System Analysis
## AutoOps AI — Multi-Agent Intelligent Workflow Automation System

## 1. Document Information

| Field | Details |
|---|---|
| Project Title | AutoOps AI — Multi-Agent Intelligent Workflow Automation System |
| Project Domain | General Online Retail / E-commerce |
| Project Group | IntelliOps |
| Project Leader | Abdul Hanan |
| Team Member | Zainab Zulfiqar |
| Project Advisor | Sir Usman Majeed |
| Phase | Phase 05 — System Analysis |
| Document Version | 1.0 — Revised Draft |
| Document Status | Revised Draft — Requirements traceability reconciled; controlled SRS version confirmation pending |

## 2. Introduction

This document presents the system analysis of AutoOps AI, a multi-agent workflow automation application designed to support selected business processes in the general online retail domain.

The purpose of this analysis is to identify the system's external actors, define their interactions with the application, describe the responsibilities of the system, and establish the boundaries of the proposed FYP-I solution.

The analysis builds upon the established project proposal, requirements baseline, and decisions documented during the earlier project phases. It focuses on three selected workflow areas: Customer Support, Sales Lead Management, and Operations Handling.

This document does not introduce functionality beyond the approved FYP-I project scope. Advanced capabilities planned for FYP-II remain outside the current system analysis.

## 3. Objectives of System Analysis

The objectives of this phase are to:

- Identify the external actors who interact with AutoOps AI.
- Define the use cases associated with the supported business workflows.
- Describe expected user interactions through user stories.
- Identify the business rules and operational constraints governing the system.
- Establish system boundaries and distinguish external responsibilities from internal system components.
- Define the preconditions and postconditions of the supported use cases.
- Maintain consistency between the system analysis, project scope, and documented requirements.

The expected output of this phase is a use-case model and supporting system analysis documentation.

## 4. System Scope Overview

AutoOps AI focuses on three selected business workflow areas within the general online retail domain:

1. Customer Support
2. Sales Lead Management
3. Operations Handling

The system receives user requests through a common frontend interface. The backend validates the submitted information, identifies the supported workflow category, and directs valid requests to the relevant internal processing component.

The Support Agent handles customer inquiries using approved business knowledge sources. The Sales Agent collects and qualifies relevant lead information. The Operations Agent handles selected operational requests and prepares invoice drafts using verified business information.

The application returns processing results or appropriate error messages through its interface.

AutoOps AI is not intended to function as a complete e-commerce store or a full Customer Relationship Management (CRM) platform.

During FYP-I, operational activities remain simulated and demonstrations use controlled sample or synthetic data. Real financial transactions and advanced workflow capabilities are outside the current implementation scope.

## 5. Actors and Their Responsibilities

Actors represent external users or entities that interact with AutoOps AI. The runtime use-case model follows the two user categories relevant to the supported FYP-I application workflows.

### 5.1 ACT-01 — Customer / Business User

**Description:**

A customer or business user who interacts with AutoOps AI to submit customer support inquiries, sales-related requests, or supported operational requests.

**Responsibilities:**

- Submit business-related requests through the frontend interface.
- Provide the information required for the selected workflow.
- Respond with relevant details when additional information is required.
- Receive and review processing results or appropriate error messages.

### 5.2 ACT-02 — Business Staff

**Description:**

A business staff member who uses the application to assist with customer support, sales lead management, and supported operational request handling.

**Responsibilities:**

- Interact with the application to support the defined business workflows.
- Review relevant processing results and available records.
- Use the system's output to assist with corresponding business activities.

### 5.3 Actor Scope and Exclusion Note

The above two actors represent runtime interactions within the FYP-I use-case model.

The SRS also identifies a Project Administrator / Developer role (ACT-03) for application configuration, maintenance, testing, and demonstration during development. This role is treated as a development and maintenance responsibility rather than a normal runtime user of the proposed application. It is therefore not included as an actor in the runtime use-case diagram.

The presence of the two runtime actors does not imply the implementation of a complete login, authentication, separate staff portal, or role-based access control system.

## 6. Use Cases and Actor Mapping

Use cases describe the interactions between external actors and AutoOps AI to achieve specific goals.

This section analyses the six use cases established for the project:

- UC-01 — Submit a Business Request
- UC-02 — Process a Customer Support Inquiry
- UC-03 — Collect and Qualify Sales Lead Information
- UC-04 — Process a Supported Operational Request
- UC-05 — Prepare an Invoice Draft
- UC-06 — View Processing Result

The use-case model remains limited to the three approved FYP-I workflow areas. No additional workflow or functionality is introduced.

### 6.1 Use Case Identification

| Use Case ID | Use Case Title | Primary Actor | Supporting Actor |
|---|---|---|---|
| UC-01 | Submit a Business Request | ACT-01 — Customer / Business User | ACT-02 — Business Staff |
| UC-02 | Process a Customer Support Inquiry | ACT-01 — Customer / Business User | ACT-02 — Business Staff |
| UC-03 | Collect and Qualify Sales Lead Information | ACT-01 — Customer / Business User | ACT-02 — Business Staff |
| UC-04 | Process a Supported Operational Request | ACT-01 — Customer / Business User | ACT-02 — Business Staff |
| UC-05 | Prepare an Invoice Draft | ACT-01 — Customer / Business User | ACT-02 — Business Staff |
| UC-06 | View Processing Result | ACT-01 — Customer / Business User | ACT-02 — Business Staff |

### 6.2 Use Case Descriptions and System Responsibilities

#### UC-01 — Submit a Business Request

**Actor Goal:** Submit a request related to a supported business workflow.

**System Responsibility:** Receive the submitted request, validate the input information, identify the supported workflow category, and direct a valid request to the relevant processing component.

**Related Functional Requirements:** FR-01 to FR-07.

**Related Acceptance Criteria:** AC-01 to AC-04.

#### UC-02 — Process a Customer Support Inquiry

**Actor Goal:** Obtain an answer to a supported customer inquiry.

**System Responsibility:** Retrieve relevant information from approved sample business knowledge documents and prepare a response supported by the available information. If sufficient information is unavailable, communicate the limitation rather than presenting unsupported business information as fact.

**Related Functional Requirements:** FR-08 to FR-11.

**Related Acceptance Criteria:** AC-05 and AC-06.

#### UC-03 — Collect and Qualify Sales Lead Information

**Actor Goal:** Submit sales-related requirements and provide relevant lead information.

**System Responsibility:** Collect and extract applicable customer requirements, apply the defined lead qualification rules, prepare a structured lead record, and store a valid record in PostgreSQL. If required information is missing, identify the missing information rather than treating the lead as complete.

**Related Functional Requirements:** FR-12 to FR-17, FR-24, and FR-26 where the relevant records and associations are maintained.

**Related Acceptance Criteria:** AC-07 to AC-10 and AC-14 where relevant application or workflow records are persisted.

#### UC-04 — Process a Supported Operational Request

**Actor Goal:** Submit a supported return or other operational request.

**System Responsibility:** Validate the required information, process the request within the simulated FYP-I workflow, maintain relevant operational request information and status, and communicate the actual processing outcome. The system must not execute real financial transactions.

**Related Functional Requirements:** FR-18 to FR-20, FR-22, FR-23, FR-24, and FR-26 where relevant operational records and their associations are maintained.

**Related Acceptance Criteria:** AC-11 and AC-13. AC-14 applies where relevant application or workflow records are persisted. AC-16 applies to relevant dependency-failure scenarios.

#### UC-05 — Prepare an Invoice Draft

**Actor Goal:** Request an invoice draft based on available business information.

**System Responsibility:** Validate the submitted information and prepare an invoice draft using available verified business information. Missing authoritative business values must not be invented.

The resulting document must remain a draft and must not be treated as an issued financial document or an executed transaction.

**Related Functional Requirements:** FR-19, FR-21 to FR-24, and FR-26 where the relevant workflow record association is maintained.

**Related Acceptance Criteria:** AC-12, AC-13, and AC-14 where relevant records are persisted. AC-16 applies to relevant dependency-failure scenarios.

#### UC-06 — View Processing Result

**Actor Goal:** View the processing result or error response associated with a submitted request.

**System Responsibility:** Receive the backend processing result or error response and present it to the user in an understandable format. The displayed result must reflect the response received from the backend.

**Related Functional Requirements:** FR-27 to FR-29.

**Related Acceptance Criteria:** AC-15 and AC-16.

#### System-Wide Acceptance Criteria

AC-17 and AC-18 apply across the application rather than representing the behaviour of one specific use case:

- **AC-17:** Sensitive configuration values and credentials must not be exposed in publicly shared source files.
- **AC-18:** The implemented application must be demonstrable using controlled sample or synthetic data.

These criteria are addressed through the overall system scope, implementation practices, repository review, and demonstration verification. They do not introduce additional use cases.

### 6.3 Actor-to-Use-Case Relationship

| Actor | Associated Use Cases | Nature of Interaction |
|---|---|---|
| ACT-01 — Customer / Business User | UC-01 to UC-06 | Submits supported requests and views processing results. |
| ACT-02 — Business Staff | UC-01 to UC-06 | Supports defined workflows and reviews relevant processing results. |

Business Staff is represented as a supporting actor in the identified use cases. This does not establish separate staff accounts, login functionality, or role-based access control.

The actor associations represent participation in use cases. They do not represent the sequence in which internal processing activities occur.

### 6.4 Internal Component Participation

The following internal components participate in processing the use cases. They are not external actors.

| Internal Component | Relevant Use Cases | Responsibility |
|---|---|---|
| Task Router | UC-01 to UC-05 | Identifies the supported workflow category and directs requests to the relevant processing component. |
| Support Agent | UC-02 | Processes customer support inquiries using approved business knowledge sources. |
| Sales Agent | UC-03 | Collects, extracts, and qualifies customer lead information. |
| Operations Agent | UC-04 and UC-05 | Processes supported operational requests and prepares invoice drafts. |
| FastAPI Backend | UC-01 to UC-06 | Receives and validates requests, coordinates processing, and returns results or errors. |
| PostgreSQL Database | Relevant request-processing use cases where persistence is required | Stores and provides access to relevant structured application and workflow records, including lead, conversation, message, and operational records where required by the implemented data model. |

The database may maintain relevant conversation and message records as required by FR-25. This does not establish a separate historical-record browsing function or introduce an additional use case.

UC-06 presents the result received from the backend. It does not independently establish a separate database-history retrieval function.

### 6.5 Use Case Analysis Summary

The six use cases collectively represent the expected external interactions and internal processing responsibilities of the FYP-I system.

UC-01 establishes the common request-submission interaction. UC-02 and UC-03 cover the Customer Support and Sales workflows, while UC-04 and UC-05 represent the selected Operations workflows. UC-06 completes the user interaction by presenting the processing result or an appropriate error response.

All use cases remain within the established project scope and documented requirements. Advanced orchestration, risk assessment, human approval, and other FYP-II capabilities are not included in this use-case model.

## 7. User Stories

User stories describe expected functionality from the perspective of system users. They explain what an actor wants to accomplish and why that functionality is useful.

The following user stories are derived from the six identified use cases.

### 7.1 Customer / Business User Stories

**US-01 — Submit a Business Request**

As a Customer / Business User, I want to submit a business-related request through the application so that the system can identify and process it through the appropriate supported workflow.

Related Use Case: UC-01 — Submit a Business Request.

**US-02 — Receive Customer Support**

As a Customer / Business User, I want to submit a customer support inquiry and receive an answer based on approved business information so that I can obtain relevant and reliable assistance.

Related Use Case: UC-02 — Process a Customer Support Inquiry.

**US-03 — Submit Sales Information**

As a Customer / Business User, I want to provide my requirements and relevant sales information so that the system can collect and qualify my information as a structured sales lead.

Related Use Case: UC-03 — Collect and Qualify Sales Lead Information.

**US-04 — Submit an Operational Request**

As a Customer / Business User, I want to submit a supported operational request so that the system can validate the required information and process the request through the defined simulated workflow.

Related Use Case: UC-04 — Process a Supported Operational Request.

**US-05 — Request an Invoice Draft**

As a Customer / Business User, I want to request an invoice draft using verified business information so that I can review the prepared draft without initiating an actual financial transaction.

Related Use Case: UC-05 — Prepare an Invoice Draft.

**US-06 — View Processing Results**

As a Customer / Business User, I want to view the processing result or error message associated with my submitted request so that I can understand the reported outcome.

Related Use Case: UC-06 — View Processing Result.

### 7.2 Business Staff User Stories

**US-07 — Review Business Workflow Results**

As a Business Staff member, I want to review relevant processing results and available records through the application so that I can assist with customer support, sales lead management, and supported operational activities.

Related Use Cases: UC-02, UC-03, UC-04, UC-05, and UC-06.

### 7.3 User Story Scope and Traceability

The user stories describe the expected interactions of the two runtime actors identified in this analysis.

Each story is associated with an existing use case and does not introduce functionality beyond the approved FYP-I scope.

Business Staff participation represents assistance and review within the defined workflows. It does not imply a separate staff portal, complete authentication system, or role-based access control.

Review of available records does not imply unrestricted access to historical conversations or a separate history-management interface.

All processing remains subject to the documented functional requirements, acceptance criteria, assumptions, and constraints.

## 8. Business Rules

Business rules define the conditions and restrictions that guide how AutoOps AI processes business requests. They help ensure that the system uses approved information and performs each workflow within the defined FYP-I scope.

The following rules are derived from the project's selected workflows and documented requirements.

### 8.1 General Request Handling Rules

**BR-01 — Request Validation**

The system must validate submitted request information before processing it. Requests containing missing or invalid required information must not proceed as valid requests.

**BR-02 — Supported Workflow Classification**

The system must identify whether a submitted request belongs to one of the supported workflows: Customer Support, Sales Lead Management, or Operations Handling.

**BR-03 — Unsupported Requests**

If a request falls outside the supported system workflows, the system must communicate that it cannot process the request through the available functionality.

### 8.2 Customer Support Rules

**BR-04 — Approved Knowledge Sources**

The Support Agent must use approved business documents as its knowledge source when preparing customer support responses.

**BR-05 — Information Reliability**

The system must not present unsupported or unverified information as confirmed business information.

**BR-06 — Insufficient Knowledge**

If the approved knowledge sources do not contain sufficient information to answer an inquiry, the system must communicate this limitation instead of generating an unsupported answer.

### 8.3 Sales Lead Management Rules

**BR-07 — Required Lead Information**

The system must collect the required customer and sales-related information before preparing a complete structured lead record.

**BR-08 — Lead Qualification**

The Sales Agent must apply the defined lead qualification rules to the collected information before treating a lead as qualified.

**BR-09 — Incomplete Lead Information**

A lead with missing required information must not be treated as a complete and qualified lead record.

**BR-10 — Lead Record Storage**

A valid structured lead record must be stored in PostgreSQL. A storage failure must not be reported as a successful save.

### 8.4 Operations Handling Rules

**BR-11 — Supported Operational Requests**

The Operations Agent must process only the operational request types supported within the FYP-I scope, including selected return and other defined operational request workflows.

**BR-12 — Required Operational Information**

The system must check whether the required information is available before processing a supported operational request.

**BR-13 — Operational Status and Records**

The system must maintain relevant operational request information and status within the defined simulated workflow.

**BR-14 — Invoice Draft Preparation**

An invoice draft must be prepared using verified business information and the required request details. The system must not invent missing authoritative business values.

**BR-15 — Simulated Operations Only**

Operational workflows are simulated for FYP-I demonstration purposes. The system must not perform actual payments, refunds, bank transfers, or other real financial transactions.

### 8.5 Result and Data Handling Rules

**BR-16 — Accurate Processing Results**

The system must communicate the actual processing outcome. An unsuccessful or incomplete operation must not be presented as successfully completed.

**BR-17 — Relevant Record Persistence**

Relevant application and workflow records must be stored consistently in accordance with the defined data requirements and database design. This includes relevant structured records and associated conversation or message records where required by the implemented workflow.

**BR-18 — Error Communication**

When validation, database, or processing failures occur, the system must communicate an appropriate error or failure response instead of presenting a false success result.

### 8.6 Business Rules Scope

These rules establish the business-level conditions for the three FYP-I workflows.

Their implementation must remain consistent with the functional requirements, acceptance criteria, assumptions, and constraints documented in the requirements baseline.

The rules do not introduce real financial transactions, complete CRM functionality, advanced approval mechanisms, or other capabilities excluded from FYP-I.

## 9. System Boundaries

System boundaries define the responsibilities and limitations of AutoOps AI. They clarify which activities are handled by the system and which remain outside its FYP-I scope.

### 9.1 Activities Within the System Boundary

The following activities are included within the FYP-I scope of AutoOps AI:

**Business Request Submission:** The system provides a frontend interface through which customers or business users can submit supported business requests.

**Request Reception and Validation:** The backend receives submitted requests and validates the required information.

**Request Classification and Routing:** The system identifies the supported workflow associated with a valid request and directs it to the relevant internal processing component.

**Customer Support:** The Support Agent retrieves relevant information from approved sample business documents and uses it to prepare customer support responses.

**Sales Lead Management:** The Sales Agent collects and extracts relevant customer requirements, applies defined lead qualification rules, and prepares structured lead information for storage.

**Operations Handling:** The Operations Agent handles selected supported operational request workflows, validates required information, maintains relevant request information and status, and prepares invoice drafts using verified business information.

**Data Persistence:** The system stores relevant structured application and workflow records in PostgreSQL according to the defined data requirements. These may include valid sales leads, relevant conversation and message records, and supported operational records and their associations.

**Frontend and Backend Communication:** The frontend communicates with the backend through the defined API interfaces to submit requests and receive processing results.

**Result and Error Display:** The frontend displays processing results and appropriate error messages received from the backend.

**Simulated Workflow Demonstration:** Supported operational activities are demonstrated using controlled sample or synthetic data without performing real financial transactions.

### 9.2 Activities Outside the System Boundary

The following activities are excluded from the FYP-I system:

**Complete E-commerce Store:** AutoOps AI is not intended to provide a complete online shopping platform with a full product catalogue, shopping cart, checkout, and order fulfilment functionality.

**Real Financial Transactions:** The system does not execute actual payments, refunds, bank transfers, or other financial transactions.

**Production Inventory and Order Fulfilment:** The system does not provide complete production-level inventory management or physical order fulfilment.

**Complete CRM Functionality:** The system does not implement a complete Customer Relationship Management platform.

**Complete Authentication and Role-Based Access Control:** The defined actors do not imply a complete login, authentication, or role-based access control system.

**Advanced Agent Orchestration:** Advanced orchestration and state-management capabilities are outside the current FYP-I implementation scope.

**Advanced Risk Assessment and Approval Mechanisms:** Advanced risk assessment and dedicated human approval workflows are not included in the current FYP-I scope.

**Production Deployment:** Online production deployment and production-level infrastructure are outside the current FYP-I implementation scope.

### 9.3 External Dependencies and Boundaries

AutoOps AI operates through the interaction of its frontend, FastAPI backend, internal processing components, and PostgreSQL database.

The frontend accepts user requests and displays processing results. The backend validates requests and coordinates supported workflows. Internal components handle the relevant Support, Sales, and Operations tasks, while PostgreSQL stores the required structured records.

Approved sample business documents provide the knowledge source for customer support responses. Controlled sample or synthetic data is used for demonstration and testing.

The availability of required AI, database, and knowledge-source dependencies affects workflow processing. A dependency failure must be communicated appropriately and must not be represented as successful processing.

Sensitive configuration values and credentials must not be exposed in publicly shared source files. Demonstrations must use controlled sample or synthetic data in accordance with the requirements baseline.

### 9.4 System Boundary Summary

AutoOps AI is a multi-agent workflow automation system designed to demonstrate selected customer support, sales lead management, and operations handling workflows.

Its FYP-I responsibility ends at processing supported requests, maintaining relevant records, and presenting the resulting information or errors.

Activities requiring complete e-commerce infrastructure, real financial execution, production-level business operations, or advanced capabilities reserved for FYP-II remain outside the system boundary.

## 10. Preconditions and Postconditions

Preconditions and postconditions define the conditions that must be satisfied before and after a system operation.

Preconditions describe the requirements for starting a workflow, while postconditions describe the expected outcomes after successful or unsuccessful processing.

The following conditions are based on the six identified use cases.

### 10.1 UC-01 — Submit a Business Request

**Preconditions:**

- The AutoOps AI application is accessible to the user.
- The user can access the request submission interface.
- The user has a business-related request to submit.

**Postconditions:**

- The submitted request is received by the backend.
- The request information is validated.
- A valid supported request is classified and directed to the relevant workflow.
- An invalid or unsupported request receives an appropriate response.
- A processing or dependency failure is not reported as successful processing.

### 10.2 UC-02 — Process a Customer Support Inquiry

**Preconditions:**

- A customer support inquiry has been submitted.
- The request contains the required information for processing.
- The approved sample business knowledge source is configured for the support workflow.

**Postconditions:**

- The Support Agent attempts to retrieve relevant information from the approved knowledge sources.
- A response is prepared using the available relevant information.
- If sufficient information is unavailable, the system communicates the limitation.
- Relevant conversation or message records are maintained where required by the implemented application workflow.
- Knowledge-retrieval or dependency failures are not presented as successful results.

### 10.3 UC-03 — Collect and Qualify Sales Lead Information

**Preconditions:**

- A sales-related request has been submitted.
- The request contains the information required to begin lead processing.
- The defined lead qualification rules are available to the Sales Agent.

**Postconditions:**

- Relevant customer requirements and sales information are extracted.
- The defined lead qualification rules are applied.
- A structured lead record is prepared when the required information is available.
- A valid lead record is stored in PostgreSQL.
- Relevant workflow-record associations are maintained where required by the data model.
- Incomplete information is not treated as a complete qualified lead.
- A database failure is not reported as a successful record save.

### 10.4 UC-04 — Process a Supported Operational Request

**Preconditions:**

- A supported operational request has been submitted.
- The request contains the required information for the selected workflow.
- The information needed to process the request is available.

**Postconditions:**

- The Operations Agent processes the request within the defined simulated workflow.
- Relevant operational request information and status are maintained where required.
- Relevant workflow records and their associations are stored where required by the data model.
- The system communicates the actual processing result.
- Missing or invalid required information is not treated as completed processing.
- No actual payment, refund, or bank transfer is performed.
- A processing or dependency failure is not reported as successful completion.

### 10.5 UC-05 — Prepare an Invoice Draft

**Preconditions:**

- An invoice-draft request has been submitted.
- The required request details are available.
- Verified business information needed to prepare the draft is available.

**Postconditions:**

- An invoice draft is prepared using the available verified information.
- Missing authoritative business values are not invented.
- The draft is communicated as a draft rather than an issued financial document.
- Relevant invoice or workflow records are stored where required by the implemented data model.
- No actual payment or financial transaction is initiated.
- Missing required information or processing failures are not reported as successful draft preparation.

### 10.6 UC-06 — View Processing Result

**Preconditions:**

- A request has been submitted through the application.
- The frontend has received a processing result or an error response from the backend.

**Postconditions:**

- The frontend displays the available processing result or appropriate error message.
- The user can understand the reported processing outcome.
- An unsuccessful operation is not displayed as successfully completed.
- The displayed result reflects the response received from the backend.

### 10.7 Overall Preconditions and Postconditions

Across all supported workflows, the system must validate required request information, follow the defined business rules, and communicate accurate processing outcomes.

Successful processing must be reported only when the corresponding operation has actually completed. Incomplete requests, unsupported activities, and processing failures must be handled without presenting false success results.

## 11. Use Case Model and Relationships

The use-case model represents the interactions between external actors and the AutoOps AI system. It provides a high-level view of the supported functionality and clarifies which actors participate in each use case.

The model is based on the six use cases identified in the requirements baseline.

### 11.1 System Actors

The runtime use-case model includes the following two external actors:

**ACT-01 — Customer / Business User:** The primary actor who submits business requests and views the corresponding processing results.

**ACT-02 — Business Staff:** The supporting actor who interacts with the application to assist with customer support, sales lead management, and supported operational activities.

The Project Administrator / Developer role identified in the SRS is responsible for development and maintenance activities. It is not included as a normal runtime actor in this use-case model.

Internal components such as the Task Router, Support Agent, Sales Agent, Operations Agent, FastAPI Backend, and PostgreSQL Database are not external actors. They participate internally in request processing.

### 11.2 Identified Use Cases

| Use Case ID | Use Case Name |
|---|---|
| UC-01 | Submit a Business Request |
| UC-02 | Process a Customer Support Inquiry |
| UC-03 | Collect and Qualify Sales Lead Information |
| UC-04 | Process a Supported Operational Request |
| UC-05 | Prepare an Invoice Draft |
| UC-06 | View Processing Result |

### 11.3 Actor-to-Use-Case Relationships

| Use Case | Primary Actor | Supporting Actor |
|---|---|---|
| UC-01 — Submit a Business Request | Customer / Business User | Business Staff |
| UC-02 — Process a Customer Support Inquiry | Customer / Business User | Business Staff |
| UC-03 — Collect and Qualify Sales Lead Information | Customer / Business User | Business Staff |
| UC-04 — Process a Supported Operational Request | Customer / Business User | Business Staff |
| UC-05 — Prepare an Invoice Draft | Customer / Business User | Business Staff |
| UC-06 — View Processing Result | Customer / Business User | Business Staff |

These relationships follow the actor assignments established for the project. Business Staff is represented as a supporting actor rather than a separate primary actor.

The associations indicate actor participation and do not represent processing order or direct communication between internal components.

### 11.4 Internal Component Participation

The following internal components support the execution of the use cases:

| Internal Component | Responsibility | Related Use Cases |
|---|---|---|
| FastAPI Backend | Receives requests, validates input, coordinates processing, and returns results. | UC-01 to UC-06 |
| Task Router | Classifies supported requests and directs them to the relevant processing workflow. | UC-01 to UC-05 |
| Support Agent | Processes customer support inquiries using approved business knowledge documents. | UC-02 |
| Sales Agent | Collects, extracts, and qualifies sales lead information. | UC-03 |
| Operations Agent | Handles supported operational requests and prepares invoice drafts. | UC-04 and UC-05 |
| PostgreSQL Database | Stores and provides access to relevant structured business records, including applicable conversation, message, lead, and operational records. | Relevant request-processing use cases where persistence is required |

The Task Router and specialized agents are internal processing components. Their participation does not make them external actors in the use-case model.

Database participation does not imply that every use case independently retrieves historical records. Persistence and record associations are maintained only where required by the functional requirements and implemented data model.

### 11.5 Use Case Relationship Interpretation

The six use cases represent the main interactions supported by AutoOps AI.

UC-01 represents the submission of a business request. UC-02 to UC-05 represent the specific processing workflows. UC-06 represents the presentation of the processing result to the user.

The use cases are related through the overall request-processing process. However, no additional UML include or extend relationships are assumed unless they are explicitly established and justified by the system requirements.

Actor-to-use-case associations are represented as undirected associations. They do not indicate that one actor or use case must execute before another.

### 11.6 Use Case Model Summary

The use-case model defines the interaction between two external runtime actors and six supported system use cases. It also identifies the internal components responsible for processing requests and managing relevant records.

The model provides the basis for the AutoOps AI use-case diagram and maintains the intended FYP-I project scope.

**Diagram Source:** `01_diagrams/Phase_05_System_Analysis/01_AutoOps_AI_Use_Case_Diagram.md`

**Diagram Evidence:** `02_evidence/Phase_05_System_Analysis/01_AutoOps_AI_Use_Case_Diagram.png`

---

**End of System Analysis Document**

