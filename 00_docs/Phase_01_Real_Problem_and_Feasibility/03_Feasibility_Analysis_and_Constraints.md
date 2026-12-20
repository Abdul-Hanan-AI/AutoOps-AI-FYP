# Feasibility Analysis and Constraints

## 1. Technical Feasibility

AutoOps AI is technically feasible as a local academic project using the planned technology stack, including Python, FastAPI, PostgreSQL, and React.

The development environment includes an 8 GB RAM laptop without a dedicated GPU. Therefore, the system will prioritize lightweight models, efficient development practices, and CPU-compatible tools.

The Support Agent will use approved sample business documents for retrieval-based question answering. Sentence Transformers and Qdrant are planned for document embeddings and vector retrieval, subject to installation and resource testing.

External LLM providers may be considered, but their availability, free-tier limits, compatibility, and privacy suitability must be verified before implementation.

**Initial Assessment:** Technically feasible, subject to hardware and technology compatibility testing.

## 2. Economic Feasibility

The FYP-I development plan targets a zero-budget implementation.

The project will prioritize free and open-source technologies and local development tools. No paid subscription or mandatory paid API will be included as a requirement for the FYP-I demonstration.

Any external service considered during development must be checked for free-tier availability and usage restrictions.

**Initial Assessment:** Economically feasible for FYP-I under the zero-budget requirement, provided the selected tools remain available without mandatory paid services.

## 3. Operational Feasibility

AutoOps AI is intended to assist employees with selected routine workflows in a General Online Retail Store.

The Support Agent will assist with retrieving information from approved business documents. The Sales Agent will help collect and organize customer lead information. The Operations Agent will assist in preparing quotation drafts using verified business information.

These capabilities are intended to support employees rather than replace their responsibilities. Decisions requiring verification, judgment, or authorization will remain under human responsibility.

The proposed workflows are based on a hypothetical business scenario and require validation before being treated as confirmed business requirements.

**Initial Assessment:** Operationally feasible as an academic prototype, subject to workflow validation and user feedback.

## 4. Schedule Feasibility

The project will be developed according to the approved phase-wise roadmap.

Work will be divided into manageable stages, including requirements analysis, system design, backend development, database integration, RAG implementation, agent development, testing, and documentation.

The development sequence will be followed without adding unapproved features or expanding the FYP-I scope.

The exact schedule and milestone dates must remain aligned with the university submission timeline and supervisor guidance.

**Initial Assessment:** Potentially feasible, subject to the available academic timeline, team progress, and effective project management.

## 5. Resource Feasibility

The project will use the available development environment, team collaboration, and free development resources.

The team has two members and will use Git and GitHub for version control and collaboration.

The system will initially use synthetic customer records and sample company documents. Access to real business records is not assumed.

The available hardware and team skills will be considered when selecting and testing development tools.

**Initial Assessment:** Feasible for a controlled academic prototype, subject to resource testing and effective task management.

## 6. Project Constraints

The following constraints will guide the development of AutoOps AI:

- **Budget:** FYP-I must not depend on paid APIs, subscriptions, or hosting.
- **Hardware:** Development must consider the available 8 GB RAM laptop without a dedicated GPU.
- **Data:** Synthetic customer information and sample business documents will be used; real customer or financial data is not assumed.
- **Skills:** New technologies must be learned and tested before being adopted.
- **Time:** Development must remain aligned with the university submission schedule.
- **Scope:** Only approved FYP-I functionality will be implemented. Advanced orchestration, guardrails, approval workflows, Docker, and deployment remain within the planned FYP-II scope.
- **External Services:** Provider availability, free-tier limits, and compatibility must be verified before use.

## 7. Overall Feasibility Conclusion

Based on the initial assessment, AutoOps AI appears feasible as a zero-budget academic prototype using the planned technology stack and available resources.

However, this assessment is preliminary. Technical compatibility, actual development progress, and workflow validation will be evaluated during implementation. The feasibility assessment may be updated if testing or development reveals any significant limitations.
## 8. Practical Workflow Resource Assessment

The following assessment identifies the initial resource requirements and constraints for the selected workflows. It is based on project planning and the hypothetical business scenario, not on measured data from an actual retail business.

| Workflow | Time | Required Data | Required Skills | Cost | Access |
|---|---|---|---|---|---|
| Customer Support | Not measured; requires testing during implementation. | Approved sample company documents and product information. | Python, RAG concepts, document preparation, and API integration. | Planned within the zero-budget FYP-I limit. | Synthetic/sample documents; no real company records assumed. |
| Sales Lead Management | Not measured; requires testing during implementation. | Synthetic customer details, product requirements, and lead records. | Python, data validation, FastAPI, and PostgreSQL. | Planned within the zero-budget FYP-I limit. | Synthetic customer data; no real customer database assumed. |
| Quotation Preparation | Not measured; requires testing during implementation. | Sample product details, verified sample prices, and business rules. | Python, structured data handling, database operations, and document preparation. | Planned within the zero-budget FYP-I limit. | Sample business records; real pricing systems are not assumed. |

### 8.1 Resource Assessment Limitations

- Actual workflow processing times have not been measured.
- Real business data and internal company systems are not currently available for assessment.
- The team must learn and test required technologies during development.
- Hardware compatibility must be checked on the available development machine.
- Any external service must be evaluated against the project's zero-budget requirement.

These limitations will be considered during implementation and subsequent project evaluation.