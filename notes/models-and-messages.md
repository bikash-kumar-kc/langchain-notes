# 01 · Models and Messages

## Diagram

```mermaid
sequenceDiagram
    participant App
    participant Model as Chat model
    participant Tool

    App->>Model: [SystemMessage, HumanMessage]
    Model-->>App: AIMessage (tool_calls: [{id, name, args}])
    App->>Tool: run tool with args
    Tool-->>App: result
    App->>Model: history + ToolMessage (tool_call_id = id)
    Model-->>App: AIMessage (final text)
```

A conversation is just a **list of messages**. Every turn appends to that list. The model is a function: `messages in → AIMessage out`.

---

## What / why

- **Chat model**: one uniform interface over any provider (OpenAI, Anthropic, Google...). Swap providers without rewriting your code.
- **Messages**: the standard format for conversation state. LangGraph state, agents, and memory all store and pass these.

## Message types

| Type | Role | Notes |
|---|---|---|
| `SystemMessage` | Instructions / behavior | Usually first; one per conversation |
| `HumanMessage` | User input | Can hold text, images, files |
| `AIMessage` | Model output | Has `content`, `tool_calls`, `usage_metadata`, `response_metadata`, `id` |
| `ToolMessage` | Tool result | **Must** carry `tool_call_id` matching the AIMessage's call |
| `RemoveMessage` | Delete a message by `id` | Used in graph state, not sent to the model |

Dict shorthand also works: `{ role: "user", content: "..." }`.

## Key API

| Thing | Purpose |
|---|---|
| `initChatModel("provider:model")` | Provider-agnostic model init (`init_chat_model` in Python) |
| Provider classes (`ChatOpenAI`, `ChatAnthropic`...) | Direct init with provider-specific options |
| `.invoke(messages)` | One full response → `AIMessage` |
| `.stream(messages)` | Async iterator of `AIMessageChunk` |
| `.batch([...])` | Many inputs in parallel |
| `.bindTools(tools)` | Returns a **new** model that can emit `tool_calls` |
| `.withStructuredOutput(schema)` | Returns a model that returns parsed data (see sheet 04) |
| Init params | `temperature`, `maxTokens`, `timeout`, `maxRetries` |
| `trimMessages` | Cut history to fit a token budget |

## When to use / not

| Situation | Use |
|---|---|
| Single LLM call, no loop | Model directly (`invoke`) |
| Need tools in a loop | Agent (sheet 03), not a hand-written loop |
| Need typed JSON back | `withStructuredOutput`, not prompt-and-parse |
| Long history | `trimMessages` / summarization, not unlimited growth |
| Want provider-specific features | Provider class instead of `initChatModel` |

## Gotchas

- **`content` can be a string or an array of content blocks** (text, image, reasoning, tool use). Don't assume a string when rendering, especially in the frontend.
- **`tool_calls` live on the AIMessage, not in `content`.** Read `message.tool_calls`.
- **`ToolMessage.tool_call_id` must match** the call's `id`, or the provider errors.
- **Every tool call needs a ToolMessage reply** before the next model call, or you get an invalid-history error.
- **Tool-call AIMessages must have `content` as empty or a string when sent back.** The model may return `content` as an array of blocks (e.g. reasoning) alongside `tool_calls`. Strip those blocks (your `stripReasoningMiddleware`) before the history goes back to the model, or the next call throws an exception.
- **`bindTools` returns a new model**; the original is unchanged. Keep the returned one.
- **Streaming chunks are partial.** Combine `AIMessageChunk`s with `.concat()` to get the full message; tool call args arrive in pieces.
- **Token usage** is in `usage_metadata` (input/output/total), not `response_metadata`, which is provider-specific.
- **Not all models support tools, structured output, or images.** Check capabilities before designing around them.
- **`maxRetries` and `timeout` are per model instance.** Set them for production, not defaults.
- **Provider-specific params differ** even through `initChatModel`; unsupported ones may be ignored or error.

## Recall questions

1. What are the four message types and who produces each?
2. Where do you read tool calls from an AIMessage?
3. What links a `ToolMessage` to the call that caused it?
4. Why can't you assume `message.content` is a string?
5. What does `bindTools` return, and what happens if you ignore it?
6. How do you rebuild a full message from stream chunks?
7. Where is token usage found?

<details>
<summary>Answers</summary>

1. System (you), Human (user), AI (model), Tool (your tool execution).
2. `message.tool_calls`.
3. `tool_call_id` equals the call's `id`.
4. It can be an array of content blocks (text, images, reasoning).
5. A new bound model; ignoring it means the original model still can't call tools.
6. `chunk1.concat(chunk2)...`
7. `usage_metadata`.

</details>