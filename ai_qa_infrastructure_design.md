# AI-Augmented QA Infrastructure: A Design Document

**Audience:** Senior and principal QA engineers, test architects, and engineering leaders building product testing infrastructure for the AI era.

**Scope:** A reference architecture for an autonomous QA system that generates tests from specs and telemetry, executes them resiliently across distributed environments, and triages failures with root-cause analysis — all anchored on a shared knowledge substrate.

**Why this exists:** Most "AI in testing" advice today is shallow — wire up an LLM, ask it to write tests, ship a blog post. That approach degrades quickly: the LLM hallucinates, tests get flaky, no one trusts the system after week three. This document describes the architecture that survives contact with reality. It works for any complex product (cloud services, distributed systems, security platforms, large web applications), not just one specific product.

---

## Table of contents

1. [The core principles](#1-the-core-principles)
2. [Architecture at a glance](#2-architecture-at-a-glance)
3. [Layer 1: The knowledge substrate (the moat)](#3-layer-1-the-knowledge-substrate-the-moat)
4. [Layer 2: Test generation](#4-layer-2-test-generation)
5. [Layer 3: Context infrastructure](#5-layer-3-context-infrastructure)
6. [Layer 4: Resilient execution](#6-layer-4-resilient-execution)
7. [Layer 5: Triage and root-cause analysis](#7-layer-5-triage-and-root-cause-analysis)
8. [Layer 6: The feedback loop](#8-layer-6-the-feedback-loop)
9. [Deterministic verifiers: the trust mechanism](#9-deterministic-verifiers-the-trust-mechanism)
10. [Reference component stack](#10-reference-component-stack)
11. [Build sequence and milestones](#11-build-sequence-and-milestones)
12. [Failure modes and how to avoid them](#12-failure-modes-and-how-to-avoid-them)
13. [Appendix A: Sample prompts and schemas](#13-appendix-a-sample-prompts-and-schemas)
14. [Appendix B: Glossary](#14-appendix-b-glossary)

---

## 1. The core principles

Before any architecture, four principles. Every design decision in this document traces back to one of these. If you skip the principles you will build a system that demos well on day one and dies on day ninety.

### 1.1 AI proposes, deterministic code verifies

The single most important rule. Large language models are creative, fast, and unreliable. Deterministic code is rigid, predictable, and trustworthy. The system uses each for what it's good at:

- The LLM **generates** test inputs, hypothesizes about failures, and proposes selectors or fixes.
- Deterministic code **validates** the LLM's output against a schema, **executes** the test, **asserts** on the result, and **decides** the verdict.

The LLM is never the source of truth. It is never the oracle that says "the test passed." It is a creative assistant whose work is always checked. This is what lets you ship a system that uses LLMs in production without losing confidence in your test results.

### 1.2 The substrate is the moat

The valuable, hard-to-copy part of this system is not the LLM, the agent framework, or the orchestrator. Those are commodities — replaceable in a weekend. The valuable part is the **indexed knowledge** of how your product actually behaves: every past bug, every customer support escalation, every production incident, every weird config a real customer runs, every flaky test pattern, every architectural relationship between components.

This knowledge is what makes generation smart instead of generic, what makes triage accurate instead of speculative, and what makes the system improve over time instead of staying frozen. Invest in the substrate before anything else.

### 1.3 Production telemetry is the highest-fidelity test source

Every test you hand-write is a guess about what users will do. Every line of production telemetry is evidence of what they actually do. A system that mines real (anonymized) production patterns to generate tests will outperform a system that mines specs alone, because specs describe intent and telemetry describes reality.

This applies to any product with telemetry: a SaaS app, a cloud service, a desktop application that phones home, an API platform. If you can observe usage, you can generate tests from it.

### 1.4 Resilience is a first-class feature, not a bug fix

In a system that runs thousands of tests across distributed infrastructure, failures are constant: a transient network blip, a flaky third-party service, a race condition in a mock, a UI selector that drifted. A naive system surfaces all of these as test failures and drowns engineers in noise. A resilient system distinguishes **infrastructure flake** from **product bugs** automatically — retrying, isolating, and self-healing when appropriate, escalating only when the signal is real.

Resilience must be designed in. You cannot bolt it on later.

---

## 2. Architecture at a glance

The system has six layers. They are not strictly hierarchical — every layer reads from and writes to the substrate — but information generally flows from sources at the top, through generation, into execution, out as results, and back into the substrate via feedback.

```
┌─────────────────────────────────────────────────────────────────────┐
│  Sources: specs, PRDs, API schemas, prod telemetry, past bugs       │
└────────────────────────────┬────────────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│  KNOWLEDGE SUBSTRATE                                                │
│  Vector store · Knowledge graph · Telemetry warehouse · Test corpus │
└──┬──────────────────┬─────────────────┬──────────────────────────┬──┘
   ▼                  ▼                 ▼                          │
┌──────────┐   ┌────────────────┐   ┌───────────┐                  │
│ GENERATE │──▶│ CONTEXT INFRA  │──▶│  EXECUTE  │                  │
└──────────┘   └────────────────┘   └─────┬─────┘                  │
                                          ▼                        │
                                    ┌───────────┐                  │
                                    │  TRIAGE   │                  │
                                    └─────┬─────┘                  │
                                          ▼                        │
                              ┌───────────────────────┐            │
                              │ RESULTS + FEEDBACK    │────────────┘
                              └───────────────────────┘
```

The closed feedback loop at the bottom is what separates this architecture from "scripts that call OpenAI." Every test result, every triaged failure, every newly discovered customer pattern flows back into the substrate. The system gets smarter with every run.

---

## 3. Layer 1: The knowledge substrate (the moat)

The substrate is four data stores, each chosen for the kind of question it answers well. They are queried independently or in combination by every other layer.

### 3.1 Vector store: semantic recall

**What it stores:** Unstructured and semi-structured text, embedded as vectors. Specifically:
- Product specifications, PRDs, design documents
- Bug tickets and their root-cause analyses
- Customer support escalations and resolutions
- Postmortems
- API documentation and policy schema docs
- Existing test descriptions

**What it answers:** "Given a new feature spec, what past bugs are semantically similar?" "Given this failure log, what historical incidents had similar symptoms?"

**Component choices:**
- **Pinecone, Weaviate, or Qdrant** for managed scale.
- **pgvector** if you already run Postgres and want to keep ops simple. Excellent default.
- **Chroma or FAISS** for local development and small teams.

**Embedding model:** Use a model tuned for code and technical text. OpenAI's `text-embedding-3-large`, Voyage's `voyage-code-3`, or Cohere's `embed-english-v3.0` all work. Avoid generic web-scraped models for technical content.

**Critical design decisions:**
- **Chunking strategy.** Don't embed entire 50-page design docs as one vector. Chunk at semantic boundaries (sections, paragraphs) with overlap. Each chunk should answer one question.
- **Metadata filtering.** Every embedded chunk carries metadata: source type (spec, bug, RCA), product area, date, severity, author. Most queries combine vector similarity with metadata filters ("find similar past bugs in the auth module from the last 12 months").
- **Re-embedding cadence.** Specs and bugs evolve. Re-embed monthly or when source content changes by more than ~20%.

### 3.2 Knowledge graph: structural reasoning

**What it stores:** The structural reality of your product, encoded as nodes and edges.
- **Nodes:** features, services, APIs, configuration objects, user roles, integrations, infrastructure components.
- **Edges:** "depends on," "is configured by," "applies to," "is tested by," "broke in incident X."

**What it answers:** "Which tests cover the path from auth → policy engine → enforcement?" "What features depend on this API I'm about to change?" "Find every test scenario where role X interacts with feature Y under condition Z."

**Component choices:**
- **Neo4j** for serious graph workloads with Cypher queries.
- **Memgraph** as a faster, in-memory alternative.
- **Postgres with `ltree` or recursive CTEs** if your graph is small (< 100k nodes). Often sufficient.
- **NetworkX** in-process for prototyping and analysis.

**Why a graph and not a relational schema:** Coverage measurement and impact analysis are fundamentally graph traversal problems. "Find every test that touches any service downstream of the one I just changed" is one Cypher query and one painful set of joins. Graph wins.

**How it gets populated:** Two paths.
1. **Static analysis** of the codebase (parse imports, API definitions, config files). Automatable, always current.
2. **LLM-assisted extraction** from design documents. Prompt: "From this spec, extract the entities and their relationships as a JSON list of (subject, predicate, object) triples." Validate against a schema, then load into the graph.

### 3.3 Telemetry warehouse: real-world fidelity

**What it stores:** Anonymized aggregates of production behavior.
- API call patterns (which endpoints, at what frequency, with what argument distributions)
- Configuration distributions (what shapes of config do real customers actually run)
- Error rates and patterns
- Geographic and temporal distributions
- Feature adoption and co-usage

**What it answers:** "What's the realistic distribution of inputs for this API?" "What configurations do top-tier customers run that we don't have tests for?"

**Component choices:**
- **Snowflake, BigQuery, Databricks** at enterprise scale.
- **ClickHouse** for self-hosted, high-throughput analytics.
- **DuckDB** for local prototyping. Surprisingly capable.

**Critical design decisions:**
- **Anonymization is non-negotiable.** Customer identifiers, PII, and proprietary configuration values must be stripped or hashed before any test infrastructure touches the data. Build the anonymization pipeline first.
- **Schema versioning.** Production schemas evolve. Telemetry from six months ago may not match today's. Version your queries.
- **Sampling strategy.** You don't need every event. Stratified sampling that preserves the long tail (rare configurations, rare error types) matters more than volume.

### 3.4 Test corpus: institutional test memory

**What it stores:** Every test the team has ever written, with rich metadata.
- The test source code (or DSL representation)
- What it covers (linked to nodes in the knowledge graph)
- Run history: pass/fail per run, duration, environment
- Flake score (failure rate when product code is unchanged)
- Bugs caught: which production bugs would have been caught if this test had existed earlier
- Cost: how expensive is this test to run

**What it answers:** "Have we already tested this scenario?" "Which tests are flaky enough to deprioritize?" "Which tests have caught real bugs vs. which have never failed in five years?"

**Component choices:**
- A relational database (Postgres) with tables for tests, runs, results, flake scores.
- Time-series storage (TimescaleDB extension on Postgres, or InfluxDB) for the run history if you keep granular per-run telemetry.

**Critical design decisions:**
- **Stable test IDs.** Tests get renamed, refactored, moved between files. A stable identifier (a UUID assigned on creation, separate from the file path or function name) lets you track a test's lifetime even through refactors.
- **Coverage links.** Every test should be linked to one or more nodes in the knowledge graph. This is what enables coverage queries that mean something beyond line coverage.

### 3.5 The substrate as a unified API

The four stores are physically separate, but the rest of the system should see them as one knowledge API. Build a thin retrieval layer in front:

```python
class Substrate:
    def find_similar_bugs(self, description: str, limit: int = 5) -> list[Bug]: ...
    def find_dependent_features(self, feature_id: str) -> list[Feature]: ...
    def get_realistic_input_distribution(self, api_name: str) -> Distribution: ...
    def find_existing_tests_for(self, feature_id: str) -> list[Test]: ...
    def get_flake_score(self, test_id: str) -> float: ...
```

Every other layer talks to this API, not directly to the underlying stores. This lets you swap implementations (e.g., move from pgvector to Pinecone) without touching the rest of the system.

---

## 4. Layer 2: Test generation

Generation is not "ask GPT to write tests." It is a structured pipeline with four parallel strategies feeding a single output: a validated, deterministic test suite.

### 4.1 The generation pipeline

```
   Spec / Schema / Telemetry / Goal
              │
              ▼
   ┌────────────────────────────┐
   │  Substrate retrieval       │  (similar bugs, related tests, realistic inputs)
   └────────────┬───────────────┘
                ▼
   ┌────────────────────────────┐
   │  LLM generates intents     │  (structured JSON, not code)
   └────────────┬───────────────┘
                ▼
   ┌────────────────────────────┐
   │  Schema validation         │  (Pydantic / JSON Schema)
   └────────────┬───────────────┘
                ▼
   ┌────────────────────────────┐
   │  Deterministic compiler    │  (intent → executable test code)
   └────────────┬───────────────┘
                ▼
   ┌────────────────────────────┐
   │  Static checks + dedup     │  (lint, type-check, dedupe vs. corpus)
   └────────────┬───────────────┘
                ▼
        Validated test suite
```

The LLM never writes executable test code directly. It writes **test intents** as structured JSON. A deterministic compiler then turns those intents into runnable code using a vetted library of building blocks. This is the single most important architectural pattern in the document.

### 4.2 Test intent schema

A test intent is a JSON object that fully describes what to test, without any code. Example schema:

```python
class TestIntent(BaseModel):
    id: str
    feature_under_test: str
    preconditions: list[Precondition]
    actions: list[Action]
    expected_outcomes: list[Expectation]
    tags: list[str]
    rationale: str  # why this test exists; helps with dedup and review
    derived_from: SourceRef  # spec section, bug ID, or telemetry pattern
```

The schema is strict. The LLM's output is parsed by Pydantic. If parsing fails, the intent is rejected and the LLM is re-prompted with the validation error. If parsing succeeds, the intent is structurally guaranteed to be a thing your compiler can turn into a test.

### 4.3 The four generation strategies

**Strategy 1: Spec-to-test.** Triggered by a new or updated spec. The agent retrieves the spec text, finds related past bugs from the substrate, and generates intents that cover both the documented behavior and the historical failure modes. The retrieved bugs are passed in the prompt as context: "tests should cover these previously-seen failures."

**Strategy 2: Schema-driven generation.** Triggered by a new or changed API schema or configuration DSL. Combine deterministic property-based testing (Hypothesis in Python, fast-check in JS) with LLM-augmented strategies for the parts where pure random generation is too dumb. The LLM is good at proposing semantically meaningful boundary cases ("what if the same user matches three contradictory policies"); Hypothesis is good at exhaustively exploring the input space within those cases.

**Strategy 3: Telemetry replay.** Triggered on a schedule (e.g., weekly) or on demand. Mine the telemetry warehouse for usage patterns not currently covered by tests. Cluster real usage into representative scenarios. Generate intents that reproduce the top N uncovered scenarios. This is the strategy that closes the lab-vs.-production gap.

**Strategy 4: Adversarial / goal-directed.** Triggered for security-sensitive features. An agent is given an objective ("find a way to bypass the URL filter"), tools to interact with the system, and a budget. It explores. Any successful bypass becomes a regression test. This requires careful sandboxing.

### 4.4 The compiler

The compiler is plain code, not an LLM. It takes a validated intent and emits a runnable test in your test framework of choice. Building blocks include:

```python
def compile_intent(intent: TestIntent) -> str:
    setup = render_preconditions(intent.preconditions)
    body = render_actions(intent.actions)
    asserts = render_expectations(intent.expected_outcomes)
    return TEMPLATE.format(setup=setup, body=body, asserts=asserts)
```

The library of `Precondition`, `Action`, and `Expectation` types is curated by humans and grows over time. New types are added when an LLM-generated intent can't be expressed in the existing vocabulary — and only after a human has reviewed the addition.

### 4.5 Deduplication

Before a generated test joins the corpus, it's checked for redundancy:
- Embed the intent's natural-language rationale and search the corpus for highly similar existing tests.
- For close matches, an LLM judge compares the two and decides: identical, complementary, or distinct.
- Identical generated tests are dropped; complementary ones are flagged for human review; distinct ones are added.

This prevents the corpus from accumulating thousands of near-duplicate tests, which is the most common failure mode of naive generation systems.

---

## 5. Layer 3: Context infrastructure

Realistic test environments are the unsexy half of this work and the half that most teams under-invest in. A clever generator pointed at a toy environment produces toy tests.

### 5.1 Synthetic tenants and environments

Real customers come in shapes: small startup, mid-market enterprise, large regulated bank. Each has different scale, different policy patterns, different integrations. Your test environment should mirror this distribution.

**Implementation:** Define environment templates as code (Terraform, Pulumi, or your platform's native IaC). Each template parameterizes the relevant dimensions:
- Scale (number of users, configs, integrations)
- Persona (industry shape, regulatory profile)
- Geography (which regions, latency profiles)
- Dependencies (which third-party services are mocked vs. real)

Spin templates up on demand, in parallel, in isolated namespaces. Tear them down after the test run. This is the single biggest infrastructure investment and worth it.

### 5.2 Realistic traffic generation

Replace `curl` in a `for` loop with traffic that looks like real users.

- **Behavioral models** for human-driven traffic: login patterns by time of day, search-then-act sequences, idle periods. Markov models or sequence-aware LLM generation both work.
- **Protocol diversity** for service-to-service traffic: not just HTTP, but the actual mix your product handles (websockets, gRPC, custom protocols).
- **Geographic distribution.** Spawn load generators in multiple cloud regions to catch latency-sensitive bugs and routing logic.
- **Failure injection in the traffic itself.** Some percentage of clients should send malformed input, abandon mid-request, or use stale credentials. Real users do all of these.

**Tools:** k6 or Locust for HTTP, Gatling for protocol-rich workloads, Playwright for full-browser scenarios, custom scripts for niche protocols.

### 5.3 Failure injection (chaos for testing)

The system should be able to introduce failures into the environment under test, not the test runner itself:
- Network: latency, packet loss, partition, DNS failure
- Compute: kill a node, throttle CPU, exhaust memory
- Dependencies: third-party API returns errors, returns malformed responses, hangs
- Time: clock skew, leap seconds, daylight saving transitions
- Auth: expired tokens, revoked credentials, mid-session role changes

**Tools:** Toxiproxy (network), Chaos Mesh or Litmus (Kubernetes), Pumba (Docker), custom proxies for protocol-specific manipulation, libfaketime for clocks.

### 5.4 Test data management

The most boring and most often broken piece. Tests need data: users, accounts, configurations, content. Bad approaches: shared fixtures that drift over time, hand-maintained "golden" datasets, copying production data without anonymization.

**Good approach:**
- Treat test data as code. Generate it at the start of each test run from a deterministic seed.
- Layer it: shared base data (created once per environment), test-specific data (created in setup, destroyed in teardown).
- Anonymize-and-import for telemetry-derived scenarios. Never use raw production data.

---

## 6. Layer 4: Resilient execution

The execution layer's job is not just "run tests." It is to run tests in a way that distinguishes signal from noise, recovers from transient problems, and preserves engineer attention for what's real.

### 6.1 The orchestrator agent

Given a code change and the current state of the corpus, the orchestrator decides what to run, where, and in what order.

**Inputs:**
- The diff (which files, modules, and graph nodes are touched)
- Test corpus metadata (coverage links, flake scores, historical bug-finding rate, runtime cost)
- Current environment availability and load

**Logic (deterministic, not LLM):**
1. **Risk-based prioritization.** Tests linked to graph nodes near the change run first.
2. **Flake-aware scheduling.** Known-flaky tests run last and on isolated infrastructure to avoid contaminating the signal of stable tests.
3. **Cost-aware parallelization.** Cheap tests run broadly; expensive tests run selectively.
4. **Budget enforcement.** A total time / compute budget per run prevents runaway costs.

The LLM is **not** the orchestrator. The orchestrator is plain code with a clear policy. The LLM contributes to it by analyzing diffs and proposing risk scores, but the scheduler itself is deterministic. This is the principle from §1.1 applied at the system level.

### 6.2 Self-healing tests

Tests break for non-bug reasons constantly: a UI selector changed, an API field was renamed, a mock service drifted, a third-party endpoint moved. A naive system reports all of these as failures. A resilient system recognizes them and proposes fixes.

**The pattern:**
1. A test fails. Capture the failure context: what was attempted, what was expected, what was returned.
2. A self-healing agent retrieves: the test code, recent commits to the system under test, the current API schema, recent changes to selectors / fixtures.
3. The agent proposes a fix as a structured patch (not free-form code): "the field `user.email` is now `user.emailAddress`; here's the patched assertion."
4. The proposed patch is validated: it must compile, it must pass the deterministic schema check, it must not change the test's stated intent.
5. The patch is **never auto-merged**. It is opened as a PR, with the agent's reasoning, for human review.

The agent reclaims engineer-hours. The human-in-the-loop review prevents drift in test intent.

### 6.3 Retry with classification

Not all retries are equal. The execution layer classifies failures before deciding whether to retry:

- **Infrastructure flake** (network blip, mock cold-start): retry up to N times, no escalation.
- **Test flake** (known-flaky test, race condition in fixture): retry once, log the flake event to update the test's flake score.
- **Environment problem** (synthetic tenant misconfigured): mark the run inconclusive, skip dependent tests, alert ops.
- **Product failure** (deterministic, reproducible across retries): escalate to triage immediately.

Classification uses heuristics first (HTTP 5xx from a dependency = infrastructure flake) and an LLM as fallback for ambiguous cases. The LLM's classification is logged and reviewed periodically to catch drift.

### 6.4 Quarantine, don't delete

Flaky tests are not deleted. They are quarantined: still run, still tracked, but their results don't block deploys. Each quarantined test has an owner and a deadline. This preserves coverage while removing noise.

---

## 7. Layer 5: Triage and root-cause analysis

When a test fails for a real reason, an engineer needs to understand why. Today this means 20 minutes of reading logs. The triage layer collapses that to 30 seconds of reviewing an agent's hypothesis.

### 7.1 The triage agent

**Inputs (gathered automatically):**
- The failing test code and its asserted expectation
- The actual observed behavior
- Logs from every component the test touched, time-aligned
- The recent commit history to all touched components (typically last 7-30 days)
- Similar past failures from the substrate
- The current state of dependent services

**The agent's reasoning loop:**
1. Read the failure. State the symptom in one sentence.
2. Search the substrate for similar past failures. If a near-match exists, surface it with confidence.
3. If no match, analyze: which components were involved, which recent commits touched those components, what changed.
4. Propose a hypothesis: "the failure is most likely caused by commit `abc123`, which changed `X`, because the symptom matches the change in this way."
5. Output a confidence score and the next debugging step a human should take.

**Output schema (always structured):**

```json
{
  "summary": "One-sentence symptom",
  "hypothesis": "Most likely cause",
  "evidence": [
    {"type": "log", "snippet": "...", "relevance": "..."},
    {"type": "commit", "sha": "abc123", "relevance": "..."}
  ],
  "similar_past_failures": [{"id": "...", "outcome": "..."}],
  "confidence": 0.78,
  "suggested_next_step": "Inspect the X function in commit abc123",
  "alternative_hypotheses": [...]
}
```

### 7.2 The timeline reconstruction

A particularly valuable triage capability: given a failure, reconstruct the timeline of when this test last passed, what changed in the meantime, and which change is most likely responsible.

**Implementation:**
1. Query the test corpus for the test's run history.
2. Find the last successful run.
3. Diff the universe-of-things-that-could-affect-this-test between then and now: code changes, config changes, dependency upgrades, infrastructure changes.
4. Score each candidate change for relevance using the knowledge graph (changes to graph nodes the test depends on score higher).
5. Surface the top 3.

This is a deterministic computation backed by the substrate. The LLM only enters at the end to write a human-readable summary.

### 7.3 The trust contract for triage

The triage agent must never claim certainty. Every output includes a confidence score and at least one alternative hypothesis. Engineers learn to trust it because it's calibrated. An agent that says "I'm 95% sure" and is right 95% of the time is a valuable colleague. An agent that always says "definitely this" is fired within a month.

Calibration requires evaluation: regularly score the agent's hypotheses against actual root causes (from RCAs) and adjust prompts and confidence calculations. This is a permanent ongoing investment.

---

## 8. Layer 6: The feedback loop

Without this layer, the system is frozen. With it, the system improves with every run.

**What flows back into the substrate:**
- Every test result (pass/fail, duration, environment) → test corpus.
- Every confirmed root cause → vector store (embeddable as a new "past bug").
- Every novel failure pattern → both the vector store and a candidate for new generated tests.
- Every fix to a self-healing test → the test corpus, with the fix as a learned pattern.
- Every new customer telemetry pattern → the telemetry warehouse, available to the next generation cycle.

**What flows back into generation:**
- Newly indexed bugs immediately influence the next round of generated tests.
- Newly observed telemetry patterns trigger a generation cycle for uncovered scenarios.

**What flows back into the orchestrator:**
- Updated flake scores from each run.
- Updated bug-catching scores: a test that just caught a real bug climbs in priority.

The feedback loop is the difference between a one-time prototype and a system that is more valuable in year three than year one.

---

## 9. Deterministic verifiers: the trust mechanism

This section deserves its own treatment because it is the most commonly skipped piece — and the reason most LLM-driven QA prototypes fail to gain adoption.

### 9.1 What a deterministic verifier is

A deterministic verifier is plain, traditional code that takes the LLM's output and does one of three things: accept it, reject it with a clear error, or pass it on with constraints. The LLM is upstream; the verifier is the gate.

Examples in this architecture:
- **Schema validators** for generated test intents (Pydantic, JSON Schema). Reject malformed output, re-prompt.
- **Compilers** that turn validated intents into test code, using only vetted building blocks.
- **Static analyzers** on generated code: lint, type-check, unused-import detection.
- **Diff checkers** for self-healed tests: the patch must not change the test's stated intent.
- **Assertion engines** at runtime: the LLM never runs the assertion; deterministic code does.
- **Confidence calibrators** for triage: an LLM hypothesis below a confidence threshold cannot auto-create a Jira ticket; it must go to a human.

### 9.2 Why this matters more than people realize

Without verifiers, every LLM call is a gamble. Sometimes the output is great; sometimes it's silently wrong. You can't tell which, so you stop trusting any of it.

With verifiers, every LLM call has a known failure mode: either the verifier accepts the output (and you can trust it the same way you'd trust hand-written code that passes the same checks) or it rejects (and you re-prompt or escalate). The system becomes auditable. You can answer "what did the LLM produce, and what made it through" for any time window.

### 9.3 The verifier checklist

For every place an LLM produces output that the system acts on, ask:

1. **What is the schema of the output?** If you can't write it, you don't know what you're consuming.
2. **What are the failure modes?** Hallucinated fields, out-of-range values, semantically wrong but syntactically valid output.
3. **What deterministic check catches each failure mode?** Schema validation catches structure. Range checks catch values. Cross-references against the substrate catch semantic errors ("the LLM referenced an API that doesn't exist").
4. **What happens when the check fails?** Re-prompt with the error, escalate to human, or drop silently with a metric.
5. **Are the checks themselves tested?** Yes, with adversarial inputs.

If you cannot answer all five for every LLM integration point, you have not finished designing that integration.

---

## 10. Reference component stack

A concrete recommended stack as a starting point. Substitute freely based on existing infrastructure.

### 10.1 Languages and core frameworks

- **Python** for orchestration, generation pipelines, and triage agents. Best ecosystem for ML/LLM work.
- **Go** for high-throughput components: traffic generators, log ingestion, the substrate API service.
- **TypeScript** if you have substantial UI test automation and want to share code with your product's frontend stack.

### 10.2 LLM and agent frameworks

- **Direct SDKs** (`anthropic`, `openai`) for simple, one-shot calls. Most generation work fits here.
- **LangGraph** for stateful multi-step agents (triage, self-healing). Choose this over LangChain for production work — it's simpler and more debuggable.
- **DSPy** if you want to systematically optimize prompts. Optional; only after the system is working end-to-end.
- **MCP (Model Context Protocol)** for giving agents structured tool access (read logs, query substrate, run tests). This is becoming the standard.

### 10.3 Substrate stores

- **Vector store:** pgvector (start simple) → Pinecone or Weaviate (scale).
- **Knowledge graph:** Neo4j (mature) or Memgraph (faster). Postgres recursive CTEs if your graph is small.
- **Telemetry warehouse:** Whatever your org already runs (Snowflake, BigQuery, ClickHouse). Don't introduce a new one.
- **Test corpus:** Postgres with TimescaleDB extension. Boring and reliable.

### 10.4 Test execution

- **pytest** for the test runner, with custom plugins for substrate integration.
- **Hypothesis** for property-based testing.
- **Playwright** for browser automation. Strongly preferred over Selenium for new work.
- **k6** or **Locust** for load and traffic generation.

### 10.5 Infrastructure

- **Terraform or Pulumi** for environment templates.
- **Kubernetes** for orchestrating test runners and synthetic environments.
- **Toxiproxy + Chaos Mesh** for failure injection.
- **Tekton, Argo Workflows, or GitHub Actions** for CI orchestration.

### 10.6 Observability

- **OpenTelemetry** for tracing test runs across components. Critical for triage.
- **Loki + Grafana** or **Elasticsearch + Kibana** for log aggregation. Triage queries this constantly.
- **Prometheus** for metrics: flake rates, generation throughput, triage accuracy, LLM cost per test.

### 10.7 LLM ops

- **LangSmith, Langfuse, or Helicone** for tracing LLM calls. You will need this. Trying to debug agent behavior without LLM tracing is hopeless.
- **Eval framework** (Promptfoo, Inspect, custom): to test the testers — measure the quality of generated intents and triage hypotheses against curated ground truth.

---

## 11. Build sequence and milestones

Don't build the whole architecture at once. Build a thin vertical slice, prove the loop, then expand.

### Phase 1: Foundation (weeks 1-4)

**Goal:** Substrate is operational with at least one source of each data type. One generation strategy works end-to-end against a mock or staging environment.

- Stand up the four substrate stores (vector, graph, telemetry, corpus).
- Write the substrate API.
- Build spec-to-test generation for one feature area.
- Build the deterministic compiler with 5-10 building blocks.
- Wire generated tests into the existing test runner.

**Done when:** A new spec PR triggers test generation; the generated tests run; a human reviews and merges them.

### Phase 2: Resilient execution (weeks 5-8)

**Goal:** The system runs autonomously without drowning the team in noise.

- Build the orchestrator with risk-based prioritization.
- Implement failure classification and retry logic.
- Build the quarantine workflow.
- Add OpenTelemetry tracing and LLM call tracing.

**Done when:** The team trusts the system enough to gate deploys on it.

### Phase 3: Triage (weeks 9-12)

**Goal:** Engineers stop reading raw logs.

- Build the triage agent with timeline reconstruction.
- Calibrate confidence scoring against curated ground truth.
- Integrate triage output into the team's existing tooling (Jira, Slack, etc.).

**Done when:** Median time-to-RCA is cut by at least 50% compared to baseline.

### Phase 4: Expand generation (weeks 13-20)

**Goal:** All four generation strategies are operational.

- Add schema-driven generation.
- Build telemetry replay (this is the biggest investment).
- Stand up the adversarial agent for security-sensitive features.

**Done when:** More than half of new tests in the corpus are LLM-generated and accepted.

### Phase 5: Self-healing and steady state (weeks 21-26)

**Goal:** The system maintains itself.

- Self-healing test agent ships with PR-based human review.
- Feedback loop is fully operational: every result enriches the substrate.
- Eval framework catches regressions in the generators and triage agent.

**Done when:** The system runs unattended for two weeks without drift in test quality.

---

## 12. Failure modes and how to avoid them

Every system in this space hits the same problems. Anticipate them.

### 12.1 The substrate goes stale

**Symptom:** Generated tests start referring to obsolete features; triage suggests fixes for code that no longer exists.

**Mitigation:** Treat ingestion as a first-class system with monitoring. Track freshness per source. Re-embed and re-extract on a schedule. Alert when a source hasn't updated in too long.

### 12.2 LLM cost spirals

**Symptom:** The bill triples in three months; no one knows why.

**Mitigation:** Per-component cost budgets, enforced at the gateway. Cache aggressively (semantic caching for prompts that are nearly identical). Use smaller models for less critical work — triage might warrant the best model; generation often doesn't. Monitor cost-per-test-run as a first-class metric.

### 12.3 Generated tests pile up but don't catch bugs

**Symptom:** The corpus grows by 200 tests a month; the bug-catching rate doesn't move.

**Mitigation:** The eval framework. Score generated tests not just by "did they run" but by "have they ever caught a bug." Tests that have never failed in a year are candidates for deletion or quarantine. Generation strategies that produce low-value tests get tuned or shut off.

### 12.4 The team stops trusting the triage agent

**Symptom:** Engineers ignore triage output and read raw logs anyway.

**Mitigation:** Calibration. Track precision and recall of triage hypotheses. Surface the calibration publicly. If precision drops, investigate immediately — usually a substrate freshness issue or a prompt regression.

### 12.5 Self-healing changes test intent

**Symptom:** A test that used to assert behavior X now silently asserts behavior Y because an LLM "fixed" it.

**Mitigation:** Mandatory human PR review for all self-healing patches. The intent diff (before/after natural-language description of what the test asserts) is reviewed alongside the code diff. Any change in stated intent blocks the merge.

### 12.6 The flake-fixing flywheel runs backwards

**Symptom:** Quarantined tests accumulate. Nobody owns them. Coverage decays.

**Mitigation:** Every quarantined test has a named owner and an SLO ("must be resolved within 30 days"). Quarantine count is a team-level metric reported weekly.

---

## 13. Appendix A: Sample prompts and schemas

These are illustrative starting points, not production-ready. They show the shape of what each layer produces.

### 13.1 Generation prompt (spec-to-test)

```
You are generating test intents for a new feature.

Feature spec:
<<<
{spec_text}
>>>

Related past bugs in this feature area:
<<<
{retrieved_bugs}
>>>

Existing tests covering nearby functionality:
<<<
{retrieved_tests}
>>>

Generate test intents as a JSON array. Each intent must:
- Cover one specific behavior described in the spec
- Reference at least one of the retrieved bugs in its rationale, when applicable
- Not duplicate the existing tests above
- Conform exactly to this schema: {schema}

Return only the JSON array. No commentary.
```

### 13.2 Test intent schema (Pydantic)

```python
class Precondition(BaseModel):
    kind: Literal["env", "data", "auth", "config"]
    description: str
    parameters: dict[str, Any]

class Action(BaseModel):
    kind: Literal["api_call", "ui_action", "wait", "inject"]
    description: str
    parameters: dict[str, Any]

class Expectation(BaseModel):
    kind: Literal["status", "field_value", "log_contains", "no_error"]
    description: str
    parameters: dict[str, Any]

class TestIntent(BaseModel):
    id: str
    feature_under_test: str
    preconditions: list[Precondition]
    actions: list[Action]
    expected_outcomes: list[Expectation]
    tags: list[str]
    rationale: str
    derived_from: SourceRef
```

### 13.3 Triage prompt sketch

```
A test failed. Hypothesize the root cause.

Test:
{test_code}

Expected:
{expected}

Observed:
{observed}

Logs from the components this test touched (time-aligned):
{logs}

Recent commits to those components (last 14 days):
{commits}

Similar past failures (top 3 by semantic similarity):
{similar_failures}

Output a JSON object matching this schema: {triage_schema}.

Be calibrated. If the evidence is weak, say so and lower your confidence. Always include at least one alternative hypothesis.
```

---

## 14. Appendix B: Glossary

- **Substrate:** The unified knowledge layer (vector store + knowledge graph + telemetry warehouse + test corpus) that all other layers consume.
- **Test intent:** A structured JSON description of what a test does, generated by an LLM, validated by a schema, and compiled into executable code.
- **Compiler (in this architecture):** Plain code that turns a validated test intent into runnable test code using a curated library of building blocks. Not an LLM.
- **Deterministic verifier:** Any plain-code component that validates LLM output before the system acts on it. Schema validators, compilers, static analyzers, diff checkers.
- **Orchestrator:** The plain-code scheduler that decides which tests to run, where, and in what order, given a code change and the corpus state.
- **Self-healing test:** A test that, when broken by a non-bug change (renamed field, drifted selector), proposes its own fix via an LLM, validated and reviewed by a human.
- **Triage agent:** An LLM-powered agent that, given a test failure, proposes a calibrated root-cause hypothesis with evidence and confidence.
- **Feedback loop:** The continuous flow of test results, root causes, and patterns back into the substrate so the system improves over time.
- **Quarantine:** A state for flaky tests where they continue to run but no longer block deploys. Always paired with an owner and a deadline.
- **Calibration:** The ongoing practice of measuring an LLM-driven component's accuracy against ground truth and adjusting prompts, thresholds, or models accordingly.

---

*This document is a living architecture reference. The principles in §1 are stable; the component recommendations in §10 will age. Re-evaluate the stack annually. Re-evaluate the principles only when something has changed about how LLMs and software interact at a fundamental level.*
