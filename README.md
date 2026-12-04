# AI Wrapped

Your year with **Claude** or **ChatGPT** as Spotify Wrapped-style story cards. 🔒 Everything runs in your browser: your chats are never uploaded.

**Live:** https://gunasekaranravi.github.io/ai-wrapped/ (moving to Vercel)

## How to use

1. Get your export (both arrive by email as a ZIP):
   - **Claude:** claude.ai → your name → **Settings → Privacy → Export data**
   - **ChatGPT:** chatgpt.com → profile → **Settings → Data controls → Export data**
2. Open the page and drop in the **ZIP**, or pick the **folder** you unzipped it into. Use both? Drop both ZIPs together.
3. Tap through your cards and download them as 1080×1920 PNGs.

Only the current calendar year is counted (in 2026 you see 2026, in 2027 you see 2027).

## Supported exports

- **Claude:** `conversations.json` with `chat_messages` (sender `human` / `assistant`, ISO timestamps).
- **ChatGPT:** old single `conversations.json` and the new split export described below.

## Why this exists

Older Wrapped tools expect a single `conversations.json`. New ChatGPT exports:

- split chats across many files (`conversations-000.json`, `conversations-001.json`, …, 100 chats each), and
- no longer store each message's `children`, only its `parent`.

So those tools see nothing. This page reads every `conversations-*.json` file (straight from the ZIP or folder), rebuilds the message links from `parent`, and skips everything else in the export (attachments, `user.json` and so on).

## Cards

Prompts sent · chats · words typed · busiest weekday · most active date · peak hour · night owl score · messages per chat · top topics · longest chat · image & design chats · models that answered you (ChatGPT only; Claude exports don't include the model) · curiosity score · favourite words · AI personality · summary.

Topics, image chats and personality are keyword-based guesses, not exact counts.

## Run locally

It's a single file with no dependencies. Open `index.html` in a browser, or:

```bash
python3 -m http.server 8765
```

## Analytics

When deployed on Vercel, the page loads Vercel Web Analytics to count anonymous page views (no cookies). Nothing from your export is ever sent.
