Part of the [Plugin protocol](Plugin-protocol): how a server pays for the model, its license, and how the plugin sets up the admin panel’s first account. [Who pays for the model](Who-pays-for-the-model) explains the same for server owners.

## Providers and billing

Since 5.0. A server pays for the model one of two ways, and the plugin picks with `provider.mode` in its config.

### Bring your own key (BYOK)

The request carries the server’s own key in `X-Provider-Key` and the rest in the body:

```json
"provider": {
  "base_url": "https://openrouter.ai/api/v1", // any OpenAI-compatible API; empty means OpenRouter
  "model": "openai/gpt-6-luna",              // empty means the backend's default model
  "search_model": "perplexity/sonar"         // empty: the run gets no search_web
}
```

The backend uses the key for this run only. It never stores it, never logs it, and blanks it out of every error message it passes on. OpenRouter gets OpenRouter’s own provider, and any other `base_url` gets a plain OpenAI-compatible client. On a backend with billing on, `base_url` must be `https://` and resolve to a public address.

The model must call tools. For OpenRouter the backend checks the model’s `supported_parameters` before the run. For other APIs it reads the provider’s refusal. Errors before the stream starts:

| Code | Status | Meaning |
|---|---|---|
| `PROVIDER_AUTH_FAILED` | 401 | The provider refused the key |
| `MODEL_NOT_FOUND` | 400 | The provider doesn’t know this model |
| `MODEL_NO_TOOLS` | 400 | The model can’t call tools, and Allay needs that |
| `PROVIDER_URL_REJECTED` | 400 | `base_url` isn’t https, or points into a private network |
| `RATE_LIMITED` | 429 | Too many questions from this server. `retry_after` (seconds) says when to come back |

The same codes can arrive as an `error` event when the provider only fails mid-run. On a backend with billing on, BYOK is free and needs a license as the server’s identity (since 6.0). It’s limited per license: 20 questions a minute, 2000 a day, 4 at once (refused at once, without a line), and all BYOK servers together take at most `BYOK_ACTIVE_RUNS` (100) slots, so paying servers always have room. A blocked license can’t ask with its own key either. Every request to the provider goes through a guard that checks the address again and refuses redirects.

`X-OpenRouter-Token` without a `provider` block is BYOK on OpenRouter with the backend’s default models.

### Subscription (hosted)

Without a key, the request runs on the backend’s own key and models. The plugin sends `Authorization: Bearer <license>`, where the license is `<license id>.<secret>` from `POST /api/v2/license`. The backend ignores everything the plugin says about the model.

