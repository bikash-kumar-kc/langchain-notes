# Pattern: ReAct Agent

## Diagram

```mermaid
flowchart LR
    ST(["START"]) --> M["model node<br/>(bound to tools)"]
    M -->|"tool_calls present"| T["tools node<br/>(run each call)"]
    T --> M
    M -->|"no tool_calls"| EN(["END"])
```

**Reason + Act loop:** the model decides, calls tools, reads results, and repeats until it can answer.

---

## What / why

The default agent pattern. One model, a set of tools, a loop. Flexible and quick to build; the model chooses the steps.

## Skeleton

| Part | Content |
|---|---|
| **State** | `messages` with the messages reducer |
| **Nodes** | `model` (invoke the tool-bound model), `tools` (execute each tool call, return ToolMessages) |
| **Edges** | `START → model`; conditional from `model`: tool calls → `tools`, otherwise `END`; `tools → model` |
| **Stop condition** | Model returns no tool calls (plus recursion limit as a safety net) |
| **Ready-made** | `createAgent` builds exactly this graph; add middleware for customization |

## Key pieces from other sheets

- Tools and tool calling: tools sheet
- Message history rules: models-and-messages sheet
- Loop hooks and limits: agents sheet
- Memory across turns: persistence + memory sheets

## When to use / not

| Use | Don't use |
|---|---|
| Open-ended tasks, a handful of tools | Fixed pipeline with known steps (plain graph) |
| Prototype fast | Very large tool sets (accuracy drops; use router or supervisor) |
| Tool results decide next steps | Strict step-by-step guarantees or audits |

## Gotchas

- **Runaway loops:** cap with call limits or the recursion limit.
- **Tool descriptions drive behavior;** vague ones cause wrong or missing calls.
- **Context grows each iteration** (tool outputs). Trim, summarize, or return short results.
- **Every tool call needs its ToolMessage** before the next model call.
- **Parallel tool calls** come in one AIMessage; handle all of them.
- **Strip reasoning blocks from tool-call messages** before sending history back (see models-and-messages).
- **Errors in tools:** return a readable error so the model can retry instead of crashing the loop.
- **No checkpointer = no memory** between user turns.

## Recall questions

1. What are the two nodes and the one conditional edge?
2. What ends the loop?
3. Which prebuilt gives you this graph?
4. Why can long runs get worse over time?
5. What must you always send after a `tool_calls` message?

<details>
<summary>Answers</summary>

1. `model` and `tools`; the conditional edge after `model` checks for tool calls.
2. The model returns a message without tool calls.
3. `createAgent`.
4. Tool outputs accumulate in context; quality and cost degrade without trimming.
5. A ToolMessage for each tool call, with the matching `tool_call_id`.

</details>