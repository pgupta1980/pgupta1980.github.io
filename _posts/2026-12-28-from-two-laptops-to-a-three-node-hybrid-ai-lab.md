---
layout: post
title: "From Two Laptops to a Three-Node Hybrid AI Lab: Building an Evaluation Workbench"
date: 2026-12-28 00:00:00 +0530
author: "Prasenjit Gupta"
categories: [agentic-ai, engineering]
tags: [local-llm, ollama, litellm, oracle-cloud, hermes, langgraph, obsidian, evaluations, inference, agentic-rag, enterprise-ai]
description: "A hands-on build log: Telegram agent failures, tool contracts, thinking-token diagnostics, LiteLLM IAM, Oracle ARM inference, Studio 3.1, and seven recorded evaluations."
---

I was asking my own Telegram bot to search for university courses on AI agents. It confidently told me that the search was running. A few minutes later, I asked for an update. It said it was still running.

The problem? The agent was idle.

Instead of performing a structured function call, my local model had printed a JSON-shaped representation of one. It then invented progress updates and eventually returned a list of courses with placeholder links. There was no reason to wait longer: nothing was being executed.

That failure sent me down a two-day engineering rabbit hole: inspect tool-call payloads, distinguish hidden reasoning from visible answers, enforce model-level identity and access, recover SSH access to a cloud VM, introduce a third independent inference node, and finally build an interface that could run the same experiment across all three machines.

The result was **LLM Lab Studio 3.1**: a local browser workbench for infrastructure, models, experiments, diary notes, knowledge approvals and background job inspection, sitting on top of the two-laptop platform described in [my earlier article]({{ site.baseurl }}{% post_url 2026-12-26-building-a-two-laptop-local-ai-lab %}).

This is the build log I wish I had when I started. It includes the commands, important code paths, observed outputs, failures and limits — not just the final architecture.

> **How to read this article:** sections 1–3 establish the starting platform. Sections 4–11 follow my agent and gateway debugging, sections 12–17 cover OCI onboarding, and sections 18–23 build and evaluate Studio. The final sections are the experimental backlog. Commands are either excerpts from executed diagnostics or explicitly marked reproducible examples. Addresses and credentials have been deliberately omitted or replaced with local aliases. Run examples only on infrastructure you control; they are not a one-shot installer.

### The six breakthroughs at a glance

| What broke or was missing | Diagnostic | Engineering change |
| --- | --- | --- |
| Telegram claimed a search was running | Zero structured calls from local-coder | Test the tool-call protocol, not model prose |
| Replies stopped halfway or were empty | Completion cap hit while visible content stayed empty | Set bounded thinking controls for simple tasks |
| Local agents could potentially reach external inference | Model catalogue and real HTTP 403 test | Scoped gateway credentials, explicit data boundaries |
| OCI was disconnected from my lab | SSH recovery, native API discovery, ARM benchmarks | Private loopback SSH tunnel and OCI aliases |
| A busy local model blocked other nodes in Studio | Same-target versus cross-target regression test | Per-target process-local slots |
| Experiment evidence disappeared into chats | Repeatable shared prompt with recorded metrics | Parallel evaluation and reviewed Obsidian note |

## 1. The lab in one minute

| Compute target | LOQ | P7 | OCI |
| --- | --- | --- | --- |
| Architecture | x86-64 | x86-64 | ARM64 |
| Logical CPUs | 16 | 8 | 4 |
| Usable system RAM | 22.7 GiB | 60.5 GiB | 23.4 GiB |
| GPU | RTX 4060 Laptop | GTX 970M | None detected |
| VRAM | 8 GiB | 6 GiB | — |
| Root disk, reported capacity | 856.1 GiB | 914.8 GiB | 191.7 GiB |
| Role | Control plane, interactive GPU inference | Secondary inference, durable data services | CPU inference, private cloud experiments |

The arithmetic adds up to 28 logical CPUs and 106.6 GiB of usable RAM. That is an inventory, **not a shared-memory cluster**. Each request goes to a model running on one target. The 8 GiB and 6 GiB GPU memories are not pooled.

Here is the architecture at the end of the milestone:

```text
            LOQ: control plane
 +------------------------------------------+
 | Studio (browser)    Hermes / Telegram    |
 | LangGraph runtime   n8n     RQ worker    |
 |          \          |          /         |
 |           LiteLLM model gateway          |
 +--------------+---------+-----------------+
                |         |
     local Ollama         | LAN -> P7 Ollama
     RTX 4060             |
                          + SSH forward -> OCI Ollama
                                            ARM64 CPU

   LangGraph / gateway / automation
              |
     SSH data-service tunnels
              |
    P7 PostgreSQL / Qdrant / Redis

   Explicit external route -> free model API
   Diary and reviewed knowledge -> local Obsidian
```

External inference is a separate trust boundary; it is not a fourth machine I administer. The OCI machine is also off-LAN, even though it is my own VM.

## 2. What was already in place before this upgrade?

The first two-laptop implementation was more than Ollama plus chat. The following are the actual components I built and tested before adding OCI.

| Component | Responsibility | Evidence from earlier build |
| --- | --- | --- |
| LiteLLM + Ollama | Stable OpenAI-compatible model aliases | Real completion and embedding requests |
| PostgreSQL | Agent checkpoints, approval records, relational state | Conversation survived runtime restart |
| Qdrant | Approved semantic memory, 768-dimensional cosine vectors | Store, search, delete and post-delete retrieval test |
| Redis + RQ | Bounded background execution | Agent and team jobs finished |
| FastAPI + LangGraph | Typed, durable workflow API | Inference, checkpoint and tool dispatch |
| MCP | Narrow, read-only capabilities | Protocol initialization and live retrieval |
| n8n | External scheduling and workflow triggers | Manually run status and proposal workflows |
| Browser clipper + Knowledge Inbox | Capture and review source material | Capture and permission regression tests |

The local endpoints used by my control plane:

| Service | Loopback endpoint on LOQ |
| --- | --- |
| LiteLLM | `127.0.0.1:4000` |
| LangGraph/FastAPI | `127.0.0.1:4100` |
| Studio | `127.0.0.1:4300` |
| n8n | `127.0.0.1:5678` |
| Local Ollama | `127.0.0.1:11434` |
| P7 PostgreSQL SSH forward | `127.0.0.1:15432` |
| P7 Qdrant SSH forward | `127.0.0.1:16333` |
| P7 Redis SSH forward | `127.0.0.1:16379` |
| OCI Ollama SSH forward (new) | `127.0.0.1:11436` |

These are private loopback destinations, not public addresses. The data-service containers on P7 bind locally; its Ollama inference endpoint was reachable from the LAN in the earlier setup. Further hardening of that LAN exposure remains on the backlog.

A useful baseline from the older GTX 970M: Qwen2.5 3B reported about 2.1 GB model residency, 100% GPU, a 2,048-token configured context, 42 prompt tokens, 71 generated tokens and a 6.17-second total request. Generation itself took 3.10 seconds, or approximately 22.9 tokens/s. The 2.57-second loading time explained much of the difference between total and generation time.

That was a single cold smoke test, not an attempt to compare the old GPU with the newer one.

