Every answer costs money at the model’s provider. A Minecraft server picks who pays with `provider.mode` in the plugin’s config. A backend you run yourself changes the picture: see the last section.

## Your own key (BYOK)

The plugin sends a key for OpenRouter or any OpenAI-compatible API in `X-Provider-Key`, plus the base URL, the model, and a search model. On a hosted backend it also sends a license as the server’s identity: free, made by the plugin itself on its first question, and paying for nothing.

- The backend uses the key for that one run. It never stores or logs it.
- The model must call tools. Before a run the backend checks the key and the model, and answers with a clear code (`PROVIDER_AUTH_FAILED`, `MODEL_NOT_FOUND`, `MODEL_NO_TOOLS`) that the plugin explains to operators.
- Without a search model, the run has no web search.

On a backend with billing on, BYOK is free but limited per license: 20 questions a minute, 2000 a day, and 4 at once, and all such servers together take at most 100 questions at once. A blocked license can’t ask with its own key either. Its base URL must be `https://` and public, and every request to it is checked again and may not redirect, so nobody reaches the backend’s own network through it. “Public” leaves out loopback, private, link-local, multicast, CGNAT (`100.64.0.0/10`), and benchmark (`198.18.0.0/15`) addresses, and in IPv6 unique-local, link-local, multicast, everything under `::/8` (IPv4-mapped addresses included), NAT64 (`64:ff9b::/96`), and 6to4 (`2002::/16`), since those carry an IPv4 address inside.

The old `X-OpenRouter-Token` header still works, as BYOK on OpenRouter with the backend’s models.

## A subscription

The server runs on the backend’s own key and models, which the plugin can’t change.

1. An operator runs `/allay link`.
2. The backend makes a license, which the plugin keeps in `license.key`, and a link to the pay page, `https://allay.chat/pay/<claim code>/`, good for 24 hours. allay.chat sends that link on to the server control panel, which the code opens with the full role.
3. The server control panel’s License page shows the server, its status, the plans, and every server behind the license. Its status says whether the trial runs, ended, or waits for room in the trials’ windows, with the hours until it fits, and shows the limit used as a bar. The admin pays a month or a year by card through Polar, without Telegram, or picks Stars. Since 7.0 the server panel and the plugin open Stars as an invoice link: Telegram’s payment form opens at once, with no talk with the bot, and the account that pays becomes the server’s payer there. The bot itself sells nothing since 7.0 (below).

| Plan | Stars | Period |
|---|---|---|
| Week | 150 | 7 days |
| Month | 500 or €7 by card | 30 days, renews by itself |
| Year | 5000 or €70 by card | 365 days, the whole year’s limit from day one, at most two months’ worth in each 30 days. By card it renews every year |
| Advanced month | 1200 or €19 by card | 30 days, renews by itself |
| Advanced year | 10 000 or €190 by card | 365 days, the whole year’s limit from day one, at most two months’ worth in each 30 days. By card it renews every year |

Each plan’s limit is a budget of model costs, a setting of the backend (`PLAN_*_BUDGET`, `PLAN_*_TOTAL`). allay.chat names no amount in dollars: the models and their prices change, so an amount would be no promise.

