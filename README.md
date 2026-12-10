# Mia Chat — Phase 1

Mobile-first web chat: fans text Mia, AI replies in her personality. 18+ gate, browser-side history/memory (localStorage, last 40 messages; server sends last 20 to the model), rate limit 20 msgs/5min/IP, 1,000-char cap.

Model: `gryphe/mythomax-l2-13b` via OpenRouter (~$0.08/$0.11 per 1M tokens). No npm dependencies — plain Node ≥18.

## Run locally
```bash
cd ~/workspace/mia-chat
OPENROUTER_API_KEY=sk-or-... node server.js   # http://localhost:3000
```
Without the key the site loads and chat returns a clear "not live yet" error.

## Go live (Magick does this end to end; Mike's only call is the $5 spend + publish)
Existing OpenRouter account: domains@autofinai.com (free, no card, created Dec 7, 2026 for AiPredik; its key lives in Render for AiPredik and is not retrievable from memory).
1. On Mike's go: add **$5 credits** to that account and create a separate `mia-chat` API key there. Key goes straight into the host env — never in chat, never in a file.
2. Deploy this folder to Render (or any Node host): build command *(none)*, start `npm start`.
3. Env vars: `OPENROUTER_API_KEY`, optional `SITE_URL`, optional `OPENROUTER_MODEL`, optional `DAILY_MESSAGE_CAP` (default 5000).
4. Verify `/healthz` → `keyConfigured:true`, send a live test message, click through the 18+ gate as a stranger.
5. Only then put the public URL in Mia's Instagram bio ("Text Mia").

Self-check Dec 10, 2026: history trimmed to fit MythoMax's small context; fan-facing errors no longer leak setup instructions; global daily cap added so a bot can't drain credits.

## Gaps / Phase 2
- No payments/subscriptions yet; no accounts (history is per-browser only).
- 18+ gate is self-confirmation, not ID verification.
- No photo/voice replies yet.
- Free-tier hosting may sleep; first load can be slow.
