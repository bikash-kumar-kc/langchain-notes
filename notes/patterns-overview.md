# Pattern: Plan-and-Execute

## Diagram

```mermaid
flowchart LR
    ST(["START"]) --> P["planner<br/>(makes a step list)"]
    P --> E["executor<br/>(runs the next step)"]
    E --> RP{"replan / finished?"}
    RP -->|"more steps"| E
    RP -->|"plan changed"| P2["replanner<br/>(update the plan)"] --> E
    RP -->|"done"| F["final answer"] --> EN(["END"])
```

**Plan first, then execute step by step, and replan when results change things.**

---

## What / why

For long tasks with dependencies, planning up front gives structure, lets you use a cheaper model for execution, and avoids the agent wandering. Replanning adapts when a step fails or reveals new information.

## Skeleton

| Part | Content |
|---|---|
| **State** | `input`, `plan` (list of steps), `past_steps` (appended with a reducer), `response` |
| **Nodes** | `planner` (structured output: list of steps), `executor` (does the first remaining step, often by delegating to an agent with the tools or documents that step needs), `replanner` (decides: final answer or updated plan) |
| **Edges** | `START → planner → executor`; after `executor`, `replanner`; conditional: more steps → `executor`, finished → `END` |
| **Stop condition** | Replanner returns a final response, or a step limit is hit |

## Key pieces from other sheets

- Plan as typed output: structured-output sheet
- `past_steps` accumulation: state-and-reducers sheet
- Executor as an agent: agents sheet and the agent patterns (react-agent, rag-agent)
- Long runs surviving failures: durable-execution sheet

## When to use / not

| Use | Don't use |
|---|---|
| Multi-step goals with clear sub-tasks (research reports, data pipelines) | Short tasks (ReAct is simpler) |
| Want a visible, reviewable plan | Highly exploratory tasks where plans can't be made up front |
| Strong planner model plus cheaper executor | Latency-sensitive chats |

## Gotchas

- **Bad plans poison everything.** Use a strong planner model and clear instructions (granular, ordered, independent steps).
- **Replanning is essential,** not optional: results often invalidate the plan.
- **Reducer for `past_steps`** or each step overwrites the previous record.
- **Keep the plan in state, not only in messages,** so nodes can read and edit it.
- **Cap steps and replans** to avoid endless plan churn.
- **Executor context:** give it the current step plus only relevant past results, not everything.
- **Human review fits well:** interrupt after planning so a person can approve or edit the plan (see human-approval-flow).
- **Steps can run in parallel** when independent (`Send`); join results with a reducer.
- **Checkpoint long runs;** a failure in step 7 shouldn't redo steps 1 to 6.

## Recall questions

1. What are the three model roles?
2. Why keep `past_steps` with a reducer?
3. When does the loop end?
4. Where is a good place for human approval?
5. Why is this pattern better than ReAct for long tasks?

<details>
<summary>Answers</summary>

1. Planner, executor, replanner.
2. To accumulate step results instead of overwriting them.
3. When the replanner returns a final response (or a limit is reached).
4. After the planner, before execution.
5. Explicit structure, adaptable plan, cheaper execution, and less wandering.

</details>