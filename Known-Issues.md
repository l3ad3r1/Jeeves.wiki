# Known issues

Authoritative list: [`docs/BUGS.md`](https://github.com/l3ad3r1/Jeeves/blob/master/docs/BUGS.md).
Summary as of **v1.0.3**. Jeeves shares the `agent-core` engine with Hermes, so
most of these are engine issues that also have a Hermes tracker entry.

## Open bugs

| ID | Jeeves | Hermes | Summary |
|----|--------|--------|---------|
| K21 | [#1](https://github.com/l3ad3r1/Jeeves/issues/1) | [#13](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/13) | A turn cancelled by `ChatViewModel` clearing (navigate away mid-turn) is lost silently. |
| K18 | [#2](https://github.com/l3ad3r1/Jeeves/issues/2) | [#14](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/14) | Shizuku's privileged shell is unusable on Android 16 (upstream). |
| K04 | — | — | `RepeatedExecutionGuard` can't detect repeats by design. |

## Shared engine gaps (tracked on the Hermes repo)

| # | Title |
|---|-------|
| [Hermes #3](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/3) | Ship the MiniLM model — implemented and bound, but its ONNX files are never downloaded, so it silently falls back to hash vectors |
| [Hermes #4](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/4) | Persistent vector store instead of in-memory |
| [Hermes #5](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/5) | Optional certificate pinning for fixed-provider users |
| [Hermes #6](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/6) | gRPC process isolation for plugins |
| [Hermes #10](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/10) | LLM-based fact extraction (currently regex) |

## Current limitations

- The on-device model is a final fallback, not chosen ahead of an available cloud
  provider even for tool tasks.
- **Embeddings work, but the model is not shipped.** `MiniLmEmbeddingService`
  (ONNX Runtime, all-MiniLM-L6-v2 int8, 384-dim) is what DI binds. It reads
  `model.onnx` and `vocab.txt` from `AI Models/embeddings/all-MiniLM-L6-v2` on
  shared storage, and falls back to hash vectors **silently** when they are
  absent. Nothing downloads them, so retrieval quality depends on whether those
  files happen to be present, with no indication either way in the UI.
- The vector index is in-memory and is rebuilt by re-embedding each cold start.
- Screen automation / app launching stay interactive even in trusted background
  mode.
- Shell and Termux always require biometric or device-PIN approval.
- Certificate pinning is not applied (endpoint is user-configurable); TLS is
  still enforced.
- The release build needs the Vulkan + MinGW host toolchain on `PATH` — see
  [Building](Building).

## Fixed in 0.17.x

Wake word removed entirely (was crash-looping on Android 14+); permission screen
now reads real grant state instead of the unreliable flag bit; Logs / Experiment /
Usage controls no longer clip under large system fonts; send button no longer
changes shape mid-stream; Knox stub deleted; the standing-instruction block is
now actually concatenated into the system prompt (caught by `OpenClawWiringTest`).

## Reporting

Include app version, Android version/device, interactive vs background, the
provider/model, and a redacted log excerpt. Never attach keys, tokens, notes, or
personal data.
