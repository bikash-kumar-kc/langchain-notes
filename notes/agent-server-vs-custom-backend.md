# Agent Server vs Custom Backend

## Diagram

```mermaid
flowchart TB
    FE["Frontend (useStream)"]

    subgraph A["Path A: Agent Server"]
        direction TB
        AS["langgraph.json<br/>graphs + auth + env"] --> API["Built-in API<br/>assistants, threads, runs, store"]
        API --> PA["Persistence + streaming<br/>handled for you"]
    end

    subgraph B["Path B: Custom backend (Express)"]
        direction TB
        RT["Your routes<br/>+ auth middleware"] --> CG["Compiled graph<br/>+ your checkpointer / store"]
        CG --> TR["Your transport<br/>(SSE) + thread ownership"]
    end

    FE -->|"SDK client, native protocol"| A
    FE -->|"custom transport"| B
```

Same graph, two ways of **serving** it. You choose how much infrastructure you want to own.

---

## What / why

- **Agent Server** runs your graph behind a ready-made API (assistants, threads, runs, streaming, persistence, store, cron). You configure it; you don't write the server.
- **Custom backend** embeds the compiled graph in your own server. You write auth, persistence wiring, and an implementation of the **Agent Streaming Protocol** (a commands endpoint plus an SSE stream endpoint) that the frontend adapter expects, not just ad-hoc routes.

## Comparison

| Aspect | Agent Server | Custom backend |
|---|---|---|
| Setup | `langgraph.json` + `langgraph dev` locally | Your own Express app |
| API | Built-in (threads, runs, assistants, store, cron) | You implement the protocol endpoints (and any extra routes) |
| Persistence | Built in (Postgres-backed checkpointer and store by default); you **configure the backend** in `langgraph.json` instead of compiling one in code | You compile with a checkpointer (Postgres) and a store in code |
| Streaming | Built-in, all stream modes | You implement the Agent Streaming Protocol: translate `graph.stream` output into protocol events over SSE |
| Auth | Auth handlers (`authenticate` + `on` handlers) | Your middleware |
| Thread ownership | Metadata stamped/filtered by handlers | Your DB table + checks |
| Interrupts / resume | Built in via runs + `Command` | You expose resume endpoints |
| Frontend | `useStream` works natively | `useStream` with the stock `HttpAgentServerAdapter`, pointed at your protocol endpoints |
| Control | Convention over configuration | Full |
| Fits when | Agent-centric product, fast path | Existing backend, custom DB/auth/routes |

## Key pieces (Agent Server)

| Thing | Purpose |
|---|---|
| `langgraph.json` | Maps graph ids to files, points to auth file, env, dependencies |
| `langgraph dev` | Local dev server (default port 2024), hot reload, in-memory persistence |
| Assistant id | Name (graph id) you target from the client |
| SDK `Client` | `threads.create`, `runs.stream`, `threads.getState` ... |
| Deployment (Docker / platform) | Production hosting; uses a real database |
| `checkpointer` key in `langgraph.json` | Choose the checkpoint backend: Postgres (default; custom instance via `POSTGRES_URI_CUSTOM`), MongoDB, or a custom `BaseCheckpointSaver` (alpha; validate it with the conformance suite) |
| `store` key in `langgraph.json` | Point to an async context manager yielding your own `BaseStore` (alpha); it **replaces** the built-in Postgres store |
| TTL config | Expire old checkpoints and store items |
| Cron jobs (`/runs/crons`) | Schedule recurring runs of an assistant, either on new threads or on one specific thread; needs `schedule` + `assistant_id` |

## Key pieces (custom backend)

| Thing | Purpose |
|---|---|
| Compile with `checkpointer` + `store` | Persistence you own |
| `config.configurable.thread_id` | Per request, derived from the authenticated user + chat |
| `graph.stream(...)` → protocol events → SSE | Stream to the browser in the format the adapter expects |
| Commands handler | Handles start-run, interrupt resume (`Command({ resume })`), state, and cancel commands |
| Ownership table | Maps `thread_id` → user id; check on every request |

## Implementing the Agent Streaming Protocol (custom backend)

```mermaid
sequenceDiagram
    participant FE as useStream + HttpAgentServerAdapter
    participant BE as Your backend
    participant G as Compiled graph

    FE->>BE: POST /commands (run.start, thread_id, input)
    BE-->>FE: CommandResponse (or ErrorResponse)
    FE->>BE: POST /stream (SubscribeParams: channels, since?)
    BE->>G: graph.stream(...)
    G-->>BE: chunks / updates / interrupts
    BE-->>FE: SSE frames: data = JSON protocol event, id = event_id / seq
    Note over FE,BE: interrupt resume, cancel, state = more commands
```

The browser keeps the **stock adapter**; your server speaks the **protocol it expects**. Re-implementing "just routes" with your own event shapes is the common way to end up with a blank UI.

