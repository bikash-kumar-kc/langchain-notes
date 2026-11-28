# 12 · Control Flow (`Command`, `Send`, Subgraphs, Parallelism)

## Diagram

```mermaid
flowchart TB
    subgraph CMD["Command: update + route from a node"]
        N1["node"] -->|"Command({ update, goto })"| N2["next node"]
    end
    subgraph SND["Send: dynamic fan-out (map-reduce)"]
        PL["planner"] -->|"Send('worker', item1)"| W1["worker"]
        PL -->|"Send('worker', item2)"| W2["worker"]
        PL -->|"Send('worker', item3)"| W3["worker"]
        W1 --> AG["aggregate"]
        W2 --> AG
        W3 --> AG
    end
    subgraph SUB["Subgraph: a graph used as a node"]
        P["parent graph"] --> SG["subgraph<br/>(own nodes + state)"] --> P2["parent continues"]
    end
```

Four tools for shaping flow beyond plain edges: **Command** (node picks the route), **Send** (dynamic parallel tasks), **subgraphs** (graphs inside graphs), **parallel branches** (static fan-out).

---

## What / why

Real workflows need nodes that decide where to go, a variable number of parallel tasks, and reusable sub-workflows. These primitives keep that logic explicit instead of hidden in prompts.

## The tools

| Tool | What it does |
|---|---|
| **`Command({ update, goto })`** | A node returns it to update state **and** choose the next node in one step |
| **`Command({ resume })`** | Resume an interrupted run (sheet 11) |
| **`Send(node, payload)`** | Launch a node with its own custom input; one per item = dynamic parallel tasks (map-reduce) |
| **Parallel branches** | Several edges out of one node run in the same superstep; a join node waits for all |
| **Subgraph** | A compiled graph used as a node: encapsulation, reuse, multi-agent teams |
| **`Command({ graph: Command.PARENT, goto })`** | Subgraph node routes in the **parent** graph |

## When to use / not

| Need | Use |
|---|---|
| Routing depends on the node's own result and it also writes state | `Command` |
| Routing is a pure function of state | Conditional edge (sheet 08) |
| Number of parallel tasks unknown until runtime | `Send` |
| Fixed set of parallel steps | Multiple normal edges |
| Reusable workflow or separate agent with its own state | Subgraph |
| One simple agent | No subgraphs needed |

## Subgraph state options

| Setup | Use when |
|---|---|
| Parent and subgraph **share state keys** | Add the compiled subgraph directly as a node |
| **Different schemas** | Call the subgraph inside a node function and transform input/output yourself |

## Gotchas

- **Declare where a `Command` can go** (the node's possible destinations) so the graph can be drawn and validated; otherwise routing is invisible in visualizations.
- **`Command` doesn't replace edges;** a static edge from the same node still runs too. Avoid mixing them without a reason.
- **`Send` payloads are separate inputs,** not the global state; the worker returns updates the reducer must merge. Results of parallel workers **need a reducer** on the target key.
- **Fan-out/fan-in ordering isn't guaranteed.** Don't rely on result order; sort or key results.
- **Subgraph checkpoints/streams are nested.** Enable subgraph streaming to see inner steps; interrupts inside subgraphs surface to the parent.
- **Shared keys leak:** with shared state, a subgraph can overwrite parent keys; use different schemas to isolate.
- **Recursion limit counts supersteps** including those in loops; large fan-outs and loops can hit it.
- **Parallel nodes writing the same key without a reducer** error (sheet 07).
- **Cost control:** unbounded `Send` fan-out means unbounded model calls; cap the list.

## Recall questions

1. What does `Command` do that a conditional edge can't?
2. When choose `Send` over plain parallel edges?
3. What must exist on a key that parallel workers write to?
4. Two ways to connect a subgraph to a parent?
5. How does a subgraph node route the parent graph?
6. Why can fan-out blow up cost?

<details>
<summary>Answers</summary>

1. Update state and route in one return, decided inside the node.
2. When the number/shape of parallel tasks is only known at runtime.
3. A reducer.
4. Add it directly as a node (shared keys) or call it inside a node with transformed input/output.
5. `Command` with `graph: Command.PARENT` and `goto`.
6. Each `Send` is another run of the node (often a model call) with no built-in cap.

</details>