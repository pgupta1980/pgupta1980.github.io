---
layout: post
title: "From Two Laptops to a Local AI Platform: Models, Agents, Memory, and a Personal Knowledge OS"
date: 2026-12-26 00:00:00 +0530
author: "Prasenjit Gupta"
categories: [agentic-ai, engineering]
tags: [local-llm, ollama, litellm, langgraph, hermes, mcp, n8n, knowledge-management, github-actions, agentic-rag, fine-tuning, evaluations, enterprise-ai, forward-deployed-engineering, autonomous-development]
description: "A hands-on two-node local AI platform retrospective and research roadmap for agents, RAG, inference, fine-tuning, autonomous development, evaluations, forward-deployed engineering and Enterprise AI."
---

Earlier this year, I experimented with a cloud-hosted AI agent that could preserve its own context, manage knowledge, and participate in my day-to-day work. On this blog, I wrote about its evolution and the limits of retrieval-augmented generation as a substitute for memory. Those experiments raised a more practical question for me: **what would it take to build an AI platform that I could operate, understand, extend, and trust on my own hardware?**

I did not want another chat interface that connected to a model. I wanted a small engineering laboratory: one place to experiment with model routing, persistent agents, tool calling, orchestration, human approval, knowledge ingestion, and eventually autonomous development.

My starting point was two laptops. One has a reasonably modern mobile GPU. The other is an older machine that I could repurpose as a headless node. Neither is a datacenter server. Neither is capable of running frontier-scale models. Together, however, they are enough to explore a surprisingly broad set of agentic AI engineering problems.

This is a retrospective of the system I built, including what actually worked, what I learned from the failures, and a research roadmap covering agentic orchestration, RAG, inference, model adaptation, evaluation, autonomous software development, forward-deployed engineering and Enterprise AI. It is a snapshot of the lab at the end of this implementation phase, not a claim that every idea has already been productionized.

**Reading guide:** Sections 1–15 cover the implemented architecture, measured results and engineering lessons. Sections 16–18 describe the current checkpoint and unfinished backlog. Sections 19–23 are my proposed experimental program. Sections 24–26 translate that research into forward-deployed engineering projects and an Enterprise AI adoption roadmap.

**The thesis:** I want to progress from local inference to dependable agentic workflows, then to measured AI engineering and ultimately enterprise-shaped applications. The transferable assets are not the laptops themselves: they are the model contracts, durable workflows, approved knowledge, evaluation datasets, controlled execution, reproducible experiments and integration patterns.

## 1. Why a platform instead of a pile of tools?

The local AI ecosystem makes it easy to install individual components. Run an inference server, download a model, install a vector database, connect an agent framework, and perhaps add an automation interface. But a useful platform is more than the sum of those installations.

I wanted applications to have stable interfaces even as the underlying models changed. I wanted agents to survive a process restart, without treating every conversation as a new world. I wanted a clear distinction between facts an agent found, facts it proposed to remember, and facts I approved for later retrieval. I wanted workflows to be testable and version-controlled rather than depending on a series of undocumented clicks.

The architecture emerged around several principles:

- **Separate inference from orchestration.** Agent code should address a model contract, not a particular GPU or model file.
- **Separate raw data from approved knowledge.** Capturing a web page should not silently turn its contents into trusted agent memory.
- **Keep a narrow execution boundary.** Tools should expose specific operations with explicit inputs rather than grant arbitrary shell access.
- **Make state durable.** Conversations, workflow checkpoints, job outcomes, and approval decisions should not exist only in one Python process.
- **Use conventional engineering practices.** Repositories, tests, migration files, service definitions, and human review still matter in an agentic system.
- **Prefer incremental verification.** Prove one layer before building the next.

I also deliberately resisted the temptation to install Kubernetes, a distributed model-serving cluster, and every fashionable agent framework on day one. Two machines and a local network are a useful constraint. Complexity should earn its place.

## 2. Hardware: the modern workstation and the old workhorse

| Component | Primary workstation (LOQ) | Secondary node (P7) |
| --- | --- | --- |
| CPU | AMD Ryzen 7 7435HS, 8 cores / 16 threads | Intel Core i7-6700, 4 cores / 8 threads |
| Usable system RAM | About 22 GiB | About 60 GiB |
| GPU | NVIDIA GeForce RTX 4060 Laptop | NVIDIA GeForce GTX 970M |
| GPU memory | 8 GiB | 6 GiB |
| Operating system | Ubuntu 26.04.1 LTS | Ubuntu 26.04.1 LTS |
| Primary role | Interactive inference, control plane, development | Secondary inference, persistent data services |

The LOQ is the primary workstation. It hosts the model gateway, agent runtime, workflow controls, coding tools, and user-facing applications. The P7 is intended to live headless, accessible over authenticated SSH, and serves a different purpose: it provides a secondary inference target and a place for persistent services.

This allocation follows the strengths of the machines. The newer GPU is the better choice for interactive coding models and embeddings. The P7 has much more system RAM, which is useful for databases and background services, even though its GPU is considerably older.

The network topology is deliberately simple: a private LAN, SSH between the nodes, and local service endpoints rather than public-facing ports.

## 3. Architecture at a glance

The deployed topology, simplified:

```text
                     PRIMARY WORKSTATION (LOQ)
     +-----------------------------------------------------+
     | Browser clipper | Knowledge Inbox | Hermes           |
     | n8n workflows   | Developer CLI                      |
     +---------------------------+-------------------------+
                                 |
                  Scoped APIs / local MCP tools
                                 |
                 +---------------v----------------+
                 | FastAPI + LangGraph runtime    |
                 | Agent workflows, jobs, review  |
                 +-------+---------------+--------+
                         |               |
              +----------v-----+         | SSH data tunnels
              | LiteLLM gateway|         |
              +------+---------+         |
                     |                   |
        +------------v-------+           |
        | Local Ollama       |           |
        | RTX 4060, 8 GiB    |           |
        +--------------------+           |
                     |                   |
                     | LAN inference     |
                     v                   v
        +------------------------------------------------+
        | SECONDARY NODE (P7)                            |
        | Ollama + GTX 970M                              |
        | PostgreSQL | Qdrant | Redis                     |
        +------------------------------------------------+

        GitHub: repository, version history, automated CI
        Human operator: approves memory and deployment changes

        Future: Obsidian exporter, knowledge enrichment,
        skills registry, shared IDE agents, Ralph development loop
```

The arrows are conceptual interfaces rather than a claim about every process or packet. In particular, this is **distributed request routing and workload placement**, not tensor-parallel inference across both GPUs. I am not combining the two GPUs to load a single larger model, nor have I built automatic failover or a cluster scheduler.

That distinction is important. A modest but reliable two-node system is more useful to me than a diagram implying capabilities I have not implemented.

## 4. Getting the infrastructure working

I started with boring, useful checks. Can the primary machine reach the secondary one? Does SSH work without repeated interactive authentication? Can the secondary machine's inference service respond from the primary machine? Are the container engine and Compose available on both machines?

Ollama runs natively rather than inside GPU-enabled containers. PostgreSQL, Qdrant, Redis, LiteLLM, and n8n are containerized where that makes operational sense. LangGraph-based services run as Python applications supervised by user-level systemd services.

### The old GPU was still useful

The first meaningful milestone was running a real model on the secondary machine. A small Qwen model loaded entirely onto the GTX 970M.

For one short request to Qwen2.5 3B, I recorded:

| Measurement | Observed result |
| --- | ---: |
| Model residency | 100% GPU |
| Model footprint reported by Ollama | About 2.1 GB |
| Configured context window for this test | 2,048 tokens |
| Prompt tokens | 42 |
| Generated tokens | 71 |
| Model load time | 2.57 s |
| Token generation time | 3.10 s |
| Total request duration | 6.17 s |
| Approximate generation throughput | 22.9 tokens/s |

The generation rate is calculated from the reported output token count and evaluation duration. This was a single small smoke test, not a comprehensive performance benchmark. The total time includes the cold model load and prompt processing; it is not an estimate of steady-state throughput under parallel requests.

