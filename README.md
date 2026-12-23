# Krikbuzz Live
Run: `npm install`, copy `.env.example` to `.env`, fill it, then `node --env-file=.env server.js` (Node 22.13+). Open http://localhost:3000

## Architecture
Browser <-> Express REST + `ws` hub <-> SQLite. A 2.5 s simulator stores each ball, then fans it out. The LLM runs after broadcast, so it never delays the feed.

## Design decisions
- Catch-up: replay and subscribe happen in one synchronous step, so there are no gaps or reordering.
- Ask the match: the LLM only picks the question type; every number is computed from stored balls.
- Moderation: word list plus LLM. If the LLM is down, the word list still applies.
- Predictions: only the next unstarted over is accepted, enforced on the server. Exact 10, adjacent bucket 3.
- Overs in the API are numbered from 1.
- `POST simulate` (admin) bowls one extra ball.

## Deploy
Use the Dockerfile. Mount a persistent disk and set `DB_PATH` to a file on it.

## Limits
Single instance (no Redis scale-out). Without an LLM key, commentary uses templates.

## Vercel + Render (split deploy)
Vercel cannot host the WebSocket server or SQLite, so: backend on Render (Dockerfile), front end on Vercel.
1. Deploy the backend on Render and copy its URL.
2. Edit `public/config.js` to `window.KRIK_API='https://YOUR-SERVICE.onrender.com';` and commit.
3. On Vercel, import the GitHub repo. Framework Preset: Other. Leave the build command empty. `vercel.json` already sets the output directory to `public`.
