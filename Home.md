# Jeeves — AI Assistant & Butler

An Android super-app: the Hermes agent engine plus a morning-alarm butler
and a Markdown notebook, in one APK. Cloud-first model routing with an on-device
GGUF fallback, ~50 tools, an explicit approval model, and every secret in the
Android Keystore.

**Current release:** v1.0.3 (2026-09-08) · signed APKs on the
[Releases](https://github.com/l3ad3r1/Jeeves/releases) page.

## Wiki pages

| Page | What it covers |
|------|----------------|
| [Jeeves features](Jeeves-Features) | Sassy Butler, Jotter, self-improvement, local backups |
| [Architecture](Architecture) | Layers, the shared `agent-core` engine, a turn end-to-end |
| [Model routing](Model-Routing) | `HybridLlmRouter`, primary/specialist, on-device fallback, prompt caching |
| [Local inference](Local-Inference) | The on-device engine: KV prefix reuse, lanes, model slots, and the invariants that keep prefill fast |
| [Tools](Tools) | The tool catalogue and the two gating layers |
| [Settings](Settings) | The five setting groups, permissions, Home Assistant dashboard |
| [Security & approvals](Security-and-Approvals) | Keystore, approval model, plugin sandbox |
| [Building](Building) | Toolchain (incl. Vulkan), submodule, debug/release |
| [Known issues](Known-Issues) | Open bugs and current limitations |

## Relationship to Hermes

Jeeves and the public **Hermes** app share one engine — the
[`agent-core`](https://github.com/l3ad3r1/agent-core) multi-module library,
pinned per build in `agent-core.ref`. Jeeves keeps its own `com.jeeves.app`
identity, branding, permissions and release signing (the code namespace stays
`com.hermes.agent`), and layers Sassy Butler + Jotter on top. Engine bugs are
usually tracked on the Hermes repo; Jeeves-specific issues live
[here](https://github.com/l3ad3r1/Jeeves/issues).

## Not present

- **Wake word** — removed entirely in v0.17.x. Hands-free use is the manually
  opened Talk mode.
- **Samsung Knox** — was a stub, deleted.
- Gist backup and offline session-export — retired.