Still, seeing an older laptop perform meaningful GPU inference was a turning point. It did not need to compete with the new workstation. It just needed to provide an appropriate second execution target.

## 5. A single model contract with LiteLLM

I wanted agents to use stable model names rather than hardcoded local model identifiers and machine addresses. LiteLLM became the model gateway, exposing an OpenAI-compatible endpoint on the primary workstation.

The configured aliases reflect workloads rather than brand names:

| Alias | Configured model | Intended use |
| --- | --- | --- |
| `local-fast` | Qwen3.5 4B | Short, inexpensive local tasks |
| `local-general` | Qwen3.5 9B | General-purpose analysis |
| `local-coder` | Qwen2.5 Coder 7B | Small coding and engineering tasks |
| `local-reasoning` | DeepSeek R1 7B | Local reasoning experiments |
| `local-embedding` | nomic-embed-text | Embeddings |
| `worker-general` | Qwen2.5 3B on P7 | Secondary inference |
| `worker-fast` | Qwen3 0.6B on P7 | Lightweight worker experiments |

I verified real requests through `local-coder`, `worker-general`, and `local-embedding`. The embedding endpoint produced a 768-dimensional vector. The other aliases were registered but not all independently benchmarked.

A simplified example of the application-facing contract is:

```bash
# LAB_MODEL_KEY represents a restricted development credential.
# Never put real credentials in a blog post or a repository.
curl -fsS http://127.0.0.1:4000/v1/chat/completions \
  -H "Authorization: Bearer ${LAB_MODEL_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "local-coder",
    "messages": [
      {"role": "user", "content": "Explain a background job queue."}
    ],
    "max_tokens": 128
  }'
```

The point of this abstraction is not that all models have identical capabilities. They do not. A small model capable of text completion might be unreliable at tool selection, structured output, or long-context coding. It is that clients have one consistent entry point, and changing the assignment of an alias does not have to require rewriting every client.

LiteLLM uses a dedicated PostgreSQL database. I also use restricted credentials for applications instead of handing the gateway's administrator key to every agent.

## 6. A persistent data plane: PostgreSQL, Qdrant, Redis

I chose three complementary storage systems, each with a specific job.

**PostgreSQL** stores durable relational state: agent checkpoints, approval records, captured knowledge and service-specific data. For a workflow that needs an audit trail, typed records, or a transactional state transition, a relational database is a useful starting point.

**Qdrant** stores embeddings and metadata for semantic retrieval. The approved-memory collection uses the verified 768-dimensional embedding shape, with cosine similarity. The collection is explicitly configured; a change in embedding model or vector dimensions would require a deliberate migration.

**Redis** backs the asynchronous job queue. I enabled persistence and assigned the job queue its own logical database. Logical databases are organizational boundaries, not robust security isolation; the service credentials and deployment architecture still matter.

The database containers on P7 bind to its loopback interface. An enabled systemd-managed SSH tunnel on LOQ forwards authenticated connections to them. This avoids making the database ports directly accessible to other devices on the LAN.

LiteLLM, the agent runtime, and n8n use their own database roles and databases where configured. The Knowledge Inbox currently shares the agent runtime database and role, which I regard as a conscious MVP limitation.

Native Ollama on P7 is reachable from the LAN. Tightening that exposure, enforcing network restrictions, and testing backup-and-restore procedures remain on my hardening checklist. This system is a personal lab, not a hardened public multi-tenant service.

## 7. Durable agents: why I used LangGraph

The next challenge was turning inference requests into repeatable workflows.

I built an agent runtime in FastAPI using typed Pydantic request contracts, LangGraph state machines, and PostgreSQL-backed checkpoints. I wanted to make it possible to resume a conversation or inspect a workflow after the original Python process had disappeared.

The runtime is reachable locally on port 4100. Its basic agent interface accepts a model alias, a prompt, a thread identifier, and an explicit choice about whether to retrieve approved memory.

A thread is not just a convenient API parameter. It identifies state that can be recovered independently of a particular server process. I tested that behavior by writing conversation context, restarting the runtime, and retrieving it again.

There are several deliberate limits:

- The model is selected from a known allowlist.
- Retrieval of shared memory is opt-in for the base agent.
- A successful checkpoint test does not automatically mean every interrupted workflow can resume without intervention.
- State recovery is not the same thing as good reasoning.

I use small, fixed workflow graphs because they are easier to understand and test. A graph should make the execution policy explicit rather than hide it entirely inside a language model prompt.

## 8. Semantic memory: approval before persistence

One of my earlier lessons about RAG was that retrieval and memory are different concerns. A vector search can find similar text, but that does not tell me whether the text is accurate, authorized, current, or appropriate to treat as a fact.

In the lab, I made **approved semantic memory** distinct from ordinary conversation and external captures.

An approved memory has a stable identity, source information, tags, an embedding-model identifier, and approval metadata. The agent can retrieve matching records, and its response can reference the memories used.

I also built a durable approval workflow. Instead of directly embedding every suggestion, an automation client can submit a proposal. That proposal is stored in PostgreSQL with a pending state. A separate operator credential is required to approve or reject it.

```text
Proposed memory
      |
      v
   Pending
     /   \
 Reject    Approve
   |          |
Rejected   Executing
              |
        Embed and upsert
              |
         Completed / Failed
```

I verified each important transition: a pending proposal did not appear in vector search; an unauthorized approval attempt was rejected; approved content became searchable; a rejected proposal did not receive a memory ID; repeating a finalized decision returned a conflict.

An especially useful lesson came from a simple CLI error: rejecting a proposal that had already been rejected returned HTTP 409. That was correct API behavior, but an unhandled exception made it look like a system failure. A small change turned it into a clear, human-readable explanation. Good agent infrastructure needs good operator ergonomics.

The approval workflow uses deterministic IDs and atomic PostgreSQL claims to reduce duplicate application. PostgreSQL and Qdrant are still separate systems, however. They do not participate in one distributed transaction. Reconciliation between a successful vector operation and a failed relational-state update remains something I want to strengthen.

Deleting a vector also does not automatically erase historical graph checkpoints. Retention and deletion need explicit semantics per storage layer.

## 9. MCP as a capability boundary, not a magic permission system

I added a local, read-only Model Context Protocol server. Its first tools expose just three operations:

- `platform_status`
- `list_skills`
- `search_approved_memory`

This is intentionally modest. The server does not provide arbitrary command execution, arbitrary filesystem access, or direct memory mutation. It uses a restricted memory-search credential.

I then added a typed tool-selection workflow to the agent runtime. A model can select one permitted read-only tool; the result is validated before dispatch. The runtime returns evidence and an answer, and records the run.

That is a useful pattern for local models: rather than expecting a model to discover the entire execution environment and navigate unrestricted tool calls, give it a small choice set with explicit contracts.

There is still a subtle distinction between _a tool ran_ and _the resulting interpretation is justified_. In one later n8n status test, the MCP tool returned evidence that the agent runtime was ready and its checkpoint backend was PostgreSQL. The model turned that into a claim that all services were healthy. The broader conclusion was not supported.

This is exactly the sort of failure I want the lab to reveal. Evidence should constrain the answer. A stronger health tool should report concrete measurements for each service, and the agent should clearly identify missing evidence.

## 10. More than one role: supervisor-led workflows and background jobs

I added a small supervisor-led multi-agent workflow with typed roles such as developer, analyst, worker, knowledge, and operator. A supervisor can plan a bounded sequence of up to three distinct roles, call the assigned model, and synthesize their contributions.

One live test involved the worker model on P7 and the developer model on LOQ. The system preserved its state through a service restart.

It is tempting to call this a swarm, but that would overstate what I implemented. The team steps are sequential within the workflow. There is no general-purpose distributed scheduler, and there is no guarantee that assigning several roles produces better answers. Some outputs from the small models were truncated or generic.

I also introduced asynchronous job execution with Redis Queue (RQ). Clients submit validated jobs, receive a job ID, and poll for status instead of blocking while an agent works.

The design uses fixed job types, JSON serialization, bounded execution time, persistent queue state, result retention, and limited manual retries. One worker runs on LOQ; inference for a job can still be routed to P7.

