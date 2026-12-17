Allay Server is the backend behind [Allay](https://github.com/allay-ai/minecraft), the AI helper for Minecraft players. The plugin sends each question here, and the server’s agent answers it: it reads the player’s game through tools the plugin runs, searches the web, computes exactly, and remembers each player. You can use the hosted backend at `https://allay.chat` or run your own with Docker.

## For server owners

1. [Self-hosting with Docker](Self-hosting-with-Docker): run your own backend in five steps.
2. [Configuration file](Configuration-file): every setting in `allay.toml`, with profiles for each machine.
3. [Environment variables](Environment-variables): the few values the backend needs to start.
4. [Admin panel and settings](Admin-panel-and-settings): the first account, roles, and every setting.
5. [Who pays for the model](Who-pays-for-the-model): your own key, a subscription, or a self-hosted backend.
6. [What Allay can do](What-Allay-can-do): the tools, automation agents, buttons, and public questions.
7. [Memory and traces](Memory-and-traces): what the backend keeps about players, and for how long.
8. [Security and privacy](Security-and-privacy): who may call the backend, how servers stay apart, a player’s copy and erasure, and moving to a hosted backend.
9. [Troubleshooting](Troubleshooting): error codes and common mistakes.

## For developers

1. [HTTP API](HTTP-API): the v1 and v2 endpoints with examples.
2. [Architecture](Architecture): how a question flows through the code.
3. [Building from source](Building-from-source): run, test, and build the image.
4. [Releasing](Releasing): how a version reaches the registry and servers.
5. [Development](Development): the stack, tests, and AI participation.
