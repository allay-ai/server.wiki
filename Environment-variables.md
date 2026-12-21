The environment holds only what the backend can’t start without. Everything else – keys, models, limits – is a setting in the [admin panel](Admin-panel-and-settings). Since 7.0 every value on this page can also live in [`allay.toml`](Configuration-file), and a variable wins over the file.

## Required

| Variable | What it does |
|---|---|
| `MONGODB_URI` | Where MongoDB lives, like `mongodb://user:password@allay-mongo:27017/?authSource=admin`. The backend won’t start without it, here or as `database.uri` in `allay.toml` |
| `MONGODB_DATABASE` | The database’s name, like `allay`. The backend won’t start without it, here or as `database.name` |
## Recommended

| Variable | What it does | Default |
|---|---|---|
| `SELFHOSTED` | `1` turns billing off: your plugins run on this backend’s key, and `/allay init` sets up the panel. See [Who pays for the model](Who-pays-for-the-model) | unset, so billing is on |
| `PLUGIN_TOKEN` | Self-hosted: the token every plugin sends as `server.token`, at least 24 characters. Without it the backend answers no plugin. A setting too, but `/allay init` needs it before the panel exists | unset |
| `SECRETS_KEY` | Any string. It seals the secrets you save in the panel (keys, the bot token) with AES-GCM, keys the players’ pseudonyms in the statistics, and since 6.9 seals players’ data: memories, deaths, state, sessions, and traces’ words. Keep it safe and never change it: a new key opens none of what was sealed before | unset: the backend makes a key in `/data/secrets.key` |
| `PUBLIC_URL` | The address people open in a browser, with any path prefix. A setting, but set it here on the first start so the setup link points to your backend | `API_URL`, which is `https://allay.chat` |

Without `SECRETS_KEY`, mount `/data` as a volume. Otherwise the key file dies with the container, and the secrets saved in the panel and every player’s sealed data die with it.

## Optional

| Variable | What it does | Default |
|---|---|---|
| `PORT` | The port to listen on | `3000` |
| `HOST` | The address to listen on inside the container. Publish the port on `127.0.0.1` instead of changing it | `0.0.0.0` |
| `MONGODB_PASSWORD` | The password for a `MONGODB_URI` that names a user without one, so the URI can sit in `allay.toml` and the password stays here. Since 7.0 | unset |
| `SECRETS_KEY_FILE` | Where the key file lives when `SECRETS_KEY` is unset | `/data/secrets.key` |
| `ADMIN_USERNAME` with `ADMIN_PASSWORD` or `ADMIN_PASSWORD_HASH` | An owner account defined here. It turns setup off, and the panel can’t change it. `ADMIN_PASSWORD_HASH` is an argon2id hash: `bun dist/application/config.js hash` in the image makes one (since 7.0) | unset |
| `APP_VERSION` | The version `/api/health` reports. The image build sets it | `dev` |
| `TZ` | The time zone of the logs | UTC |
| `LOG_LEVEL` | The least a log line must weigh to show: `debug`, `info`, `warn`, or `error`. Since 7.0 | `info` |
| `LOG_FORMAT` | `text`, or `json` for one JSON object a line (`time`, `level`, `message`, `trace_id`, `detail`) that Loki or Elasticsearch read as is. Since 7.0 | `text` |

## The settings file

| Variable | What it does | Default |
|---|---|---|
| `ALLAY_CONFIG` | Where [`allay.toml`](Configuration-file) lives. A path that doesn’t exist stops the start | `./allay.toml`, then `/etc/allay/allay.toml` |
| `ALLAY_CONFIG_TOML` | The whole file in a variable, for platforms that mount no files. Not together with `ALLAY_CONFIG` | unset |
| `ALLAY_PROFILE` | The profile of the file to lay over its common part, by its name | unset: the common part only |
| `ALLAY__<PATH>` | Any key of the file, its parts in capitals joined by `__`: `ALLAY__PAYMENTS__POLAR__MODE=sandbox` | unset |

## Telemetry

OpenTelemetry’s standard variables, read once at start. Nothing is sent while they’re unset. [Telemetry](Telemetry) explains what goes out and has a compose file with Grafana.

| Variable | What it does | Default |
|---|---|---|
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Where traces, metrics, and events go over OTLP (http/protobuf), like `http://collector:4318` | unset: no telemetry |
| `OTEL_EXPORTER_OTLP_HEADERS` | Headers for the collector, like `Authorization=Basic%20…` | unset |
| `OTEL_TRACES_EXPORTER`, `OTEL_METRICS_EXPORTER`, `OTEL_LOGS_EXPORTER` | `otlp` or `none` per signal. Metrics may also be `prometheus` | `otlp` with an endpoint |
| `OTEL_EXPORTER_PROMETHEUS_PORT` | The port Prometheus scrapes with `OTEL_METRICS_EXPORTER=prometheus` | `9464` |
| `OTEL_METRIC_EXPORT_INTERVAL` | How often metrics go out, in milliseconds | `60000` |
| `OTEL_TRACES_SAMPLER`, `OTEL_TRACES_SAMPLER_ARG` | Which runs are traced, like `traceidratio` and `0.25` | every run |
| `OTEL_SERVICE_NAME`, `OTEL_RESOURCE_ATTRIBUTES` | The service’s name and attributes, like `service.instance.id=my-backend` | `allay-server` |
| `OTEL_LOG_CONTENT` | `1` adds questions, answers, and tool data to traces and events. Self-hosted backends only (`SELFHOSTED=1`) | unset |
| `OTEL_SDK_DISABLED` | `true` turns telemetry off whatever else is set | unset |

## Settings in the environment

Any setting from the [settings table](Admin-panel-and-settings#settings) can also come from a variable of the same name, such as `OPENROUTER_API_KEY`, or from an `ALLAY__` path. A variable that is set wins and locks its field in the panel (“set by the environment”), so deployments from before 5.7 keep working. **Import from the environment** in the panel copies those values into MongoDB. After that, remove the variables.

Variables an older backend read give a warning at start. `POLAR_SANDBOX` still works and gives way to `POLAR_MODE=sandbox`, and `PLAN_STARS` to each plan’s price. `MAX_MESSAGES` and `SYSTEM_MESSAGE*` are no longer read: the prompts ship inside the build.

Next: [Admin panel and settings](Admin-panel-and-settings)
