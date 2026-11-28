# 08 · Nodes, Edges, Conditional Edges

## Diagram

```mermaid
flowchart LR
    ST(["START"]) --> A["node: classify"]
    A -->|"conditional edge<br/>router fn returns name"| B["node: search"]
    A --> C["node: answer"]
    B --> C
    C --> EN(["END"])
```

A graph = **nodes** (do work) + **edges** (decide what runs next), compiled into a runnable.

---

## What / why

Nodes hold your logic; edges hold your control flow. Separating them makes the workflow explicit, inspectable, and easy to checkpoint, stream, and interrupt.

## Building blocks

| Piece | What it is |
|---|---|
| **Node** | Function `(state, config) → partial state update` (can be async) |
| **Normal edge** | Fixed next step: A always goes to B |
| **Conditional edge** | A **router function** reads state and returns the next node name(s) |
| `START` / `END` | Virtual entry and exit |
| **Compile** | Validates the graph and returns a runnable (attach checkpointer/store here) |

## Key API

| Thing | Purpose |
|---|---|
| `new StateGraph(schema)` | Start a graph |
| `.addNode(name, fn)` | Register a node |
| `.addEdge(from, to)` | Fixed transition |
| `.addConditionalEdges(from, router, pathMap?)` | Branching |
| `.compile({ checkpointer, store })` | Build the runnable |
| `graph.invoke / stream` | Run it (same API as agents) |
| Retry policy on a node | Auto-retry flaky nodes |
| `recursionLimit` (run config) | Max supersteps before a stop error |

## How execution works

- Runs in **supersteps**: all nodes ready in a step run (in parallel), their updates are applied together, then the next step starts.
- Multiple outgoing edges from one node = **parallel branches**; a node with several incoming edges waits for them before it runs.
- A run ends when it reaches `END` or has nothing left to run.

## When to use / not

| Need | Use |
|---|---|
| Always the same next step | Normal edge |
| Next step depends on state / model output | Conditional edge |
| Node itself decides update + destination | `Command` return (sheet 12) |
| Dynamic number of parallel tasks | `Send` (sheet 12) |
| Simple tool loop only | `createAgent`, no custom graph |

## Gotchas

- **Router functions only route.** Don't do side effects there; return the node name (or `END`).
- **Router return values must match real node names** (or the `pathMap` keys); typos fail at runtime.
- **Every path must reach `END`** or loop with a clear exit condition; otherwise you hit the recursion limit.
- **Nodes return updates, not the full state.** Return only what changed.
- **Parallel branches writing one key need a reducer** (sheet 07).
- **Compile attaches runtime features.** No checkpointer at compile time = no persistence or interrupts.
- **Node names are identifiers** used in stream output and checkpoints; keep them stable and readable.
- **Cycles are allowed** (that's how agents loop), but always give them a stop condition.
- **Visualize it:** drawing the compiled graph (Mermaid) catches wiring mistakes early.

## Recall questions

1. What does a node return?
2. What does a conditional edge's router return?
3. What's a superstep?
4. When does a node with two incoming edges run?
5. What error protects you from infinite loops?
6. What do you pass at `compile` to enable memory and interrupts?

<details>
<summary>Answers</summary>

1. A partial state update (only changed keys).
2. The next node name(s), or `END`.
3. One round where all ready nodes run, then their updates are applied together.
4. After both upstream branches have finished.
5. The recursion limit error.
6. A checkpointer (and a store for long-term memory).

</details>