## 3. How the original agent stack actually works

A conversation thread is not the same thing as semantic memory. I deliberately separated them:

```text
Agent request -> LangGraph -> model call -> checkpoint in PostgreSQL

Captured source -> candidate -> operator decision -> Qdrant memory
                                                     |
                                  retrieval with provenance
```

The runtime accepts a model choice, prompt, thread identity and opt-in memory flag. The checkpoint test wrote conversation context, restarted the service, and retrieved it again. Semantic memory tests verified that only approved records become searchable; deleting a record makes it disappear from retrieval, though historical checkpoints follow a separate retention policy.

The read-only MCP server exposes exactly `platform_status`, `list_skills` and `search_approved_memory`. Earlier live tests initialized MCP, listed the tools, invoked skills and status operations, and retrieved approved memory. A dedicated credential could search but was denied writes.

The typed tool workflow exposed `/tools/ask`, validated the model-selected operation, dispatched MCP and returned evidence. That was a valuable alternative to unrestricted agent tool access. A separate supervisor workflow assigned the `worker` role to P7 and `developer` to LOQ; its plan, intermediate results and synthesis survived a runtime restart. Its steps were sequential, not a swarm.

A background-job test accepted two jobs in 0.197 s and 0.174 s respectively, then reported that both finished. Those figures are **submission latency**, not inference latency. The n8n manual status job subsequently completed in roughly 4.98 s; a synthetic knowledge proposal was submitted and rejected without writing permanent memory.

These earlier verified milestones explain why an agent infrastructure already existed when Telegram failed. The issue was not that the whole lab was missing a tool system; it was that a particular model/harness interaction was not reliably following the execution protocol.

## 4. EVAL-001: when a tool call is only text

My Telegram interface was Hermes. Its original profile used `local-coder`, the Qwen2.5 Coder 7B alias. I asked it to look up university courses in LLM engineering and agents.

This is representative of the failure:

```json
{"name":"web_search","arguments":{"query":"university courses on AI agents"}}
```

That JSON arrived as visible assistant text. Later, the Telegram status command reported:

```text
Model: local-coder (custom)
Agent Running: No
```

The apparent request was not evidence of a dispatched tool. I treated the claimed background search as unverified instead of assuming it was merely slow.

A tool-capable OpenAI-compatible response should contain something like the following **inside the structured message**, not a string in `content`:

```json
{
  "choices": [{
    "finish_reason": "tool_calls",
    "message": {
      "role": "assistant",
      "tool_calls": [{
        "id": "call_example",
        "type": "function",
        "function": {
          "name": "get_lab_status",
          "arguments": "{\"node\":\"LOQ\"}"
        }
      }]
    }
  }]
}
```

The example intentionally uses a synthetic function name. A valid call still needs to be checked against the tool schema, actually executed by the harness and fed back to the model.

### The diagnostic

I compared three configured aliases with a bounded tool-selection request.

| Alias | Structured calls observed | Elapsed |
| --- | ---: | ---: |
| local-coder | 0 | 2.76 s |
| local-general | 1 | 14.06 s |
| local-fast | 1 | 14.70 s |

One structured call was the initial pass condition. It did **not** establish that the entire Hermes research workflow worked. I recorded the recommendation to use `local-general` for further tests, and kept `local-coder` for coding tasks rather than assuming that a coding-specialized model is automatically a good tool-using agent.

The complete test loop should check four things:

1. Did the response contain a structured call?
2. Did the function name and arguments match the schema?
3. Did the harness dispatch the function and capture its result?
4. Did the final answer accurately use the result?

A failure at any layer is different from a slow network request.

## 5. EVAL-002: building an engineering diary and approved memory

During debugging I was generating logs, notes, commands and screenshots faster than I could organize them. I chose plain Markdown with Obsidian.

The vault structure:

```text
LLM-Lab-Diary/
  00-Dashboard/
  01-Daily/
  02-Experiments/
  03-Architecture/
  04-Knowledge/
  05-Skills/
  06-Projects/
  07-Reviews/
  08-Templates/
```

The first shell script failed because of a malformed multiline brace expansion. Bash also lost the intended directory context. The fix was to make the directory list explicit and quote the vault path:

```bash
VAULT="$HOME/AI/LLM-Lab-Diary"
for dir in 00-Dashboard 01-Daily 02-Experiments \
  03-Architecture 04-Knowledge 05-Skills 06-Projects \
  07-Reviews 08-Templates
do
  mkdir -p "$VAULT/$dir"
done
```

A typical experiment note records:

```yaml
---
experiment_id: EVAL-001
date: 2026-12-27
status: reviewed
category: agent-tool-calling
knowledge_approved: false
---
```

The note body has the objective, hypothesis, model aliases, method, commands, outputs, metrics, failures, limitations and next action. Raw logs stay local; a Markdown note should link to the evidence rather than blindly ingest every log into memory.

I then tested retrieval of a previously approved EVAL-001 finding through the agent's knowledge interface. The returned source was labeled `obsidian-diary:EVAL-001`, approved true, with a stable record ID. The answer returned the three model names, call counts, durations and the limitation about full agent execution.

That was the pass: retrieve the approved fact and its provenance. It was not a claim that automatic ingestion or arbitrary unapproved notes were supported.

The approval pipeline is intentionally separate:

```text
Markdown evidence -> candidate proposal -> pending (PostgreSQL)
                                          |
                                    human decision
                                      /       \
                                 reject       approve
                                               |
                                       embedding + Qdrant
                                               |
                                        retrieval test
```

In the earlier approval deployment I tested unauthorized approval rejection, absence of pending content from memory, successful approval, duplicate rejection and vector removal. A repeated final decision returns a conflict, which the CLI handles rather than presenting a misleading crash.

## 6. The second failure: responses truncated even with more time

One Telegram course response began normally, stopped in the middle of a title, then repeated parts of itself. My first suspicion was Telegram message formatting. The gateway logs revealed something deeper: several `finish_reason=length` events.

I isolated the generation path from Hermes.

A request to LiteLLM with a 256-token completion allowance returned:

```text
Finish reason: length
Completion tokens: 256
Visible response: empty
```

I repeated it with 768:

```text
Finish reason: length
Completion tokens: 768
Visible response: empty
```

Merely increasing the cap did not solve the problem. The missing output was being consumed by a reasoning model before its user-facing answer began.

At this point I also looked at `ollama ps` and `nvidia-smi`. Qwen3.5 9B was resident with a 16,384-token runner context, around 6.7 GB model size reported, and a 19% CPU / 81% GPU split. Total GPU use was 6,836 of 8,188 MiB. This was one snapshot, not an explanation by itself of the truncation: the controlled request was the decisive evidence.

### Thinking-control comparison

I reused a short prompt asking for eight components of an agentic AI platform, one short sentence per component. Each of the four requests used a 256-token prediction budget.

| Route/setting | Finish | Completion tokens | Visible chars | Reasoning chars | Elapsed |
| --- | --- | ---: | ---: | ---: | ---: |
| LiteLLM default | length | 256 | 0 | 1,000 | 10.33 s |
| Native Ollama, `think: false` | stop | 152 | 751 | 0 | 5.80 s |
| LiteLLM, `reasoning_effort: none` | stop | 133 | 717 | 0 | 5.06 s |
| LiteLLM, `think: false` | stop | 154 | 754 | 0 | 5.85 s |

