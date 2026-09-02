# Settings

Since v0.11.3 the Settings screen is five grouped cards (`SettingsGroup`), each
row a `NavItem`.

| Group | Entries |
|-------|---------|
| **Assistant & appearance** | Assistant (providers, on-device model, voice/Talk, standing instructions, presence, heartbeat, approvals) · Appearance (theme, dark mode, accent) |
| **Connections & automation** | Connections (Home Assistant, remote shell, MCP servers, API server) · Messaging (Telegram / Discord / Signal / WhatsApp) · CRON routines · Delegate · Proactive (digest, nudges, quiet hours, ping budget) · Modules |
| **Knowledge & skills** | Memory · Learning · Knowledge base · Skills & tools · Refine skills · Agent operating notes |
| **Activity & diagnostics** | Usage & cost · What Jeeves did · A/B experiment · Logs |
| **Device & security** | App control (Accessibility) · Advanced · About, permissions & security |

## About, permissions & security

- **App permissions** — one live toggle per permission. The grant state is read
  from the real platform API (`Environment.isExternalStorageManager`,
  `Settings.canDrawOverlays`, `canRequestPackageInstalls`, battery-optimisation,
  notification-policy, `checkSelfPermission`), not the unreliable
  `requestedPermissionsFlags` bit. Toggling a runtime permission shows the system
  dialog; anything else opens the matching system screen (Android never lets an
  app flip its own permission).
- **Companion apps** — Termux and Shizuku as install-state toggles: on ⇒ open the
  app, off ⇒ open its F-Droid page. (Shizuku's privileged path is broken on
  Android 16 — see [Known issues](Known-Issues).)
- **Security audit** — a collapsible panel listing each control as
  enforced / partial / pending, with an `N/M enforced` summary.
- App version, build type, and OTA update section.

## Home Assistant dashboard

**Connections → Home Assistant** takes a base URL, a long-lived token, and an
optional **dashboard path** (e.g. `lovelace/0`). With "Show on Home screen" on, a
**Home Assistant** tile appears on the Home dashboard and opens an embedded
`WebView` on `<url>/<path>`. Auto-login: on `onPageFinished`, if the page is on
the HA origin, the app seeds `localStorage.hassTokens` from the stored token and
reloads once. If the token is missing or rejected, HA's own login page shows in
the WebView. Cleartext for `homeassistant.local` / `*.local` / LAN is already in
`network_security_config.xml`.
