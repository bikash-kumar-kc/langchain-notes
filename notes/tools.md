# 02 · Tools

## Diagram

```mermaid
flowchart LR
    D["Tool definition<br/>name + description + schema + function"] --> B["model.bindTools"]
    B --> M["Model decides"]
    M -->|"AIMessage.tool_calls"| X["Tool execution<br/>(agent loop / ToolNode)"]
    X -->|"ToolMessage"| M
    M -->|"no tool_calls"| F["Final answer"]
```

The model **never runs** a tool. It only emits a request (`name` + `args`). Your code runs the function and sends back a `ToolMessage`.

---

## What / why

A tool is a function the model can request, described by a **name, a description, and an input schema**. It lets the model fetch data or take actions it can't do by itself.

## Anatomy of a tool

| Part | Role |
|---|---|
| `name` | Identifier the model emits (must be unique per agent) |
| `description` | **The prompt that decides when the model picks it** |
| `schema` | Zod (JS) / type hints or Pydantic (Python): defines and validates `args` |
| function | Your logic; returns a string or serializable value |

## Key API

| Thing | Purpose |
|---|---|
| `tool(fn, { name, description, schema })` | Define a tool (`@tool` in Python) |
| `model.bindTools(tools)` | Let a model emit tool calls |
| `AIMessage.tool_calls` | List of `{ id, name, args }` |
| `ToolMessage({ content, tool_call_id })` | Result sent back |
| `tool_choice` (bind option) | `auto`, force any tool, or force a specific one |
| Runtime / config param in the tool | Access state, context, store, stream writer from inside a tool |
| Return a `Command` (LangGraph) | Update graph state from a tool, not just return text |

## When to use / not

| Need | Use |
|---|---|
| Model needs live data or side effects | Tool |
| Fixed pipeline, always same steps | Plain code or graph nodes, not a tool |
| Force a specific call | `tool_choice` to that tool |
| Typed JSON output only, no action | Structured output (sheet 04), not a "fake" tool |
| Dangerous action | Tool + human approval (LangGraph interrupts / HITL middleware) |

## Gotchas

- **The description is the real interface.** Vague description = wrong or missed calls. Say when to use it and what args mean.
- **Keep schemas small and flat.** Fewer, clearer params; use enums for fixed choices; describe each field.
- **Return concise, useful strings.** Huge outputs bloat context and cost tokens; truncate or summarize.
- **Validation errors and exceptions:** decide what the model sees. Unhandled errors can crash the loop; returning an error string lets the model retry.
- **Parallel tool calls:** one AIMessage can contain several `tool_calls`; each needs its own `ToolMessage`.
- **Many tools hurt accuracy.** Prune the tool list per task or route to sub-agents.
- **Tools must be side-effect safe to retry** (the loop or a retry may call them again).
- **Don't put secrets in args the model controls.** Inject user ID, tokens, etc. from runtime context, not from the model.
- **Tool names**: stick to simple names (letters, numbers, underscores); providers reject odd ones.

## Recall questions

1. Who executes a tool: the model or your code?
2. Which field most affects whether the model picks the tool?
3. What must follow a `tool_calls` AIMessage?
4. How do you force the model to call a specific tool?
5. How should user-specific values (like `userId`) reach a tool safely?
6. What can a tool return in LangGraph besides text?

<details>
<summary>Answers</summary>

1. Your code (agent loop / ToolNode). The model only requests.
2. The description (plus schema field descriptions).
3. One `ToolMessage` per call, with the matching `tool_call_id`.
4. `tool_choice` set to that tool's name.
5. From runtime context / config, never from model-chosen args.
6. A `Command` that updates state (and/or routes).

</details>