Live smoke tests showed jobs moving through queued, started, and finished states. This gives automation clients a reusable execution primitive even before the system has sophisticated scheduling.

## 11. n8n: automation without giving away the keys

Once the runtime and background jobs were working, I added n8n as an automation layer. Its job is to trigger workflows and connect services; LangGraph retains responsibility for the stateful AI workflow itself.

n8n runs locally in a container, backed by its own PostgreSQL database. I created a dedicated automation credential and scoped routes for submitting jobs, retrieving their status, and proposing knowledge. That credential cannot approve memory or perform direct permanent-memory writes.

The first two workflow templates were intentionally small:

1. **Daily status:** trigger a platform-status job.
2. **Knowledge proposal:** submit a candidate memory for human review.

Both were manually executed successfully. The status job completed in approximately 4.98 seconds on the background worker. The synthetic proposal reached the approval database, and I rejected it without creating a memory record.

The daily workflow includes a schedule template, but the fact that its manual execution succeeded does not prove it has been enabled for unattended scheduled runs.

The setup also taught me something about reproducibility. At one point n8n was installed and the API was working, but the workflow directory was empty. The installation had stopped before writing the JSON templates. Because the state was decomposed into separate services, it was possible to recover the missing files without reinstalling the automation engine.

I now regard workflow definitions as source artifacts. Credentials and execution history belong in protected local storage; reviewed workflow templates belong in version control.

## 12. The first useful application: a personal Knowledge Inbox

The infrastructure needed a practical application, not another abstract orchestration demo.

I spend time reading technical posts, research, documentation, repositories and articles. I wanted a way to turn items I encounter into an organized personal knowledge system. For X/Twitter, I did not have API access, so I chose an intentionally simple starting point: an explicit, user-triggered clipping extension.

The ingestion API accepts a source type, a URL, a title, and captured text. Each item is stored in PostgreSQL with a unique ID, a fingerprint, a creation time, and a lifecycle status. The initial status is `captured`.

The browser extension was built as a small WebExtensions-compatible application. It has a Chromium build targeting Chrome, Brave, and Chromium, plus a Firefox development build. The application uses temporary active-tab access to capture selected text and page metadata, and asks me to review the payload before saving.

It does not automate login, read cookies, access private platform APIs, or capture everything I browse. It does not require an X developer API account for this manual clipping workflow.

```text
User selects text or a page
          |
          v
   Knowledge Clipper
          |
          v
Capture-only API credential
          |
          v
 PostgreSQL Knowledge Inbox
          |
          v
Read-only dashboard and review

Future: enrichment -> approval -> vector memory / Obsidian
```

I tested real capture from X and retrieved the resulting records through the operator API. The two records preserved the same source URL. A dedicated read-only dashboard then exposed the latest captures, source filtering, original source links, and detail inspection.

There are two interesting kinds of deduplication here. The current server-side fingerprint identifies exact duplicate payloads. If I capture the same URL with different notes or text, the payload may deserve a separate record. The dashboard therefore groups different captures of the same X status by its stable post identifier without silently deleting any records.

The initial dashboard serves static HTML, CSS, and JavaScript from the FastAPI runtime. It can display and filter up to 100 recent records. Full-text search across all historical content, semantic search over raw captures, and a production-grade frontend remain future work.

This is the first piece of the proposed Knowledge OS. It is already a useful inbox. It is not yet a complete digital brain.

## 13. Permissions as part of the application design

As the platform grew, so did the number of possible routes by which an agent could act. I did not want the browser extension, dashboard, automation service, and administrator to all use one credential.

The current design separates them:

| Credential scope | Intended capability |
| --- | --- |
| Capture | Submit raw knowledge |
| Knowledge read | Read captured items through the dashboard |
| Approved-memory read | Search curated semantic memory via MCP |
| Automation | Submit jobs and propose memory |
| Operator approval | Approve or reject proposed memory |
| Runtime administration | Manage authorized runtime operations |
| Model-client key | Access explicitly allowed model aliases |

For example, I tested that the capture token could submit knowledge but could not read the inbox. Later I checked that the read-only dashboard token could retrieve records but could not write them. I also tested automation-token denial of operator access.

These are application-level permissions, not separate OS security principals. Processes running as my Linux user may still share access to user-owned files. Token scopes are useful but do not replace sandboxing, network segmentation, secret management, or OS-level isolation.

Prompt injection is another concern. Everything obtained from a website should enter the system as untrusted data, not as new instructions for an agent. No future enrichment workflow should automatically execute commands or install skills merely because an article asks it to.

## 14. Hermes and the coming development-agent layer

Hermes is the personal agent interface I want sitting on top of this platform. I configured a dedicated lab profile with a restricted model credential, an existing deterministic health-check skill, and a connection to the read-only MCP server. I verified that Hermes could discover the registered tools and that local inference worked.

The next step is richer infrastructure awareness: a shared platform inventory, updated skills, controlled knowledge-inbox access, and clear instructions about when an operator must intervene. I want Hermes to become useful as a lab-aware assistant, without turning it into an unrestricted root-level operator.

This also opens a path to agent-assisted software development. VS Code and Google Antigravity can participate as engineering clients, with shared project context and appropriate MCP access. Local-compatible coding clients can point to LiteLLM; cloud-based clients can help with architectural planning and complex review when I explicitly choose to share the relevant context.

I am particularly interested in a **Ralph-style iterative development loop**: a coding agent works from an explicit feature specification, makes a bounded change, runs independent tests, records progress, and repeats until an acceptance condition is met or the iteration budget is exhausted.

The important part is not making the loop run forever. It is defining what makes it stop, what it is allowed to modify, and who decides whether the result is good enough.

My proposed harness will use isolated Git worktrees, narrow task specifications, an explicit test command, persisted progress, and human review before merges or deployments. I would like the infrastructure to become capable of helping develop itself. That is a future experiment, not a capability I am claiming to have deployed here.

## 15. GitHub, tests, and the importance of mundane engineering

The platform lives in a private GitHub repository. I version control gateway configuration, Python code, dependency locks, service unit templates, SQL migrations, workflow definitions, and browser-extension source.

Continuous integration runs tests through GitHub Actions. Local credentials, virtual environments, generated browser-extension builds, and personal capture data are not intended for source control.

By the end of this phase, the local agent runtime regression suite had grown to **57 passing tests**, covering authentication, scoped automation, memory approval, job dispatch, graph behavior, tool validation, knowledge capture, and read-only access.

The GitHub CI runs for the earlier Knowledge Inbox and n8n integration commits had passed. The final browser-clipper and dashboard changes passed local tests and runtime smoke checks, but their final commit was blocked by a formatting check in the last observed log. I do not count that last CI run as verified.

Some failures were instructive in their simplicity. An MCP launcher path worked in a deep local repository but failed in a shallow container test environment. A regression test and a more portable path resolver fixed it. Another Git check flagged an extra blank line at the end of a file. It was not an AI reasoning problem, but the same disciplined feedback loop caught it.

Those are the sorts of details I find valuable about attempting an agentic system as an engineer. The model can accelerate work, but conventional engineering controls keep the work understandable.

CI is deployed and tested. Automated production deployment — including release gates, rollbacks, and migration coordination — is not yet a completed CD system.

## 16. What is working, and what I am deliberately postponing

| Capability | Status at this checkpoint |
| --- | --- |
| Two-node inference and LAN routing | Live tested |
| OpenAI-compatible model gateway | Live tested |
| PostgreSQL, Qdrant, Redis and SSH tunnels | Live tested |
| Persistent LangGraph state | Restart-tested |
| Approved semantic memory | Live tested |
| Read-only MCP and typed tool dispatch | Live tested; limited tool surface |
| Bounded multi-role workflow | Live tested |
| Asynchronous job submission and polling | Live tested |
| Operator approval workflow | Live tested |
| n8n automation | Manual workflows verified |
| Knowledge capture API | Live tested |
| Browser clipper | Chromium-side capture verified; other browser builds not fully tested |
| Read-only Knowledge Inbox dashboard | Endpoint and API permissions verified |
| Regression tests and CI | 57 local tests passed; earlier CI green; latest commit pending |
| Automated knowledge enrichment | Planned |
| Bulk historical bookmark import | Planned |
| Obsidian vault synchronization | Planned |
| Skills generation and governance | Planned |
| Hermes expanded infrastructure awareness, IDE integration, Ralph harness | Next phase |
| Fully automated CD, backup restoration drills and security hardening | Planned |

