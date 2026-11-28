# 03 · Agents (`createAgent`) and Middleware

## Diagram

```mermaid
flowchart TB
    S(["Start"]) --> BA["beforeAgent"]
    BA --> BM["beforeModel"]
    BM --> WM["wrapModelCall<br/>(call the model)"]
    WM --> AM["afterModel"]
    AM -->|"tool_calls?"| WT["wrapToolCall<br/>(run tools)"]
    WT --> BM
    AM -->|"no tool_calls"| AA["afterAgent"]
    AA --> E(["End"])
```

The agent is a **loop**: model → (tools → model)* → answer. Middleware are hooks around each step of that loop.

---

## What / why

`createAgent` builds a ready tool-calling agent (a compiled LangGraph graph) from a **model + tools + prompt**. Middleware lets you customize the loop without rebuilding the graph.

## Key API

| Thing | Purpose |
|---|---|
| `createAgent({ model, tools, systemPrompt, ... })` | Build the agent |
| `agent.invoke({ messages }, config)` | Run to completion |
| `agent.stream(..., { streamMode })` | Stream steps or tokens (sheet 06) |
| `responseFormat` | Structured final output (sheet 04) |
| `stateSchema` | Extra custom fields in agent state |
| `contextSchema` | Per-run, read-only context (user id, etc.) |
| `checkpointer` / `store` | Persistence and memory (LangGraph layer) |
| `middleware: [...]` | Ordered list of hooks |
| `createMiddleware({ ... })` | Write your own middleware |

## Middleware hooks

| Hook | Runs | Typical use |
|---|---|---|
| `beforeAgent` / `afterAgent` | Once per run | Load data, validate input, cleanup |
| `beforeModel` / `afterModel` | Each model step | Trim/summarize history, guardrails, strip content |
| `wrapModelCall` | Around the model call | Swap model/tools/prompt dynamically, retries, fallbacks |
| `wrapToolCall` | Around each tool call | Error handling, logging, approvals |

**Built-in middleware (names to know):** summarization, human-in-the-loop, model/tool call limits, model fallback, PII redaction. Check the docs for the current exact list.

## When to use / not

| Situation | Use |
|---|---|
| Standard tool-calling assistant | `createAgent` |
| Need to tweak behavior (trim history, guardrails, dynamic prompt) | Middleware |
| Custom branching, multiple stages, parallel flows | LangGraph `StateGraph` (Layer 2) |
| Fixed workflow with no model-chosen steps | Workflow graph, not an agent |

## Gotchas

- **`createAgent` is the new API.** Older `createReactAgent` / prebuilt examples in blogs may differ; follow current docs.
- **Middleware order matters.** Hooks run in list order; `wrap*` hooks nest like onions.
- **No checkpointer = no memory across turns, no interrupts.** Pass `thread_id` in config.
- **Infinite loops:** add call limits so a confused model can't loop forever (also recursion limit).
- **Content blocks in tool-call messages:** strip reasoning blocks before history returns to the model (see sheet 01).
- **Dynamic prompt/model/tools** belong in `wrapModelCall`, not by rebuilding the agent per request.
- **State is the contract.** Anything middleware or tools need to share goes into `stateSchema`; per-run constants go in `contextSchema`.
- **Prompt is not security.** Enforce permissions in tools/middleware, not only in the system prompt.
- **Too many tools or long history degrade quality.** Trim, summarize, or split into sub-agents.

## Recall questions

1. What loop does an agent run?
2. What is `createAgent` built on?
3. Which hook would you use to swap the model per request?
4. Where do per-run read-only values (e.g. user id) go?
5. What two things do you need for memory across turns?
6. How do you stop a runaway loop?

<details>
<summary>Answers</summary>

1. Model → tools → model … until no tool calls.
2. LangGraph (it returns a compiled graph).
3. `wrapModelCall`.
4. `contextSchema` / runtime context.
5. A checkpointer and a `thread_id`.
6. Call-limit middleware and/or the recursion limit.

</details>