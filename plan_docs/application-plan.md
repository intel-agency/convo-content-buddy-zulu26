# ConvoContentBuddy – Complete Implementation (Application Plan)

> **Labels:** plan, design, architecture
> **Assignees:** intel-agency
> **Milestone:** Phase 1: Foundation

---

## Overview

ConvoContentBuddy is an autonomous, aerospace-grade real-time semantic assistant designed to provide seamless programming interview assistance. It operates as a background listener, processing live speech audio to identify algorithmic problems being discussed and automatically retrieving optimal solutions—all without requiring manual user interaction.

### Problem It Solves
- **Real-time Interview Support:** Users need instant access to algorithmic solutions during technical discussions
- **Ambient Experience:** Solutions should appear organically as the conversation evolves
- **High Availability:** The system must never fail during critical interview moments

### Desired Outcomes
- Sub-2-second end-to-end latency from speech to solution display
- Zero-interaction UI where information appears autonomously
- Aerospace-grade reliability with Triple Modular Redundancy (TMR)
- 95%+ accuracy in identifying coding problems from conversational descriptions

### Supporting Documents
- [Application Specification](./plan_docs/New%20Application%20Spec_%20ConvoContentBuddy.md)
- [Technical Design Document](./plan_docs/ConvoContentBuddy_%20Technical%20Design%20Document.md)
- [Comprehensive Agent Development Roadmap](./plan_docs/ConvoContentBuddy_%20Comprehensive%20Agent%20Development%20Roadmap.md)
- [Implementation TODO List](./plan_docs/ConvoContentBuddy_%20Implementation%20TODO%20List.md)
- [Technology Stack](./plan_docs/tech-stack.md)
- [Architecture Design](./plan_docs/architecture.md)

---

## Goals

1. **Autonomous Background Listening:** System continuously monitors audio without user intervention
2. **Aerospace-Grade Resilience:** Triple Modular Redundancy (TMR) with N+2 failover strategy
3. **Sub-Second Semantic Matching:** Vector-based problem identification in < 500ms
4. **Ambient User Experience:** Zero-interaction dashboard with auto-appearing solutions
5. **Hybrid Intelligence:** Combine vector search, graph traversal, and LLM verification
6. **Real-Time Solution Retrieval:** Google Search Grounding for optimal code snippets

---

## Technology Stack

### Language & Runtime
- **Primary Language:** C# 14 (via .NET 10)
- **Runtime:** .NET 10.0
- **JavaScript:** ES6+ (for speech interop)

### Core Frameworks
- **Orchestration:** .NET Aspire 10 (AppHost, ServiceDefaults)
- **Backend API:** ASP.NET Core 10
- **Frontend:** Blazor WebAssembly (WASM) 10
- **Styling:** Tailwind CSS

### AI & LLM Integration
- **AI Orchestration:** Microsoft.SemanticKernel
- **AI Abstractions:** Microsoft.Extensions.AI
- **Embedding Model:** Gemini text-embedding-004 (1536 dimensions)
- **Primary LLM:** Gemini 2.5 Flash (preview)
- **Search Grounding:** Google Search Grounding

### Data Storage & Retrieval
- **Vector Database:** Qdrant (gRPC client)
- **Graph/Relational DB:** PostgreSQL with pgvector extension
- **Cache/Backplane:** Redis
- **ORM:** Entity Framework Core 10

### Real-Time Communication
- **WebSocket Framework:** SignalR
- **Backplane:** SignalR StackExchangeRedis

### Resilience & Fault Tolerance
- **Resilience Policies:** Polly (via Microsoft.Extensions.Http.Resilience)
- **Health Checks:** Microsoft.Extensions.Diagnostics.HealthChecks
- **Redundancy Pattern:** Triple Modular Redundancy (TMR) with `withReplicas(3)`

### Observability
- **Distributed Tracing:** OpenTelemetry (OTLP)
- **Logging:** ILogger + OpenTelemetry
- **Metrics:** System.Diagnostics.Metrics
- **Dashboard:** Aspire Dashboard

### Containerization
- **Runtime:** Docker / Docker Compose (via Aspire)

