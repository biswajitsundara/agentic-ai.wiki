# A. Core Foundations & Architecture

### 1. Foundational LLM Mechanics & System Constraints
   * **How LLMs Work:** Tokens, Context Windows, Attention Mechanics & Probabilistic Generation
   * **Prompt Engineering & Steering:** In-Context Learning, System Instructions, Few-Shot Alignment & Structured Outputs
   * **Function Calling & Tool Mechanics:** Schema Enforcement (Pydantic/JSON Schema), Tool Definitions & Execution Boundaries
   * **Practical System Constraints:** Latency Budgets, Cost Controls, Rate Limits & Reliability Fundamentals
   * **System Design Basics:** Token Budgets, Rate Limits, Context Shrinkage & Failure Mode Prevention

### 2. Agentic Architecture & Design Patterns
   * **Defining "Agentic":** Autonomy, Decision Loops, Deterministic Bounds & Reasoning Engines
   * **Core Agent Patterns:** ReAct, Reflexion, Planning, Self-Correction & Plan-and-Execute
   * **Orchestration Frameworks:** LangChain & LangGraph Deep Dive (Graph State, Nodes, Edges & Conditional Routing)
   * **Framework Alternatives:** LlamaIndex, AutoGen, CrewAI & Native Runtime Harnesses

### 3. Multi-Agent Systems & Protocol Standards
   * **Multi-Agent Orchestration:** Hierarchical Delegation, Specialist Networks, Swarm Intelligence & Handoff Patterns
   * **Constrained Multi-Agent Coordination:** A2A-style Handoffs, Agent Identity & Permission Boundaries
   * **Failure Modes in Multi-Agent Systems:** Cascade Failure Propagation, Infinite Loops & When NOT to Use Multi-Agent Architecture
   * **Model Context Protocol (MCP):** MCP Specification, Standardized Tool Discovery & Agent-to-Agent (A2A) Protocols

### 4. Agent Harness & Core Runtime
   * **Harness Architecture:** State Engines, Event-Driven Execution Loops & Context Assembly
   * **Execution Environment:** Sandbox Execution, Code Sandboxing, Environment Interfaces & State Persistence
   * **Resilience & Loop Control:** Timeouts, Loop Detection, Replay Buffers, Failure Recovery & Circuit Breakers


# B. Context Engineering, Information Access & Memory

### 1. Context Engineering & Prompt Design
   * **Advanced Context Engineering:** Beyond Simple System Prompts & Hardcoded Contexts (System Instruction)
   * **Dynamic Context Windows:** Token Budgeting, Information Density Optimization & Context Compression
   * **In-Context Steering:** Schema Enforcement, Output Parsing & Fallback Parsing Strategies

### 2. Persistent Memory Systems & Architecture
   * **Memory Taxonomies:** Short-Term (Thread/Session), Long-Term, Working Memory, Episodic & Semantic Memory
   * **State Management & Storage:** Redis & PostgreSQL Persistence, Conversation History & Session Recovery
   * **Memory Lifecycle Management:** Controlled Writes, Provenance Tracking, Summarization Loops, Memory Retrieval, Cross-Session Recall, TTL, Updates & Deletions
   * **Memory Governance:** Conflicting Memory Resolution, Memory-Pollution Prevention & Cost-Aware Context Management

### 3. Production RAG (Ingestion & Indexing Pipeline)
   * **Data Ingestion & Parsing:** Production Parsing, Noise Cleaning, Structure-Aware & Document-Layout Chunking
   * **Metadata & Document Identity:** Metadata Enrichment, Unique Document ID Tracking, Deduplication & Versioning
   * **Incremental Indexing:** Real-Time Sync, Deletion Propagation, Pipeline Triggers & Re-indexing Strategies
   * **Vector Storage & Embedding Strategy:** Vector Databases, Embedding Models & Indexing Strategies
   * **Hybrid Retrieval & Re-Ranking:** Dynamic Chunking, Semantic Retrieval

