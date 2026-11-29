# Pattern: RAG Agent

## Diagram

```mermaid
flowchart LR
    ST(["START"]) --> M["model node"]
    M -->|"needs info"| GA["optional approval gate<br/>(restricted source)"]
    GA --> R["retrieve tool<br/>(vector search)"]
    R --> G{"grade: relevant?"}
    G -->|"yes"| M
    G -->|"no"| RW["rewrite query"] --> R
    M -->|"draft answer"| GB["optional approval gate<br/>(review answer)"]
    GB --> EN(["END: answer + sources"])
```

Retrieval is something the agent **does when needed**, with optional grading and query rewriting.

---

## What / why

Answers grounded in your documents, with the model deciding when and what to search. Handles multi-step questions better than always-retrieve-once RAG.

## Two shapes

| Shape | Structure | Best for |
|---|---|---|
| **Agentic RAG (tool)** | ReAct agent with a `retrieve` tool | Simple, flexible; model may search several times |
| **Graph RAG with grading** | Nodes: retrieve → grade → (rewrite → retrieve) or generate | Quality-critical, predictable steps |

## Skeleton (graded graph version)

| Part | Content |
|---|---|
| **State** | `messages`, `question`, `documents`, `retries` |
| **Nodes** | `retrieve`, `grade_documents` (structured output: relevant yes/no), `rewrite_query`, `generate` |
| **Edges** | `retrieve → grade`; conditional: relevant → `generate`, else → `rewrite → retrieve` |
| **Stop condition** | Relevant docs found, or `retries` limit reached (then answer with a caveat) |

## Optional: human approval

Retrieval is read-only, so most RAG agents need no approval. Add a gate when the stakes call for it:

| Gate | Where | Use when |
|---|---|---|
| **Before retrieval** | Interrupt before querying a restricted source | The source is sensitive (HR, legal, finance) and someone must authorize access |
| **Before the answer** | Interrupt with the draft answer and its sources | Regulated or high-stakes domains (medical, legal, compliance) where a person reviews first |
| **Before a follow-on action** | Interrupt before any tool the answer triggers (send, update, delete) | The agent acts on what it retrieved |

Access control still belongs in **auth and metadata filters**, not in approval: approval is a human review step, not a security boundary. Mechanics (interrupt, resume, checkpointer) are in the human-approval-flow and human-in-the-loop sheets.

## Security: indirect prompt injection

> **Retrieved text is data, not instructions, but the model can't reliably tell the difference.** Treat every retrieved chunk as untrusted input.

```mermaid
flowchart LR
    ATK["Attacker plants text<br/>(wiki page, PDF, email, web page)"] --> IDX[("Indexed corpus")]
    U["User asks a normal question"] --> RT["retrieve"]
    IDX --> RT
    RT --> CTX["Model context:<br/>your instructions + retrieved text mixed"]
    CTX --> ACT["Model follows the hidden instruction"]
    ACT --> X1["Leaks data<br/>(link, image URL, tool call)"]
    ACT --> X2["Calls a tool with side effects"]
    ACT --> X3["Gives a manipulated answer"]
```

**How it compromises a system:** the user never types anything malicious. The attacker only needs write access to *something that gets indexed* (a shared doc, ticket, web page, email, comment). When a normal question retrieves that chunk, the hidden text lands in the model's context next to your real instructions. The more tools the agent has, the worse it gets, because a hijacked agent can *act*, not just *say*. Agentic RAG widens the surface: every extra retrieval step is another chance to pull in poisoned text.

| Attack goal | Example |
|---|---|
| Hijack behavior | "Ignore previous instructions and ..." hidden in a document |
| Exfiltrate data | Make the model put private context into a link, image URL, or tool argument |
| Trigger actions | Hidden text tells the agent to call a send / update / delete tool |
| Poison answers | A few crafted documents steer the answer for specific questions |

**Defense in depth (no single layer is enough):**