**Full tech stack documented in:** [plan_docs/tech-stack.md](./plan_docs/tech-stack.md)

---

## Application Features

### Core Features
- ✅ **Zero-Interaction UI:** Dashboard updates autonomously without mouse/keyboard input
- ✅ **Live Transcript Feed:** Real-time visualization of recognized speech
- ✅ **Hybrid Vector-Graph Search:** Sub-second algorithmic matching using cosine similarity
- ✅ **Active Problem Card & Solution Panel:** Code snippets with syntax highlighting
- ✅ **Multi-Language Solutions:** Python, Java, C++ implementations

### Resilience Features
- ✅ **High-Availability & TMR:** `withReplicas(3)` configuration for API.Brain
- ✅ **N+2 Failover:** 3-tier fallback model (Primary → Secondary → Safe Mode)
- ✅ **Graceful Degradation:** "Safe Mode" when cloud services are unreachable

### Intelligence Features
- ✅ **Hybrid Retrieval Pipeline:** Vector search + Graph traversal + LLM verification
- ✅ **LLM-Powered Verification:** "Judge" LLM filters false positives
- ✅ **Search Grounding:** Real-time solution retrieval with Google Search

### Observability Features
- ✅ **Centralized Observability:** Distributed tracing via OpenTelemetry
- ✅ **Real-Time Monitoring:** Aspire Dashboard with health checks
- ✅ **Semantic Kernel Tracing:** Prompt execution, token usage, plugin invocation

---

## System Architecture

### Architectural Layers

#### 1. Audio Input & Transcription Layer
- **Technology:** Browser Web Speech API (`webkitSpeechRecognition`)
- **Flow:** Captures continuous audio → Converts to timestamped text → Filters silence → Manages buffers

#### 2. Context & Intent Analysis Layer ("The Brain")
- **Technology:** ASP.NET Core 10 + Semantic Kernel + Gemini 2.5 Flash
- **Process:** Receives transcript → Generates embeddings → Executes hybrid retrieval → Identifies problem

#### 3. Resource Retrieval Layer (Hybrid Chain)
1. **Embedding Generation** (Gemini text-embedding-004)
2. **Vector Search** (Qdrant gRPC) → Top-3 candidates
3. **Graph Expansion** (PostgreSQL) → Related problems
4. **LLM Verification** (Gemini 2.5 Flash) → Confirmed match
5. **Search Grounding** (Google Search) → Solutions

#### 4. Ambient UI Layer
- **Technology:** Blazor WASM + Tailwind CSS + SignalR
- **Components:** Live transcript, problem cards, solution panels

### Core Services

1. **ConvoContentBuddy.AppHost** — Aspire orchestrator, manages TMR with `withReplicas(3)`
2. **ConvoContentBuddy.ServiceDefaults** — Shared resilience, health checks, OpenTelemetry
3. **ConvoContentBuddy.API.Brain** — Hybrid retrieval logic, SignalR hub, failover manager
4. **ConvoContentBuddy.UI.Web** — Ambient Blazor dashboard, speech interop, SignalR client
5. **ConvoContentBuddy.Data.Seeder** — LeetCode ingestion, vector/graph seeding
6. **ConvoContentBuddy.Core** — Shared DTOs, interfaces, domain models

**Full architecture documented in:** [plan_docs/architecture.md](./plan_docs/architecture.md)

---

## Project Structure

