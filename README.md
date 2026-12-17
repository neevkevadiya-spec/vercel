# Relay AI — Vercel-ready project

This keeps Relay's existing browser interface and converts its backend to Vercel serverless functions.

## Fixed
- Replaced the standalone Node `server.js` listener with `api/chat.js` and `api/health.js`.
- Removed the startup-time API-key exit, so the homepage can load without paid AI credits.
- Converted the backend to OpenAI Chat Completions streaming and image input.
- Kept browser-local chats, projects, and preferences.
- Removed obsolete Gemini branding and the old client-side age gate.
- Added request validation, basic per-instance usage limits, and automated tests.

## Deploy
Commit/upload all files in this project to the root of `neevkevadiya-spec/relay-ai`. In Vercel, keep Root Directory as `./`, Framework Preset as Other, and leave Build Command and Output Directory empty. Vercel serves `public/` static files and `api/*.js` functions automatically. Redeploy after the GitHub commit.

Test `/api/health`; it should return `{ "ok": true, "aiConfigured": false, "provider": "openai" }` when no API key is configured. The homepage should load without an AI key.

## OpenAI
OpenAI API usage is billed separately from ChatGPT. A ChatGPT Free account does not provide API credits. Until you have API credits, leave `OPENAI_API_KEY` unset; the website loads but chat returns HTTP 503 with an explanation. Never put API keys in frontend code or GitHub.

If you later have credits, set `OPENAI_API_KEY` and optionally `OPENAI_MODEL` in Vercel Project Settings → Environment Variables. Default model: `gpt-4.1-mini` (must be enabled for your API project).

## Limitations before public launch
The included rate limiter is in-memory and per serverless instance, not a reliable global quota. Chats remain in each visitor's browser and do not sync across devices. A public production launch still needs persistent shared rate limiting, authentication, privacy policy, monitoring, and account/data deletion workflows.

## Local tests
`npm test` and `npm run check` (Node.js 20+).