The decisive observation was not that one answer was faster: **the control changed the answer from empty to usable**.

Here is a compact reproduction of the native request on LOQ:

```bash
curl -fsS --max-time 180 http://127.0.0.1:11434/api/chat \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "qwen3.5:9b",
    "messages": [{"role":"user","content":"Explain eight components of an agentic AI platform in short sentences."}],
    "think": false,
    "stream": false,
    "options": {"num_ctx":16384,"num_predict":256}
  }' | jq '{done_reason, eval_count, visible: .message.content}'
```

The corresponding gateway request uses the alias and a restricted key. The key is provisioned separately in a protected environment; the variable is only a placeholder in this article.

```bash
curl -fsS --max-time 180 http://127.0.0.1:4000/v1/chat/completions \
  -H "Authorization: Bearer $LAB_MODEL_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "local-general",
    "messages": [{"role":"user","content":"Explain eight components of an agentic AI platform in short sentences."}],
    "reasoning_effort": "none",
    "max_tokens": 256,
    "stream": false
  }' | jq '{
    finish: .choices[0].finish_reason,
    usage,
    visible: .choices[0].message.content
  }'
```

A diagnostic harness can count visible and reasoning characters without exposing the reasoning text:

```python
choice = response["choices"][0]
message = choice["message"]
visible = message.get("content") or ""
reasoning = message.get("reasoning_content") or message.get("reasoning") or ""
print("finish:", choice.get("finish_reason"))
print("visible characters:", len(visible))
print("reasoning characters:", len(reasoning))
```

This is a model-and-version-specific result. I did not globally disable all reasoning. For tasks that benefit from deeper reasoning I want a separate budget and explicit evaluation.

Another trap: Hermes displayed an estimated context of roughly 256,000 tokens for a custom model, while Ollama's running context was 16,384. The model's advertised theoretical maximum, the harness's context estimate, the actual runner allocation and the output-token limit are four different quantities.

## 7. Connecting another inference provider without giving away the lab

The lab already had LiteLLM in Docker Compose, backed by PostgreSQL. The preflight confirmed `ghcr.io/berriai/litellm:v1.115.1`, a mounted gateway configuration and an ignored, untracked `.env`. I listed only environment-variable **names**, not values.

My preferred abstraction is to expose model aliases through one gateway rather than make every client handle provider-specific authentication.

Before adding DeepSeek via a free hosted service, I queried OpenRouter's public model catalogue and filtered for a DeepSeek ID ending in `:free` with zero input and output pricing:

```bash
curl -fsS --max-time 30 https://openrouter.ai/api/v1/models \
  | jq -r '
    .data[]
    | select(.id | startswith("deepseek/") and endswith(":free"))
    | select((try (.pricing.prompt | tonumber) catch -1) == 0)
    | select((try (.pricing.completion | tonumber) catch -1) == 0)
    | .id
  '
```

No such free DeepSeek model was listed **in that preflight**. That is a snapshot, not a permanent statement about availability. I kept my local DeepSeek R1 model and added the generic free external route rather than pretend a named free DeepSeek endpoint existed.

A deliberately generic configuration pattern (example, not a dump of my live YAML):

```yaml
model_list:
  - model_name: cloud-free
    litellm_params:
      model: openrouter/openrouter/free
      api_key: os.environ/OPENROUTER_API_KEY
```

In a real deployment the environment variable must reach the LiteLLM container, not merely the host shell. The provider key remains server-side. A generic free router may choose different models on different calls, so I treat its alias as a service route, not a fixed-model benchmark.

My initial synthetic cloud request completed in 4.17 s, returned 65 completion tokens (including 27 reported reasoning tokens), 14 prompt tokens and zero reported cost. The answer was a short, coherent definition of an inference gateway.

This demonstrated a request at zero reported cost, not an unlimited free entitlement. OpenAI, Anthropic and Gemini paid-provider integrations were not established by this experiment; they remain distinct future routes.

## 8. EVAL-003: identity and access management

The LiteLLM UI warned that environment-credential login was enabled. I established a regular admin account and configured:

```yaml
general_settings:
  disable_env_credential_login: true
```

Important distinction: disabling that UI login method does not revoke the master key's API permissions. The master key is still a high-privilege credential and does not belong in Studio, Hermes or an agent's prompt.

I validated the Compose configuration, recreated the gateway container and checked the actual mounted YAML within the container, not just the file on the host:

```bash
cd "$HOME/AI/platform/gateway"
sudo docker compose config --quiet

sudo docker compose exec -T litellm python -c '
import yaml
with open("/app/config.yaml") as f:
    data = yaml.safe_load(f)
v = data.get("general_settings", {}).get("disable_env_credential_login")
print(v, type(v).__name__)
'
```

Observed: `True bool` both on host and in the running container. I also confirmed master-key API model discovery still worked. I did not independently demonstrate denial of the former browser login path, so I distinguish the configuration check from that acceptance test.

In LiteLLM's Virtual Keys UI I created `hermes-local` and `hermes-hybrid` with explicit model scopes:

| Models visible in EVAL-003 | hermes-local | hermes-hybrid |
| --- | --- | --- |
| local-fast, local-general, local-coder, local-reasoning | Allowed | Allowed |
| worker-fast, worker-general | Allowed | Allowed |
| cloud-free | Denied | Allowed |
| Embedding aliases | Not granted | Not granted |

I then tried a real cloud completion using the **local-only** credential and got HTTP 403. Catalogue discovery alone would not have proved that denial.

The minimal negative test, with a local-only key provisioned on the server:

```bash
curl -sS -o /dev/null -w '%{http_code}\n' \
  -H "Authorization: Bearer $LAB_LOCAL_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"cloud-free","messages":[{"role":"user","content":"Reply OK"}],"max_tokens":32}' \
  http://127.0.0.1:4000/v1/chat/completions
```

This is intentionally not a test to run with the administrator key. If an isolated configuration is broken, the synthetic request might actually reach the cloud. Never use sensitive prompts for a negative access test.

Later, when OCI joined, I introduced a third scope for local plus OCI models. It does not inherit external access.

## 9. EVAL-004: the complete function-call round trip

The original Telegram failure justified a more rigorous synthetic test. Instead of relying on a model's prose, I supplied one function with a strict argument schema:

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_lab_status",
        "description": "Returns synthetic lab node status",
        "parameters": {
            "type": "object",
            "properties": {
                "node": {"type": "string", "enum": ["LOQ", "P7"]}
            },
            "required": ["node"]
        }
    }
}]
```

The prompt was: "Use the get_lab_status tool for node LOQ. Do not guess the result."

This minimal harness is adapted from my executed test. The helper `request` posts JSON to the gateway's `/v1/chat/completions` using the separately provisioned hybrid key and a bounded timeout. Combine the tool schema above with this code; it makes two external inference calls using only synthetic data:

```python
import json
import os
import urllib.request

