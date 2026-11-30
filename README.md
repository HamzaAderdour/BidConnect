# BidConnect — Public Tender Architecture Case Study

BidConnect is an academic design for managing public tenders, supplier submissions, and evaluation. It combines Spring Boot microservices and an Angular client with retrieval-augmented generation (RAG) to help procurement staff find evidence in tender and submission documents. This repository presents the architecture case study.

**Group implementation:** [0lafwan/BidConnect](https://github.com/0lafwan/BidConnect).

## System architecture

```mermaid
flowchart LR
    Web["Angular SPA"] -->|"OIDC sign-in"| IdP["Keycloak"]
    Web -->|"Bearer JWT"| Gateway["Spring Cloud Gateway"]
    Gateway --> User["User Service"]
    Gateway --> Tender["Tender Service"]
    Gateway --> Submission["Submission Service"]
    Gateway --> Document["Document Service"]
    Gateway --> AI["AI Service"]
    User -->|"JWT validation and JWKS"| IdP
    Gateway --> Discovery["Eureka"]
    Config["Spring Cloud Config"] --> Services["Spring Boot services"]
    Bus["RabbitMQ and Spring Cloud Bus"] --> Config
    Submission -->|"OpenFeign status check"| Tender
    Tender --> Document
    Submission --> Document
    Tender --> AI
    Submission --> AI
    Document --> Objects["MinIO"]
    Document --> Metadata["H2 document metadata"]
    AI --> Vector["Qdrant"]
    AI --> Models["OpenAI embeddings and generation"]
    AI --> AIDB["PostgreSQL AI metadata"]
    Tender --> Kafka["Kafka"]
    Submission --> Kafka
    Kafka --> Notifications["Notification Service"]
    Notifications --> NotificationDB["PostgreSQL notification records"]
    Notifications --> SMTP["SMTP / MailHog in development"]
```

| Service | Responsibility |
| --- | --- |
| User | Expose authenticated user information and apply role-based authorization using Keycloak JWTs. |
| Tender | Manage draft, publication, and closing. Define evaluation criteria and weights. |
| Submission | Validate eligibility and deadlines, record offers, calculate weighted scores, and track decisions. |
| Document | Store tender and submission files in MinIO and maintain metadata in H2. |
| AI | Index documents, answer questions about tender requirements, and surface evidence for compliance review. |
| Notification | Consume Kafka events and email suppliers and procurement staff about lifecycle changes. |

Spring Cloud Gateway routes external requests. Eureka provides discovery, and Spring Cloud Config centralizes configuration with Git as its backend. The report describes RabbitMQ and Spring Cloud Bus for configuration refresh. OpenFeign carries synchronous service calls that require an immediate response, such as checking whether a tender is open. Kafka decouples lifecycle events from email delivery.

Keycloak is the OAuth2 and OpenID Connect identity provider. Angular sends a bearer JWT with API requests. The report describes JWT validation at the gateway and resource-server layer, including signature and issuer checks. Its authentication sections differ on how the browser obtains the token, and its sample ports assign 8084 to both Keycloak and Submission Service. These details remain unresolved in the report.

## Tender publication

```mermaid
sequenceDiagram
    actor Owner as Procurement owner
    participant Web as Angular
    participant Gateway as API Gateway
    participant T as Tender Service
    participant D as Document Service
    participant AI as AI Service
    participant K as Kafka
    participant N as Notification Service

    Owner->>Web: Submit tender, criteria, and documents
    Web->>Gateway: Publish tender
    Gateway->>T: Route authenticated request
    T->>D: Store tender files in MinIO
    D-->>T: Document references
    T->>T: Validate weights and move DRAFT to OPEN
    T-)AI: Request non-blocking document ingestion
    T->>K: Publish TENDER_PUBLISHED
    K-->>N: Deliver event
    N-->>N: Email eligible suppliers
```

## Supplier submission

```mermaid
sequenceDiagram
    actor Supplier
    participant Web as Angular
    participant Gateway as API Gateway
    participant S as Submission Service
    participant T as Tender Service
    participant D as Document Service
    participant AI as AI Service
    participant K as Kafka
    participant N as Notification Service

    Supplier->>Web: Send offer and supporting documents
    Web->>Gateway: Submit offer
    Gateway->>S: Route authenticated request
    S->>T: Confirm tender is open and before deadline
    T-->>S: Tender status
    S->>D: Store supporting files in MinIO
    D-->>S: Document references
    S->>S: Record offer as SUBMITTED
    S-)AI: Request ingestion for later compliance review
    S->>K: Publish SUBMISSION_RECEIVED
    K-->>N: Deliver event
    N-->>N: Notify supplier and procurement staff
```

## RAG-assisted evaluation and selection

The report outlines extracting and chunking uploaded documents, creating embeddings with OpenAI's `text-embedding-3-small`, and indexing the vectors in Qdrant. During optional AI-assisted evaluation, similarity search retrieves passages relevant to tender requirements. The report names GPT-4o-mini for generating a contextual compliance analysis. Submission Service combines the technical score with a price-based financial score using the tender's weights. The procurement owner reviews the results and makes the final selection.

```mermaid
sequenceDiagram
    actor Owner as Procurement owner
    participant Gateway as API Gateway
    participant S as Submission Service
    participant AI as AI Service
    participant Q as Qdrant
    participant Model as OpenAI
    participant K as Kafka
    participant N as Notification Service

    Owner->>Gateway: Request optional AI-assisted evaluation
    Gateway->>S: Route authenticated request
    S->>AI: Request compliance assessment
    AI->>Q: Retrieve passages relevant to tender criteria
    Q-->>AI: Matching submission passages
    AI->>Model: Generate assessment from retrieved evidence
    Model-->>AI: Contextual compliance analysis
    AI-->>S: Technical assessment
    S->>S: Combine technical and financial scores
    S-->>Gateway: Return assessment and ranking
    Gateway-->>Owner: Show results for review
    Owner->>Gateway: Confirm selection
    Gateway->>S: Record decision
    S->>S: Set ACCEPTED and REJECTED statuses
    S->>K: Publish decision events
    K-->>N: Deliver events
    N-->>N: Email suppliers their outcomes
```
