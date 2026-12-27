---
layout: post
title: "From Two Laptops to a Three-Node Hybrid AI Lab: Building an Evaluation Workbench"
date: 2026-12-28 00:00:00 +0530
author: "Prasenjit Gupta"
categories: [agentic-ai, engineering]
tags: [local-llm, ollama, litellm, oracle-cloud, hermes, langgraph, obsidian, evaluations, inference, agentic-rag, enterprise-ai]
description: "Extending a local AI engineering lab with an ARM cloud node, scoped inference, a browser workbench and reproducible evaluations."
---

Two days ago, I wrote about [building a personal AI platform from two laptops]({{ site.baseurl }}{% post_url 2026-12-26-building-a-two-laptop-local-ai-lab %}). The goal was not merely to get a chatbot running locally. It was to create an environment where I could study inference, agent orchestration, memory, tool calling and eventually dependable AI applications on infrastructure I understand.

The next iteration forced me to rethink what constitutes progress. A chatbot can produce a convincing answer without invoking a tool. A gateway can list a model without proving that the model can complete a real request. A research agent can return plausible links without checking the underlying sources. Even a dashboard with green health indicators does not prove that a distributed workload will work.

I wanted my lab to make such distinctions observable. This update describes how I extended it to three compute nodes, introduced an explicit inference policy, built a browser-based engineering workbench and ran a first three-node comparative experiment. I also describe what remains unproven.

## 1. From machines to execution targets

My starting point remains the two laptops: a newer mobile GPU workstation and an older high-memory worker. The third node is an existing Oracle Cloud Infrastructure (OCI) ARM64 VM. I recovered SSH access without reinstalling the machine or losing its existing services and added it as another inference destination.

| Node | Architecture | Logical CPUs | Usable system RAM | GPU | Role |
| --- | --- | ---: | ---: | --- | --- |
| LOQ | x86-64 | 16 | 22.7 GiB | RTX 4060 laptop, 8 GiB VRAM | Control plane and interactive inference |
| P7 | x86-64 | 8 | 60.5 GiB | GTX 970M, 6 GiB VRAM | Secondary inference and durable data services |
| OCI | ARM64 | 4 | 23.4 GiB | No GPU detected | CPU inference and experimentation |

The inventory adds up to 28 logical CPUs and approximately 106.6 GiB of usable system memory. But adding numbers does not create a shared-memory system. Each model runs in the memory available to its execution target. The GPU memory is not pooled, and the OCI VM does not magically accelerate a local GPU model.

The heterogeneity is useful precisely because it is real: different processor architectures, model sizes, power and memory constraints, network paths and operational failure modes. It gives me a small platform on which to investigate the decisions a much larger inference team would face.

## 2. Architecture: the gateway is the stable contract

```text
                 Browser workbench / Hermes / agent runtime
                                  |
                         Scoped model requests
                                  |
                        LiteLLM inference gateway
                       /          |           \
              local Ollama    LAN worker     SSH tunnel
                LOQ GPU         P7 GPU        OCI CPU
                                  |
                        Persistent lab data services

          Explicit separate route --> external free model API
```

This is a logical view, not a physical network diagram. The gateway runs on the local control plane; each inference backend is independently reachable. LangGraph, Hermes, n8n and the knowledge workflows already sit around that core. The browser workbench uses scoped model credentials instead of provider secrets or an administrative gateway key.

The architectural decision is to expose stable aliases to clients. A client asks for `local-fast` or `oci-general`, rather than embedding backend addresses and credentials into every application. Configuration can evolve independently of a task's code.

| Route | Examples | Policy |
| --- | --- | --- |
| Local | local-fast, local-general, local-coder, local-reasoning | Local-only inference |
| Worker | worker-fast, worker-general | Local network inference |
| Private cloud VM | oci-fast, oci-general | Off-LAN; separate consent |
| External | cloud-free | Public or synthetic data only; separate consent |
| Embeddings | local-embedding, OCI embedding aliases | Separate embedding contracts and indexes |

These are configured aliases, not interchangeable guarantees of capability. An alias indicates the intended route; proving which backend actually completed a request requires trace evidence, particularly if caching or fallback is configured.

## 3. Adding OCI without opening an inference service to the internet