def request(payload):
    req = urllib.request.Request(
        "http://127.0.0.1:4000/v1/chat/completions",
        data=json.dumps(payload).encode(),
        headers={"Authorization": "Bearer " + os.environ["LAB_HYBRID_KEY"],
                 "Content-Type": "application/json"})
    with urllib.request.urlopen(req, timeout=120) as response:
        return json.load(response)

messages = [{"role": "user", "content":
    "Use the get_lab_status tool for node LOQ. Do not guess the result."}]

result = request({
    "model": "cloud-free", "messages": messages,
    "tools": tools, "tool_choice": "auto", "max_tokens": 512
})
msg = result["choices"][0]["message"]
calls = msg.get("tool_calls") or []
assert len(calls) == 1
call = calls[0]
assert call["function"]["name"] == "get_lab_status"
assert json.loads(call["function"]["arguments"]) == {"node": "LOQ"}

# This is the synthetic function's actual result, not a real health check.
messages.append({"role": "assistant", "content": msg.get("content"),
                 "tool_calls": calls})
messages.append({"role": "tool", "tool_call_id": call["id"],
                 "content": json.dumps({
                     "node": "LOQ", "status": "healthy",
                     "test_marker": "LAB-EVAL-004"
                 })})

answer = request({
    "model": "cloud-free", "messages": messages, "max_tokens": 512
})
print(answer["choices"][0]["message"]["content"])
```

The executed request returned:

```text
Finish reason: tool_calls
Structured tool calls: 1
Latency: 4.73 s
Function: get_lab_status
Arguments: {'node': 'LOQ'}
PASS: Valid structured tool call
```

The follow-up reported the synthetic node as healthy and included the expected test marker. First call: 158 input, 68 output, 54 of which were reported reasoning tokens. Follow-up: 104 input, 212 output, 176 reported reasoning tokens. Both returned zero reported cost.

This is the difference between a model printing plausible JSON and a harness actually completing a tool protocol round trip. The test deliberately proves the contract with synthetic data; the value "healthy" is not operational telemetry.

## 10. EVAL-005 / 005B: a web search can run and still yield bad research

I tested Hermes again with requests for university courses. The failures were instructive:

- One search produced placeholders in place of URLs.
- One answer stopped partway through the course list.
- A course link labeled as Stanford pointed to a University of Washington domain.
- A MIT course URL containing "January IAP 2020" was presented with an unverified 2026 term.
- A DeepLearning.AI page was attributed to UC Berkeley without adequate official university evidence.

I tried a bounded source verification prompt: return the university, exact title, official URL, and actual source evidence; mark unsupported entries UNVERIFIED. Some uncertain claims were flagged, but the long response developed repeated templates and truncation. A narrower eventual answer appropriately marked the Berkeley affiliation unverified.

For my stronger research harness I created a separate Hermes profile using the cloud-free route:

```bash
hermes profile create lab-research
hermes -p lab-research model
```

In the model dialog I entered the local LiteLLM URL (`http://127.0.0.1:4000/v1`), a scoped hybrid key, Chat Completions compatibility mode, selected the available `cloud-free` alias and set the display name to LLM Lab Hybrid Gateway. The context-length and effort settings are model-dependent; an autodetected value is not a guarantee of actual backend context.

The existing `lab-admin` profile retained local-only access. I backed up its configuration privately, validated its local key against `/models`, updated the credential files with owner-only permissions, and restarted the default-profile gateway multiplexer. This kept the local/admin and research trust boundaries distinct.

One CLI test of the new research profile visibly invoked a search tool for Stanford CS224N. The tool step took 1.2 s and the complete answer 7.4 s. The response supplied an official course URL and claimed source evidence. That is stronger evidence of execution than a bare Telegram JSON string, but the search result still needs independent validation.

My research-agent acceptance criteria now include official-domain verification, title and term confirmation, a bounded result count, explicit source references and an explicit failure state. Retrieval is not equivalent to truth.

## 11. Why I stopped managing everything through the terminal

At this stage, I had separate interfaces for GitHub, Hermes, Telegram, LiteLLM, n8n, Obsidian and terminal tabs across several machines. To run one model comparison I needed to discover ports, inspect logs and remember commands.

I built a small local web interface instead of another complicated full-stack platform. Studio 2.1 added separate local and cloud modes, dynamic scoped-model discovery, consent checkboxes, cost and latency fields, and optimistic-version diary writes.

The actual 2.1 regression output reported 11 passing backend tests and 4 passing simulated deployment tests. The deployment validated the live catalogue and six local/seven hybrid aliases, installed a private backup and restarted Studio only. I tested an external request in the browser; it completed in 11.73 s with 57 input and 432 output tokens, 489 total, finish stop, zero reported cost.

But I still had another useful execution target sitting outside the lab: an existing Oracle Cloud VM.

## 12. Adding OCI: recovering access without reinstalling the machine

The OCI VM was already running Ubuntu 24.04.5 LTS on ARM64 with Ollama, Docker, a PostgreSQL 17 cluster, Neo4j and a Lightpanda container. I had desktop access but could not locate the original SSH private key.

An existing private key cannot be regenerated from its public counterpart. I generated a new SSH keypair on LOQ and, through the already authenticated remote desktop session, added only the new **public** key to the intended VM user's `authorized_keys`. I preserved existing entries and did not rebuild the boot volume.

A reproduction pattern, not the exact identity file or connection address I used:

```bash
# LOQ only. Choose a fresh filename; never overwrite an existing private key.
ssh-keygen -t ed25519 -f "$HOME/.ssh/oci-lab-new"
chmod 600 "$HOME/.ssh/oci-lab-new"
```

On the already authenticated VM, append the corresponding public key using the correct user account, preserve the existing file, and ensure the SSH directory and file have appropriate permissions.

A host entry on LOQ (replace the placeholder; do not run literally):

```sshconfig
Host oci-lab
    HostName YOUR_VM_ADDRESS
    User ubuntu
    IdentityFile ~/.ssh/oci-lab-new
    IdentitiesOnly yes
```

Verify the VM's host fingerprint through a trusted channel rather than blindly accepting a first-seen key. A useful mistake to avoid: I initially edited SSH configuration on the VM itself, where the LOQ's private key did not exist. SSH is initiated from **LOQ**, so that is where this private identity and client configuration belong.

The successful direct SSH test returned the Ubuntu welcome message. The subsequent non-interactive verification on LOQ returned:

```bash
ssh -n -o BatchMode=yes -o ConnectTimeout=10 oci-lab hostname
# poc-vm
```

The VM advertised a newer OS release, but an operating-system release upgrade was not necessary for integrating the existing inference service. I chose to leave the running data and services intact.

## 13. Discover first, install later

I did not install new model weights or alter the VM's databases simply because I could. I ran bounded discovery from LOQ:

```bash
ssh oci-lab 'ollama list; ollama ps; free -h; uptime'
ssh oci-lab 'pg_lsclusters'
ssh oci-lab 'docker ps -a'
ssh oci-lab 'curl -fsS --max-time 10 http://127.0.0.1:11434/api/tags'
```

The observed inventory:

