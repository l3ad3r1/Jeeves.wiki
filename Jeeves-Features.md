# Jeeves features

Everything on top of the shared [agent-core](Architecture) engine.

## Sassy Butler

An intelligent alarm clock. On wake it delivers a spoken briefing — time, weather,
the day's calendar and tasks. Configurable honorific (Sir / Madam / Boss) and a
sass level that scales with how many times you've snoozed. Set it from the
**Sassy Butler** card on the Home screen. Lineage: `l3ad3r1/Sassy-Butler-Alarm`.

## Jotter

A Markdown notebook — quick notes, to-dos, and long-form documents. Jeeves pulls
Jotter content into context automatically when it's relevant to what you're
asking. Lineage: `l3ad3r1/Octo-Jotter`.

## Self-improvement

Jeeves reflects on how its skills and agents actually performed on your device
and proposes concrete changes. Every change is gated behind your approval and
version-tracked, so you can roll back. The older offline session-export path is
retired.

## Local backups

Back up memory, skills and configuration to an encrypted archive on your own
device. Credentials travel in a passphrase-protected `secrets.json` inside the
archive — never in plaintext. The older GitHub Gist backup is retired.

## Home screen

Persona presence (time-of-day greeting, reacts to memories / background tasks /
listening), an "Active model" card that asks the router what a turn would
actually run on, recent threads, a Superpowers grid, and — when a Home Assistant
URL is set and the tile is enabled — a **Home Assistant** quick action.

## Plugins

In addition to the engine's JavaScript plugins, Jeeves exposes a **Plugins**
settings screen to manage installed script and community plugins (Room `script_plugins`,
DB shared with Hermes at the same schema version).
