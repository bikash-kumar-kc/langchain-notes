# 11 · Human-in-the-Loop (Interrupts)

## Diagram

```mermaid
sequenceDiagram
    participant UI as Frontend
    participant G as Graph
    participant CP as Checkpointer

    UI->>G: invoke(input, thread_id)
    G->>G: node calls interrupt(payload)
    G->>CP: save state (paused)
    G-->>UI: result with __interrupt__ = payload
    Note over UI: human reviews / approves / edits
    UI->>G: invoke(Command({ resume: value }), same thread_id)
    G->>CP: load state
    G->>G: node restarts, interrupt() returns value
    G-->>UI: continues to final result
```

`interrupt()` **pauses the graph and waits**; `Command({ resume })` **continues it** with the human's answer.

---

## What / why

Lets a person approve, reject, edit, or supply input mid-run: before dangerous tool calls, to confirm plans, or to collect missing information.

## Key API

| Thing | Purpose |
|---|---|
| `interrupt(value)` | Pause inside a node; `value` is shown to the caller. Returns the resume value when continued |
| `new Command({ resume: x })` | Continue the run; `x` becomes the return value of `interrupt()` |
| `__interrupt__` | Field in the result/stream carrying the pending interrupt payload(s) |
| Same `thread_id` | Required to resume the right run |
| `interruptBefore` / `interruptAfter` | Static breakpoints at compile/run time (mainly debugging) |
| HITL middleware (agents) | Pause on selected tool calls: approve / edit / reject |

## Common patterns

| Pattern | Flow |
|---|---|
| **Approve / reject** | Interrupt with the proposed action; resume with yes/no; route with `Command({ goto })` |
| **Edit then continue** | Interrupt with a draft; resume with the edited version |
| **Review tool call** | Interrupt before executing a tool; resume with approve/edit/reject |
| **Collect input** | Interrupt with a question; resume with the answer |

## When to use / not

| Need | Use |
|---|---|
| Human decision at a specific point | `interrupt()` in a node |
| Approval for specific tools in an agent | HITL middleware |
| Step through a graph while debugging | Static breakpoints |
| Fully automatic flow | No interrupts |
| Wait days for a response | Interrupts + persistent checkpointer |

## Gotchas

- **Checkpointer is mandatory.** No persistence, no pause/resume.
- **Same `thread_id` on resume.** A different thread starts a new run instead.
- **The node re-runs from its start on resume.** Code before `interrupt()` executes again, so keep it idempotent or put side effects *after* the interrupt.
- **Multiple interrupts in one node are matched by order.** Don't reorder or conditionally skip them between runs.
- **Interrupt payload must be serializable** (JSON-like): it's stored and sent to the client.
- **Don't wrap `interrupt()` in try/catch** that swallows it; it works by raising a special exception.
- **Parallel interrupts:** several nodes can interrupt in one step; resume each correctly.
- **The frontend must render the interrupt** and send the resume command; plan this UI (e.g. `useStream` exposes the interrupt).
- **Validate resume values** from the client; treat them as untrusted input.

## Recall questions

1. What two things are needed to pause and resume?
2. What does `interrupt()` return when the graph resumes?
3. Why can side effects before `interrupt()` run twice?
4. How does the client see the pending question?
5. When use static breakpoints instead of `interrupt()`?
6. Why not catch all exceptions around `interrupt()`?

<details>
<summary>Answers</summary>

1. A checkpointer and a stable `thread_id`.
2. The value passed in `Command({ resume })`.
3. Resume re-executes the node from its beginning.
4. Through `__interrupt__` in the result/stream.
5. Debugging or stepping through, not product flows.
6. It's implemented via an exception; swallowing it prevents the pause.

</details>