| OCI model | Reported disk size | Capabilities |
| --- | ---: | --- |
| qwen3.5:4b | 3.3 GB | Completion, tools, thinking, vision |
| llama3.2:3b | 2.0 GB | Completion, tools |
| nomic-embed-text:latest | 274 MB | Embedding |
| embeddinggemma:latest | 621 MB | Embedding |

The Qwen model was Q4_K_M quantized. Before benchmarking, 21 GiB of the approximately 23 GiB VM memory was available; no GPU was detected, no models were resident and swap was zero.

PostgreSQL was online and Neo4j returned HTTP 200 from its local listener. Neither of those facts establishes application-level database health, and I did not migrate the P7 data plane to OCI.

The VM was a good candidate for small CPU inference and embedding workloads.

## 14. Secure SSH forwarding: the missing middle layer

The Ollama API on OCI was already reachable at the VM's loopback port 11434. I forwarded that to a different loopback port on LOQ:

```bash
ssh -n -N -T \
  -o ExitOnForwardFailure=yes \
  -o StrictHostKeyChecking=yes \
  -o ForwardAgent=no \
  -L 127.0.0.1:11436:127.0.0.1:11434 \
  oci-lab
```

Leave the forward running in that terminal. In another LOQ terminal:

```bash
curl --noproxy '*' -fsS --max-time 10 \
  http://127.0.0.1:11436/api/tags \
  | jq -r '.models[].name'
```

The same four installed models appeared. The gateway can therefore address the forwarded service without requiring a public inference port on OCI.

A useful network diagram:

```text
LiteLLM (LOQ, host network)
      |
http://127.0.0.1:11436
      |
SSH encrypted tunnel
      |
OCI localhost:11434 -> Ollama model
```

I verified that the LiteLLM container runs in host network mode. It can use the LOQ loopback forward. In a bridge-network deployment that assumption would be wrong: container loopback is its own namespace.

## 15. EVAL-006: benchmark the native endpoint before the gateway

I used short synthetic prompts and bounded contexts, rather than sending a giant conversation to a CPU-only machine. An example of the native generation test via the tunnel:

```bash
curl --noproxy '*' -fsS --max-time 180 \
  http://127.0.0.1:11436/api/chat \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "qwen3.5:4b",
    "messages": [{"role":"user","content":"List five responsibilities of an AI platform in short sentences."}],
    "think": false,
    "stream": false,
    "options": {"num_ctx":4096,"num_predict":256}
  }' | jq '{
    total_seconds: (.total_duration / 1000000000),
    load_seconds: (.load_duration / 1000000000),
    prompt_eval_count,
    eval_count,
    tokens_per_second: (if .eval_duration > 0 then
       .eval_count * 1000000000 / .eval_duration else null end),
    done_reason,
    visible: .message.content
  }'
```

This is a compact reconstruction of the diagnostic, with a representative synthetic prompt. The actual result recorded for Qwen3.5 4B was:

| Metric | Observed |
| --- | ---: |
| Elapsed | 13.31 s |
| Model load | 6.127 s |
| Prompt tokens | 35 |
| Output tokens | 65 |
| Generation throughput | 11.04 tokens/s |
| Visible characters | 366 |
| Finish | stop |

I also tested two embedding models using batches of three short synthetic strings:

```bash
for model in nomic-embed-text:latest embeddinggemma:latest
do
  jq -n --arg model "$model" \
    '{model:$model,input:["synthetic A","synthetic B","synthetic C"]}' \
    | curl --noproxy '*' -fsS --max-time 60 \
        http://127.0.0.1:11436/api/embed \
        -H 'Content-Type: application/json' --data-binary @- \
    | jq '[.embeddings[] | length]'
done
```

| Model | Batch elapsed | Vectors | Dimensions each |
| --- | ---: | ---: | ---: |
| Nomic embedding | 0.54 s | 3 | 768 |
| EmbeddingGemma | 1.79 s | 3 | 768 |

Same dimensions, different embedding semantics. I will not replace an existing Nomic index with EmbeddingGemma vectors without a new collection, re-embedding and measured retrieval quality.

After the benchmark, the VM still had approximately 14 GiB available; Ollama reported the active chat models at 4,096-token contexts and EmbeddingGemma at 2,048. The CPU-only execution made this a useful small-model target, not a substitute for GPU-intensive fine-tuning.

## 16. Two SSH and Docker failures that were easy to misdiagnose

**Failure 1: test hung at "container to OCI tunnel."**

The benchmark had finished. The script stalled at the subsequent container connectivity check. I separated three operations: host HTTP, Docker execution, and in-container HTTP. The corrected diagnostic started with sudo authentication and applied bounded timeouts; it disabled implicit HTTP proxies for the loopback request.

```bash
sudo -v
curl --noproxy '*' -fsS --max-time 10 \
  http://127.0.0.1:11436/api/tags >/dev/null

timeout 10s sudo -n docker inspect lab-litellm \
  | jq -r '.[0].HostConfig.NetworkMode'

timeout 20s sudo -n docker exec lab-litellm python -u -c '
import urllib.request, json
opener = urllib.request.build_opener(urllib.request.ProxyHandler({}))
with opener.open("http://127.0.0.1:11436/api/tags", timeout=5) as response:
    print([m["name"] for m in json.load(response)["models"]])
'
```

The corrected tests passed. I did not establish the exact cause of the original hang; pre-authentication, timeouts and proxy-neutral connectivity made the subsequent diagnostic unambiguous.

**Failure 2: the systemd setup script stopped immediately after printing the remote hostname.**

The installer was being fed to Bash with a heredoc. An SSH command without `-n` could consume the remaining script from stdin. The revised command used `ssh -n`, and the script ran through the rest of the setup.

I also tested unattended authentication with the SSH agent disabled. It failed. That established that I should not assume the key could be used without the unlocked agent. I imported the active SSH-agent socket into the user service manager rather than weakening the existing key.

## 17. Making the tunnel persistent, then registering model aliases

The relevant user service configuration below is an edited excerpt of the deployed design. It relies on already configured SSH host authentication and agent access.

```ini
[Unit]
Description=LLM Lab secure OCI inference tunnel
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
ExecStart=/usr/bin/ssh -n -N -T -o BatchMode=yes -o IdentityAgent=SSH_AUTH_SOCK -o StrictHostKeyChecking=yes -o ForwardAgent=no -o ExitOnForwardFailure=yes -o ConnectTimeout=10 -o ServerAliveInterval=30 -o ServerAliveCountMax=3 -L 127.0.0.1:11436:127.0.0.1:11434 oci-lab
Restart=always
RestartSec=15
TimeoutStopSec=10

[Install]
WantedBy=default.target
```

After confirming the manual tunnel was stopped and port 11436 was free, I used:

```bash
systemctl --user import-environment SSH_AUTH_SOCK
systemd-analyze --user verify ~/.config/systemd/user/lab-oci-tunnel.service
systemctl --user daemon-reload
systemctl --user enable --now lab-oci-tunnel.service
systemctl --user show lab-oci-tunnel.service \
  -p ActiveState -p SubState -p NRestarts -p UnitFileState
```

Observed:

```text
ActiveState=active
SubState=running
UnitFileState=enabled
NRestarts=0
```