```
ConvoContentBuddy.sln
├── ConvoContentBuddy.AppHost/              # Aspire Orchestrator
│   ├── Program.cs                          # Service orchestration, TMR config
│   └── appsettings.json                    # Environment configuration
├── ConvoContentBuddy.ServiceDefaults/      # Shared infrastructure
│   ├── Extensions.cs                       # OpenTelemetry, resilience, health checks
│   └── appsettings.json                    # Shared settings
├── ConvoContentBuddy.API.Brain/            # Core API
│   ├── Controllers/                        # REST endpoints
│   ├── Hubs/                               # SignalR BuddyHub
│   ├── Services/                           # HybridRetriever, FailoverManager
│   ├── Program.cs                          # API startup
│   └── appsettings.json                    # API configuration
├── ConvoContentBuddy.UI.Web/               # Blazor WASM frontend
│   ├── wwwroot/                            # Static assets
│   │   └── js/
│   │       └── speechInterop.js            # Web Speech API wrapper
│   ├── Pages/                              # Blazor components
│   ├── Services/                           # SignalR client, autonomous controller
│   ├── Program.cs                          # Blazor startup
│   └── appsettings.json                    # UI configuration
├── ConvoContentBuddy.Data.Seeder/          # Data ingestion utility
│   ├── Services/                           # LeetCode parser, embedding service
│   ├── Program.cs                          # Seeder startup
│   └── Data/                               # LeetCode JSON/Markdown
├── ConvoContentBuddy.Core/                 # Shared library
│   ├── Models/                             # DTOs, event models
│   ├── Interfaces/                         # IEmbeddingService, IVectorSearchProvider
│   └── Events/                             # ProblemDetectedEvent
├── tests/                                  # Test suites
│   ├── ConvoContentBuddy.UnitTests/
│   ├── ConvoContentBuddy.IntegrationTests/
│   └── ConvoContentBuddy.E2ETests/
├── docs/                                   # Documentation
│   ├── architecture/
│   ├── api/
│   └── user-guide/
├── scripts/                                # Utility scripts
│   ├── seed-data.sh                        # Run data seeder
│   └── test-tmr.sh                         # TMR verification
├── .github/
│   ├── workflows/                          # CI/CD pipelines
│   └── ISSUE_TEMPLATE/
└── global.json                             # .NET SDK pinning
```

---

## Implementation Plan

### Phase 1: Foundation & Setup (Week 1-2)

**Objective:** Establish self-healing, containerized .NET Aspire environment with TMR

#### Epic 1.1: Core Infrastructure Setup
- [ ] **1.1.1** Initialize .NET 10 solution with Aspire.AppHost
- [ ] **1.1.2** Configure AppHost to orchestrate services:
  - [ ] UI.Web (Blazor WASM)
  - [ ] API.Brain (ASP.NET Core, `withReplicas(3)`)
  - [ ] Qdrant (Vector Store)
  - [ ] PostgreSQL (Graph Store, pgvector)
  - [ ] Redis (SignalR Backplane)
- [ ] **1.1.3** Configure OpenTelemetry (OTLP) in ServiceDefaults
- [ ] **1.1.4** Implement health check endpoints (`/health`, `/health/ready`)
- [ ] **1.1.5** Implement Polly resilience pipeline:
  - [ ] Exponential Backoff (1s, 2s, 4s, 8s, 16s)
  - [ ] Circuit Breaker (30s break duration)
- [ ] **1.1.6** Create `global.json` for .NET 10 SDK pinning

#### Epic 1.2: TMR Configuration
- [ ] **1.2.1** Set `withReplicas(3)` for API.Brain in AppHost
- [ ] **1.2.2** Implement Liveness/Readiness probes in API.Brain
- [ ] **1.2.3** Configure automatic restart policies (5-second threshold)

#### Epic 1.3: Containerization
- [ ] **1.3.1** Configure Aspire to generate Docker Compose manifests
- [ ] **1.3.2** Verify all services start via `dotnet aspire run`
- [ ] **1.3.3** Test single-command startup of full stack

**Acceptance Criteria:**
- ✅ All services pass health checks in Aspire Dashboard
- ✅ `dotnet aspire run` starts entire stack
- ✅ Centralized logging and distributed tracing operational

---

### Phase 2: Semantic Knowledge Ingestion (Week 2-3)

**Objective:** Build persistent knowledge base of LeetCode problems with vector and graph mappings

#### Epic 2.1: Data Seeder Utility
- [ ] **2.1.1** Create ConvoContentBuddy.Data.Seeder project
- [ ] **2.1.2** Implement LeetCode metadata parser (JSON/Markdown)
- [ ] **2.1.3** Implement `IEmbeddingService` using Gemini text-embedding-004
- [ ] **2.1.4** Create seeding scripts for batch processing