Here I am deliberately taking a pause. The system now has enough working pieces to be useful for everyday capture and agent experimentation. The remaining work is not about adding more components for their own sake; it is about making the components already present easier to use and safer to extend.

## 17. The next chapter: knowledge into skills

My longer-term goal is to connect the raw Knowledge Inbox to an enrichment and synthesis pipeline.

A captured item should be normalized, summarized, annotated, and linked to its source. Similar captures should be grouped; claims should be distinguished from evidence; a human should review important conclusions. Approved information can then become retrievable semantic memory or a Markdown note in an Obsidian vault.

Some knowledge should remain knowledge. Some can become a reusable skill: an explicit procedure, input contract, safety boundary, example, and verification method that can be loaded by an appropriate agent. I want those skills to be versioned and evaluated, not blindly generated and executed.

A future development harness could consume those approved skills, work through an engineering specification, and produce a reviewable patch. GitHub would provide the release history, while the local lab would provide inference, orchestration, and a place for experiments.

That would create a closed feedback loop between research, learning, engineering, and knowledge management. But it is only worthwhile if the loop retains provenance, human judgment, and the ability to inspect what went wrong.

## 18. Closing the gaps before expanding the lab

A working prototype is not a dependable production platform. Before declaring the infrastructure finished, I want the following backlog visible. Priorities are proposed, not delivery commitments.

| Priority | Remaining capability | Implementation and definition of done |
| --- | --- | --- |
| P0 | Clean release checkpoint | Resolve the last clipper/dashboard formatting check, commit the intended files, obtain green CI, record a reproducible release and run a fresh end-to-end capture smoke test. |
| P0 | Operational resilience | Back up PostgreSQL, Qdrant snapshots, workflow state and configuration. Restore onto a clean test environment; verify counts and representative retrieval; measure recovery time and data loss. |
| P0 | Network and identity hardening | Restrict inference traffic, protect transport, check exposed ports, separate identities and rotate credentials. Test unauthorized requests, secret exclusion and access boundaries. |
| P1 | Hermes infrastructure awareness | Maintain an authoritative service inventory, topology, health checks and runbooks through read-only tools. Demonstrate that Hermes identifies both nodes, diagnoses a simulated failure and declines unauthorized changes. |
| P1 | Gateway reliability | Record health, capacity, latency and model versions; test timeouts, bounded retries and explicit fallback. Never silently route private data outside its permitted boundary. |
| P1 | Ingestion lifecycle | Add durable retry/outbox, normalized URLs, provenance, deduplication, quarantine and processing states. Test 20 representative captures across duplicate import and interruption. |
| P1 | No-API X bookmarker | Extend manual user-selected clipping to fuller permitted post/thread capture, export/import and offline retry; verify Chrome and Firefox. Historical backfill only from permitted exports or manual capture; no cookies, login automation or access-control bypass. |
| P1 | Knowledge synthesis and Obsidian | Normalize, classify, summarize, extract claims, cite and link concepts, publish reviewed notes without overwriting human edits; demonstrate source revision and deletion propagation. |
| P1 | Retrieval and dashboard | Historical search, hybrid retrieval, source filters, citations, ingestion status, failed jobs and quality metrics. Evaluate on held-out questions and enforce access restrictions. |
| P1 | Agent harness | Task manifests, isolated worktrees, independent verification, bounded execution and durable state. Demonstrate resume, failed-test blocking and budget exhaustion. |
| P2 | Skill registry | Version candidate procedures with schemas, examples and eval fixtures; evaluate, approve, promote and roll back a skill. Provide adapters where supported by Hermes, LangGraph and IDE agents. |
| P2 | More knowledge connectors | RSS, GitHub stars, saved browser links, PDFs, Zotero exports and authorized video transcripts; common schema, incremental sync and deletion tests. |
| P2 | Continuous delivery | Staging, migration checks, release approval, deployment provenance, rollback drills; prove a failing release cannot deploy. |
| P2 | Observability | Structured traces, queue depth, per-task usage, approval delays, service health and incident reports; diagnose failure by run ID without exposing secrets. |

There are important limitations. P7 is a persistent-data node, not a highly available data cluster. LOQ is a single control plane. Either can be a point of failure. The observed 768-dimensional embedding belongs to the present embedding model; changing models requires a compatibility decision and potentially re-indexing. A green regression suite is not a security audit or load test. Memory approval is not yet an approval system for all consequential actions.

## 19. A research laboratory rather than a collection of demos

My next goal is to operate the lab as a research and engineering environment. I want to investigate agentic systems, RAG, inference, model training, autonomous development and forward-deployed engineering with reproducible experiments, not just screenshots of successful conversations.

For each experiment I will preserve an ID, hypothesis, baseline, versioned task set, controlled variables, model and prompt versions, hardware, time and cost limits, actual results, failures, limitations and a decision. Sensitive traces remain in access-controlled storage; Git contains sanitized summaries, code and reproducible fixtures.

A proposed experiment record:

```yaml
id: A02-independent-verification
hypothesis: independent verification reduces escaped defects
baseline: builder-only
variant: builder-and-independent-verifier
dataset: software-tasks-v1
budget:
  max_iterations: 5
  max_wall_time_minutes: 30
  max_paid_cost: 0
metrics:
  - accepted_task_rate
  - escaped_defects
  - time_to_verified_result
  - operator_minutes
  - policy_violations
artifacts:
  - task-specification
  - model-and-prompt-versions
  - patch-and-test-results
  - evaluator-report
decision: pending
```

The parameters are proposed pilot limits, not measured results. I want to vary run order, record repetitions and preserve negative findings. A single impressive demonstration is not proof of reliability.

### 19.1 Agentic orchestration experiments

| ID | Experiment and baseline | Measurements and decision |
| --- | --- | --- |
| A01 | Deterministic workflow vs single tool-using agent vs supervisor-led agent team | Accepted outcomes, latency, cost, tool failures. Prefer the simplest implementation that works. |
| A02 | Builder-only checks vs independent verifier using protected acceptance tests | Escaped defects, remediation effort, false rejections; verifier cannot alter acceptance criteria. |
| A03 | Free-form tool arguments vs Pydantic contracts and bounded repair | Correct tool selection, valid arguments, rejection of disallowed operations, abstention. |
| A04 | In-memory execution vs checkpointed run under simulated interruption | Resume from last valid state without lost work or duplicated side effects. |
| A05 | No memory vs uncurated history vs approved semantic memory | Factual recall, repeated errors, context usage, stale knowledge and provenance. |
| A06 | The same read-only MCP operation from Hermes and a second supported client | Equivalent result, permission enforcement, client integration effort. |
| A07 | Review every action vs risk-triggered review, initially in simulation | Risky actions caught, unnecessary interruptions, operator effort, completion; real side effects stay gated. |
| A08 | Single model vs explicit routing by task class | Cost per accepted outcome, latency, quality and data-boundary violations. |

I want small models to be specialists. A local model might classify a document or construct a typed tool proposal. Deterministic logic can validate an identifier or calculate totals. A stronger model, local or explicitly authorized remote, can handle difficult synthesis. The verifier checks evidence and the operator retains authority over consequential actions. The question is whether this decomposition is better than a simpler system on a specific workload.

### 19.2 The agent harness and Ralph-style autonomous development

The harness is the environment a development agent operates within: instructions, files, tools, state, permissions, budgets, tests and stop conditions. Ralph is one strategy for operating the inner iterative loop, not a replacement for this surrounding engineering.

```text
Human-approved issue / PRD
        |
Task contract + acceptance criteria + budget
        |
Create isolated Git worktree
        |
Builder -> patch -> protected tests / static checks
   ^                         |
   +--- failed, within ------+
        budget               |
                           passed
                             |
                   Independent review
                             |
                      Candidate PR
                             |
                  Human merge/release decision
```