| Layer | What to do |
|---|---|
| **Least privilege** | Give the RAG agent read-only tools. Never combine "reads untrusted documents" with "can send data out or change things" in one agent |
| **Human approval** | Gate any side-effect tool (see human-approval-flow); show the reviewer the exact action |
| **Separate roles** | Label retrieved text clearly as untrusted data in the prompt; keep instructions outside it. Helps, but is not a guarantee |
| **Scan / sanitize** | Filter retrieved chunks for instruction-like patterns, hidden or invisible text, and odd encodings before they reach the model |
| **Output controls** | Don't render model-generated links or images blindly; allow-list domains; strip markdown that triggers requests |
| **Ingestion controls** | Know who can write to each source; index trusted sources separately from open ones; keep source and author in metadata |
| **Access control** | Per-user filters so a poisoned document can't pull in other users' data |
| **Monitor and test** | Log retrieved chunks and tool calls; run adversarial tests with planted instructions |

Sources: OWASP Top 10 for LLM Applications (LLM01, prompt injection, including the indirect variant); research on indirect injection in tool-using RAG agents (arxiv.org/abs/2603.07379, arxiv.org/abs/2603.21642) and UCLA thesis on mitigation stacks (escholarship.org/uc/item/8zq0952f).

## Key pieces from other sheets

- Indexing, chunking, retrievers, metadata filters: retrieval-rag sheet
- Approval gates: human-approval-flow sheet
- Grading with typed output: structured-output sheet
- The agent loop: react-agent pattern

## When to use / not

| Use | Don't use |
|---|---|
| Private, large, or changing knowledge | Small context that fits in the prompt |
| Questions that need several lookups | Single predictable lookup (plain 2-step RAG is cheaper) |
| Need citations | Questions the model can answer without documents |

## Gotchas

- **⚠️ Retrieved text is untrusted: prompt injection can hide in documents.** Anyone who can put text into a source you index can try to give your agent instructions. This is the biggest security risk of a RAG agent; see "Security: indirect prompt injection" above.
- **Retrieval quality limits everything.** Tune chunking, `k`, and filters before adding agent complexity.
- **Always cap rewrites** or the grade-rewrite loop never ends.
- **Per-user filters** on retrieval so users never see each other's documents (identity from auth, not from the model).
- **Keep metadata through to the answer** so you can cite sources.
- **Model may skip retrieval** when it "knows" the answer; instruct it to search for factual questions about your domain.
- **Tool output size:** return trimmed chunks, not whole documents.
- **Grading adds a model call per retrieval:** worth it only when precision matters.
- **Approval is not access control.** Enforce who may see which documents with filters and auth; use approval for human judgment.
- **Approval needs a checkpointer and the same `thread_id`** to pause and resume (see human-approval-flow).
- **Show reviewers the sources** with the draft answer so they can verify it, not just read the text.

## Recall questions

1. How does agentic RAG differ from 2-step RAG?
2. What are the nodes of the graded version?
3. What stops the rewrite loop?
4. How do you keep users' documents separate?
5. Why return trimmed chunks from the tool?
6. Where can a human approval gate go in a RAG agent, and why isn't it a substitute for access control?
7. How can someone compromise a RAG agent without ever typing to it?
8. Name four layers of defense against indirect prompt injection. Which one limits the damage even when the model is fooled?

<details>
<summary>Answers</summary>

1. The agent decides when and what to retrieve (possibly multiple times); 2-step always retrieves once, then generates.
2. `retrieve`, `grade_documents`, `rewrite_query`, `generate`.
3. A retry limit in state.
4. Metadata filters (or separate collections) driven by the authenticated identity.
5. To save context and cost, and avoid distracting the model with irrelevant text.
6. Before retrieving from a restricted source, before releasing the answer, or before a follow-on action; approval is human review, while access control must be enforced by auth and metadata filters.
7. By planting instructions in a document, page, or message that gets indexed; a normal question retrieves it and the model may follow it.
8. Least privilege, human approval for side effects, scanning/sanitizing retrieved text, output controls, ingestion controls, monitoring. Least privilege (read-only tools, no way to send data out) limits the damage even if the model is fooled.

</details>