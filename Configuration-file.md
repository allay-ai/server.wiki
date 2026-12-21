Since 7.0 every setting the backend reads can live in one file, `allay.toml`. Profiles in it keep the differences between your machines, such as a sandbox for development and live payments in production. Without the file the backend works as before, from the environment and the [admin panel](Admin-panel-and-settings).

## Where the backend finds it

The backend looks in this order and takes the first it finds:

1. `ALLAY_CONFIG_TOML`: the whole file in a variable, for platforms that mount no files.
2. `ALLAY_CONFIG`: a path. A path that doesn’t exist stops the start, and so does setting both `ALLAY_CONFIG_TOML` and `ALLAY_CONFIG`.
3. `allay.toml` in the working directory.
4. `/etc/allay/allay.toml`, where the image expects a mounted file.

Without any of them the backend runs on the environment, the panel, and the defaults. `ALLAY_PROFILE` without a file stops the start.

In Compose, mount it read-only:

```yaml
services:
  allay:
    image: ghcr.io/allay-ai/server:7.0.0
    environment:
      ALLAY_PROFILE: prod
      MONGODB_PASSWORD: ${MONGODB_PASSWORD}
    volumes:
      - ./allay.toml:/etc/allay/allay.toml:ro
```

[`allay.example.toml`](https://github.com/allay-ai/server/blob/master/allay.example.toml) in the repository is a starting point with every kind of value.

## What wins

Each value comes from the strongest place that sets it, weakest first:

1. The default in the code.
2. `allay.toml`, its common part.
3. The profile that `ALLAY_PROFILE` picks, laid over the common part.
4. The admin panel.
5. The environment: a variable of the setting’s own name (`OPENROUTER_API_MODEL`) or an `ALLAY__` path (`ALLAY__MODEL__NAME`).

A license’s own limits, which an admin sets with **Limits** on its page, win over all of these for that license alone (since 7.0, see [A server's own limits](Admin-panel-and-settings#a-servers-own-limits)): the file and the environment give every other license its default.

A value from the environment locks its field in the panel, as before 7.0. A value from the file shows **Set in allay.toml** in the panel, and the panel may still change it: a save there wins over the file until you reset the field. What the backend needs before it reaches MongoDB never comes from the panel: `server.port`, `server.host`, `server.selfhosted`, and the `database`, `secrets`, `admin`, and `log` sections. For those the environment wins, then the file, then the default.

## Profiles

A profile is a table under `[profiles.<name>]` with the same keys as the rest of the file. The name is yours to choose: `dev`, `prod`, `prod-eu`. `ALLAY_PROFILE` picks one, and a name the file doesn’t have stops the start. `extends = "prod"` builds one profile on top of another, and a profile that extends itself, directly or through others, stops the start. Tables merge key by key, and a list replaces the list below it. A file with profiles but no `ALLAY_PROFILE` gives a warning at start and applies only its common part.

```toml
[log]
level = "info"

[profiles.dev]
log = { level = "debug" }
payments.polar = { mode = "sandbox" }

[profiles.prod-eu]
extends = "prod"
payments = { providers = ["polar"] }
```

## Variables inside the file

A string may take values from the environment, as Compose does:

| Written | Gives |
|---|---|
| `${NAME}` | `NAME`’s value, or an empty string with a warning in the log |
| `${NAME:-fallback}` | `fallback` when `NAME` is unset or empty |
| `${NAME-fallback}` | `fallback` only when `NAME` is unset |
| `${NAME:?message}` | Stops the start with the message when `NAME` is unset or empty |
| `${NAME?message}` | Stops the start only when `NAME` is unset |
| `$${` | A literal `${` |

The file may hold secrets in plain text, but keep them in the environment instead. A secret works from a variable of its own name (`OPENROUTER_API_KEY`, `TELEGRAM_BOT_TOKEN`, `POLAR_ACCESS_TOKEN`) without a line in the file. A line like `api_key = "${MY_KEY:?set MY_KEY}"` takes it from a variable of any name.

## The database

`[database]` holds the URI without a password, and `MONGODB_PASSWORD` adds it:

```toml
[database]
uri = "mongodb://allay@allay-mongo:27017/?authSource=admin"
name = "allay"
```

A full `MONGODB_URI` in the environment still wins, so deployments from before 7.0 change nothing.

## Checks and the editor

The backend checks the whole file at start. An unknown key, a value of the wrong type or out of bounds, or an unset `${NAME:?}` stops it with the key’s path, before it touches the database. A variable the backend no longer reads, or reads under a new name, gives a warning: `POLAR_SANDBOX` is now `POLAR_MODE=sandbox`, `PLAN_STARS` gives way to each plan’s price, and `MAX_MESSAGES` and `SYSTEM_MESSAGE` do nothing.

To see what the backend would use, run the check in the image:

```bash
docker compose run --rm allay bun dist/application/config.js check
```

It prints where the file came from, the profile, and every value with its source. A secret shows only whether it’s set and its last four characters.

Since 7.0 `hash` in place of `check` reads a password at a prompt, or from a pipe, and prints its argon2id hash for `admin.password_hash` (`ADMIN_PASSWORD_HASH`).

The first line of the file can point editors at the JSON Schema, so they complete keys and mark mistakes (Taplo, the Even Better TOML extension for VS Code, and JetBrains IDEs read it):

```toml
#:schema https://raw.githubusercontent.com/allay-ai/server/master/docs/allay.schema.json
```

## Payments

`payments.providers` lists the ways to pay: `["stars"]`, `["polar"]`, both, or `"none"` (an empty list `[]` means `"none"` too). Left out, every provider whose token is set sells. A provider in the list without its token, or a name that isn’t a provider, gives a warning at start. Leaving a provider out stops only new sales: its subscriptions renew, and its refunds and webhook go on. `payments.polar.mode` is `live` or `sandbox`. Changing the list takes a restart.

## Plans

The built-in plans (`week`, `month`, `year`, `solo_week`, `solo_month`, `solo_year`, and since 7.0 `advanced_month`, `advanced_year`, `solo_advanced_month`, `solo_advanced_year`) take their prices, budgets, and products under `[plans.<plan>]`. Their period, kind, tier, and renewal stay as the code has them. `sale = false` takes a plan off sale, while subscriptions already sold renew and count as before.

A plan of your own is sold in Stars and by card next to the built-in ones, on the pay page and in the server panel:

```toml
[plans.pro_month]
kind = "server"   # server or solo
days = 30
budget = 15.0     # US dollars of model costs for the period
renews = true
questions = 3000  # what the pay page promises
name = { en = "Pro month", ru = "Pro на месяц", es = "Mes Pro" }

[plans.pro_month.stars]
price = 2500      # 1 to 10 000

[plans.pro_month.polar]
price = 35.0      # euros, VAT included, the price of the Polar product
product = "00000000-0000-4000-8000-000000000003"
```

| Key | What it does |
|---|---|
| `kind` | `server` or `solo`, which licenses may buy it. `server` when left out |
| `tier` | The tier it buys: `basic`, `advanced`, or one of [`[tiers]`](#tiers). `basic` when left out. Since 7.0 |
| `days`, `budget` | The period, 1 to 3650 days, and what its runs may cost, $0.01 to $100 000. Required |
| `cap` | The most it spends in each 30 days of a longer period, as a year does, $0.01 to $100 000 |
| `renews` | A subscription. In Stars only a 30-day plan renews, since Telegram knows no other period. By card it renews as its Polar product does |
| `questions` | About how many questions it buys, for the pay page |
| `name` | Its name by language, two-letter codes with up to 64 characters each. `en` is the fallback, and the plan’s id when there’s none |
| `description` | The Stars invoice’s text, up to 200 characters |
| `sale` | `false` stops selling it |
| `stars.price` | Its price in Stars. Without `[plans.<id>.stars]` it isn’t sold in Stars |
| `polar.price`, `polar.product` | Its price in euros, 0.5 to 10 000, and its Polar product’s id. Both together, or it isn’t sold by card |

A plan’s id is 2–32 lower-case letters, digits, and underscores, starting with a letter, and neither `infinity` nor `topup`, which the backend keeps for itself. Removing a plan from the file while subscriptions still renew it stops the start: put it back with `sale = false`.

## Tiers

Since 7.0 a plan buys a tier, the models its questions run on ([Basic and Advanced](Who-pays-for-the-model#basic-and-advanced)). Basic takes its models from `[model]` and `[search]`, Advanced from `[tiers.advanced]`, and both may rename themselves. A tier of your own needs a model and a rank:

```toml
[tiers.advanced]
model = "~anthropic/claude-sonnet-latest"

[tiers.max]
model = "~anthropic/claude-opus-latest"
rank = 20          # Basic is 0, Advanced 10, higher is better
name = { en = "Max", ru = "Max" }
```

| Key | What it does |
|---|---|
| `model` | The model its questions run on. It must call tools |
| `search_model` | Its search model without a Perplexity key. Absent takes `SEARCH_MODEL` |
| `reasoning` | `unset`, `low`, `medium`, or `high`. Absent takes `OPENROUTER_REASONING_EFFORT` |
| `rank` | Its place among the tiers, a whole number from -1000 to 1000. A question runs on the highest-ranked tier with money left |
| `name` | Its name by language, shown on the pay page, in the server panel, and on the bot’s server card |

A tier’s id follows a plan’s rules. A window whose tier leaves the file runs as Basic.

## Variables as paths

`ALLAY__` followed by a path in capitals, with `__` between its parts, sets any key of the file from the environment: `ALLAY__PAYMENTS__POLAR__MODE=sandbox` is `payments.polar.mode`, and `ALLAY__PLANS__PRO_MONTH__SALE=false` takes your own plan off sale. Such a variable counts as the environment. A variable of the setting’s own name wins over it.

## Every key

The panel’s [settings table](Admin-panel-and-settings#settings) says what each one does.

### `[server]`: Server

| Key | Variable |
|---|---|
| `server.port` | `PORT` |
| `server.host` | `HOST` |
| `server.selfhosted` | `SELFHOSTED` |
| `server.api_url` | `API_URL` |
| `server.public_url` | `PUBLIC_URL` |
| `server.panel_url` | `PANEL_URL` |

### `[database]`: Database

| Key | Variable |
|---|---|
| `database.uri` | `MONGODB_URI` |
| `database.name` | `MONGODB_DATABASE` |
| `database.password` | `MONGODB_PASSWORD` |

### `[secrets]`: Secrets key

| Key | Variable |
|---|---|
| `secrets.key` | `SECRETS_KEY` |
| `secrets.key_file` | `SECRETS_KEY_FILE` |

### `[admin]`: Admin account

| Key | Variable |
|---|---|
| `admin.username` | `ADMIN_USERNAME` |
| `admin.password` | `ADMIN_PASSWORD` |
| `admin.password_hash` | `ADMIN_PASSWORD_HASH` |

### `[log]`: Log

| Key | Variable |
|---|---|
| `log.level` | `LOG_LEVEL` |
| `log.format` | `LOG_FORMAT` |

### `[model]`: Model

| Key | Variable |
|---|---|
| `model.api_key` | `OPENROUTER_API_KEY` |
| `model.url` | `OPENROUTER_API_URL` |
| `model.name` | `OPENROUTER_API_MODEL` |
| `model.reasoning` | `OPENROUTER_REASONING_EFFORT` |
| `model.prompt_cache` | `OPENROUTER_PROMPT_CACHE` |
| `model.data_collection` | `OPENROUTER_DATA_COLLECTION` |
| `model.app_name` | `API_NAME` |

### `[search]`: Web search

| Key | Variable |
|---|---|
| `search.perplexity_key` | `PERPLEXITY_API_KEY` |
| `search.model` | `SEARCH_MODEL` |
| `search.schematics_repo` | `SCHEMATICS_REPO` |
| `search.schematics_refresh_seconds` | `SCHEMATICS_REFRESH_SECONDS` |
| `search.context` | `OPENROUTER_API_CTX` |

### `[limits]`: Agent limits

| Key | Variable |
|---|---|
| `limits.tool_timeout_ms` | `TOOL_TIMEOUT_MS` |
| `limits.agent_steps` | `MAX_AGENT_STEPS` |
| `limits.task_steps` | `MAX_TASK_STEPS` |
| `limits.active_runs` | `MAX_ACTIVE_RUNS` |
| `limits.sse_ping_ms` | `SSE_PING_MS` |
| `limits.run_detach_seconds` | `RUN_DETACH_SECONDS` |
| `limits.run_linger_seconds` | `RUN_LINGER_SECONDS` |
| `limits.run_journal_bytes` | `RUN_JOURNAL_BYTES` |
| `limits.memories` | `MEMORY_MAX` |
| `limits.deaths` | `DEATHS_MAX` |
| `limits.chat_lines_per_minute` | `CHAT_LINES_PER_MINUTE` |
| `limits.calc_timeout_ms` | `CALC_TIMEOUT_MS` |

### `[sessions]`: Sessions

| Key | Variable |
|---|---|
| `sessions.ttl_seconds` | `CHAT_TTL_SECONDS` |
| `sessions.public_ttl_seconds` | `PUBLIC_CHAT_TTL_SECONDS` |
| `sessions.task_ttl_seconds` | `TASK_CHAT_TTL_SECONDS` |
| `sessions.task_max_keep_seconds` | `TASK_CHAT_MAX_KEEP_SECONDS` |
| `sessions.fold_tokens` | `CHAT_FOLD_TOKENS` |
| `sessions.keep_tokens` | `CHAT_KEEP_TOKENS` |
| `sessions.max_tokens` | `CHAT_MAX_TOKENS` |

### `[tracing]`: Tracing

| Key | Variable |
|---|---|
| `tracing.sample` | `TRACE_SAMPLE` |
| `tracing.days` | `TRACE_DAYS` |

### `[plans]`: Plans

| Key | Variable |
|---|---|
| `plans.week.stars.price` | `PLAN_WEEK_STARS` |
| `plans.week.budget` | `PLAN_WEEK_BUDGET` |
| `plans.month.stars.price` | `PLAN_MONTH_STARS` |
| `plans.month.budget` | `PLAN_MONTH_BUDGET` |
| `plans.year.stars.price` | `PLAN_YEAR_STARS` |
| `plans.year.budget` | `PLAN_YEAR_TOTAL` |
| `plans.year.cap` | `PLAN_YEAR_BUDGET` |
| `plans.month.polar.price` | `PLAN_MONTH_EUR` |
| `plans.year.polar.price` | `PLAN_YEAR_EUR` |
| `plans.solo_month.polar.price` | `PLAN_SOLO_MONTH_EUR` |
| `plans.solo_year.polar.price` | `PLAN_SOLO_YEAR_EUR` |
| `plans.solo_week.stars.price` | `PLAN_SOLO_WEEK_STARS` |
| `plans.solo_week.budget` | `PLAN_SOLO_WEEK_BUDGET` |
| `plans.solo_month.stars.price` | `PLAN_SOLO_MONTH_STARS` |
| `plans.solo_month.budget` | `PLAN_SOLO_MONTH_BUDGET` |
| `plans.solo_year.stars.price` | `PLAN_SOLO_YEAR_STARS` |
| `plans.solo_year.budget` | `PLAN_SOLO_YEAR_TOTAL` |
| `plans.solo_year.cap` | `PLAN_SOLO_YEAR_BUDGET` |
| `plans.month.polar.product` | `POLAR_PRODUCT_MONTH` |
| `plans.year.polar.product` | `POLAR_PRODUCT_YEAR` |
| `plans.solo_month.polar.product` | `POLAR_PRODUCT_SOLO_MONTH` |
| `plans.solo_year.polar.product` | `POLAR_PRODUCT_SOLO_YEAR` |
| `plans.advanced_month.stars.price`, `.budget`, `.polar.price`, `.polar.product` | `PLAN_ADVANCED_MONTH_STARS`, `PLAN_ADVANCED_MONTH_BUDGET`, `PLAN_ADVANCED_MONTH_EUR`, `POLAR_PRODUCT_ADVANCED_MONTH` |
| `plans.advanced_year.stars.price`, `.budget`, `.cap`, `.polar.price`, `.polar.product` | `PLAN_ADVANCED_YEAR_STARS`, `PLAN_ADVANCED_YEAR_TOTAL`, `PLAN_ADVANCED_YEAR_BUDGET`, `PLAN_ADVANCED_YEAR_EUR`, `POLAR_PRODUCT_ADVANCED_YEAR` |
| `plans.solo_advanced_month.…` | `PLAN_SOLO_ADVANCED_MONTH_STARS`, `_BUDGET`, `_EUR`, `POLAR_PRODUCT_SOLO_ADVANCED_MONTH` |
| `plans.solo_advanced_year.…` | `PLAN_SOLO_ADVANCED_YEAR_STARS`, `_TOTAL`, `_BUDGET`, `_EUR`, `POLAR_PRODUCT_SOLO_ADVANCED_YEAR` |

### `[tiers]`: Tiers

| Key | Variable |
|---|---|
| `tiers.advanced.model` | `TIER_ADVANCED_MODEL` |
| `tiers.advanced.search_model` | `TIER_ADVANCED_SEARCH_MODEL` |
| `tiers.advanced.reasoning` | `TIER_ADVANCED_REASONING` |

### `[billing]`: Billing

| Key | Variable |
|---|---|
| `billing.solo` | `SOLO_PLANS` |
| `billing.solo_release_days` | `SOLO_RELEASE_DAYS` |
| `billing.infinity_budget` | `PLAN_INFINITY_BUDGET` |
| `billing.byok_per_minute` | `BYOK_PER_MINUTE` |
| `billing.byok_per_day` | `BYOK_PER_DAY` |
| `billing.byok_concurrent` | `BYOK_CONCURRENT` |
| `billing.byok_active_runs` | `BYOK_ACTIVE_RUNS` |
| `billing.player_writes_per_minute` | `PLAYER_WRITES_PER_MINUTE` |
| `billing.per_minute` | `HOSTED_PER_MINUTE` |
| `billing.concurrent` | `HOSTED_CONCURRENT` |
| `billing.concurrent_license` | `HOSTED_CONCURRENT_LICENSE` |
| `billing.queue` | `HOSTED_QUEUE` |
| `billing.queue_seconds` | `HOSTED_QUEUE_SECONDS` |
| `billing.transfers_per_hour` | `TRANSFERS_PER_HOUR` |
| `billing.checkouts_per_hour` | `CHECKOUTS_PER_HOUR` |
| `billing.promos_per_hour` | `PROMOS_PER_HOUR` |
| `billing.panel_links_per_hour` | `PANEL_LINKS_PER_HOUR` |
| `billing.handovers_per_day` | `HANDOVERS_PER_DAY` |
| `billing.players_per_license` | `MAX_PLAYERS_PER_LICENSE` |
| `billing.servers_per_license` | `MAX_SERVERS_PER_LICENSE` |
| `billing.licenses_per_address_day` | `LICENSES_PER_ADDRESS_DAY` |

### `[payments]`: Payments

| Key | Variable |
|---|---|
| `payments.providers` | `PAYMENT_PROVIDERS` |
| `payments.pay_url` | `PAY_URL` |
| `payments.on_site` | `PAY_ON_SITE` |
| `payments.stars.usd` | `STAR_USD` |
| `payments.polar.access_token` | `POLAR_ACCESS_TOKEN` |
| `payments.polar.webhook_secret` | `POLAR_WEBHOOK_SECRET` |
| `payments.polar.mode` | `POLAR_MODE` |
| `payments.polar.organization` | `POLAR_ORGANIZATION` |
| `payments.stars.bot_token` | `TELEGRAM_BOT_TOKEN` |
| `payments.stars.admin_ids` | `TELEGRAM_ADMIN_IDS` |
| `payments.stars.webhook_secret` | `TELEGRAM_WEBHOOK_SECRET` |
| `payments.stars.support` | `SUPPORT_CONTACT` |
| `payments.stars.handover_days` | `HANDOVER_DAYS` |
| `payments.stars.polling` | `TELEGRAM_POLLING` |
| `payments.stars.api_url` | `TELEGRAM_API_URL` |
| `payments.stars.test_env` | `TELEGRAM_TEST_ENV` |

### `[topups]`: Top-ups

Since 7.0: one-off top-ups on top of a paid plan ([Top-ups](Who-pays-for-the-model#top-ups)). The presets may be arrays, like `card_presets = [7.5, 14, 27, 66.5]`, and `[]` offers none.

| Key | Variable |
|---|---|
| `topups.markup` | `TOPUP_MARKUP` |
| `topups.card_presets` | `TOPUP_CARD_PRESETS` |
| `topups.stars_presets` | `TOPUP_STARS_PRESETS` |
| `topups.min_eur` | `TOPUP_MIN_EUR` |
| `topups.max_eur` | `TOPUP_MAX_EUR` |
| `topups.min_stars` | `TOPUP_MIN_STARS` |
| `topups.max_stars` | `TOPUP_MAX_STARS` |
| `topups.limit_30_days` | `TOPUP_LIMIT_30_DAYS` |

### `[trial]`: Trial

| Key | Variable |
|---|---|
| `trial.budget` | `TRIAL_BUDGET` |
| `trial.days` | `TRIAL_DAYS` |
| `trial.window_day` | `TRIAL_WINDOW_DAY` |
| `trial.window_week` | `TRIAL_WINDOW_WEEK` |
| `trial.window_month` | `TRIAL_WINDOW_MONTH` |
| `trial.concurrent` | `TRIAL_CONCURRENT` |
| `trial.match_score` | `TRIAL_MATCH_SCORE` |
| `trial.similar_high` | `TRIAL_SIMILAR_HIGH` |
| `trial.similar_low` | `TRIAL_SIMILAR_LOW` |
| `trial.name_points` | `TRIAL_NAME_POINTS` |
| `trial.name_partial_points` | `TRIAL_NAME_PARTIAL_POINTS` |
| `trial.motd_points` | `TRIAL_MOTD_POINTS` |
| `trial.motd_partial_points` | `TRIAL_MOTD_PARTIAL_POINTS` |
| `trial.players_points` | `TRIAL_PLAYERS_POINTS` |
| `trial.min_length` | `TRIAL_MIN_LENGTH` |
| `trial.common_words` | `TRIAL_COMMON_WORDS` |
| `trial.default_motds` | `TRIAL_DEFAULT_MOTDS` |
| `trial.default_max_players` | `TRIAL_DEFAULT_MAX_PLAYERS` |
| `trial.lan_max_players` | `TRIAL_LAN_MAX_PLAYERS` |

### `[access]`: Access

| Key | Variable |
|---|---|
| `access.plugin_token` | `PLUGIN_TOKEN` |
| `access.trusted_proxies` | `TRUSTED_PROXIES` |
| `access.client_ip_header` | `CLIENT_IP_HEADER` |

Next: [Environment variables](Environment-variables)
