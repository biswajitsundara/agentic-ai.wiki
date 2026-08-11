## I. Core Foundations & Architecture

1. **Foundational LLM Mechanics**
   * How LLMs Work: Tokens, Context Windows & Probabilistic Generation
   * Prompt Engineering, In-Context Steering & Structured Outputs
   * Function Calling, Tool Use & Latency/Cost Constraint Basics

2. **The Modern AI Stack & Ecosystem**
   * Infrastructure Layer: Model Providers, Inference Engines & Tooling
   * Developer Experience: Agent Skills, Coding Assistants & Vibe Coding
   * Reliability Basics, Token Budgets & Failure Mode Prevention

3. **Agentic Architecture & Design Patterns**
   * Defining "Agentic": Autonomy, Decision Loops & Reasoning Engines
   * Core Agent Patterns: ReAct, Reflexion, Planning & Self-Correction
   * Orchestration Frameworks: LangChain & LangGraph Deep Dive

4. **Multi-Agent Systems & Protocol Standards**
   * Multi-Agent Collaboration, Swarm Intelligence & Orchestration Patterns
   * Model Context Protocol (MCP) Integration & Tool Standardisation
   * Agent-to-Agent (A2A) Protocols, Delegation & Distributed Workflows

5. **Agent Harness & Core Runtime**
   * Agent Harness Design, State Engines & Event-Driven Execution Loops
   * Sandbox Execution, Environment Interfaces & State Persistence
   * Failure Recovery, Loop Detection & Circuit Breakers (Timeouts, Replay Buffers, Human Overrides)


## II. Context & Information Access

1. **Context Engineering & Prompt Design**
   * Context Engineering: Beyond Simple Prompts & System Instructions
   * Dynamic Context Windows, Token Budgeting & Information Density
   * Structured Outputs, Schema Enforcement & In-Context Steering

2. **Memory Systems & Architecture**
   * Short-Term, Long-Term & Working Memory Models
   * State Management, Conversation History & Session Persistence
   * Memory Retrieval, Summarization & Cross-Session Recall

3. **Foundational RAG (Anchoring AI in Truth)**
   * Vector Databases, Embedding Models & Indexing Strategies
   * Document Processing: Dynamic Chunking & Metadata Enrichment
   * Semantic Retrieval, Dense vs. Sparse Search & Re-ranking

4. **Agentic & Advanced RAG Patterns**
   * Query Transformation, Decomposition & Multi-Query Expansion
   * Intent-Based Query Routing & Hybrid Search Integration
   * Self-Correction, Corrective RAG (CRAG) & Adaptive Retrieval Loops



## III. Safety, Control & Governance

*   **Understanding the AI Threat Surface**
    *   Hallucinations, Jailbreaks & Common Attack Vectors
    *   Data Privacy, PII Protection & Secure Data Handling
*   **Guardrails & Runtime Controls**
    *   Input/Output Filtering & Policy Enforcement
    *   Topic Control, Scope Alignment & Hallucination Mitigation
    *   Runtime Checks & Fallback Mechanisms
*   **Security & Sandboxing**
    *   Prompt Injection Defense (Direct & Indirect)
    *   Execution Isolation & Code Sandboxing
    *   Tool Gateway Architecture (API Proxy, OAuth Delegation, Rate Limiting & Unified Tool Registries)
    *   Permissions, RBAC & API Access Control
*   **Human-in-the-Loop (HITL) & Workflow Governance**
    *   Human Approval Workflows & Interventions
    *   Feedback Loops, Curation & Continuous Alignment
*   **Red Teaming & Production Readiness**
    *   Adversarial Red Teaming & Vulnerability Assessment
    *   Observability, Audit Logging & Compliance Standards
    *   Production Readiness & Benchmark Testing


## IV. Operational Excellence & Lifecycle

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
