The backend serves a web admin panel, Allay Room, at `/admin`. There you change every setting, manage admin accounts, and see what the backend does. On a self-hosted backend its sidebar links the project’s source, issues, discussions, and releases.

## What the panel shows

- Questions, cost, players, servers, errors and cancellations, answer times, tokens, web searches, the cost of a question, models, tools, and the busiest players, by day.
- Each run’s numbers and the shape of its trace: steps, models, tools and whether they worked, tokens, and timings, with the player and the server it ran on. Since 6.9 the words in a trace are sealed. An owner opens one run with **Show text** on its page to look into a reported problem, after a confirmation, and every look lands in the audit log.
- The audit log, filtered by area (accounts, settings, players, licenses, payments, opened runs) and by who, with each change as its old and new value.
- With billing on: licenses, payments, revenue, refunds, budgets granted by hand, and blocked licenses. Since 7.0 the Revenue page counts card payments next to Stars: net Stars, net by card in each currency, and an estimate of both in dollars (`STAR_USD` a Star, $1.15 a euro by card with VAT and Polar’s fees still inside), with the chart in dollars and a card column by week or month. `GET /api/admin/billing/revenue` adds `card` by currency in cents, `stars_usd`, `card_usd`, and `eur_usd`, and its `usd` counts both. “Refund and revoke” on a license’s page names what goes back each way, Stars through the bot and a card through Polar. It returns every payment, stops its subscription (a card subscription ends at once, so Polar’s portal shows it ended), tells a Stars payer in Telegram, and revokes the license for good: its key answers `LICENSE_INVALID`, and the server takes a new license with `/allay link`. Telegram refunds only whole payments, so there is no partial refund. **Delete** removes a license and its budget windows, but its payments stay. Blocking or deleting a license stops its subscription, and unblocking leaves renewal to the payer. While a license is blocked, a renewal its payer resumes stops again, and one charged anyway goes back. A paid license without a refund sends you to “Refund and revoke” first, naming the Stars and card money it holds, and only an owner may delete it anyway, after a warning about the payer’s rights and a second agreement. In the API, `DELETE /api/admin/licenses/{id}` answers `409 PAID` with `{ stars, card, payments }` while the license holds unrefunded payments, and `{ "force": true }` deletes it anyway, from an owner only (`403` for anyone else).

Nobody sees what players asked, what Allay answered, what tools were given and returned, or what Allay remembers about a player. The backend never sends those to the browser, whatever the role. Since 6.4 the panel names players with the name and UUID of their last question and shows their faces (see [Security and privacy](Security-and-privacy)).

Statistics come from a `runs` collection, one document per run with numbers only, kept 730 days, plus daily rollups whose sums stay forever and whose lists of players go after 730 days. Since 6.28 each failed tool call carries a code instead of its words (`invalid_args`, `wrong_agent`, `no_plan`, `changed`, `too_far`, `unknown_name`, `no_station`, `empty_slot`, `wrong_item`, `no_task`, `not_allowed`, `unavailable`, `no_player`, `timeout`, `cancelled`, `crashed`, `other`), and the Dashboard’s tool table shows each tool’s three most common causes.

## Servers

The Servers page lists each Minecraft server with its name (`server.name` in the plugin’s config, Allay 6.5, unique on the backend), its domain (`server.address`, Allay 6.4), its license, the game software and the plugin’s version (Runtime), with the mod and where it runs once a Fabric or NeoForge build reports them (since 6.12), questions, and when it was last used. Admins also see the IP it connects from. One marked **internal** reaches the backend over a private network they share, like a plugin on the same machine. Tables never show a MOTD.

Clicking a server opens its page (`GET /api/admin/servers/{tenant}/{server id}`): its details, its MOTD line by line in a block of its own (the only place the panel shows a MOTD), its license as a button, every player who asked there, and its newest runs. A run names its server as a button too.

## Licenses

