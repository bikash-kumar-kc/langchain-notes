# 09 · Persistence (Checkpointers and Threads)

## Diagram

```mermaid
flowchart LR
    subgraph T["thread_id = 'abc'"]
        C0["checkpoint 0<br/>input"] --> C1["checkpoint 1<br/>after node A"] --> C2["checkpoint 2<br/>after node B"] --> C3["checkpoint 3<br/>final"]
    end
    CP[("Checkpointer<br/>Memory / SQLite / Postgres")]
    T <--> CP
    C1 -.->|"time travel / fork"| F["new branch<br/>from checkpoint 1"]
```

After every superstep the graph saves a **checkpoint** (a snapshot of state) under a **thread**.

---

## What / why

Persistence gives the graph a memory of the run. It powers: multi-turn conversations, interrupts (pause/resume), fault recovery, and time travel/debugging.

## Core concepts

| Concept | Meaning |
|---|---|
| **Checkpoint** | Snapshot of state + next nodes at a point in the run |
| **Thread** | Ordered series of checkpoints; one conversation/run history, identified by `thread_id` |
| **Checkpointer** | The storage backend that saves and loads checkpoints |
| **State history** | All checkpoints of a thread, newest first |

## Checkpointers

| Backend | Use for |
|---|---|
| In-memory saver | Tests, demos (lost on restart) |
| SQLite saver | Local dev, small apps |
| Postgres saver | Production (call its setup step once to create tables) |
| Agent Server | Built in (Postgres by default); change the backend via `langgraph.json` (MongoDB or custom, alpha) |

## Key API

| Thing | Purpose |
|---|---|
| `compile({ checkpointer })` | Turn persistence on |
| `config.configurable.thread_id` | Which thread to read/write (**required**) |
| `graph.getState(config)` | Current snapshot (values, `next`, metadata) |
| `graph.getStateHistory(config)` | All checkpoints |
| `graph.updateState(config, values)` | Edit state as if a node wrote it |
| `checkpoint_id` in config | Run from a specific past checkpoint |

## When to use / not

| Need | Use |
|---|---|
| Chat that remembers earlier turns | Checkpointer + stable `thread_id` |
| Pause for human input | Checkpointer (required) |
| Debug "why did it do that" | State history / time travel |
| Edit a bad step and replay | `updateState` + resume or fork |
| Remember things across different threads | Store (sheet 10), not a checkpointer |
| Stateless one-shot jobs | No checkpointer |

## Gotchas

- **No `thread_id` → no persistence.** The run won't be saved or resumable.
- **Same `thread_id` = same conversation.** Reusing ids across users leaks history; derive from user + chat and enforce ownership.
- **In-memory saver loses everything on restart.** Use SQLite/Postgres beyond demos.
- **Postgres needs setup** (create tables) before first use.
- **Agent Server provides persistence automatically.** Configure the backend in `langgraph.json`; don't compile a checkpointer into a graph served there.
- **State is serialized.** Non-serializable values (clients, sockets) will fail; keep them out of state.
- **History grows.** Long threads accumulate messages; trim or summarize (sheet 10) and plan retention.
- **Time travel has two uses: replay and fork.** Replay re-runs from a past checkpoint (steps before it are reused, steps after it execute again). Fork changes state at a checkpoint (`updateState`), then resumes, starting a new branch. Past checkpoints are kept in both cases; the previous run's history is not edited in place.
- **Checkpoints store full state per step,** so large state × many steps = big storage.

## Recall questions

1. What is saved at each superstep?
2. What identifies a conversation?
3. Which features break without a checkpointer?
4. Which saver for tests, and which for production?
5. Does `updateState` rewrite history?
6. Persistence across *different* threads needs what?

<details>
<summary>Answers</summary>

1. A checkpoint: state snapshot plus what runs next.
2. `thread_id` in `config.configurable`.
3. Multi-turn memory, interrupts/resume, time travel, fault recovery.
4. In-memory for tests; Postgres (or SQLite for small/local) for production.
5. No. It adds a new checkpoint; history is preserved.
6. A store (long-term memory).

</details>