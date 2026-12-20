The backend is one Bun process with MongoDB beside it. A question goes through it like this.

## A question’s way

1. The plugin posts to `/api/v2/chat`. `src/entities/license/lib/caller.ts` identifies the server by its license or `PLUGIN_TOKEN` and names its tenant. `src/features/chat/` validates the body and opens the SSE stream.
2. `src/features/billing/gate.ts` decides who pays: the plugin’s own key, a license with money left, or the backend’s key on a self-hosted backend. Limits count per tenant.
3. `src/agent/` assembles the prompt from `src/prompts/*.md`, the player’s memories, and the session, then runs the Mastra agent.
4. When the model calls a game tool, the bridge in `src/agent/chat.bridge.ts` sends a `tool_call` event and waits for the plugin’s `POST /api/v2/chat/{run}/tools/{call}`.
5. Server tools (`search_web`, `exact_calculations`, `memories`) run in `src/agent/tools/`, and `get_locations` adds the death history from MongoDB.
6. The answer streams back. Afterwards the session is saved to MongoDB, sealed, folded into a summary when it grows too long, and the run’s numbers land in MongoDB.

The bridge keeps pending calls in memory, so the backend runs as one instance.

## The code

| Path | What it does |
|---|---|
| `src/application/` | Entrypoint, routes, shared dependencies |
| `src/features/chat/` | `POST /api/v2/chat`: the request and the SSE stream |
| `src/features/ask`, `src/features/askx` | v1 endpoints. Their request and response shapes stay |
| `src/agent/tools/` | Client tool definitions (run by the plugin) and the server tools |
| `src/features/users/` | Sessions and memories for `/allay new`, `/allay memory`, `/allay forget`, plus a player’s export and erasure |
| `src/features/auth/` | A player’s consent |
| `src/infrastructure/database/migrations.ts` | What runs on start, and the `migrate` command |
| `src/agent/` | The agent runner, prompt assembly, the session summarizer, askx command validation, the tool bridge, a run’s events, and the runs a plugin reads on after a dropped connection (`chat.live.ts`) |
| `src/prompts/*.md` | The system prompts, bundled into the build |
| `src/infrastructure/` | Sessions, memories, deaths, players’ state, and export links in MongoDB, sealed by `src/shared/infra/crypto/data.ts`. The OpenRouter, Telegram, and Polar clients. Traces, sealed by `observability/sealing.ts` |
| `src/entities/license/lib/` | What every feature knows about a license: who sent a request and its tenant (`caller.ts`), plans, tiers, limits, trials, the payment method’s interface, BYOK checks |
| `src/features/billing/`, `src/infrastructure/billing/` | Who pays for a run, the pay page, Stars (`stars/`) and cards (`card/`), switches, top-ups, licenses, budget windows, payments |
| `src/features/telegram/` | The payment bot: the server card, renewals, refunds, `/panel` |
| `src/shared/infra/settings/` | Every setting with its type, bounds, and default (`settings.definitions.ts`), `allay.toml`, the stored settings, and the vault |
| `src/features/admin/`, `src/entities/admin/lib/`, `src/infrastructure/admin/` | The admin panel’s API, its rules, accounts, sessions, the audit log |
| `src/features/panel/` | The server control panel’s API |
| `admin/` | The panel: React, Vite, shadcn/ui, TanStack Router and Query |

The contract with the plugin is the [Plugin protocol](Plugin-protocol).

## Layers

The code follows [Feature-Action Architecture](https://github.com/MairwunNx/Feature-Action-Architecture), and imports go only down:

1. `src/application/` starts the process, builds the dependencies, and holds the routes.
2. `src/features/` holds the scenarios: what a request, a webhook, or the bot asks for.
3. `src/agent/` runs the model with its tools. FAA has no such layer: chat, ask, and askx share the runner, so it sits between the features and the entities.
4. `src/entities/*/lib/` holds the rules several features share: a license’s in `license/`, the admin panel’s in `admin/`.
5. `src/infrastructure/` keeps each entity in MongoDB and talks to OpenRouter, Telegram, Polar, and OpenTelemetry.
6. `src/entities/*/` holds the MongoDB models.
7. `src/shared/` holds the settings, the encryption of players’ data, errors, logging, and helpers that know no domain.

Some features still import each other sideways, never in a circle. In 7.1 each scenario gets a feature of its own, the stores move to `entities/*/dal`, and the drivers to `shared/infra/`. `test/layers.test.ts` fails on an import that goes up, an entity that imports another, or a circle of features.

## Prompts

The prompts live in `src/prompts`: `minecraft-ask.md`, `minecraft-askx.md`, `minecraft-task.md` for automation agents, and `telegram.md`. They ship inside the build. Each run appends who asks, their language, and the server version.

## Settings

A setting is read through `settings.get(...)` where it’s used: the environment first, then MongoDB, then [`allay.toml`](Configuration-file) with its profile (since 7.0), then the default. A save in the panel applies to the next run. Only what the backend needs to start reads `process.env` directly.

## Storage

Everything is in MongoDB (since 6.8, Redis before):

- **Players’ data, sealed** (since 6.9): chat sessions and their summaries, public and task threads (keyed by tenant first), memories and places, deaths, players’ state, and the words in Mastra’s traces.
- **In the clear:** licenses and payments, admin accounts, panel sessions (by the cookie’s digest), the audit log, stored settings (their secrets sealed), the `runs` collection with its rollups (players as pseudonyms), the player directory that names pseudonyms for the panel, consents, and export links (by the token’s digest).

Next: [Building from source](Building-from-source)
