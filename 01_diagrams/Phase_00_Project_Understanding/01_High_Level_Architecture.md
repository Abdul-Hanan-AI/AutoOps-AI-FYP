
# AutoOps AI — High-Level Architecture

## 1. Architecture Overview

This diagram presents the conceptual high-level architecture of AutoOps AI. It illustrates how customer requests are received, validated, routed to specialized agents, processed using approved business information, and returned to the frontend.

## 2. High-Level Architecture Diagram


```mermaid
flowchart TD

    subgraph USER_LAYER["User Interface Layer"]
        A[Customer / User]
        B[Frontend Interface]
        A --> B
    end

    subgraph BACKEND_LAYER["Backend Processing Layer"]
        C[FastAPI Backend]
        D[Pydantic Request Validation]
        E[Task Router]

        C --> D
        D --> E
    end

    subgraph AGENT_LAYER["Specialized Agents Layer"]
        F[Support Agent]
        G[Sales Agent]
        H[Operations Agent]

        G --> H
    end

    subgraph KNOWLEDGE_LAYER["Knowledge Layer"]
        I[Approved Company Documents]
        J[RAG Information Retrieval]

        I --> J
        F <--> J
    end

    subgraph DATA_LAYER["Database Layer"]
        K[(PostgreSQL Database)]
    end

    subgraph RESPONSE_LAYER["Response Layer"]
        L[Backend Response Handling]
        M[Frontend Response Display]
    end

    B --> C
    E --> F
    E --> G
    E --> H

    C --> K

    F --> L
    G --> L
    H --> L

    L --> M
    M --> A
```

## 3. Component Responsibilities

| Component | Responsibility |
|---|---|
| Frontend Interface | Receives customer input and displays system responses. |
| FastAPI Backend | Handles API requests, coordinates request processing, and manages communication with application services and the database. |
| Pydantic | Validates incoming request data. |
| Task Router | Identifies the request category and selects the appropriate agent. |
| Support Agent | Answers customer questions using approved company information through RAG. |
| Sales Agent | Collects customer requirements and manages sales leads. |
| Operations Agent | Prepares operational drafts, such as quotations, using verified business information and rules. |
| PostgreSQL | Stores structured application records, including customer details, sales leads, conversations, quotation records, and execution history.|
| Approved Company Documents | Provide authorized knowledge for customer support. |

## 4. Architecture Scope Note

This is a conceptual architecture for the FYP-I project. It represents the intended interaction between the major system components. Detailed implementation and integration decisions will be documented in their respective development phases.
