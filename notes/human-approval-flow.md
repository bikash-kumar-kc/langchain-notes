# Pattern: Human Approval Flow

## Diagram

```mermaid
flowchart LR
    M["model proposes<br/>a tool call"] --> A["approval node<br/>interrupt(payload)"]
    A -->|"approve"| T["run the tool"] --> M2["model continues"]
    A -->|"edit"| T2["run tool with edited args"] --> M2
    A -->|"reject + feedback"| M
    M2 --> EN(["END or loop"])
    A -.->|"state saved in checkpointer"| CP[("checkpointer")]
```

The graph **pauses before a risky action**, a human decides, and the run resumes with that decision.

---

## What / why

Agents act in the real world (send emails, pay, delete, deploy). An approval gate keeps a person in control of consequential steps without blocking low-risk ones.

## Skeleton

| Part | Content |
|---|---|
| **State** | `messages` (including the proposed tool call), optional `decision` |
| **Nodes** | `model`, `approval` (calls `interrupt` with the proposed action), `tools`; reject path returns feedback to the model |
| **Edges** | `model → approval` when the call is risky; `approval` routes via `Command({ goto })`: approve → `tools`, edit → `tools` (with changed args), reject → `model` |
| **Resume** | Client sends `Command({ resume: decision })` on the same thread |
| **Requirements** | Checkpointer + stable `thread_id` |
| **Shortcut** | HITL middleware on `createAgent` pauses on chosen tools with approve / edit / reject |

## Decision types

| Decision | Result |
|---|---|
| **Approve** | Run the tool as proposed |
| **Edit** | Run it with the human's modified arguments |
| **Reject (with reason)** | Don't run; send the reason back so the model can adapt |

## Key pieces from other sheets

- `interrupt`, `Command({ resume })`: human-in-the-loop sheet
- Persistence for pause/resume: persistence sheet
- Showing and answering the interrupt in the UI: frontend-usestream sheet
- Who is allowed to approve: auth-and-thread-ownership sheet

## When to use / not

| Use | Don't use |
|---|---|
| Irreversible or costly actions (money, deletion, external messages) | Read-only or harmless tools (approval fatigue) |
| Compliance or audit requirements | Fully autonomous background jobs with no human available |
| Reviewing a plan or draft before continuing | Latency-critical flows |

## Gotchas

- **No checkpointer, no pause.** Interrupts need persistence.
- **The node re-runs from its start on resume;** put side effects after the `interrupt` call, or make them idempotent.
- **Gate by risk,** not every tool: use a list of tools that require approval.
- **Show the human what will happen** (tool name, arguments, target) in the interrupt payload; keep it serializable.
- **Validate the resume value** on the server; it comes from a client.
- **Check who is approving** (permissions), not just that someone sent a resume.
- **Rejected actions need a path back:** feed the reason to the model, or it may retry the same call.
- **Timeouts:** decide what happens if nobody responds (expire the thread, notify, or auto-reject).
- **Multiple pending approvals** (parallel tool calls) need matching resume values.

## Recall questions

1. What three outcomes can a human choose?
2. What two things must exist for the graph to pause and resume?
3. Why put side effects after `interrupt`?
4. What should happen after a rejection?
5. What's the shortcut for agents built with `createAgent`?

<details>
<summary>Answers</summary>

1. Approve, edit, or reject (with a reason).
2. A checkpointer and a stable `thread_id`.
3. The node restarts from the top on resume, so earlier side effects would run twice.
4. The reason goes back to the model so it can adapt instead of repeating the call.
5. HITL middleware configured with the tools that need approval.

</details>