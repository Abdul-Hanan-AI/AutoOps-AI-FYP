# AutoOps AI — Project Overview

## 1. Document Purpose
This document provides an overview of AutoOps AI, a multi-agent intelligent workflow automation system designed for selected business operations in the online retail domain. It introduces the project's main concept, explains the responsibilities of its specialized agents, and describes the system's initial architecture and overall scope.

The document also establishes the intended boundaries between FYP-I and FYP-II and records the key assumptions considered during the initial project understanding. It serves as a foundational reference for the subsequent phases of project development.

## 2. Project Identity

**Project Title:** AutoOps AI — Multi-Agent Intelligent Workflow Automation System

**Project Domain:** General Online Retail / E-commerce

**Academic Context:** Final Year Project (FYP) for the Bachelor of Science in Computer Science (BSCS) programme.

**Project Type:** AI-assisted business workflow automation system.

**Project Focus:** Automation of selected business workflows through specialized AI agents and structured task processing.

### 2.1 Project Team

**Team Name:** IntelliOps

| Role | Name |
|---|---|
| Project Leader | Abdul Hanan |
| Team Member | Zainab Zulfiqar |

**Project Advisor:** Usman Majeed

**Institute:** SABAC Institute

**University Affiliation:** University of the Punjab

## 3. Project Overview

AutoOps AI is a multi-agent workflow automation system intended to support selected business operations in the general online retail domain. It is designed to process different types of business requests through a structured workflow in which tasks are directed to specialized agents according to their purpose.

The system brings together a user interface, backend services, business information sources, and data storage to support these workflows. Rather than handling every request as a simple question-and-answer interaction, it aims to assist with practical business activities that involve collecting information, processing requests, and preparing operational outputs.

The project focuses on demonstrating how specialized AI agents can coordinate within defined business workflows while operating within established project boundaries.

## 4. What AutoOps AI Is

AutoOps AI is designed as a business workflow automation system in which specialized AI agents handle tasks within clearly defined areas of responsibility. Each agent contributes to a particular business process and operates using relevant business information and established rules.

A key characteristic of the system is the separation of responsibilities across the Support, Sales, and Operations agents. This approach allows different types of business requests to be handled through their respective workflows rather than relying on a single component for every task.

The system is intended to assist business teams with repetitive activities while keeping its operations within defined boundaries. Its role is to support existing business processes through automation, not to independently replace business personnel or their decision-making responsibilities.
## 5. What AutoOps AI Is Not

AutoOps AI is not intended to function as a complete e-commerce platform. Features such as product browsing, shopping cart management, online ordering, and customer checkout are outside its intended scope.

The system is also not designed as a general-purpose chatbot whose primary function is limited to answering user questions. Instead, it focuses on processing selected business requests through specialized agents and structured workflows.

Furthermore, AutoOps AI is not intended to operate as a fully autonomous decision-making system. The system is intended to operate within defined business rules and project limitations. Sensitive or consequential actions will remain subject to appropriate human oversight, with dedicated risk assessment and approval mechanisms planned for FYP-II. The system does not guarantee that every generated response or operational draft will be error-free.
## 6. Specialized Agents

AutoOps AI uses three specialized agents to support different areas of the selected business workflows. Each agent has a defined responsibility and handles requests related to its assigned area.

### 6.1 Support Agent

The Support Agent handles customer queries by retrieving relevant information from approved company documents. Its responses should be based on the available business information. If the required information cannot be found in the approved sources, the agent should communicate that the information is unavailable rather than provide an unsupported answer.

### 6.2 Sales Agent

The Sales Agent assists with collecting customer requirements and managing potential leads. It identifies relevant details from customer requests, organizes the collected information, and supports lead qualification. The information gathered through this process is intended to be maintained in the system's business records.

### 6.3 Operations Agent

The Operations Agent supports selected operational tasks, particularly the preparation of quotation and invoice drafts. It uses available product information and applicable business rules when preparing these drafts. If essential information, such as an approved product price, is missing or unverified, the agent must not invent a value. The relevant draft should remain incomplete until the required information is verified.
## 7. FYP-I and FYP-II Boundaries

The development of AutoOps AI is divided into two academic stages. Each stage has its own objectives and planned deliverables, allowing the system to be developed and evaluated progressively.