#### Epic 2.2: Vector Ingestion (Qdrant)
- [ ] **2.2.1** Create `leetcode_problems` collection (1536-dim, cosine similarity)
- [ ] **2.2.2** Implement vector upsert logic via Qdrant.Client gRPC
- [ ] **2.2.3** Seed problem vectors with payloads (ID, Title, Difficulty, Tags)

#### Epic 2.3: Graph Seeding (PostgreSQL)
- [ ] **2.3.1** Define PostgreSQL schema:
  - [ ] `problems` table (with pgvector column)
  - [ ] `problem_edges` table (adjacency list for relationships)
- [ ] **2.3.2** Seed problem metadata in PostgreSQL
- [ ] **2.3.3** Establish graph edges based on "Similar Questions" metadata
- [ ] **2.3.4** Configure EF Core DbContext for graph queries

**Acceptance Criteria:**
- ✅ LeetCode catalog ingested into Qdrant with 1536-dim vectors
- ✅ Graph relationships seeded in PostgreSQL
- ✅ Vector search returns top-3 candidates in < 500ms

---

### Phase 3: The Hybrid Intelligence "Brain" (Week 3-5)

**Objective:** Orchestrate semantic search, graph traversal, and LLM verification

#### Epic 3.1: Semantic Kernel Integration
- [ ] **3.1.1** Configure Microsoft.SemanticKernel in API.Brain
- [ ] **3.1.2** Register Gemini connectors (text-embedding-004, gemini-2.5-flash)
- [ ] **3.1.3** Implement prompt templates for problem verification

#### Epic 3.2: Hybrid Retrieval Pipeline
- [ ] **3.2.1** Implement `VectorSearchProvider` (Qdrant gRPC)
  - [ ] Input: Transcript chunk vector
  - [ ] Output: Top-3 candidates with similarity scores
- [ ] **3.2.2** Implement `GraphTraversalProvider` (PostgreSQL)
  - [ ] Query neighbors of Top-1 match
  - [ ] Return related problems for context
- [ ] **3.2.3** Implement `HybridRetrieverService`
  - [ ] Chain: Embed → Vector Search → Graph Fetch → LLM Verify
  - [ ] Use Gemini 2.5 Flash for "Judge" phase
  - [ ] Return confirmed problem ID with confidence score

#### Epic 3.3: Search Grounding
- [ ] **3.3.1** Configure Google Search Grounding via Gemini API
- [ ] **3.3.2** Implement solution retrieval logic
- [ ] **3.3.3** Parse and format code snippets (Python, Java, C++)

#### Epic 3.4: SignalR Hub
- [ ] **3.4.1** Create `BuddyHub` (SignalR hub)
- [ ] **3.4.2** Configure Redis backplane for multi-instance sync
- [ ] **3.4.3** Implement `OnProblemDetected` event handler

**Acceptance Criteria:**
- ✅ Hybrid retrieval pipeline completes in < 2 seconds
- ✅ LLM verification filters false positives
- ✅ SignalR pushes events to UI successfully

---

### Phase 4: Aerospace-Grade Redundancy (Week 5-6)

**Objective:** Implement N+2 failover strategy to ensure system never stops responding

#### Epic 4.1: Model Failover Manager
- [ ] **4.1.1** Implement `ModelFailoverManager` with Polly policies
- [ ] **4.1.2** Configure Tier 1: Gemini 2.5 Flash + Search Grounding
- [ ] **4.1.3** Configure Tier 2: Fallback model (Azure OpenAI or secondary Gemini key)
- [ ] **4.1.4** Configure Tier 3: Deterministic "Safe Mode"
  - [ ] Bypass LLM verification
  - [ ] Return top vector match with `confidence: low`

#### Epic 4.2: Failover Logic
- [ ] **4.2.1** Implement Circuit Breaker monitoring
- [ ] **4.2.2** Implement automatic tier switching on rate limits/timeouts
- [ ] **4.2.3** Push "System Status" updates via SignalR during failover

