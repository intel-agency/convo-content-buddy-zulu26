# ConvoContentBuddy - Architecture Design

**Generated:** 2026-04-03
**Repository:** intel-agency/convo-content-buddy-zulu26

---

## Executive Summary

ConvoContentBuddy is an autonomous, aerospace-grade real-time semantic assistant designed to listen to technical conversations (e.g., coding interviews) and proactively display relevant algorithmic solutions. The architecture emphasizes **high availability** (Triple Modular Redundancy), **sub-second latency** (hybrid vector-graph retrieval), and **ambient user experience** (zero-interaction UI).

---

## Architecture Principles

### 1. Aerospace-Grade Resilience (TMR)
- **Triple Modular Redundancy:** API.Brain service runs with `withReplicas(3)` in Aspire
- **N+2 Failover Strategy:** 3-tier fallback (Primary LLM → Secondary → Safe Mode)
- **Graceful Degradation:** System continues operating in degraded mode on failures

### 2. Real-Time Performance
- **Sub-500ms Semantic Matching:** Vector search via Qdrant gRPC
- **Sub-2s End-to-End Latency:** From speech to solution display
- **Zero-Interaction UI:** Information appears autonomously as conversation evolves

### 3. Hybrid Intelligence
- **Multi-Modal Retrieval:** Vector similarity + Graph traversal + LLM verification
- **Confidence Scoring:** LLM "Judge" filters false positives before UI push
- **Search Grounding:** Real-time solution retrieval via Google Search

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           USER BROWSER (Blazor WASM)                     │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐     │
│  │ Speech Interop   │  │ SignalR Client   │  │ Ambient UI       │     │
│  │ (webkitSpeech)   │  │ (WebSocket)      │  │ (Dashboard)      │     │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘     │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ WebSocket (SignalR)
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      API.BRAIN (ASP.NET Core 10) - TMR ×3               │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                     BuddyHub (SignalR)                            │  │
│  │                     Redis Backplane                               │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                 HYBRID RETRIEVAL PIPELINE                         │  │
│  │  1. Embedding (text-embedding-004)                                │  │
│  │  2. Vector Search (Qdrant gRPC) → Top-3 candidates                │  │
│  │  3. Graph Expansion (PostgreSQL) → Related problems               │  │
│  │  4. LLM Verification (Gemini 2.5 Flash) → Final match             │  │
│  │  5. Search Grounding (Google Search) → Solutions                  │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │              MODEL FAILOVER MANAGER (N+2)                         │  │
│  │  • Tier 1: Gemini 2.5 Flash + Search Grounding                    │  │
│  │  • Tier 2: Fallback Model (Azure OpenAI / Secondary Gemini)       │  │
│  │  • Tier 3: Safe Mode (Direct vector match, confidence: low)       │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │            SEMANTIC KERNEL + Microsoft.Extensions.AI              │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
          │                     │                     │
          │ gRPC                │ SQL                 │ Pub/Sub
          ▼                     ▼                     ▼
┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│    QDRANT       │   │   POSTGRESQL    │   │     REDIS       │
│  (Vector Store) │   │  (Graph Store)  │   │   (Backplane)   │
│                 │   │   + pgvector    │   │                 │
│  leetcode_      │   │                 │   │  SignalR state  │
│  problems       │   │  Problems       │   │  persistence    │
│  collection     │   │  ProblemEdges   │   │                 │
└─────────────────┘   └─────────────────┘   └─────────────────┘
```

---

## Architectural Layers

### Layer 1: Audio Input & Transcription
- **Technology:** Browser Web Speech API (`webkitSpeechRecognition`)
- **Flow:**
  1. Captures continuous audio streams from microphone
  2. Converts speech to timestamped text segments
  3. Filters silence and manages active conversation buffers
  4. Passes transcript chunks to Blazor via JS Interop

### Layer 2: Context & Intent Analysis ("The Brain")
- **Technology:** ASP.NET Core 10 + Semantic Kernel + Gemini 2.5 Flash
- **Process:**
  1. Receives transcript buffers via SignalR
  2. Generates embeddings using Gemini `text-embedding-004`
  3. Executes hybrid retrieval pipeline (see below)
  4. Identifies LeetCode problem title/number and programming language
  5. Triggers solution retrieval via Search Grounding

### Layer 3: Resource Retrieval (Hybrid Chain)
- **Mechanism:** Multi-stage retrieval combining:
  1. **Vector Search (Qdrant):** Cosine similarity on 1536-dim embeddings
  2. **Graph Expansion (PostgreSQL):** Traverses problem relationships
  3. **LLM Verification (Gemini):** Confirms match, filters false positives
  4. **Search Grounding (Google):** Retrieves optimal solutions, complexities

### Layer 4: Ambient UI
- **Technology:** Blazor WASM + Tailwind CSS + SignalR
- **Design:**
  - Non-intrusive dashboard-style display
  - **Live Feed:** Real-time transcript visualization
  - **Active Problem Card:** Detected challenge with confidence score
  - **Solution Panel:** Code snippets, complexity analysis, approach notes

---

## Core Components

### 1. ConvoContentBuddy.AppHost (Aspire Orchestrator)
- **Responsibility:** Service orchestration and lifecycle management
- **Key Features:**
  - Configures TMR with `withReplicas(3)` for API.Brain
  - Manages service discovery and connection strings
  - Orchestrates Qdrant, PostgreSQL, Redis containers
  - Generates Docker Compose manifests

### 2. ConvoContentBuddy.ServiceDefaults
- **Responsibility:** Shared resilience, observability, and health checks
- **Key Features:**
  - Polly resilience pipeline (Exponential Backoff, Circuit Breaker)
  - OpenTelemetry configuration (OTLP exporter)
  - Health check endpoints (`/health`, `/health/ready`)
  - Standardized HTTP client configuration

### 3. ConvoContentBuddy.API.Brain
- **Responsibility:** Core intelligence and hybrid retrieval logic
- **Key Services:**
  - `BuddyHub` (SignalR hub for real-time communication)
  - `HybridRetrieverService` (orchestrates retrieval pipeline)
  - `VectorSearchProvider` (Qdrant gRPC client)
  - `GraphTraversalProvider` (PostgreSQL queries)
  - `ModelFailoverManager` (N+2 failover routing)

### 4. ConvoContentBuddy.UI.Web
- **Responsibility:** Ambient, zero-interaction user interface
- **Key Components:**
  - `speechInterop.js` (Web Speech API wrapper)
  - SignalR client connection to `BuddyHub`
  - Real-time dashboard (transcript, problem cards, solutions)
  - Autonomous controller (debounced POST triggers)

### 5. ConvoContentBuddy.Data.Seeder
- **Responsibility:** Knowledge base initialization
- **Key Tasks:**
  - Parse LeetCode problem metadata (JSON/Markdown)
  - Generate embeddings via Gemini `text-embedding-004`
  - Upsert vectors to Qdrant `leetcode_problems` collection
  - Seed PostgreSQL graph edges (problem relationships)

### 6. ConvoContentBuddy.Core
- **Responsibility:** Shared DTOs, interfaces, and domain models
- **Key Contents:**
  - `ProblemDetectedEvent` (SignalR event model)
  - `TranscriptChunk` (speech buffer model)
  - `IEmbeddingService`, `IVectorSearchProvider` interfaces

---

## Hybrid Retrieval Pipeline

```
Transcript Buffer
       │
       ▼
┌──────────────────────────┐
│ 1. Embedding Generation   │
│    (text-embedding-004)   │
│    Output: 1536-dim vec   │
└──────────────────────────┘
       │
       ▼
┌──────────────────────────┐
│ 2. Vector Search (Qdrant) │
│    Input: Vector          │
│    Output: Top-3 matches  │
│    (Cosine similarity)    │
└──────────────────────────┘
       │
       ▼
┌──────────────────────────┐
│ 3. Graph Expansion        │
│    (PostgreSQL)           │
│    Input: Top-1 match ID  │
│    Output: Related probs  │
└──────────────────────────┘
       │
       ▼
┌──────────────────────────┐
│ 4. LLM Verification       │
│    (Gemini 2.5 Flash)     │
│    Input: Candidates      │
│    Output: Confirmed ID   │
│    (Confidence score)     │
└──────────────────────────┘
       │
       ▼
┌──────────────────────────┐
│ 5. Search Grounding       │
│    (Google Search)        │
│    Input: Problem ID      │
│    Output: Solutions      │
│    (Python, Java, C++)    │
└──────────────────────────┘
       │
       ▼
  SignalR Push to UI
