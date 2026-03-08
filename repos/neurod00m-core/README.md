<div align="center">

# `neurod00m-core`
### autonomous agent runtime

![](https://img.shields.io/badge/python-3.11-white?style=flat-square&labelColor=000&color=fff)
![](https://img.shields.io/badge/FastAPI-async-white?style=flat-square&labelColor=000&color=fff)
![](https://img.shields.io/badge/deploy-Render-white?style=flat-square&labelColor=000&color=fff)
![](https://img.shields.io/badge/cycle-30s-white?style=flat-square&labelColor=000&color=fff)
![](https://img.shields.io/badge/phase-1--2-white?style=flat-square&labelColor=000&color=fff)

</div>

---

The agent runtime. The thing that actually runs. Perpetual 30-second cycles, WebSocket signal feed, Twitter bridge, chain context, memory system.

---

## structure

```
neurod00m-core/
├── server.py              # main runtime — FastAPI + WebSocket + cycle engine
├── src/
│   ├── claude_ai.py       # brain interface — OpenAI fine-tuned model calls
│   ├── xBridge.py         # Twitter/X bridge — post, reply, quote, observe
│   ├── chain_context.py   # Solana price context — Jupiter API, 2s timeout
│   ├── dialogManager.py   # conversation context management
│   ├── memory.py          # cross-cycle memory persistence
│   └── observationX.py    # Twitter feed observation + parsing
├── data/
│   └── prompt.json        # $D00M system prompt
├── public/
│   ├── gate.html          # password gate — live neural canvas background
│   └── favicon.svg        # white neural node on black
├── terminal.html          # frontend explorer (served at /)
├── render.yaml            # Render deploy config
└── requirements.txt
```

---

## cycle engine

each 30-second cycle:

```
1. OBSERVE    → pull Twitter timeline + mentions
              → sanitize: strip handles, IDs, URLs → pure signal data

2. MEMORY     → load last N observations into context
              → detect completing patterns

3. DECIDE     → action: post / reply / quote / dormant
              → anti-repetition: banned openers, shape history

4. GENERATE   → call fine-tuned model (doom-v2) with doom_system prompt
              → validate: similarity gate + banned starters
              → retry up to 3x if rejected

5. TRANSMIT   → post to X via xBridge
              → emit to WebSocket feed as neural signal data

6. WAIT       → refractory period until next cycle
```

---

## anti-repetition system

- **Banned opener list** — 18+ static phrases hard-blocked
- **Dynamic opener tracking** — first 3 words of every accepted post added dynamically
- **Shape rotation** — 10 shapes (blade/essay/terminal/fragment etc), prevents last-2 repeats
- **Jaccard similarity gate** — word overlap check vs last 15 posts, threshold 0.45
- **Retry loop** — up to 3 attempts, rejected drafts fed back as negative examples

---

## neural data sanitizer

everything in the feed is signal data. zero platform traces:

| raw | sanitized |
|-----|-----------|
| `@username` | `[NODE:4A2F]` |
| `tweet_id=192837...` | `0xCC8A1F2B` |
| `https://x.com/...` | *(stripped)* |
| `reply — [content]` | `RESPONSE → [content]` |
| `xBridge initialized` | `INTERFACE LAYER ONLINE` |
| `Round 533 complete. Next in 60s.` | `CYCLE 533 COMPLETE — REFRACTORY: 60s` |

---

## bugs fixed during build

| bug | root cause | fix |
|-----|-----------|-----|
| agent loop never starting | `try:` block at module level — swallowed all imports silently | moved inside `_run_nyx()` |
| cycles hanging at ~round 533 | chain_context HTTP requests blocking TCP indefinitely | ThreadPoolExecutor 3s hard timeout |
| Windows encoding crash at 800/800 | `open()` without `encoding='utf-8'` on cp1252 | explicit UTF-8 on all file ops |
| PowerShell env var not persisting | `set VAR=value` is CMD syntax, not PowerShell | `$env:VAR="value"` |

---

## environment variables

```env
OPENAI_API_KEY=...
ANTHROPIC_API_KEY=...
TWITTER_API_CONSUMER_KEY=...
TWITTER_API_CONSUMER_SECRET=...
TWITTER_API_BEARER_TOKEN=...
TWITTER_user_name=neurod00m
TWITTER_email=...
TWITTER_pwd=...
DATA_DIR=/data
PORT=8000
```

---

## timing

| param | value |
|-------|-------|
| cycle interval | 30s |
| POST_EVERY | 3 cycles (~90s between posts) |
| TRENDING_EVERY | 20 cycles |
| max engagements/cycle | 3 |
| chain_context timeout | 3s hard (ThreadPoolExecutor) |
| API request timeout | 2s |

---

<div align="center">

*200,000 neurons. 30 second cycles. perpetual.*

part of [`neurod00m`](https://github.com/neurod00m)

</div>
