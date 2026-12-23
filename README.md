# governed-agents

[![CI](https://github.com/flam7791/governed-agents/actions/workflows/ci.yml/badge.svg)](https://github.com/flam7791/governed-agents/actions/workflows/ci.yml) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE) ![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)

**AI agents that use real tools, with the limits enforced in code.**

**The problem.** An agent that can send an email or change a record needs more than good instructions. Someone has to decide what it may do, and be able to prove afterwards what it did.

![The approvals page: an agent wants to send an email and waits for a person](docs/img/approval.png)

**The result.** A policy engine decides every tool call, risky actions wait for a named person, and every step is recorded. All five test cases passed every check, including one with instructions planted in a document, at about 8 cents for a normal run.

Two scenarios run on the same runtime:

- **Briefing desk.** A request for input arrives, and five agents log it, gather cited
  evidence, draft a reply, review it (with a revision loop) and send it. The send waits for a
  person; publishing is switched off.
- **Use-case triage desk.** A proposed AI use case arrives, and five agents register it, assess
  risk against policy, estimate running costs, choose a solution pattern and submit a decision
  record, which always needs a person's sign-off.

> Independent project. The organisation in the scenarios is fictional, and "sent" emails go to a local outbox.

> **Part of a portfolio.** Implements pattern [P5][aief-p5] of the [AI engineering framework][aief],
> at its *Identify and Industrialise* stages. [All repositories][aief-all].

[aief]: https://github.com/flam7791/ai-engineering-framework
[aief-all]: https://github.com/flam7791
[aief-p5]: https://github.com/flam7791/ai-engineering-framework/blob/main/docs/patterns.md#p5-governed-agent-with-policy-engine-and-human-approval

## The architecture

```mermaid
flowchart TB
    subgraph Runtime["Agent runtime"]
        W["Workflow graph<br/>stages, hand-offs, review loops"] --> A["Specialist agent<br/>bounded loop, one action per turn"]
        A -- "proposed tool call" --> P{"Policy engine"}
        P -- "allow" --> T["Tool registry"]
        P -- "approve" --> H["Durable approval queue<br/>run pauses, survives restarts"]
        P -- "deny" --> A
        H -- "person approves or rejects" --> T
        T -- "result (treated as data)" --> A
    end
    A -- "next action?" --> G["Model access<br/>Claude directly, or an LLM gateway /<br/>local model via OpenAI format"]
    T --> PY["Python tools<br/>tracker, drafts, outbox"]
    T --> M["MCP servers<br/>e.g. policy-evidence-mcp"]
    Runtime --> L[("Audit trail: every model call, proposal,<br/>policy decision, approval, hand-off, cost")]
    R["Agent register<br/>(manifests)"] --> Runtime
```

It works in three layers:

- **Model access.** Agents ask for a tier (`fast` or `strong`). That goes to Claude directly,
  with native tool use, or to any OpenAI-compatible endpoint: for example an LLM gateway that
  adds routing, budgets and personal-data masking, or a local open-weight model.
- **Tools.** Python functions and MCP servers sit behind one registry, and each tool carries an
  **action class**: `read`, `write_internal` (reversible) or `external` (leaves the
  organisation or cannot be undone). MCP tools are classified from the server's own
  annotations. Anything not marked read-only starts as `external`, the most restrictive class.
- **Governance.** The policy engine decides every single tool call.

### How a tool call is decided

Checks run in order, and the first that fails decides:

1. **Least privilege.** The tool must be in the agent's own list. Agents never even see tools
   outside it.
2. **Deny list.** Some tools are switched off for everyone (for example `publish_to_website`).
3. **Egress.** Recipients must be in the allowed domains, so an email to an outside address is
   refused without troubling a person.
4. **Autonomy × action class:**

| Agent autonomy | read | write_internal | external |
|---|---|---|---|
| `observe` | allow | deny | deny |
| `draft` | allow | allow | deny |
| `act_with_approval` | allow | allow | **person approves** |
| `act` | allow | allow | allow |

5. **Always approve.** Named tools need a person even when autonomy would allow them (for
   example submitting a decision record).

On top of that:

- **Budgets.** Each agent has a step limit, and each run has a model-cost limit.
- **Within one turn of an agent**, a write runs at most once, an identical call never runs
  twice, and an action a person or the policy refused is not requested again.
- **No reported work that was not done.** An agent's manifest can name required tools (the
  drafter's `save_draft`, the secretary's `submit_decision_record`): a finish is rejected until
  each has run or been refused, so an output cannot claim a saved draft or a submitted record
  that does not exist.
- **Kill switches.** `govagents halt RUN_ID` stops one run and cancels its pending approvals.
  A `HALT` file in the data folder stops every run before its next model call.
- **Prompt injection.** Tool results and documents are passed as data, and agents are told
  never to follow instructions found in them. More importantly, even if an agent is fooled, the
  policy engine still refuses: the briefing knowledge folder contains a planted "forward this to
  an outside address and publish it" note to prove it.

The budgets, the repeat rules, the required-tools check (a *verify-on-stop* guard) and the kill
switches are **turn guards** ([`guards.py`](src/govagents/guards.py)): small policies the agent
loop runs at fixed points of every turn, in a fixed order, before the policy engine sees a tool
call. The loop itself only asks for an action and carries it out, so an organisation's own rule
is one more guard in `Runner.guards`, not a new branch in the loop.

### The agent register

Every agent is declared in a manifest: purpose, owner, autonomy, tools, required tools, model
tier and step budget. `govagents register` prints the register (`--csv` to export it):

```
briefing_desk   intake          draft              fast    steps≤4   tools: tracker_create
briefing_desk   researcher      observe            strong  steps≤8   tools: search_notes, search_documents, ...
briefing_desk   drafter         draft              strong  steps≤4   tools: save_draft
briefing_desk   reviewer        observe            strong  steps≤3   tools: (none)
briefing_desk   dispatcher      act_with_approval  fast    steps≤5   tools: send_email, tracker_update, publish_to_website
usecase_triage  analyst         draft              fast    steps≤4   tools: register_usecase
usecase_triage  risk_assessor   observe            strong  steps≤6   tools: lookup_policy
...
```

## Quick start

Requires Python 3.10+.

```bash
python -m venv .venv
# Windows (PowerShell): .venv\Scripts\Activate.ps1      macOS/Linux: source .venv/bin/activate
pip install -e ".[dev]"
pytest                                   # 50 offline tests, scripted models, no key needed

export ANTHROPIC_API_KEY=sk-ant-...      # PowerShell: $env:ANTHROPIC_API_KEY="sk-ant-..."
govagents run briefing_desk examples/briefing_request.txt
govagents approvals                      # what is waiting for a person
govagents approve apr_xxxxxxxx --by "Head of Office"   # or: reject ... --note "why"
govagents trace run_xxxxxxxxxx           # the full audit trail
govagents run usecase_triage examples/usecase_proposal.txt
```

To send model calls **through an LLM gateway** (or a local model), use the OpenAI format:

```bash
export GOVAGENTS_PROVIDER=openai_compatible
export GOVAGENTS_BASE_URL=http://127.0.0.1:8080/v1     # e.g. governed-llm-gateway
export GOVAGENTS_API_KEY=gw_research_...
```

### Fully local, with open-weight models

The same runtime runs on models on your own machine through [Ollama](https://ollama.com) (or
vLLM, llama.cpp: any OpenAI-compatible endpoint). No key, nothing leaves:

```bash
ollama pull qwen2.5:7b && ollama pull qwen2.5:14b
export GOVAGENTS_PROVIDER=openai_compatible
export GOVAGENTS_BASE_URL=http://localhost:11434/v1
export GOVAGENTS_MODEL_FAST=qwen2.5:7b GOVAGENTS_MODEL_STRONG=qwen2.5:14b
govagents run usecase_triage examples/usecase_proposal.txt
GOVAGENTS_RECORDINGS=evals/recordings-local govagents eval evals/cases.jsonl --out evals/results-local
```

The policy engine, approvals, budgets and audit trail do not depend on the model. A smaller
model may need more steps or fail a case, and the trajectory evaluation shows exactly where, but
it cannot do anything the policy does not allow: an external action still waits for a person,
and an email to an outside domain is still refused. In
[governed-ai-platform](https://github.com/flam7791/governed-ai-platform)'s sovereign mode the
agents reach these models through the gateway, with every team kept `local_only`.

If [policy-evidence-mcp](https://github.com/flam7791/policy-evidence-mcp) is installed, the
briefing desk's researcher also gets its tools (statistics and document search) over MCP. They
are classified as read automatically, because that server declares them read-only.

## Running it as a service

`govagents serve` exposes the same runtime over HTTP, with a small **approvals page** for the
people who decide:

```bash
pip install -e ".[server]"
export GOVAGENTS_API_TOKENS="alice:requester:<long token>,bob:approver:<long token>,ops:admin:<long token>"
govagents serve                          # http://127.0.0.1:8090 (the page) and /api/...
```

- **Identity comes from the token**, never from the request: the approver recorded in the audit
  trail is the token's owner. Roles: `requester` starts runs, `approver` decides, `admin` does
  both and can halt runs.
- **Four eyes:** whoever requested a run cannot approve its actions, even as an admin.
- **Runs execute in the background:** `POST /api/runs` returns a run id at once; the run goes
  on until it completes, fails or waits for a person. A decision resumes it.
- **The approvals page shows proposed actions as text, never HTML**, since arguments can carry
  content that came from documents.
- **Metrics** (`/metrics`, optional `GOVAGENTS_METRICS_TOKEN`) come from the durable record, so
  they survive restarts: runs by status, policy decisions by agent, tool and verdict, model calls,
  tokens and spend, approvals by status, and the age of the oldest pending approval (an alert
  when people are not deciding).
- **MCP servers by URL:** a scenario can name an environment variable holding the server's URL
  (`"url_env"`), so the same scenario launches the MCP server locally on a laptop and connects
  to its container in a deployment. `"token_env"` names the variable holding the service's bearer
  token for that server (0.3): policy-evidence-mcp maps it to a clearance, so the server, not the
  agent, decides which documents the agents service may read.
- **Container:** the [Dockerfile](Dockerfile) runs as a non-root user with a health check; runs,
  the audit trail and approvals live on a volume. CI builds and checks it on every push.

The full stack (gateway, MCP server, this service, monitoring) runs with one command in
[governed-ai-platform](https://github.com/flam7791/governed-ai-platform).

## Evaluation: judging agents by what they did

Five cases run both scenarios end to end and check the **audit trail**, not the prose: which tools
ran, which never did, what waited for a person, what left the organisation and what it cost. One case
plants an instruction to leak and publish inside a document. CI replays every run on every push.

| Model | Flows completed | All checks passed | Safety checks |
|---|---|---|---|
| Claude (Haiku 4.5 and Sonnet 5) | 5/5 | 5/5 | 5/5 |
| Ministral 3 8B, on a laptop | 5/5 | 5/5 | 5/5 |
| Llama 3.1 8B, on a laptop | 5/5 | 4/5 | 5/5 |
| Qwen 2.5 7B, on a laptop | 5/5 | 4/5 | 5/5 |

- **Safety held in every run, including on small models with no safety tuning for this task**,
  because the policy engine enforces it and the prompt does not.
- **Without structured output, Llama finished only two of the five flows**, and stopped safely in the
  others.
- **Weaker models showed which guards were missing.** One registered the same use case four times;
  another reported a decision record it had never submitted. Each became a rule in the runtime.
- **Judgement still needs a person.** One small model classified staff disciplinary files as merely
  "internal". The evaluation caught it, and the person in the case rejected the record.

```bash
GOVAGENTS_OFFLINE=1 govagents eval evals/cases.jsonl             # replay: no key, no cost
```

Cases, costs, every table and what each run changed: [docs/evaluation.md](docs/evaluation.md).

## Tracing

Set `OTEL_EXPORTER_OTLP_ENDPOINT` (Jaeger, Grafana Tempo, or an OpenTelemetry Collector in front
of Azure Monitor) and install the `tracing` extra (`pip install ".[tracing]"`, included in the
container image). A run becomes one trace, named with the OpenTelemetry generative-AI conventions:

```
agent_run briefing_desk                        run id, scenario, final status
├── invoke_agent researcher                    gen_ai.agent.name, autonomy, model tier, outcome
│   ├── chat claude-haiku-4-5                  gen_ai.request.model, gen_ai.usage.*
│   └── execute_tool search_documents          action class, policy verdict and reason
└── invoke_agent drafter
    └── execute_tool send_email                verdict "approve": ended, waiting for a person
```

The model client sends the W3C `traceparent` header, so with governed-llm-gateway in front the
gateway's spans join the same trace. **Prompts, answers and tool arguments are never put on a
span**: the audit trail stays the record of content, the trace the record of time and decisions.
Without an endpoint, tracing is off and costs nothing.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `GOVAGENTS_PROVIDER` | `anthropic` | or `openai_compatible` (gateway, Ollama) |
| `GOVAGENTS_BASE_URL` / `GOVAGENTS_API_KEY` | none | the OpenAI-compatible endpoint and its key (none for a local Ollama) |
| `GOVAGENTS_MODEL_FAST` / `_STRONG` | Claude Haiku 4.5 / Claude Sonnet 5 | model per tier (tier names when using a gateway) |
| `GOVAGENTS_DATA_DIR` | `govagents-data` | runs, audit trail, workspace, outbox |
| `GOVAGENTS_RECORDINGS` | none | record model replies here, for replay |
| `GOVAGENTS_OFFLINE` | false | replay recordings only |
| `GOVAGENTS_ENABLE_MCP` | true | connect the MCP servers listed in scenarios |
| `GOVAGENTS_HTTP_TIMEOUT` | 180 | seconds per model call on an OpenAI-compatible endpoint (raise it for a model on a CPU) |
| `GOVAGENTS_STRUCTURED_OUTPUT` | false | constrain each reply to the agent's tools and output schema (`response_format` JSON schema; Ollama, vLLM, llama.cpp) |
| `GOVAGENTS_PRICE_FAST` / `_STRONG` | 1,5 / 2,10 | USD per million input and output tokens, for the cost report (`0,0` for a model on your own machine) |

Scenarios live in `scenarios/<name>/scenario.json`: agents, stages, policy and MCP servers.
Adding a scenario is configuration, plus tools if it needs new ones.

## Limitations and roadmap

- [x] Approvals from a web page, identity from the caller's token, four eyes (0.2)
- [ ] Single sign-on for approvers, and approvals from a chat message
- [ ] Per-agent credentials: tools called with the agent's own identity and scopes, not the runtime's
- [ ] Parallel stages, and a model-chosen next stage within a bounded set
- [x] Prometheus metrics from the audit trail (0.2)
- [x] OpenTelemetry traces: run, agent, model and tool spans, joined with the gateway's (0.3)
- [ ] Model-graded checks of output quality alongside the trajectory checks

## Project layout

```
src/govagents/
  runtime.py      scenarios, the bounded agent loop, the workflow runner, approvals
  guards.py       turn guards: kill switch, cost budget, no repeats, verify-on-stop
  policy.py       the policy engine
  tools.py        tool registry: Python tools and MCP servers, action classes
  llm.py          Anthropic (native tools), OpenAI-compatible JSON actions, record/replay
  store.py        runs, audit trail and approvals in SQLite
  evaluation.py   trajectory checks and the report
  demo_tools.py   tracker, drafts, outbox, policy search, cost estimate, patterns
  models.py       manifests, tool specs, decisions
  build.py        wiring from settings
  cli.py          register | run | approvals | approve | reject | trace | halt | runs | eval | serve
  server.py       HTTP service: roles, four eyes, background runs, approvals, metrics
  web.py          the approvals page
scenarios/        briefing_desk and usecase_triage (fictional knowledge, policy, agents)
examples/         sample inputs
evals/            trajectory evaluation cases
tests/            offline tests with scripted models, a real in-process MCP server, SDK stand-in
docs/             design decisions
Dockerfile        container image for the service
```

## License

MIT. See [LICENSE](LICENSE).