The four models were discoverable via the persistent tunnel. The warning about an unrelated spice-vdagent unit did not prevent installation. The tunnel can reconnect when agent authentication remains available; **a cold boot before key unlock is unverified**.

The LiteLLM aliases for the OCI chat models map to the forwarded Ollama endpoint. A simplified configuration pattern, not the complete live config:

```yaml
model_list:
  - model_name: oci-fast
    litellm_params:
      model: ollama_chat/llama3.2:3b
      api_base: http://127.0.0.1:11436
  - model_name: oci-general
    litellm_params:
      model: ollama_chat/qwen3.5:4b
      api_base: http://127.0.0.1:11436
```

The full alias inventory at the milestone:

| Alias | Model | Target | Type |
| --- | --- | --- | --- |
| local-fast | qwen3.5:4b | LOQ | Chat |
| local-general | qwen3.5:9b | LOQ | Chat |
| local-coder | qwen2.5-coder:7b | LOQ | Chat |
| local-reasoning | deepseek-r1:7b | LOQ | Chat |
| worker-fast | qwen3:0.6b | P7 | Chat |
| worker-general | qwen2.5:3b | P7 | Chat |
| oci-fast | llama3.2:3b | OCI | Chat |
| oci-general | qwen3.5:4b | OCI | Chat |
| cloud-free | Free external routing | External | Chat |
| local-embedding | nomic-embed-text:latest | LOQ | Embedding |
| oci-embedding | nomic-embed-text:latest | OCI | Embedding |
| oci-embedding-gemma | embeddinggemma:latest | OCI | Embedding |

The gateway OCI smoke tests recorded 8.72 s for oci-fast, 9.82 s for oci-general and approximately 0.39 s and 1.61 s for the two OCI embedding aliases. These were separate requests under different conditions from the native baseline.

The application is concerned with capability and route policy; it does not hard-code the OCI private address or expose provider keys to the browser.

## 18. Studio 3.0: make all three nodes observable

The first UI version was running, but it knew only about the original local model aliases. I located the actual Studio deployment by inspecting its user service and process, then audited its source files rather than installing another web stack over it.

```bash
systemctl --user show llm-lab-studio.service \
  -p FragmentPath -p MainPID -p WorkingDirectory -p ActiveState

ss -ltn
curl -sS --max-time 5 -o /dev/null -w '%{http_code}\n' \
  http://127.0.0.1:4300/
```

One audit used `curl -I` and got HTTP 501 because the original Python server did not implement HEAD. Normal GET returned 200. A failed HTTP method is not the same as a failed application.

The live source was under `~/AI/llm-lab-studio`, five main files:

| File | Function |
| --- | --- |
| studio.py | Python HTTP/API server, auth, model and diary operations |
| index.html | Browser view and forms |
| app.js | Asynchronous requests and UI state |
| style.css | Layout, status and response cards |
| README.md | Workflow, limitations and recovery |

I retained that minimal Python-standard-library and plain-JavaScript architecture. No new frontend framework, extra container or public port was needed.

Version 3.0 introduced **Infrastructure**, **Model catalogue**, and the private-hybrid inference mode. Infrastructure runs a fixed, read-only probe for each node, in parallel with a separate tunnel health check. It reports logical CPU count, architecture, load, RAM, disk, uptime, GPU counters if available and Ollama inventory.

The probe uses an allowlisted SSH destination and a fixed program. The request does not accept an arbitrary SSH command:

```python
NODE_TARGETS = {"LOQ": None, "P7": "p7", "OCI": "oci-lab"}

# Simplified excerpt: bounded read-only probe, no arbitrary input.
with ThreadPoolExecutor(max_workers=4) as pool:
    futures = [pool.submit(probe_node, name) for name in NODE_TARGETS]
    tunnel = pool.submit(tunnel_health)
    rows = [f.result() for f in futures]
    result = {"nodes": rows, "oci_tunnel": tunnel.result()}
```

In the actual implementation, remote commands have strict host checking, disabled SSH agent forwarding, disabled inherited port forwardings and a 14-second subprocess timeout. An eight-second cache avoids repeating all probes on every refresh. An SSH probe failure is reported as unavailable rather than substituting stale healthy data.

One real dashboard snapshot:

| Resource | LOQ | P7 | OCI |
| --- | ---: | ---: | ---: |
| 1-minute load | 0.46 | 0.07 | 0.20 |
| RAM used / total (GiB) | 8.3 / 22.7 | 1.7 / 60.5 | 2.4 / 23.4 |
| RAM available (GiB) | 14.3 | 58.8 | 21.0 |
| Root disk available (GiB) | 667.8 | 835.9 | 107.6 |
| GPU VRAM in use (MiB) | 1,334 / 8,188 | 10 / 6,144 | N/A |

This is a point-in-time sample from the UI, not resource utilization during EVAL-007.

## 19. Studio's model-routing policy: three separate trust boundaries

The model catalogue queries the gateway using the appropriate restricted credential, then intersects the actual catalogue with a local allowlist. It does not trust model names sent by the browser.

The implemented policy is approximately:

```python
LOCAL = {
    "local-fast", "local-general", "local-coder", "local-reasoning",
    "worker-fast", "worker-general"
}
OCI = {"oci-fast", "oci-general"}
EXTERNAL = {"cloud-free"}

CHAT_POLICIES = {
    "local": LOCAL,
    "private": LOCAL | OCI,
    "cloud": EXTERNAL
}
```

The external credential in this milestone has a seven-model gateway catalogue (six local plus cloud-free). Studio deliberately exposes **only cloud-free** in the external chat mode; the private-hybrid credential has eight local/OCI aliases and excludes external. A broad or unexpected credential catalogue fails closed. These are current configured scopes, not a general recommendation to grant cloud clients local access.

Each private or external request requires its own explicit consent. The chat handler checks the mode and alias before calling the gateway:

```python
if model not in CHAT_POLICIES[mode]:
    raise Problem(403, "Model is not permitted in this chat mode.")

if mode == "private" and data.get("private_confirm") is not True:
    raise Problem(403, "Explicit confirmation required.")

if mode == "cloud" and data.get("cloud_confirm") is not True:
    raise Problem(403, "Explicit confirmation required.")
```

The handler constructs the upstream request itself. It accepts only role/content from user/assistant messages and chooses the model, completion budget and approved route. Caller-supplied tools, arbitrary URLs or API keys are not forwarded.

The payload includes a system instruction that this is **model-only chat, with no tool or internet execution supplied**. For local-fast, local-general and oci-general, the handler sets `reasoning_effort: none` based on the earlier diagnosis. The configured cap is 1,024 output tokens and the upstream request has a 180-second timeout.

The browser displays reported input, output, total usage, finish reason and gateway latency. If cost is absent, it says "Cost not reported". It does not convert missing data to zero.

The local and private-mode smoke tests in the browser gave:

| Request | Alias | Latency | Input | Output | Finish |
| --- | --- | ---: | ---: | ---: | --- |
| Short three-node platform explanation | local-general | 13.63 s | 60 | 102 | stop |
| Same prompt, private OCI route | oci-fast | 15.00 s | 68 | 109 | stop |

