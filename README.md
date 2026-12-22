### Hi, I'm Eltsen

CS Undergraduate @ **Sun Yat-sen University** | Focus: **Go Backend Systems & AI Agent Engineering**

---

### Featured Projects

#### 1. [Code Reviewer Agent](https://github.com/nokey-creat/code-reviewer-agent) — *Go Gateway Core Author*
> Event-driven AI code review platform triggered by GitHub PR webhooks, powered by Go Gateway, Kafka, MySQL, Python Claude Agent Worker, and Vue 3 console.

- **Owned the Go API Gateway** (`Gin` + `GORM` + `MySQL` + `franz-go` Kafka): GitHub Webhook HMAC-SHA256 verification & deduplication, async job pipeline (`review.requested` / `review.completed` / `review.dlq`), and `OrphanScanner` compensation loop for stuck jobs.
- **Real-time & Auth**: Built channel/context-based **SSE Hub** for live job progress streaming, GitHub OAuth + JWT + RBAC middleware, encrypted token storage, PR findings & human-in-the-loop reviewer moderation APIs.
- **Engineering Rigor**: Full unit & integration test suite, `smoke.sh` end-to-end checks, OpenAPI (`swagger.yaml`), Docker Compose, and GitHub Actions CI/CD.

#### 2. [ResearchAgentSystem](https://github.com/eltsen00/ResearchAgentSystem) — *Python / LangGraph Multi-Agent*
> Multi-agent collaborative research assistant built on LangGraph `StateGraph` with dynamic conditional routing.

- **5-Agent Reasoning Workflow**: Orchestrator (**Tree of Thoughts** planning) → Searcher (**ReAct** autonomous tool calling via `bind_tools`) → Extractor → Critic (**Reflection** multi-dimensional review & gap re-search loop) → Writer (cited Markdown reports).
- **Dual Memory System**: Short-term sliding-window memory with summary compression + long-term vector store via **ChromaDB** (`sentence-transformers`).

#### 3. [CDN_Scheduler](https://github.com/eltsen00/CDN_Scheduler) — *Go High-Performance Systems*
> Lock-free weighted consistent hashing CDN 302 scheduler driven by M/N/1 queuing theory for Apache Traffic Server.

- **Lock-Free Read Path**: Upgraded `sync.RWMutex + map` to `atomic.Pointer` immutable sorted slice + zero-alloc inline FNV-1a/`fmix32`, achieving **9.68 ns/op (`0 B/op, 0 allocs/op`)** — **10.3x faster** under concurrent reads and **9.2x faster** under concurrent ring rebuilds.
- **Verified Load Balancing**: Under heterogeneous degraded-node simulation (`5ms / 5ms / 30ms`), dynamic M/N/1 weighting reduced **Mean latency by 90.6%** and **P99 latency by 84.0%** vs. static consistent hashing; loopback HTTP 302 throughput reached **90k+ QPS (P99 2.18ms)** with **80%+** package test coverage (`go test -race`).

---

### Tech Stack

- **Languages**: Go, Python, C++, TypeScript
- **Backend & Infra**: Gin, GORM, MySQL, Redis, Kafka (`franz-go`), Docker, Linux, GitHub Actions
- **AI / Agent**: LangGraph, LangChain, Claude Agent SDK, RAG, ChromaDB, Tool Calling / ReAct / Reflection
