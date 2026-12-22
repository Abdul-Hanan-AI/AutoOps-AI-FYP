# AutoOps AI — Project Proposal

## 1. Project Title

**AutoOps AI — Multi-Agent Intelligent Workflow Automation System**

## 2. Introduction

Within the general online retail domain, customer-related activities may involve product inquiries, sales-related requests, and operational requests. Handling these activities requires access to relevant business information and organized customer records.

Artificial Intelligence (AI) provides techniques that can support the processing of such activities. Large Language Models (LLMs) can perform a range of language tasks using natural-language prompts (Brown et al., 2020). Retrieval-Augmented Generation (RAG) combines information retrieval with language generation, allowing responses to be based on relevant external knowledge sources (Lewis et al., 2020). Multi-agent systems provide an approach in which multiple specialized agents can collaborate or perform tasks according to their assigned roles (Wu et al., 2024).

AutoOps AI — Multi-Agent Intelligent Workflow Automation System is proposed as an AI-based system for selected routine workflows in the general online retail domain. The system is designed around three specialized agents: Support Agent, Sales Agent, and Operations Agent. The Support Agent will assist with customer inquiries using approved business documents. The Sales Agent will support structured collection of customer requirements and lead information. The Operations Agent will assist in preparing operational drafts using verified business information.

The proposed system will provide a common application interface and backend services to coordinate these activities. During FYP-I, development will focus on establishing a functional and testable foundation within the approved project scope. Further system capabilities will be developed according to the project roadmap during FYP-II.

## 3. Problem Statement

For the project-defined general online retail workflow, customer inquiries, sales lead information, and operational requests involve collecting relevant details, retrieving business information, and coordinating activities across different tasks. When customer information is incomplete or relevant business records are not readily available, employees may need additional effort and manual coordination to handle these requests.

For example, incomplete customer or product-related information during a sales interaction may make it difficult to understand customer requirements and prepare accurate operational records. Similarly, responding to customer inquiries may require retrieving relevant information from approved business documents or other business records.

The project addresses the need for a structured approach to assisting with these selected workflows. AutoOps AI proposes an integrated system with specialized Support, Sales, and Operations Agents to assist with customer inquiries, organize sales lead information, and prepare operational drafts using approved or verified business information. The system will provide a common application interface and backend services to support these activities within the defined project scope.

## 4. Objectives

The main objectives of the AutoOps AI project are:

1. To design and develop an AI-based workflow automation system for selected routine activities in the general online retail domain.
2. To develop a Support Agent that assists with customer inquiries by retrieving relevant information from approved business documents using Retrieval-Augmented Generation (RAG).
3. To develop a Sales Agent that collects and organizes customer requirements and lead information in a structured format.
4. To develop an Operations Agent that assists in preparing operational drafts using verified business information.
5. To integrate the three specialized agents through a common frontend interface and backend system.
6. To test the implemented workflows and evaluate whether the system performs their intended functions correctly.

## 5. Scope

### 5.1 Project Domain

AutoOps AI focuses on selected routine workflows within the general online retail domain. The project covers three areas: customer support, sales lead management, and operational request handling. The system will use specialized Support, Sales, and Operations Agents to assist with these activities through a common application.

### 5.2 FYP-I Scope

FYP-I will focus on developing a functional and testable foundation of AutoOps AI. The planned scope includes:

1. **Backend Development:** A FastAPI-based backend with REST APIs, request validation, and basic error handling.
2. **Database Integration:** PostgreSQL integration for storing structured application records and relevant workflow data.
3. **Support Agent:** A Support Agent using Retrieval-Augmented Generation (RAG) to retrieve relevant information from approved sample business documents and assist with customer inquiries.
4. **Sales Agent:** A Sales Agent to collect customer requirements, extract relevant lead information such as budget, needs, and timeline, apply the defined lead qualification rules, and store structured lead records.
5. **Operations Agent:** An Operations Agent to support selected return, request, and invoice-draft workflows, validate inputs, manage request statuses, and prepare operational drafts using verified business information. Operational actions will be simulated rather than involving real financial transactions.
6. **Task Routing and Integration:** Basic routing logic to direct requests to the relevant specialized agent and integrate the agents with the backend.
7. **Basic User Interface:** A basic frontend or demonstration interface to allow users to submit requests and view system responses.
8. **Testing:** Unit, API, integration, and negative-input testing to verify the implemented components and workflows.

