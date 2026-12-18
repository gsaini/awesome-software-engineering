# 📝 Study Notes

Original, self-authored deep-dive notes on core software-engineering topics — written to be read on their own and to tie together the books, papers, and courses elsewhere in this library.

Levels: 🟢 Beginner · 🟡 Intermediate · 🔴 Advanced.

> 🗓️ Looking for the day-by-day journal of what I studied? See the **[Learning Log](learning-log/)**.

## 🤖 AI & Agentic Engineering

| Note | Level | Summary |
| ---- | ----- | ------- |
| [Loop Engineering](loop-engineering.md) | 🟡 | Designing the loop an agent runs inside — agent vs. loop, the core cycle, 20 loop design patterns across 5 families, Karpathy's LOOPS.md field notes, and production controls. |
| [Harness Engineering — The System Around the Model](harness-engineering.md) | 🟡 | Agent = Model + Harness: where the term comes from (Anthropic, Hashimoto, OpenAI), why most agent failures are environment failures, the twelve parts (task contract, progressive context, tool gateway, durable state, evidence-gated completion, adversarial verification, policy outside the loop, recovery by failure class, instructions → infrastructure, traces, change receipts), the flywheel vs. harness decay, a layered minimum viable harness, metrics, and a spec template. |
| [Building an Agent Evaluator](building-agent-evaluators.md) | 🟡 | The verifier half of an agent loop — three levels of eval, outcome vs. trajectory, picking deterministic vs. LLM-as-judge, judge biases & calibration, and evals as versioned datasets. |
| [Agent Observability (Braintrust, LangWatch & Friends)](agent-observability.md) | 🟡 | Seeing what an agent actually did: why agents fail "successfully", traces/spans/sessions/scores, what to capture, OpenTelemetry's GenAI conventions with a run example, the trace → score → dataset → CI loop, agent metrics (cost per successful task), Braintrust (eval-first) and LangWatch (open source, OTel-native, Scenario simulations) vs. Langfuse/LangSmith/Phoenix, instrumentation styles, and privacy & sampling. |
| [Model Context Protocol (MCP)](model-context-protocol.md) | 🟡 | The open standard connecting AI agents to tools & data — host/client/server, the three primitives (tools/resources/prompts), transports, the 2026-07-28 stateless spec, and the security model. |
| [Why Spec-Driven Development Is Essential for Agentic SE](spec-driven-development-agentic.md) | 🟡 | The *why now*: code generation got cheap so intent & verification became the bottleneck; the prompt-patch failure loop, the four forces (ambiguity, durable context, separate verification, parallel agents), what an agent-ready spec contains (EARS), spec-anchored *not* spec-as-source, the 2026 tooling convergence, and the counterarguments. |
| [Graph Engineering](graph-engineering.md) | 🟡 | Building AI systems as explicit graphs — execution/orchestration graphs (nodes/edges/state, LangGraph) vs. knowledge graphs (GraphRAG), graphs-vs-loops, and why it's durable execution for agents. |
| [Retrieval-Augmented Generation (RAG)](retrieval-augmented-generation.md) | 🟡 | RAG as a search problem with an LLM at the end — chunking & contextual retrieval, embeddings & ANN indexes (HNSW/IVF/PQ), hybrid search + RRF + cross-encoder reranking, query transforms (HyDE, multi-query), grounding & citations, RAG vs. long context vs. fine-tuning, agentic RAG, evaluation (recall@k, faithfulness, seven failure points), and security/ops. |
| [Jev Ultrafast — A Browser Agent That Chooses Instead of Generating](jev-ultrafast.md) | 🟡 | Browser Use's ~7 s browser agent as a case study: a dynamic indexed action space, one request for operation + speculative target heads (TypeSafe Jev, a "System One" model), a small LLM only for `TYPE_TEXT`, DOM state instead of screenshots, safety by construction (no retried mutations, DONE ≠ success), and honestly-bounded evidence. |
| [Jev + Claude Code — System One Inside a System Two Agent](jev-claude-code.md) | 🟡 | What the buzz actually is: Jev's typed Choice/Score/Noul primitives, why it can't power Claude Code, four integration patterns (build with it, guard the loop, MCP tool, browser), the 193× claim vs independent evidence (decomposition 62.6% → 95%), and two built case studies — a triage app and a never-allow PreToolUse guard. |
| [Browser Harness — The Agent Writes Its Own Tools](browser-harness.md) | 🟡 | Browser Use's self-healing harness: raw CDP to your real Chrome, agent-written helpers and domain skills, the "bitter lesson of agent harnesses" thesis, SKILL.md's rules for browser agents, MCP mode, the opposite philosophy to Jev Ultrafast, and what you're really granting (blast radius, prompt injection → code, source-verified telemetry). |
| [Critique Agents as a Graph — The Prompts, Node by Node](critique-agent-graph.md) | 🟡 | A worked graph-engineering pattern: draft → check → critique → probe → gate ⟲ revise, with the full author/critic/reviser prompts and schemas, who-sees-what context isolation, a code gate that "critiques the critique" (no evidence, no issue; failing probes override the verdict), a traced run, LangGraph wiring, and what a probe is beyond code. |
| [Claude Code Prompt Patterns — Getting More From the Agent](claude-code-prompt-patterns.md) | 🟢 | One-line prompt patterns that make Claude Code ask before guessing, prove its work, critique with evidence via a fresh subagent, fan out (and when not to), remember rules or enforce them with hooks, run in the background or on a schedule — with weak→strong rewrites, combined templates, and anti-patterns. |

