# Model routing

Every LLM call goes through `HybridLlmRouter` (`LlmRouter`). The agent layer
never picks a provider — it asks the router for a target.

## Order of preference

1. **Cloud, ranked.** Every enabled provider profile is scored by a
   `QualityAwareLlmRoutingPolicy` on quality, cost and latency. The highest-ranked
   configured provider wins; on failure the router falls through the ranked list.
2. **On-device.** Only when every cloud provider is unavailable (or cloud routing
   is off) does `LocalLlmProvider` run — Llama 3.2 1B, or any `.gguf` the user
   picked, through the pinned `llama.cpp` submodule (arm64-v8a).

The on-device model is a *fallback*, not a first choice — it is not selected ahead
of an available cloud provider even for structured tool tasks.

## Primary vs specialist

Two cloud slots: a fast **primary** and a stronger **specialist**
(`@Named("cloudAux")`). Routing sends simple turns to the primary and
reasoning-heavy turns to the specialist. Aliases override it:

| Alias | Effect |
|-------|--------|
| `ultrabrain` | Force the specialist cloud model. |
| `quick` | Force the fast path (primary or on-device). |

## Providers

Add one in **Settings → Assistant → Providers**. Presets: OpenAI, OpenRouter
(OAuth), Nous (OAuth), Gemini, Groq, DeepSeek — plus a **Custom** option for any
OpenAI-compatible `/v1` endpoint (Ollama, vLLM, LM Studio, a remote gateway).
Models are discovered from the provider's `/models` endpoint. Keys are entered
in-app and encrypted (see [Security & approvals](Security-and-Approvals)); nothing
is baked into the build.

`CloudLlmProvider` speaks the OpenAI Chat Completions API with real SSE
streaming. Nous/Hermes-family models emit tool calls as text tags rather than
structured `tool_calls`; the fallback parser handles that.

## Reasoning effort

Set from the chat composer (minimal / low / medium / high) and persisted as a
global default; a provider profile can override it. It maps to the provider's
reasoning-effort / thinking-budget parameter and is ignored by models that don't
support one.

## Provider-side prompt caching

The system prompt is split into a **stable prefix** (persona + tool-call
instruction + standing instructions) and a **per-turn** message (memory, skills,
prior-step output). OpenAI, Gemini 2.5 and DeepSeek cache the longest stable
prefix automatically, so warm conversations pay the discounted cached rate for
the big shared chunk. Agent prompts also carry no tool catalogue prose — the
function schema is the single source of truth — which removed ~1.7K tokens/turn.

## On-device caps

`buildLocalPrompt` caps the system prefill and the conversation window
(`maxSystemChars` / `maxConversationChars`), and `withLocalToolInstructions`
caps the advertised tool count at `MAX_LOCAL_TOOLS = 8`. The model unloads under
memory pressure (`< 2 GB`) or after an idle timeout.
