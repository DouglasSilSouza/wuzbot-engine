# Wuzbot Engine — Project Guide

## Stack
- **Framework:** NestJS 11, TypeScript, TypeORM, PostgreSQL

## Architecture Role
- **WhatsApp Connector:** Acts strictly as the bridge between **WuzAPI** (WhatsApp Gateway) and **Typebot** (the deterministic state machine that owns conversation flow).
- **Access Validation:** User authorization (`user_auth`) and backend operations live in **n8n** + **Typebot**, not here. Do **not** add fail-closed user access blocking in `wuzbot-engine`.
- **AI Evaluation:** Only invoke **WuzMind** when Typebot explicitly emits `WUZMIND_EVALUATE_MARKER` (`__WUZMIND_EVALUATE__`) in its output.

## Key Commands
- `npm run build` — compile NestJS application
- `npm test` — run unit tests (`node --test tests/unit/*.test.mjs`)
- `npm run lint` — run ESLint on `src/**/*.ts`
- `npm run start:dev` — start in watch mode

## Security
- Never commit `.env*`, tokens, webhook secrets, or database credentials. Read all configuration from environment variables.
