# Architecture

## Repos

| Repo | Role |
|------|------|
| `Jeeves` | The app shell — UI, services, DI wiring, Sassy Butler + Jotter features, app-specific tool bindings, signing. |
| [`agent-core`](https://github.com/l3ad3r1/agent-core) | The shared engine as Gradle modules (`core:domain`, `core:llm`, `core:tools`, `core:persistence`, `core:memory`, `core:plugin`, `core:settings`, `core:theme`, …). Mapped into the build by `projectDir`; the exact commit is documented in `agent-core.ref` and bumped in the same commit that needs it. |
| `Hermes-Agent-Android` | The public app on the same engine. |

## Layers

```
UI (Compose)  ─►  ViewModels  ─►  domain interfaces
                                   ▲
                          data/*  implementations (Hilt-bound)
                                   │
        ┌──────────────────────────┼───────────────────────────┐
     data/llm                  data/agent                   data/tools
  CloudLlmProvider          AgentRouter                    ~50 Tool impls
  LocalLlmProvider          OrchestratorImpl               ToolRegistry
  HybridLlmRouter           per-role agents                ToolExecutionPolicy
```

## A turn, end to end

1. **`AgentRouter`** → `HeuristicIntentClassifier` (keyword regex) produces a
   `RoutingResult`: `Solo(role)`, `MultiAgent(steps)`, or `Fallback`.
   `DeterministicPhoneCommandRouter` can short-circuit here — a recognised phone
   command (alarm, call, navigate…) runs with no LLM at all.
2. **`OrchestratorImpl.orchestrate()`** turns the routing result into an
   `ExecutionPlan` (`buildPlan`) — one `ExecutionStep` per agent role, ordered.
3. For each step it assembles the messages:
   - a **stable** system message: `agent.systemPrompt` + standing instructions +
     tool-call instruction (this is the cache-friendly prefix);
   - a **per-turn** system message: memory block, skill block, prior-step output;
   - the recent conversation window and the new user message.
4. **`AgentLoopRunner`** runs the model → tool-call → tool-result loop. Each tool
   call passes both gates (see [Tools](Tools)) before it executes. Cross-agent
   context accumulates in a shared `StringBuilder`.
5. The final step's text is the reply; `ResearchAgent` additionally post-processes
   its output.

## Model selection

`HybridLlmRouter` (implements `LlmRouter`) picks the target for each call — see
[Model routing](Model-Routing). The agent layer never names a provider; it asks
the router.

## Persistence

Room database at schema **v23** (conversations, messages, memories, documents,
connectors, agent tasks, Kanban tickets, script plugins, …) with numbered
migrations. Settings are DataStore-backed; secrets are not in DataStore in
plaintext — see [Security & approvals](Security-and-Approvals).

## Background work

`HermesApp.scheduleAmbientWorkers()` enqueues the heartbeat and the presence
beacon on every cold start; the Settings toggles reschedule live. A foreground
service hosts long-running agent tasks and the messaging gateways.
