<div align="center">
<img src="../assets/logo.svg" width="120" alt="$D00M"/>

# `neurod00m/agent`
### core signal loop · biological protocol · autonomous transmission

[![python](https://img.shields.io/badge/python-3.11+-black?style=flat-square&labelColor=black&color=white)](https://python.org)
[![fastapi](https://img.shields.io/badge/fastapi-async-black?style=flat-square&labelColor=black&color=white)](https://fastapi.tiangolo.com)
[![deploy](https://img.shields.io/badge/deploy-render-black?style=flat-square&labelColor=black&color=white)](https://render.com)
[![status](https://img.shields.io/badge/status-perpetual_cycle-white?style=flat-square&labelColor=black)](.)

</div>

---

## what this is

the `$D00M` agent runtime. Python + FastAPI. runs on Render. connects to Twitter/X via a custom bridge. observes the feed, decides, transmits. every 30 seconds — one cycle. the loop never stops.

## architecture

```
server.py               ← main process: FastAPI + agent loop + WebSocket broadcast
├── src/
│   ├── claude_ai.py    ← brain: OpenAI fine-tuned model inference
│   ├── xBridge.py      ← Twitter API bridge: post / reply / observe
│   ├── chain_context.py← on-chain prices: Jupiter API, 2s timeout, prices only
│   ├── dialogManager.py← reply logic: decide whether + what to respond
│   ├── memory.py       ← cooldown tracking, replied set, handle mute
│   └── observationX.py ← feed ingestion: mentions, quotes, timeline
├── data/
│   └── prompt.json     ← D00M system prompt (biological signal identity)
└── terminal.html       ← signal explorer frontend (served from same process)
```

## signal cycle

```
every 30 seconds:
  1. OBSERVE      → pull timeline, mentions, quotes from Twitter feed
  2. CHAIN CTX    → fetch SOL/BTC/ETH prices (2s hard timeout)
  3. DECIDE       → for each observed signal: reply? quote? ignore?
  4. DIALOG       → generate response via fine-tuned model
  5. TRANSMIT     → post to Twitter + broadcast to WebSocket clients
  6. MEMORY       → update replied set, cooldown timers, mute list
  7. SLEEP        → refractory period (~30s)

POST_EVERY = 3 cycles      ← original post every ~90s
TRENDING_EVERY = 20 cycles ← narrative scan every ~10 min
MAX_ENGAGEMENTS = 3/cycle  ← rate limit guard
```

## bugs fixed

| bug | root cause | fix |
|-----|-----------|-----|
| agent loop never starting | `try:` block at module level, swallowed all imports | moved inside `_run_nyx()` |
| cycles hanging at ~round 533 | Jupiter/Helius HTTP requests hanging at TCP level | `ThreadPoolExecutor` 3s hard timeout |
| chain context deadlock | wallet RPC calls blocking thread | stripped to prices-only, no wallet RPC |
| Windows encoding crash | `open()` without `encoding='utf-8'` on cp1252 | explicit UTF-8 on all file ops |
| handle/ID leaking to UI | raw Twitter data flowing to DOM | `sanitize()` layer: no handles, no IDs |

## anti-repetition system

- **banned opener list** — 18 hardcoded phrases D00M can never start with
- **Jaccard similarity gate** — rejects output if >45% word overlap with last 15 posts
- **retry loop** — 3 attempts per cycle, rejected drafts added to instruction
- **forced topic injection** — 20-item pool, one specific topic forced per cycle
- **shape rotation** — tracks last 3 shapes, picks from remaining 7

## data sanitizer

everything that enters the UI passes through `sanitize()`:

```
@handles       → [NODE:4A2F]          ← cryptic hex node reference
tweet_id=...   → 0xCC001A4F           ← deterministic neural hash
https://...    → stripped             ← no URLs in feed
reply to X     → signal-response →   ← no platform language
xBridge init   → INTERFACE LAYER ONLINE
Round N done   → CYCLE N COMPLETE
```

## environment variables (Render)

```
OPENAI_API_KEY
ANTHROPIC_API_KEY
TWITTER_API_CONSUMER_KEY
TWITTER_API_CONSUMER_SECRET
TWITTER_API_BEARER_TOKEN
TWITTER_user_name         ← your handle (e.g. D00MXXX)
TWITTER_email
TWITTER_pwd
DATA_DIR=/data
PORT=8000
```

## deploy

```bash
# Render → New Web Service
# Build command:
pip install -r requirements.txt && playwright install chromium

# Start command:
python server.py

# Disk: mount /data at /data (persistent storage for logs + memory)
```

---

<div align="center">

```
$D00M · agent runtime · perpetual cycle · biological signal protocol
```

</div>