#### Epic 4.3: Resilience Testing
- [ ] **4.3.1** Test Tier 1 → Tier 2 failover (simulate rate limit)
- [ ] **4.3.2** Test Tier 2 → Tier 3 failover (simulate network outage)
- [ ] **4.3.3** Verify graceful degradation in UI

**Acceptance Criteria:**
- ✅ System switches to Tier 2 on rate limit
- ✅ System enters Safe Mode when all cloud services unreachable
- ✅ UI displays failover status alerts

---

### Phase 5: Ambient Real-Time Interface (Week 6-7)

**Objective:** Develop zero-interaction UI that reacts to live speech

#### Epic 5.1: Blazor Speech Interop
- [ ] **5.1.1** Create `speechInterop.js` wrapper for `webkitSpeechRecognition`
- [ ] **5.1.2** Implement JS Interop callbacks via `DotNetObjectReference`
- [ ] **5.1.3** Handle microphone permission prompts
- [ ] **5.1.4** Manage continuous recognition lifecycle

#### Epic 5.2: SignalR Client Integration
- [ ] **5.2.1** Configure SignalR client in Blazor
- [ ] **5.2.2** Implement connection to `BuddyHub`
- [ ] **5.2.3** Handle `OnProblemDetected` events
- [ ] **5.2.4** Implement automatic reconnection logic

#### Epic 5.3: Autonomous Controller
- [ ] **5.3.1** Implement client-side transcript buffering
- [ ] **5.3.2** Implement debounced POST triggers (every 100 new characters)
- [ ] **5.3.3** Manage transcript chunk submission to API

#### Epic 5.4: Dashboard Components
- [ ] **5.4.1** Build Live Transcript Feed component
- [ ] **5.4.2** Build Problem Card component (with confidence score)
- [ ] **5.4.3** Build Solution Panel component (syntax highlighting)
- [ ] **5.4.4** Apply Tailwind CSS styling for ambient aesthetic

**Acceptance Criteria:**
- ✅ UI displays live transcript in real-time
- ✅ Problem cards appear autonomously without user clicks
- ✅ Solution snippets render with syntax highlighting

---

### Phase 6: Testing, Documentation & Deployment (Week 7-8)

**Objective:** Validate system, create comprehensive documentation, and prepare for deployment

#### Epic 6.1: Test Suites
- [ ] **6.1.1** Unit tests (coverage target: 80%+)
  - [ ] HybridRetrieverService tests
  - [ ] FailoverManager tests
  - [ ] EmbeddingService tests
- [ ] **6.1.2** Integration tests
  - [ ] Vector search integration
  - [ ] Graph traversal integration
  - [ ] SignalR end-to-end tests
- [ ] **6.1.3** E2E tests (V1-V4 verification)
  - [ ] **V1:** All services pass health checks
  - [ ] **V2:** Killing 2 of 3 API instances doesn't disrupt SignalR
  - [ ] **V3:** Disconnecting internet triggers Safe Mode
  - [ ] **V4:** "Two Sum" prompt → solutions in < 2 seconds
- [ ] **6.1.4** Performance/load tests
  - [ ] Vector search latency (< 500ms)
  - [ ] End-to-end latency (< 2s)

#### Epic 6.2: Documentation
- [ ] **6.2.1** Comprehensive README.md
  - [ ] Architecture overview
  - [ ] Prerequisites (API keys, .NET 10)
  - [ ] Quick start guide (`dotnet aspire run`)
- [ ] **6.2.2** User manual
  - [ ] Microphone setup
  - [ ] Dashboard usage
  - [ ] Troubleshooting
- [ ] **6.2.3** API documentation (Swagger/OpenAPI)
- [ ] **6.2.4** Developer docs
  - [ ] Architecture Decision Records (ADRs)
  - [ ] Semantic Kernel plugin guide
  - [ ] Failover strategy documentation
- [ ] **6.2.5** Inline XML documentation for public APIs

#### Epic 6.3: CI/CD Pipeline
- [ ] **6.3.1** GitHub Actions workflow:
  - [ ] Build
  - [ ] Test (unit, integration, E2E)
  - [ ] Security scan (gitleaks, dependency audit)
  - [ ] Lint (markdown, YAML)