### FYP-I

FYP-I focuses on developing a functional local minimum viable product (MVP) that demonstrates the core capabilities of AutoOps AI. The planned system includes a frontend interface, FastAPI backend, PostgreSQL database, retrieval-augmented generation (RAG) functionality, and basic implementations of the Support, Sales, and Operations agents.

The main objective is to integrate these components into a working application and demonstrate the selected business workflows through the user interface.

### FYP-II

FYP-II focuses on extending the FYP-I system with advanced workflow orchestration and control mechanisms. Planned enhancements include LangGraph-based orchestration, state management, an orchestrator, an expanded tool ecosystem, memory and context management, guardrails, risk assessment, and human approval.

Further work will cover observability, evaluation, integration testing, frontend enhancements, Docker-based containerization, deployment, and performance evaluation.

These stages establish a development boundary between the initial functional system and its planned advanced capabilities. Features assigned to FYP-II will not be treated as completed FYP-I functionality.

## 8. High-Level Project Scope

AutoOps AI focuses on selected business workflows within the general online retail domain. Its scope covers three main areas: customer support, sales lead management, and selected operational activities.

The project includes a user interface for submitting requests and viewing results, backend services for processing those requests, and data storage for maintaining relevant business records. It also covers the use of approved company documents to support customer queries and verified business information to assist with sales and operational tasks.

Operational outputs are limited to preparing quotation and invoice drafts for demonstration purposes. The project does not include real payment processing, refunds, bank transfers, or other financial transactions. The use of actual customer financial information is also excluded from the academic demonstration.

The scope remains limited to these selected workflows rather than expanding into a complete online retail management platform.

## 9. Initial Architecture Understanding

AutoOps AI follows a frontend–backend architecture in which users interact with the system through a common interface. Requests submitted through the interface are received and processed by the backend.

The backend is planned to use FastAPI for handling API requests, validating input, and coordinating request processing. A task-routing component will direct each request to the appropriate specialized agent based on its purpose.

The Support, Sales, and Operations agents will use relevant information sources to perform their assigned tasks. These sources include approved company documents, business rules, and records maintained in the PostgreSQL database.

Once a task has been processed, the backend will return the resulting response or operational draft to the frontend for display. Relevant business records will also be maintained in the database where required by the workflow.

This description represents the initial conceptual architecture of AutoOps AI. Detailed component responsibilities, API definitions, database relationships, and implementation specifications will be developed during their respective phases of the project roadmap.
## 10. Key Assumptions

The initial understanding of AutoOps AI is based on certain assumptions about the business information, data, and operating conditions required to support the selected workflows.

1. **Business Information Availability:** Relevant company documents will be available to support customer queries handled by the Support Agent. These documents will contain information approved for use by the system.

2. **Verified Business Data:** Product details, pricing information, and operational rules required by the Sales and Operations workflows will be provided through appropriate business records or authorized sources.

3. **Sample Data for Demonstration:** Sample business records and synthetic customer information will be used during academic demonstrations and testing. Real customer financial information will not be required.

4. **Defined Agent Responsibilities:** Each specialized agent will be assigned a specific area of responsibility. Requests outside an agent's assigned role will be handled according to the system's defined workflow.

5. **Business User Involvement:** Business users will provide or verify information when a task requires clarification or when essential business data is unavailable.

These assumptions establish the initial conditions under which the project is planned. Their validity and practical implications will be considered during the subsequent requirements, design, and implementation activities.

## 11. Phase 0 Completion Status

The initial project understanding for AutoOps AI has been documented, covering the project identity, overall concept, specialized agent responsibilities, academic-stage boundaries, high-level scope, initial architecture, and key assumptions.

The Phase 0 learning activities and comprehensive assessment have been completed. The Project Overview and High-Level Architecture Diagram have been reviewed for clarity, consistency, and alignment with the project's initial requirements.

The architecture diagram's connections have been reviewed, and its screenshot evidence has been saved in the project's evidence directory.

The Phase 0 documentation and evidence have been reviewed, and the required outputs have been verified against the Master Roadmap. The initial Phase 0 GitHub checkpoint was committed and successfully pushed to the remote repository.

**Phase 0 is complete.**