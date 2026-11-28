# 06 · Streaming

## Diagram

```mermaid
flowchart LR
    AG["agent.stream(input, { streamMode })"] --> M{"streamMode"}
    M -->|"updates"| U["State change after each step"]
    M -->|"messages"| T["LLM tokens + metadata"]
    M -->|"custom"| C["Your own events<br/>(writer inside tools/nodes)"]
    M -->|"values"| V["Full state after each step"]
    M -->|"[ ... ]"| MX["Several modes at once"]
```

Streaming = show progress while the run is happening instead of waiting for the final result.

---

## What / why

Agents can take many seconds (model calls, tools, loops). Streaming gives the UI **tokens, step progress, and tool activity** as they happen, so the app feels responsive.

## Levels of streaming

| Level | What you stream | How |
|---|---|---|
| Model | Tokens from one LLM call | `model.stream()` → `AIMessageChunk`s |
| Agent / graph | Steps, tokens, custom events | `agent.stream(..., { streamMode })` |
| Server → client | Transport of those events | SSE / the Agent Server stream / your own transport |

## Stream modes (agent / graph)

| Mode | You get | Use for |
|---|---|---|
| `updates` | Only what each step changed | Progress indicators, tool-call steps |
| `messages` | Token chunks + metadata (which node, etc.) | Typing effect in chat UI |
| `custom` | Anything you emit with the stream writer | Tool progress ("fetching 3/10"), status events |
| `values` | Full state after each step | Debugging, simple state display |
| Array of modes | Several at once | Chat UI: `messages` + `updates` |

## Key API

| Thing | Purpose |
|---|---|
| `model.stream(messages)` | Token stream from a model |
| `AIMessageChunk.concat()` | Accumulate chunks into a full message |
| `agent.stream(input, { streamMode })` | Stream an agent/graph run |
| Stream writer (from config/runtime) | Emit `custom` events from tools/nodes |
| `streamEvents` | Fine-grained event stream (lower level) |
| `useStream` (frontend) | Consumes the stream and exposes messages/state |

## When to use / not

| Need | Use |
|---|---|
| Chat typing effect | `messages` |
| Show "calling tool X..." | `updates` (or `custom`) |
| Long tool with progress | `custom` events |
| Just the final answer, backend job | `invoke`, no streaming |
| Structured output in UI | Stream progress; the object arrives at the end |

## Gotchas

- **Tool-call args stream in pieces.** Don't parse partial JSON; wait for the complete call or accumulate chunks.
- **`messages` mode includes chunks from every LLM call** (including internal ones). Filter by node/metadata to show only the user-facing reply.
- **Accumulate with `.concat()`** to rebuild the full AIMessage for state or history.
- **Streamed content can be a block array** (reasoning + text); render accordingly.
- **Proxies and buffering** can break SSE (compression, nginx buffering, serverless timeouts). Disable buffering and send keep-alives.
- **Cancellation:** handle client disconnects (abort signal) so runs don't continue silently.
- **Errors mid-stream:** the HTTP status is already sent; surface errors as events.
- **Token usage** often only appears in the final chunk (and may need to be enabled per provider).
- **Stream mode names and payload shapes differ between versions;** log a few raw events when wiring up the UI.

## Recall questions

1. Which mode gives the typing effect, and which gives per-step changes?
2. How do you emit progress from inside a tool?
3. Why might `messages` mode show tokens from calls other than the final reply?
4. How do you rebuild a full message from chunks?
5. Name two infrastructure issues that break streaming in production.

<details>
<summary>Answers</summary>

1. `messages` for tokens; `updates` for per-step changes.
2. Use the stream writer and read it via `custom` mode.
3. `messages` mode streams every LLM call; filter by node/metadata.
4. `chunk.concat(next)` repeatedly.
5. Proxy/response buffering and serverless/gateway timeouts (also client disconnect handling).

</details>