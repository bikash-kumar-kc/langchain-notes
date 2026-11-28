# 13 · Streaming Modes (LangGraph)

## Diagram

```mermaid
flowchart LR
    G["graph.stream(input, config, { streamMode })"] --> V["values<br/>full state each step"]
    G --> U["updates<br/>node → its update"]
    G --> M["messages<br/>LLM tokens + metadata"]
    G --> C["custom<br/>your writer events"]
    G --> CK["checkpoints<br/>checkpoint events"]
    G --> TK["tasks<br/>task start/finish"]
    G --> D["debug<br/>checkpoints + tasks"]
```

Sheet 06 covered streaming from the agent side. This sheet is the **graph-level mode reference** plus subgraphs and interrupts.

---

## What / why

Different UIs need different slices of a run: tokens for typing, per-node updates for progress, full state for debugging. Stream modes let you pick exactly what comes out, and combine them.

## Modes

| Mode | Emits | Typical use |
|---|---|---|
| `values` | Entire state after each step | Debugging, simple state viewers |
| `updates` | `{ nodeName: update }` after each node | Progress UI, tool-call steps |
| `messages` | `[messageChunk, metadata]` per token | Chat typing effect |
| `custom` | Whatever you emit with the stream writer | Tool progress, status text |
| `checkpoints` | Checkpoint snapshots as saved | Persistence debugging, time travel UIs |
| `tasks` | Task start/finish with results/errors | Tracing node execution |
| `debug` | Checkpoints + tasks combined | Deep debugging |

Pass one mode or an **array** of modes; with an array, each event arrives tagged with its mode name.

## Key options

| Thing | Purpose |
|---|---|
| `streamMode: "updates"` or `[...]` | Choose modes |
| `subgraphs: true` | Include events from nested subgraphs (tagged with their namespace) |
| Stream writer (config/runtime) | Emit `custom` events from nodes and tools |
| `messages` metadata | Includes node name and other info to filter tokens |
| `__interrupt__` in `updates`/`values` | Signals the run paused for human input |

## When to use / not

| Need | Use |
|---|---|
| Chat UI | `["messages", "updates"]` |
| Long-running tool with progress | `custom` |
| Understand what a step changed | `updates` |
| Inspect whole state evolution | `values` |
| Trace failures/timing per node | `tasks` / `debug` |
| Backend job, only final result | `invoke` |

## Gotchas

- **`messages` includes tokens from every LLM call in the graph.** Filter by node name in the metadata for user-facing text only.
- **`values` repeats the whole state each step;** it gets heavy with long message histories.
- **Array mode changes the event shape** (mode, payload). Handle both shapes in your client code.
- **Subgraph events are hidden by default.** Turn on `subgraphs` and read the namespace to know where an event came from.
- **Interrupts appear in the stream,** not as an exception; check for `__interrupt__` and stop rendering a spinner.
- **`custom` needs the writer.** It's only emitted if your node/tool calls it and the mode is enabled.
- **Token streaming needs a model that supports streaming,** and calls made inside nodes must be streamed through the graph's callbacks (use the graph's config).
- **Mode names/shapes shift across versions.** Log a few raw events before building UI on them.
- **Frontend:** `useStream` consumes these modes; make sure the server streams the modes the hook expects.

## Recall questions

1. Which mode gives per-node changes, and which gives full state?
2. How do you stream from subgraphs?
3. What changes about events when you pass an array of modes?
4. How do you know a run paused for an interrupt?
5. How do you show only the final reply's tokens?
6. Where do `custom` events come from?

<details>
<summary>Answers</summary>

1. `updates` per node; `values` full state.
2. Set `subgraphs: true` and read the namespace on each event.
3. Each event is tagged with its mode name (mode + payload).
4. `__interrupt__` appears in the streamed output.
5. Filter `messages` events by node name in the metadata.
6. Your code, via the stream writer in a node or tool.

</details>