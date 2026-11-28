# 07 · State and Reducers

## Diagram

```mermaid
flowchart LR
    S0["State<br/>{ messages: [...], count: 0 }"] --> N["Node runs"]
    N -->|"returns partial update<br/>{ count: 1 }"| R{"Reducer per key?"}
    R -->|"no reducer"| O["Overwrite key"]
    R -->|"has reducer"| M["Merge old + new<br/>(e.g. append)"]
    O --> S1["New state"]
    M --> S1
```

State is the **shared memory of the graph**. Nodes never edit it directly; they **return updates**, and each key's reducer decides how the update is applied.

---

## What / why

State defines the data flowing through the graph (its schema) and **how concurrent or repeated writes combine**. It is the contract between all nodes.

## Key concepts

| Concept | Meaning |
|---|---|
| **Schema** | Keys and types of the state (`Annotation.Root`, or a Zod-based schema) |
| **Default behavior** | Without a reducer, a write **overwrites** that key |
| **Reducer** | Function `(current, update) → merged` set per key |
| **Messages reducer** | Built-in: appends messages, replaces by `id`, honors `RemoveMessage` |
| **Partial updates** | A node returns only the keys it changes |
| **Input / output schema** | Narrower public shape for `invoke` input/output, wider internal state |
| **Private state** | Extra channels passed between nodes, not part of the public schema |

## Key API

| Thing | Purpose |
|---|---|
| `Annotation.Root({...})` / Zod schema | Define state |
| `Annotation<T>({ reducer, default })` | Key with a reducer and default value |
| `MessagesAnnotation` | Ready-made `messages` key with the messages reducer |
| `new StateGraph(schema)` | Create a graph on that state |
| `RemoveMessage({ id })` | Delete a message through the reducer |
| `contextSchema` | Read-only run context, separate from state |

## When to use / not

| Need | Use |
|---|---|
| Accumulate a list (messages, results, logs) | Reducer that appends |
| Single latest value (status, current step) | No reducer (overwrite) |
| Parallel nodes write the same key | Reducer is **required** |
| Constants for the run (user id, config) | Context, not state |
| Keep internals hidden from callers | Input/output schemas or private state |

## Gotchas

- **Forgot the reducer on a list** → each node overwrites the previous list. A very common bug.
- **Parallel writes to one key without a reducer** raise an invalid-update error.
- **Return updates, don't mutate.** Mutating the incoming state object is unreliable; return new values.
- **Reducers must be pure and order-tolerant** when parallel branches write the same key.
- **Messages reducer merges by `id`:** same id replaces, new id appends. This is how edits and deletes work.
- **State is checkpointed.** Keep it small and serializable: no class instances, connections, or huge blobs.
- **State vs context:** per-run constants in state get checkpointed and can be overwritten; put them in context.
- **Defaults matter:** an unset key is `undefined` unless you give a default.
- **Schema changes break old checkpoints** in long-lived threads; add keys rather than rename.

## Recall questions

1. What happens when a node writes a key that has no reducer?
2. When is a reducer mandatory?
3. What does the messages reducer do when a message has an existing `id`?
4. How do you delete a message from state?
5. Where should a user id for the run live, state or context?
6. Why keep state small and serializable?

<details>
<summary>Answers</summary>

1. The key is overwritten.
2. When multiple writes can hit the same key in one step (parallel branches) and must be merged.
3. It replaces that message instead of appending.
4. Return a `RemoveMessage` with that `id`.
5. Context.
6. State is saved at every checkpoint; heavy or non-serializable values slow or break persistence.

</details>