### 4. Advanced Retrieval, Context Assembly & Evaluation
   * **Hybrid Search Systems:** Keyword (BM25) + Dense Vector Retrieval, Sparse Embeddings & Hybrid Fusion Scoring
   * **Search Optimization:** Metadata Filtering, Re-ranking Models (Cohere, Cross-Encoders) & Diversity Sampling
   * **Context Assembly & Grounding:** Citation Generation, Context Compression, Confidence Scoring & Abstention Mechanics
   * **RAG Evaluation & Testing:** Golden Retrieval Question Sets, Retrieval Metrics (MRR, NDCG, Hit Rate), Failure Analysis & Data Access Control


### 5. Agentic & Advanced RAG Patterns
   * **Query Transformation & Decomposition:** Multi-Query Expansion, Sub-Query Decomposition, Query Rewriting & HyDE (Hypothetical Document Embeddings)
   * **Intent-Based Routing & Hybrid Search Integration:** Query Intent Classification, Semantic Routing, Tool Selection & Dynamic Data Source Dispatching
   * **Self-Correction & Adaptive Retrieval:** Corrective RAG (CRAG), Active Retrieval Loops, Self-RAG Refinement & Dynamic Fallback Execution
   * **Agentic Execution & Reasoning Loops:** Planning Mechanics, Multi-Step Tool Orchestration, ReAct Loops & Reflection Frameworks


# C. Tool Management, Security & Governance

### 1. Typed Tools, Contracts & Boundary Control
   * **Tool Contract Design:** Typed Tool Contracts, Pydantic Schema Validation & Input Sanitization
   * **Security & Authorization:** Risk Tiers, Granular Authorization, Multi-Tenant Isolation & Approval Policies
   * **Result Validation & Auditability:** Post-Execution Validation, Payload Inspection & Audit Logging

### 2. Controlled Tool & MCP Gateway
   * **Gateway Architecture:** API Proxy, Unified Tool Registries, Secret Management & OAuth Delegation, Permissions, RBAC & API Access Control
   * **MCP behind the Gateway:** Standardizing External Tool Access, Discovery, and Isolation behind an Enterprise Proxy
   * **Execution Policies:** Timeouts, Retries, Idempotency Keys, Rate Limiting & Circuit Breakers

### 3. AI Threat Surface & Security Defenses
   * **Adversarial Security:** Direct & Indirect Prompt Injection Defenses, System Prompt Leaks & Jailbreak Defenses
   * **Data Security & Privacy:** PII Detection, Redaction, Data Masking, Data Loss Prevention (DLP) & Secure Data Handling
   * **Execution Isolation:** Code Execution Sandboxes (Docker, gVisor, E2B) & Network Access Isolation

### 4. Governance, HITL & Workflow Control
   * **Durable Human-in-the-Loop:** Human Approval Workflows, Interrupt/Resume Execution, Escalation Rules & Override Hooks
   * **Auditable Governance:** Decision Traceability, Policy Compliance (EU AI Act, NIST RMF, SOC2, HIPAA) & Feedback Loops

### 5. Guardrails & Runtime Controls
* Input/Output Filtering & Policy Enforcement
* Topic Control, Scope Alignment & Hallucination Mitigation
* Runtime Checks & Fallback Mechanisms

### 6. Red Teaming & Production Readiness
* Adversarial Red Teaming & Vulnerability Assessment
* Observability, Audit Logging & Compliance Standards
* Production Readiness & Benchmark Testing


# D. Async Services, API Architecture & Infrastructure

### 1. Production API Contracts & Services
* **REST & Async Interfaces:** FastAPI Contracts, Request/Response Schemas, Authentication Context & Tenant Isolation
* **Job & Session Management:** Async Job Creation, Task ID Tracking, Status Polling & Idempotent Requests
* **Service Health:** Readiness Probes, Liveness Checks, Graceful Degradation & System Metrics Endpoints

### 2. Asynchronous Processing & Task Workers
* **Distributed Task Queues:** Celery, Redis, RabbitMQ & Temporal Integration
* **Task Resiliency:** Worker Recovery, Retries, Dead-Letter Queues (DLQ), Task Cancellations & Workflow Resumption
* **Real-Time Streaming:** Server-Sent Events (SSE), WebSockets, Chunked Responses & Progress Streaming

