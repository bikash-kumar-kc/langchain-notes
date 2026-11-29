# Frontend: `useStream`

## Diagram

```mermaid
flowchart LR
    UI["React component"] -->|"submit({ messages })"| H["useStream hook"]
    H -->|"stream request<br/>(apiUrl + assistantId + threadId + auth)"| SRV["Agent Server /<br/>custom transport"]
    SRV -->|"streamed events"| H
    H --> MSG["messages"]
    H --> LD["isLoading / error"]
    H --> INT["interrupt"]
    H --> VAL["values (full state)"]
    MSG --> UI
    LD --> UI
    INT -->|"component reads stream.interrupt<br/>and renders approve / edit / reject UI"| UI
    VAL --> UI
    UI -->|"user decides: submit(null, { command: { resume } })"| H
```

`useStream` owns the stream lifecycle: it sends input, merges incoming events into React state, and exposes messages, loading, errors, and interrupts. The component reads `interrupt` from the hook, shows the approval UI, and sends the user's decision back through `submit` with a resume command; the hook never resumes by itself.

---

## What / why

Hand-rolling SSE parsing, message merging, cancellation, and interrupt handling is error-prone. `useStream` gives a chat UI the whole loop with a few lines, so you focus on rendering.

## Key options (input)

| Option | Purpose |
|---|---|
| `apiUrl` | Agent Server URL (or your custom backend with a matching transport) |
| `assistantId` | Which graph to run |
| `threadId` / `onThreadId` | Bind to an existing thread / learn the new thread id |
| `messagesKey` | State key that holds messages (default `messages`) |
| Auth headers | Send the user's token with every request |
| Callbacks (`onFinish`, `onError`, `onCustomEvent`, `onUpdateEvent`...) | React to stream events |
| `transport` | `"sse"` (default), `"websocket"`, or an adapter such as `HttpAgentServerAdapter` for a custom backend that implements the Agent Streaming Protocol |

## What the hook returns

| Field | Use |
|---|---|
| `messages` | Render the conversation (including the streaming AI message) |
| `submit(input, options)` | Send a new user message, or resume an interrupt |
| `stop()` | Cancel the current run |
| `isLoading` | Spinner / disable input |
| `error` | Show failures |
| `interrupt` | Pending human-in-the-loop request, if any |
| `values` | Full graph state (for non-message UI) |
| Branching / history helpers | Edit-and-regenerate, state history (when enabled) |

## Common `submit` patterns

| Goal | Call shape |
|---|---|
| Send a message | `submit({ messages: [{ type: "human", content }] })` |
| Choose stream modes / config | Second argument options (`streamMode`, `config`) |
| Optimistic UI | Provide optimistic values so the user's message appears instantly |
| Resume after interrupt | `submit(null, { command: { resume: value } })` |
| Regenerate from a point | Submit with a checkpoint from the metadata/branch |

## Rendering checklist

| Message part | Handle |
|---|---|
| Human message | Plain text (or content blocks with images) |
| AI text | Markdown renderer; content may be a **string or an array of blocks** |
| AI `tool_calls` | Optional "using tool X..." UI |
| Tool messages | Usually hide, or show collapsed results |
| Reasoning blocks | Hide or show separately; don't render as the answer |
| Interrupt | A dedicated approve/edit/reject component |

## When to use / not

| Need | Use |
|---|---|
| React chat on Agent Server | `useStream` |
| Custom backend | `useStream` with a matching transport, or your own fetch + SSE |
| Non-React frontend | The SDK client's `runs.stream` directly |
| Server-rendered one-shot answer | Plain request, no stream |

## Gotchas

- **Create the thread first, then pass `threadId`.** Needed for ownership stamping (see the auth sheet); otherwise the hook may create it implicitly without the owner handler doing what you expect.
- **Auth headers must be configured on the hook's client,** not only on your separate SDK calls.
- **Message content can be a block array.** `message.content` is not always a string; extract text blocks before passing to a markdown renderer.
- **Streaming markdown flickers** (half-written code fences, lists). Use a renderer that tolerates partial markdown and avoid re-parsing heavy content each token.
- **`messages` from other LLM calls:** if your graph has internal model calls, filter what you render or use `messages` metadata to show only the reply.
- **Interrupts need the same thread** and a resume via `command`, not a normal new message.
- **Reconnect and refresh:** after a page reload, rebind to the stored `threadId` so the history reloads from the server.
- **Optimistic messages can duplicate** if ids don't match the server's; give consistent ids or rely on the hook's optimistic option.
- **Stop is client-side cancel;** confirm your server actually aborts the run (especially on a custom backend).
- **Custom transport mismatches** show up as an empty UI with no errors. Log raw events and compare with what the hook expects.
- **Hook options and return shape change across versions;** check the current docs when upgrading.

## Recall questions

1. What four things does `useStream` take care of for you?
2. How do you resume an interrupted run from the UI?
3. Why create the thread before passing `threadId`?
4. Why might `message.content` break a markdown renderer?
5. What's the first debugging step with a custom transport that shows nothing?
6. How do you reload an old conversation after a refresh?

<details>
<summary>Answers</summary>

1. Sending input, streaming and merging events into state, cancellation, and interrupt/state exposure.
2. `submit(null, { command: { resume: value } })` on the same thread.
3. So the server's create handler stamps the owner under the right user before any run.
4. It can be an array of content blocks (text, reasoning, tool use), not a string.
5. Log the raw stream events and compare them to the protocol the hook expects.
6. Bind the hook to the saved `threadId`; history loads from the server's persisted state.

</details>