FYP-I development and demonstration will use controlled sample or synthetic data and simulated operational actions. The implementation will follow the project's zero-cost FYP-I target and will not depend on mandatory paid services.

### 5.3 FYP-II Scope

FYP-II will extend the FYP-I foundation with advanced workflow automation and system capabilities. Its planned scope includes:

1. LangGraph-based workflow orchestration and advanced state management.
2. An orchestrator for coordinating specialized agents and workflow execution.
3. Advanced tool integration and task-related context management.
4. Advanced guardrails, input/output safety checks, and prompt-injection testing.
5. A risk assessment mechanism for evaluating operational actions.
6. Human approval and rejection workflows for actions requiring authorization.
7. Observability, structured logging, and execution tracing.
8. A dedicated evaluation dataset and comparative system evaluation.
9. A complete frontend integrated with the backend.
10. Docker-based containerization and online deployment.
11. Further integration, performance, and final system testing.

### 5.4 Project Boundaries

AutoOps AI is not intended to replace a complete e-commerce platform. Its purpose is limited to assisting with the selected customer support, sales, and operational workflows defined in the project scope.

The project will not perform real payments, refunds, or bank transfers. Such activities will remain outside the implementation scope and operational demonstrations will use simulated actions.

FYP-I will not include the complete advanced orchestration, risk assessment, human approval, and deployment capabilities planned for FYP-II. These capabilities will be developed as extensions to the FYP-I foundation according to the project roadmap.

## 6. Methodology

The development of AutoOps AI will follow the sequential, phase-based approach defined in the approved project roadmap. The methodology will cover project understanding, research, requirements analysis, system design, implementation, testing, and final project evaluation. Development activities will be carried out according to the planned FYP-I and FYP-II stages.

The planned methodology consists of the following stages:

1. **Project Understanding, Problem Identification, and Research:** Establish the project domain, understand the selected business problem, identify the intended users, review relevant research papers, and examine existing systems. The findings will provide the basis for defining the project direction and its boundaries.

2. **Proposal and Requirements Analysis:** Establish the proposal baseline by defining the project title, introduction, problem statement, objectives, scope, methodology, expected outcomes, and timeline. After the proposal stage, functional and non-functional requirements will be documented according to the approved project scope.

3. **System Analysis and Design:** Identify system actors, use cases, and workflow requirements. Design the system architecture, process workflows, PostgreSQL database structure, API interfaces, and initial user-interface layouts before implementation.

4. **Development Foundation:** Prepare the development environment and project structure, establish the FastAPI backend, and implement PostgreSQL database connectivity, migrations, and initial data structures.

5. **AI Components and Proof of Concept:** Implement the Retrieval-Augmented Generation (RAG) component and develop the specialized Support, Sales, and Operations Agents according to their defined responsibilities. A proof of concept will be developed to demonstrate the core approach before integrating the components into the main application.

6. **MVP Integration and FYP-I Testing:** Integrate the backend, database, specialized agents, basic user interface, and task-routing logic into a functional Minimum Viable Product (MVP). Conduct unit, API, integration, and relevant negative-input testing to verify the implemented components and workflows.

7. **FYP-I Documentation and Demonstration:** Review and finalize the FYP-I documentation, diagrams, and implementation evidence. Prepare the project presentation, working demonstration, and viva material based on the actual implemented system and verified results.

8. **FYP-II Enhancement, Evaluation, and Final Delivery:** Extend the FYP-I foundation through the planned LangGraph-based orchestration, state management, tool integration, memory and context handling, guardrails, risk assessment, human approval, and observability capabilities. Develop the evaluation dataset, conduct baseline comparison and integration testing, complete the frontend, and carry out Docker-based containerization and deployment. Perform performance evaluation and final testing before preparing the final report, presentation, demonstration, and viva.

Throughout both project stages, documentation and relevant evidence will be maintained alongside development. Each phase will be reviewed against its intended outputs, and implementation claims and test results will be based on actual project work.

## 7. Expected Outcomes

The expected outcome of AutoOps AI is a functional and testable workflow automation system for selected routine activities in the general online retail domain. The project will be developed in two stages, with FYP-I establishing the core system foundation and FYP-II extending it with advanced capabilities.

### 7.1 FYP-I Expected Outcomes

The expected FYP-I outcomes include:

