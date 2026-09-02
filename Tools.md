# Tools

The agent has roughly 50 tools. Each `Tool` lives in `agent-core`'s
`core:tools` module, binds itself with `@Binds @IntoSet`, and is collected into a
`Set<Tool>` that `ToolRegistryImpl` turns into the registry.

## Adding a tool (two steps)

1. **Register** — add the `@Binds @IntoSet` binding in `di/ToolsModule` (or the
   app's tool-bindings module).
2. **Grant** — add the tool's category/capability to the relevant role(s) in
   `AgentToolAccess.GRANTS`.

Agent prompts no longer list tools — the function schema is the only source of
truth, so there is no third "mention it in the prompt" step.

## The two gates

A tool call must pass **both** before it runs:

### Gate 1 — per-role grants (`AgentToolAccess`)

`GRANTS: Map<AgentRole, RoleGrant>` describes, per role, which tool *categories*
and *capabilities* are allowed (and which are explicitly excluded).
`ToolRegistry.toolsFor(role)` filters the registry; only those tools are
serialized into the function schema for that agent. A Research agent, for
example, gets web + memory + files but not device control.

### Gate 2 — runtime execution policy (`ToolExecutionPolicy`)

`evaluate(origin, toolName, requiresConfirmation)` returns `Allow`, `Confirm`, or
`Deny`, based on where the turn came from (interactive chat vs. background
heartbeat vs. a gateway) and sets like `NEVER_AUTONOMOUS`, `INTERACTIVE_ONLY`,
`TRUSTED_BACKGROUND_TOOLS`. It is called from `AgentLoopRunner` right before
execution. This is what makes "shell always asks for biometrics" and "locks
always ask, even in trusted background mode" true regardless of the role grant.

## Catalogue (by area)

| Area | Tools |
|------|-------|
| Phone actions | alarm, calendar, communication, media control, navigation, device control, device settings, post notification |
| Screen automation | app launch / tap / swipe / type / analyze-screen (accessibility service) |
| Camera & vision | camera capture, vision analyze, image generation, transcribe audio, TTS |
| Knowledge | web search, web fetch, memory, conversation search, notes, todo, bookmark, usage insights, datetime, calculator, mood |
| Files | read / write / patch / search files, file checkpoint |
| Shell | shell (biometric-gated), Termux (biometric-gated) |
| Agent meta | delegate, clarify, tool search / describe / call, scheduler, standing orders, skill hub / manager |
| Smart home | Home Assistant (read + per-category-gated control) |
| Integrations | webhook, read notifications (double opt-in) |

## Deterministic bypass

`DeterministicPhoneCommandRouter` matches common phone commands with regex and
executes them **without** invoking any model — faster and cheaper, and it can't
hallucinate a wrong entity.