Since 7.0 a license that never paid gets a trial on its first `POST /api/v2/chat` on the backend’s key: its own budget for a few days, or a share of the trial of a server it was recognised as by its address. A server recognised by its name and MOTD alone gets no trial and reads as `trial: "ended"` (see [Who pays for the model](Who-pays-for-the-model#the-trial)). The v1 endpoints never start one.

| Code | Status | Meaning |
|---|---|---|
| `LICENSE_REQUIRED`, `LICENSE_INVALID` | 401 | See [Who is asking](Plugin-protocol#who-is-asking) |
| `SUBSCRIPTION_INACTIVE` | 402 | Nothing paid for now, the period ended, or the license is blocked |
| `QUOTA_EXCEEDED` | 402 | This period’s limit is spent. `resets_at` (ISO-8601) says when it refills, absent when only a new payment helps. Since 7.0 `trial: true` means the trial is over, spent or past its end, and only a subscription helps. Older plugins read it as a spent limit |
| `TRIAL_BUSY` | 402 | Since 7.0: a new license’s trial doesn’t fit the trials’ shared windows now. `retry_at` (ISO-8601) says when it will, absent when only a payment helps. The plugin tells players many people are trying Allay, never that a limit ran out. Plugins before 7.0 show it as a general error |
| `PLAYER_BLOCKED` | 403 | Since 6.2: the backend’s operators blocked this player on this server (also from `/api/v1/ask` and `/api/v1/askx`). Plugins before 6.2 show it as a general error |
| `SOLO_PLAYER_TAKEN` | 403 | Since 6.12: a Solo license answers the first player who asked on it, and this is another one (also from `/api/v1/ask` and `/api/v1/askx`). The payer hands it to another player in the bot, an admin in the panel |
| `RATE_LIMITED` | 429 | Since 7.0: more than `HOSTED_PER_MINUTE` questions this minute from this server, or its line is full or the question waited too long (see below). `retry_after` (seconds) says when to come back |
| `CONSENT_REQUIRED` | 403 | Since 6.9, on a hosted backend: the player has no agreement in force on this server, so the backend runs, traces, and keeps nothing (also from `/api/v1/ask` and `/api/v1/askx`, and `POST /memories`, `POST /deaths`, `PUT /state`). `console` and requests without a player pass. The plugin shows the notice again |

Before a stream these come as `{ "error": { "code", "message", "resets_at"?, "retry_after"?, "retry_at"?, "trial"? } }`.

Since 7.0 the last event of a run on a license’s money, `done`, carries `quota: { used_percent, trial }`, so the plugin can hint at a subscription right after an answer instead of waiting for its next status check. Plugins that don’t know the field ignore it.

#### Questions at once and the line

Since 7.0 each server asks at most `HOSTED_PER_MINUTE` (1000) questions a minute on a license’s money. One more gets `429 RATE_LIMITED` with `retry_after`, the seconds until the minute ends. Each server has `HOSTED_CONCURRENT` (20) questions in work at once, and the license `HOSTED_CONCURRENT_LICENSE` (60) across all its servers. A question past either doesn’t fail: it waits in its server’s line, first come, first served, and a server with room passes ahead of one without. The stream then starts with `queued` and its place (see [Plugin protocol](Plugin-protocol#response-server-sent-events)), and `start` follows once a place frees up. A question that waits `HOSTED_QUEUE_SECONDS` (120) gets `error` with `RATE_LIMITED` and `retry_after`, and so does one that finds `HOSTED_QUEUE` (200) questions of its server already waiting, before the stream starts. Cancelling with `DELETE /api/v2/chat/{run_id}` or closing the connection takes a question out of the line. `/api/v1/ask` and `/api/v1/askx` wait the same way, without the event. A trial never waits: a trial answer past `TRIAL_CONCURRENT` is refused at once.

An admin can change each of these for one license, with the other limits of its servers (see [A server's own limits](Admin-panel-and-settings#a-servers-own-limits)).

The limit is a budget in US dollars: what the server’s questions really cost, counting the model, web search, and the session summaries. Each run is charged when it ends, so one run can overshoot a little.

A backend with billing off (`SELFHOSTED=1`, as on a server’s own backend) never asks for a license, only for its `PLUGIN_TOKEN`: it serves its plugins on its own key, and BYOK still works without limits. Since 5.5, such a backend honors `provider.model` from a request without a key: the run (and its session summary) uses that model on the backend’s own key, so the plugin can give each player tier its own model. `base_url` and `search_model` are ignored there, and search stays the backend’s own. With billing on, a request without a key never picks the model.

### License endpoints

| Request | Answer |
|---|---|
| `POST /api/v2/license` without `Authorization` | `200 { "license": "<id>.<secret>", "license_id", "claim_code", "pay_url": "https://allay.chat/pay/<claim code>/", "claim_expires_at" }`: a new license. The plugin keeps `license` in `plugins/Allay/license.key` and shows `pay_url` without reading it, so older plugins get the pay page too. Before 7.0, and with `PAY_ON_SITE` off, `pay_url` is `https://t.me/<bot>?start=<claim code>`. Free, and limited to 5 a day per client address since 7.0 (`LICENSES_PER_ADDRESS_DAY`, an IPv6 /64 counts as one. 10 an hour before) and 500 an hour in all |
| `POST /api/v2/license` with `Authorization: Bearer <license>` | The same shape without `license`: a fresh claim code for the existing license |
| `GET /api/v2/license` with `Authorization` | `200` with the status below. Since 7.0 an optional `?country=XX` (the operator’s country from the plugin’s GeoIP) picks the ways to pay. The backend uses it for this answer only and never keeps it |
| either `POST` on a backend with neither the bot nor card payments set up | `503 BILLING_UNAVAILABLE` |
| any of them with billing off | `200 { "billing": false }` |

Both `POST`s take an optional body `{ "name": "…", "loader"?, "side"?, "max_players"? }`: `name` is the server’s name as the bot and the panel show it to the payer, cut to 64 characters. The plugin sends `server.name` from its config, else its MOTD without formatting codes. With `Authorization`, a name a server of the license registered with `PUT /api/v2/server` wins over the body’s. `max_players` (since 7.0) is `max-players` from server.properties, which helps recognise a server that had a trial. A value that isn’t a whole number is dropped. Since 6.12, a new license whose `side` is `integrated` or `client` is a **Solo** license while the backend sells Solo plans (`SOLO_PLANS`). Every other is a server’s. A Solo license serves one player: the first who asks on it takes it, by pseudonym, and anyone else gets `SOLO_PLAYER_TAKEN`.

The status:

```json
{
  "billing": true,
  "license_id": "k3f9a2…",
  "linked": true,                         // a Telegram account claimed it
  "active": true,
  "kind": "server",                       // since 6.12: server, or solo for one player
  "bound": true,                          // solo only: a player has it
  "plan": "month",                        // a plan id below (since 7.0 also advanced_* and offer_<id>); null before the first payment
  "paid_until": "2026-11-14T10:00:00Z",   // null before the first payment
  "renews": true,                         // a Stars or card subscription renews it by itself
  "quota": { "used_percent": 62, "resets_at": "2026-11-14T10:00:00Z" },
  "last_payment_at": "2026-10-14T10:00:00Z",
  "trial": null,                          // since 7.0: active on a trial alone, ended once it's over with nothing paid
  "manage_url": "https://polar.sh/…/portal", // since 7.0, only when the license's subscription is a card one: Polar's customer portal
  // Since 7.0, what the server may buy (below). Plugins that don't know these fields ignore them.
  "tier": "basic",                        // the tier questions run on now; null while nothing is active
  "trial_ends_at": null,                  // when the trial ends, while trial is active or ended
  "method": "stars",                      // how the renewing subscription is paid: stars | card | null
  "bonus_percent": null,                  // a switch's bonus open now, against the current plan's limit; null without one
  "topup_percent": 188,                   // the top-ups' money left, against the current plan's limit; null without one
  "plans": [
    { "id": "advanced_month", "tier": "advanced", "days": 30, "stars": 1200, "eur": null, "stars_renews": true, "card_renews": true,
      "switch": { "bonus_percent": 14, "limit_percent": 304 } }
  ],
  "topups": { "available": true, "tier": "basic", "presets": [{ "method": "card", "eur": 7.5, "percent": 176 }, { "method": "stars", "stars": 250, "percent": 94 }] },
  "methods": ["stars", "card"],           // the ways to pay now, the default first
  "method_default": "stars"
}
```

### What a server may buy

Since 7.0 the status carries everything the plugin’s plan screen, the site’s cabinet, and the bot show, made by one function (`account.ts`), so all three agree. Operators see percentages, never dollars, and nothing here names a secret, an email, a Telegram id, or an address.

- `plans` are the plans on sale for this license, as the pay page lists them: `stars` and `eur` where that way sells the plan now, else `null`. Each names its `tier` and `days`, and `stars_renews` and `card_renews` say whether that way renews it by itself. A personal offer comes first with `offer: true`. It and a plan of your own from `allay.toml` add their `name` by language and about how many `questions` they buy. While a subscription renews the license, its own plan doesn’t sell again by card, nor as a Stars subscription. Every other plan sells, as a switch.
- `switch` sits on each plan other than the current one that sells now (`stars` or `eur` isn’t `null`) while a paid plan runs, a personal offer past its date included. Its bonus follows decision-10: each paid window open now is worth what was paid for it × the smaller of the share of its time left and the share of its budget left. That credit buys the new plan’s budget at the new plan’s price in the same currency. `bonus_percent` is the bonus against the new plan’s limit (a year’s limit is its 30 days), and `limit_percent` is the new limit with the bonus against today’s.
- Paying for such a plan switches (since 7.0): the new plan starts today, the bonus opens as a window of its own on the new plan’s tier until the new plan’s end, the old paid windows close, a card subscription ends at once in Polar, and a Stars subscription stops renewing. `bonus_percent` then shows that bonus against the new plan’s limit, so the plugin can say how much larger the limit is ([Switching plans](Who-pays-for-the-model#switching-plans)).
- `topups` are one-off top-ups for the tier of the paid plan running now, never on a trial or a budget an admin gave: by default €7.50, €14, €27, €66.50 by card and 250, 500, 1000, 2500 ⭐ (`TOPUP_CARD_PRESETS`, `TOPUP_STARS_PRESETS`), each as `percent`, “+N % to the limit”. Only the presets that still fit the license’s room for 30 days (`TOPUP_LIMIT_30_DAYS`) are listed. `available` is `true` while one of them sells (since 7.0). The plugin sells nothing itself: a card top-up goes through the pay page, a Stars one through an [invoice link](#stars-by-an-invoice-link) ([Top-ups](Who-pays-for-the-model#top-ups)).
- `topup_percent` is what the top-ups bought and haven’t spent yet, against the current plan’s limit. `quota.used_percent` counts top-ups as part of the limit: a month with a top-up of 188 % used up to its own limit shows 35 %.
- `methods` and `method_default`: for Russia and Belarus only Stars, and no plan carries `eur`. Elsewhere the way this license paid last comes first, else the card.

`quota.resets_at` is when the current budget ends: the period’s end, or for a year the next monthly refill. A claim code works for 24 hours, and since 7.0 reading it never uses it up. A newer `POST` replaces it. The plugin polls the status every few minutes, tells online operators when `last_payment_at` changes, when `used_percent` passes 80 and 100, and three days before `paid_until`.

### Paying

Since 7.0 `pay_url` opens the server’s pay page. On allay.chat that address leads to the server control panel’s enter page, `/panel/enter#claim=<claim code>`, which trades the code for a session (`POST /api/panel/enter` in the [HTTP API](HTTP-API)) and sells by card through Polar and in Stars. `/api/v2/pay/<claim code>` answers the same by the code alone. `https://t.me/<bot>?start=<claim code>` opens the backend’s Telegram bot. `/start <claim code>` ties the license to that Telegram account and, since 7.0, offers the panel by that code instead of the plans: the bot sells nothing itself ([The bot](Who-pays-for-the-model#the-bot)). Since 7.0, while another account’s own Stars pay for the license, the new account only sees it and asks that payer to hand it over ([Who pays for the model](Who-pays-for-the-model)). Since 7.0, when that account paid in Stars for another server of the same kind that still runs on it, the bot first offers to move it here ([A lost license.key](Who-pays-for-the-model#a-lost-licensekey)). The old license is revoked and keeps `moved_to`, and a Stars renewal for it, whose payload Telegram never changes, books on the license it moved to.

| Plan | Stars | Period |
|---|---|---|
| `week` | 150 | 7 days |
| `month` | 500 | 30 days, renews by itself as a Stars subscription |
| `year` | 5000 | 365 days, the whole year’s limit from day one, at most two months’ worth in each 30 days (since 7.0. Before, 10 000 ⭐ for twelve windows of 30 days) |
| `advanced_month` | 1200 | Since 7.0, on the Advanced tier’s model: 30 days, renews by itself as a Stars subscription |
| `advanced_year` | 10 000 | Since 7.0, on the Advanced tier’s model: 365 days, the whole year’s limit from day one, at most two months’ worth in each 30 days |
| `infinity` | not sold | 366 days. Since 6.9 an owner grants it in the admin panel |

Each plan’s budget is a setting (`PLAN_*_BUDGET`, `PLAN_*_TOTAL`, `PLAN_INFINITY_BUDGET`), and operators see it as a percentage only.

A payment for the same plan while a period runs adds its budget at once and moves `paid_until` further. Another plan switches, as above.

Since 7.0 the backend also sells `month` (€7), `year` (€70), `advanced_month` (€19), and `advanced_year` (€190), and for Solo `solo_month` (€3), `solo_year` (€25), `solo_advanced_month` (€7), and `solo_advanced_year` (€65), by card through Polar, as subscriptions: a month renews every 30 days, a year every 365. Weeks aren’t sold by card. `manage_url` in the status links to Polar’s customer portal, where the payer cancels after signing in with a code sent to their email. The plugin may show it to operators as is.

Since 6.12 a Solo license buys Solo plans instead, and a server’s license never does. They’re sold only while `SOLO_PLANS` is on (off until the mods ship):

| Plan | Stars | Period |
|---|---|---|
| `solo_week` | 50 | 7 days |
| `solo_month` | 150 | 30 days, renews by itself as a Stars subscription |
| `solo_year` | 1500 | 365 days, the whole year’s limit from day one, at most two months’ worth in each 30 days (since 7.0. Before, 3000 ⭐ for twelve windows of 30 days) |
| `solo_advanced_month` | 400 | Since 7.0, on the Advanced tier’s model: 30 days, renews by itself as a Stars subscription |
| `solo_advanced_year` | 4000 | Since 7.0, on the Advanced tier’s model: 365 days, the whole year’s limit from day one, at most two months’ worth in each 30 days |

On the server’s card in the bot’s `/status` the payer hands a Solo license to another player, once every `SOLO_RELEASE_DAYS` (30), and an admin may in the panel any time.

### Stars by an invoice link

Since 7.0 the plugin asks the backend for a Stars invoice link itself, with no claim code and no talk with the bot. The link opens Telegram’s payment form at once:

| Request | Answer |
|---|---|
| `POST /api/v2/license/stars` with `Authorization: Bearer <license>` and `{ "plan", "promo"?, "locale"? }` | `200 { "url", "stars", "renews" }`: an invoice for a plan the status lists with `stars` now, a switch included, at the promo code’s price where the code lowers that plan in Stars. `renews` is `true` for a 30-day subscription. `locale` picks the invoice’s language: en, ru, es, pt, or de, English for the rest |
| `{ "topup": <stars>, "locale"? }` | the same for a one-off top-up of that many Stars: any whole number from `TOPUP_MIN_STARS` to `TOPUP_MAX_STARS` (250–10 000) that fits the room `topups` counts. The plugin offers `topups.presets` with `method: "stars"` |
| both `plan` and `topup`, neither, or `topup` with `promo` | `400 BAD_REQUEST` |
| a plan not sold in Stars now, a top-up that doesn’t fit, a code that doesn’t lower the plan | `409 PLAN_UNAVAILABLE`, `409 TOPUP_UNAVAILABLE`, `409 PROMO_INVALID` with `problem` |
| a backend without the bot, a blocked license, Telegram not answering | `409 STARS_OFF`, `409 LICENSE_BLOCKED`, `502 PROVIDER_FAILED` |
| more than 20 card checkouts and Stars links an hour for one license, or more than 20 promo codes an hour for one license or address | `429 RATE_LIMITED` with `retry_after` |
| a self-hosted backend | `503 BILLING_UNAVAILABLE` |

Whoever pays the link becomes the server’s payer in the bot: `/panel`, the stop and resume buttons, and the payer’s notices (a payment, a failed renewal, a plan that ends without renewing: three days before and on its last day) follow that account, and the account that paid before hears it. While another account’s own Stars pay for the server (its own subscription renews, or a plan’s period it paid still runs), Telegram’s form refuses everyone else, so a kept or forwarded link can’t take a server over. A renewal never changes the payer.

### Server panel links

Since 7.0 a hosted backend gives every license a panel of its server at `PANEL_URL` (`PUBLIC_URL` + `/panel/`, so `https://allay.chat/panel/` there), entered without a password. The plugin asks for a one-time link and shows it only to whoever typed `/allay panel`. A self-hosted backend answers the same request with its Allay panel, so `/allay panel` needs no other call, and `panel` says which one the link opens:

| Request | Answer |
|---|---|
| `POST /api/v2/panel/link` with `Authorization: Bearer <license>` and `{ "user_id"?, "role"? }` | `200 { "panel": "server", "url": "https://allay.chat/panel/enter#<token>", "expires_at", "role" }`. `user_id` is the asking player’s UUID, absent from the console. `role` is `full` for `allay.admin` and `view` for `allay.panel.view`, `view` when absent |
| the same for a blocked license | `403 LICENSE_BLOCKED` |
| the same on a self-hosted backend, with `PLUGIN_TOKEN` | `200 { "panel": "allay", "mode": "signin", "url": "<PUBLIC_URL>/admin", "expires_at": null, "role" }`. While nobody can sign in, the `full` role gets the setup link instead, `mode: "setup"`, as `/allay init` gives it ([Admin panel setup](#admin-panel-setup)). Before 7.0: `404 PANEL_UNAVAILABLE` |
| `{ "role": "full", "recover": true }` on a self-hosted backend | `mode: "recover"` with a recovery link, under the rules of `/allay init`. `409 ADMIN_EXISTS` when the only admin is defined in the environment. The `view` role never gets a setup or recovery code |
| more than 30 links an hour for one license | `429 RATE_LIMITED` with `retry_after` |

Since plugin 7.0 `/allay panel` adds the operator’s pick to the address, before the `#`: `?plan=<plan id>` to pay that plan by card, `?topup=<euros>` for a card top-up of one of `topups.presets`, and `?open=restore` for restoring a purchase. The enter page opens the License page with them: `?plan=` marks that plan and picks the card, `?topup=` marks that top-up, and `?open=restore` scrolls to restoring a purchase. They name nothing secret, and a page that doesn’t know them opens the panel as usual.

The token after `#` never reaches a server’s log or a `Referer`. It is 32 random bytes, works once and for 10 minutes, and the backend keeps only its SHA-256. The enter page trades it for a session at `POST /api/panel/enter` ([HTTP API](HTTP-API#other-endpoints)). The session lasts 24 hours without requests and at most 7 days, and it knows the player who asked by pseudonym only. The bot’s `/panel` gives the same link, with the `payer` role, to whoever paid for the server in Stars from that Telegram account. The claim code from `/allay link` opens the same panel as the server’s cabinet, with the `full` role: the enter page sends `{ claim }` instead of a token, and the operator comes back from a bookmark for as long as the session lives.

## Admin panel setup

Since server 5.7 and plugin 5.9. The backend has a web admin panel at `<PUBLIC_URL>/admin`. On a self-hosted backend (`SELFHOSTED=1`), an operator creates its first account from the game with `/allay init`, which calls the following. Since 7.0 `/allay panel` gets the same links from `POST /api/v2/panel/link` ([Server panel links](#server-panel-links)). Since 6.0 it wants the backend’s `PLUGIN_TOKEN` (`401` without it): a recovery code resets any account’s password, so only the backend’s own plugin may ask for one.

| Request | Answer |
|---|---|
| `POST /api/v2/admin/init`, no body | `200 { "url": "<PUBLIC_URL>/admin/setup?code=<code>", "expires_at", "mode": "setup" }` while the panel has no admin. The code works once and for 30 minutes. A new call replaces a pending one |
| the same once an account exists (since server 5.10) | `200 { "url": "<PUBLIC_URL>/admin/recover?code=<code>", "expires_at", "mode": "recover" }`: a recovery link that sets a new password for any account the panel keeps. Same rules: once, 30 minutes, a new call replaces a pending one. Setup and recovery codes never stand in for each other |
| the same when the only admin is defined in the environment, or on servers before 5.10 once an admin exists | `409 { "error": { "code": "ADMIN_EXISTS", … }, "url": "<PUBLIC_URL>/admin" }` |
| the same on a backend with billing on | `404 { "error": { "code": "NOT_SELFHOSTED", … } }` for a license holder, `401` for anyone else: its first admin comes from a code in its own log |

The plugin shows the link only to whoever ran the command, as a clickable chat line, and never logs it. From the console it prints it to the console. It reads `mode` to say which link it is, and an answer without `mode` is a setup link. Older backends answer `404` without that code: the plugin then says the backend has no panel.

The recovery page posts `{ code, username, password }` to the panel’s `POST /api/admin/recover`. It sets the new password, ends every session of that account, writes `recover` to the audit log, and signs in. A wrong or spent code answers `400 BAD_CODE`, and five of them from one address lock recovery for 15 minutes. The environment’s admin (`ENV_ADMIN`) and an unknown name (`NO_ACCOUNT`) keep the code alive.

Next: [Architecture](Architecture)