With billing on, the Licenses page lists each license by the name its owner gave a server behind it (`server.name`), else the name the license got at `/allay link`, else its id, its server and domain, status, plan, paid period, and a budget bar that fills as money goes: a full bar means the limit is spent. A license’s page shows its plan (a hand-given budget of Infinity’s size counts as Infinity), the paid date with the days left, what’s left of the budget now, when it resets with how many days it lasts at the open windows’ average spend a day, its details (a budget given by hand stands in for a payment on a license nobody paid for), the servers behind it as cards that open their pages, its budget windows with the same bars, and its payments. Actions are grouped: **Budget** (grant, extend, and for owners **Grant Infinity**; since 6.36 a grant as large as Infinity's budget is the owner's too), **Access** (block, refund and revoke), and **Delete**. Since 7.0 a license on a trial alone shows **Trial** as its status, its details say whether the trial is its own or shared with a server it was recognised as, its windows mark trials, and admins see the fingerprints trials keep about its servers. **Budget** has **Give a trial** for admins (`POST /api/admin/licenses/{id}/trial`): a trial of its own for a server scoring took for another, without scoring but counted against the shared windows, written to the audit log. The **Trials** card at the top of the Licenses page shows how full the 24-hour, 7-day, and 30-day windows are and when the next trial fits (`GET /api/admin/billing/trial`). Since 7.0 admins see the email of whoever pays for the license by card, and the payments table shows a card payment in euros. A license whose subscription moved after a lost `license.key`, by a card receipt or in the bot, names the license it moved to and when, and that license names where it came from, each a link to the other (`moved_to`, `moved_at`, and on a license’s own page `moved_from`). When a switch of plans couldn’t end the old subscription at its provider (Polar or Telegram failed), the details show **Replaced subscription still running** with its first payment (`unended_subscription`): its renewals are refunded, and the row goes once Polar reports the subscription revoked, the payer cancels it in Telegram, or a later attempt ends it. An owner edits the license’s stored name, shown only while none of its servers has a name of its own, and the language the bot writes in (`PATCH /api/admin/licenses/{id}` with `name` and `language`). Since 6.12 a license’s details show its kind, a server’s or **Solo**, and for a Solo one since when its player has it. **Access** then has **Hand to another player** for admins (`POST /api/admin/licenses/{id}/release`), and an owner makes a license Solo or a server’s (`PATCH` with `kind`). Either way it starts over without a player.

### A server's own limits

Since 7.0 **Limits** on a license’s page shows every limit of a server for that license alone, grouped as questions on this backend’s models, questions on the server’s own key, players and servers, the agent, payments, and the panel and the bot. Each field names its setting and the default it falls back to, from `allay.toml`, the environment, or Settings. An empty field takes the default. A value counts for every server of the license from its next question and stays after a restart. Every role sees them, and admins and owners change them. Each change goes to the audit log as `license.limits` with the old and the new value.

These settings can be set per license: `HOSTED_PER_MINUTE`, `HOSTED_CONCURRENT`, `HOSTED_CONCURRENT_LICENSE`, `HOSTED_QUEUE`, `HOSTED_QUEUE_SECONDS`, `BYOK_PER_MINUTE`, `BYOK_PER_DAY`, `BYOK_CONCURRENT`, `PLAYER_WRITES_PER_MINUTE`, `MEMORY_MAX`, `DEATHS_MAX`, `MAX_PLAYERS_PER_LICENSE`, `MAX_SERVERS_PER_LICENSE`, `CHAT_LINES_PER_MINUTE`, `MAX_AGENT_STEPS`, `MAX_TASK_STEPS`, `TOPUP_LIMIT_30_DAYS`, `CHECKOUTS_PER_HOUR`, `PROMOS_PER_HOUR`, `TRANSFERS_PER_HOUR`, `PANEL_LINKS_PER_HOUR`, and `HANDOVERS_PER_DAY`. The backend’s own ceilings stay common: `MAX_ACTIVE_RUNS`, `BYOK_ACTIVE_RUNS`, the trials’ windows, and `LICENSES_PER_ADDRESS_DAY`.

In the API, `GET /api/admin/licenses/{id}/limits` answers `{ limits: [{ key, group, type, min, max, description, value, default }] }`, where `value` is the license’s own or `null`. `PUT` with `{ "values": { "HOSTED_CONCURRENT": 100, "HOSTED_QUEUE": null } }` sets a value or gives the default back, for admins and owners. A value out of its setting’s bounds, or a key that isn’t a server’s limit, answers `400 INVALID` with `errors` by key.

Since 7.0 **Grant a budget** takes a tier, and a license’s windows show theirs. **Personal offers** on a license’s page make a plan for that license alone (`POST /api/admin/licenses/{id}/offers`): a name, a tier, days, a budget with an optional most in each 30 days, prices in Stars and euros (at least one), and whether it renews, which needs 30 or 365 days. **Withdraw** (`…/offers/{offer}/withdraw`) stops its sale, and what was sold keeps renewing. Both go to the audit log.

## Promo codes

