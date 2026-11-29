# Pattern: Router

## Diagram

```mermaid
flowchart LR
    ST(["START"]) --> C["classify node<br/>(structured output)"]
    C -->|"billing"| B["billing path"]
    C -->|"technical"| T["technical path"]
    C -->|"sales"| S["sales path"]
    C -->|"other"| F["fallback / clarify"]
    B --> EN(["END"])
    T --> EN
    S --> EN
    F --> EN
```

**Classify once, then branch.** The route is decided up front, then a specialist path handles the request.

---

## What / why

When requests fall into known categories, a single cheap classification beats a model improvising across many tools. Each branch can be a prompt, a small agent, or a whole subgraph with its own tools.

## Skeleton

| Part | Content |
|---|---|
| **State** | `messages`, `route` (enum), optional `result` |
| **Nodes** | `classify` (returns the route as structured output), one node or subgraph per route, `fallback` |
| **Edges** | `START → classify`; conditional edge from `classify` on `route`; each branch `→ END` |
| **Variants** | Rule/keyword router (no model), LLM router, embedding-similarity router |
| **Multi-route** | Use `Send` to run several branches in parallel, then merge (needs a reducer) |

## Key pieces from other sheets

- Typed route output: structured-output sheet
- Conditional edges and `Command` routing: nodes-and-edges, control-flow sheets
- Branch as subgraph or agent: control-flow, agents sheets

## When to use / not

| Use | Don't use |
|---|---|
| Known, stable categories | Open-ended tasks where the next step depends on results |
| Need predictable cost and latency | Requests that span several categories in sequence (supervisor) |
| Different tools, prompts, or models per category | Only one category (skip routing) |

## Gotchas

- **Routing accuracy is the whole pattern.** Use an enum with clear category descriptions and test with real examples.
- **Always have a fallback route** for unclear or out-of-scope requests (ask a clarifying question).
- **The route must match a real node name,** or the conditional edge fails at runtime.
- **Multi-turn conversations:** a follow-up may belong to a different category; classify on recent context, not only the last message.
- **Use a cheaper model for classification** when quality allows.
- **Misroutes are silent:** log the chosen route and review it.
- **Don't let the model output free text for the route;** use structured output.
- **Parallel multi-route needs a reducer** on the result key.

## Recall questions

1. How many model decisions does a router make about the route?
2. What provides a reliable route value?
3. Why add a fallback branch?
4. When is a supervisor better than a router?
5. How do you run two branches at once?

<details>
<summary>Answers</summary>

1. One, up front.
2. Structured output (an enum), feeding a conditional edge.
3. To handle unclear or out-of-scope input safely.
4. When the work needs several specialists in sequence with re-deciding after each result.
5. Use `Send` (or multiple edges) and merge results with a reducer.

</details>