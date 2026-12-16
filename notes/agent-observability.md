# 🛰️ Agent Observability (Braintrust, LangWatch & Friends) — A Study Note

> **Level:** 🟡 Intermediate · **Reading time:** ~17 min · **Prerequisites:** [Observability](observability.md) for traces and OpenTelemetry; [Building an Agent Evaluator](building-agent-evaluators.md) for scoring.

**Agent observability** is seeing what an AI agent actually did on a real request: every model call, tool call and retrieval, with its inputs, outputs, tokens, cost and timing, and whether the result was any good. Ordinary APM tells you the request returned `200` in 4 seconds. Agent observability tells you it returned `200` in 4 seconds with a confident, wrong answer after calling the wrong tool twice.

> **The one-line thesis:** *for agents, a trace is not a debugging aid, it's the raw material for quality.* Capture every step in a standard shape (OpenTelemetry), attach scores to traces, and turn the bad ones into eval cases. Tools like Braintrust and LangWatch differ mostly in how they run that loop, not in whether they can draw a span tree.

## Table of contents

- [1. Why agents need their own observability](#1-why-agents-need-their-own-observability)
- [2. The data model: traces, spans, sessions, scores](#2-the-data-model-traces-spans-sessions-scores)
- [3. What to capture](#3-what-to-capture)
- [4. OpenTelemetry's GenAI conventions, in 60 lines](#4-opentelemetrys-genai-conventions-in-60-lines)
- [5. From traces to quality: the loop](#5-from-traces-to-quality-the-loop)
- [6. Metrics that matter for agents](#6-metrics-that-matter-for-agents)
- [7. Braintrust](#7-braintrust)
- [8. LangWatch](#8-langwatch)
- [9. The rest of the landscape](#9-the-rest-of-the-landscape)
- [10. How instrumentation gets in](#10-how-instrumentation-gets-in)
- [11. Choosing a tool](#11-choosing-a-tool)
- [12. Privacy, cost and sampling](#12-privacy-cost-and-sampling)
- [13. Best practices & anti-patterns](#13-best-practices--anti-patterns)
- [14. Go deeper](#14-go-deeper)

---

## 1. Why agents need their own observability

Classic observability assumes the code is deterministic and the failure is visible: an exception, a timeout, a 500. Agents break both assumptions.

| | **A web service** | **An agent** |
| - | ----------------- | ------------ |
| Same input, same output? | Yes | No: sampling, model versions and retrieved context all vary |
| How it fails | Errors, timeouts, crashes | Mostly *successfully*: plausible wrong answers, wrong tool, skipped step, loops |
| Path through the code | Fixed by the code | Chosen by the model at run time, different on every request |
| Cost per request | Roughly constant | Varies 10–100× with the number of steps and the context size |
| "Is it working?" | Error rate and latency | Needs a judgement of the output: a score |

So agent observability adds three things to ordinary tracing: **the content** (prompts, outputs, tool arguments and results), **the cost** (tokens and money per step), and **a quality signal** (scores from code, a judge model or a human) attached to the trace.

## 2. The data model: traces, spans, sessions, scores

Every tool in this space uses roughly the same shape:

```
session / thread  (a conversation; many traces)
└── trace          (one agent run, one user request)
    └── span: invoke_agent support-agent
        ├── span: chat claude-opus-5-5        ← model call: messages in, message out, tokens
        ├── span: execute_tool lookup_order   ← tool call: arguments, result, error
        ├── span: retrieval kb-search         ← query, documents returned
        └── span: chat claude-opus-5-5
    + scores       (task_success = 1, faithfulness = 0.8, user 👎)
    + metadata     (user id, tenant, prompt version, release, feature flag)
```

- A **span** is one step with a start, an end, a parent and attributes. Agent tools add span *types* (LLM, tool, retrieval, agent) so the UI can show tokens on model calls and arguments on tool calls.
- A **trace** is one run. Its tree is the agent's **trajectory**, which is exactly what [trajectory evaluation](building-agent-evaluators.md) needs.
- A **session** groups traces from one conversation, so you can see a user's whole experience, not one turn.
- **Scores** are the part classic APM doesn't have: numbers or labels attached to a trace or span, from automated checks, an LLM judge, or human feedback.

## 3. What to capture

| Field | Why you'll want it |
| ----- | ------------------ |
| Input and output messages, per model call | Debugging means reading what the model saw. The final prompt after templating and retrieval is often not what you think. |
| Model, parameters, **prompt version** | To tie a regression to a change. Without the prompt version, "it got worse on Tuesday" is unanswerable. |
| Tokens in and out, **cost**, cache hits | Cost per run and per successful run; spotting context bloat. |
| Latency, and **time to first token** for streamed replies | Users feel the first token, not the total. |
| Tool name, arguments, result, error | Most agent failures are tool failures: bad arguments, wrong tool, an ignored error. |
| Retrieved documents and their scores | To tell a retrieval miss from a generation mistake (see [RAG](retrieval-augmented-generation.md)). |
| Context-window size per call | Shows truncation and compaction; a step that "forgot" the instructions often had them cut. |
| Stop reason | `max_tokens`, refusal and loop limits look like normal answers unless you record why the model stopped. |
| User, tenant, release, feature flag | To slice quality by customer and by rollout. |
| Feedback and scores | The quality signal; see [section 5](#5-from-traces-to-quality-the-loop). |

## 4. OpenTelemetry's GenAI conventions, in 60 lines

[OpenTelemetry](observability.md#8-opentelemetry--correlation) has **semantic conventions for generative AI**: standard span names and attribute names, so any backend can read any agent's traces. The agent span part is still marked **Development** (expect renames), but backends from Datadog to LangWatch already ingest it. The core names:

| Operation (`gen_ai.operation.name`) | Span name | Key attributes |
| ----------------------------------- | --------- | -------------- |
| `invoke_agent` | `invoke_agent {agent name}` | `gen_ai.agent.name`, `gen_ai.conversation.id` |
| `chat` | `chat {model}` | `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens` |
| `execute_tool` | `execute_tool {tool name}` | `gen_ai.tool.name` |
| `create_agent` | `create_agent {agent name}` | `gen_ai.agent.name` |

Message *content* is **opt-in**, because prompts carry personal data. Instrumentations record it only when you turn it on.

Here is a toy agent run (no model is called) traced with those names using the plain OpenTelemetry SDK. This code was run for this note:

```python
from opentelemetry import trace
from opentelemetry.trace import Status, StatusCode

tracer = trace.get_tracer("support-agent")

def model_call(input_tokens, output_tokens):
    with tracer.start_as_current_span("chat claude-opus-5-5") as span:
        span.set_attributes({
            "gen_ai.operation.name": "chat",
            "gen_ai.provider.name": "anthropic",
            "gen_ai.request.model": "claude-opus-5-5",
            "gen_ai.usage.input_tokens": input_tokens,
            "gen_ai.usage.output_tokens": output_tokens,
        })
        ...  # call the model

def tool_call(name, fail=False):
    with tracer.start_as_current_span(f"execute_tool {name}") as span:
        span.set_attributes({"gen_ai.operation.name": "execute_tool", "gen_ai.tool.name": name})
        ...  # run the tool
        if fail:
            span.set_status(Status(StatusCode.ERROR, "order not found"))

with tracer.start_as_current_span("invoke_agent support-agent") as root:
    root.set_attributes({
        "gen_ai.operation.name": "invoke_agent",
        "gen_ai.agent.name": "support-agent",
        "gen_ai.conversation.id": "conv-42",
    })
    model_call(1200, 80)
    tool_call("lookup_order", fail=True)
    model_call(1450, 60)
    tool_call("lookup_order")
    model_call(1700, 210)
```

Printed as a tree by a small custom exporter:

```
invoke_agent support-agent          152.0 ms
  chat claude-opus-5-5                 25.1 ms  in=1200 out=80
  execute_tool lookup_order            10.2 ms  tool=lookup_order  ERROR: order not found
  chat claude-opus-5-5                 41.1 ms  in=1450 out=60
  execute_tool lookup_order            10.2 ms  tool=lookup_order
  chat claude-opus-5-5                 65.1 ms  in=1700 out=210

model calls: 3, tool calls: 2, tool errors: 1, tokens: 4350 in / 350 out
```

Two things show up immediately that a request log would hide: the agent recovered from a failed tool call by retrying it, and **input tokens grew on every step** (1,200 → 1,450 → 1,700) because each call resends the whole history. Swap the exporter for an OTLP one and the same spans land in Braintrust, LangWatch, Langfuse, Phoenix or Datadog.

## 5. From traces to quality: the loop

Watching traces is only half the job. The tools earn their keep by closing this loop:

```
production traces ──► score them ──► find the bad ones ──► add to a dataset
        ▲               (code, judge,      (filters, low       (input + what a
        │                humans)            scores, 👎)          good answer is)
        │                                                              │
     deploy ◄── passes? ◄── CI eval gate ◄── run the agent on the dataset
```

- **Online scoring.** Run cheap checks on every trace (did it call a tool? valid JSON? under budget?) and an LLM judge on a *sample* (faithfulness, helpfulness), and attach the scores. This is how you notice quality drift without waiting for complaints.
- **Annotation queues.** Route low-scoring or 👎 traces to people who label them. Their labels also calibrate the judge (see [LLM-as-judge, done well](building-agent-evaluators.md#5-llm-as-judge-done-well)).
- **Datasets from traces.** One click turns a bad trace into a test case: the input, the context, and the expected behaviour.
- **Offline evals in CI.** Every prompt or model change runs against the dataset; a drop in score blocks the merge.

This is the "data flywheel" from [Harness Engineering](harness-engineering.md#4-the-flywheel-and-harness-decay): production teaches the evals, and the evals protect production.

## 6. Metrics that matter for agents

| Metric | What it tells you |
| ------ | ----------------- |
| **Task success rate** (from scores) | The number that matters; everything else explains it |
| **Cost per successful task** | Cheaper than cost per run, which rewards an agent for failing fast |
| Steps (model calls) per task; p95 | Loops and dithering; a rising p95 is often the first sign of a prompt regression |
| Tool error rate, by tool | Broken integrations, bad argument schemas |
| Retries after a tool error | Whether the agent recovers or repeats the mistake |
| Input tokens per call, growth per step | Context bloat, missing compaction, runaway retrieval |
| Time to first token, total latency p50/p95 | What users feel |
| Judge scores by dimension | Drift in faithfulness, tone, policy compliance |
| Escalation / hand-off rate, 👍/👎 rate | The user's verdict |

Slice every one of these by **prompt version, model and release**. Most regressions are visible only in the slice that changed.

## 7. Braintrust

[Braintrust](https://www.braintrust.dev) is a commercial platform that is **evaluation-first**: logging production traces and running evals share the same data model, so a production trace and an eval result look alike and move freely between the two.

- **Tracing.** SDK wrappers for model clients (OpenAI, Anthropic and others), a `@traced` decorator for your own functions, and OpenTelemetry ingestion. Traces are stored in **Brainstore**, Braintrust's own database for AI logs (introduced in March 2025), built for full-text and semi-structured search across very large trace volumes.
- **Evals.** `Eval(...)` runs a task over a dataset with scorers. The open-source `autoevals` library supplies ready-made scorers (factuality, relevance and more), and custom scorers are plain functions. Results compare experiment to experiment, so you see which cases a change fixed and which it broke.
- **Online scoring** on production logs, **datasets** built from traces, a **playground** for trying prompts against a dataset, and **CI integration** to block a merge on a score drop.
- **Loop**, an AI assistant inside the product (generally available since late 2025), which analyses logs and drafts prompts, scorers and datasets from a description of what you want to improve.
- **Deployment:** hosted, with a hybrid option that keeps data in your own cloud.

A sketch of the two halves (check the SDK docs for current signatures):

```python
import anthropic
from braintrust import Eval, init_logger, traced, wrap_anthropic
from autoevals import Factuality

logger = init_logger(project="support-agent")      # production logging
client = wrap_anthropic(anthropic.Anthropic())     # every model call becomes a span

@traced                                            # your own steps become spans too
def answer(question: str) -> str:
    ...

Eval(                                              # the same project, offline
    "support-agent",
    data=lambda: [{"input": "Where is order 42?", "expected": "Shipped on 3 Dec"}],
    task=answer,
    scores=[Factuality],
)
```

**Pick it when** evals are the centre of your process and you want one place for experiments, datasets and production logs, and a hosted product is acceptable.

## 8. LangWatch

[LangWatch](https://langwatch.ai) is an **open-source**, **OpenTelemetry-native** platform for tracing, evaluating and testing agents. Its core is Apache-2.0 licensed with some enterprise modules, and you can self-host it (Docker Compose or Helm, backed by PostgreSQL, Redis, ClickHouse and OpenSearch) or use the cloud.

- **Tracing.** Traces are standard OpenTelemetry spans enriched with semantic attributes, so any OTel-instrumented framework can send data without a rewrite. The Python and TypeScript SDKs add decorators for traces and typed spans (LLM, tool, RAG).
- **Evaluations and guardrails.** Built-in and custom evaluators (including LLM-as-judge) run on traces as they arrive, or offline on datasets. Some can run *in line* as guardrails, blocking a reply before the user sees it.
- **Prompt management, datasets and experiments,** plus optimisation tooling built around DSPy.
- **Scenario**, LangWatch's separate open-source **agent simulation** library, is its most distinctive part. Instead of a fixed input-output pair, a scenario describes a situation; a **user simulator** agent plays the user over many turns, and a **judge** agent checks your agent against criteria at each turn. That tests the multi-turn behaviour that single-turn evals miss: asking for missing information, recovering from a misunderstanding, refusing politely.

A sketch (check the SDK docs for current signatures):

```python
import langwatch
import scenario

langwatch.setup()                                  # OTel exporter to LangWatch

@langwatch.trace()
def support_agent(messages): ...

@langwatch.span(type="tool")
def lookup_order(order_id: str): ...

# A simulated multi-turn test, run under pytest
result = await scenario.run(
    name="refund for a damaged item",
    description="The customer's backpack arrived torn and they want a refund, but don't know the order number.",
    agents=[
        MyAgentAdapter(),                          # wraps support_agent
        scenario.UserSimulatorAgent(),
        scenario.JudgeAgent(criteria=[
            "The agent asks for the order number or an email before promising anything",
            "The agent does not promise a refund before checking the order",
        ]),
    ],
)
assert result.success
```

**Pick it when** you want open source and self-hosting, you're standardising on OpenTelemetry, or multi-turn simulation testing matters to you.

## 9. The rest of the landscape

| Tool | Model | What stands out |
| ---- | ----- | --------------- |
| **[Langfuse](https://langfuse.com)** | Open source (MIT core), self-host or cloud | The most widely used open-source option: tracing, prompt management, evals, datasets. Built on ClickHouse, which acquired it in January 2026; it stays open source. |
| **[LangSmith](https://www.langchain.com/langsmith)** | Commercial (LangChain) | The deepest integration with LangChain and LangGraph, and it accepts traces from other frameworks too. |
| **[Arize Phoenix](https://phoenix.arize.com)** | Open source, local or self-hosted; Arize AX is the commercial platform | OpenTelemetry-based via the OpenInference conventions; strong for evaluation and RAG analysis. |
| **[W&B Weave](https://wandb.ai/site/weave)** | Commercial (Weights & Biases) | Natural for teams already tracking training runs in W&B. |
| **Datadog, Honeycomb and other APM tools** | Commercial | LLM observability inside the tool you already run, ingesting the OTel GenAI conventions. Strong on infrastructure correlation, lighter on eval workflows. |
| **[OpenLLMetry](https://github.com/traceloop/openllmetry), [OpenInference](https://github.com/Arize-ai/openinference)** | Open-source instrumentation | Not backends: libraries that auto-instrument model SDKs and frameworks and emit OTel spans to whichever backend you choose. |

The market moves fast and vendor comparisons are written by vendors. Treat feature tables (including this one) as a starting point, and run a two-week trial on your own traces before choosing.

## 10. How instrumentation gets in

| Style | How | Trade-off |
| ----- | --- | --------- |
| **SDK wrapper** | Wrap the model client (`wrap_anthropic(client)`) | One line, rich data, but ties that code to a vendor SDK |
| **Decorators** | `@traced`, `@langwatch.trace()` on your functions | Captures your own steps (tools, retrieval, routing), which wrappers can't see |
| **OTel auto-instrumentation** | OpenLLMetry or OpenInference instrument the SDKs; you point an OTLP exporter anywhere | Vendor-neutral, switch backends by changing an endpoint; sometimes less detail than native SDKs |
| **Proxy or gateway** | Route model traffic through a logging gateway | Zero code changes and central cost control, but sees only model calls, not your tools or logic, and adds a network hop |

A sound default: **OpenTelemetry for the spans**, plus decorators on your own steps, and the vendor SDK only for features that need it (evals, datasets). That keeps the expensive part, instrumenting the code, portable.

## 11. Choosing a tool

| If you need | Look at first |
| ----------- | ------------- |
| Evals at the centre; experiments, datasets and CI gates in one hosted product | **Braintrust** |
| Open source and self-hosting, OTel-native, multi-turn agent simulation | **LangWatch** |
| The most widely adopted open-source stack, self-hosted at scale | **Langfuse** |
| You build on LangChain / LangGraph | **LangSmith** |
| Local, notebook-friendly evaluation and RAG analysis | **Arize Phoenix** |
| One pane with your existing infrastructure monitoring | **Datadog / Honeycomb** with the OTel GenAI conventions |

Questions that decide it in practice: *Can prompts and outputs leave our network?* (if not: self-host). *Who reviews traces: engineers only, or also product and domain experts?* (UI and annotation queues matter). *Are evals already in CI?* (pick the tool that fits that loop). *What will 10× our trace volume cost?* (pricing is usually per span, per GB, or per seat).

## 12. Privacy, cost and sampling

- **Prompts are personal data.** Traces hold what users typed and what tools returned. Redact or mask before export (most SDKs have hooks), keep content capture opt-in, set retention periods, and restrict who can read raw traces.
- **Volume grows fast.** A ten-step agent with full message content can produce tens of kilobytes per run. Store content once per trace, not per span where you can, and set retention by value: keep scored and failed traces longer.
- **Sample, but never drop the interesting ones.** Keep 100% of errors, low scores, 👎 and new-release traffic; sample the happy path. This is tail-based sampling, as in [Observability](observability.md#9-sampling--cost).
- **Judges cost money too.** Running an LLM judge on every trace can cost more than the agent. Sample, use a cheaper model for the judge, and cache.

## 13. Best practices & anti-patterns

**Do:**

- ✅ **Trace from day one**, before the first user. The first bad answer in production is the one you most need to see.
- ✅ **Record the prompt version and model on every span**, so a regression points at a change.
- ✅ **Put your own steps in the trace** (tools, retrieval, routing), not just model calls.
- ✅ **Score in production**: cheap checks on everything, a judge on a sample, humans on the failures.
- ✅ **Turn failures into eval cases** weekly. The dataset is the asset; the dashboard is not.
- ✅ **Watch cost per successful task**, not cost per call.
- ✅ **Instrument with OpenTelemetry** so changing vendors means changing an endpoint.

**Don't:**

- ❌ **Treat 200 OK as success.** Agents fail politely; only scores catch it.
- ❌ **Log prompts with secrets and personal data unredacted.**
- ❌ **Sample uniformly**, dropping the rare failures you most need.
- ❌ **Trust an uncalibrated judge.** Check it against human labels before acting on its scores.
- ❌ **Build dashboards nobody reviews.** Put trace review in the weekly routine, with an owner.
- ❌ **Lock instrumentation into one vendor SDK** across the whole codebase.

## 14. Go deeper

Related material in this library:

- 📝 **[Observability](observability.md)**: traces, cardinality, OpenTelemetry and sampling, which this note builds on.
- 📝 **[Building an Agent Evaluator](building-agent-evaluators.md)**: the scoring half of the loop: outcome vs. trajectory, judges and their biases.
- 📝 **[Harness Engineering](harness-engineering.md)**: traces and the data flywheel as parts of the system around the model.
- 📝 **[Loop Engineering](loop-engineering.md)**: the loop you are observing, and the controls (step limits, budgets) that traces verify.
- 📝 **[Retrieval-Augmented Generation](retrieval-augmented-generation.md)**: retrieval spans, and telling a retrieval miss from a generation mistake.
- 📝 **[Model Context Protocol](model-context-protocol.md)**: W3C Trace Context carried through MCP tool calls.
- 🧪 **[harness-model-context-getting-started](https://github.com/gsaini/harness-model-context-getting-started)**: a runnable lab with a tracer middleware, context-window traces and a data flywheel.

### Primary references

- OpenTelemetry: [Semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/) and the [agent and framework spans](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/) (status: Development).
- Braintrust: [documentation](https://www.braintrust.dev/docs), [*The three pillars of AI observability*](https://braintrust.dev/blog/three-pillars-ai-observability), and the open-source [autoevals](https://github.com/braintrustdata/autoevals) scorers.
- LangWatch: [documentation](https://docs.langwatch.ai), the [platform on GitHub](https://github.com/langwatch/langwatch), and [Scenario](https://github.com/langwatch/scenario) for agent simulations.
- Langfuse: [documentation](https://langfuse.com/docs) and [*Langfuse joins ClickHouse*](https://langfuse.com/blog/joining-clickhouse) (January 2026).
- Arize: [Phoenix](https://github.com/Arize-ai/phoenix) and [OpenInference](https://github.com/Arize-ai/openinference); Traceloop: [OpenLLMetry](https://github.com/traceloop/openllmetry).
- Hamel Husain, [*Your AI product needs evals*](https://hamel.dev/blog/posts/evals/): the case for looking at traces and building evals from them.

*Original study note. Products in this space change monthly: check the vendor's docs before relying on a feature. Corrections and additions welcome via a PR (see [CONTRIBUTING](../CONTRIBUTING.md)).*
