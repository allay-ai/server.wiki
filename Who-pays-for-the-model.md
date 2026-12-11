Every answer costs money at the model's provider. A Minecraft server picks who pays with `provider.mode` in the plugin's config. A backend you run yourself changes the picture: see the last section.

## Your own key (BYOK)

The plugin sends a key for OpenRouter or any OpenAI-compatible API in `X-Provider-Key`, plus the base URL, the model, and a search model. On a hosted backend it also sends a license as the server's identity: free, made by the plugin itself on its first question, and paying for nothing.

- The backend uses the key for that one run. It never stores or logs it.
- The model must call tools. Before a run the backend checks the key and the model, and answers with a clear code (`PROVIDER_AUTH_FAILED`, `MODEL_NOT_FOUND`, `MODEL_NO_TOOLS`) that the plugin explains to operators.
- Without a search model, the run has no web search.

On a backend with billing on, BYOK is free but limited per license: 20 questions a minute, 2000 a day, and 4 at once, and all such servers together take at most 100 questions at once. A blocked license can't ask with its own key either. Its base URL must be `https://` and public, and every request to it is checked again and may not redirect, so nobody reaches the backend's own network through it.

The old `X-OpenRouter-Token` header still works, as BYOK on OpenRouter with the backend's models.

## A subscription

The server runs on the backend's own key and models, which the plugin can't change.

1. An operator runs `/allay link`.
2. The backend makes a license, which the plugin keeps in `license.key`, and a one-time link to the backend's Telegram bot.
3. In the bot, the admin pays in Telegram Stars.

| Plan | Stars | Period | Limit |
|---|---|---|---|
| Week | 150 | 7 days | $0.75 of model costs |
| Month | 500 | 30 days, renews by itself | $3.00 |
| Year | 5000 | 365 days | $36 for the year from day one, at most $6 in each 30 days |

The limit counts what the server's questions really cost: the model, web search, and session summaries. A payment while a period runs adds its limit at once and moves the end date. The plugin shows operators the limit as a percentage, never in dollars. A new server gets a trial first, described below.

The bot keeps the money straight:

- While a monthly subscription renews, it doesn't sell a second one, which Telegram would charge alongside: a week or a year adds to it instead.
- Whoever opens a newer link from `/allay link` takes the server over in the bot. The previous account's subscription stops renewing, and it hears so. What it paid stays until its end.
- A payment that the backend couldn't book comes again from Telegram and counts once. A renewal for a license that's deleted or revoked goes straight back to the payer, with its subscription.
- Blocking or deleting a license in the admin panel stops its subscription.

### The trial

Since 6.37 a new license gets a trial budget on its first question to the backend's models: $0.10 for 7 days, about 20 questions on today's model (`TRIAL_BUDGET`, `TRIAL_DAYS`). `/allay link` and BYOK never start one, and a license gets one trial only.

The backend remembers each server that had a trial for 365 days, so a fresh `license.key` on the same server doesn't start another:

- The same IPv4 address or IPv6 /64 is the same server.
- Otherwise it compares the server's name (`server.name`) and MOTD by trigram similarity, after taking out colour codes, versions, and words every server has (server, smp, survival…). A similar name gives 60 points, a similar MOTD 45, and the same unusual `max-players` 15 more next to either. 50 points make it the same server.
- Stock values count for nothing: “A Minecraft Server”, a LAN world's “Steve - New World”, 20 players on a dedicated server and 8 in a LAN world.

A recognised server shares the trial of the server it resembles: what's left and when it ends. When the money runs out, both hear that the trial is over. Two unrelated servers with the same name may be taken for one: an admin then gives the license a trial of its own on its page in the panel.

All trials together stay within rolling windows: $3 in 24 hours, $12 in 7 days, $30 in 30 days, and at most 5 trial answers at once. A window counts what trials spent plus what running trials still hold, so a trial once given always runs to its end, and what an ended trial didn't spend goes back. When a new trial doesn't fit, the license gets `TRIAL_BUSY` with the time it will, and players hear that lots of people are trying Allay, never that a limit ran out. Paying servers and BYOK never wait for trials. Every number here is a setting in the admin panel.

### Solo licenses

Since 6.12 the backend knows a second kind of license, for Allay as a mod in one player's own game: a singleplayer world or a LAN world they host. A Solo license answers its first player only, and anyone else gets `SOLO_PLAYER_TAKEN`. It buys Solo plans, with a smaller limit for one player, and its payer hands it to another player in the bot's `/status`, once every `SOLO_RELEASE_DAYS`, and an admin may on the license's page any time. The backend sells them only with `SOLO_PLANS` on, as allay.chat has it since the mods shipped. With it off, every license is a server's.

## A self-hosted backend

Set `SELFHOSTED=1` and `PLUGIN_TOKEN`, and billing is off:

- The backend serves every plugin that sends the token on its own key. Nobody needs a license or `/allay link`.
- BYOK still works, without limits.
- The backend takes the plugin's `provider.model` without a key, so a server can give each player tier its own model on the backend's key.

Without the variable, billing is on. A server that runs its own backend should set it.

Next: [What Allay can do](What-Allay-can-do)
