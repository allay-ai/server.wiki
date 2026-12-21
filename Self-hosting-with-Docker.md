Run your own Allay backend next to your Minecraft server. It takes Docker with Compose, an OpenRouter key, and about ten minutes. Your players then ask on your key, with no subscription and no limits.

## 1. Pick a version

Every release publishes an image: `ghcr.io/allay-ai/server:<version>`. The newest one is on the [releases page](https://github.com/allay-ai/server/releases). Pin an exact version: there is no `latest` tag.

## 2. Write `compose.yaml`

Make a folder and put this file in it. Replace the version and every `change-me` with its own random value (`openssl rand -hex 32` makes a good one).

```yaml
services:
  allay:
    image: ghcr.io/allay-ai/server:7.0.0
    restart: unless-stopped
    depends_on: [allay-mongo]
    # This machine only. Another machine reaches it through a reverse proxy with TLS.
    ports: ["127.0.0.1:3000:3000"]
    environment:
      MONGODB_URI: mongodb://allay:change-me-mongo@allay-mongo:27017/?authSource=admin
      MONGODB_DATABASE: allay
      # Your own backend: no subscriptions, your plugins run on your key.
      SELFHOSTED: "1"
      # The plugin sends this as server.token; without it the backend answers no plugin. 24 characters or more.
      PLUGIN_TOKEN: change-me-plugin-token
      # Seals the keys you save in the admin panel and players' data in MongoDB. Keep it with your other secrets, and never change it.
      SECRETS_KEY: change-me
      # The address you open in a browser; the panel's setup link starts here.
      PUBLIC_URL: http://localhost:3000

  allay-mongo:
    image: mongo:8.0
    restart: unless-stopped
    environment:
      MONGO_INITDB_ROOT_USERNAME: allay
      MONGO_INITDB_ROOT_PASSWORD: change-me-mongo
    volumes: [mongo:/data/db]

volumes:
  mongo:
```

MongoDB keeps everything: players’ memories, deaths, sessions, and the panel’s data, sealed with `SECRETS_KEY` since 6.9. It needs version 8.0 or later, publishes no port (only the backend reaches it, inside the Compose network), and wants its password. Since 6.8 there’s no Redis. MongoDB takes its user only on the first start of an empty volume. For a volume from before, add the user with `mongosh` first.

## 3. Start it

```bash
docker compose up -d
curl http://localhost:3000/api/health
```

The health answer names the version and says `"billing": false`. If it doesn’t answer, `docker compose logs allay` tells why.

## 4. Point the plugin at it

In `plugins/Allay/config.yml` on your Minecraft server, set the backend’s address and its token:

```yaml
server:
  url: "http://localhost:3000"
  token: "the PLUGIN_TOKEN from compose.yaml"
```

When Minecraft runs in the same Compose project, use the service name: `http://allay:3000`. Then run `/allay reload`. The plugin’s `provider` block doesn’t matter here: a self-hosted backend serves its plugins on its own key.

## 5. Open the admin panel and add your key

1. In the game, as an operator, run `/allay panel` and click **Open the Allay panel** (`/allay init` before plugin 7.0). The plugin shows a link that works once, for 30 minutes.
2. Open it and create the panel’s owner account.
3. On the Settings page, paste your `OPENROUTER_API_KEY`. Optionally set the model and a `PERPLEXITY_API_KEY` for faster web search.
4. Ask something in the game with `/ask`.

Settings apply to the next question, without a restart.

## Settings in a file

Everything the panel sets, and the environment above, can also live in one [`allay.toml`](Configuration-file) mounted at `/etc/allay/allay.toml`. Profiles in it keep one file for your test and live machines, and `${NAME}` takes secrets from the environment.

## Behind a reverse proxy

The panel works under any path prefix. Send the prefix in `X-Forwarded-Prefix` and set `PUBLIC_URL` to the address with it, such as `https://example.com/allay`. Expose only `/admin` and `/api/admin/` to the internet. The plugin’s `/api/v2/*` can stay on your internal network. Set `TRUSTED_PROXIES` to the proxy’s address, so sign-in limits count each visitor rather than the proxy (see [Security and privacy](Security-and-privacy#behind-a-proxy)).

## A copy of allay.chat on your own domain

Want to sell subscriptions to other servers, as allay.chat does? Leave out `SELFHOSTED`. The backend then turns billing on, gives every server a free license, and serves all a server’s operator opens in a browser by itself:

- The server control panel at `/panel/`, where `/allay panel` signs operators in ([The server control panel](Admin-panel-and-settings#the-server-control-panel)).
- The pay page: since 7.0 it’s the panel’s License page, where operators buy, switch, top up, and restore a plan.
- An older plugin’s pay link, `/pay/<claim code>/`, which opens the panel by that code.

allay.chat’s site adds nothing your copy needs. Name your domain in two settings, and every link the backend gives leads there, never to allay.chat:

```toml
[server]
api_url = "https://allay.example.com"
public_url = "https://allay.example.com"
```

The environment works too: `API_URL` and `PUBLIC_URL`. `PANEL_URL` and `PAY_URL` follow `PUBLIC_URL` with `/panel/` and `/pay/`. Set them only when those pages live at another address, always over HTTPS and with the slash at the end. `bun dist/application/config.js check` in the image prints all four with where each came from.

Your copy also needs:

- HTTPS in front of it: the panel’s cookie is `Secure`. Expose `/api/`, `/admin`, `/panel`, and `/pay`, and set `TRUSTED_PROXIES` to the proxy.
- At least one way to pay: a Telegram bot for Stars, Polar for cards, or both ([Billing](Admin-panel-and-settings#billing-hosted-backends-only)).
- An owner for the Allay panel at `/admin`: the setup code the backend prints at start, or `ADMIN_USERNAME` with `ADMIN_PASSWORD_HASH` from `bun dist/application/config.js hash`.
- Plugins whose `server.url` is your `API_URL`, with `server.token` empty: each server gets its license on its first start.

## Upgrading

Change the version in `image:`, then run `docker compose up -d`. Read the release notes first: they mark anything that needs a step from you.

From 5.x to 6.0: update the plugin to 6.0 first, add `PLUGIN_TOKEN` to the backend and `server.token` to the plugin, and stop publishing MongoDB. 6.0 to 6.8.0 bring old data up to date on their first start (memories filed under `self`, pseudonyms in the statistics). 6.9 no longer does, so coming from 5.x, start 6.8.0 once before 6.9.

From 6.7 or earlier: only 6.8.0 moves sessions out of Redis. Start 6.8.0 once with `REDIS_URL` (or `REDIS_HOST`) and Redis still there, then remove both and update. Skip it, and players’ conversations simply start over and admins sign in again. 6.9 seals players’ data with `SECRETS_KEY`: keep that key with your backups, since data sealed under it can’t be read with another.

Next: [Environment variables](Environment-variables)
