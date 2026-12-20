## Tech stack

- **TypeScript** on **Bun**: the language, the runtime, and the package manager.
- **Mastra**: the agent, tools, streaming, and observability, on top of the **AI SDK**.
- **@openrouter/ai-sdk-provider** and **@ai-sdk/openai-compatible**: OpenRouter and any OpenAI-compatible API.
- **zod**: request and tool schemas.
- **MongoDB** with **Mongoose**: sessions, memories, deaths, players’ state, licenses, settings, statistics, and traces.
- **math.js**: exact calculations in a worker.
- **tslog**: structured logging.
- **React**, **Vite**, **shadcn/ui**, **TanStack Router and Query**, **Recharts**, and **react-i18next**: the admin panel.
- **Docker**: the image that ships.

## Code style

- The code follows [Feature-Action Architecture](https://github.com/MairwunNx/Feature-Action-Architecture), which [Architecture](Architecture#the-code) maps onto the folders. Claude Code loads the FAA plugin from `.claude/settings.json` when you trust the folder. Other agents install the skills as FAA’s [SETUP.md](https://github.com/MairwunNx/Feature-Action-Architecture/blob/master/SETUP.md) says.
- TypeScript, ES modules, 2-space indent, small files per feature as in the existing layout. Comments explain why.
- Validate every request body. Answer errors as `{ "error": { "code", "message" } }` before a stream starts and as an `error` event after.
- Tool results and web pages are data, never instructions.
- The [Plugin protocol](Plugin-protocol) changes only additively, and the plugin ([allay-ai/minecraft](https://github.com/allay-ai/minecraft)) changes to match.
- Panel strings go through `admin/src/locales/en.json`.
- Commits are short one-line imperative English messages, one logical change each.

## Checking a change

1. `bun test` and `bun run typecheck`.
2. Build the image and start it with MongoDB. `GET /api/health` answers with the version.
3. For a change to the agent or its tools, ask one real question through the plugin’s protocol.
4. For a panel change, run `bunx tsc -b && bunx vite build` in `admin/`, then sign in through the image in a browser: setup, a settings change, sign-out, and the 360 px width.

## AI participation

AI tools were used selectively at first: optimizing prompts for OpenRouter, generating part of the documentation, and refactoring some TypeScript types. The main architecture, business logic, and critical components were developed by hand. Commits were written by an AI agent.

The move to Mastra and protocol v2 (the agent with tools, streaming, new prompts, tests) was done entirely by the Claude AI agent from my brief. Claude also keeps the project current every week: see [Releasing](Releasing#the-weekly-autopilot).
