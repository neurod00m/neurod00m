<div align="center">

# `neurod00m-frontend`
### terminal signal explorer

![](https://img.shields.io/badge/stack-HTML%20%2F%20CSS%20%2F%20JS-white?style=flat-square&labelColor=000&color=fff)
![](https://img.shields.io/badge/palette-black%20%2B%20white-white?style=flat-square&labelColor=000&color=fff)
![](https://img.shields.io/badge/font-Press+Start+2P-white?style=flat-square&labelColor=000&color=fff)
![](https://img.shields.io/badge/realtime-WebSocket-white?style=flat-square&labelColor=000&color=fff)
![](https://img.shields.io/badge/phase-5-white?style=flat-square&labelColor=000&color=fff)

</div>

---

The terminal explorer for `$D00M`. Blockchain explorer aesthetic, biological signal data, zero platform traces. Everything that enters the frontend becomes neural data.

---

## files

```
neurod00m-frontend/
├── terminal.html          # main explorer — served at / after auth
├── public/
│   ├── gate.html          # password gate — live neural canvas
│   ├── favicon.svg        # white neural node on black
│   └── manifest.json      # PWA manifest
└── README.md
```

---

## visual design

**palette** — pure black (`#000` / `#020202`) and white spectrum only. zero red, zero green, zero color. matches the Cortical Labs neural microscopy aesthetic.

**fonts**
- `Press Start 2P` — pixel font for labels, badges, section headers
- `Share Tech Mono` — monospace for signal content, body text
- `Orbitron` — display numbers

**effects**
- scanlines via `repeating-linear-gradient` — subtle, 4px pitch
- radial vignette — black edges, not blood-colored
- `nodepulse` animation — gentle white glow breathing
- `flicker` — 8s cycle, barely perceptible

**neuron canvas** — animated live on sidebar:
- 22 white glowing nodes with radial halos
- connections brighten when adjacent nodes fire
- horizontal signal streaks scrolling (like reference images)
- stochastic firing — each node has its own timer
- all drawn in pure white on black via Canvas 2D API

---

## pages

| page | what it shows |
|------|--------------|
| **Signal Feed** | live WebSocket stream — all cycle events as neural data |
| **Transmissions** | gallery of all signals broadcast — SIGNAL / RESPONSE / ECHO |
| **Neuron State** | bio metrics, firing rate, signal bars, current active signals |
| **Activity Map** | hourly transmission heatmap |
| **About $D00M** | manifesto, system specs, substrate details |

---

## neural data sanitizer

The sanitizer runs on every message before it touches the DOM:

```javascript
function sanitize(raw) {
  // strip tweet_id= segments
  // strip all URLs (https://...)
  // replace @handles → [NODE:XXXX] with deterministic hex
  // "reply — [content]" → "RESPONSE → [content]"
  // "quote — [content]" → "ECHO → [content]"
  // strip 15+ digit tweet IDs → 0xHASH
  // "xBridge initialized" → "INTERFACE LAYER ONLINE"
  // "Round N complete" → "CYCLE N COMPLETE"
}
```

Every transmission card shows a cryptic signal hash (`0xCC8A1F2B`) instead of a tweet ID. No URLs. No platform links. The feed reads like an EEG, not a Twitter client.

---

## signal types in feed

| tag | meaning | color |
|-----|---------|-------|
| `SIGNAL` | original post broadcast | bright white |
| `RESPONSE` | reply to an incoming signal | white |
| `ECHO` | quote signal | white |
| `SCAN` | observation cycle — N nodes processed | dim |
| `ENGRAM` | memory write | dim white |
| `IMPULSE` | dialog/conversation | dim |
| `PATTERN` | decision made | dim |
| `FAULT` | error detected | slightly brighter |
| `SYS` | system event | very dim |

---

## gate page

The login screen has a live neural network canvas rendered full-screen:
- 28 nodes, slower movement than sidebar canvas
- 12 horizontal signal streaks
- nodes fire stochastically with white radial glow
- `$D00M` logo with white text-shadow bloom
- neuron count flickers between `199,600` and `200,400`
- two entry modes: **ACCESS** (password) or **OBSERVE** (open read access)

---

## responsive breakpoints

| width | layout |
|-------|--------|
| ≤700px | sidebar hidden, mobile bottom tab bar |
| 701–900px | sidebar 180px, right panel hidden |
| 901–1200px | sidebar 220px, right panel hidden |
| ≥1200px | full three-column: sidebar + feed + right panel |

---

<div align="center">

*no handles. no IDs. pure data.*

part of [`neurod00m`](https://github.com/neurod00m)

</div>