The VM already had Ollama, PostgreSQL, Neo4j and other experimental services. I did not need to rebuild it. I recovered authenticated SSH access, discovered the existing services and models, then verified the native Ollama endpoint. A local SSH port forward carries inference traffic from the control plane to the VM's loopback endpoint.

The tunnel is managed by a user-level service. It was enabled and observed operational, and the gateway container could reach the forwarded endpoint. I deliberately kept the inference endpoint off the public network rather than exposing an unauthenticated Ollama listener.

There is an operational caveat: the current tunnel relies on the local SSH agent. It worked in my active user session, but a cold boot before the key is unlocked has not been verified. Monitoring tunnel liveness and testing reboot recovery are part of the next phase.

This also illustrates why I separate model availability from host availability. SSH may be healthy while Ollama is stopped; the tunnel may be alive while a model cannot fit in memory; model discovery may succeed while generation times out.

## 4. Establishing a basic OCI baseline

Before wiring the VM into the workbench I ran bounded, synthetic tests against its native model endpoint.

| Test | Observation |
| --- | --- |
| Qwen3.5 4B generation | 13.31 s elapsed, including 6.127 s model load |
| Generation | 65 output tokens, 11.04 tokens/s reported by backend |
| Nomic embedding | 3 vectors, 768 dimensions each, 0.54 s |
| EmbeddingGemma | 3 vectors, 768 dimensions each, 1.79 s |

At the time of discovery, the VM had roughly 21 GiB of available memory; after the model benchmark about 14 GiB remained available. It was running CPU-only inference. The observations are enough to justify incorporating the VM as an additional target, not enough to establish a production capacity limit.

A useful lesson from embeddings: two models returning 768-dimensional vectors do not necessarily use compatible vector spaces. Mixing them in one index merely because their dimensions match would undermine retrieval semantics. I intend to evaluate each embedding model against its own index and retrieval dataset.

## 5. Tool calling is a contract, not an appearance

The earliest Telegram conversations were a revealing failure. Hermes would return text such as a JSON-shaped tool invocation and then claim that a web search was still running. The gateway status showed no active agent. Later the model returned course suggestions with placeholder links.

A JSON-shaped string in the assistant's visible message is not a structured tool call. For reliable agent execution I need evidence that the gateway returned a tool call, the harness validated and executed it, the result was delivered back to the model, and the final answer reflected that result.

The first bounded test compared three local model aliases:

| Model alias | Structured calls observed | Duration |
| --- | ---: | ---: |
| local-coder | 0 | 2.76 s |
| local-general | 1 | 14.06 s |
| local-fast | 1 | 14.70 s |

These were individual observations, not enough to rank tool reliability. They did, however, help explain why the coding model was not automatically the best model for a general-purpose tool-using agent.

I later tested the external free route with a synthetic function. It returned one valid structured call in 4.73 seconds with the expected argument, then consumed a synthetic tool result and reported the correct status. This established the basic protocol round trip for that request; it did not prove the quality of every downstream tool or every model behind the free route.

A later research session in the Hermes CLI showed an actual web-search invocation and a final response. That was a meaningful improvement over plain JSON output, though it still did not independently validate every source claim.

## 6. The invisible-token problem

Another failure looked like a Telegram truncation issue. The gateway returned an empty visible answer even when a larger output budget was requested. Diagnostics isolated a more fundamental problem: a thinking model was exhausting its completion allowance before producing the user-facing response.

I tested the same short prompt with different reasoning controls.

| Request | Finish | Visible characters | Reasoning characters | Elapsed |
| --- | --- | ---: | ---: | ---: |
| LiteLLM default, 256 tokens | length | 0 | 1000 | 10.33 s |
| Native Ollama, thinking disabled | stop | 751 | 0 | 5.80 s |
| LiteLLM, reasoning effort none | stop | 717 | 0 | 5.06 s |
| LiteLLM, explicit think false | stop | 754 | 0 | 5.85 s |

These results were specific to the installed model and gateway configuration. They are not a general recommendation to disable reasoning. For straightforward classification, short summaries or simple tool calls, a bounded non-thinking route can be appropriate. For more complex reasoning, I should preserve the ability to choose a reasoning-capable model with a sufficient budget and measure both useful output and internal token consumption.

The engineering implication: a harness must distinguish completion length, actual visible content, reasoning usage, timeout and tool-call completion rather than treating every HTTP success as a usable answer.

