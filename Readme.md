# LangChain + LangGraph Cheat Sheets

Quick-revision notes for the core concepts of LangChain and LangGraph, organized by **what you ask while building**, not by docs sections. All sheets live in [`notes/`](notes/).

## How each sheet is structured

Every sheet uses the same layout, so you always know where to look:

| Block | What it holds |
|---|---|
| **Diagram** | One Mermaid diagram of the concept |
| **What / why** | One line: the problem it solves |
| **Key API** | Only the functions and params you actually use |
| **When to use / not** | Decision table versus the alternatives |
| **Gotchas** | Mistakes you've hit or would likely hit |
| **Recall questions** | 3-7 questions with collapsible answers, for active revision |

## Layers

Read in order the first time. Afterwards, jump to the layer you need.

### Layer 0: Map

| Sheet | Covers |
|---|---|
| [map](notes/map.md) | How LangChain, LangGraph, Agent Server, custom backend, and frontend fit together |

### Layer 1: LangChain (the building blocks)

| # | Sheet | Covers |
|---|---|---|
| 1 | [models-and-messages](notes/models-and-messages.md) | Chat models, message types, tool-call message flow |
| 2 | [tools](notes/tools.md) | Tool definition, schemas, tool calling |
| 3 | [agents](notes/agents.md) | `createAgent`, the agent loop, middleware hooks |
| 4 | [structured-output](notes/structured-output.md) | `withStructuredOutput`, `responseFormat`, strategies |
| 5 | [retrieval-rag](notes/retrieval-rag.md) | Load, split, embed, store, retrieve; 2-step vs agentic RAG |
| 6 | [streaming](notes/streaming.md) | Model and agent streaming, stream modes from the agent side |

### Layer 2: LangGraph (the runtime)

| # | Sheet | Covers |
|---|---|---|
| 1 | [state-and-reducers](notes/state-and-reducers.md) | State schema, reducers, input/output schemas |
| 2 | [nodes-and-edges](notes/nodes-and-edges.md) | Nodes, edges, conditional edges, supersteps |
| 3 | [persistence](notes/persistence.md) | Checkpointers, threads, state history, time travel |
| 4 | [memory](notes/memory.md) | Short-term vs long-term memory, the store |
| 5 | [human-in-the-loop](notes/human-in-the-loop.md) | `interrupt`, `Command({ resume })`, approval patterns |
| 6 | [control-flow](notes/control-flow.md) | `Command`, `Send`, subgraphs, parallelism |
| 7 | [streaming-modes](notes/streaming-modes.md) | Graph-level stream modes, subgraph streaming |
| 8 | [durable-execution](notes/durable-execution.md) | Resuming after failure, retries, durability modes |

### Layer 3: Integration

| # | Sheet | Covers |
|---|---|---|
| 1 | [agent-server-vs-custom-backend](notes/agent-server-vs-custom-backend.md) | Decision table: Agent Server or your own backend |
| 2 | [auth-and-thread-ownership](notes/auth-and-thread-ownership.md) | Auth handlers, thread ownership, transport layer |
| 3 | [frontend-usestream](notes/frontend-usestream.md) | `useStream`, rendering messages and interrupts |

### Layer 4: Patterns

Start with the overview: a decision diagram and a "which pattern for which problem" table. Then one page per pattern (diagram + skeleton).

| Sheet | Pattern |
|---|---|
| [patterns-overview](notes/patterns-overview.md) | Which pattern for which problem, comparison, how patterns combine |
| [react-agent](notes/react-agent.md) | Tool-calling loop |
| [rag-agent](notes/rag-agent.md) | Retrieval as a tool, optional grading and query rewriting |
| [router](notes/router.md) | Classify, then branch |
| supervisor-multi-agent | One coordinator, many specialist agents |
| plan-and-execute | Plan first, then run steps, replan when needed |
| [human-approval-flow](notes/human-approval-flow.md) | Pause for approval before actions |

## Suggested ways to revise

- **Quick refresh (10 min):** read `map`, then skim the "Gotchas" of the layer you're working in.
- **Active recall:** cover the answers and work through each sheet's recall questions.
- **Before building:** read the "When to use / not" table of the relevant sheet to pick the right tool.
- **After a bug:** add the cause to that sheet's "Gotchas".