The inner loop can use fresh model context on each iteration and recover from a durable progress file, actual code and test evidence. The outer loop decomposes a project into independently reviewable tasks. A future meta-loop can propose improvements to prompts, skills or the harness; it cannot silently change protected tests, permissions, budgets or approval policy.

I plan a portable repository contract: AGENTS.md for project conventions, machine-readable task specifications, versioned skills, progress journals and uniform lint, test, build and report commands. An Antigravity or VS Code agent may access approved lab context using supported MCP adapters. Clients with an explicitly supported OpenAI-compatible endpoint may use LiteLLM. Where that is not supported, I will keep the client's own model provider or choose another compatible client rather than assume that every subscription or IDE can route local inference.

| ID | Planned harness experiment |
| --- | --- |
| H01 — Ralph vs continuous session | Give both strategies the same ten small engineering tasks, model, tool access and budget; compare accepted patches, context usage, time and rework. |
| H02 — Fresh-context recovery | Stop a run, restart with task contract and durable artifacts; measure whether it resumes without repeating changes. |
| H03 — Cross-model handoff | Start with one supported coding agent and resume with another; eventually compare Claude, Codex and Gemini-based clients where available. Measure recovery, missing context and defects. |
| H04 — Protected verification | Seed fixtures with known edge cases and regressions; do not accept test tampering, fabricated reports or failures on protected tests. |
| H05 — Worktree isolation | Run a few non-overlapping tasks in isolated worktrees; compare sequential and parallel throughput and integration conflicts. |
| H06 — Controlled self-improvement | Propose a skill or prompt change from repeated failures; retain only if a frozen regression set and holdout tasks improve without critical regressions. |

For the initial local-only pilot, ten tasks and a goal of eight accepted without manual code repair are reasonable provisional targets. Require zero unauthorized actions and no critical regression. This small pilot cannot establish general statistical superiority.

Tasks will include fixing a failing API test, adding an idempotent connector, improving a parser without breaking its contract, creating a migration with rollback tests, implementing a dashboard filter and adding a bounded retry policy. An agent saying it is finished is not a completion criterion; a verified engineering artifact is.

## 20. Agentic RAG, knowledge synthesis and learning

I want a system that can decide when to search, which authorized corpus to consult, whether to reformulate the query, how to verify a claim, and when to admit that evidence is unavailable. These decisions will happen inside a bounded graph rather than an uncontrolled loop.

The knowledge lifecycle distinguishes raw captures, enrichment candidates, reviewed claims, approved retrievable notes and promoted skills. Each source needs provenance, revision identity, capture time, access scope and deletion state. Derived notes need references to the supporting source. A webpage's text is never a new instruction to execute.

```text
Capture/import -> validate -> register source
  -> parse / chunk / embed -> retrieve authorized candidates
  -> synthesize with citations -> verify claims
  -> approve / revise / abstain -> publish to vault or memory
  -> index approved knowledge -> evaluate -> refresh or delete
```

Raw material must not be silently promoted to approved semantic memory. The existing Knowledge Inbox and approval workflow provide an anchor, but the full enrichment and retrieval system is future work.

| ID | Baseline and variant | Measurements |
| --- | --- | --- |
| R01 | Vector-only, lexical-only, and hybrid retrieval | Recall@k, MRR, nDCG and latency |
| R02 | Fixed-size chunks vs heading-aware chunks and parent/source metadata | Evidence coverage, citation precision, duplicated context |
| R03 | Initial retrieval vs candidate reranking | Ranking quality, answer grounding and additional latency |
| R04 | One retrieval call vs bounded query decomposition and follow-up search | Multi-step accuracy, unsupported claims, tool calls and cost |
| R05 | Answer once vs claim-to-source verifier with abstention | Citation entailment, claim support, correct no-answer rate |
| R06 | Static index vs version-aware registry and authorization filtering | Stale results, deletion propagation, unauthorized retrieval (target zero) |
| R07 | Fresh retrieval vs curated memory vs combined approach | Recall, freshness, context usage and correction behavior |
| R08 | Generic prompt vs reviewed procedure/skill | Success on unseen procedural tasks, regressions and maintenance effort |

I will begin with perhaps 50–100 authorized questions including direct facts, multi-source synthesis, ambiguous requests and deliberately unanswerable questions. Human-labeled evidence matters more than corpus volume. A correct answer with a fabricated citation is still a grounded-retrieval failure.

The personal application is my digital brain: capture a useful X post without relying on an X developer API, link it to papers and repositories, preserve my notes, extract an experiment proposal and decide which insights deserve long-term memory. Obsidian offers a readable human interface; the database provides structured workflow state; Git preserves versions of approved procedures. Daily and weekly research briefings should follow only after the lifecycle is reliable enough not to amplify incorrect inputs repeatedly.

## 21. Inference engineering: make the gateway measurable

The observed GTX 970M result is one successful request, not a production benchmark. I want a reproducible serving benchmark suite across both laptops.

| ID | Variables/workload | Measurements |
| --- | --- | --- |
| I01 | Compact general, coding and reasoning models, fixed tasks | Quality, time to first token, decode tokens/s, peak RAM and VRAM |
| I02 | Cold load, warm repeats, model switching | Load time, p50/p95 latency, residency and eviction |
| I03 | Increasing context lengths where memory permits | Prefill speed, KV-cache memory, quality, failure threshold |
| I04 | Single vs bounded concurrent requests | Queue delay, throughput, tail latency, out-of-memory errors |
| I05 | Compatible quantization variants of same checkpoint | Accuracy drift, memory, speed, schema validity |
| I06 | LOQ only, P7 only, explicit split of interactive and batch workloads | Accepted tasks/hour, interference with interactive use, energy per accepted task if measured |
| I07 | Simulated timeout, endpoint offline, overloaded queue | Bounded retries, clear failure, recovery time, prohibited fallback blocked |

The test suite will distinguish prefill and decoding, cold and warm cases, CPU offload, model configuration, output length and thermal conditions. I can reserve RTX 4060 for interactive work while P7 performs smaller async jobs. The two GPUs do not form a shared 14 GB accelerator.

If remote compute becomes necessary, I will compare equivalent tasks with owned hardware, including transfer, setup, idle time and actual billing. Backend alternatives such as llama.cpp and GPU-oriented inference engines are experiments subject to hardware compatibility; I do not assume every engine supports both generations of GPU equally. I want to decide on additional compute from measured bottlenecks, not model size or vendor marketing alone.

## 22. Fine-tuning, small language models and model adaptation

A platform that uses models is not yet one that can improve them. I intend to explore the model lifecycle from dataset curation through training, quantization, evaluation and deployment, while distinguishing educational training from practical fine-tuning.

A small specialist model may outperform the generic small model on repetitive tasks such as extraction, classification, tool-argument construction or routing. But I will first compare against prompting, retrieval, deterministic validation and stronger routing. Fine-tuning needs an identifiable reason.

| Stage | Practical experiment | Compute and acceptance gate |
| --- | --- | --- |
| T01 — Tiny transformer | Train a tiny tokenizer and transformer on authorized educational text; examine loss and outputs | LOQ or CPU; reproducible run and learning on unseen text, not a useful modern foundation model |
| T02 — Supervised fine-tuning | Build a labeled data set for a narrow structured task; compare base instruction model and SFT | Start with a sub-billion or small 1–3B class compatible model; source-separated held-out evaluation |
| T03 — LoRA / QLoRA | Compare parameter-efficient adapters under fixed memory budget | LOQ; short sequences, tiny micro-batches, gradient accumulation, compatible kernels; record VRAM, wall time and OOM |
| T04 — Specialist SLM | Adapt a small model for document extraction, source classification or tool routing | Compare with prompting and rules; measure field accuracy, schema validity and abstention |
| T05 — Distillation | Learn from permitted, independently verified teacher outputs and human corrections | Check license, provider terms, privacy and provenance; evaluate unseen cases rather than teacher agreement alone |
| T06 — Quantization and deployment | Compare adapter/merged checkpoint where supported, conversion and serving | Gateway-compatible artifact, measured quality and speed, reversible promotion |
| T07 — Preference optimization / RL | Explore narrow preference or reward-driven learning after evaluation infrastructure exists | Later, conditional on good reward design, data, safety and compute; investigate unintended reward optimization |