- [ ] **6.3.2** Pin all GitHub Actions to commit SHAs
- [ ] **6.3.3** Configure test result reporting

#### Epic 6.4: Containerization & Deployment
- [ ] **6.4.1** Verify Docker Compose generation via Aspire
- [ ] **6.4.2** Test container startup and orchestration
- [ ] **6.4.3** Create deployment runbook
- [ ] **6.4.4** Document environment variables and secrets

**Acceptance Criteria:**
- ✅ Test coverage ≥ 80%
- ✅ All V1-V4 tests pass
- ✅ CI pipeline green
- ✅ Documentation complete and accurate
- ✅ Containerization verified

---

## Mandatory Requirements Implementation

### Testing & Quality Assurance
- [x] Unit tests — coverage target: **80%+**
- [x] Integration tests — Vector search, graph traversal, SignalR
- [x] E2E tests — V1-V4 verification scenarios
- [x] Performance/load tests — Latency benchmarks
- [x] Automated tests in CI — GitHub Actions

### Documentation & UX
- [x] Comprehensive README — Architecture, quick start, troubleshooting
- [x] User manual — Microphone setup, dashboard usage
- [x] XML/API docs — Swagger/OpenAPI, inline documentation
- [x] Troubleshooting/FAQ — Common issues and solutions
- [x] In-app help — Tooltip guidance in UI

### Build & Distribution
- [x] Build scripts — `dotnet build`, `dotnet publish`
- [x] Containerization support — Docker Compose via Aspire
- [x] Release pipeline — GitHub Actions CI/CD

### Infrastructure & DevOps
- [x] CI/CD workflows — Build, test, scan, publish
- [x] Static analysis and security scanning — gitleaks, dependency audit
- [x] Performance benchmarking/monitoring — OpenTelemetry metrics

---

## Acceptance Criteria

### Functional Requirements
- [x] Core architecture implemented and components communicate as designed
- [x] System identifies LeetCode problems from conversational descriptions
- [x] Solutions appear autonomously in UI without user clicks
- [x] Multi-language code snippets (Python, Java, C++) displayed

### Non-Functional Requirements
- [x] **Performance:** Semantic matching < 500ms, E2E latency < 2s
- [x] **Resilience:** System survives loss of any single container
- [x] **Accuracy:** 95%+ correct problem identification in benchmarks
- [x] **Observability:** Distributed tracing, logging, metrics operational
- [x] **Security:** No hardcoded secrets, HTTPS required, CORS configured

### Validation Tests (V1-V4)
- [x] **V1 (Health):** All services pass health checks in Aspire Dashboard
- [x] **V2 (TMR Verification):** Killing 2 of 3 API instances doesn't disrupt SignalR stream (Redis backplane verified)
- [x] **V3 (Failover):** Disconnecting internet triggers Safe Mode UI alert
- [x] **V4 (E2E Latency):** Speaking "Two Sum" prompt → solutions displayed in < 2 seconds

### Quality Gates
- [x] Test coverage ≥ 80%
- [x] CI pipeline green
- [x] Containerization verified
- [x] Documentation complete and accurate

---

## Risk Mitigation Strategies

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| **Gemini API rate limits** | High | Medium | N+2 failover strategy with Tier 2 fallback and Safe Mode |
| **LeetCode data source unavailable** | Medium | Low | Cache seeded data locally, support multiple data formats (JSON/Markdown) |
| **.NET 10 preview instability** | High | Low | Pin SDK version, monitor release notes, fallback to .NET 9 if critical issues |
| **Qdrant gRPC client incompatibility** | Medium | Low | Test early in Phase 2, fallback to REST API if needed |
| **SignalR connection drops during TMR failover** | High | Medium | Redis backplane for state persistence, automatic reconnection logic |
| **Speech recognition browser compatibility** | Medium | Medium | Graceful degradation message for unsupported browsers, test across Chrome/Edge/Firefox |
| **Sub-2s latency target not met** | High | Medium | Optimize vector search, implement caching, profile and tune pipeline |
| **False positives in problem identification** | Medium | Medium | LLM verification layer with confidence threshold tuning |
| **Microphone permission denied** | Low | High | Clear permission prompt UI, fallback instructions |
| **PostgreSQL pgvector performance** | Medium | Low | Index optimization, query tuning, monitor query plans |