## 🧠 Foundations & Systems

| Note | Level | Summary |
| ---- | ----- | ------- |
| [Data Structures & Algorithms](data-structures-algorithms.md) | 🟢 | Big-O, the core structures (array/list/hash map/stack/queue/tree/heap), hashing, graphs & traversals, algorithmic paradigms (two-pointer, binary search, DP, greedy), sorting & searching, and how to pick. |
| [Concurrency & Parallelism](concurrency-parallelism.md) | 🟡 | Concurrency vs. parallelism, shared mutable state & the bugs (races, deadlock, livelock), synchronization primitives, the Coffman conditions, threads/async/actors/CSP, CPU- vs. I/O-bound, Amdahl's Law, and memory models. |
| [Git Internals & Workflows](git-internals.md) | 🟡 | Git as content-addressable storage — the object model (blob/tree/commit/tag), refs & HEAD, the three areas, merge vs. rebase, reset/revert, the reflog safety net, and branching workflows. |
| [API Design (REST/gRPC/GraphQL)](api-design.md) | 🟡 | The three styles compared, REST resource/verb/status-code discipline, gRPC & protobuf, GraphQL over/under-fetching & N+1, choosing between them, versioning & evolution, and errors/idempotency/pagination. |

## 🗄️ Databases & Data

| Note | Level | Summary |
| ---- | ----- | ------- |
| [Database Indexing](database-indexing.md) | 🟡 | What indexes are, B+Trees vs. LSM-trees, clustered vs. non-clustered, composite & covering indexes, costs, and how to read `EXPLAIN`. |
| [Database Optimization & Performance Checklist](database-optimization-performance-checklist.md) | 🟡 | A practical checklist for query-plan review, index health, schema design, transactions, caching, monitoring, and capacity tuning in real systems. |
| [Database Transactions & Isolation Levels](database-transactions-isolation.md) | 🟡 | ACID, the concurrency anomalies, the four isolation levels, locking vs. MVCC, snapshot isolation & write skew, and real-engine defaults. |
| [Caching Strategies & Invalidation](caching-strategies.md) | 🟡 | Where caches live, read/write patterns (cache-aside, write-through/back), eviction, invalidation approaches, the stampede/penetration/avalanche failure modes, and staleness. |
| [Database Sharding & Partitioning](database-sharding-partitioning.md) | 🔴 | Splitting data across nodes to scale — range/hash/consistent-hashing/directory strategies, choosing the shard key, hotspots & skew, rebalancing, request routing, and the cross-shard hard parts. |
| [Apache Superset](apache-superset.md) | 🟡 | Open-source BI as a thin SQL layer over your warehouse — architecture (Flask, metadata DB, Redis cache, Celery workers), database → dataset → chart → dashboard, SQL Lab & Jinja templating, where dashboard time goes, roles/RLS/guest-token embedding, alerts & reports, what's new in 6.0/6.1 (theming, sqlglot, extensions, MCP service), running it, and vs. Metabase/Looker/Power BI. |

## ⚙️ Systems, Reliability & Operations