Since 7.0 the **Promo codes** page lists every code with its value, state, uses, and end, and searches by code or batch. **Make codes** makes one code you name or a batch of up to 1000 random ones after a prefix (`POST /api/admin/promos`): a percentage off, an amount off in euros and Stars, or a gift of days and a budget on a tier. It takes the plans it lowers (none: every plan on sale), whether card renewals keep the discount, uses in all and per license, and the dates it starts and ends. Only an owner makes a gift as large as Infinity’s budget. A code’s page shows its settings, its Polar discount, and who used it when, and an admin turns it off there (`PATCH /api/admin/promos/{code}`). A batch’s codes show once, after making them. The audit log names the batch, never its codes. How payers use them: [Who pays for the model](Who-pays-for-the-model#personal-offers-and-promo-codes).

**Notify license holders**, an owner’s button on the Licenses page, sends one text through the bot to every license’s Telegram chat, 20 a second (`POST /api/admin/licenses/notify` with `{ text, licenses? }`, up to 3000 characters, optionally only the listed licenses). It answers how many got it, failed, or have no chat yet, and the audit log keeps the counts, not the text. Use it for a breach notice the servers’ owners must get without delay (GDPR art. 33(2)).

## Players

The Players page lists players with their face, name, servers, questions, errors, tokens, average answer time, cost, language, and first and last question. Players who last asked before 6.4 show their pseudonym until their next question. The search is a dropdown: it takes the start of a name, a UUID, or a pseudonym, picking a player opens them, and Enter filters the table. A player’s page adds their UUID, operator status, every server they asked on with their own numbers there, questions by day and by hour, and their kinds of runs, models, and tools.

A player’s page has **Actions** for admins, on one server the player asked on:

- **Clear session**: Allay forgets the conversation so far, as after the player’s own `/allay new`. Memories stay.
- **Block** and **Unblock**: a blocked player gets `PLAYER_BLOCKED` on that server until someone unblocks them. **Blocked players** on the Players page lists every block, erased players too.
- **Erase**: memories, deaths, the player’s state, session, agents’ threads, and traces go, and runs keep only numbers.

The backend finds who a pseudonym is in the player directory (everyone who asked since 6.4), among the players who agreed to the notice on that server (since 6.1), or among those with memories there. When none knows them, there’s no session to clear, and erasing removes what’s left: their runs’ ties and traces. **Erase a player** under the list picks the player by name from every server’s players, with face, UUID, and server, and still takes a UUID or a pseudonym typed in, with the server to erase them on. Every action lands in the audit log under the pseudonym.

## Create the first account

On a self-hosted backend (`SELFHOSTED=1`, with `PLUGIN_TOKEN` set in the backend and the plugin):

1. In the game, as an operator, run `/allay panel` and click **Open the Allay panel** (`/allay init` before plugin 7.0).
2. The plugin shows a link that works once, for 30 minutes. A new link replaces a pending one.
3. Open it: the setup page makes you the panel’s owner.

A backend with billing on can’t be set up from the game. It prints a setup code to its log at start instead (“No admin yet: open …/admin/setup and enter the setup code …”): open `<PUBLIC_URL>/admin/setup` and enter it.

With `ADMIN_USERNAME` and `ADMIN_PASSWORD` (or `ADMIN_PASSWORD_HASH`) in the environment or in `allay.toml` (`admin.username`, `admin.password`, `admin.password_hash`), that account is the owner, setup is off, and the panel goes straight to sign-in. Since 7.0 the image makes the hash, so the password itself stays out of the configuration: run `docker compose run --rm allay bun dist/application/config.js hash` and type the password at its prompt, or pipe it in. It takes 10 to 200 characters, as the panel does, and prints an argon2id hash.

## Recover a forgotten password

1. On a self-hosted backend that already has an account, run `/allay panel` and click **Forgot the password?** (`/allay init` again before plugin 7.0).
2. This time the link opens a recovery page, with the same rules: once, for 30 minutes.
3. Enter your name and a new password. Every other session of that account ends, and the audit log notes it.

An owner can also set a new password for anyone on the Accounts page, typed or made with **Generate** (20 random characters, shown and copied to give to the person). On a backend with billing on, that’s the only way back. The environment’s admin is the last resort: its password lives in `ADMIN_PASSWORD` or `ADMIN_PASSWORD_HASH`, never in the panel.

## Roles

- **Owners** do everything, other accounts included.
- **Admins** change settings and billing, and clear, block, and erase players.
- **Viewers** only read: pseudonyms and numbers, without players’ names, faces, or ids (since 6.9), and without payers’ Telegram ids. A card payment’s order id shows only its first 8 characters, since with the payer’s email it moves the subscription.

Every change lands in the audit log with its old and new value, secrets masked, kept 730 days (365 before 6.9). The API shows only the last four characters of a secret.

## Sessions and sign-in

A session lasts 7 days from its last use, in an HttpOnly, SameSite=Strict cookie. Sign-in locks for 15 minutes after 5 wrong passwords for one name, or 10 from one address (an IPv6 /64 counts as one). Since 6.36 wrong setup and recovery codes count only against the address that sent them, so nobody can lock everyone out with wrong codes. A name’s lock doesn’t apply to an address that name signed in from in the last 30 days, so an attacker guessing a password doesn’t lock the owner out. Behind a proxy, set `TRUSTED_PROXIES`, or every visitor shares the proxy’s address.

## The server control panel

Since 7.0 a backend with billing on serves a second panel at `/panel`, the same build in another mode: the server control panel, where the operator of one server on allay.chat sees their own server and nothing else. It has no accounts. `/allay panel` in the game or the console, or the bot’s `/panel` for whoever pays in Stars, gives a one-time link to `/panel/enter#<token>`. The page takes the token out of the address at once and trades it for a session of up to 7 days. Without a session, `/panel/` explains how to get a link. On allay.chat the site’s header leads there with its “Server control panel” button, its FAQ says how to sign in, and the site’s Worker passes `/panel` and `/panel/*` to the backend. An older plugin’s pay link, `https://allay.chat/pay/<claim code>/`, lands on `/panel/enter#claim=<claim code>` instead of the site’s old pay page. The backend answers `/pay/` the same way itself, so a copy of allay.chat on its own domain needs no site in front ([A copy of allay.chat on your own domain](Self-hosting-with-Docker#a-copy-of-allaychat-on-your-own-domain)). The panel names the address it’s opened at, never allay.chat. A self-hosted backend has no server panel: `/panel/` says so and points to `/admin`.

Its pages, all on `/api/panel` ([HTTP API](HTTP-API#other-endpoints)):

- **Overview**: the plan with the limit used as a bar, the last day, 7 days, and 30 days in questions, players, errors, and money, and the number of servers, players, and blocked players.
- **Usage**: questions by day split into answered, errors, and cancelled, the money spent each day, the models that answered, and the tools with their failures, over 7, 30, or 90 days.
- **Players**: the server’s players with names from its directory (a player with full privacy on by pseudonym only), a search, the blocked ones, and each player’s page with their questions as numbers.
- **Servers**: every server on the license, a network’s too.
- **License**: the plan, tier, limit, renewal, and Polar’s portal for a card subscription, then buying from top to bottom: the plans by tier with their prices, the current one marked and the others with a switch’s “+N % to the limit”, a promo code, top-ups on a paid plan, restoring a purchase, and a Solo license’s player. A card opens Polar’s checkout and comes back to `/panel/license?checkout=<id>`, Stars open Telegram’s payment form from an invoice link in a new tab, and the page updates by itself once the payment lands. Russia and Belarus see Stars only (by Cloudflare’s `cf-ipcountry`), everyone else the card first and Stars second. `/allay panel`'s picks (`?plan=`, `?topup=`, `?open=restore`) and `?promo=` open the page at that place.
- **Sign-ins**: who has the panel open, with which role, and the server’s journal.

A plan’s money shows as a share of the limit open now, a server’s own key (BYOK) in dollars. No page shows what anyone asked, what Allay answered, or what it remembers.

The full role (`allay.admin` in the game) blocks and unblocks a player on this server, clears a player’s conversation with Allay as their `/allay new` does, clears the server’s shared conversation of public questions on one server or all, and signs every browser out. Each asks first. The view-only role (`allay.panel.view`) sees the same pages without those buttons, and the prices with their buttons off and marked “view only”. A payer from the bot sees the license only and pays there, as the full role does. Restoring Stars through the bot takes the full role, since whoever opens that link ties the server to their Telegram account. Nobody erases a player’s data here: that stays with the player (`/allay forget`) and allay.chat.

The server panel speaks English, Russian, and Spanish. It starts in the browser’s language and keeps the reader’s pick in that browser. The Allay panel at `/admin` stays in English.

## Settings

Each setting shows a plain name next to the name of the environment variable it was before 5.7, and where its value comes from: the environment (locked), [`allay.toml`](Configuration-file), the panel, or the default. A save in the panel wins over the file, and the environment wins over both. Changes apply to the next run, except those marked “after a restart”. A self-hosted backend hides the billing, card, and Telegram groups. The model field marks the recommended model and offers it in one click. The environment card shows where the secrets key comes from with its last four characters, never more, and which settings file and profile the backend read.

### Model

| Setting | What it does | Default |
|---|---|---|
| `OPENROUTER_API_KEY` | OpenRouter key for runs on this backend’s own key | required for answers |
| `OPENROUTER_API_URL` | OpenRouter API address. Since 6.36 a new address asks for `OPENROUTER_API_KEY` again in the same save | `https://openrouter.ai/api/v1` |
| `OPENROUTER_API_MODEL` | The agent’s model. `~anthropic/claude-haiku-latest` is the recommended one. It must support tool calling: `perplexity/sonar*` won’t do | `~anthropic/claude-haiku-latest` (since 6.9) |
| `OPENROUTER_REASONING_EFFORT` | How hard a model that reasons thinks: `low`, `medium`, `high`, or `unset`, which sends nothing, so OpenRouter leaves it to the model and Claude models don’t reason at all | `medium` (since 6.9) |
| `OPENROUTER_PROMPT_CACHE` | How long Claude models keep the stable start of the prompt (Allay’s rules, the server’s expansions and about text) cached: `1h` lets every question within the hour, any player’s, read it from the cache, at twice the input price for the write instead of 1.25×; `5m` caches only within a run and questions minutes apart | `1h` (since 6.35) |
| `OPENROUTER_DATA_COLLECTION` | `deny` routes requests only to providers that don’t store or train on them, and `allow` lets OpenRouter pick any | `deny` (since 6.9) |
| `TIER_ADVANCED_MODEL` | The model of the Advanced tier, for plans that buy it. Basic runs on `OPENROUTER_API_MODEL`. It must support tool calling. Since 7.0 | `~anthropic/claude-sonnet-latest` |
| `TIER_ADVANCED_SEARCH_MODEL` | The Advanced tier’s search model without a Perplexity key. Empty takes `SEARCH_MODEL`. Since 7.0 | empty |
| `TIER_ADVANCED_REASONING` | How hard the Advanced tier’s model thinks. `inherit` takes `OPENROUTER_REASONING_EFFORT`. Since 7.0 | `inherit` |
| `API_NAME` | The name OpenRouter shows for this backend’s requests | `allay` |

### Search

| Setting | What it does | Default |
|---|---|---|
| `PERPLEXITY_API_KEY` | Perplexity’s Search API for web search on the backend’s own key | unset, so `SEARCH_MODEL` searches |
| `SEARCH_MODEL` | Online model for web search without a Perplexity key, and for servers with their own key | `perplexity/sonar` |
| `SCHEMATICS_REPO` | The GitHub repository whose `index.json` the build search reads, as owner/name. Since 6.33 | `allay-ai/schematics` |
| `SCHEMATICS_REFRESH_SECONDS` | How often the build search looks for a newer catalog. Since 6.33 | `600` |
| `OPENROUTER_API_CTX` | Search context size of the online model: `low`, `medium`, `high` | `medium` |

### Limits

| Setting | What it does | Default |
|---|---|---|
| `TOOL_TIMEOUT_MS` | How long to wait for the plugin’s tool result | `15000` |
| `MAX_AGENT_STEPS` | Model calls per question | `26` (since 6.9) |
| `MAX_TASK_STEPS` | Model calls per wake of an automation agent | `32` (since 6.9) |
| `MAX_ACTIVE_RUNS` | Streaming questions at once | `200` |
| `SSE_PING_MS` | Ping interval that keeps proxies from closing the stream | `15000` |
| `RUN_DETACH_SECONDS` | How long a run goes on after its plugin’s connection dropped, waiting for it to read on. Since 6.31 | `240` |
| `RUN_LINGER_SECONDS` | How long a finished run’s events stay for a plugin that lost the last of them. Since 6.31 | `120` |
| `RUN_JOURNAL_BYTES` | The most of a run’s events kept for a plugin to read again. Since 6.31 | `4000000` |
| `MEMORY_MAX` | Memories a player may keep, places included. Since 6.9 | `200` |
| `DEATHS_MAX` | Deaths kept per player, newest first. Since 6.9 | `100` |
| `CHAT_LINES_PER_MINUTE` | Chat lines one server may hand over a minute for `chat_history` (on a hosted backend, one license). Past it a batch gets `429 RATE_LIMITED` and waits. Since 7.0, before that fixed at 1200 | `1200` |
| `CALC_TIMEOUT_MS` | How long `exact_calculations` gives one expression | `1000` |

### Sessions

| Setting | What it does | Default |
|---|---|---|
| `CHAT_TTL_SECONDS` | How long a chat session lives after the last question | `2592000`, 30 days (since 6.9) |
| `PUBLIC_CHAT_TTL_SECONDS` | How long a server’s thread of public questions lives after the last one | `7200` |
| `TASK_CHAT_TTL_SECONDS` | How long an automation agent’s thread lives after its last wake | `7200` |
| `TASK_CHAT_MAX_KEEP_SECONDS` | The longest an agent waiting for items may keep its thread after its last wake (`task.keep_until`). Since 6.31 | `604800` |
| `CHAT_FOLD_TOKENS` | A session folds into its summary past this many tokens | `32000` |
| `CHAT_KEEP_TOKENS` | About how many tokens of the newest exchanges stay verbatim after a fold | `12000` |
| `CHAT_MAX_TOKENS` | Past this many tokens, a session folds before the answer | `42000` |

### Tracing

| Setting | What it does | Default |
|---|---|---|
| `TRACE_SAMPLE` | The share of runs traced: 0 turns tracing off. After a restart | `1` |
| `TRACE_DAYS` | How long traces stay, in days. After a restart | `30` (since 6.9) |

### Billing (hosted backends only)

| Setting | What it does | Default |
|---|---|---|
| `PLAN_WEEK_STARS`, `PLAN_MONTH_STARS`, `PLAN_YEAR_STARS` | Prices in Stars. `PLAN_STARS=week=1,month=1,year=1` from before 5.7 still sets all three, for a test payment you refund, with a warning since 7.0. A year costs about ten months since 7.0 | `150`, `500`, `5000` |
| `PLAN_WEEK_BUDGET`, `PLAN_MONTH_BUDGET`, `PLAN_YEAR_BUDGET` | What a period’s runs may cost, in US dollars. A year’s is the most it spends in each 30 days from the purchase | `0.75`, `3`, `6` |
| `PLAN_YEAR_TOTAL` | What a year’s runs may cost in all, in US dollars, open from the first day. Since 7.0. A year bought earlier keeps twelve windows of `PLAN_YEAR_BUDGET` | `36` |
| `PLAN_MONTH_EUR`, `PLAN_YEAR_EUR`, `PLAN_SOLO_MONTH_EUR`, `PLAN_SOLO_YEAR_EUR` | Prices by card in euros, VAT included. A month renews every month and a year every 365 days. `0` doesn’t sell the plan by card, and weeks are never sold by card, since the card’s fixed fee would eat up to half the price. Since 7.0 | `7`, `70`, `3`, `25` |
| `PLAN_ADVANCED_MONTH_STARS`, `PLAN_ADVANCED_MONTH_EUR`, `PLAN_ADVANCED_MONTH_BUDGET` | An Advanced month, on the Advanced tier’s model: Stars, euros by card, and its budget in US dollars. Since 7.0 | `1200`, `19`, `8` |
| `PLAN_ADVANCED_YEAR_STARS`, `PLAN_ADVANCED_YEAR_EUR`, `PLAN_ADVANCED_YEAR_TOTAL`, `PLAN_ADVANCED_YEAR_BUDGET` | An Advanced year: Stars, euros, its budget in all, and the most in each 30 days. Since 7.0 | `10000`, `190`, `96`, `16` |
| `PLAN_SOLO_ADVANCED_MONTH_STARS`, `_EUR`, `_BUDGET` | A Solo Advanced month. Since 7.0 | `400`, `7`, `2.7` |
| `PLAN_SOLO_ADVANCED_YEAR_STARS`, `_EUR`, `_TOTAL`, `_BUDGET` | A Solo Advanced year. Since 7.0 | `4000`, `65`, `32`, `5.4` |
| `SOLO_PLANS` | Sell Solo plans, for one player in their own game, and make new licenses from a player’s game Solo (see [Who pays for the model](Who-pays-for-the-model)). Since 6.12 | `false` |
| `PLAN_SOLO_WEEK_STARS`, `PLAN_SOLO_MONTH_STARS`, `PLAN_SOLO_YEAR_STARS` | Solo prices in Stars. Since 6.12 | `50`, `150`, `1500` |
| `PLAN_SOLO_WEEK_BUDGET`, `PLAN_SOLO_MONTH_BUDGET`, `PLAN_SOLO_YEAR_BUDGET` | What a Solo period’s runs may cost, in US dollars (a year’s most in each 30 days). Since 6.12 | `0.25`, `1`, `2` |
| `PLAN_SOLO_YEAR_TOTAL` | What a Solo year’s runs may cost in all, open from the first day. Since 7.0 | `12` |
| `SOLO_RELEASE_DAYS` | How often a Solo license’s payer may hand it to another player in the bot or, since 7.0, on the pay page, in days. `0` any time. Since 6.12 | `30` |
| `PLAN_INFINITY_BUDGET` | What Infinity’s 366 days may cost in all, in US dollars. Never sold: an owner grants it on a license’s page. Since 6.9 | `1000` |
| `BYOK_PER_MINUTE`, `BYOK_PER_DAY`, `BYOK_CONCURRENT` | Limits for a server with its own key, per license | `20`, `2000`, `4` |
| `BYOK_ACTIVE_RUNS` | Questions at once from all servers with their own key together, so free servers can’t take every slot from paying ones | `100` |
| `PLAYER_WRITES_PER_MINUTE` | Writes a minute from one license to its players' data, its servers, and export links; erasures don't count. Past it a write gets `429 RATE_LIMITED`. Since 6.36 | `600` |
| `MAX_PLAYERS_PER_LICENSE` | Players with an agreement in force on one license; a new one past it gets `403 PLAYER_LIMIT`. Since 6.36 | `5000` |
| `MAX_SERVERS_PER_LICENSE` | Servers one license may have seen in 30 days; a new one past it gets `409 SERVER_LIMIT` and isn't listed. Since 6.36 | `10` |
| `HOSTED_PER_MINUTE` | Questions a minute from one server on a license’s money. Past it a question gets `429 RATE_LIMITED` with `retry_after`. Since 7.0 | `1000` |
| `HOSTED_CONCURRENT`, `HOSTED_CONCURRENT_LICENSE` | Questions in work at once on a license’s money: from one server, and from all servers of the license together, so a network’s servers don’t wait on each other. A question past either waits in line for a place instead of being refused. Since 7.0, before that 4 per license and refused at once | `20`, `60` |
| `HOSTED_QUEUE` | Questions that may wait in line on one server. One more gets `429 RATE_LIMITED` with `retry_after`. `0` waits for nothing. Since 7.0 | `200` |
| `HOSTED_QUEUE_SECONDS` | How long a question waits in line before it gets `RATE_LIMITED`, in seconds. Since 7.0 | `120` |
| `CHECKOUTS_PER_HOUR` | Card checkouts and Stars invoice links an hour for one license, together. Since 7.0 | `20` |
| `PROMOS_PER_HOUR` | Promo codes tried an hour, per license, address, and Telegram account. Since 7.0 | `20` |
| `TRANSFERS_PER_HOUR` | Tries an hour to move a card subscription onto a license, per license and per address. Since 7.0 | `5` |
| `PANEL_LINKS_PER_HOUR` | Links into the server panel an hour for one license, from `/allay panel` and the bot. Since 7.0 | `30` |
| `HANDOVERS_PER_DAY` | Requests a day for one license to hand a server over in the bot. Since 7.0 | `3` |
| `PAYMENT_PROVIDERS` | The ways to pay, comma-separated: `stars`, `polar`, or `none`. Empty, every provider whose token is set sells. After a restart. Since 7.0 | empty |
| `PAY_URL` | The address `/allay link` of a plugin before 7.0 and the bot open, with the claim code after it. Since 7.0. It leads on to the server control panel (`/panel/enter#claim=<claim code>`): allay.chat’s site sends it there, and the backend answers its own `/pay/` the same way | `PUBLIC_URL` + `/pay/` |
| `PAY_ON_SITE` | `/allay link` opens the pay page. Off, it opens the bot, as before 7.0 | on |
| `LICENSES_PER_ADDRESS_DAY` | New licenses one address may make in 24 hours (an IPv6 /64 counts as one). 500 an hour from everyone stays the ceiling. Since 7.0, before that 10 an hour | `5` |
| `STAR_USD` | What a Star brings in US dollars, for the revenue estimates and what a top-up in Stars buys | `0.013` |
| `TOPUP_MARKUP` | What stays with us of a top-up, as a multiple of the budget it buys: `1.15` keeps 15 % over its cost. Since 7.0 | `1.15` |
| `TOPUP_CARD_PRESETS` | Top-ups offered by card, in euros with VAT, comma-separated. `none` offers none, and amounts outside `TOPUP_MIN_EUR`–`TOPUP_MAX_EUR` are left out. Since 7.0 | `7.5, 14, 27, 66.5` |
| `TOPUP_STARS_PRESETS` | Top-ups offered in Stars, comma-separated. `none` offers none, and amounts outside `TOPUP_MIN_STARS`–`TOPUP_MAX_STARS` are left out. Since 7.0 | `250, 500, 1000, 2500` |
| `TOPUP_MIN_EUR`, `TOPUP_MAX_EUR` | The smallest and the largest top-up by card, in euros with VAT. Since 7.0 | `5`, `100` |
| `TOPUP_MIN_STARS`, `TOPUP_MAX_STARS` | The smallest and the largest top-up in Stars. 10 000 is Telegram’s cap for one invoice. Since 7.0 | `250`, `10000` |
| `TOPUP_LIMIT_30_DAYS` | The most budget top-ups may add to one license in 30 days, in US dollars, by card and Stars together. `0` sells none. Since 7.0 | `200` |
| `TRIAL_BUDGET`, `TRIAL_DAYS` | A new license’s trial for its first questions on our models, in US dollars, and how many days it lasts. `0` turns trials off. Since 7.0 (see [Who pays for the model](Who-pays-for-the-model#the-trial)) | `0.1`, `7` |
| `TRIAL_WINDOW_DAY`, `TRIAL_WINDOW_WEEK`, `TRIAL_WINDOW_MONTH` | All trials together in the last 24 hours, 7 days, and 30 days: what they spent plus what running trials still hold, in US dollars. A new trial starts only if it fits all three | `3`, `12`, `30` |
| `TRIAL_CONCURRENT` | Trial answers at once from every license together | `5` |
| `TRIAL_MATCH_SCORE` | Points against a kept fingerprint that make a new license the same server, sharing its trial | `50` |
| `TRIAL_SIMILAR_HIGH`, `TRIAL_SIMILAR_LOW` | Trigram similarity of a name or MOTD for full and for partial points | `0.8`, `0.65` |
| `TRIAL_NAME_POINTS`, `TRIAL_NAME_PARTIAL_POINTS` | Points for a similar name | `60`, `35` |
| `TRIAL_MOTD_POINTS`, `TRIAL_MOTD_PARTIAL_POINTS` | Points for a similar MOTD | `45`, `25` |
| `TRIAL_PLAYERS_POINTS` | Points for the same unusual `max-players`, only next to a name or MOTD that scored | `15` |
| `TRIAL_MIN_LENGTH` | A normalised name or MOTD shorter than this isn’t compared | `4` |
| `TRIAL_COMMON_WORDS` | Comma-separated words taken out of names and MOTDs before they’re compared | `server, smp, survival, minecraft, mc, craft, network, сервер, выживание` |
| `TRIAL_DEFAULT_MOTDS` | Comma-separated MOTDs that score nothing, `*` for any text. Add hosting providers’ stock MOTDs here | `A Minecraft Server, * - New World` |
| `TRIAL_DEFAULT_MAX_PLAYERS`, `TRIAL_LAN_MAX_PLAYERS` | Stock `max-players` of a dedicated server and of a LAN world, which score nothing | `20`, `8` |

### Card payments (hosted backends only)

Since 7.0 Polar sells subscriptions by card as the merchant of record: it takes the money, pays the VAT, and pays out the rest. Each plan sold by card is a product in Polar: a subscription every month or every year, with one fixed price in euros of its `PLAN_*_EUR` and the tax behaviour “inclusive”, so the price holds VAT for every buyer. A month renews every month, a year every year, and both stop in Polar’s customer portal. Turn off plan and seat changes in the portal’s settings. A switch you make in Polar’s dashboard charges only the difference: the backend books that order as money that came in, counts it in revenue, and marks it “plan change, no new period” on the Payments page. It opens no budget and moves no end date, and the license keeps its plan until the next renewal opens what the new product sells.

Polar sends its events to `API_URL/api/polar/webhook`. Create the endpoint in the “Raw” format with the API version 2026-10, and subscribe it to `order.paid`, `order.refunded`, `subscription.canceled`, `subscription.uncanceled`, `subscription.revoked`, `dispute.created`, and `dispute.updated`. The backend pins the same version on every call it makes (the `Polar-Version` header). Polar retires a version about nine months after it appears, 2026-10 in April 2027, so a newer backend moves both together.

Try it all on the sandbox first: `POLAR_MODE` `sandbox`, a sandbox token, and the sandbox’s own products and endpoint. Polar’s test card is 4242 4242 4242 4242. Don’t test production with a real card: Polar takes that for card testing. A 100% discount code does the same job.

| Setting | What it does | Default |
|---|---|---|
| `POLAR_ACCESS_TOKEN` | Polar’s organization access token, with `checkouts:write`, `subscriptions:write`, `refunds:write`, and `orders:read`. Without it nothing is sold by card | unset |
| `POLAR_WEBHOOK_SECRET` | The webhook endpoint’s secret (`whsec_…`). Without it the webhook answers `404` | unset |
| `POLAR_MODE` | `live` takes real money, `sandbox` talks to Polar’s sandbox (`sandbox-api.polar.sh`). Since 7.0. `POLAR_SANDBOX` from before still works, with a warning | `live` |
| `POLAR_ORGANIZATION` | The organization’s slug, for the customer portal at `polar.sh/<slug>/portal`, where a payer signs in with a code by email and cancels | unset |
| `POLAR_PRODUCT_MONTH`, `POLAR_PRODUCT_YEAR`, `POLAR_PRODUCT_SOLO_MONTH`, `POLAR_PRODUCT_SOLO_YEAR`, and since 7.0 `POLAR_PRODUCT_ADVANCED_MONTH`, `POLAR_PRODUCT_ADVANCED_YEAR`, `POLAR_PRODUCT_SOLO_ADVANCED_MONTH`, `POLAR_PRODUCT_SOLO_ADVANCED_YEAR` | Polar’s product id for each plan sold by card. Since 7.0 a plan without one gets a product the backend makes through Polar’s API at its price, VAT inside, and keeps. A new price makes a new product, and the old one keeps renewing what it sold | unset |

Plans of your own, with their own prices, budgets, and products, live in [`allay.toml`](Configuration-file#plans).

### Telegram (hosted backends only)

| Setting | What it does | Default |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | The payment bot’s token. Without it there are no payment links | unset |
| `TELEGRAM_ADMIN_IDS` | Telegram user ids, comma-separated, that may `/refund <charge id>` in the bot | unset |
| `TELEGRAM_WEBHOOK_SECRET` | The webhook’s secret token | derived from the bot token |
| `SUPPORT_CONTACT` | Who to contact, like `@name` or an email. The bot shows it when only support can move a server’s Stars to a new license. Since 6.9 | unset |
| `HANDOVER_DAYS` | Days a server’s payer in Stars has to answer another account’s request to hand the server over in the bot. Without an answer, it moves. Since 7.0 | `3` |
| `TELEGRAM_POLLING` | Take updates by long polling instead of the webhook, for local runs | off |
| `TELEGRAM_API_URL` | A Bot API server of your own. Since 6.36 a new address asks for `TELEGRAM_BOT_TOKEN` again in the same save | `https://api.telegram.org` |
| `TELEGRAM_TEST_ENV` | Talk to Telegram’s test environment | off |

### Address

| Setting | What it does | Default |
|---|---|---|
| `API_URL` | The backend’s public address. The Telegram webhook goes to `API_URL/api/telegram/webhook` | `https://allay.chat` |
| `PUBLIC_URL` | Where people reach the backend in a browser, with any path prefix. `/allay init` links and the panel start here | `API_URL` |
| `PANEL_URL` | The server control panel. A link from `/allay panel` or the bot’s `/panel` opens its enter page with a one-time token after `#`, and a card checkout from the panel returns to its `license` page. Since 7.0 | `PUBLIC_URL` + `/panel/` |

### Access

| Setting | What it does | Default |
|---|---|---|
| `PLUGIN_TOKEN` | Self-hosted: the token every plugin sends as `Authorization: Bearer` (`server.token` in its `config.yml`), at least 24 characters. Without it the backend answers no plugin | unset |
| `TRUSTED_PROXIES` | Addresses and CIDR ranges of the reverse proxies in front of the backend, comma-separated. Only their forwarding headers count | unset: nobody |
| `CLIENT_IP_HEADER` | The header a trusted proxy puts the client’s address in: `x-forwarded-for`, `x-real-ip`, or `cf-connecting-ip` | `x-forwarded-for` |

Next: [Who pays for the model](Who-pays-for-the-model)
