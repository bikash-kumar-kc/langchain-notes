# 14 · Durable Execution

## Diagram

```mermaid
flowchart LR
    A["node A ✔<br/>checkpoint saved"] --> B["node B ✔<br/>checkpoint saved"] --> C["node C ✖<br/>crash / timeout / restart"]
    C -.->|"resume same thread"| R["restart from last checkpoint<br/>(node C runs again)"]
    R --> D["node D"] --> E(["END"])
```

Progress is saved as the graph runs, so a failed, interrupted, or restarted run **resumes where it left off** instead of starting over.

---

## What / why

Long-running agents face API failures, deploys, timeouts, and human delays. Durable execution makes them reliable: no lost work, no repeated expensive steps, and pauses that can last days.

## Requirements

| Requirement | Why |
|---|---|
| **Checkpointer** | Saves progress |
| **`thread_id`** | Identifies the run to resume |
| **Idempotent side effects** | A node may run again after a failure |
| **Deterministic / wrapped non-determinism** | Replay must not change recorded results |

## Key API

| Thing | Purpose |
|---|---|
| Checkpointer + thread | Basis for resume |
| Resume by invoking again with the same `thread_id` (input `null` / `Command`) | Continue from the last checkpoint |
| Durability mode (`exit`, `async`, `sync`) | Trade performance vs when checkpoints are written |
| `retryPolicy` on a node | Automatic retries with backoff for transient errors |
| `cachePolicy` on a node | Reuse results of expensive nodes |
| Functional API: `entrypoint` / `task` | Durable workflows written as plain code; `task` results are saved and not redone |
| Pending writes | Successful parallel nodes' results are kept when a sibling fails |

## Durability modes (idea)

| Mode | Trade-off |
|---|---|
| `sync` | Checkpoint written before the next step starts: safest, slowest |
| `async` | Written in the background while the next step runs: faster, small risk window |
| `exit` | Written only when the run exits: fastest, no mid-run recovery |

## When to use / not

| Need | Use |
|---|---|
| Runs longer than a request / may be deployed over | Durable execution (checkpointer + resume) |
| Flaky external APIs | `retryPolicy` |
| Human approval that may take days | Interrupts (sheet 11) on a persistent checkpointer |
| Short, cheap, disposable runs | No checkpointer; keep it simple |
| Heavy side effects (emails, payments) | Idempotency keys, or isolate in their own node/task |

## Gotchas

- **Resume re-runs the interrupted node from its start,** not mid-function. Anything before the failure point in that node repeats.
- **Make side effects idempotent** (idempotency keys, "already sent?" checks), or retries duplicate emails, charges, writes.
- **Wrap randomness and external calls** (time, random, API reads) in nodes/tasks so replays use saved results instead of new values.
- **One side effect per node** keeps recovery clean; checkpoints happen between nodes.
- **In-memory saver isn't durable.** A restart wipes it; use Postgres/SQLite.
- **Fewer, bigger nodes = coarser recovery.** Split long nodes so a failure doesn't redo expensive work.
- **Retries only help transient errors.** Don't retry on validation errors or bad input.
- **Choose durability per risk:** `exit` mode can lose in-flight progress on a crash.
- **Changing graph code between pause and resume** can break an old thread; version carefully.

## Recall questions

1. What two things make a run resumable?
2. Where does execution restart after a crash?
3. Why must side effects be idempotent?
4. What does `retryPolicy` handle, and what does it not?
5. What is the trade-off of `exit` vs `sync` durability?
6. Why wrap non-deterministic calls in tasks/nodes?

<details>
<summary>Answers</summary>

1. A checkpointer and a stable `thread_id`.
2. From the last saved checkpoint: the failed node runs again from its start.
3. Because the node may execute more than once.
4. Transient errors (network, rate limits); not logic or validation errors.
5. `exit` is fastest but can lose mid-run progress; `sync` is safest but slowest.
6. So replay reuses recorded results instead of producing different values.

</details>