<div align="center">

# Your Interpreter

**Live English → Traditional Chinese subtitles for conferences, lectures, and study tours.**

One speaker talks. Everyone in the room reads Taiwanese Mandarin subtitles on their own phone.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/weitaichen/Your_Interpreter@main/media/intro.mp4"><img src="media/intro.webp" width="840" alt="English sentences appear on a phone and turn into Traditional Chinese, then a whole row of phones follows along"></a><br>
  <sub>The real listener page, with sample sentences and sample translations. Click for the full video.</sub>
</p>

[![Node](https://img.shields.io/badge/node-%E2%89%A520-3c873a)](https://nodejs.org)
[![Dependencies](https://img.shields.io/badge/dependencies-zero-brightgreen)](package.json)
[![PWA](https://img.shields.io/badge/PWA-installable-5a4fcf)](public/manifest.webmanifest)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)

[Quick start](#quick-start) · [Architecture](#architecture) · [Design decisions](#design-decisions) · [Deploy](#deploy-to-render) · [繁體中文](README.zh-TW.md)

</div>

---

## What it does

You are sitting in a lecture given in English. Ten people around you would follow it far better in Chinese.

Point one laptop's microphone at the speaker, hand everyone else a URL, and every phone in the room shows the talk in English and Traditional Chinese, sentence by sentence, about a second behind the speaker.

```
Speaker:  "The supply chain, after the kubernetes rollout, went through several phases."
Screen:   供應鏈在 kubernetes 導入之後，經歷了幾個階段。
```

No app to install, no account to create, no per-listener cost.

## Highlights

| | |
| --- | --- |
| **Zero dependencies** | `package.json` has no `dependencies` block at all. Node 20's built-in `http`, `fetch`, and `crypto` do everything. `npm install` is a no-op. |
| **Speaks Taiwanese Mandarin** | The prompt enforces 20+ Taiwan/Mainland vocabulary pairs (軟體 not 軟件, 網路 not 網絡, 資料 not 數據) and full-width punctuation. |
| **English first, Chinese follows** | The English line is broadcast the instant it is recognised; the translation is patched into that same line a moment later. Nobody stares at a blank screen. |
| **Survives bad venue Wi-Fi** | Auto-reconnect in three places, plus `Last-Event-ID` replay so a phone that drops off gets the lines it missed. |
| **Degrades instead of dying** | Six consecutive Deepgram failures fall back to the browser's built-in Web Speech API. Worse quality, but the room keeps reading. |
| **Glossary-driven accuracy** | One `glossary.json` feeds both the translation prompt and Deepgram's `keyterm` boosting — proper nouns get recognised *and* translated consistently all week. |
| **Transcripts you cannot lose** | Written to disk, kept in server memory, and mirrored into the operator's browser `localStorage` — the one copy that survives a server restart. |
| **Auto-generated notes** | Listeners can tap once for structured Chinese notes (summary, outline, key-term table, follow-up questions) built from the bilingual transcript. |
| **Installable** | A manifest and service worker make the listener page a full-screen home-screen app. Wake Lock keeps the phone from sleeping mid-talk. |

## Quick start

```bash
git clone https://github.com/weitaichen/Your_Interpreter.git
cd Your_Interpreter
cp .env.example .env     # then paste your API keys in
node server.mjs
```

Startup prints a **room code** (for listeners) and an **operator key** (keep this one to yourself).

| Role | URL |
| --- | --- |
| Operator (captures audio) | `http://localhost:8787/captioner` |
| Listener | `http://<your-lan-ip>:8787/?room=<room-code>` |

The captioner page has a **Copy listener URL** button, so you never have to type that second row by hand.

> **Running with no keys at all still works.** The captioner falls back to the browser's Web Speech API and listeners simply see English only — enough to check the plumbing before you spend a cent.

## Configuration

Copy `.env.example` to `.env`. Every variable is optional.

| Variable | What it is |
| --- | --- |
| `DEEPGRAM_API_KEY` | Speech recognition. New [Deepgram](https://console.deepgram.com) accounts get US$200 of credit. **Omit it** and the app falls back to Web Speech. |
| `GEMINI_API_KEY` | Translation. Free key from [Google AI Studio](https://aistudio.google.com/apikey), no credit card. |
| `ANTHROPIC_API_KEY` | Translation (alternative). If both are set, `TRANSLATE_PROVIDER` decides. |
| `STT_LANGUAGE` | Speaker's accent. `en-GB` by default; use `en-US` for American English. |
| `STT_MODEL` | Deepgram model, default `nova-3`. |
| `TRANSLATE_PROVIDER` / `TRANSLATE_MODEL` | `gemini` or `claude`, and which model. |
| `SUMMARY_MODEL` | Model for the notes feature. Called once per session, so a stronger model is worth it. |
| `ROOM_CODE` / `OPERATOR_KEY` | Randomly generated on each boot if unset. **Pin them for a multi-day event** so the URL stays the same. |
| `PORT` | Default `8787`. |

**Never commit `.env`.** It is in `.gitignore`, and no key is ever sent to the browser — the captioner page receives a 300-second Deepgram token instead.

## Architecture

```
🎤 Speaker (English)
      │
┌─────▼───────────────┐
│ Captioner page      │  operator's laptop
└─────┬───────────────┘
      │ ① ask the relay for a short-lived Deepgram token (300 s)
      │ ② stream 16 kHz PCM straight to Deepgram over WSS
      │ ③ POST each finished English sentence back as plain text
┌─────▼────────────────────────────┐
│ Relay server (Node, zero deps)   │  API keys live only here
│  ④ translate → Taiwanese Mandarin │
│  ⑤ SSE broadcast + archive        │
└─────┬────────────────────────────┘
      │ SSE { en, zh }
   ┌──┴───┬─────────┬────────┐
 iPhone  Android   Laptop    …
```

### Routes

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/` · `/viewer` | Listener page |
| `GET` | `/captioner` | Operator page |
| `GET` | `/healthz` | Health check — also how you wake a sleeping free-tier instance |
| `POST` | `/api/stt-token` | Mint a 300-second Deepgram token; the key itself never leaves the server |
| `POST` | `/api/caption` | Operator submits one finished English sentence |
| `GET` | `/api/stream` | Listener SSE stream, with `Last-Event-ID` replay |
| `GET` | `/api/transcript` | Download the bilingual transcript |
| `POST` | `/api/summarize` | Generate structured Chinese notes from the transcript |

## Design decisions

Three choices worth explaining, because the obvious alternative is what most people reach for first.

<details>
<summary><b>Audio goes straight from the browser to Deepgram, not through the relay</b></summary>

<br>

The reason to proxy audio would be hiding the API key — but Deepgram's `/v1/auth/grant` solves that with a 300-second scoped token, so the key still never leaves the server.

Going direct buys three things: the venue's uplink carries the audio once instead of twice, there is one less hop of latency, and the Node server never needs a WebSocket implementation — which is how the dependency list stays empty.

</details>

<details>
<summary><b>Listeners get Server-Sent Events, not WebSocket</b></summary>

<br>

Listeners only ever receive. SSE is exactly that much protocol, and `EventSource` reconnects automatically in every browser — resilience for free, with no reconnect logic to write or test. Combined with `Last-Event-ID`, a phone that drops off a flaky venue network gets the missed lines replayed the moment it returns.

</details>

<details>
<summary><b>Render, not Vercel</b></summary>

<br>

Vercel is serverless, and its own docs state there is no built-in way to broadcast a message to connections held by another instance. This app's entire job is "one POST arrives → push it to ten open connections," and on Vercel those land in different instances that cannot see each other's memory.

The two workarounds each have a sting:

- **Redis as shared memory** — ten connections held open for a full day is roughly 840 GB-hours, more than double the Hobby tier's 360. Going over doesn't bill you, it *pauses the project* — subtitles would stop mid-session.
- **Ably or Pusher** — genuinely viable, and the free tiers are comfortable (200 connections, 6M messages). This is the route to take if you ever outgrow Render.

A long-lived Node process on Render puts no fixed cap on connection duration, runs this code unmodified, and is one fewer service to rehearse before the event.

</details>

## Deploy to Render

Local hosting only reaches people on the same Wi-Fi. To let listeners use their own mobile data you need HTTPS — microphone access and PWA install both hard-require it.

1. Push this repo to GitHub. `.gitignore` already excludes `.env` and `transcripts/`.
2. Render → **New → Blueprint** → pick the repo.
3. Render reads `render.yaml` and prompts for the four secrets: `DEEPGRAM_API_KEY`, `GEMINI_API_KEY`, `ROOM_CODE`, `OPERATOR_KEY`.
4. You get `https://<service>.onrender.com`.

Set `region` in `render.yaml` to whichever node is nearest **the venue**, not nearest you.

> **Free tier, two things to know.** 750 instance-hours a month is far more than any event needs. But the instance sleeps after 15 minutes idle and takes ~1 minute to wake — so hit `/healthz` a couple of minutes before you start, or pay $7/month for Starter and stop thinking about it.

> **⚠️ The free tier has no persistent disk.** A restart wipes `transcripts/`. That is why the operator's browser keeps its own copy and **Download transcript** builds the file locally without touching the server. Press it once after each session; it is the only thing you have to remember.

[**DEPLOY.md**](DEPLOY.md) has the full checklist — from creating the repo through the day-of runbook and a troubleshooting table.

## Tuning for your event

Replace `glossary.json` with your own terms before the event. It is the highest-leverage file in the repo.

```json
{ "terms": [
    { "en": "Dr. Jane Smith",    "zh": "",         "kt": true },
    { "en": "quantum annealing", "zh": "量子退火", "kt": true },
    { "en": "supply chain",      "zh": "供應鏈" }
]}
```

- `zh: ""` keeps the English in the subtitle — right for names and product names.
- `kt: true` also sends the term to Deepgram as a **keyterm**. Reserve it for rare proper nouns the model is likely to mishear; too many keyterms make it force-fit words that were never spoken. Capped at 40.

Three helper scripts read the same `.env`:

```bash
node bench.mjs 20          # measure real translation latency from your machine
node estimate-cost.mjs 5 6 # cost for 5 days x 6 hours, from the actual prompt sizes
node check-deepgram.mjs    # verify what your Deepgram key is allowed to do
```

Run `bench.mjs` **on the machine and network you will actually use** — it includes round-trip time, and that is the number that decides which model you should pick.

## Cost

For a 40-hour event with a roomful of listeners:

| Item | Cost |
| --- | --- |
| Deepgram speech recognition | **US$0** — about $19 against the $200 new-account credit |
| Gemini translation | **US$0–5** — mostly inside the free tier |
| Render free tier | **US$0** |
| Render Starter (optional, never sleeps) | US$7/month |
| **Total** | **US$0–12** |

Listener count does not affect cost. Each sentence is translated once on the server and broadcast — 50 listeners cost exactly what 1 costs.

## Project layout

```
server.mjs              relay: STT tokens, translation, SSE broadcast, archive, notes
public/captioner.html   operator page — audio capture, Deepgram WSS, local transcript
public/viewer.html      listener page — subtitles, font size, wake lock, notes
public/docx.js md.js    client-side transcript export, no server round trip
glossary.json           your event's terms (translation prompt + Deepgram keyterms)
render.yaml             Render Blueprint — one-click deploy
bench.mjs               translation latency benchmark
estimate-cost.mjs       cost projection from real prompt sizes
check-deepgram.mjs      Deepgram key capability check
```

## Status

**Verified:** all routes and auth checks, path-traversal defence, SSE broadcast to 12 simultaneous listeners, mid-session join backfill, `Last-Event-ID` replay, transcript archive and download, request shape for both Gemini and Claude (live endpoints hit with an invalid key returned auth errors, not format errors), `/healthz`, the in-memory fallback when the disk is gone, and localStorage restore after a captioner reload.

**Not verified** (needs real keys or real hardware): live Deepgram streaming end to end, subjective translation quality, service worker registration, iOS Safari, and graceful `SIGTERM` shutdown — Windows does not deliver the signal, and Linux is the real target.

## License

[Apache License 2.0](LICENSE)
