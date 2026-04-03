# ConvoContentBuddy - Technology Stack

**Generated:** 2026-04-03
**Repository:** intel-agency/convo-content-buddy-zulu26

---

## Language & Runtime

| Component | Technology | Version |
|-----------|-----------|---------|
| **Primary Language** | C# | 14 (via .NET 10) |
| **Runtime** | .NET | 10.0 |
| **SDK Version** | .NET SDK | 10.0.0 (rollForward: latestFeature) |
| **JavaScript** | JavaScript (ES6+) | For JS Interop (speechInterop.js) |

---

## Core Frameworks

| Category | Framework/Library | Version | Purpose |
|----------|------------------|---------|---------|
| **Orchestration** | .NET Aspire | 10.0 | Service orchestration, health checks, service discovery |
| **Backend API** | ASP.NET Core | 10.0 | Web API, SignalR, middleware |
| **Frontend** | Blazor WebAssembly (WASM) | 10.0 | Client-side UI framework |
| **Styling** | Tailwind CSS | Latest | Utility-first CSS framework |

---

## AI & LLM Integration

| Component | Library/Service | Version | Purpose |
|-----------|----------------|---------|---------|
| **AI Orchestration** | Microsoft.SemanticKernel | Latest | LLM plugin orchestration |
| **AI Abstractions** | Microsoft.Extensions.AI | Latest | AI abstraction layer |
| **Embedding Model** | Gemini text-embedding-004 | - | Vector embeddings (1536 dimensions) |
| **Primary LLM** | Gemini 2.5 Flash (preview) | gemini-2.5-flash-preview-09-2025 | Intent analysis, problem verification, search grounding |
| **Search Grounding** | Google Search Grounding | - | Real-time solution retrieval |

---

## Data Storage & Retrieval

| Type | Technology | Version | Purpose |
|------|-----------|---------|---------|
| **Vector Database** | Qdrant | Latest | Semantic vector search (gRPC client) |
| **Graph/Relational DB** | PostgreSQL | Latest (with pgvector) | Problem relationships, graph edges |
| **Cache/Backplane** | Redis | Latest | SignalR backplane, distributed state |
| **ORM** | Entity Framework Core | 10.0 | PostgreSQL data access |

---

## Real-Time Communication

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **WebSocket Framework** | SignalR | Real-time bidirectional communication |
| **Backplane** | SignalR StackExchangeRedis | Multi-instance SignalR state sync |
| **Client Library** | SignalR Client (Blazor) | Browser WebSocket connection |

---

## Resilience & Fault Tolerance

| Category | Library | Purpose |
|----------|---------|---------|
| **Resilience Policies** | Polly (via Microsoft.Extensions.Http.Resilience) | Retry, Circuit Breaker, Fallback |
| **Health Checks** | Microsoft.Extensions.Diagnostics.HealthChecks | Liveness/readiness probes |
| **Redundancy Pattern** | Triple Modular Redundancy (TMR) | API runs with `withReplicas(3)` |

---

## Observability & Monitoring

| Category | Technology | Purpose |
|----------|-----------|---------|
| **Distributed Tracing** | OpenTelemetry (OTLP) | End-to-end request tracing |
| **Logging** | ILogger + OpenTelemetry | Structured logging |
| **Metrics** | System.Diagnostics.Metrics | Performance counters |
| **Dashboard** | Aspire Dashboard | Real-time service monitoring |

---

## Development & Build Tools

| Tool | Purpose |
|------|---------|
| **dotnet CLI** | Build, run, test, publish |
| **Docker** | Containerization |
| **Docker Compose** | Multi-container orchestration (via Aspire) |
| **Git** | Version control |
| **GitHub CLI (gh)** | GitHub API interactions |

---

## NuGet Packages

### Core Aspire Packages
- `Aspire.Hosting.AppHost` (10.0)
- `Aspire.Hosting.Redis` (10.0)
- `Aspire.Hosting.PostgreSQL` (10.0)
- `Aspire.Hosting.Qdrant` (10.0)
- `Aspire.ServiceDefaults` (10.0)

### AI & Semantic Kernel
- `Microsoft.SemanticKernel` (Latest)
- `Microsoft.Extensions.AI` (Latest)
- `Microsoft.Extensions.AI.Abstractions` (Latest)

### Data Access
- `Qdrant.Client` (gRPC client)
- `Npgsql.EntityFrameworkCore.PostgreSQL` (10.0)
- `Npgsql.EntityFrameworkCore.PostgreSQL.Design` (10.0)
- `Microsoft.EntityFrameworkCore` (10.0)

### Web & Real-Time
- `Microsoft.AspNetCore.SignalR.StackExchangeRedis` (10.0)
- `Microsoft.AspNetCore.Components.WebAssembly` (10.0)
- `Microsoft.AspNetCore.Components.WebAssembly.Server` (10.0)

### Resilience
- `Microsoft.Extensions.Http.Resilience` (10.0)
- `Microsoft.Extensions.Diagnostics.HealthChecks` (10.0)

### Observability
- `OpenTelemetry.Extensions.Hosting` (Latest)
- `OpenTelemetry.Instrumentation.AspNetCore` (Latest)
- `OpenTelemetry.Instrumentation.Http` (Latest)
- `OpenTelemetry.Exporter.OpenTelemetryProtocol` (Latest)

---

## External Services

| Service | Purpose | Authentication |
|---------|---------|---------------|
| **Google Gemini API** | Embeddings, LLM inference, search grounding | API Key |
| **Google Search API** | Solution grounding | Via Gemini Search Grounding |

---

## Browser APIs

| API | Purpose |
|-----|---------|
| **webkitSpeechRecognition** | Browser-based speech-to-text |
| **WebAssembly** | Client-side .NET execution |

---

## Target Deployment Platforms

| Platform | Purpose | Status |
|----------|---------|--------|
| **Docker/Podman** | Container runtime | Primary |
| **Azure Container Apps** | Cloud deployment | Future |
| **Azure Kubernetes Service (AKS)** | Enterprise deployment | Future |

---

## Version Constraints

- **.NET SDK:** Must use version 10.0.0 or later (pinned in `global.json`)
- **Aspire:** Must use .NET Aspire 10.0 for Qdrant and PostgreSQL integration
- **C# Language Version:** 14 (via .NET 10)
- **PostgreSQL:** Must include `pgvector` extension for vector operations

---

## Dependencies Not Yet Determined

- [ ] LeetCode data source (JSON/Markdown format for seeding)
- [ ] Tier 2 fallback LLM provider (Azure OpenAI vs. secondary Gemini key)
- [ ] Target deployment environment (Azure, AWS, on-prem)

---

**Last Updated:** 2026-04-03
**Status:** ✅ Complete
