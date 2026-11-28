# 04 · Structured Output

## Diagram

```mermaid
flowchart LR
    SCH["Schema<br/>(Zod / Pydantic / JSON Schema)"] --> STR{"Strategy"}
    STR -->|"provider supports native JSON mode"| PS["Provider-native<br/>structured output"]
    STR -->|"otherwise"| TS["Tool-calling<br/>(schema as a tool)"]
    PS --> V["Validated object"]
    TS --> V
```

You give a **schema**; you get back a **validated object** instead of free text.

---

## What / why

Parsing free text is fragile. Structured output makes the model return data matching your schema, so your code can use it directly (forms, extraction, routing, classification, API responses).

## Two places to use it

| Where | How | Result |
|---|---|---|
| Model alone | `model.withStructuredOutput(schema)` | Returns the parsed object directly |
| Agent | `createAgent({ responseFormat: schema })` | Final object in `result.structuredResponse` |

## Strategies

| Strategy | How it works | Use when |
|---|---|---|
| Provider-native | Provider enforces the schema | Model supports it (most reliable) |
| Tool strategy | Schema is exposed as a tool the model must call | Provider lacks native support |

You can pass the strategy explicitly or let LangChain pick based on the model.

## Key API

| Thing | Purpose |
|---|---|
| `withStructuredOutput(schema)` | Structured model |
| `responseFormat` | Agent's final output schema |
| `structuredResponse` | Where the agent's object appears |
| Zod `.describe()` on fields | Field-level instructions to the model |
| Schema types | Zod / Pydantic / dataclass / JSON Schema |

## When to use / not

| Need | Use |
|---|---|
| Extract / classify / route with typed result | Structured output |
| Agent should return a typed final answer | `responseFormat` |
| Model must perform actions with side effects | Tools (sheet 02) |
| Plain chat reply for a human | Normal text |
| Streaming tokens to a UI | Plain text; structured output arrives as a whole object |

## Gotchas

- **Field descriptions are prompts.** Describe each field and use enums for fixed options.
- **Keep schemas simple.** Deep nesting, unions, and many optional fields reduce reliability.
- **Validation can fail.** Handle parse errors; the tool strategy may retry on schema errors.
- **Agent result lives in `structuredResponse`,** not in the last message's text.
- **Not all providers support all schema features** (e.g. certain keywords, strict mode). Test with your model.
- **Don't parse JSON out of text yourself** when this exists.
- **Required vs optional:** make fields optional only if truly optional, or the model may omit them.
- **Raw message may be wanted too** (for token usage or debugging); check the include-raw option if available.

## Recall questions

1. What do you get back from `withStructuredOutput` vs `createAgent` with `responseFormat`?
2. Name the two strategies and when each is used.
3. Where do field-level hints go in a Zod schema?
4. Why prefer this over parsing JSON from text?
5. When would you use a tool instead of structured output?

<details>
<summary>Answers</summary>

1. The parsed object directly vs. the object under `structuredResponse` in the agent result.
2. Provider-native when supported; tool strategy otherwise.
3. `.describe()` on each field.
4. Schema-validated, fewer failures, no brittle parsing.
5. When the model must perform an action or fetch data, not just shape output.

</details>