| Note | Level | Summary |
| ---- | ----- | ------- |
| [Observability](observability.md) | 🟡 | Monitoring vs. observability, metrics/logs/traces (and wide events), cardinality, RED/USE/Golden Signals, SLOs & error budgets, OpenTelemetry, and sampling. |
| [Load Balancing & Rate Limiting](load-balancing-rate-limiting.md) | 🟡 | L4 vs. L7, balancing algorithms (least-connections, consistent hashing, power-of-two), health checks & sessions, rate-limiting algorithms (token/leaky bucket, sliding window), distributed limiting, and resilience patterns. |
| [Durable Execution](durable-execution.md) | 🟡 | Crash-proof long-running workflows as code (Temporal & friends) — event history & replay, workflows vs. activities, durable timers, sagas via try/except, the determinism constraint, and the landscape. |
| [Multi-Region Deployment](multi-region-deployment.md) | 🔴 | Running across cloud regions — why/why-not, RTO & RPO, the DR spectrum, active-passive vs. active-active, cross-region data replication, global routing, split-brain & blast radius, and failover testing. |
| [Infrastructure as Code (Terraform)](infrastructure-as-code-terraform.md) | 🟡 | Provisioning infra as version-controlled config — declarative desired-state, the plan/apply workflow, state (remote/locking/secrets), drift, modules & environments, GitOps & policy-as-code, and the landscape. |
| [Containers & Orchestration](containers-orchestration.md) | 🟡 | Containers vs. VMs, how a container works (namespaces/cgroups/overlayfs), images & layers, Docker/OCI, why orchestration, Kubernetes' reconcile loop & core objects, the ecosystem, and when *not* to use K8s. |
| [Feature Flags & Progressive Delivery](feature-flags-progressive-delivery.md) | 🟡 | Decoupling deploy from release — flag types & lifespans, targeting & sticky bucketing, canary/blue-green/rolling/dark launch/rings, signal-gated rollouts & auto-rollback, expand/contract migrations, and flag debt. |
| [Message Queues & Event-Driven](message-queues-event-driven.md) | 🟡 | Queues vs. logs, messaging patterns, delivery guarantees (at-least-once + idempotency), ordering & partitioning, retries/DLQs/poison messages, events vs. commands, the dual-write problem (outbox & CDC), and backpressure. |
| [Stream Processing](stream-processing.md) | 🔴 | Computing over unbounded data — batch vs. stream, stateless vs. stateful operators, event time & watermarks, windowing, stream–table duality & joins, exactly-once, checkpointing & scaling, and Lambda vs. Kappa. |
| [Event Sourcing & CQRS](event-sourcing-cqrs.md) | 🔴 | The log is the truth and tables are caches of it — state vs. events, a working 60-line event store, streams/aggregates/optimistic concurrency, CQRS degrees and visible eventual consistency, projections and rebuilds, schema evolution (upcasting), deletion & crypto-shredding, how it differs from outbox/CDC, and when it earns its cost. |
| [Serialization & Schema Evolution](serialization-schema-evolution.md) | 🟡 | Encoding objects to bytes and evolving their shape safely: text vs. binary (JSON/Protobuf/Avro), forward/backward compatibility, the add-and-deprecate rules, and schema registries. |
| [Consistency Models & CAP](consistency-models-cap.md) | 🔴 | Why replicas disagree, CAP & PACELC, the consistency spectrum (linearizable → eventual), linearizability vs. serializability, session guarantees, quorums (`W+R>N`), conflict resolution (LWW/vector clocks/CRDTs). The capstone tying the library together. |
| [Distributed Consensus (Raft/Paxos)](distributed-consensus.md) | 🔴 | How CP systems are built: safety vs. liveness, FLP & failure models, replicated state machines, Paxos & Multi-Paxos, Raft (election/replication/safety), majority quorums & odd clusters, split brain, and where consensus is used. |

## 🔐 Security

| Note | Level | Summary |
| ---- | ----- | ------- |
| [Security Fundamentals](security-fundamentals.md) | 🟢 | The attacker mindset, CIA triad, durable principles (least privilege, fail closed, defense in depth), STRIDE threat modeling, AuthN vs. AuthZ, the OWASP Top 10:2025, injection/XSS/CSRF/IDOR/SSRF, crypto basics, and secrets & supply chain. |
| [Service-to-Service Authentication](service-to-service-auth.md) | 🟡 | How machines prove identity to each other: the "secret zero" problem, mTLS, OAuth2 client credentials & JWT validation, workload identity (SPIFFE/cloud IAM), bearer vs. sender-constrained tokens, and per-service authz. |
| [OAuth 2.0, OIDC & SSO](oauth-oidc-sso.md) | 🟡 | User/browser auth: OAuth vs. OIDC, Authorization Code + PKCE, the three tokens, SSO via a shared IdP session, **silent SSO** (`prompt=none`) & its third-party-cookie demise, token storage & the BFF pattern, and logout. |

## 🎨 Frontend & UI

