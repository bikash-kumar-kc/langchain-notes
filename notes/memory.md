# 10 · Memory (Short-term vs Long-term)

## Diagram

```mermaid
flowchart TB
    subgraph ST["Short-term memory"]
        TH["Thread state + messages<br/>saved by checkpointer"]
    end
    subgraph LT["Long-term memory"]
        STORE[("Store<br/>namespace + key → JSON value<br/>shared across threads")]
    end
    U1["Thread A"] --> TH
    U2["Thread B"] --> TH
    U1 -->|"read / write"| STORE
    U2 -->|"read / write"| STORE
```

**Short-term** = what happened in *this* conversation. **Long-term** = facts that should survive *across* conversations.

---

## What / why

Models are stateless. Memory is how the app carries context: the running conversation (short-term) and durable knowledge about users or the domain (long-term).

## Two kinds

| | Short-term | Long-term |
|---|---|---|
| Scope | One thread | Across threads/users |
| Backed by | Checkpointer (state) | Store |
| Typical content | Messages, intermediate results | Preferences, facts, profiles, learned rules |
| Lifetime | Thread's life | Until you delete it |

## Managing short-term memory (context window)

| Technique | How |
|---|---|
| Trim | Keep the last N messages / token budget (`trimMessages`) |
| Delete | `RemoveMessage` on old messages |
| Summarize | Replace old messages with a running summary (summarization middleware) |
| Filter | Pass only relevant messages to the model at call time |

## Long-term memory (Store)

| Concept | Meaning |
|---|---|
| **Namespace** | Tuple path like `[userId, "memories"]` that scopes items |
| **Key** | Item id within a namespace |
| **Value** | JSON document |
| **Search** | Filter by namespace/content; optional **semantic search** with an embeddings index |

## Key API

| Thing | Purpose |
|---|---|
| `compile({ checkpointer, store })` | Attach both |
| `store.put(namespace, key, value)` | Save |
| `store.get(namespace, key)` | Read one |
| `store.search(namespace, { query, filter, limit })` | Find items |
| `store.delete(namespace, key)` | Remove |
| `config.store` / runtime store in nodes and tools | Access the store from inside the graph |
| In-memory store / Postgres store | Dev vs production backends |

## Memory types (what to remember)

| Type | Example |
|---|---|
| Semantic (facts) | "User prefers TypeScript" |
| Episodic (experiences) | Past successful runs/examples |
| Procedural (rules) | Updated instructions or prompts |

## When to use / not

| Need | Use |
|---|---|
| Bot remembers this chat | Checkpointer |
| Bot remembers the user next week, in a new chat | Store |
| Chat too long for context | Trim / summarize |
| Retrieve knowledge docs | RAG (sheet 05), not memory |
| Write memories | "Hot path" (during the run) vs background (after the run); choose by latency vs freshness |

## Gotchas

- **Checkpointer ≠ store.** Different thread, different state; only the store crosses threads.
- **Namespace by user** (e.g. `[userId, ...]`) or memories leak between users. Derive it from authenticated identity, never from model output.
- **Trimming can break message order:** don't cut between an AIMessage's tool calls and their ToolMessages; the history becomes invalid.
- **Summaries lose detail** and can drift; keep recent turns verbatim.
- **In-memory store disappears on restart.** Use a persistent store in production.
- **Deciding what to store is the hard part.** Storing everything adds noise and cost; extract specific facts.
- **Memory is untrusted-ish data.** Stored text can carry injected instructions; treat recalled memories as data.
- **Agent Server provides a store** (Postgres by default). To use your own, configure it via the `store` key in `langgraph.json` (alpha); don't wire it inside graph code.

## Recall questions

1. Which component gives short-term memory? Long-term?
2. What scopes a store item?
3. Name three ways to keep a long thread within the context window.
4. Why can trimming cause an error?
5. How do you stop users seeing each other's memories?
6. Difference between memory and RAG?

<details>
<summary>Answers</summary>

1. Checkpointer; store.
2. Namespace + key.
3. Trim, delete, summarize (or filter).
4. It can separate tool calls from their ToolMessages, leaving an invalid history.
5. Namespace by authenticated user id.
6. Memory = learned/user-specific facts the app writes; RAG = retrieval over an external document corpus.

</details>