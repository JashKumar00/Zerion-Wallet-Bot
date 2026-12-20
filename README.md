# Telegram recurring purchase bot

A TypeScript project for scheduling recurring token purchases from Telegram. The main engineering question is how to check a scheduled order against a user's limits before attempting a swap.

## Follow an order through the code

| Stage | What to inspect |
| --- | --- |
| User input | [Telegram command handlers](artifacts/api-server/src/bot/bot.ts) for setup, status and pause controls |
| Scheduling | [Scheduler](artifacts/api-server/src/bot/scheduler.ts) for recurring execution |
| Limits | [Policy checks](artifacts/api-server/src/bot/policies.ts) for spending and execution constraints |
| Execution | [Swap logic](artifacts/api-server/src/bot/swap.ts) and [Zerion integration](artifacts/api-server/src/bot/zerion.ts) |

See the [workspace notes](replit.md) for the Node.js, pnpm and database setup. For a code review, trace a paused schedule through the scheduler and check where execution stops. No funded wallet is needed to inspect the source.