## 7. Identity and access are part of the platform

I separated the gateway administrator credential from application credentials. The local-only key listed exactly the expected six local chat aliases, while a hybrid key also listed the configured free external alias in that test. A direct attempt to use the local-only key for the external route returned HTTP 403.

The Studio's later design separates three modes: local, private-hybrid OCI and free external. OCI is not a local network destination even though I manage the VM. External inference is a different trust boundary again. Neither should be reached implicitly from a local-only chat.

I also set the gateway configuration to disable environment-credential UI login after establishing a regular administrative account, and verified the configuration was mounted with the boolean value enabled. The master-key API still worked. Verifying denial of the old login path independently is a separate security acceptance test.

This is an engineering direction, not a claim of production security certification. In particular, node-specific UI gates do not replace gateway-side policy, provider fallback configuration, network controls, secret rotation or audited end-to-end authorization.

## 8. Why build a Studio instead of relying on terminals?

As the lab grew, the command line became an obstacle. I was switching among terminal sessions, model gateway dashboards, messaging clients, logs, Obsidian, and different machines just to run a simple experiment.

The first Studio assembled an overview, model chat, diary, knowledge approvals and job status in a single browser interface. The next version separated inference policies and displayed response metrics. Version 3.0 introduced a three-node infrastructure dashboard and a model catalogue. Version 3.1 added independent inference slots and a parallel evaluation workbench.

The infrastructure view reports logical CPU counts, load, memory, disk, GPU information where present and Ollama model inventory. The catalogue is capability-oriented, showing the model routes available under each credential scope. The model chat labels whether the selected route is local, private hybrid or external, and explicitly distinguishes direct model inference from tool-enabled agent execution.

I kept the prototype single-user and locally bound. It is not an unrestricted remote command console.

## 9. Independent inference slots

I initially encountered a browser warning that a model request was already running even when I switched from a local GPU model to an OCI model. The workbench was effectively serializing operations across different machines.

Version 3.1 introduces one in-flight request slot per execution target: LOQ, P7, OCI and External. Aliases on the same target share that slot. Different targets can make progress independently. The workbench displays busy or idle state and recent outcome metadata, without exposing prompt bodies in that status view.

There are important limits. The admission control is local to the Studio process, not a global gateway scheduler. Other applications can still send requests to the same machine. The current version has no durable inference queue, upstream cancellation or restart recovery for in-flight UI requests. Gateway cache or fallback semantics are administered separately.

This is a small first step toward resource-aware scheduling, and I can evaluate it before introducing a more complicated control plane.

## 10. EVAL-007: one prompt, three targets

The first comparative experiment used this synthetic prompt:

> Our AI lab has three independent execution nodes: a primary GPU workstation, a secondary GPU worker and an ARM64 cloud VM. Explain how request-level model routing differs from splitting one neural network across multiple machines. Use five short sentences.

I chose one chat alias per node, explicitly approved sending this synthetic prompt to OCI and left external inference disabled. The interface submitted independent calls and displayed each completion separately.

| Target | Alias | Gateway latency | Input tokens | Output tokens | Total tokens | Finish |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| LOQ | local-fast | 5.66 s | 91 | 115 | 206 | stop |
| P7 | worker-fast | 6.87 s | 89 | 330 | 419 | stop |
| OCI | oci-fast | 15.05 s | 98 | 102 | 200 | stop |

All three cards reported completion, with 825 total reported tokens (547 output). Cost was not reported for these calls, so I do not convert the absence of a cost metric into zero cost.

LOQ gave the lowest observed latency and a compact explanation of the difference between routing and distributed model execution. P7 produced a much longer response, including generalizations about performance that would need qualification. OCI highlighted the coordination overhead when splitting a large model across machines.

The experiment was saved through Studio directly to a reviewed Markdown diary note under EVAL-007. This was the milestone I wanted: I could run a controlled prompt against three targets from a browser, inspect the outputs and preserve the evidence without manually copying terminal logs.

This is a smoke test, not a fair benchmark of the machines. The models have different architectures and parameter counts, tokenizers and response lengths. I did not control warm versus cold state, run repeated trials or capture a batch wall-clock baseline. I cannot infer total throughput or a parallel speedup from these individual latencies.

