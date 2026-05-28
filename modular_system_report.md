# AI-Augmented QA Infrastructure: Modular System Report

**Audience:** Engineers building or reviewing this system as a set of independently deployable jobs and services.

**Framing:** This document treats every component of the AI-augmented QA architecture as a **separate module** — its own job, its own container, its own clear inputs and outputs, its own tech stack. Think of it as a Jenkins pipeline view: each module is a job, jobs have upstream/downstream dependencies, and the whole system is a directed graph of work that flows from triggers (a new spec, a code commit, a schedule) to outcomes (validated tests, executed runs, triaged failures, an enriched substrate).

**How to read this document:** Each module section follows the same template — purpose, trigger, inputs, outputs, tech stack, deployment shape, internal architecture. You can read any section in isolation. The first three sections (system topology, pipeline topology, the module template) give you the framework; sections 4-15 are the modules themselves; sections 16-18 cover deployment, observability, and rollout.

---

## Table of contents

1. [System topology: the whole graph at once](#1-system-topology-the-whole-graph-at-once)
2. [Pipeline topology: how Jenkins jobs map to modules](#2-pipeline-topology-how-jenkins-jobs-map-to-modules)
3. [The module template](#3-the-module-template)
4. [Module: Substrate stores](#4-module-substrate-stores)
5. [Module: Substrate API service](#5-module-substrate-api-service)
6. [Module: Source ingestion jobs](#6-module-source-ingestion-jobs)
7. [Module: Embedding and indexing service](#7-module-embedding-and-indexing-service)
8. [Module: Knowledge graph builder](#8-module-knowledge-graph-builder)
9. [Module: Test generation service](#9-module-test-generation-service)
10. [Module: Test compiler](#10-module-test-compiler)
11. [Module: Orchestrator](#11-module-orchestrator)
12. [Module: Test runner pool](#12-module-test-runner-pool)
13. [Module: Failure classifier](#13-module-failure-classifier)
14. [Module: Triage agent](#14-module-triage-agent)
15. [Module: Self-healing agent](#15-module-self-healing-agent)
16. [Module: Dashboard and reporting](#16-module-dashboard-and-reporting)
17. [Cross-cutting concerns: queues, events, observability](#17-cross-cutting-concerns-queues-events-observability)
18. [Deployment topology: containers and Kubernetes](#18-deployment-topology-containers-and-kubernetes)
19. [The Jenkins pipeline view, end to end](#19-the-jenkins-pipeline-view-end-to-end)

---

## 1. System topology: the whole graph at once

Before drilling into modules, here's the entire system as a graph. Boxes are modules; arrows are data or control flow.

```mermaid
flowchart TB
    subgraph Sources["External sources"]
        Jira[Jira tickets]
        Confluence[Specs / Confluence]
        Git[Git commits]
        Telemetry[Production telemetry]
    end

    subgraph Ingest["Ingestion layer"]
        Ingestion[Source ingestion jobs]
        Embed[Embedding and indexing service]
        GraphBuild[Knowledge graph builder]
    end

    subgraph Substrate["Substrate (the moat)"]
        VectorDB[(Vector DB<br/>pgvector / Pinecone)]
        GraphDB[(Knowledge graph<br/>Neo4j)]
        Warehouse[(Telemetry warehouse<br/>Snowflake / ClickHouse)]
        Corpus[(Test corpus<br/>Postgres + TimescaleDB)]
        SubstrateAPI[Substrate API service]
    end

    subgraph Generation["Generation"]
        GenService[Test generation service]
        Compiler[Test compiler]
    end

    subgraph Execution["Execution"]
        Orchestrator[Orchestrator]
        RunnerPool[Test runner pool]
        Classifier[Failure classifier]
    end

    subgraph Diagnosis["Diagnosis"]
        TriageAgent[Triage agent]
        SelfHeal[Self-healing agent]
    end

    subgraph UI["Visibility"]
        Dashboard[Dashboard and reporting]
    end

    Jira --> Ingestion
    Confluence --> Ingestion
    Git --> Ingestion
    Telemetry --> Ingestion

    Ingestion --> Embed
    Ingestion --> GraphBuild
    Ingestion --> Warehouse

    Embed --> VectorDB
    GraphBuild --> GraphDB

    VectorDB --> SubstrateAPI
    GraphDB --> SubstrateAPI
    Warehouse --> SubstrateAPI
    Corpus --> SubstrateAPI

    SubstrateAPI --> GenService
    GenService --> Compiler
    Compiler --> Corpus

    SubstrateAPI --> Orchestrator
    Orchestrator --> RunnerPool
    RunnerPool --> Classifier
    Classifier -->|product failure| TriageAgent
    Classifier -->|drift / non-bug| SelfHeal

    SubstrateAPI --> TriageAgent
    SubstrateAPI --> SelfHeal

    RunnerPool --> Corpus
    TriageAgent --> Corpus
    SelfHeal --> Corpus

    Corpus --> Dashboard
    SubstrateAPI --> Dashboard

    style Substrate fill:#fff4e1,stroke:#d97706
    style Generation fill:#e0f2fe,stroke:#0369a1
    style Execution fill:#fef2f2,stroke:#b91c1c
    style Diagnosis fill:#f0fdf4,stroke:#15803d
```

Three things to notice:

**The substrate is the spine.** Almost every other module reads from or writes to the substrate via the Substrate API. Take the API down and most other modules can't function. This is why the API needs redundancy.

**The flow is mostly left-to-right and top-to-bottom**, with one critical exception: every result eventually flows back into the corpus and (via embedding) into the vector DB. That backwards flow is the feedback loop that makes the system improve over time.

**Several "fan-in" points exist** where multiple sources feed one module (the Substrate API receives from four stores; the Test corpus receives from runner, triage, self-healing, and compiler). These are natural bottleneck candidates and need careful capacity planning.

---

## 2. Pipeline topology: how Jenkins jobs map to modules

If you're operating this as Jenkins pipelines (or Tekton, GitHub Actions, Argo Workflows — same shape), the modules correspond to jobs with the following dependency structure.

```mermaid
flowchart LR
    subgraph Triggers
        T1[Schedule: daily 02:00]
        T2[Webhook: Jira update]
        T3[Webhook: Git push to spec/]
        T4[Webhook: Git push to product]
        T5[Webhook: test result]
    end

    subgraph IngestPipe["Pipeline: Substrate refresh"]
        J1[Job: pull-jira]
        J2[Job: pull-confluence]
        J3[Job: pull-telemetry]
        J4[Job: pull-git]
        J5[Job: embed-and-index]
        J6[Job: graph-build]
    end

    subgraph GenPipe["Pipeline: Test generation"]
        J7[Job: detect-spec-change]
        J8[Job: generate-intents]
        J9[Job: validate-intents]
        J10[Job: compile-tests]
        J11[Job: dedupe-and-register]
    end

    subgraph ExecPipe["Pipeline: Test execution"]
        J12[Job: orchestrate-run]
        J13[Job: provision-env]
        J14[Job: run-tests-shard-N]
        J15[Job: collect-results]
        J16[Job: classify-failures]
    end

    subgraph DiagPipe["Pipeline: Diagnosis"]
        J17[Job: triage-failure]
        J18[Job: self-heal-test]
        J19[Job: open-pr]
    end

    T1 --> J1
    T1 --> J2
    T1 --> J3
    T2 --> J1
    J1 --> J5
    J2 --> J5
    J2 --> J6
    J4 --> J6
    J3 --> J5

    T3 --> J7
    J7 --> J8
    J5 -.read substrate.-> J8
    J8 --> J9
    J9 --> J10
    J10 --> J11

    T4 --> J12
    J11 -.new tests available.-> J12
    J12 --> J13
    J13 --> J14
    J14 --> J15
    J15 --> J16

    J16 -->|product bug| J17
    J16 -->|test drift| J18
    J18 --> J19
    J17 --> J19
```

A few things this view makes obvious that the previous one didn't:

**Jobs naturally group into four pipelines.** Substrate refresh, test generation, test execution, and diagnosis. Each pipeline has its own trigger profile (scheduled vs webhook vs upstream-completion), its own SLA, and its own owner.

**The substrate refresh pipeline is the foundation.** It runs continuously, mostly on schedule, and its outputs are *read* by every other pipeline. If it falls behind, the whole system makes decisions on stale data.

**Test execution fans out and back in.** One run shards across many parallel runner jobs (`run-tests-shard-N`), and the results converge in `collect-results`. This is where Jenkins matrix builds or Kubernetes Job parallelism shines.

**Diagnosis is the conditional pipeline.** It only runs on failures, and the path it takes depends on the classifier's output — product bug goes to triage, drift goes to self-healing.

---

## 3. The module template

Every module section below follows this exact template. Knowing the template makes the rest of the document faster to skim.

| Field | What it tells you |
|---|---|
| **Purpose** | One sentence: what this module exists to do. |
| **Trigger** | What causes this module to run — schedule, event, upstream completion, manual. |
| **Inputs** | What data or signals it consumes. |
| **Outputs** | What it produces and where the output goes. |
| **Tech stack** | Languages, frameworks, data stores specific to this module. |
| **Deployment shape** | Long-lived service, batch job, on-demand worker, etc. |
| **Resource profile** | CPU/memory/network characteristics. Drives Kubernetes resource requests. |
| **Scaling axis** | What you scale up when load grows. |
| **Failure mode** | What happens if this module breaks; what other modules degrade. |
| **Internal architecture** | A diagram of the module's internal structure. |

---

## 4. Module: Substrate stores

| Field | Detail |
|---|---|
| **Purpose** | Persist the four kinds of knowledge the rest of the system depends on: semantic (vector), structural (graph), behavioral (telemetry), historical (test corpus). |
| **Trigger** | Long-lived. Always running. |
| **Inputs** | Writes from the embedding service, graph builder, ingestion jobs, runner, triage, self-healing, compiler. |
| **Outputs** | Reads, exclusively via the Substrate API service. Never queried directly by other modules. |
| **Tech stack** | Postgres 16 + pgvector (vectors); Neo4j 5 or Memgraph (graph); Snowflake / BigQuery / ClickHouse (warehouse — pick what your org runs); Postgres + TimescaleDB (corpus). |
| **Deployment shape** | Managed services in production (RDS, Neo4j Aura, Snowflake). StatefulSets in Kubernetes if self-hosting. |
| **Resource profile** | Storage-heavy. Memory-heavy for hot indexes. Network-heavy when many readers. |
| **Scaling axis** | Vertical for write-heavy (single-writer Postgres). Horizontal read replicas for read-heavy. Sharding for the warehouse only. |
| **Failure mode** | Hard dependency. Substrate down → most other modules degraded or stopped. Mitigate with read replicas and multi-AZ deployment. |

### Internal architecture

```mermaid
flowchart LR
    subgraph SubstrateStores["Substrate Stores"]
        direction TB
        PG[(Postgres + pgvector<br/>~50GB hot)]
        Neo[(Neo4j<br/>~10GB hot)]
        Snow[(Snowflake<br/>multi-TB cold)]
        Corpus[(Postgres + TimescaleDB<br/>~100GB)]
    end

    Embed[Embedding service] -->|UPSERT vectors| PG
    GraphB[Graph builder] -->|MERGE nodes/edges| Neo
    Ingest[Ingestion jobs] -->|COPY events| Snow
    Compiler --> Corpus
    Runner --> Corpus
    TriageAg[Triage agent] --> Corpus

    PG --> API[Substrate API]
    Neo --> API
    Snow --> API
    Corpus --> API
```

### Why each store

- **pgvector** for semantic similarity. Start here unless your scale demands Pinecone. The operational simplicity of "it's just Postgres" is worth a lot.
- **Neo4j** for graph traversal. Cypher queries make impact analysis ("what tests cover this code path") tractable. Skip if you're under ~50k nodes.
- **Snowflake / equivalent** for telemetry. Use what already exists in your org. Don't introduce a new analytics warehouse just for QA.
- **Postgres + TimescaleDB** for the corpus. The corpus is fundamentally tabular (tests, runs, results) with time-series characteristics (run history). TimescaleDB extension gives you efficient time-bucketed queries for free.

---

## 5. Module: Substrate API service

| Field | Detail |
|---|---|
| **Purpose** | Provide a single, stable interface for all reads and writes against the substrate. Every other module talks to this service, never directly to the underlying stores. |
| **Trigger** | Long-lived HTTP service. |
| **Inputs** | HTTP/gRPC requests from generation, runner, triage, self-healing, dashboard. Event stream subscriptions for write paths. |
| **Outputs** | Query responses; writes propagated to underlying stores. |
| **Tech stack** | Python (FastAPI) or Go (chi/gin). gRPC optional for high-throughput internal calls. SQLAlchemy or sqlc for DB access. neo4j-python-driver for graph. |
| **Deployment shape** | Long-lived service, multiple replicas behind a load balancer. |
| **Resource profile** | CPU-light per request. Memory dominated by connection pools and caches. Latency-sensitive. |
| **Scaling axis** | Horizontal. Stateless service; add replicas as concurrent reader count grows. |
| **Failure mode** | Hard dependency. If down, generation, runner, triage all fail. Run minimum 3 replicas across AZs. |

### Internal architecture

```mermaid
flowchart TB
    subgraph API["Substrate API Service"]
        direction TB
        Router[HTTP/gRPC router]
        Auth[Auth middleware]
        Cache[Redis cache layer]
        VecAdapter[Vector adapter]
        GraphAdapter[Graph adapter]
        WarehouseAdapter[Warehouse adapter]
        CorpusAdapter[Corpus adapter]
    end

    Client[Calling modules] --> Router
    Router --> Auth
    Auth --> Cache
    Cache -->|miss| VecAdapter
    Cache -->|miss| GraphAdapter
    Cache -->|miss| WarehouseAdapter
    Cache -->|miss| CorpusAdapter

    VecAdapter --> PG[(pgvector)]
    GraphAdapter --> Neo[(Neo4j)]
    WarehouseAdapter --> Snow[(Snowflake)]
    CorpusAdapter --> Corpus[(Test corpus)]
```

### Key API surface

The API is small and opinionated. A few representative endpoints:

```
GET  /v1/similar-bugs?description=...&limit=5
GET  /v1/dependent-features/{feature_id}
GET  /v1/realistic-inputs/{api_name}
GET  /v1/tests-for/{feature_id}
GET  /v1/flake-score/{test_id}
POST /v1/tests                          # register a generated test
POST /v1/runs                           # record a run result
POST /v1/triage-hypotheses              # record a hypothesis
GET  /v1/timeline/{test_id}             # for triage
```

Notice what's *not* there: no SQL pass-through, no raw vector queries, no graph traversal exposed directly. The API enforces a vocabulary. If a new caller needs a new query shape, they add an endpoint with explicit semantics, not a generic query interface. This is what keeps the substrate from becoming a leaky abstraction.

---

## 6. Module: Source ingestion jobs

| Field | Detail |
|---|---|
| **Purpose** | Pull fresh data from external sources (Jira, Confluence, Git, telemetry warehouse) into the substrate's raw-data staging area. |
| **Trigger** | Schedule (daily/hourly) for most sources; webhook for high-priority updates (e.g., new spec lands, P0 bug filed). |
| **Inputs** | API credentials for each source; last-successful-sync timestamps; anonymization rules (for telemetry). |
| **Outputs** | Normalized JSONL files in object storage (S3/GCS/Azure Blob), one per source per run, plus updates to a "what's new" event stream. |
| **Tech stack** | Python; source-specific clients (`jira-python`, `atlassian-python-api`, `pygithub`); Apache Airflow or Dagster for orchestration; S3/GCS for staging. |
| **Deployment shape** | Batch jobs. Kubernetes CronJobs or Airflow DAGs. Short-lived (minutes to ~1 hour for large pulls). |
| **Resource profile** | Network-heavy on pull, IO-heavy on staging write. Bursty. |
| **Scaling axis** | Per-source parallelism. Each source pulls independently. |
| **Failure mode** | Soft dependency. If a single source's job fails, only data from that source goes stale; rest of system keeps working with last-known-good. Alert if any source is more than 24h stale. |

### Internal architecture

```mermaid
flowchart LR
    subgraph IngestionJob["Ingestion job (one per source)"]
        Schedule[Trigger:<br/>cron / webhook] --> Fetch[Source client<br/>API call]
        Fetch --> Normalize[Normalizer:<br/>map to common schema]
        Normalize --> Anon[Anonymizer<br/>telemetry only]
        Anon --> Stage[Stage to S3<br/>as JSONL]
        Stage --> Emit[Emit event:<br/>NEW_DATA_AVAILABLE]
    end

    Jira[Jira API] --> Fetch
    Conf[Confluence API] --> Fetch
    Git[GitHub API] --> Fetch
    TelemetryDB[Telemetry DB] --> Fetch

    Stage --> S3[(S3 staging)]
    Emit --> Bus[Event bus]
```

### Why staging exists

Notice the staging step. The ingestion jobs don't write directly to the vector DB or knowledge graph. They write normalized JSONL to S3, then emit an event. This separation matters because:

- **Re-processing is cheap.** If the embedding logic changes, you re-embed from staging without re-pulling from Jira (which has rate limits).
- **Multiple consumers.** Both the embedding service and the graph builder may consume the same staged data with different transformations.
- **Anonymization is auditable.** Telemetry is anonymized at the staging step, before anything else sees it. The unanonymized data never crosses this boundary.

### Anonymization rules (for telemetry)

Non-negotiable rules for any telemetry that lands in the substrate:

- Customer identifiers replaced with deterministic hashes (so you can group by customer without identifying them).
- PII fields (emails, IPs, names) hashed or removed entirely.
- Configuration values that could be proprietary (e.g., custom URL categories) generalized to their category, not their literal value.
- Aggregation thresholds: any metric tied to fewer than N customers is rolled up to avoid singling out one customer's behavior.

---

## 7. Module: Embedding and indexing service

| Field | Detail |
|---|---|
| **Purpose** | Convert staged text content (specs, bugs, RCAs) into vector embeddings and write them to the vector store with metadata for filtering. |
| **Trigger** | Event-driven: subscribes to `NEW_DATA_AVAILABLE` events from ingestion. Also runs on schedule for full re-embedding when models change. |
| **Inputs** | Staged JSONL from S3; embedding model API (OpenAI, Voyage, Cohere) or self-hosted endpoint; metadata schema. |
| **Outputs** | Vector + metadata rows in pgvector (or Pinecone). One log entry per chunk embedded. |
| **Tech stack** | Python; `openai` / `voyageai` / `cohere` SDKs; `tiktoken` for chunking by tokens; LangChain text splitters or custom; Celery or RQ for queueing. |
| **Deployment shape** | Long-lived worker pool (3-10 replicas). Pulls jobs from a queue. |
| **Resource profile** | CPU-light, network-heavy (calling embedding API), memory-light per worker. |
| **Scaling axis** | Horizontal. Add workers when the embedding queue grows. Bottleneck is usually embedding API rate limits, not workers. |
| **Failure mode** | Soft dependency. If down, vector store goes stale; semantic search degrades over time but doesn't break. Alert if queue depth exceeds threshold. |

### Internal architecture

```mermaid
flowchart TB
    Bus[Event bus] -->|NEW_DATA_AVAILABLE| Worker
    
    subgraph Worker["Embedding worker (replica)"]
        direction TB
        Pull[Pull staged JSONL from S3]
        Chunk[Chunk by semantic boundaries<br/>~500 tokens with overlap]
        Embed[Call embedding API<br/>batched]
        Meta[Attach metadata:<br/>source, type, date, area]
        Write[UPSERT to vector DB]
        Log[Emit telemetry]
    end

    Pull --> Chunk
    Chunk --> Embed
    Embed --> Meta
    Meta --> Write
    Write --> Log

    S3[(S3 staging)] --> Pull
    EmbedAPI[Embedding API<br/>OpenAI / Voyage] --> Embed
    Write --> PG[(pgvector)]
```

### Chunking strategy

The single most important design decision in this module is chunking.

- **Don't embed entire documents.** A 50-page spec embedded as one vector loses all granularity. Search returns the document; the user wanted the section.
- **Chunk at semantic boundaries.** Sections, paragraphs, code blocks. Use a recursive splitter that respects markdown structure rather than a hard token cutoff.
- **Overlap.** 10-20% overlap between adjacent chunks so that concepts spanning a boundary are still findable.
- **One concept per chunk.** If a chunk answers more than one question well, it's too big.

### Re-embedding cadence

- **Incremental:** every new piece of content goes through embedding immediately on ingestion.
- **Periodic full rebuild:** monthly, against the latest embedding model. Models improve; old vectors become stale relative to new queries.
- **Triggered rebuild:** when the embedding model changes or when query quality metrics degrade.

---

## 8. Module: Knowledge graph builder

| Field | Detail |
|---|---|
| **Purpose** | Maintain the structural model of the product as a graph: services, features, APIs, dependencies, ownership. |
| **Trigger** | Event-driven on ingestion of design docs, code commits, or API schema changes. Scheduled full rebuild weekly. |
| **Inputs** | Staged design docs (for LLM-assisted entity extraction), code repository (for static analysis), API schemas (OpenAPI/protobuf). |
| **Outputs** | Cypher MERGE statements applied to Neo4j. Audit log of every node/edge change. |
| **Tech stack** | Python; tree-sitter or language-specific parsers for static analysis; OpenAPI parsers; LLM calls (Claude/GPT) for prose extraction; Neo4j driver. |
| **Deployment shape** | Hybrid: scheduled CronJob for full rebuilds; queue-driven worker for incremental. |
| **Resource profile** | LLM call latency-bound for prose extraction; CPU-bound for static analysis. |
| **Scaling axis** | Horizontal for incremental updates. Full rebuild is single-process, accepted because it's weekly. |
| **Failure mode** | Soft dependency. If down, graph goes stale; impact analysis becomes less accurate but doesn't break. Critical for triage timeline reconstruction. |

### Internal architecture

```mermaid
flowchart TB
    subgraph Builder["Graph builder"]
        direction TB
        Trigger[Trigger:<br/>spec change / commit / cron]
        Detect[Detect change scope]
        Static[Static analyzer:<br/>parse code, APIs]
        Prose[LLM extractor:<br/>parse design docs]
        Validate[Schema validator:<br/>reject invalid triples]
        RefCheck[Reference check:<br/>nodes must exist or be flagged]
        Diff[Diff vs current graph]
        Apply[Apply MERGE statements]
        Audit[Audit log entry]
    end

    Trigger --> Detect
    Detect --> Static
    Detect --> Prose
    Static --> Validate
    Prose --> Validate
    Validate --> RefCheck
    RefCheck -->|new node types| HumanReview[Flag for human review]
    RefCheck -->|known types| Diff
    Diff --> Apply
    Apply --> Audit
    Apply --> Neo[(Neo4j)]
```

### LLM use here, with explicit gating

This module is one of the seven LLM touchpoints. The gating is multi-layered:

1. **Schema validation:** the LLM must emit `(subject, predicate, object)` triples conforming to a strict schema. Predicates come from a fixed vocabulary (`DEPENDS_ON`, `CONFIGURES`, `OWNS`, etc.). Free-form predicates are rejected.
2. **Reference check:** every entity referenced must either match an existing graph node or be flagged as new. New entities go to human review.
3. **Diff before apply:** changes are computed as a diff against the current graph and shown in the audit log. Dramatic changes (more than N% of nodes) trigger an alert.

Without these gates, the LLM eventually hallucinates a service called something plausible but wrong, and from then on every query that traverses through that node returns garbage. The gates catch this.

---

## 9. Module: Test generation service

| Field | Detail |
|---|---|
| **Purpose** | Generate test intents from specs, schemas, telemetry, or adversarial goals. Validate them. Hand off to the compiler. |
| **Trigger** | Webhook on spec change; scheduled cycle for telemetry-driven generation; manual invocation for adversarial runs. |
| **Inputs** | The triggering source (spec file, schema diff, telemetry batch); substrate retrievals (similar bugs, related tests, realistic inputs); LLM API. |
| **Outputs** | Validated `TestIntent` JSON objects, written to the test corpus in `pending` state. Event emitted: `INTENTS_READY`. |
| **Tech stack** | Python; `anthropic` or `openai` SDK directly for simple generation; LangGraph for adversarial agent; Pydantic for intent schema; Hypothesis for schema fuzzing. |
| **Deployment shape** | Worker pool. Scales with generation cycle frequency. |
| **Resource profile** | LLM-call latency-bound. Memory-light per worker. Cost-sensitive (LLM tokens). |
| **Scaling axis** | Horizontal worker count for parallel generation cycles. LLM rate limits often the binding constraint. |
| **Failure mode** | Soft dependency. If down, no new tests generated; existing corpus continues to run. Alert on backlog of un-generated triggers. |

### Internal architecture

```mermaid
flowchart TB
    subgraph GenService["Test generation service"]
        direction TB
        Q[Job queue]
        Strategy{Strategy router}
        SpecGen[Spec-to-test:<br/>retrieve + LLM]
        SchemaGen[Schema-driven:<br/>Hypothesis + LLM]
        TeleGen[Telemetry replay:<br/>cluster + LLM]
        AdvGen[Adversarial agent:<br/>LangGraph loop]
        Validate[Pydantic schema validator]
        RefCheck[Reference check<br/>against substrate]
        Dedupe[Dedup vs corpus<br/>embedding + LLM judge]
        Register[Register intents<br/>state=pending]
    end

    Q --> Strategy
    Strategy -->|spec change| SpecGen
    Strategy -->|schema change| SchemaGen
    Strategy -->|scheduled| TeleGen
    Strategy -->|manual| AdvGen

    SpecGen --> Validate
    SchemaGen --> Validate
    TeleGen --> Validate
    AdvGen --> Validate

    Validate -->|fail| Reprompt[Re-prompt LLM<br/>with error]
    Reprompt --> Validate
    Validate -->|pass| RefCheck
    RefCheck --> Dedupe
    Dedupe --> Register

    SubstrateAPI[Substrate API] -.retrieve context.-> SpecGen
    SubstrateAPI -.retrieve context.-> TeleGen
    SubstrateAPI -.dedup query.-> Dedupe
    Register -->|emit INTENTS_READY| Bus[Event bus]
    Register --> Corpus[(Test corpus)]
```

### What the prompt looks like (sketch)

The prompt template lives in a file (`prompts/spec_to_test.txt`), version-controlled separately from the code. Editable without redeploy. Sketch:

```
You are generating test intents for a new feature.

Feature spec:
{spec_text}

Related past bugs in this feature area (top 5 by similarity):
{retrieved_bugs}

Existing tests covering nearby functionality:
{retrieved_tests}

Generate test intents as a JSON array conforming to:
{intent_schema}

Each intent must:
- Cover one specific behavior described in the spec
- Reference at least one of the retrieved bugs in its rationale, when applicable
- Not duplicate the existing tests
- Use only entities listed in: {valid_entities}

Return only the JSON array. No commentary.
```

The `{valid_entities}` injection is what enforces the reference check at the prompt layer (in addition to validation after).

---

## 10. Module: Test compiler

| Field | Detail |
|---|---|
| **Purpose** | Turn validated test intents into runnable test code, using only a vetted library of building blocks. **Plain code, no LLM.** |
| **Trigger** | Event: `INTENTS_READY`. |
| **Inputs** | Validated test intents from the corpus (state=pending); the building-block library; test framework templates. |
| **Outputs** | Test source files in a Git repo or artifact store; corpus state transitioned `pending → ready`. |
| **Tech stack** | Python; Jinja2 for code templating; AST manipulation libraries if needed; pytest as the target framework (Playwright tests for UI). |
| **Deployment shape** | Stateless worker. Fast (seconds per intent). |
| **Resource profile** | CPU-light, IO-light. Almost free. |
| **Scaling axis** | Horizontal but rarely needed; this is never the bottleneck. |
| **Failure mode** | Soft. If down, generated intents accumulate in `pending`; no other module breaks. |

### Internal architecture

```mermaid
flowchart TB
    subgraph Compiler["Test compiler"]
        direction TB
        In[Read pending intent from corpus]
        Lookup[Look up building blocks<br/>for each precondition / action / expectation]
        Render[Render test code<br/>via Jinja2 template]
        Static[Static checks:<br/>lint, type-check]
        Write[Write test file]
        Update[Mark intent as 'ready'<br/>store file location]
    end

    In --> Lookup
    Lookup --> Render
    Render --> Static
    Static -->|fail| Reject[Reject intent<br/>back to generation]
    Static -->|pass| Write
    Write --> Update

    Library[(Building-block library<br/>~50 vetted types)] --> Lookup
    Update --> Corpus[(Test corpus)]
    Write --> TestRepo[(Generated tests<br/>Git repo)]
```

### The building-block library

This is the single most important asset for trust. It's a curated set of small, composable functions in plain Python:

```python
# preconditions/
def precondition_user_in_group(group: str): ...
def precondition_policy_set(policy: dict): ...
def precondition_decryption_enabled(): ...

# actions/
def action_api_call(method: str, path: str, body: dict): ...
def action_visit_url(url: str, headers: dict): ...
def action_inject_failure(component: str, kind: str): ...

# expectations/
def expect_status(code: int): ...
def expect_field_value(path: str, value): ...
def expect_log_contains(component: str, pattern: str): ...
```

Adding a new building block requires a code review, a test, and an updated schema enum. This is what prevents an LLM from generating arbitrary code paths — it can only call pre-approved building blocks. The LLM's creativity is in *combining* them, not in inventing new ones.


---

## 11. Module: Orchestrator

| Field | Detail |
|---|---|
| **Purpose** | Decide what tests to run, where, when, and in what order, given a code change or scheduled trigger. **Plain code, no LLM in the decision loop.** |
| **Trigger** | Webhook on Git push to product code; scheduled full runs (nightly); manual invocation. |
| **Inputs** | The diff (which files/modules changed); test corpus metadata (coverage, flake scores, runtime cost, recent bug-finding rate); current environment availability. |
| **Outputs** | A run plan: ordered list of test shards with target environments. Dispatched to the runner pool via queue. |
| **Tech stack** | Python or Go; the substrate API client; a queue producer (Redis, SQS, NATS); optional LLM call for diff-to-risk-score (advisory only). |
| **Deployment shape** | Long-lived service. Single primary with hot standby for HA. |
| **Resource profile** | CPU-light. Memory-moderate (holds the run plan). Latency-sensitive on dispatch. |
| **Scaling axis** | Vertical. The orchestrator is the planner, not the executor; one is enough. |
| **Failure mode** | Soft if backed by a queue: orchestrator restart resumes from the last queued plan. Hard if running ad-hoc plans without queue persistence. |

### Internal architecture

```mermaid
flowchart TB
    subgraph Orchestrator["Orchestrator"]
        direction TB
        Trigger[Trigger: webhook / cron / manual]
        Diff[Compute diff:<br/>files, modules, graph nodes]
        Risk[Risk scoring:<br/>graph proximity to change]
        Select[Select tests:<br/>relevance + flake + cost]
        Shard[Shard into parallel batches]
        Plan[Emit run plan]
        Dispatch[Dispatch to queue]
        Track[Track in-flight runs]
    end

    Trigger --> Diff
    Diff --> Risk
    Risk --> Select
    Select --> Shard
    Shard --> Plan
    Plan --> Dispatch
    Dispatch --> Track

    SubstrateAPI[Substrate API] -.coverage / flake / cost.-> Select
    SubstrateAPI -.graph traversal.-> Risk
    Dispatch --> Q[(Run queue)]
    LLMAdvisor[LLM diff-risk advisor<br/>optional, advisory only] -.score.-> Risk
```

### The risk-scoring policy

Decisions are deterministic. Pseudocode:

```python
def score_test(test, diff):
    base = 0
    # Graph proximity: tests linked to nodes near the diff get higher scores.
    proximity = graph.distance(test.covered_nodes, diff.touched_nodes)
    base += weight_proximity / (1 + proximity)
    
    # Recent bug-finding: tests that caught bugs in the last 90 days are valuable.
    base += test.bugs_caught_recently * weight_recent_catches
    
    # Penalty for flakiness.
    base *= (1 - test.flake_score)
    
    # Penalty for expensive tests when budget is tight.
    base /= max(1, test.duration_seconds / budget_seconds)
    
    return base

def build_plan(diff, budget_minutes):
    candidates = corpus.tests_potentially_affected_by(diff)
    scored = [(score_test(t, diff), t) for t in candidates]
    scored.sort(reverse=True)
    plan = []
    spent = 0
    for score, test in scored:
        if spent + test.duration_seconds > budget_minutes * 60:
            break
        plan.append(test)
        spent += test.duration_seconds
    return shard(plan, max_parallelism=20)
```

This is the kind of code that's straightforward to reason about, debug, and change. An LLM in this loop would make every CI run a black box; you'd never trust it.

---

## 12. Module: Test runner pool

| Field | Detail |
|---|---|
| **Purpose** | Execute test shards in parallel against the system under test. Capture results, logs, and traces. |
| **Trigger** | Queue message from orchestrator: "run this shard." |
| **Inputs** | A shard of tests, the target environment URL, secrets for auth, OpenTelemetry config. |
| **Outputs** | Results written to the test corpus (one row per test execution, with verdict, duration, logs, trace ID). On failure, an event: `TEST_FAILED`. |
| **Tech stack** | Python with pytest; Playwright for UI tests; k6 or Locust workers for load tests; OpenTelemetry SDK; junitxml reporter for CI integration. |
| **Deployment shape** | Worker pool. Each runner is a Kubernetes Job (one per shard) or a long-running pod that consumes from the queue. |
| **Resource profile** | Variable. UI tests are CPU- and memory-heavy. API tests are network-bound. Load tests are everything-bound. |
| **Scaling axis** | Horizontal: more workers = more parallel shards. Bound by environment capacity (you can't run 1000 parallel shards against one test environment). |
| **Failure mode** | Soft if queue is durable. A runner pod crashes; the message returns to the queue; another runner picks it up. |

### Internal architecture

```mermaid
flowchart TB
    Q[(Run queue)] --> Runner

    subgraph Runner["Runner pod (one per shard)"]
        direction TB
        Pull[Pull shard from queue]
        SetupEnv[Resolve target environment]
        SetupTrace[Initialize OTel tracer]
        Loop{For each test in shard}
        Setup[Run preconditions]
        Exec[Execute test body]
        Assert[Run assertions]
        Capture[Capture logs, screenshots,<br/>network trace]
        Result[Write result to corpus]
        Emit[Emit TEST_FAILED if applicable]
    end

    Pull --> SetupEnv
    SetupEnv --> SetupTrace
    SetupTrace --> Loop
    Loop --> Setup
    Setup --> Exec
    Exec --> Assert
    Assert --> Capture
    Capture --> Result
    Result --> Loop
    Result --> Emit

    SetupEnv -->|target| TestEnv[Test environment<br/>mock / staging / prod-like]
    Result --> Corpus[(Test corpus)]
    Emit --> Bus[Event bus]
    SetupTrace --> Jaeger[(Jaeger / OTel collector)]
```

### Why each test gets a trace ID

Every test execution gets a unique OpenTelemetry trace ID, propagated to the system under test via headers. This is what makes triage tractable later: when a test fails, the triage agent queries logs by trace ID across every component the test touched, and they're already correlated. Without this, log correlation is a 20-minute manual exercise.

---

## 13. Module: Failure classifier

| Field | Detail |
|---|---|
| **Purpose** | Classify each failure into one of: infrastructure flake, test flake, environment problem, product failure. Route accordingly. |
| **Trigger** | Event: `TEST_FAILED`. |
| **Inputs** | The failure (test code, expected vs. actual, logs, exit code, dependency status); historical flake data from corpus. |
| **Outputs** | A classification + confidence; downstream routing: product failure → triage; drift → self-healing; flake → quarantine review; environment → ops alert. |
| **Tech stack** | Python; rule-based heuristics first (yaml-defined); LLM fallback for ambiguous cases (Claude/GPT). |
| **Deployment shape** | Stateless worker, queue-driven. Sub-second per failure for heuristics; few seconds when LLM is invoked. |
| **Resource profile** | CPU-light. Cost-aware: LLM calls metered. |
| **Scaling axis** | Horizontal. Scales with failure rate (which should be low if the rest of the system is healthy). |
| **Failure mode** | Soft. If down, failures pile up in the queue but don't lose data; routing simply delays. |

### Internal architecture

```mermaid
flowchart TB
    Bus[TEST_FAILED event] --> Classifier

    subgraph Classifier["Failure classifier"]
        direction TB
        Pull[Pull failure from queue]
        Heuristic[Rule engine:<br/>match known patterns]
        Decide{Confident match?}
        LLM[LLM fallback:<br/>classify with examples]
        Threshold{Confidence > 0.7?}
        Escalate[Escalate to human]
        Route[Route by classification]
    end

    Pull --> Heuristic
    Heuristic --> Decide
    Decide -->|yes| Route
    Decide -->|no| LLM
    LLM --> Threshold
    Threshold -->|yes| Route
    Threshold -->|no| Escalate

    Route -->|product bug| TriageQ[(Triage queue)]
    Route -->|test drift| HealQ[(Self-heal queue)]
    Route -->|infra flake| Retry[(Retry counter)]
    Route -->|env problem| OpsAlert[Ops alert channel]
```

### Heuristic examples

Rules are versioned in a YAML file:

```yaml
- name: dependency-5xx-flake
  match:
    log_contains: "HTTP 5\\d{2} from upstream"
  classify: infra_flake
  retry_up_to: 3

- name: connection-reset
  match:
    log_contains: "Connection reset by peer"
  classify: infra_flake

- name: assertion-error
  match:
    exit_code: 1
    log_contains: "AssertionError"
    no_log_contains: "[Errno"
  classify: product_failure
  confidence: 0.9

- name: selector-not-found
  match:
    log_contains: "Locator.click: Timeout"
  classify: test_drift
  retry_up_to: 0
```

The LLM is invoked only when no rule matches with high confidence. Even then, the LLM's classification is logged for periodic ground-truth review, and any drift in classification accuracy triggers a rule update.

---

## 14. Module: Triage agent

| Field | Detail |
|---|---|
| **Purpose** | When a test fails for product-bug reasons, produce a calibrated root-cause hypothesis with evidence, confidence, and at least one alternative. |
| **Trigger** | Queue message from classifier: "triage this failure." |
| **Inputs** | The test, expected/actual, time-aligned logs from every component the test touched (via trace ID), recent commits to those components, similar past failures from the substrate. |
| **Outputs** | A structured hypothesis written to the corpus; a comment on the failing test's tracking ticket; a Slack notification. |
| **Tech stack** | Python; LangGraph for the multi-step agent loop; MCP or function-calling for tool access (logs, commits, substrate); OpenTelemetry for tracing the agent itself. |
| **Deployment shape** | Worker pool, queue-driven. Multi-second to ~60 second runtime per failure. |
| **Resource profile** | LLM call latency dominates. Cost-significant: this module's per-invocation cost is the highest in the system. Cache retrievals aggressively. |
| **Scaling axis** | Horizontal. Bound by LLM rate limits more than CPU. |
| **Failure mode** | Soft. If down, failures sit in the triage queue and engineers fall back to manual log reading. |

### Internal architecture

```mermaid
flowchart TB
    Q[(Triage queue)] --> Agent

    subgraph Agent["Triage agent (LangGraph)"]
        direction TB
        Init[Initialize state from failure]
        Symptom[Step 1: Summarize symptom]
        SearchPast[Step 2: Search similar past failures]
        Match{Strong match?}
        Surface[Surface match with attribution]
        Timeline[Step 3: Reconstruct timeline]
        Logs[Step 4: Read time-aligned logs]
        Commits[Step 5: Score recent commits]
        Hypothesize[Step 6: Form hypothesis]
        Alternatives[Step 7: Generate alternatives]
        Calibrate[Step 8: Calibrate confidence]
        Output[Emit structured hypothesis]
    end

    Init --> Symptom
    Symptom --> SearchPast
    SearchPast --> Match
    Match -->|yes| Surface
    Surface --> Output
    Match -->|no| Timeline
    Timeline --> Logs
    Logs --> Commits
    Commits --> Hypothesize
    Hypothesize --> Alternatives
    Alternatives --> Calibrate
    Calibrate --> Output

    SubstrateAPI[Substrate API] -.tool: search_past_bugs.-> SearchPast
    SubstrateAPI -.tool: get_timeline.-> Timeline
    LogStore[(Log store / Loki)] -.tool: read_logs.-> Logs
    GitAPI[Git API] -.tool: list_commits.-> Commits
    Output --> Corpus[(Test corpus)]
    Output --> Slack[Slack / Jira]
```

### The hypothesis output schema

Always structured. Always includes confidence and alternatives.

```json
{
  "failure_id": "...",
  "summary": "URL filter exception fires for *.bank.com but bypassed by 2025-04 change",
  "hypothesis": {
    "cause": "Commit abc123 introduced regex change that drops anchor",
    "evidence": [
      {"type": "log", "snippet": "...", "trace_id": "..."},
      {"type": "commit", "sha": "abc123", "diff_relevance": "modified the regex"}
    ],
    "confidence": 0.78
  },
  "alternatives": [
    {
      "cause": "Upstream IdP returning a malformed assertion",
      "confidence": 0.15
    }
  ],
  "similar_past_failures": [{"id": "F-1234", "outcome": "fixed in commit xyz789"}],
  "suggested_next_step": "Inspect the regex change in abc123; verify with the test in F-1234."
}
```

### Calibration

Calibration is what makes the agent trustworthy over time. The system tracks: for hypotheses with confidence in each band (0.5-0.6, 0.6-0.7, etc.), what fraction were correct? A well-calibrated agent's confidence matches actual accuracy. Drift triggers prompt review.

---

## 15. Module: Self-healing agent

| Field | Detail |
|---|---|
| **Purpose** | When a test breaks for non-bug reasons (renamed field, drifted selector, mock schema change), propose a fix and open a PR. **Never auto-merges.** |
| **Trigger** | Queue message from classifier: "test drift detected." |
| **Inputs** | The failing test, recent changes to the system under test, current API/UI schemas, the test's stated intent (from the original `TestIntent`). |
| **Outputs** | A patch as a Git PR, with the agent's reasoning, the intent diff (showing intent is preserved), and a request for human review. |
| **Tech stack** | Python; LangGraph; Git client (`pygit2` or shell); MCP for tool access; PR creation via GitHub/GitLab API. |
| **Deployment shape** | Worker pool. Slower than triage (multiple LLM rounds) but lower volume. |
| **Resource profile** | LLM-cost-significant. Bounded per-PR by a token budget. |
| **Scaling axis** | Horizontal. Volume is low; one or two replicas often enough. |
| **Failure mode** | Soft. If down, drifted tests stay broken until a human fixes them. |

### Internal architecture

```mermaid
flowchart TB
    Q[(Self-heal queue)] --> Agent

    subgraph Agent["Self-healing agent"]
        direction TB
        Pull[Pull failure from queue]
        Diagnose[Diagnose drift type:<br/>API field / selector / mock]
        ReadIntent[Load original test intent]
        ReadSchema[Read current schema/UI]
        Propose[Propose patch:<br/>structured, minimal]
        Compile[Test compiler:<br/>does it compile?]
        IntentCheck[Intent preservation check:<br/>does new test still match intent?]
        OpenPR[Open PR with reasoning]
        Notify[Notify test owner]
    end

    Pull --> Diagnose
    Diagnose --> ReadIntent
    Diagnose --> ReadSchema
    ReadIntent --> Propose
    ReadSchema --> Propose
    Propose --> Compile
    Compile -->|fail| Reject[Reject patch<br/>escalate to human]
    Compile -->|ok| IntentCheck
    IntentCheck -->|intent changed| Reject
    IntentCheck -->|preserved| OpenPR
    OpenPR --> Notify

    Corpus[(Test corpus)] -.intent.-> ReadIntent
    GitRepo[(Test repo)] -.test code.-> ReadIntent
    SchemaStore[Current API/UI schemas] -.schema.-> ReadSchema
    OpenPR --> GitHubAPI[(GitHub / GitLab)]
```

### The intent preservation check

This is the most important safety mechanism in the module. Before a patch is opened as a PR, the system compares:

- The original `TestIntent`'s natural-language `rationale` field.
- A re-extracted intent from the patched test code.

If they don't match (per an LLM judge with explicit "would these tests assert different behavior" framing), the patch is rejected. This is what prevents the most dangerous failure mode: silently weakening assertions to "fix" a test.

The PR description always shows both intents side by side so the human reviewer can verify.

---

## 16. Module: Dashboard and reporting

| Field | Detail |
|---|---|
| **Purpose** | Visibility into every part of the system: generation throughput, run results, triage hypotheses, flake trends, cost. |
| **Trigger** | Always running; users hit it via browser. |
| **Inputs** | Read-only queries against the corpus, substrate, and metrics store. |
| **Outputs** | HTML/JSON for human consumption. |
| **Tech stack** | Streamlit for the prototype; React + FastAPI or Grafana dashboards for production. Prometheus + Grafana for metrics; Loki for log search; Jaeger for traces. |
| **Deployment shape** | Long-lived service. |
| **Resource profile** | Low-traffic for a QA tool. CPU/memory light. |
| **Scaling axis** | Vertical is usually enough. |
| **Failure mode** | Soft. Dashboard down ≠ system down. |

### What it shows

Five views, each addressing a different operational question:

1. **Generation cycle health.** New cycles per day, intents generated, intents accepted vs. rejected, dedup rate, LLM cost per cycle.
2. **Run health.** Pass rate over time, by feature area, by environment. Quarantine count and growth. Flake rate trend.
3. **Triage health.** Failures triaged per day, median time-to-hypothesis, calibration plot (confidence vs. actual accuracy).
4. **Self-healing health.** PRs opened, PRs accepted, PRs rejected (with reasons), intent-preservation false-positive rate.
5. **Coverage map.** Knowledge graph view: which nodes have test coverage, which don't, where coverage is decaying.

---

## 17. Cross-cutting concerns: queues, events, observability

A few concerns that don't belong to any single module but shape how all of them work.

### 17.1 Queues

**Choices:**
- **Redis Streams** for low-latency, single-cluster queues. Good default for moderate scale.
- **NATS JetStream** if you want stronger delivery guarantees with low operational overhead.
- **Kafka** if you already run it. Overkill if you don't.
- **AWS SQS / GCP Pub-Sub / Azure Service Bus** for managed simplicity in the cloud.

**Queue inventory in this system:**
- `ingest.staged` — new staged data is ready for embedding/graph-build
- `intents.ready` — new intents are ready for the compiler
- `runs.requested` — orchestrator dispatches work to runners
- `failures.classify` — new failures need classification
- `failures.triage` — classified product failures need triage
- `failures.heal` — classified drift needs self-healing

Each queue has a defined retention policy, a dead-letter queue, and an alert on queue depth.

### 17.2 Events

Events differ from queues: they're published once, consumed by many. Used for the feedback loop.

- `TEST_RESULT_AVAILABLE` — runner publishes; corpus updater, dashboard, and metrics all consume.
- `TRIAGE_HYPOTHESIS_CONFIRMED` — when a human marks a hypothesis correct; embedding service consumes (to add to vector DB), corpus consumes (to update metadata).
- `BUG_RESOLVED` — when a fix lands; relevant tests' bug-catching scores update.

Implementation: same infra as queues, different consumer pattern. Most modern queue systems support both.

### 17.3 Observability

Three pillars, all required:

**Metrics (Prometheus + Grafana).** Per-module: throughput, latency, error rate, queue depth. System-level: end-to-end time from spec change to test landing in CI; LLM cost per day; flake rate.

**Logs (Loki or Elasticsearch).** Structured JSON logs from every module, indexed by trace ID. The triage agent reads from this directly.

**Traces (OpenTelemetry + Jaeger).** Every test run, every generation cycle, every triage invocation gets a trace ID. Cross-component correlation is non-negotiable.

**LLM tracing (Langfuse, Helicone, or LangSmith).** Every LLM call: prompt, response, latency, cost, model, temperature. You will need this to debug agent behavior. Trying to debug a misbehaving triage agent without LLM tracing is hopeless.

---

## 18. Deployment topology: containers and Kubernetes

A reference deployment for this system on Kubernetes.

### 18.1 Namespaces

Separate namespaces by lifecycle and ownership:

- `qa-substrate` — the data stores (Postgres, Neo4j) and the Substrate API. Most stable.
- `qa-ingest` — ingestion CronJobs and embedding/graph workers.
- `qa-generation` — generation service and compiler.
- `qa-execution` — orchestrator and runner pool.
- `qa-diagnosis` — classifier, triage, self-healing.
- `qa-observability` — Prometheus, Grafana, Loki, Jaeger, Langfuse.

### 18.2 Workload types

Mapping each module to a Kubernetes resource:

| Module | K8s resource | Replicas | Notes |
|---|---|---|---|
| Substrate stores | StatefulSet (or external managed) | 3 | PVCs, anti-affinity across AZs |
| Substrate API | Deployment | 3-10 | HPA on CPU + request count |
| Source ingestion | CronJob | 1 per run | Schedule per source |
| Embedding/indexing | Deployment + KEDA | 2-20 | KEDA scales on queue depth |
| Graph builder | Deployment + KEDA | 1-5 | Ditto |
| Test generation | Deployment + KEDA | 2-10 | KEDA scales on intents queue |
| Test compiler | Deployment | 2-5 | Lightweight, rarely a bottleneck |
| Orchestrator | Deployment | 2 (active/passive) | Leader election |
| Test runner pool | Job (per shard) or Deployment + KEDA | 5-100 | Scaled by run-queue depth |
| Failure classifier | Deployment + KEDA | 1-5 | Scales with failure volume |
| Triage agent | Deployment + KEDA | 1-5 | Cost-sensitive, cap aggressively |
| Self-healing agent | Deployment + KEDA | 1-3 | Lower volume |
| Dashboard | Deployment | 2 | Behind ingress |

### 18.3 The deployment diagram

```mermaid
flowchart TB
    subgraph Ingress
        ALB[Load balancer / ingress]
    end

    subgraph Substrate["qa-substrate namespace"]
        PGSet[Postgres+pgvector StatefulSet]
        NeoSet[Neo4j StatefulSet]
        CorpusSet[Corpus Postgres StatefulSet]
        APIDeploy[Substrate API Deployment x3]
    end

    subgraph Ingest["qa-ingest namespace"]
        IngestCron[Ingestion CronJobs]
        EmbedDeploy[Embedding workers]
        GraphDeploy[Graph builder workers]
    end

    subgraph Gen["qa-generation namespace"]
        GenDeploy[Generation workers]
        CompilerDeploy[Compiler workers]
    end

    subgraph Exec["qa-execution namespace"]
        OrchDeploy[Orchestrator x2]
        RunnerJobs[Runner Jobs<br/>spawned per shard]
    end

    subgraph Diag["qa-diagnosis namespace"]
        ClassDeploy[Classifier workers]
        TriageDeploy[Triage workers]
        HealDeploy[Self-heal workers]
    end

    subgraph Obs["qa-observability namespace"]
        Prom[Prometheus]
        Graf[Grafana]
        Loki[Loki]
        Jaeger[Jaeger]
        LangFuse[Langfuse]
    end

    subgraph Shared["Shared infrastructure"]
        Queue[Queue / event bus]
        S3[Object storage S3]
        Snow[Snowflake managed]
        LLMAPI[LLM provider API]
    end

    ALB --> APIDeploy
    ALB --> Graf

    IngestCron --> S3
    IngestCron --> Snow
    EmbedDeploy --> PGSet
    EmbedDeploy --> LLMAPI
    GraphDeploy --> NeoSet

    APIDeploy --> PGSet
    APIDeploy --> NeoSet
    APIDeploy --> Snow
    APIDeploy --> CorpusSet

    GenDeploy --> APIDeploy
    GenDeploy --> LLMAPI
    GenDeploy --> Queue
    CompilerDeploy --> Queue
    CompilerDeploy --> CorpusSet

    OrchDeploy --> APIDeploy
    OrchDeploy --> Queue
    Queue --> RunnerJobs
    RunnerJobs --> CorpusSet

    ClassDeploy --> Queue
    ClassDeploy --> LLMAPI
    TriageDeploy --> APIDeploy
    TriageDeploy --> Loki
    TriageDeploy --> LLMAPI
    HealDeploy --> LLMAPI

    EmbedDeploy -.metrics.-> Prom
    GenDeploy -.logs.-> Loki
    RunnerJobs -.traces.-> Jaeger
    TriageDeploy -.LLM trace.-> LangFuse
```

### 18.4 Key Kubernetes patterns

**KEDA for queue-driven autoscaling.** Most workers in this system scale on queue depth, not CPU. KEDA's `ScaledObject` on the queue's pending-message count is the right primitive.

**Leader election for the orchestrator.** Only one orchestrator should be making decisions at a time. Use the standard Kubernetes leader-election library (`client-go` for Go, `kubernetes` for Python).

**Job per test shard.** When the orchestrator dispatches a shard, spawn a Job rather than dispatching to a long-lived pod. Jobs give you natural isolation, easy cleanup, and clear correlation with the shard.

**Secrets for everything.** LLM API keys, source-of-truth credentials, DB passwords — all in `Secret` resources, mounted as env vars. Rotate via External Secrets Operator from a vault.

**Resource requests, not just limits.** Set requests honestly so the scheduler can pack pods well. A common mistake is setting only limits, which leads to lopsided node usage.

**Pod disruption budgets.** The Substrate API and orchestrator should have PDBs to prevent the cluster from taking them all down during node drains.

---

## 19. The Jenkins pipeline view, end to end

To close the loop with where you started: here's the Jenkinsfile-style view of all this, since you mentioned thinking of it as Jenkins jobs with upstream/downstream dependencies.

### 19.1 Pipeline: substrate-refresh

```groovy
// Runs on schedule (hourly for some sources, daily for others)
pipeline {
  triggers {
    cron('H * * * *')
    upstream(upstreamProjects: 'jira-webhook-receiver,confluence-webhook-receiver')
  }
  stages {
    stage('Pull sources') {
      parallel {
        stage('Jira')        { steps { build job: 'pull-jira' } }
        stage('Confluence')  { steps { build job: 'pull-confluence' } }
        stage('Telemetry')   { steps { build job: 'pull-telemetry' } }
        stage('Git')         { steps { build job: 'pull-git' } }
      }
    }
    stage('Index') {
      parallel {
        stage('Embed')       { steps { build job: 'embed-and-index' } }
        stage('Graph')       { steps { build job: 'graph-build' } }
      }
    }
    stage('Verify substrate health') {
      steps { build job: 'substrate-health-check' }
    }
  }
}
```

### 19.2 Pipeline: generate-tests

```groovy
// Triggered by webhook on spec change, or scheduled for telemetry-driven generation
pipeline {
  triggers {
    githubPush()                     // spec/** path filter
    cron('H 0 * * 0')                // weekly telemetry-replay
  }
  stages {
    stage('Detect change')   { steps { build job: 'detect-spec-change' } }
    stage('Generate intents'){ steps { build job: 'generate-intents' } }
    stage('Validate')        { steps { build job: 'validate-intents' } }
    stage('Compile')         { steps { build job: 'compile-tests' } }
    stage('Dedupe')          { steps { build job: 'dedupe-and-register' } }
  }
  post {
    success {
      build job: 'execute-tests', wait: false
    }
  }
}
```

### 19.3 Pipeline: execute-tests

```groovy
pipeline {
  triggers {
    upstream(upstreamProjects: 'generate-tests')
    githubPush()                     // product code change
    cron('H 2 * * *')                // nightly
  }
  parameters {
    string(name: 'BUDGET_MINUTES', defaultValue: '30')
  }
  stages {
    stage('Plan')         { steps { build job: 'orchestrate-run' } }
    stage('Provision env'){ steps { build job: 'provision-env' } }
    stage('Run shards') {
      steps {
        script {
          def shards = readJSON(file: 'plan.json').shards
          def parallelStages = [:]
          shards.eachWithIndex { shard, i ->
            parallelStages["shard-${i}"] = {
              build job: 'run-tests-shard', parameters: [string(name: 'SHARD_ID', value: shard.id)]
            }
          }
          parallel parallelStages
        }
      }
    }
    stage('Collect')      { steps { build job: 'collect-results' } }
    stage('Classify')     { steps { build job: 'classify-failures' } }
  }
  post {
    failure {
      build job: 'diagnose', wait: false
    }
  }
}
```

### 19.4 Pipeline: diagnose

```groovy
pipeline {
  triggers {
    upstream(upstreamProjects: 'execute-tests')
  }
  stages {
    stage('Read failures') {
      steps { build job: 'read-classified-failures' }
    }
    stage('Diagnose') {
      parallel {
        stage('Triage product bugs') {
          steps { build job: 'triage-failures' }
        }
        stage('Self-heal drifted tests') {
          steps { build job: 'self-heal-tests' }
        }
      }
    }
    stage('Open PRs and tickets') {
      steps { build job: 'open-prs-and-tickets' }
    }
  }
}
```

### 19.5 The dependency graph

```mermaid
flowchart LR
    Webhooks[Webhooks: Jira, Git push, spec change]
    Cron[Cron: hourly, daily, weekly]

    Webhooks --> SubRefresh[substrate-refresh]
    Cron --> SubRefresh

    Webhooks --> GenTests[generate-tests]
    Cron --> GenTests
    SubRefresh -.substrate ready.-> GenTests

    GenTests --> ExecTests[execute-tests]
    Webhooks --> ExecTests
    Cron --> ExecTests
    SubRefresh -.substrate ready.-> ExecTests

    ExecTests -->|on failure| Diagnose[diagnose]
    SubRefresh -.substrate ready.-> Diagnose
```

This is the pipeline graph. Each box is a Jenkins pipeline; each arrow is an `upstream` or `triggers` relationship.

### 19.6 What each Jenkins job actually does

A flat reference of every job referenced above:

| Job name | Module it implements | Container image | Typical duration |
|---|---|---|---|
| `pull-jira` | Source ingestion | `qa/ingest:latest` | 2-10 min |
| `pull-confluence` | Source ingestion | `qa/ingest:latest` | 2-10 min |
| `pull-telemetry` | Source ingestion | `qa/ingest:latest` | 5-30 min |
| `pull-git` | Source ingestion | `qa/ingest:latest` | 1-5 min |
| `embed-and-index` | Embedding service | `qa/embed:latest` | 5-30 min |
| `graph-build` | Knowledge graph builder | `qa/graph:latest` | 10-60 min |
| `substrate-health-check` | (Cross-cutting) | `qa/healthcheck:latest` | <1 min |
| `detect-spec-change` | (Helper for generation) | `qa/util:latest` | <1 min |
| `generate-intents` | Test generation service | `qa/gen:latest` | 1-10 min |
| `validate-intents` | (Schema validator) | `qa/gen:latest` | <1 min |
| `compile-tests` | Test compiler | `qa/compile:latest` | <1 min |
| `dedupe-and-register` | (Dedup pass) | `qa/gen:latest` | 1-3 min |
| `orchestrate-run` | Orchestrator | `qa/orch:latest` | <1 min |
| `provision-env` | (IaC for synthetic tenants) | `qa/infra:latest` | 2-10 min |
| `run-tests-shard` | Test runner | `qa/runner:latest` | 5-30 min per shard |
| `collect-results` | (Aggregator) | `qa/runner:latest` | <1 min |
| `classify-failures` | Failure classifier | `qa/classify:latest` | <1 min per failure |
| `triage-failures` | Triage agent | `qa/triage:latest` | 30-120s per failure |
| `self-heal-tests` | Self-healing agent | `qa/heal:latest` | 1-5 min per test |
| `open-prs-and-tickets` | (Outbound integrations) | `qa/util:latest` | <1 min |

Every container image has a single responsibility, a defined entrypoint, env-driven config, and structured logging. Image versions are pinned in the Jenkinsfiles. Promotions go through the same review process as application code.

---

## Closing thought

The reason this architecture works is that every module has a single purpose, well-defined inputs and outputs, and a clear failure isolation story. You can rewrite the triage agent without touching generation. You can swap pgvector for Pinecone without touching the runner. You can move from Jenkins to Tekton or Argo Workflows without touching any module's internals.

That property — being able to evolve any one piece without disturbing the others — is what makes the system maintainable past year one. Most QA infrastructure dies because everything ends up coupled to everything else. The module boundaries above are deliberately drawn to prevent that, and the contracts (queues, events, the Substrate API) are what enforce them.

Build the modules small. Make the contracts explicit. Let the system grow by adding modules, not by enlarging existing ones.