| Note | Level | Summary |
| ---- | ----- | ------- |
| [Single-Axis Scroll Containers](css-single-axis-scroll-containers.md) | 🟡 | CSS finally gets a one-axis scroller: `overflow: auto clip`, why one scrollable axis used to drag the other along, per-axis `position: sticky` (the sticky header *and* column table), the four side effects to test, `@supports named-feature()` vs. the value check that lies, and Chrome's rollout status. |
| [React Flow](react-flow.md) | 🟢 | Building node-based editors in React (`@xyflow/react`) — the controlled nodes/edges model, handles & viewport, custom nodes/edges, built-in components, auto-layout (Dagre/ELK), hooks, and performance. |
| [React 19.3 — Release Summary](react-19-3.md) | 🟡 | What shipped 2026-09-09: View Transitions & Fragment Refs go stable, `addTransitionType`, the new `browser()` SSR opt-out, Trusted Types support, and RSC Context without a Provider. No breaking changes. |
| [Exposing React to Other Apps](exposing-react-to-other-apps.md) | 🟡 | Every way to share a React component/app: npm library, Module Federation, Web Components, embeddable widgets, iframes, route mapping (reverse-proxy/Multi-Zones), orchestrators & server composition — with a decision guide. |

## 🌐 Web Performance & Quality

| Note | Level | Summary |
| ---- | ----- | ------- |
| [Web Quality & Lighthouse](web-quality-lighthouse.md) | 🟢 | The hub — the four pillars (perf/a11y/SEO/best-practices), Lighthouse 13, field vs. lab measurement, security, and the evidence-led audit workflow. |
| [Core Web Vitals & Performance](web-core-vitals-performance.md) | 🟡 | Measure-first performance — CrUX/RUM vs. lab, LCP/INP/CLS with causes & fixes, performance budgets, and the critical rendering path. |
| [Web Accessibility (a11y)](web-accessibility.md) | 🟢 | WCAG 2.2 & POUR, why automated ≠ conformance, the high-impact fixes, semantic HTML & the accessibility tree, ARIA, and keyboard/screen-reader testing. |
| [Technical SEO](web-seo.md) | 🟢 | Crawl → index → rank, crawlability & indexability, metadata & canonicals, structured data (JSON-LD), JS/SSR rendering, and page experience. |

## 🧰 Tooling & Developer Experience

| Note | Level | Summary |
| ---- | ----- | ------- |
| [pnpm Tips & Capabilities (v11)](pnpm-tips.md) | 🟢 | Why pnpm's store + strict `node_modules` are different, an everyday cheat sheet, workspaces & filtering, catalogs, overrides & patching, and what's new/secure-by-default in v11. |
| [Knip](knip.md) | 🟢 | Find (and fix) unused files, dependencies, and exports in JS/TS — how it works via entry/project graph analysis, plugins, `--fix`, production mode & CI, and taming false positives. |
| [dependency-cruiser](dependency-cruiser.md) | 🟢 | Validate & visualize the JS/TS dependency graph — rules (no-circular, layer boundaries), the recommended ruleset, Graphviz/Mermaid output, CI gating, and vs. Knip/Madge. |
| [commitlint](commitlint.md) | 🟢 | Lint commit messages to Conventional Commits — how it works (config + commit-msg hook + CI), the benefits (readable history, automated semver & changelogs), and the release-automation ecosystem it unlocks. |

## 🛠️ Software Craft & Code Quality

| Note | Level | Summary |
| ---- | ----- | ------- |
| [Cyclomatic Complexity](cyclomatic-complexity.md) | 🟢 | McCabe's metric — counting independent paths, how to calculate it, what the number means, and how to reduce it. |
| [CRAP Score](crap-score.md) | 🟡 | Change Risk Anti-Patterns — combining complexity and test coverage into one change-risk number, with the formula, thresholds, and the test-vs-refactor trade-off. |
| [Testing Strategy](testing-strategy.md) | 🟡 | The test pyramid (and rivals), the kinds of tests, test doubles & the two schools, FIRST/AAA, TDD, coverage vs. confidence & mutation testing, and taming flaky tests. |
| [Constraint-Driven Development](constraint-driven-development.md) | 🟡 | Letting machine-checked constraints (types, contracts, tests, schemas, arch rules, specs) drive & bound development — the cost ladder, CDD vs. TDD vs. spec-driven, why it's load-bearing for AI agents, and making illegal states unrepresentable. |
| [OpenSpec Across Multiple Repos](openspec-multi-repo.md) | 🟡 | Spec-driven development across a UI / BFF / service split — local vs. cross-cutting specs, the OpenSpec Store & cross-repo changes, contracts as the enforced artifact, coordinating a cross-repo change, the archive process (sync vs. archive + the cross-repo gate), and monorepo vs. polyrepo. |

---

### Adding a note

1. Write a `kebab-case-title.md` file in this folder.
2. Start with a level, reading time, and a one-line definition.
3. Include a table of contents, worked examples, and a **Go deeper** section that links to related [books/](../books/), [papers/](../papers/), and [courses/](../courses/).
4. Add a row to the table above under the right topic.
