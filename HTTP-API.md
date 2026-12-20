The backend speaks two versions of its API. v2 streams the agent’s work and is what the Allay plugin uses. v1 returns one JSON answer and stays for the archived Telegram bot and plugins before 2.0. This page is the short tour. The full contract with the plugin is the [Plugin protocol](Plugin-protocol), and a Postman collection sits in [postman.json](https://github.com/allay-ai/server/blob/master/postman.json).

## Who asks and who pays: the headers

Since 6.0 every request but health, a new license, a player’s copy by link, Telegram’s webhook, and since 7.0 Polar’s webhook and the pay page’s API carries `Authorization: Bearer …`: the server’s license on a hosted backend, `PLUGIN_TOKEN` on a self-hosted one. Without it the answer is `401`. A server with its own key adds `X-Provider-Key: <key>` and a `provider` block in the body. See [Security and privacy](Security-and-privacy) and [Who pays for the model](Who-pays-for-the-model).

Everything about a player is filed under the calling server’s tenant: a request reaches only its own server’s players, whatever `user_id` it names.

## v1: one JSON answer

`POST /api/ask` answers a question, and `POST /api/askx` turns a request into commands. They run the same agent without game tools.

```bash
curl -X POST https://allay.chat/api/ask \
  -H "Authorization: Bearer $LICENSE" -H "Content-Type: application/json" \
  -d '{"question": "How do I craft a diamond pickaxe?", "platform": "telegram", "user_id": "42"}'
```

```json
{"answer": "...", "status": "success", "timestamp": "...", "platform": "telegram", "user_id": "42"}
```

## v2: a stream of events

The plugin opens one `POST /api/v2/chat` per question:

```bash
curl -N -X POST https://allay.chat/api/v2/chat \
  -H "Authorization: Bearer $LICENSE" -H "Content-Type: application/json" -H "Accept: text/event-stream" \
  -d '{"mode": "ask", "message": "what should I do next?", "user_id": "5627dd98-...", "player": {"name": "Steve"}, "tools": ["get_inventory"]}'
```

The server answers with Server-Sent Events while the agent works:

1. `start` names the run and the model.
2. `reasoning` carries pieces of the model’s reasoning, when the model exposes it.
3. `tool_call` asks the plugin to run a game tool, such as the inventory. The plugin posts the result to `POST /api/v2/chat/{run_id}/tools/{call_id}`, with the same `Authorization`. Another server’s result gets `404`.
4. `tool_status` tells what the agent does right now: reading the inventory, searching the web.
5. `text` streams the answer as it’s written, then `usage` and `done` close the run. A Minecraft answer comes by whole lines, in the game’s `&` codes: Markdown the model slips in (`**bold**`, `*italics*`, `# headings`, backticks) becomes `&l`, `&o`, or plain text first, since the chat would show the stars.

For `/askx`, a `commands` event with the command list replaces the text. An `error` event ends a failed run. With a `request_id` in the body (since 6.31) the run outlives a dropped connection: `GET /api/v2/chat/{run_id}/events` with `Last-Event-ID` reads on, and `DELETE /api/v2/chat/{run_id}` cancels it ([A dropped connection](Plugin-protocol#a-dropped-connection)). [Plugin protocol](Plugin-protocol#request) has every field of the request and every event.

`mode` is `ask`, `askx`, or `task` (a wake of an automation agent). `visibility: "public"` marks a question everyone online sees.

## Other endpoints

The player endpoints are spelled out in [Conversation memory](Plugin-protocol-agents-and-memory#conversation-memory), the license in [License endpoints](Plugin-protocol-billing#license-endpoints), and the panel’s setup in [Admin panel setup](Plugin-protocol-billing#admin-panel-setup).

| Request | What it does |
|---|---|
| `GET /api/health` | The name, status, version, whether billing is on, and since 6.9 the privacy policy’s revision. Open to anyone |
| `GET /api/v2/users/{user_id}` | Everything kept about the player: their name, memories and places, deaths, state, consent, session, agents’ threads, runs |
| `POST /api/v2/users/{user_id}/export` | A link to that copy, good for 24 hours. Since 6.9 |
| `GET /api/v2/exports/{token}` | The copy as a JSON file. The link is the key, so no `Authorization`. Since 6.9 |
| `POST /api/v2/users/{user_id}/deaths` | The plugin reports a death: when, where, the cause, the drops. Since 6.9 |
| `GET`, `PUT /api/v2/users/{user_id}/state` | The plugin’s state for the player: time zone, settings, goals, at most 32 KB. Since 6.9 |
| `POST /api/v2/chat-history` | The server’s chat for `chat_history`: `{ server_id, lines: [{ at, channel: "public" \| "local" \| "private", from: {uuid, name}, to?: {uuid, name}, audience?: [uuid], text }] }`, 1–200 lines, text up to 1024 characters with `§` colors. A private line needs `to`, a local one names who saw it in `audience` (up to 200). A line already kept (the same sender and millisecond) is skipped. Answers `{ saved }`. A server hands over at most 1200 lines a minute: past that a batch gets `429 RATE_LIMITED` with `Retry-After` (since 6.34.1), and the plugin sends it again later. On a hosted backend the cap is the license’s, whatever `server_id` it names (since 6.36). No player’s consent is needed: the chat is everyone’s on the server. Since 6.34 |
| `DELETE /api/v2/chat-history?server_id=…` | Forgets everything kept of that server’s chat, as its admins ask with `/allay chathistory reset`. Answers `{ deleted }`. Since 6.34 |
| `GET`, `PUT /api/v2/users/{user_id}/workstate` | The work state of the player’s automation agents on one server, so they go on after a restart, at most 64 KB. Since 6.32; 6.31 calls it `/agents`, which still works |
| `PUT /api/v2/server` | The plugin registers its server at start: name, MOTD, address, versions, since 6.12 what Allay runs on and where (`loader`, `side`), and since 7.0 `max_players`. A name another tenant’s server holds answers `409 NAME_TAKEN`. Since 6.36 a hosted license that has seen `MAX_SERVERS_PER_LICENSE` servers in 30 days gets `409 SERVER_LIMIT` for a new one |
| `PUT /api/v2/users/{user_id}/privacy` | Full privacy on or off (`{ "full": true }`): on, the admin panel forgets the player’s name, UUID, and face |
| `DELETE /api/v2/users/{user_id}` | Erases the player: their name, memories, deaths, state, links, consent, session, threads, and traces go. Runs keep only numbers |
| `GET`, `PUT`, `DELETE /api/v2/users/{user_id}/consent` | Reads, records (`{ "version": 2, "hash": "…", "age_confirmed": true, "age_band": "16_17" }`), or withdraws the player’s agreement to the plugin’s notice. Since 6.1, and the hash of the notice, the policy’s revision, and the age answer since 6.9. Since 6.9 a withdrawal also erases what the agreement covered and answers `{ withdrawn, memories, deaths }`, and a hosted backend answers `403 CONSENT_REQUIRED` to a player without an agreement. Since 6.36 a hosted license with `MAX_PLAYERS_PER_LICENSE` players in agreement gets `403 PLAYER_LIMIT` for a new one |
| `DELETE /api/v2/users/{user_id}/session` | Clears the player’s session. Memories stay |
| `GET`, `POST`, `DELETE /api/v2/users/{user_id}/memories` | Lists, adds (with a `place` since 6.9), or deletes all of the player’s memories |
| `PATCH`, `DELETE /api/v2/users/{user_id}/memories/{id}` | Changes (since 6.27: text, title, tags, the pin, the place) or deletes one memory |
| `GET`, `POST /api/v2/license` | A license and its status. `POST` without a license makes one, free and open to anyone. Since 7.0 the status also says what the server may buy, with `?country=` from the plugin ([Plugin protocol: billing](Plugin-protocol-billing#what-a-server-may-buy)) |
| `POST /api/v2/license/stars` | Since 7.0: a Stars invoice link for the license’s plan or top-up, `{ url, stars, renews }`. Whoever pays it becomes the server’s payer, unless another account’s own Stars pay for the server ([Stars by an invoice link](Plugin-protocol-billing#stars-by-an-invoice-link)) |
| `GET /api/v2/pay/{claim code}` | Since 7.0, for the site’s pay page: the code from `/allay link` is the key for 24 hours, and reading never uses it up. Answers `server` (`name`, `kind`), `status` (`active`, `blocked`, `plan`, `paid_until`, `renews`, `method` of the renewing subscription, `quota`, `trial`, `trial_busy` (`{ retry_at }` while a license that would start a trial finds none fits now, as `TRIAL_BUSY` says, else `null`), `last_payment_at`, `manage_url`), `plans` (`id`, `days`, `stars` and `eur` where that way sells it now, else `null`, `stars_renews`, `card_renews`), `servers` behind the license (`name`, `software`, `version`, `loader`, `last_seen`), `stars_url` (the bot’s link with the same code), `card`, `transfer`, a Solo license’s `solo` (`bound`, `release_at`), and `expires_at`. Since 7.0 `status.tier` names the tier questions run on, `tiers` lists the tiers on sale, the best last (`id`, `rank`, `name` by language), and each plan carries `tier`, `offer` for a personal offer (listed first), and with `?promo=CODE` its `stars_promo` and `eur_promo`. Since 7.0 the page reads the same account as `GET /api/v2/license`: `status.trial_ends_at`, `status.bonus_percent` (a switch’s bonus open now), `status.topup_percent` (the top-ups’ money left), each plan’s `switch`, `topups`, `methods`, and `method_default` ([Plugin protocol: billing](Plugin-protocol-billing#what-a-server-may-buy)). The country comes from `?country=`, else from Cloudflare’s `cf-ipcountry` when the request came through a trusted proxy (`TRUSTED_PROXIES`), and is never kept. For Russia and Belarus no plan carries `eur`. Then `promo` is `{ valid: true, code, kind, percent?, eur?, stars?, gift?: { days, tier }, plans, renewals, ends_at }` or `{ valid: false, code, problem }`, the problem one of `unknown`, `disabled`, `not_started`, `expired`, `used_up`, `used`, `plan`, `kind`. No secret, no email, no Telegram id, no address. An unknown, expired, replaced, or revoked code answers `404 CLAIM_INVALID` |
| `POST /api/v2/pay/{claim code}/checkout` | Since 7.0: `{ plan, locale?, promo? }` makes a Polar checkout for a plan sold by card now and answers `{ url, expires_at }`. Polar sends the payer back to the pay page. `409 PLAN_UNAVAILABLE` for weeks, a blocked license, or the plan a subscription renews already. Since 7.0 another plan sells while a subscription renews: it’s a switch, and its first payment ends the old subscription ([Switching plans](Who-pays-for-the-model#switching-plans)). 20 an hour per license. A promo that doesn’t lower the plan by card answers `409 PROMO_INVALID` with `problem`. Since 7.0 `{ topup, locale? }` instead of `plan` makes a checkout for a top-up of `topup` euros ([Top-ups](Who-pays-for-the-model#top-ups)): `409 TOPUP_NO_PLAN` without a paid plan running, `TOPUP_AMOUNT` outside `TOPUP_MIN_EUR`–`TOPUP_MAX_EUR`, `TOPUP_LIMIT` past `TOPUP_LIMIT_30_DAYS`, `LICENSE_BLOCKED` for a blocked license. Both `plan` and `topup`, or neither, answer `400` |
| `POST /api/v2/pay/{claim code}/redeem` | Since 7.0: `{ promo }` applies a gift code’s days and budget to the license and answers `{ redeemed: true }` with the page’s view. `409 PROMO_NOT_GIFT` for a code that lowers a price, `409 PROMO_INVALID` with `problem`, `409 LICENSE_BLOCKED`. Promo codes are tried at most 20 an hour per license and per address |
| `POST /api/v2/pay/{claim code}/release` | Since 7.0: a Solo license goes to the next player who asks, once every `SOLO_RELEASE_DAYS`. `409 RELEASE_WAIT` with `retry_at` before then, `409 NOT_SOLO` for a server’s license |
| `POST /api/v2/pay/{claim code}/transfer` | Since 7.0: `{ email, order }` from a Polar receipt (the order’s id or its invoice number) moves that payer’s card subscription, paid windows, and payments but refunded ones to this license, and revokes the old one. Polar confirms the order and its email. `404 TRANSFER_NOT_FOUND` for anything that doesn’t match, `409 TRANSFER_ALREADY_RENEWING` or `TRANSFER_KIND_DIFFERS`, `409 TRANSFER_RELEASE_WAIT` with `retry_at` for a Solo license handed to a new player less than `SOLO_RELEASE_DAYS` ago, and `429` after five tries an hour per license or per address |
| `POST /api/v2/admin/init` | A one-time setup or recovery link for the admin panel. Wants `PLUGIN_TOKEN` |
| `POST /api/v2/panel/link` | Since 7.0: a one-time link into the license’s server panel, for 10 minutes, with `panel: "server"`. A self-hosted backend answers with its Allay panel instead, `panel: "allay"`: the sign-in page, the setup link while nobody can sign in, or with `recover: true` a recovery link, codes for the `full` role only ([Server panel links](Plugin-protocol-billing#server-panel-links)). Before 7.0 it answered `404 PANEL_UNAVAILABLE` |
| `POST /api/telegram/webhook` | The payment bot’s updates. Since 7.0 also `subscription` (Bot API 10.2): a Stars subscription cancelled, resumed, or failed to renew |
| `POST /api/polar/webhook` | Since 7.0: Polar’s events for card payments, signed by Standard Webhooks with `POLAR_WEBHOOK_SECRET` and at most five minutes old. Each delivery counts once. `202` when handled, `403` unsigned, `404` while card payments aren’t set up |
| `/api/admin/*` | The admin panel’s own API |
| `GET /pay/<claim code>/` | Since 7.0: an older plugin’s pay link. `302` to `PANEL_URL` + `enter#claim=<claim code>`, with the query kept, `no-store`, and `no-referrer`. `/pay/` alone opens the panel, anything else is `404`. On allay.chat the site’s Worker answers it before the backend does |
| `GET /panel/*` | Since 7.0: the server control panel’s pages, the admin panel’s build in its server mode, under the same headers and CSP as `/admin` ([The server control panel](Admin-panel-and-settings#the-server-control-panel)) |
| `POST /api/panel/enter` | Since 7.0: the server panel’s enter page trades `{ token }` from the link’s `#` for a session cookie and answers `{ me }`. The token works once and for 10 minutes, then `400 LINK_INVALID`. `{ claim }` instead takes the code from `/allay link` while it lasts and opens the server’s cabinet with the `full` role: only an operator sees that code. The code stays alive for the pay page. A blocked, deleted, or moved license answers `403 PANEL_CLOSED`. Wrong tokens lock the address as failed sign-ins do. The request must come from the panel’s own origin (`403 BAD_ORIGIN`) |
| `GET /api/panel/me` | Since 7.0: the session’s `server` (`name`, `kind`), `role` (`full`, `view`, or `payer`), `issuer` (`kind`: `player`, `console`, `telegram`, or `claim` for a code from `/allay link`, and a player’s `name` from the directory, `null` for a private one), `signed_in_at`, and `expires_at` |
| `POST /api/panel/logout`, `/api/panel/logout-all` | Since 7.0: signs this session out, or with the `full` role every session of the server (“Sign out everywhere”, `{ ended }`) |
| `GET /api/panel/billing` | Since 7.0: the server’s cabinet, any role. It answers what `GET /api/v2/pay/{claim code}` does, with `?promo=` and `?country=` as there, for the session’s server only. `stars_url` and `expires_at` are `null`: the cabinet holds no claim code, and its Stars buttons ask `/api/panel/billing/stars` for an invoice link. `in_bot` (on the pay page too) says whether a Telegram account manages the server in the bot, never which one |
| `POST /api/panel/billing/stars` | Since 7.0, for the `full` and `payer` roles: `{ plan, promo?, locale? }` or `{ topup: <stars>, locale? }` answers `{ url, stars, renews }`, a Stars invoice link that opens Telegram’s payment form at once, with no claim code. It takes the same body and gives the same answers as `POST /api/v2/license/stars` ([Stars by an invoice link](Plugin-protocol-billing#stars-by-an-invoice-link)), and the server’s claim code stays as it was |
| `POST /api/panel/billing/restore` | Since 7.0, for the `full` role only: `{ url, expires_at }`, a one-time link into the bot, `https://t.me/<bot>?start=<token>` (32 random bytes, 10 minutes, once). Opened from the Telegram account that paid for another server in Stars, it ties this server to that account and offers to move what it paid here ([A lost license.key](Who-pays-for-the-model#a-lost-licensekey)). `409 STARS_OFF` without the bot, `429 RATE_LIMITED` past 30 panel links an hour for the license. The audit log keeps `panel.billing.restore` |
| `GET /api/panel/overview` | Since 7.0, for the `full` and `view` roles (a payer gets `403 FORBIDDEN`, as on every route below): the server’s `name` and `kind`, `byok` (the newest question ran on the server’s own key), `plan` (`active`, `plan`, `trial`, `paid_until`, `renews`, `used_percent`, `resets_at`), `today`, `week`, and `month` (`questions`, `errors`, `players`, `limit_percent`, `byok_usd`), the number of `servers`, `players`, and `blocked`, and `last_question_at`. Payments and the plans on sale live in `/api/panel/billing` |
| `GET /api/panel/usage?days=7\|30\|90` | Since 7.0: `series`, one entry a day with the quiet ones too: `questions`, `errors`, `cancelled`, `searches`, `limit_percent` (what the plan’s money spent that day is of the limit open now, to a tenth, `null` with no limit open), `byok_usd` (the server’s own key, in dollars), `models` (`model`, `payer`, `runs`, and the same two sums), and `tools` (`name`, `calls`, `failed`). Never a plan’s money in dollars |
| `GET /api/panel/servers` | Since 7.0: every server of the license, a network’s too: `server_id`, `name`, `motd`, the `address` and `port` players join, `software`, `version`, `plugin_version`, `loader`, `side`, `questions`, `players`, `first_seen`, `last_seen`, `last_question_at`. Never the address a server connects from |
| `GET /api/panel/players?search=&page=&limit=` | Since 7.0: the server’s players, newest first: `user_id` (a pseudonym), `player` (`name` and `op` from this server’s directory, `null` for a private player), `questions`, `errors`, `first_seen`, `last_question_at`, `blocked`. `search` takes the start of a pseudonym or of a name this server knows, `limit` up to 100 |
| `GET /api/panel/players/blocked` | Since 7.0: the server’s bans, newest first: `user_id`, `player`, `blocked_at`, and `by`, who opened the panel that blocked (`kind` and `name` as in `me.issuer`) or `allay` for allay.chat’s operators |
| `GET /api/panel/players/{pseudonym}`, `/head` | Since 7.0: one player on this server: the list’s fields, `language`, the license’s `servers` they asked on, and their newest 50 `runs` as numbers (kind, model, steps, tools by name with `ok` and a failure’s `code`, searches, duration, result). `cost_usd` only for a run on the server’s own key. `/head` is their face, fetched by the backend. A pseudonym that never asked here and isn’t blocked here answers `404` |
| `POST /api/panel/players/{pseudonym}/block`, `/unblock` | Since 7.0, for the `full` role (`view` gets `403 FORBIDDEN`): `{ blocked }`. The ban holds on this server’s license only, and the player gets `PLAYER_BLOCKED` there. The journal keeps `panel.player.block` or `panel.player.unblock` |
| `POST /api/panel/players/{pseudonym}/reset` | Since 7.0, for the `full` role: `{ cleared: true }`. The player’s conversation with Allay on this server ends, as their own `/allay new` ends it. Memories, places, deaths, their automations, and other servers stay. `404 UNKNOWN_PLAYER` when nothing kept tells who the pseudonym is. The journal keeps `panel.player.reset` |
| `POST /api/panel/context/reset` | Since 7.0, for the `full` role: `{ server_id? }` ends the shared conversation of public questions on that server of the license, or on every one without it, and answers `{ cleared }`. Players’ own conversations stay. A `server_id` of another license answers `404`. The journal keeps `panel.server.reset` |
| `GET /api/panel/sessions` | Since 7.0: the server’s live panel sessions, newest first: `role`, `issuer`, `signed_in_at`, `expires_at`, and `current` for the one asking. Never an id |
| `GET /api/panel/audit?before=` | Since 7.0: the server’s journal, 100 entries a page, newest first: `at`, `action`, `actor` (`kind` and `name` as in `me.issuer`, or `allay`), `target`, `player` for a pseudonym, and `changes`. Never an address |
| `POST /api/panel/billing/checkout`, `/redeem`, `/transfer`, `/release` | Since 7.0: the pay page’s actions with the same bodies, answers, and limits, on the session’s server, for the `full` and `payer` roles (`403 FORBIDDEN` read-only). A checkout returns to the panel's license page, `PANEL_URL` + `license?checkout=<checkout id>`. A gift, a move, and a Solo hand-on go to the server’s audit log |

On a hosted backend, since 6.36, a license's `PUT`, `POST`, and `PATCH` to `/api/v2/users/…` and `PUT /api/v2/server` count against `PLAYER_WRITES_PER_MINUTE` (600). Past it they get `429 RATE_LIMITED` with `retry_after`. Reads and erasures always go through.

## Errors

Before a stream starts, errors come as `{ "error": { "code", "message" } }` with an HTTP status. After it starts, they come as an `error` event. The codes are listed in [Troubleshooting](Troubleshooting#error-codes-the-plugin-shows) and in the [Plugin protocol](Plugin-protocol#who-is-asking).

Next: [Plugin protocol](Plugin-protocol)
