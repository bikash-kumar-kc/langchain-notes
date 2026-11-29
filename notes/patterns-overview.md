# Patterns Overview: Which Pattern for Which Problem

## Decision diagram

```mermaid
flowchart TB
    Q["What is the task?"] --> A{"Model must choose<br/>tools / steps itself?"}
    A -->|"no, fixed steps"| W["Plain workflow graph<br/>(no agent)"]
    A -->|"yes"| B{"One set of tools<br/>is enough?"}
    B -->|"yes"| R["react-agent"]
    B -->|"needs documents"| RG["rag-agent"]
    B -->|"too many tools /<br/>distinct domains"| C{"Who decides<br/>the domain?"}
    C -->|"classify once, then branch"| RT["router"]
    C -->|"coordinator re-decides<br/>each step"| SV["supervisor-multi-agent"]
    B -->|"long multi-step goal<br/>needing a plan"| PE["plan-and-execute"]
    R -.->|"risky actions"| HA["human-approval-flow"]
    RG -.->|"restricted sources /<br/>answers needing review"| HA
    SV -.-> HA
    PE -.-> HA
```

Start with the **simplest** pattern that works. Move right only when a limit blocks you.

---

## Chooser table

| Problem | Pattern | Why |
|---|---|---|
| General assistant with a few tools | [react-agent](react-agent.md) | Model loops: think, call tool, observe, answer |
| Answers must come from your documents (add [human approval](human-approval-flow.md) for restricted sources or answers that need review) | [rag-agent](rag-agent.md) | Retrieval as a tool (or graded retrieve loop), with an optional approval gate |
| Requests fall into known categories (billing, tech, sales) | [router](router.md) | Classify once, send to a specialist path |
| Several specialist agents must collaborate | [supervisor-multi-agent](supervisor-multi-agent.md) | A coordinator delegates and collects results |
| Long, multi-step task with dependencies | [plan-and-execute](plan-and-execute.md) | Plan first, run steps, replan when needed |
| Actions with side effects (send, pay, delete) | [human-approval-flow](human-approval-flow.md) | Pause for approve / edit / reject |

## Comparison

| Pattern | Who controls the flow | Model calls | Predictability | Typical cost |
|---|---|---|---|---|
| react-agent | Model, every step | Many | Low | Medium |
| rag-agent | Model (tool) or fixed graph | 1 to many | Medium | Medium |
| router | Fixed graph after one classification | 1 + specialist | High | Low |
| supervisor-multi-agent | Supervisor model | Many (each worker too) | Low | High |
| plan-and-execute | Planner, then fixed loop | Plan + steps + replan | Medium | Medium to high |
| human-approval-flow | Human at gates | Same as base pattern | High at the gate | Same + wait |

## How patterns combine

- **Router in front of agents:** classify, then each branch is an agent with its own tools, prompt, and (if needed) documents.
- **Supervisor with RAG worker:** one worker is a rag-agent, others use other tools.
- **Any pattern + human approval:** add an interrupt before the risky tool call. For a RAG agent that means before retrieving from a restricted source, or before a sensitive answer is released.
- **Plan-and-execute where each step is run by an agent:** the executor delegates a step to an agent with whatever tools or documents that step needs.

## General gotchas

- **Don't start with multi-agent.** More agents = more cost, latency, and failure modes. Prove a single agent fails first.
- **Fewer tools per agent** usually beats a bigger prompt; split by domain when tools exceed what the model selects reliably.
- **Every loop needs an exit:** step limits, recursion limit, or an explicit finish condition.
- **State design matters more than prompts:** decide what each node reads and writes (see the state-and-reducers sheet).
- **Persistence is required** for interrupts and multi-turn memory (see persistence).
- **Retrieved or fetched content is untrusted** (documents, web pages, tool outputs): it can carry hidden instructions. Keep tools least-privilege and gate side effects (see the rag-agent sheet).
- **Evaluate each pattern's weak point:** routing accuracy (router), retrieval quality (RAG), plan quality (plan-and-execute), handoff loops (supervisor).

## Recall questions

1. Which patterns put the model in charge of every step?
2. When is a router better than a supervisor?
3. Name two ways patterns combine.
4. What's the first thing to try before multi-agent?
5. Which pattern needs a checkpointer by definition?

<details>
<summary>Answers</summary>

1. react-agent and supervisor-multi-agent (the supervisor decides each delegation).
2. When categories are known up front and one classification is enough: cheaper and more predictable.
3. Router in front of agents; any pattern plus an approval interrupt; supervisor with a RAG worker; plan-and-execute with agent steps.
4. A single agent with well-described tools (possibly with fewer tools or better prompts).
5. human-approval-flow (interrupts need persistence).

</details>