| Piece | What you implement |
|---|---|
| **Frontend wiring** | `useStream({ transport })` with `HttpAgentServerAdapter` configured with `apiUrl`, `threadId`, `paths` (`commands`, `stream`), and `defaultHeaders` (auth) |
| **`POST` commands endpoint** | Receives protocol Command objects (start run, resume interrupt, state commands, cancel); returns a `CommandResponse` or an `ErrorResponse` as normal JSON |
| **`POST` stream endpoint** | Body is `SubscribeParams`: the `channels` to subscribe to (`values`, `messages`, `updates`, `checkpoints`, `tasks`, `tools`, `custom`) and an optional `since` sequence number for replay; returns a **filtered SSE stream** |
| **SSE framing** | Each frame's `data:` is one JSON protocol event, kept intact; mirror `event_id` / `seq` into the SSE `id:`; headers `content-type: text/event-stream`, `cache-control: no-cache` |
| **Custom events** | The method `custom` is reserved; normalize your own event types into the custom envelope server-side (frontend reads them with `useExtension` / `useChannel`) |
| **Auth + ownership** | Verify the token on both endpoints; check thread ownership on every command and subscribe |
| **Replay** | Keep recent events per run so a reconnect with `since` can resume without gaps |

Notes:
- Each call to the stream endpoint is its own SSE connection, filtered by the channels requested.
- Use SSE (with a fetch override for headers) when you need header-based auth; browsers can't attach custom headers to a plain WebSocket.
- Reference example: the `react-custom-transport` app in the streaming cookbook (a Hono server serving protocol events).
- Source: LangChain Reference, [useStream transports](https://reference.langchain.com/javascript/langchain-react/transports). The protocol is recent and evolving, so check it against your installed versions.

## When to use / not

| Situation | Choose |
|---|---|
| Building a chat/agent product quickly | Agent Server |
| Want `useStream` with no glue code | Agent Server |
| Need threads, interrupts, time travel without building them | Agent Server |
| Agent is one small feature in a larger existing API | Custom backend |
| Strict control of DB schema, routes, billing, rate limits | Custom backend |
| Mixing non-agent business logic in the same service | Custom backend |
| Not sure | Start with Agent Server; move to custom only when a limit blocks you |

## Gotchas

- **Don't pass a checkpointer to a graph served by Agent Server.** It supplies persistence; your own conflicts with it.
- **Custom backend: no checkpointer means no memory and no interrupts.** You must compile with one.
- **Configure persistence in `langgraph.json`, not by passing a checkpointer in graph code.** The server manages it; a checkpointer compiled into the graph is not the supported way, and a GitHub issue reports `langgraph dev` ignoring it and running in memory.
- **`langgraph dev` runs an in-memory runtime** (state is lost on restart, and memory grows with conversations): development only. Deployments use Postgres by default.
- **Postgres is still required** for threads, runs, assistants, and crons, even with a MongoDB or custom checkpointer.
- **Custom checkpointers and stores are alpha** and can change between minor versions.
- **Auth and ownership are your job in both paths,** just in different places (handlers vs middleware).
- **Implement the protocol, don't invent one.** Wrong event shapes, or splitting protocol fields across SSE `event:` names and JSON, show up as a silent empty UI. Log the raw frames first and compare with the adapter's expectations.
- **Mirror `event_id` / `seq` into the SSE `id:`** so reconnects and replay (`since`) work.
- **SSE through proxies:** disable buffering and compression, send keep-alives, and watch gateway timeouts.
- **Same graph code, different config.** Keep graph code free of server concerns so both paths work.
- **Thread ids from the client are untrusted.** Verify they belong to the caller in a custom backend.
- **Don't reimplement the Agent Server** by accident: if you end up writing threads, runs, and resume routes, reconsider path A.

## Recall questions

1. What stays identical between the two paths? What differs?
2. Who provides persistence in each path?
3. Which path gives `useStream` for free?
4. What must a custom backend implement for interrupts to work?
5. Why is `langgraph dev` not a production setup?
6. Name two reasons to pick a custom backend.
7. Which two endpoints does a custom backend implement for the stock adapter, and what does each accept and return?

<details>
<summary>Answers</summary>

1. The graph is identical; the serving layer (API, auth, persistence wiring, transport) differs.
2. Agent Server provides it (Postgres by default; you pick or replace the backend via `langgraph.json`); in a custom backend you attach a checkpointer/store in code yourself.
3. Agent Server.
4. A checkpointer, a stable `thread_id`, and a commands handler that accepts the resume command.
5. It uses development-grade (in-memory) persistence and tooling.
6. Existing backend integration; full control of routes, DB, auth, billing, or rate limits.
7. A commands endpoint (takes protocol Commands such as start run, resume, cancel; returns a CommandResponse or ErrorResponse as JSON) and a stream endpoint (takes `SubscribeParams` with channels and optional `since`; returns a filtered SSE stream whose `data:` is a JSON protocol event).

</details>