The OCI response was generic, not lab-specific. That is expected for model-only chat without authoritative architecture context.

## 20. Studio 3.1: the global lock was the wrong abstraction

The first multi-node UI still displayed a warning: "A model request is already running," even after switching to OCI or the external route. It was treating the whole workbench as one busy resource.

I wanted one active Studio request per execution target, not one request for the entire lab.

The 3.1 implementation maps each model to a target:

```python
NODE_MODELS = {
    "LOQ": {"local-fast", "local-general", "local-coder", "local-reasoning"},
    "P7": {"worker-fast", "worker-general"},
    "OCI": {"oci-fast", "oci-general"},
    "External": {"cloud-free"}
}
MODEL_NODE = {m: node for node, models in NODE_MODELS.items()
              for m in models}
```

A simplified form of the admission-control code:

```python
REQUEST_LOCK = threading.Lock()
ACTIVE_REQUESTS = {}

def claim_request(model, mode):
    node = MODEL_NODE[model]
    with REQUEST_LOCK:
        if node in ACTIVE_REQUESTS:
            raise Problem(429, f"{node} already has a request running.")
        request = {
            "id": uuid.uuid4().hex, "node": node,
            "model": model, "mode": mode,
            "started": time.monotonic()
        }
        ACTIVE_REQUESTS[node] = request
        return request
```

The caller releases the slot with `finally`, whether the upstream request succeeds, fails or times out:

```python
def run_request(model, mode):
    request = claim_request(model, mode)
    outcome = "failed"
    try:
        result = call_gateway()
        outcome = classify_result(result)
        return result
    finally:
        finish_request(request, outcome)
```

The actual release implementation verifies the identity of the active request before deleting that slot. It records up to twelve recent outcomes. The authenticated `/api/requests` endpoint reports target, alias, elapsed time and recent outcomes, never prompt or answer bodies.

Consider the intended scheduling behavior:

| Existing active request | Next request | Result |
| --- | --- | --- |
| LOQ local-fast | LOQ local-general | Reject with HTTP 429 |
| LOQ local-fast | LOQ local-fast via private mode | Same target; reject |
| LOQ local-fast | P7 worker-fast | Allowed independently |
| LOQ local-fast | OCI oci-fast, consent supplied | Allowed independently |
| LOQ local-fast | External cloud-free, consent supplied | Allowed independently |

This is admission control **within the Studio process**. Direct Hermes, n8n or other LiteLLM clients are not governed by these slots. A Studio restart drops its transient state, and timeout/release does not guarantee that a remote generation was cancelled. The gateway may also apply independently configured caching or routing behavior; the displayed target is derived from alias policy, not attested upstream routing. There is no silent retry or spillover across the three trust boundaries.

That modest change unlocked something I had wanted for a while: an actual comparative model experiment, run from a browser.

## 21. The parallel evaluation workbench

The browser's Evaluations tab offers a common prompt and one selectable chat model per target. External is unchecked by default, OCI requires consent, and the same prompt is used independently for all selected routes.

The implementation is effectively a fan-out/fan-in of bounded model calls. A compact excerpt from the actual JavaScript flow:

```javascript
await Promise.all(run.results.map(async row => {
  try {
    const result = await api("chat", {
      mode: row.mode,
      model: row.model,
      messages: [{role: "user", content: prompt}],
      private_confirm: row.mode === "private" && privateApproved,
      cloud_confirm: row.mode === "cloud" && cloudApproved
    });
    row.result = result;
    row.state = result.finish_reason === "stop" && result.content
      ? "Complete" : "Review";
  } catch (error) {
    row.state = "Failed";
    row.error = error.message;
  }
  renderComparison();
}));
```

In the deployed version, the comparison state is guarded by an epoch so outdated callbacks cannot overwrite a newer or locked session's interface. The controls are disabled during the run. When it completes, consent is reset.

One model failing does not discard the results of the others. Each card shows its own outcome, answer and metrics. The operator can review the outputs before recording the result.

This is not a distributed model, and it is not a load test. It is independent request-level routing over three backends with a shared synthetic workload.

## 22. EVAL-007: the first three-node comparison

On December 28, I selected `local-fast` on LOQ, `worker-fast` on P7 and `oci-fast` on OCI, leaving External unchecked.

**Shared prompt (actual):**

> Our AI lab has three independent execution nodes: a primary GPU workstation, a secondary GPU worker and an ARM64 cloud VM. Explain how request-level model routing differs from splitting one neural network across multiple machines. Use five short sentences.

I approved sending the synthetic prompt to the OCI VM, then clicked **Run comparison**.

| Target | Alias | Gateway latency | Input tokens | Output tokens | Total tokens | Finish |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| LOQ | local-fast | 5.66 s | 91 | 115 | 206 | stop |
| P7 | worker-fast | 6.87 s | 89 | 330 | 419 | stop |
| OCI | oci-fast | 15.05 s | 98 | 102 | 200 | stop |

A visual comparison (each block represents approximately one second of gateway latency):

```text
LOQ  | ██████           5.66 s
P7   | ███████          6.87 s
OCI  | ███████████████ 15.05 s
```

All three produced visible answers; 825 tokens were reported in total, of which 547 were output. Cost was not reported for these calls. The status panel returned to idle on all targets.

### What the models actually got right — and wrong

| Target | Correct idea | Quality observation |
| --- | --- | --- |
| LOQ | One request selects a target; splitting partitions computation across devices | Compact and reasonably direct |
| P7 | Routing assigns requests; model splitting redistributes computation | Much more verbose; generalized that some approaches necessarily give higher performance |
| OCI | Complete inference requests can run independently; a split model requires coordination | Highlighted synchronization overhead and model-fit constraints |

The P7 output consumed 330 output tokens versus 115 and 102 from the other two routes. I do not interpret those differences as pure hardware speed; the models produce different answer lengths and tokenize differently. I did not record batch wall time, so the maximum per-call latency is not an independently measured comparison duration. No sequential baseline, warm/cold separation or repeated trials were collected.

The supported conclusions are:

- Studio successfully recorded three independent completions.
- LOQ had the lowest observed gateway latency for this particular prompt and combination of routes.
- The system is doing **request-level routing**, not tensor or pipeline parallelism.
- Response correctness and instruction-following need evaluation independent of response time.

### The experiment that made it feel like a lab

I entered EVAL-007 and clicked **Save to Obsidian diary**. The green confirmation identified the saved note:

```text
02-Experiments/EVAL-007 - Parallel model comparison.md
```

This is the key addition. The workbench does not simply display a fleeting answer; it records the exact prompt, outputs, model aliases, measured latency, reported tokens, finish status and limitations.

I can return to the note weeks later, reproduce the prompt with newer models, and compare results without guessing how I ran the original test.

## 23. Diary writes that respect existing human work

Studio is allowed to create and edit Markdown notes only in the configured vault folders. It refuses absolute paths, parent traversal and symbolic links. It also checks file size.

The versioning scheme uses a SHA-256 checksum of the actual file bytes:

```python
raw = path.read_bytes()
version = hashlib.sha256(raw).hexdigest()
```

