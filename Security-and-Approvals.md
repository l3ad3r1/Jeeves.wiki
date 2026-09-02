# Security & approvals

## Secrets

- Provider API keys and OAuth tokens are **AES-256-GCM** under a non-exportable
  Android Keystore key. Values that predate this are migrated transparently on
  first read. They are never written to DataStore or SharedPreferences in
  plaintext.
- The release keystore lives outside the repo (`hermes.local.properties` +
  `hermes-release.jks`, both gitignored). Signer certificate SHA-256 begins
  `99255c31`.

## Transport

TLS is enforced for every endpoint. Certificate **pinning is deliberately not
applied** — the cloud endpoint is user-configurable (any OpenAI-compatible
provider), so a fixed pin set can't be assumed. Tracked as
the Hermes tracker, [issue #5](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/5).

## Approval model

| Action class | Behaviour |
|--------------|-----------|
| Deterministic phone actions (calendar, alarms, communication, media, device controls, navigation) | Parsed locally; auto-approval is opt-in under **Settings → Assistant → Actions & approvals**. |
| Trusted background mode | Covers **only** the safe phone-action subset. Enabling it requires fingerprint or device PIN. |
| Home Assistant | Lights / switches / climate can be auto-approved; locks, covers, alarm panels and vacuums **always** ask, even with auto-approve on. Reading state never asks. |
| Screen automation, app launching | Always interactive; needs the accessibility service. |
| Shell, Termux | Biometric or device-PIN auth on **every** execution. |

The runtime `ToolExecutionPolicy` enforces this independently of what a role is
granted — see [Tools](Tools).

## Plugins

- **In-app JavaScript plugins** (`ScriptPluginEngine`, Room-backed) run in a
  Rhino sandbox. The instruction-count observer enforces a hard deadline; the
  abort is an `Error` that plugin JS cannot catch and swallow.
- **Community modules** install only from a validated HTTPS registry and are
  pinned by SHA-256 — a mismatch refuses to load.
- The Tasker/automation plugin requires a capability token issued to the
  configuring host over `startActivityForResult` (where the caller can be
  identified), so an arbitrary app on the device can't drive the agent.
- OAuth flows verify the `state` parameter against the one issued.

## Notification reading

Two opt-ins are required: the system notification-access grant **and** an in-app
toggle. Text is screened and truncated before the model sees it, and any
notification that looks like a prompt-injection attempt is dropped.

## Standing instructions

Free text prepended to every agent's system prompt, screened and capped at 4 KB
so a pasted role tag or tool-call fragment can't forge a turn. Context only — it
cannot grant tools.