### 3. Containerization, CI/CD & Production Infrastructure
* **Container Architecture:** Docker, Multi-Stage Builds, Docker Compose, Microservice Integration (API/Worker/DB/Redis)
* **Environment & Config Management:** Secrets Management, Environment Separation & Secure Deployment Pipelines
* **Deployment & CI/CD:** Automated Pipelines, Kubernetes Orchestration, Cloud Deployment (AWS/GCP/Azure) & Rollback Strategies
* **Operations & Reliability:** Load Testing, Incident Recovery, Cost Estimation Models & Operational Runbooks


## E. Evaluation, Observability, Cost & Production Readiness

### 1. Evaluation Frameworks & Quality Assurance
* **Non-Deterministic Testing:** Why Traditional Unit Tests Fail & Building Golden Datasets
* **Evaluation Methodologies:** Deterministic Checks, Heuristic Rules, Embedding Distances & LLM-as-a-Judge Design Patterns
* **Trajectory & Agent Evals:** Multi-Step Agent Trajectory Scoring, Tool Choice Evaluation & Hallucination Metrics
* **Continuous Testing:** Failure Analysis, Automated CI/CD Evaluation Gates & Regression Prevention

### 2. Observability, Tracing & Telemetry
* **End-to-End Tracing:** Execution Logs, Step Tracing, Graph Trajectory Visualizations & Debugging Tools
* **Platform Ecosystem:** Survey & Setup of AI Observability Platforms (LangSmith, Arize Phoenix, OpenTelemetry, Datadog)
* **Production Metrics:** Latency Buckets, Token Consumption, Cost Visibility & Real-Time Failure Monitoring

### 3. Cost, Latency & Token Optimization
* **Caching Architectures:** Exact-Match Caching, Semantic Caching & Prompt Caching Mechanisms
* **Model Strategy:** Model Distillation, Small Language Models (SLMs), Dynamic Model Routing & Fallback Tiering
* **Traffic Control:** Token Budgeting, Cost Caps, Rate Limiters & Concurrency Controls

### 4. Architecture Review & Senior Engineering Communication
* **Architecture Review Board (ARB):** Conducting Architecture, Threat-Model, Evaluation-Coverage & Scalability Reviews
* **Engineering Communication:** Writing Architectural Decision Records (ADRs), Trade-off Analysis & Remediation Plans
* **Evidence & Portfolio Artifacts:** Architecture Walkthroughs, Production-Path Demos, Failure-Recovery Presentations & Case Studies
# IV. Operational Excellence & Lifecycle

1. **Observability, Tracing & Telemetry**
   * Execution Logs, Step Tracing & Trajectory Visualizations
   * Real-Time Monitoring & Production Reliability
   * Survey of AI Observability Platforms (LangSmith, Phoenix, Arize, Datadog)

2. **Evaluation, Testing & Quality Assurance**
   * Why Traditional Software Testing Fails for Non-Deterministic AI
   * Golden Datasets, Failure Analysis & Edge-Case Identification
   * Continuous Eval Loops: Catching Regressions & Hallucinations Before Production

3. **Benchmarking & Automated Evals**
   * LLM-as-a-Judge Design Patterns & Metric Calibration
   * Trajectory Quality Evaluation & Multi-Step Agent Scoring
   * Automated CI/CD Regression Testing for AI Pipelines

4. **Cost, Performance & Token Optimization**
   * Caching Strategies (Semantic Caching, Exact Match, Prompt Caching)
   * Dynamic Model Routing, Distillation & Token Budgeting
   * Rate Limits, Latency Optimization & Concurrency Management

5. **Deployment & Enterprise Infrastructure**
   * Environment Management, Containerization & CI/CD Pipelines
   * State Persistence, Memory Storage & Session Recovery
   * Scaling Strategies, Load Balancing & High-Availability Architecture
   * Resilience & High Availability (Circuit Breakers, Retry Strategies, Bulkheads & Graceful Fallbacks)