A backend may sell plans of its own next to these, declared in [`allay.toml`](Configuration-file#plans), and take any plan off sale. `PAYMENT_PROVIDERS` picks whether it takes Stars, cards, or both. Polar takes no buyers in Russia or Belarus, so an operator there sees Stars only: the plugin sends the operator’s country by GeoIP, the site sends the visitor’s, and a card checkout from there is refused.

The limit counts what the server’s questions really cost: the model, web search, and session summaries. Since 6.36 a question cancelled while the model streams a step pays for that step too, since the provider bills what it streamed: the average cost of the run’s finished steps, or $0.001 when the first step is cancelled. Paying for the same plan while a period runs adds its limit at once and moves the end date. Another plan is a switch, described below. The plugin shows operators the limit as a percentage, never in dollars. A new server gets a trial first, described below.

### The bot

Since 7.0 the Telegram bot keeps only what needs Telegram, for whoever pays in Stars. Plans, switches, top-ups, and promo codes live on the License page of the server panel:

- **The server’s card** in `/status`: its plan and tier, until when it’s paid, the limit used, whether it renews, and for the payer in Stars “Open the server panel” (a one-time link with the payer’s role, as `/panel` gives) and “Stop renewal” or “Resume renewal”. Anyone else sees where paying went: `/allay panel` in the game.
- **Restoring Stars** on a new license and **handing a server over** between accounts, below.
- **Notices** to the payer: a payment or a renewal went through, a renewal failed, and a plan that doesn’t renew ends: three days before and again within its last day, once each for each end, with the panel’s button. Telegram tells the bot when a payer cancels or resumes a subscription in its own settings or a renewal’s charge fails (the `subscription` update, Bot API 10.2), and the status’s `renews` follows it.
- `/start <claim code>` from plugins before 7.0 ties the server to the account and offers the panel by that code. Buttons of the old plan menus in older chats open the server’s card instead.

The backend keeps the money straight:

- While a subscription renews, it doesn’t sell the same plan again, which Telegram would charge alongside. Any other plan is a switch.
- Whoever pays an invoice link becomes the server’s payer in the bot, and the account that paid before hears it. While another account’s own Stars pay for the server, only that account pays: a kept or forwarded link takes nothing over.
- Opening a link doesn’t use it up: it works for its 24 hours, and a newer `/allay link` replaces it. Only operators see it, in the game and in the console.
- A link from `/allay link` proves access to the server, not who pays for it. Since 7.0, while the account a server is tied to pays for it in Stars (its subscription renews it, or a plan it paid for still runs), another account that opens a newer link only sees the server and can ask for control of it in the bot. The license and Allay on the server stay as they are: only who manages the server in the bot changes. The payer gets “Give control” and “Keep control”, and both buttons name the account that asked, so an answer to an older request never hands the server to whoever asked later. Without an answer, control moves after `HANDOVER_DAYS` (3 by default). A newer request replaces an older one, and a payer hears at most 3 a day.
- When control moves, everything paid for the server stays: its windows run to their end. The previous payer’s own Stars subscription stops renewing, and Telegram keeps it to the end of its period. Nobody else can stop or resume it in the bot. An account that paid nothing there loses control at once, and both accounts hear what happened. A card subscription keeps renewing whoever manages the server in the bot, since a card doesn’t depend on Telegram.
- A payment that the backend couldn’t book comes again from Telegram and counts once. A renewal for a license that’s deleted or revoked goes straight back to the payer, with its subscription.
- Blocking or deleting a license in the admin panel stops its subscription. While it’s blocked, a renewal the payer turns on again in Polar’s portal or Telegram’s settings stops again, and a renewal charged anyway goes back.

A card subscription keeps the same rules, one subscription at a time across Stars and card included. Polar sends the receipt by email, and the payer cancels in Polar’s customer portal after signing in with a code sent to that email: the pay page links to it, and nothing else cancels. A refund or a lost chargeback in Polar closes what the payment bought, and the backend keeps the payer’s email with the license until the license is deleted. Polar may deliver a refund or a cancel before the order it belongs to, when it retries the order later: the order then goes back, or doesn’t renew, as soon as it arrives.

### Switching plans

Since 7.0 a server that pays for one plan can buy another at any time, by card or in Stars, even while its subscription renews. The new plan is paid in full and starts today. What the old plan is still worth carries over as a bonus on the new plan’s tier:

- The old plan is worth what was paid for it × the smaller of the share of its time left and the share of its limit left. So a month that spent two thirds of its limit on day 10 is worth a third of its price, not two thirds.
- That worth buys the new plan’s limit at the new plan’s price in the same currency: Stars at its Stars price, euros at its euro price. A month in Stars with a third left adds about 14 % to an Advanced month’s limit. By card, €7 × ⅓ adds about 12 %. A year bought before 7.0 in twelve monthly windows is worth its price × the share of the whole year left.
- A bonus from an earlier switch keeps the money it was bought with, so the next switch prices it at that plan’s price too, the same as one switch from the first plan would.
- The bonus lives until the new plan’s period ends and isn’t held to a year’s monthly cap: once the year’s 30 days are used, the limit still shows the bonus as room. Where the new plan has no price in the old currency, like a week after a month by card, the old plan’s unspent limit carries over as it is.
- The old plan’s windows close at once. A card subscription ends at once in Polar, without a refund, since its worth went into the bonus. A Stars subscription stops renewing. If the old subscription renews once more anyway (Telegram charged before the cancel reached it, or Polar missed the end), that payment goes back and changes nothing. When Polar or Telegram fails at the switch, the license’s page in the admin panel shows the old subscription as still running until it ends.
- The server panel and the plugin show the bonus before you pay (`switch.bonus_percent` and `limit_percent`) for each plan you can pay for there, and afterwards the status carries `bonus_percent` on top of the plan’s limit. The bonus you get is the quote at the moment of payment: a day between the two takes a day’s share off.
- A refund or a lost chargeback of the old payment takes its bonus back. A refund of the new payment takes both, and the old plan stays closed. After a chain of switches, the bonus remembers every payment behind it, so a chargeback of the first one still takes the whole bonus.
- Two payments that arrive at once, such as a card checkout and a Stars invoice, are booked one after the other: the second one switches from the first, and the old plan counts once.

The new plan’s price keeps its margin, since the bonus is bought at that price. A card’s fixed fee is paid once more, so at worst a switch returns about 1 % less than the leaner of the two plans, never less than the leanest plan on sale.

### Top-ups

Since 7.0 a server on a paid plan can buy more of its limit once, without a subscription: a top-up. It’s sold near cost, so that what stays with us after VAT, Polar’s fees, or Telegram’s cut is the budget it buys × `TOPUP_MARKUP` (1.15). By card the presets are €7.50, €14, €27, and €66.50, which buy about $5, $10, $20, and $50, and in Stars 250, 500, 1000, and 2500 ⭐. The plugin, the pay page, and the server panel show each one as “+N % to the limit”, never in dollars.

- A top-up goes on top of a paid plan only, a personal offer included, never on a trial, a gift code’s days, or a budget an admin gave: it’s cheaper than a plan, so it can’t replace one.
- It buys the tier of the plan running now: a top-up of an Advanced plan runs on Advanced.
- Questions spend the plan’s money first and the top-up’s after it. A year’s limit per 30 days doesn’t hold a top-up back, so a top-up is how a year that hit its monthly share goes on.
- It lasts 365 days, but runs only while a plan does. When the plan ends, the top-up waits for the next one. It never extends a plan, and a switch of plans neither counts it nor closes it.
- A license adds at most `TOPUP_LIMIT_30_DAYS` ($200 of limit) by top-ups in 30 days, by card and Stars together, and a move to a new license keeps counting them. The checkout and Telegram’s pre-checkout check it, and so does the payment: of two checkouts paid at once, the one past the limit goes back in full. One top-up is between `TOPUP_MIN_EUR` and `TOPUP_MAX_EUR` (€5–100) by card, or between `TOPUP_MIN_STARS` and `TOPUP_MAX_STARS` (250–10 000 ⭐).
- A refund, a lost chargeback, or “Refund and revoke” takes a top-up back like a plan’s payment, and a move to a new license takes it along.

By card the pay page makes a checkout for the amount picked, on one top-up product the backend makes in Polar, with a price of its own for that checkout. A paid order buys what its euros buy at the markup, never more than the checkout asked. In Stars the server panel or the plugin makes a one-off invoice link.

### Basic and Advanced

Since 7.0 a plan buys a tier: which models answer. Basic gives quick answers for everyday play on the backend’s own model (`OPENROUTER_API_MODEL`). Advanced thinks deeper over hard questions on a stronger one (`TIER_ADVANCED_MODEL`), with its own search model and reasoning. Its question costs many times a Basic one, so the same money buys fewer questions. allay.chat names neither model nor a question count: both may change.

Each budget window keeps its tier. A question runs on the best tier that still has money: an Advanced month bought on top of a Basic year spends first, and the year takes over when it ends or runs out. Trials, budgets an admin gives without a tier, and everything bought before 7.0 are Basic. A backend declares tiers of its own in [`allay.toml`](Configuration-file#tiers).

### Personal offers and promo codes

An admin makes a personal offer on a license’s page in the panel: a plan for that license alone, with its name, tier, days, budget, and prices in Stars and euros. Its pay page and the server panel list it first, and it sells by card and in Stars like any plan. One that renews does so every 30 or 365 days. Withdrawing it stops the sale, while what was sold keeps renewing. A Stars invoice link made before it was withdrawn or ran out of date no longer pays, and neither does one for a plan taken off sale since, unless it renews that plan’s own subscription.

A promo code lowers a price or gives days outright:

- **A percentage off**, or **an amount off** in euros and in Stars.
- **A gift**: days and a budget on a tier, without paying. It applies at once.

The panel makes one code or a batch of random ones, with limits on uses in all and per license, dates, the plans it lowers, and whether card renewals keep the discount. Personal offers are never discounted. The payer types a code in the pay page’s or the server panel’s field, or opens the page with `?promo=CODE`. Since 7.0 the bot takes no codes. A card gets the discount from Polar at checkout, and Stars get a cheaper invoice. A Stars subscription keeps that price on every renewal, since Telegram can’t change it. A code that doesn’t work says why: unknown, off, not started, ended, used up, already used by this license, or not for this plan. A license or an address tries at most 20 codes an hour. A code’s limits are checked again when the payment comes: of two checkouts or invoices made with a code meant once per license, the second payment goes back in full. A gift redeemed several times at once gives one gift.

### A lost license.key

A server reinstalled without its `license.key` gets a new license at the next `/allay link`. Since 7.0 a card subscription follows it: on the License page of the new server’s panel, under “Restore a purchase”, the payer gives the email and the order’s ID, a long code like `8e0b4c8a-3f1e-…`, from Polar’s customer portal, where they sign in with a code Polar sends to that email. The invoice number on the receipt doesn’t work: invoice numbers count up from 1, so anyone who knows the email could guess one. The backend looks for the license that email pays for with an order of that ID, and checks with Polar that the order has the same email. The new license then takes the old one’s subscription, its paid windows, and its payments, renewals land on it, and the old key stops working. A wrong email or order ID says only that nothing matches. Each license and each address get five tries an hour, and each payer’s email ten tries a day, however many licenses ask.

Stars move in the bot. The operator presses “Restore in the bot” in the new server’s panel (a one-time link into the bot, 10 minutes, for the full role only) or, with a plugin before 7.0, opens the new server’s `/allay link` in Telegram, from the account that paid. The bot lists that account’s servers with Stars paid and time left. One tap moves the same things a card receipt moves, and the old key stops working. Telegram keeps naming the old license in a Stars subscription’s renewals, so the old license points to the new one, and renewals land there.

Only what this account paid moves. A server paid in part by card or from another account goes to support, and refunded payments stay behind. A stolen code of the new license takes nobody’s Stars, since the bot looks only for what the account itself paid. An account moves at most 3 servers in 30 days. A Solo license moves like a hand-over to another player: once in `SOLO_RELEASE_DAYS`, however it was paid.

If the old server still runs, copy its `license.key` instead: one license serves several servers.

### A network of servers

One license serves a BungeeCord or Velocity network: copy the same `license.key` to every server. They share the plan’s limit, and the pay page lists every server that asked on the license, with its software and when it last asked. Since 7.0 each server has 20 questions in work at once (`HOSTED_CONCURRENT`) and the license 60 in all (`HOSTED_CONCURRENT_LICENSE`), so three servers each run their twenty. A question past that waits in line instead of failing, and the player sees their place. Before, the whole license had 4 and refused the fifth. See [Questions at once and the line](Plugin-protocol-billing#questions-at-once-and-the-line).

### The trial

Since 7.0 a new license gets a trial budget on its first question to the backend’s models: a small budget for 7 days (`TRIAL_BUDGET`, `TRIAL_DAYS`). `/allay link` and BYOK never start one, nor does a license that already paid or got a budget, and a license gets one trial only.

The backend remembers each server that had a trial for 365 days, so a fresh `license.key` on the same server doesn’t start another:

- The same IPv4 address or IPv6 /64 is the same server.
- Otherwise it compares the server’s name (`server.name`) and MOTD by trigram similarity, after taking out colour codes, versions, and words every server has (server, smp, survival…). A similar name gives 60 points (35 when it’s only fairly similar), a similar MOTD 45 (or 25), and the same unusual `max-players` 15 more next to either. 50 points make it the same server.
- Stock values count for nothing: “A Minecraft Server”, a LAN world’s “Steve – New World”, 20 players on a dedicated server and 8 in a LAN world.

A server on the same address shares the trial of the server it was before: what’s left and when it ends. When the money runs out, both hear that the trial is over. A server recognised only by its name and MOTD gets no trial: neither its own nor what’s left of the other’s, since anyone can copy a name and a MOTD from a server list and spend someone else’s trial. Two unrelated servers with the same name may be taken for one: an admin then gives the license a trial of its own on its page in the panel.

All trials together stay within rolling windows: $3 in 24 hours, $12 in 7 days, $30 in 30 days, and at most 5 trial answers at once. A window counts what trials spent plus what running trials still hold, so a trial once given always runs to its end, and what an ended trial didn’t spend goes back. When a new trial doesn’t fit, the license gets `TRIAL_BUSY` with the time it will, and players hear that lots of people are trying Allay, never that a limit ran out. Paying servers and BYOK never wait for trials. Every number here is a setting in the admin panel.

### Solo licenses

Since 6.12 the backend knows a second kind of license, for Allay as a mod in one player’s own game: a singleplayer world or a LAN world they host. A Solo license answers its first player only, and anyone else gets `SOLO_PLAYER_TAKEN`. It buys Solo plans, with a smaller limit for one player, and its payer hands it to another player on the server’s card in the bot’s `/status` or on the server panel’s License page, once every `SOLO_RELEASE_DAYS` (30 days), and an admin may on the license’s page any time. The backend sells them only with `SOLO_PLANS` on, as allay.chat has it since the mods shipped. With it off, every license is a server’s.

| Plan | Stars | Period |
|---|---|---|
| Solo week | 50 | 7 days |
| Solo month | 150 or €3 by card | 30 days, renews by itself |
| Solo year | 1500 or €25 by card | 365 days, the whole year’s limit from day one, at most two months’ worth in each 30 days. By card it renews every year |
| Solo Advanced month | 400 or €7 by card | 30 days, renews by itself |
| Solo Advanced year | 4000 or €65 by card | 365 days, the whole year’s limit from day one, at most two months’ worth in each 30 days. By card it renews every year |

## A self-hosted backend

Set `SELFHOSTED=1` and `PLUGIN_TOKEN`, and billing is off:

- The backend serves every plugin that sends the token on its own key. Nobody needs a license or `/allay link`.
- BYOK still works, without limits.
- The backend takes the plugin’s `provider.model` without a key, so a server can give each player tier its own model on the backend’s key.

Without the variable, billing is on. A server that runs its own backend should set it.

Next: [What Allay can do](What-Allay-can-do)