## 11. Routing versus model parallelism

Request-level routing selects an execution target for a complete inference request. It can distribute independent workloads across heterogeneous nodes that each host a suitable model. Model parallelism partitions a single model's execution across multiple devices, introducing coordination, communication and potentially synchronization costs.

My lab currently demonstrates the former. It is not a distributed tensor-parallel or pipeline-parallel inference engine. This distinction makes the architecture easier to operate and lets me evaluate scheduling, privacy policies and reliability without claiming that I have combined three small machines into one large GPU.

An interesting future experiment is to run independent subtasks on different nodes, then combine their evidence through a controlled agent harness. That is orchestration across models, not necessarily model parallelism.

## 12. Engineering diary as an evidence store

I am treating my Obsidian vault as an engineering diary rather than an unfiltered agent memory dump. Experiments have IDs, prompts, metrics, observations, limitations and next actions. A note is not automatically authoritative knowledge.

The desired lifecycle is:

```text
Experiment -> recorded evidence -> human review
           -> approved knowledge -> retrieval test
```

The lab has already demonstrated retrieval of a previously approved diagnostic finding. The next challenge is to supply an authoritative platform description to agents, including provenance and freshness, rather than asking a small model to guess the architecture from conversation history.

It is important that the diary remain useful to a human even if the agent framework changes. Markdown, linked files, explicit dates and review states are intentionally mundane choices with long-term value.

## 13. Reproducibility and configuration checkpoints

A lab becomes difficult to trust if changes accumulate only in live files, local service definitions and browser interactions. I want checkpoints that separate reviewed configuration from mutable runtime state.

My intended process is to preserve a private local snapshot and the existing Git staging state, record the deployed Studio source and selected service configuration, create a reviewable checkpoint branch, and retain logs separately. Credentials, private keys, personal diary content and raw logs are not intended for publication. A configuration checkpoint is not a database backup or a full disaster-recovery test.

For the public blog, only the architectural narrative and deliberately synthetic observations belong in the article. Private host details, keys, tokens and infrastructure access instructions are not needed to communicate the engineering lessons.

## 14. What comes next: experiments first, capabilities second

| Experiment | Question | Evidence of success |
| --- | --- | --- |
| EVAL-008 | Can the agent retrieve actual lab context? | Correct claims with references to approved sources |
| EVAL-009 | Which routes reliably support structured tools? | Valid calls, actual execution and result-informed answers |
| EVAL-010 | How much does model loading affect latency? | Repeated cold/warm measurements, distributions |
| EVAL-011 | What context and output limits are practical? | Measured truncation and visible answer success |
| EVAL-012 | Which embeddings retrieve useful knowledge? | Separate indexes, held-out retrieval queries and relevance scores |
| EVAL-013 | Can an agentic RAG loop verify its sources? | Retrieved evidence, citations, refusal on insufficient evidence |
| EVAL-014 | How does independent scheduling behave under load? | Queueing, rejection, timeout and recovery observations |
| EVAL-015 | When is an external model worth using? | Comparative quality and latency under explicit data policy |

I want to add a browser-based agent and knowledge workbench only after validating the runtime's actual API contracts. It should expose tool traces, background jobs, source evidence, approved memory and reproducible evaluation history. No simulated tool invocation should masquerade as an executed action.

Beyond that, the lab is a platform for learning harness engineering, fine-tuning specialist small models, long-running coding agents, and forward-deployed engineering. I want to understand not only whether a model can solve a task, but whether the surrounding system can validate the input, enforce boundaries, recover from failure and show why its output is trustworthy.

## 15. What this means for enterprise AI engineering

The small lab does not resemble enterprise hardware, but the engineering problems are transferable:

- model access behind a stable contract;
- identity-scoped access to inference;
- distinct trust boundaries for local and external computation;
- explicit evidence for tool execution;
- versioned configuration and operational recovery;
- prompt, model and evaluation observability;
- reviewed knowledge with provenance;
- clear separation between successful demonstrations and measured reliability.

The greatest benefit of building the system myself is not that I can run another language model. It is that I have to confront the difference between a convincing demo and an engineering system whose behavior can be inspected.

The three-node milestone is a result worth recording. The next phase is to make the agents and knowledge workflows as observable and testable as the inference layer has begun to become.
