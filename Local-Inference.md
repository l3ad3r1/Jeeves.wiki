# Local inference

How on-device chat got fast, and the invariants that keep it that way. The
authoritative version, with code references, is
[`docs/LOCAL-INFERENCE-PERF.md`](https://github.com/l3ad3r1/Hermes-Agent-Android/blob/main/docs/LOCAL-INFERENCE-PERF.md)
in the Hermes repo.

The native engine is `app/src/main/cpp/ai_chat.cpp`, built from a pinned
`llama.cpp` submodule for `arm64-v8a`. It is **byte-identical with the copy in
Hermes** — a change to one belongs in both.

## What was wrong

A conversation used to throw away its computed prefix on every turn, three
separate ways:

1. **The system block was re-prefilled every turn.** The Kotlin side rebuilds that
   block each call by design (it carries live state), and the native side cleared
   the KV cache and decoded all of it again — over a thousand tokens on a long
   thread.
2. **Background work evicted the chat.** One llama.cpp sequence served everything,
   so summarising the conversation wiped the chat's cache.
3. **A tool call evicted the chat model itself.** One model and context served
   every role, and the on-device tool caller is a *different* model, so every tool
   turn unloaded the chat GGUF.

## What fixed it

| Change | Shipped | Effect |
|---|---|---|
| Longest-prefix KV reuse, tracked by a per-lane token mirror | v1.0.2 | Prefill decodes only the divergent tail |
| Two KV lanes (chat + auxiliary), `kv_unified = false` | v1.0.2 | Background inference cannot evict the chat prefix, and costs no extra memory — `n_ctx` is partitioned, not duplicated |
| Incremental brief + tail merge in `ConversationCompressor` | v1.0.2 | Summarisation runs about once per six turns instead of every turn |
| One model `Slot` per role, gated on available RAM | v1.0.3 | A tool call no longer unloads the chat model |

Measured on a Galaxy S24 Ultra: prefill on a long thread went from 1531 tokens /
~24 s *every turn* to 899 / ~9–15 s, warm turns decode nothing at all, and a chat
turn that also runs a tool call reuses 741 of 778 tokens with zero model reloads.

## Invariants — easy to break, nothing fails loudly

- **Auxiliary inference must run on the auxiliary lane.** The native side does not
  decide this; `LocalLlmManager` picks the lane from a coroutine-context marker, so
  background work must be launched inside `withContext(AuxiliaryInference)`. Forget
  it and the work lands on the chat lane, silently restoring the original bug —
  still correct, just slow again.
- **Use the per-lane context size** for any per-conversation capacity maths, never
  the total. Lanes divide `n_ctx`; using the total over-commits by 2× and ends in a
  mid-generation failure.
- **A setting that invalidates both models must say so.** Unloading the chat engine
  no longer touches the tool caller's slot. Only the model download folder
  invalidates both, because both GGUFs live there.
- **Lanes divide one model's context; slots are whole models.** A new *role* needs
  a slot; a new *kind of inference for an existing role* needs a lane.

## Debugging it

The prefill and load log lines name the slot and lane
(`slot N lane M system prefill: X tokens reused, Y to decode`). Without that a
tool-caller prefill is indistinguishable from a chat one, which is what hid the
eviction bug.

When measuring, remember that touching any model setting unloads the chat model —
a cold read straight after a settings change proves nothing.