```

---

## N+2 Failover Strategy

### Tier 1: Primary (Normal Operation)
- **Model:** Gemini 2.5 Flash + Search Grounding
- **Trigger:** Default path
- **Latency Target:** < 2s end-to-end

### Tier 2: Fallback (Rate Limit / Outage)
- **Model:** Azure OpenAI OR Secondary Gemini Key
- **Trigger:** Rate limit, timeout, or circuit breaker open
- **Behavior:** Switches to alternative provider seamlessly
- **User Notification:** "Switching to Standby Engine..."

### Tier 3: Safe Mode (All Cloud Services Unreachable)
- **Mechanism:** Deterministic local fallback
- **Behavior:** Bypass LLM verification, return top vector match
- **Output:** Problem match with `confidence: low` flag
- **User Notification:** "Safe Mode: Limited Analysis"

---

## Data Models

### Qdrant Schema (`leetcode_problems` collection)
```json
{
  "id": "problem_1",
  "vector": [0.123, 0.456, ...], // 1536 dimensions
  "payload": {
    "problem_id": 1,
    "title": "Two Sum",
    "difficulty": "Easy",
    "tags": ["array", "hash-table"]
  }
}
```

### PostgreSQL Schema

#### Problems Table
```sql
CREATE TABLE problems (
    id INTEGER PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    difficulty VARCHAR(50),
    description TEXT,
    embedding vector(1536) -- pgvector column
);
```

#### ProblemEdges Table (Adjacency List)
```sql
CREATE TABLE problem_edges (
    source_id INTEGER REFERENCES problems(id),
    target_id INTEGER REFERENCES problems(id),
    relationship_type VARCHAR(50), -- e.g., "similar", "follow-up"
    PRIMARY KEY (source_id, target_id)
);
```

---

## Resilience Patterns

### Polly Policies (ServiceDefaults)

1. **Exponential Backoff Retry**
   - Retries: 5
   - Delays: 1s, 2s, 4s, 8s, 16s
   - Use case: Transient network failures

2. **Circuit Breaker**
   - Break duration: 30 seconds
   - Threshold: 5 consecutive failures
   - Use case: Prevent cascade failures

3. **Fallback Policy**
   - Action: Return Safe Mode response
   - Use case: All retries exhausted

### Health Checks

- **Liveness Probe:** `/health` (Is service running?)
- **Readiness Probe:** `/health/ready` (Can service handle requests?)
- **Dependencies Checked:** Qdrant, PostgreSQL, Redis

---

## Observability

### OpenTelemetry Configuration

| Signal | Exporter | Destination |
|--------|----------|-------------|
| **Traces** | OTLP | Aspire Dashboard / Jaeger |
| **Metrics** | OTLP | Aspire Dashboard / Prometheus |
| **Logs** | OTLP | Aspire Dashboard / Loki |

### Key Metrics

- `semantic_matching_latency_ms` (Target: < 500ms)
- `e2e_latency_ms` (Target: < 2000ms)
- `vector_search_latency_ms`
- `llm_verification_latency_ms`
- `failover_tier_changes_total` (Counter)
- `active_signalr_connections` (Gauge)

### Distributed Tracing Spans

- `HybridRetriever.Execute`
  - `Embedding.Generate`
  - `VectorSearch.Query`
  - `GraphTraversal.Expand`
  - `LLMVerify.Judge`
  - `SearchGrounding.Fetch`

---

## Security Considerations

### API Keys
- Gemini API key stored in environment variables
- Redis/PostgreSQL passwords via Aspire secrets
- No hardcoded credentials in source code

### Browser Security
- HTTPS required for Web Speech API
- Microphone permission prompt required
- CORS configured for API endpoints

### Data Privacy
- Audio processed locally in browser
- Only transcripts sent to server (not raw audio)
- No persistent storage of conversation history

---

## Scalability Considerations

### Horizontal Scaling
- API.Brain: TMR with 3 replicas (stateless, Redis-backed)
- Qdrant: Can be clustered (Raft consensus)
- PostgreSQL: Read replicas for graph queries

### Performance Optimizations
- Vector search: gRPC (faster than REST)
- Redis caching: Frequent problem lookups
- Debounced UI triggers: Reduce API calls

---

## Future Enhancements (Out of Scope for V1)

- Multi-region deployment
- DB clustering (Patroni for PostgreSQL, Qdrant Raft)
- "Glider Mode" (IndexedDB + ONNX Runtime Web for offline operation)
- Support for additional problem platforms (HackerRank, CodeSignal)

---

## Architecture Decision Records (ADRs)

### ADR-001: Qdrant for Vector Storage
- **Decision:** Use Qdrant over Pinecone/Milvus
- **Rationale:** gRPC client, better .NET integration, self-hosted option

### ADR-002: PostgreSQL for Graph Storage
- **Decision:** Use PostgreSQL + pgvector over Neo4j
- **Rationale:** Single database for both graph and vector, simpler ops

### ADR-003: SignalR with Redis Backplane
- **Decision:** Use SignalR + Redis over raw WebSockets
- **Rationale:** Automatic reconnection, built-in scaling, .NET ecosystem

### ADR-004: Gemini 2.5 Flash over GPT-4
- **Decision:** Use Gemini for primary LLM
- **Rationale:** Search Grounding feature, cost efficiency, latency

---

**Last Updated:** 2026-04-03
**Status:** ✅ Complete
**Reviewers:** Architecture Team
