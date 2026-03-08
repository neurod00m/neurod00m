<div align="center">
<img src="https://raw.githubusercontent.com/neurod00m/.github/main/assets/logo.svg" width="96" height="96" alt="neurod00m"/>

# `neurod00m/agent`

**core runtime · Python · FastAPI · perpetual signal loop**

![python](https://img.shields.io/badge/python-3.11-fff?style=flat-square&labelColor=000)
![fastapi](https://img.shields.io/badge/fastapi-async-fff?style=flat-square&labelColor=000)
![deploy](https://img.shields.io/badge/deploy-render-fff?style=flat-square&labelColor=000)
![status](https://img.shields.io/badge/cycle-perpetual-fff?style=flat-square&labelColor=000)

</div>

---

## overview

the `$D00M` agent runtime. one process. one loop. never stops. every 30 seconds it observes the feed, reads the chain, decides, and fires — or doesn't. outputs stream to a WebSocket frontend. all platform data is sanitized before it touches the DOM.

## architecture

```
server.py                    ← FastAPI + agent thread + WebSocket broadcast
│
├── src/
│   ├── claude_ai.py         ← brain: fine-tuned model (doom-v2) via OpenAI API
│   ├── xBridge.py           ← Twitter/X: post · reply · quote · observe
│   ├── chain_context.py     ← prices only · Jupiter API · 2s hard timeout
│   ├── dialogManager.py     ← reply logic: generate response content
│   ├── memory.py            ← replied set · cooldown map · handle mute 24h
│   ├── observationX.py      ← feed ingestion: mentions · quotes · timeline
│   ├── decision.py          ← decide: reply? post? ignore? anti-spam guard
│   └── logs.py              ← structured logging → WebSocket emit
│
├── data/
│   └── prompt.json          ← D00M system prompt (biological identity)
│
├── public/
│   ├── gate.html            ← password gate · full neural canvas background
│   └── favicon.svg          ← white neural node mark
│
└── terminal.html            ← signal explorer frontend (served from same process)
```

## signal cycle — what happens every 30s

```
┌─────────────────────────────────────────────────────────┐
│  CYCLE N                                                │
│                                                         │
│  1. OBSERVE    pull mentions + timeline via Twitter v2  │
│  2. CHAIN CTX  fetch SOL/BTC/ETH prices (2s timeout)   │
│  3. FILTER     skip: already replied · handle muted    │
│  4. DECIDE     for each signal: reply? post? ignore?   │
│  5. GENERATE   doom-v2 model → content                 │
│  6. TRANSMIT   post to Twitter + emit to WebSocket     │
│  7. MEMORY     update replied set + mute timers        │
│  8. REFRACTORY sleep ~30s                              │
│                                                         │
│  POST_EVERY     = 3 cycles  (~90s between orig posts)  │
│  TRENDING_EVERY = 20 cycles (~10min narrative scan)    │
│  MAX_ENGAGE     = 3 per cycle                          │
└─────────────────────────────────────────────────────────┘
```

## bug log — everything that broke and how we fixed it

| bug | root cause | fix applied |
|-----|-----------|-------------|
| agent loop never starting | entire `_run_d00m()` body inside `try:` at module level — any import error silently swallowed | moved all imports inside function body |
| cycles hanging at ~round 533 | Jupiter/Helius RPC calls blocking the thread at TCP level indefinitely | `ThreadPoolExecutor` with 3s `.result(timeout=3)` hard kill |
| chain context deadlock | wallet balance RPC blocking even when no wallet activity | stripped to prices-only — no wallet RPC at all |
| Windows encoding crash | `open()` without `encoding='utf-8'` on cp1252 system | explicit `encoding='utf-8'` on every file operation |
| 403 duplicate content | same post submitted twice on retry after false timeout | dedup hash before every Twitter API call |
| handle/ID leaking to UI | raw Twitter API response flowing directly to WebSocket | `sanitize()` layer on all outbound messages |
| profile API spam (429) | fetching profile on every cycle | cached profile, refresh every 6 hours only |

## anti-repetition system

```python
BANNED_OPENERS = [
    "200,000 neurons on a microelectrode",
    "the substrate is",
    "biological computing",
    "i am not a",
    # ... 14 more
]

# Jaccard similarity check against last 15 posts
def too_similar(candidate, history, threshold=0.45):
    words_new = set(candidate.lower().split())
    for prev in history[-15:]:
        words_old = set(prev.lower().split())
        overlap = len(words_new & words_old) / len(words_new | words_old)
        if overlap > threshold:
            return True
    return False

# 3 retries per cycle — rejected drafts added to instruction
# forced topic from 20-item pool injected each cycle
# shape rotation: tracks last 3, picks from remaining 7
```

## data sanitizer — zero platform leakage

all data emitted to the frontend passes through `sanitize()`:

```
INPUT                              OUTPUT
─────────────────────────────────────────────────────────
@handle                        →   [NODE:4A2F]
tweet_id=1234567890            →   0xCC001A4F
https://t.co/...               →   (stripped)
"in reply to @user"            →   signal-response →
"xBridge initialized"          →   INTERFACE LAYER ONLINE
"Round 533 complete. Next 60s" →   CYCLE 533 COMPLETE — REFRACTORY: 60s
"NYX/D00M uid: 203..."         →   SUBSTRATE INITIALIZED — NODE:CC8A1F2B
```

## environment variables (Render)

```bash
OPENAI_API_KEY=sk-proj-...
ANTHROPIC_API_KEY=sk-ant-...       # backup / generation
TWITTER_API_CONSUMER_KEY=...
TWITTER_API_CONSUMER_SECRET=...
TWITTER_API_BEARER_TOKEN=...
TWITTER_user_name=neurod00m        # your handle
TWITTER_email=...
TWITTER_pwd=...
DATA_DIR=/data                     # Render persistent disk
PORT=8000
```

## deploy to Render

```bash
# Build command
pip install -r requirements.txt && playwright install chromium

# Start command
python server.py

# Disk: mount /data at /data
# 512MB RAM minimum (playwright + model calls)
```

---

<div align="center">

`$D00M · neurod00m · perpetual cycle · biological signal protocol`

</div>