On save, it compares the supplied version with the current file. If an Obsidian edit has changed the file in the meantime, the operation returns HTTP 409. It writes to a temporary file in the same directory and replaces the destination atomically after the version check.

This optimistic check protects against ordinary concurrent edits, not every possible race with an external writer. I avoid presenting it as a distributed locking system.

Experiment recording has two steps: create a unique note with `/api/new-note`, then write the reviewed content with `/api/save-note` using the returned version. If the second operation fails, the interface reports the path of the created note so the operator can recover. An existing experiment ID is not silently overwritten.

Importantly, "save to diary" is not "approve knowledge". A later separate approval action is required before promoting any statement into the semantic-memory store.

## 24. Regression tests and cautious deployment

I wanted to be confident that introducing OCI and independent requests did not break existing local-only access, knowledge approvals or diary editing.

| Studio release | Isolated backend tests | Simulated deployment tests | Browser evidence |
| --- | ---: | ---: | --- |
| 2.1 | 11 passed | 4 passed | Local/cloud interface and cloud request |
| 3.0 | 12 passed | 7 passed | Telemetry, local chat and OCI chat |
| 3.1 | 14 passed | 7 passed | Three-node evaluation and diary save |

JavaScript syntax and simulated-DOM tests were included in the 3.x packages. These are distinct from live browser rendering tests. The deployed 3.1 interface and EVAL-007 are live evidence; the isolated tests do not perform real inference.

Here is one of my favorite regression cases, expressed in abbreviated pseudocode from the actual test:

```python
# Mock the upstream call so local-fast remains occupied.
start_held_request("local-fast")
assert status()["active"][0]["node"] == "LOQ"
assert chat("local-general").status == 429
assert chat("local-fast", mode="private", consent=True).status == 429
assert chat("oci-fast", mode="private", consent=True).status == 200
assert chat("worker-fast").status == 200
release_held_request()
assert not status()["active"]
```

A second test injects a gateway failure, expects HTTP 502, verifies that OCI's slot is released, and then successfully submits another synthetic request. Other tests exercise credential-scope drift, cross-mode consent, authentication and origin enforcement, fixed bounded SSH probes, cost reporting, traversal rejection, optimistic diary conflicts and absence of an unrestricted command endpoint.

I used a guarded package deployment rather than editing files while the Studio process was running. The regression commands in the extracted package:

```bash
python3 -B test_studio.py
python3 -B test_deploy.py
if command -v node >/dev/null; then
  node --check app.js
  node test_ui.js
fi
bash upgrade.sh
```

The upgrade verifies the existing five source files against the expected preceding release, checks the scoped credential catalogues without inference, creates a private backup, prompts for explicit approval, installs the staged files, restarts only the Studio service, and verifies authenticated readiness. A failed transition attempts to restore the previous version. Rollback checks the installed version so it does not silently overwrite later edits.

I preserved the existing model gateway, SSH tunnel, Hermes profiles, agent runtime and diary. A workbench upgrade should not unexpectedly reconfigure the infrastructure it observes.

## 25. Checkpoint the engineering state, not just the demo

My checkpoint workflow separates four different artifacts:

| Artifact | Intent |
| --- | --- |
| Private Git bundle and staged/unstaged patches | Recover existing source history and working changes |
| Local checkpoint branch | Review current eligible source, Studio files and selected service configuration |
| Obsidian experiment and milestone | Human-readable evidence and decisions |
| Public blog article | Share intentionally sanitized technical lessons |

The checkpoint implementation initializes a temporary Git index from the existing HEAD, adds allowlisted source blobs from the working tree, displays a diff for review, and creates a new commit and local reference using Git plumbing. It does not change the original index or switch the working branch. The isolated regression test verified the original index byte-for-byte, preservation of a different staged version, and exclusion of an ignored environment file.

Private recovery bundles and patches can contain previously committed or edited secrets; they must never be published as blog assets. A local private directory is not an encrypted backup. This configuration checkpoint should be complemented by encrypted credential backup and independent PostgreSQL, Qdrant and Redis recovery drills. I do not claim that those drills have been completed.

My evidence structure is intentionally straightforward:

```text
EVAL-007
  exact prompt
  alias + configured node
  actual outputs
  latency + reported usage + finish
  pass condition
  limitations
  next action
```

This small schema is the foundation for a much better experiment registry and evaluation harness.

## 26. The next set of experiments: beyond "it works"

| Experiment | Design | Acceptance evidence |
| --- | --- | --- |
| EVAL-008: grounded lab context | Ask for architecture using retrieved, approved evidence | Correct roles, ports and capabilities with provenance; no guessed claims |
| EVAL-009: native tool reliability | Same strict function schema across eligible routes, repeat several trials | Valid arguments, actual call execution, correct result adoption |
| EVAL-010: cold/warm inference | Same model and prompt, record native load and eval durations separately | Median and tail latency; separate cold and warm distributions |
| EVAL-011: context limits | Vary prompt/context/output budgets with deterministic markers | Marker retention, visible completion rate, correct finish reasons |
| EVAL-012: embedding retrieval | Fixed labeled queries, separate Nomic and EmbeddingGemma indexes | Recall@k, ranking quality, latency, failed queries |
| EVAL-013: agentic RAG | Retrieve, verify, cite; inject deliberately insufficient evidence | Source-grounded answers, appropriate uncertainty, citations that resolve |
| EVAL-014: scheduling | Submit independent workloads and controlled same-target contention | 429 behavior, observed wall time, recovery; no cross-privacy fallback |
| EVAL-015: external vs local agent | Synthetic tasks with equivalent tools, approved routes | Quality, tool success, tokens, latency and reported cost |
| EVAL-016: harness engineering | Bounded coding task with tests, diff review and restart recovery | Verified changes, passing tests, no capability escalation |
| EVAL-017: specialist adaptation | Small held-out dataset and local model fine-tuning experiment | Measured baseline vs adjusted model; reproducibility |

Those are **planned**, not claimed results. The current version of Studio is direct model inference, not yet the complete agent and knowledge workbench. I intend to add explicit runtime integration using verified API contracts, actual tool traces, searchable approved knowledge, evaluation history and controlled job management. I want to learn harness engineering, small-model adaptation and forward-deployed engineering on top of that foundation, rather than introduce another framework before understanding the one I have.

## Conclusion: the result I am happiest about

A three-node diagram looks impressive. The more important outcome is that I can ask a small, specific question and determine which component actually answered, which work was executed, whether the result finished and whether I have enough evidence to trust it.

A local model was able to make a fake search look plausible. A reasoning model could return HTTP success while delivering no visible answer. A read-only credential passed a negative access test. A tiny worker produced more tokens than a much larger model on the same task. A cloud VM with no GPU participated successfully as an independent inference target.

Each of these observations teaches something concrete. The lab's most valuable characteristic is not the sum of its RAM, the number of model aliases, or the length of an agent framework's feature list. It is the ability to turn a confusing behavior into a reproducible experiment — and to retain the evidence in a form I can review and improve.

The next milestone is less about installing more tools and more about making evidence-grounded, durable agent workflows as easy to operate as the inference workbench has become.
