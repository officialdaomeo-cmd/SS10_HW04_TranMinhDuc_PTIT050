[Role]
Act as a Senior Solution Architect, System Analyst, and Performance Engineer with expertise in designing Non-Functional Requirements (NFR) for enterprise-scale Spring Boot and MySQL systems.

[Goal]
Generate a comprehensive Non-Functional Requirements (NFR) specification for the Guai-api system to support high-traffic events and production-scale workloads.

[Context]
Guai-api is a RESTful backend system built with Spring Boot.
Key modules include:
- Authentication (JWT)
- Product Management
- Product Search
- Shopping Cart
- Order Management
- User Management

The system uses:
- MySQL Database
- JWT Authentication
- RBAC Authorization
- REST APIs

The customer expects the system to remain stable during large traffic spikes and requires measurable technical quality targets.

[Constraints]
1. Generate measurable and verifiable NFRs.
2. Do not use vague statements such as "fast", "secure", or "high performance".
3. Every NFR must include:
   - NFR ID
   - Category
   - Requirement Description
   - Technical Metric
   - Acceptance Criteria
4. The specification must explicitly address:

A. Response Time
- Define maximum response times for Product Search APIs.
- Consider normal load and peak load conditions.

B. MySQL Performance
- Analyze database performance requirements.
- Propose indexing strategies for:
  - Product Name
  - Category
  - Price
  - Frequently searched fields
- Include query performance targets.

C. JWT Security & Latency
- Define token generation performance targets.
- Define token validation performance targets.
- Define token expiration and security requirements.
- Include requirements for secure transmission and storage.

5. Use realistic enterprise-grade values.
6. Output must be suitable for inclusion in an SRS document.

[Output Format]
Generate a Markdown table with columns:
| NFR ID | Category | Requirement Description | Technical Metric | Acceptance Criteria |