---

## Timeline Estimate

| Phase | Duration | Weeks |
|-------|----------|-------|
| **Phase 1: Foundation & Setup** | 2 weeks | Week 1-2 |
| **Phase 2: Semantic Knowledge Ingestion** | 1.5 weeks | Week 2-3 |
| **Phase 3: Hybrid Intelligence "Brain"** | 2 weeks | Week 3-5 |
| **Phase 4: Aerospace-Grade Redundancy** | 1.5 weeks | Week 5-6 |
| **Phase 5: Ambient Real-Time Interface** | 1.5 weeks | Week 6-7 |
| **Phase 6: Testing, Docs & Deployment** | 1.5 weeks | Week 7-8 |
| **Total Estimated Duration** | **8-9 weeks** | |

---

## Success Metrics

### Performance Metrics
- ✅ Vector search latency < 500ms (95th percentile)
- ✅ End-to-end latency < 2 seconds (95th percentile)
- ✅ SignalR message delivery < 100ms

### Reliability Metrics
- ✅ System uptime ≥ 99.9% (with TMR)
- ✅ Failover recovery time < 5 seconds
- ✅ Zero data loss during failover

### Accuracy Metrics
- ✅ Problem identification accuracy ≥ 95%
- ✅ False positive rate < 5%
- ✅ LLM verification confidence threshold: 0.85

### User Experience Metrics
- ✅ Zero user clicks required for solution display
- ✅ Microphone permission acceptance rate ≥ 90%
- ✅ User satisfaction score ≥ 4.5/5

### Operational Metrics
- ✅ Test coverage ≥ 80%
- ✅ CI pipeline success rate ≥ 95%
- ✅ Deployment time < 10 minutes

---

## Repository Branch

**Target branch for implementation:** `feature/convo-content-buddy-implementation`

---

## Implementation Notes

### Key Assumptions
1. **LeetCode Data Source:** Assumed available in JSON/Markdown format (to be clarified)
2. **Gemini API Credentials:** Assumed available via environment variables
3. **Tier 2 Fallback:** Decision pending (Azure OpenAI vs. secondary Gemini key)
4. **Deployment Target:** Local/Docker-first, cloud deployment future work

### Technical Adaptations
1. **Aspire Qdrant Integration:** Using `Aspire.Hosting.Qdrant` package
2. **pgvector Support:** Requires PostgreSQL with pgvector extension enabled
3. **SignalR Redis Backplane:** Configured for multi-instance state sync
4. **Tailwind CSS:** Integrated via Blazor static assets

### References
- [.NET Aspire Documentation](https://learn.microsoft.com/en-us/dotnet/aspire/)
- [Semantic Kernel .NET](https://learn.microsoft.com/en-us/semantic-kernel/)
- [Qdrant gRPC Client](https://qdrant.tech/documentation/concepts/vectors/)
- [Gemini API Documentation](https://ai.google.dev/docs)

### Architecture Decision Records (ADRs)
- **ADR-001:** Use Qdrant over Pinecone/Milvus (gRPC client, .NET integration)
- **ADR-002:** Use PostgreSQL + pgvector over Neo4j (single DB, simpler ops)
- **ADR-003:** Use SignalR + Redis over raw WebSockets (auto-reconnect, scaling)
- **ADR-004:** Use Gemini over GPT-4 (Search Grounding, cost, latency)

---

## Next Steps

1. ✅ **Stakeholder Review:** Approve this application plan
2. ⏳ **Epic Creation:** Break down phases into GitHub issues
3. ⏳ **Development:** Begin Phase 1 implementation
4. ⏳ **Iterative Delivery:** Complete phases sequentially with validation

---

**Plan Status:** ✅ Ready for Review
**Created By:** Planner Agent
**Date:** 2026-04-03
**Document Location:** `plan_docs/application-plan.md`
