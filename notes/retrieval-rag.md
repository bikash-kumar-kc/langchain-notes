# 05 · Retrieval / RAG

## Diagram

```mermaid
flowchart LR
    subgraph IDX["Indexing (offline)"]
        L["Load<br/>document loaders"] --> SP["Split<br/>text splitter"] --> EM["Embed<br/>embedding model"] --> VS[("Vector store")]
    end
    subgraph QRY["Query (runtime)"]
        Q["User question"] --> R["Retriever"]
        VS --> R
        R --> CTX["Relevant chunks"]
        CTX --> LLM["Model + context"]
        Q --> LLM
        LLM --> A["Answer"]
    end
```

RAG = **find relevant text first, then let the model answer using it**.

---

## What / why

Models don't know your private or fresh data. RAG fetches the relevant pieces at query time and puts them in the prompt, so answers are grounded in your documents.

## Pipeline stages

| Stage | Component | Notes |
|---|---|---|
| Load | Document loaders (PDF, web, files...) | Produce `Document { pageContent, metadata }` |
| Split | `RecursiveCharacterTextSplitter` | Chunk size + overlap are the key knobs |
| Embed | Embedding model | Same model for indexing and querying |
| Store | Vector store | `addDocuments`, `similaritySearch` |
| Retrieve | `vectorStore.asRetriever()` | Interface: query in → documents out |
| Generate | Chat model | Stuff context into the prompt |

## Two architectures

| Type | Flow | Use when |
|---|---|---|
| **2-step RAG** | Always retrieve, then generate | Predictable, fast, simple Q&A over docs |
| **Agentic RAG** | Retrieval is a **tool**; the agent decides when/what to search | Multi-step questions, optional retrieval, rewrites, multiple sources |
| Hybrid | Query rewrite → retrieve → validate → answer | Quality-critical systems |

## Key API

| Thing | Purpose |
|---|---|
| `Document` | `pageContent` + `metadata` (source, page, ids) |
| `splitter.splitDocuments(docs)` | Chunk while preserving metadata |
| `vectorStore.addDocuments(chunks)` | Index |
| `vectorStore.similaritySearch(q, k)` | Top-k nearest chunks |
| `asRetriever({ k, filter })` | Retriever with settings |
| Retriever as a tool | Wrap search in `tool(...)` for agentic RAG |
| Metadata filter | Restrict search (user, doc, date) |

## When to use / not

| Situation | Use |
|---|---|
| Private / large / changing knowledge | RAG |
| Small stable context that fits in the prompt | Put it in the prompt |
| Need citations | Keep metadata through the pipeline, return sources |
| Need exact keyword match | Add keyword / hybrid search, not only vectors |
| Needs reasoning over many steps | Agentic RAG |

## Gotchas

- **Chunking decides quality.** Too big = noisy; too small = lost context. Tune size and overlap; split on structure when possible.
- **Same embedding model** for indexing and querying; changing it means re-indexing.
- **Metadata is your citation and filter layer.** Lose it at split time and you lose source tracking and per-user filtering.
- **Retrieved text is untrusted input.** It can contain prompt injection; don't give it authority over instructions or tools.
- **Per-user data needs filters** (or separate collections) so users never see each other's chunks.
- **Top-k is a trade-off:** low k misses answers, high k adds noise and cost.
- **Stale index:** plan for updates and deletions.
- **Retriever returns documents, not an answer.** You still format them into the prompt.
- **Evaluate retrieval separately** from generation; most bad answers are bad retrieval.

## Recall questions

1. List the indexing stages in order.
2. Difference between 2-step and agentic RAG?
3. Why must indexing and query use the same embedding model?
4. What do you lose if the splitter drops metadata?
5. What's the risk in retrieved text, and how do you mitigate it?
6. How do you restrict results to one user's documents?

<details>
<summary>Answers</summary>

1. Load → split → embed → store.
2. 2-step always retrieves first; agentic RAG exposes retrieval as a tool the agent calls when needed.
3. Vectors from different models aren't comparable.
4. Source/citations and the ability to filter.
5. Prompt injection; treat as data, limit tool authority.
6. Metadata filters or separate collections.

</details>