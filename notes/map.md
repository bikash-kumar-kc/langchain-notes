# 00 · The Map: how everything fits together

## Diagram

```mermaid
flowchart TB
    FE["Frontend (React)<br/>useStream"]

    subgraph A["Path A: Agent Server"]
        AS["Agent Server<br/>threads, runs, assistants,<br/>custom auth, streaming API"]
    end

    subgraph B["Path B: Custom backend"]
        CB["Express / your API<br/>your auth, your SSE,<br/>your checkpointer"]
    end

    G["Your graph<br/>(LangGraph StateGraph or create_agent)"]
    LC["LangChain building blocks<br/>models, messages, tools,<br/>retrievers, middleware"]
    P[("Persistence<br/>checkpointer + store")]
    LS["LangSmith<br/>tracing / evals"]

    FE -->|"SDK / REST + SSE"| AS
    FE -->|"your routes + SSE"| CB
    AS --> G
    CB --> G
    G --> LC
    G --> P
    G -.-> LS
```

**Read it bottom-up:** LangChain gives the parts → LangGraph runs them as a stateful graph → something serves that graph (Agent Server or your backend) → the frontend talks to that server.

---

## What / why (one line each)

| Piece | What it is | Problem it solves |
|---|---|---|
| **LangChain** | Library of building blocks + `create_agent` | Standard interface to models, tools, retrievers; a ready agent loop |
| **LangGraph** | Runtime for stateful, graph-shaped workflows | Control flow, state, persistence, interrupts, streaming |
| **Agent Server** | Hosted runtime that serves your graph over an API | Threads, runs, persistence, streaming, auth without writing the server |
| **Custom backend** | Your own Express (or similar) calling the graph | Full control of routes, auth, DB, transport |
| **useStream** | Frontend hook for streaming + thread state | Messages, loading, interrupts, resume in the UI |
| **LangSmith** | Tracing and evaluation | See every step of a run, debug, test |

## Key relationships

- `create_agent` is built **on top of** LangGraph. It returns a compiled graph.
- LangChain = **what the agent uses** (models, tools). LangGraph = **how it runs** (state, edges, persistence).
- The graph itself is the same in both paths. Only the **serving layer** changes.
- Persistence (checkpointer) is what gives you threads, memory across turns, interrupts, and time travel.

## When to use / not

| Need | Use |
|---|---|
| Quick tool-calling agent | LangChain `create_agent` |
| Custom branching, loops, multi-agent, human approval | LangGraph `StateGraph` |
| Fast path to production API with threads + streaming + auth hooks | Agent Server |
| Existing backend, own DB, own auth, own routes, custom SSE | Custom backend |
| Simple one-shot LLM call or chain | Plain LangChain, no graph needed |

## Gotchas

- **Agent Server handles persistence for you** (Postgres by default). To change the backend, configure it in `langgraph.json` (checkpointer / store keys) rather than compiling a checkpointer into the graph. In a **custom backend** you must compile with one yourself.
- **No `thread_id` in config → no memory.** Both paths need it (`configurable.thread_id`).
- **Interrupts require a checkpointer.** No persistence, no pause/resume.
- **Auth lives in different places:** Agent Server = custom auth handler (+ thread ownership via metadata). Custom backend = your own middleware.
- **Frontend `useStream` talks to the Agent Server protocol.** With a custom backend you need a custom transport that matches what the hook expects.
- Don't confuse the **graph** (your logic) with the **server** (how it is exposed). Debug them separately.

## Used in

- Chat frontend with `useStream` + Agent Server (custom JWT auth, thread ownership) and the Express transport variant
- Jarvis voice assistant (LLM with tools)
- RAG citation project (retrieval layer)

## Recall questions

1. Which layer owns the agent loop, and which owns persistence?
2. What changes between Path A and Path B? What stays identical?
3. Why does an interrupt fail without a checkpointer?
4. Where does auth live in each path?
5. If memory across turns isn't working, what are the first two things to check?

<details>
<summary>Answers</summary>

1. `create_agent` (LangChain) defines the loop; LangGraph's checkpointer owns persistence.
2. Only the serving layer (auth, routes, transport, persistence setup). The graph is identical.
3. Pause/resume needs saved state to resume from; the checkpointer stores it.
4. Agent Server: auth handler. Custom backend: your own middleware.
5. `thread_id` passed in config; a checkpointer attached (or Agent Server running).

</details>