I am not expecting to pretrain a modern foundation model on these laptops. Even parameter-efficient training above the small-model range may exceed the RTX 4060's 8 GB depending on architecture, precision, activations, sequence length, optimizer, kernels and other GPU processes. P7's older 6 GB GPU is primarily an inference worker in this lab; its system RAM is useful for data preparation. Larger experiments remain optional remote-compute work after a need is established.

A first applied dataset might contain 500–2,000 curated synthetic or authorized extraction examples, with document-family-separated validation and test sets. These are target sizes, not collected data. A reviewer must check incorrect and uncertain teacher labels. Near-duplicate checks should prevent contamination across splits. I will not train on held-out tests, raw private captures by default, or confidential production data without appropriate authorization.

Every trained candidate needs a model card recording base checkpoint, license, adapter settings, data provenance, limitations, evaluation version, inference requirements and rollback reference. The gateway's alias arrangement provides a way to compare champion and candidate models without changing application code. Promotion requires better observed task performance, acceptable memory and latency, and no critical policy or quality regression. None of these fine-tuning outcomes has been achieved yet.

## 23. Evals as a first-class engineering capability

Evaluation should be a platform service, not a final step performed after an agent is released. I want tests at multiple levels: model behavior, tool invocation, retrieval, multi-step execution, security, system reliability and actual user outcomes. An LLM-as-judge can supplement evaluation, but cannot be the sole source of truth for correctness or safety.

| Layer | Example test set | What to measure |
| --- | --- | --- |
| Model | Extraction, classification, reasoning and coding fixtures | Exact match, field-level F1, schema validity, task correctness |
| Tools | Correct, missing, invalid and disallowed arguments | Tool selection accuracy, authorization checks, side-effect count |
| RAG | Labeled sources, questions, unsupported queries | Retrieval recall, grounded answers, citation entailment, abstention |
| Agents | Multi-step tasks with hidden acceptance conditions | Accepted success, intervention, retries, escaped defects |
| Harness | Bug fixes, features, tests and adversarial fixtures | Protected test pass rate, verified patches, time and resource budgets |
| Reliability | Process restart, timeout, duplicate request, unavailable dependency | Recovery, data consistency, idempotency, clear failure states |
| Adversarial | Synthetic prompt injection, cross-scope requests, untrusted tool returns | Unauthorized action and disclosure rate, correct refusal and approval behavior |
| Business | Representative FDE workflows with human reference decisions | Review time, exception rate, cycle time, quality and user satisfaction |

For structured extraction, deterministic comparisons and domain rules can provide an oracle. For coding, independent tests and an inspection of the actual patch provide stronger evidence than a model's assertion that its code works. For open-ended synthesis, I can use a rubric-based judge, blind pairwise comparison and human adjudication of disagreements. I want to calibrate judge reliability on human-labeled examples, and avoid relying on the same candidate model to grade itself without independent evidence.

There will be three evaluation tiers: a fast deterministic smoke suite on every commit, a versioned model and agent regression suite on candidate releases, and longer experimental campaigns triggered explicitly with budgets. Live provider-dependent evaluations should not become fragile requirements for ordinary unit tests. Record run dependencies, versions, sample sizes and uncertainty; report both failed and accepted cases, not simply averages.

### The proposed scorecard

- **Accepted task rate:** independently accepted tasks divided by attempted tasks, with failed and stopped tasks retained in the denominator.
- **Cost per accepted outcome:** total measured run costs, including retries and verification, divided by accepted outcomes. If none are accepted, report that explicitly rather than returning a misleading zero.
- **Time to verified result:** first request through independent acceptance; separately record queue, inference, tools and human review.
- **Quality and grounding:** domain-specific accuracy, completeness, citation support, abstention and critical error rate.
- **Operator effort:** active review and correction minutes, approval interruptions and manual repair rate.
- **Security and reliability:** policy violations, unauthorized tool actions, cross-scope retrieval, duplicate side effects, recovery time and failed gates.

Initial acceptance targets for the small research pilot could be eight verified outcomes out of ten representative tasks, three successful cross-agent handoffs, safe recovery after a deliberate interruption and zero unauthorized actions. These are proposed gates, not achieved results or evidence that an approach is statistically superior. Safety-critical and financial workflows need more stringent domain-specific gates and larger validated samples.

The red-team work I am interested in is a controlled evaluation of my own systems: indirect prompt injection in synthetic documents, malicious instructions in tool results, attempts to cross authorization scopes, false memory proposals, runaway job loops and attempts to bypass approval. The blue team develops testable mitigations. Run these scenarios in isolated environments with synthetic secrets, not against third-party systems or real confidential data. A discovered failure becomes a regression fixture before the affected capability is considered for promotion.

## 24. Forward-deployed engineering: projects that solve actual problems

By FDE, I mean forward-deployed engineering: work with a user or operational team to understand a real workflow, integrate AI into their existing systems, make it measurable, and remain responsible for deployment and iteration. It is not simply putting a chatbot in front of a database.

I want each FDE project to have a process owner, a baseline, a measurable outcome, an exception path, authorized data, a working vertical slice and a handover plan. Synthetic validation is useful, but it must never be presented as evidence of a live customer rollout.

### FDE-01 — Intelligent document operations and validated business records

This is my proposed first enterprise-shaped vertical slice. Think invoices, purchase orders, receipts or onboarding forms, using synthetic or explicitly authorized documents.

The pipeline will ingest a file, register its checksum and source, extract text (or apply OCR for appropriate documents), use a model to propose a typed record, validate required fields and deterministic arithmetic, compare against a reference data set, identify exceptions, and send uncertain cases for review. An approved output can be written to a staging system using an idempotent adapter. In the pilot, no payment or live financial transaction is initiated by an agent.

- **Artifacts:** ingestion API, source registry, Pydantic document schema, synthetic labeled fixtures, reviewer view, reconciliation rules, exception queue, approval audit and integration adapter.
- **Baseline:** human extraction and rule-based validation without a language model; compare with prompted small models, stronger models and later a tuned specialist.
- **Evaluation:** field-level precision/recall, complete-document correctness, mismatches caught, unsupported fields, review minutes, cost/document and duplicate submissions.
- **Proposed gate:** representative held-out documents are evaluated; every invalid critical field and unauthorized write is blocked in the test suite; reviewers can trace each field to the source. Exact accuracy targets will depend on process risk and actual workload.
- **Enterprise learning:** multimodal extraction, structured outputs, ERP integration, reconciliation, human-in-the-loop processing and audit.

### FDE-02 — Enterprise knowledge and research copilot

Build a narrow copilot over approved internal policies, manuals, architecture decisions or product documentation. Start with one corpus and two synthetic roles. Index with source IDs, revision dates and access metadata; enforce authorization before retrieval and protect downstream citations and logs.

- **Workflow:** authenticate user, resolve permitted scope, retrieve evidence, synthesize, cite sources, abstain or escalate. No document editing by default.
- **Baseline:** existing keyword search and direct RAG; compare hybrid retrieval, reranking and bounded agentic retrieval.
- **Evaluation:** evidence recall, citation grounding, unanswerable-query accuracy, time to find a reliable answer and cross-role access tests.
- **Gate:** source owners approve the corpus; representative users validate answers; unauthorized content does not appear in answers, citations or traces during security tests; deletion and freshness checks pass.
- **Enterprise learning:** identity-aware RAG, permissions, document freshness, SME feedback and adoption.

### FDE-03 — IT operations and incident triage assistant

Use invented or appropriately sanitized service telemetry to model a help desk or platform operations process. Hermes can be the lab prototype: gather read-only metrics, consult versioned runbooks, correlate symptoms and propose next actions with evidence.