1. **Functional System Foundation:** A working application foundation consisting of a FastAPI backend, PostgreSQL database, basic user interface, and task-routing functionality.
2. **Proof of Concept and MVP:** A proof of concept demonstrating the proposed approach and a Minimum Viable Product (MVP) integrating the main system components.
3. **Knowledge-Based Customer Support:** A Support Agent capable of retrieving relevant information from approved sample business documents through Retrieval-Augmented Generation (RAG) to assist with customer inquiries.
4. **Structured Sales Lead Management:** A Sales Agent capable of collecting customer requirements, extracting relevant lead information, and storing structured lead records.
5. **Operational Request Handling:** An Operations Agent capable of supporting selected return, request, and invoice-draft workflows using verified business information and simulated operational actions.
6. **Testing and Verification Evidence:** Test results and supporting evidence from unit, API, integration, and negative-input testing to demonstrate the behaviour of the implemented components and workflows.
7. **Project Documentation:** FYP-I documentation covering the system requirements, design, proof of concept, MVP implementation, testing, and initial evaluation, supported by relevant project evidence.

### 7.2 FYP-II Expected Outcomes

FYP-II is expected to extend the FYP-I foundation with advanced workflow orchestration, state management, tool integration, memory and context handling, guardrails, risk assessment, human approval, and observability.

Further expected outcomes include an evaluation dataset, comparative system evaluation, integrated frontend, Docker-based containerization, online deployment, final testing, and complete project documentation.

The final system and its evaluation results will be documented according to the actual implementation and verified project evidence.

## 8. Timeline

The AutoOps AI project will be completed in two academic stages, following the sequence defined in the Master Roadmap. The planned timeline is divided into FYP-I and FYP-II according to their respective academic periods and submission deadlines.

### 8.1 FYP-I Timeline

FYP-I started in October and has a submission deadline of 23 December. During this stage, the project focuses on establishing the foundation and developing a functional Minimum Viable Product (MVP).

The planned activities cover Phases 0–24 of the Master Roadmap, including:

- Project understanding, problem identification, and research.
- Proposal development and requirements analysis.
- System analysis, process design, and system architecture.
- PostgreSQL database, API, and user-interface design.
- Development environment and backend foundation.
- RAG pipeline and development of the Support, Sales, and Operations Agents.
- Proof of Concept (POC), MVP integration, and testing.
- FYP-I documentation, presentation, demonstration, and viva.

**FYP-I Submission Deadline:** 23 December.

### 8.2 FYP-II Timeline

FYP-II will continue from the FYP-I foundation and is expected to reach its final submission by June. The activities will follow Phases 25–45 of the Master Roadmap.

The planned activities include:

- LangGraph-based workflow orchestration and state management.
- Agent coordination, tool integration, and memory/context management.
- Guardrails, risk assessment, and human approval workflows.
- Observability and execution tracing.
- Evaluation dataset, baseline comparison, and integration testing.
- Complete frontend development and integration.
- Docker-based containerization and online deployment.
- Performance evaluation, final testing, and quality assurance.
- Final report, presentation, demonstration, and viva preparation.

**Expected FYP-II Final Submission:** June.

The project activities will follow the approved Master Roadmap. Any adjustments to the schedule will be made according to the university's academic calendar and the supervisor's instructions.

## References

Brown, T. B., Mann, B., Ryder, N., Subbiah, M., Kaplan, J. D., Dhariwal, P., Neelakantan, A., Shyam, P., Sastry, G., Askell, A., Agarwal, S., Herbert-Voss, A., Krueger, G., Henighan, T., Child, R., Ramesh, A., Ziegler, D. M., Wu, J., Winter, C., ... Amodei, D. (2020). Language models are few-shot learners. *Advances in Neural Information Processing Systems, 33*, 1877–1901.

Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., Küttler, H., Lewis, M., Yih, W., Rocktäschel, T., Riedel, S., & Kiela, D. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. *Advances in Neural Information Processing Systems, 33*, 9459–9474.

Wu, Q., Bansal, G., Zhang, J., Wu, Y., Li, B., Zhu, E., Jiang, L., Zhang, X., Zhang, S., Liu, J., Awadallah, A. H., White, R. W., Burger, D., & Wang, C. (2024). AutoGen: Enabling next-gen LLM applications via multi-agent conversations. *Proceedings of the Conference on Language Modeling (COLM 2024)*. https://doi.org/10.52202/087200-0266