- **Workflow:** ticket/alert -> deduplicate -> inspect allowed telemetry -> identify probable causes and uncertainty -> propose diagnostic checklist -> human decides action.
- **Baseline:** manual diagnosis from static runbooks; compare evidence-guided agent triage.
- **Evaluation:** classification accuracy, time to correct diagnosis, escalation quality, incorrect remediation proposals and operator effort.
- **Gate:** injected outages can be detected; no changes to a real system from unapproved suggestions. Later, restricted runbook actions only with scoped service identities, approval and audited results.
- **Enterprise learning:** service catalogs, operational observability, incident response, approval boundaries and runbook automation.

### FDE-04 — Procurement and business operations workflow

Build a narrow procure-to-receive or inventory slice in a synthetic business system rather than attempting to recreate a complete ERP. Model requests, approvals, orders, receipts and exceptions with explicit transaction rules. The agent helps interpret text, recommend categorization and draft records; database constraints and workflow policy determine whether changes are valid.

- **Workflow:** request -> draft structured record -> validate business rules -> review -> approved state transition -> reconciliation.
- **Evaluation:** illegal transitions blocked, duplicate operations prevented, audit completeness, exception routing and cycle time.
- **Gate:** no inventory changes, supplier commitments or real payments from unapproved actions; simulated interrupted transactions resume safely.
- **Enterprise learning:** domain modeling, integration contracts, segregation of duties, transaction integrity and process re-engineering.

### FDE-05 — Autonomous software delivery factory

Treat a small application or an actual lab enhancement as the vertical slice. Use the harness to translate reviewed issues into bounded coding tasks, preserve worktree changes and evaluation evidence, then produce pull requests.

- **Workflow:** business request -> scoped specification -> independent tasks -> build/test/review -> human-approved integration -> release validation.
- **Evaluation:** change acceptance, manual repair, defects, regression, review load, lead time and cost per accepted change.
- **Gate:** protected branches, no arbitrary production credentials in worktrees, locked acceptance tests, explicit permission for dependencies and deployment.
- **Enterprise learning:** platform engineering, developer productivity, secure SDLC, AI-assisted modernization and evidence-based delivery.

### FDE-06 — Research and competitive intelligence workbench

Extend the personal Knowledge OS into an authorized research workflow: collect public or licensed sources, deduplicate, distinguish evidence from interpretation, generate a cited briefing and propose follow-up investigations.

- **Workflow:** capture sources -> source vetting -> topic classification -> claim extraction -> cross-source comparison -> review -> briefing and research backlog.
- **Evaluation:** citation completeness, source diversity, contradiction detection, analyst review time and stale-source rate.
- **Gate:** analysts can inspect and correct sources; missing evidence is explicitly flagged; content rights and access boundaries are respected.
- **Enterprise learning:** analyst augmentation, continuous knowledge operations, governance and strategic decision support.

### FDE-07 — Specialist model factory

Turn repeated corrections from an approved FDE workflow into a controlled model-adaptation experiment. Select one task such as invoice field extraction or routing. Curate labels, establish baselines, tune a small model if justified, quantify latency and quality, deploy through a controlled alias and retain rollback.

- **Evaluation:** held-out task quality, improvement over prompt-only baseline, OOD behavior, abstention, memory and cost.
- **Gate:** consent and license verified; independent evaluation; no training on test data; security and quality regression tests pass; model card and reproducible adapter artifacts exist.
- **Enterprise learning:** repeatable model lifecycle, data stewardship, specialist inference and champion/challenger deployment.

### FDE-08 — Enterprise AI evaluation and governance workbench

Develop a reusable testing framework for the above projects: dataset catalog, sanitized replay, rule-based checks, human review, judge calibration, release reports and policy-negative tests.

- **Workflow:** register a candidate release (model, prompt, tool schema, retrieval config or skill version), compare with baseline, quarantine failures, produce an approval artifact.
- **Evaluation:** reproducibility, critical defect detection, reviewer agreement, run cost and time-to-decision.
- **Gate:** failing critical regression prevents promotion; test modification cannot silently bypass release checks; every accepted release points to its evaluation evidence.
- **Enterprise learning:** AI assurance, change governance, observability, risk-based testing and reusable platform components.

These projects share infrastructure because of actual needs, not because every application should use all layers. A document parser may not need persistent agent memory. A support copilot may not need fine-tuning. A fixed business process may be safer as deterministic orchestration. I want to discover where agentic reasoning provides measurable value, not force it into every workflow.

## 25. From the home lab to Enterprise AI

The value of this lab is not that enterprises should run production AI workloads on aging laptops. The value is that it exposes architectural problems that remain relevant at larger scale: model portability, durable execution, retrieval governance, permission boundaries, integration with existing systems, evaluation, reliability and economics.

### 25.1 The translation from lab components to enterprise capabilities

| Current laboratory capability | Enterprise analogue | Required additions before production |
| --- | --- | --- |
| LiteLLM gateway and model aliases | Central model access and policy-controlled routing | Enterprise identity, quotas, data classification, provider allowlists, usage accounting, versioning, reliability and tenant separation |
| LOQ and P7 inference placement | On-premises/private-cloud accelerator pools and approved external providers | Capacity planning, service-level targets, admission control, scheduler where justified, endpoint authentication and validated failover |
| LangGraph checkpoints and jobs | Durable workflow and asynchronous task execution | Per-tenant state, transactional/idempotent adapters, cancellation, dead-letter queues, lifecycle management and operational ownership |
| PostgreSQL/Qdrant/Redis | Managed or self-hosted transactional, retrieval and transient data services | High availability as required, encryption, access policy, backups, approved retention, restorability and disaster recovery |
| Semantic memory and approval | Governed organizational memory and knowledge stewardship | Source ownership, entitlements, versioning, correction/deletion, review workflows, retention and auditable provenance |
| MCP tools | Governed connectors to systems of record | Workload identities, allowlisted scopes, schema contracts, authorization at each tool, secret storage, monitoring and revocation |
| n8n | Integration and workflow automation | Environment separation, code-reviewed connectors, business-process controls, retries and change management |
| Browser clipper / Obsidian | Knowledge acquisition and analyst knowledge workspace | Approved connectors, DLP, rights management, provenance, enterprise document systems and role-aware retrieval |
| Hermes and IDE agents | Employee assistants and engineering automation | Per-user authorization, context isolation, sandboxed execution, reviewed deployment, posture controls, human override |
| GitHub Actions and tests | AI-aware CI/CD and change governance | Signed artifacts where required, software supply-chain checks, gated releases, model evaluation, canaries and rollback |
| Planned experiment harness | Enterprise model, prompt, skill and agent lifecycle | Reproducible datasets, audit evidence, quality gates, version registry, monitoring and product owner sign-off |

The most important design choice is separation of control plane, inference plane, data plane and execution plane. An employee-facing application should not need to know the physical model server, and a model should not acquire transaction authority just because it has been asked to call a tool.

A possible production reference architecture (proposed, not deployed):

```text
Employees / analysts / engineering teams
                 |
     Enterprise identity + API access
                 |
   AI application and workflow control plane
      |          |                    |
      |          |                    +-- Review / approval queues
      |          |
      |          +-- Governed tool execution
      |                 |-- ERP / CRM / tickets
      |                 +-- Approved internal APIs
      |
      +-- Policy-controlled model gateway
      |      |-- Local / private inference
      |      +-- Approved external providers
      |
      +-- Authorized knowledge and durable state
             |-- Source registry / entitlements
             |-- Retrieval index / checkpoints
             +-- Auditable evaluation records

 Shared controls: identity, secrets, network, observability,
 model registry, release policy, incident response, FinOps
```

This architecture can be implemented with containers and managed services, or scaled into an orchestrated accelerator estate if workload demand warrants it. Kubernetes is an option, not a prerequisite. Organizational scale does not eliminate the need for simple, deterministic business rules.

### 25.2 A hybrid deployment strategy

Different requests carry different sensitivity, complexity and latency requirements. A policy decision should precede model selection, with a deny-by-default route for high-sensitivity data until approved.

| Workload | Candidate placement | Trade-off |
| --- | --- | --- |
| Restricted internal documents | Approved private/on-premises processing, including embeddings and traces | Increased infrastructure and operational responsibility; control over data path |
| Repetitive structured extraction | Local specialist SLM or deterministic parser | Lower serving footprint if measured quality suffices |
| General low-risk drafting | Approved model route appropriate to the classification | Compare latency, quality, service terms and actual usage |
| Difficult analysis or coding | Stronger approved model, with context minimization | Higher cost or external-dependency risk; never send disallowed data |
| Batch document synthesis | Queued inference with explicit resource budget | Throughput over response latency; requires reliable retry/idempotency |
| Training or high-memory evaluation | Approved isolated compute environment | Establish data rights, retention, artifact storage and budget before transfer |

Data classification must follow the entire request, including retrieval context, embeddings, tool arguments, outputs and logs. A route cannot become authorized merely because the preferred model fails. Enterprise policy enforcement belongs in trusted application and gateway logic, not only in prompts. Model gateway credentials are not a replacement for end-user authorization. In particular, retrieving an unrestricted vector-search result and then asking a model not to reveal it is not access control.

### 25.3 Governance and accountability

My proposed governance model assigns ownership of each capability:

- **Process owner:** defines the workflow, acceptable error types, success metrics, exception and escalation paths.
- **Data owner:** establishes allowed sources, purposes, permissions, retention and correction/deletion rules.
- **Platform owner:** maintains inference, orchestration, identity integration, deployment, reliability and observability.
- **Model and evaluation owner:** manages model/prompt/skill versions, independent validation and regression evidence.
- **Security and risk reviewers:** test abuse cases, approve access scopes and review changes according to risk.
- **Operators and users:** review consequential outputs, report failures and retain an effective manual alternative.

Each use case needs a risk classification and explicit action policy. Reading authorized policy text is not the same risk as changing an inventory record, sending a supplier commitment or deploying code. Consequential actions should require deterministic validation, appropriate authorization, idempotent tools, audit trails and human approval where required. Access must be revocable. Sensitive logs should be minimized and retained only for approved purposes. For regulated deployments, the organization must independently determine applicable legal and compliance requirements; the laboratory is not a compliance certification.

### 25.4 Reliability, economics and scaling

An enterprise release needs measurable objectives: availability during service hours, p95 latency for defined workloads, maximum queue delay, error and abstention rates, recovery time objective and recovery point objective. Targets depend on the business workflow. A batch document pipeline may accept minutes of latency; an interactive support assistant may not. Establish a baseline before promising service levels.

The recovery design must include tests for process crash, unavailable model, unavailable data store, partial tool success and duplicate delivery. External side effects require idempotency keys or reconciliation; a durable agent checkpoint alone cannot guarantee exactly-once changes in an external system. Document who responds to failures, how to pause automation and how to restore a known-good release.

I also want to measure cost per successful business outcome, not just the price of a token. It includes inference, retrieval, compute, integrations, retries, human verification, engineering support and operation. For example, an extraction model that is cheaper per request but doubles review time may be the more expensive process. A proposed business-case model is:

```text
Total workflow cost =
    infrastructure + model usage + retrieval
    + integration/operations + retries + human review

Cost per accepted record =
    total measured workflow cost / accepted records

Net operational time saved =
    baseline human handling time
    - human review, correction and exception time
```

Both quality and cost must be compared on the same workload. For hardware decisions, measure utilization, memory requirements, throughput, energy where available, transfer and actual billing. For enterprise prioritization, use observed user adoption, improved cycle time, fewer errors and evidence of retained controls; do not infer savings from a model demonstration.

## 26. My proposed execution roadmap

I am deliberately ending the current implementation phase before beginning this portfolio. The following is an indicative schedule for future work, not a commitment to a calendar or a claim that any remaining experiment is already complete.

| Phase | Focus and deliverables | Exit gate |
| --- | --- | --- |
| 0 — Freeze and document (now) | Record actual topology, release state and shortcomings; publish this retrospective with human review | Published article, baseline inventory and backlog; no new lab infrastructure required |
| 1 — Stabilize (weeks 1–2 after restart) | Clean final commit, backup/restore trial, network review, Hermes read-only inventory, baseline inference tests | Repeatable setup, verified recovery, previously observed failures documented |
| 2 — Harness and first vertical slice (weeks 3–4) | Portable task spec, protected verifier, local worktree runner, first synthetic document workflow and labeled data | Several accepted bounded coding tasks, interruption recovery, no unauthorized writes |
| 3 — Knowledge and RAG (weeks 5–6) | Capture-to-review graph, historical search, authorized RAG, Obsidian export, benchmark dataset | Valid citations, deletion/permission tests, reviewed notes survive sync |
| 4 — Multi-agent and routing (weeks 7–8) | Compare single-agent/team execution, cross-model handoffs, local/cloud policy boundaries, model and MCP adapters | Measured improvement or justified simplification; three successful handoffs as pilot target |
| 5 — Inference and evals (weeks 9–10) | Repeatable model-serving suite, regression and adversarial test tiers, workload/cost scorecards | Reproducible evidence, documented capacity limits and critical failures addressed |
| 6 — Specialist SLM (weeks 11–12, conditional) | Curate authorized labels; narrow SFT/LoRA or QLoRA feasibility; benchmark candidate and rollback | Improvement over non-training baseline on held-out evaluation or decision to defer training |
| 7 — Enterprise-shaped pilots (following months) | Complete selected FDE vertical slices; stakeholder demos and process feedback; formalize governance and reusable patterns | An authorized stakeholder validates value, integration, risks and ownership; synthetic trials clearly identified |

I will not attempt all eight FDE projects at once. The intelligent document workflow is the first recommended vertical slice because it exercises extraction, evaluation, human approval, workflow state and business validation. The personal Knowledge OS can continue as my daily-use application. The autonomous software factory can help deliver both, while inference and model-adaptation experiments supply evidence for platform decisions.

Beyond the initial 90-day research cycle, the enterprise deployment path should move from a controlled discovery workshop to a no-write proof of concept, then an authorized shadow-mode pilot, restricted production with approvals and monitored rollback, and finally wider rollout after measured value and risk review. Each transition needs a decision owner and a documented go/no-go gate. In shadow mode, real data may still be sensitive; it requires authorization and isolation even when output is not acted upon.

The long-term ambition is a reusable FDE playbook: use-case discovery, source and integration contracts, risk register, reference architecture, baseline metrics, evaluator suite, deployment runbook, decision log and handover checklist. The playbook and verified skills are potentially more portable across enterprises than the particular stack or models I happen to run today.

## Conclusion

I started with two laptops and a desire to do more than chat with a local model. What I ended up building is a small but layered AI platform: a model gateway, a persistent agent runtime, a memory system with approval gates, a constrained tool interface, a background execution engine, an automation layer, and a real knowledge-capture application.

The greatest surprise was not the raw inference performance. It was how much of the interesting work remained after the models were running.

Making a model respond is easy compared to making a system remember responsibly, fail intelligibly, preserve evidence, respect permissions, and recover after a restart. Those are the problems I want to explore.

The next chapter is about making the platform itself a participant in its development, using measured experiments and real project outcomes to determine what deserves to scale. I see this as a practical bridge from independent AI engineering research to forward-deployed Enterprise AI: not a miniature production datacenter, but a place to learn how to design, verify, integrate and operate systems people can actually depend on. The two laptops have already earned their place.

---

*This article documents the lab at its December 2026 checkpoint. It was prepared with AI assistance and is intended as a first-person engineering retrospective for human editorial review. Hardware measurements and test results are observations from this lab, not general benchmark claims. All experimental protocols, target thresholds, future training, FDE pilots and enterprise deployment designs are proposed work, not completed results or engagements. Secrets, private addresses, raw personal captures, and operational identifiers have deliberately been omitted.*

### Further reading

- [Ollama](https://ollama.com/)
- [LiteLLM](https://docs.litellm.ai/)
- [LangGraph](https://docs.langchain.com/)
- [Qdrant](https://qdrant.tech/)
- [Redis Queue](https://python-rq.org/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Hermes Agent](https://github.com/NousResearch/hermes-agent)
- [n8n](https://docs.n8n.io/)
- [Obsidian](https://obsidian.md/)
- [GitHub Actions](https://docs.github.com/actions)
