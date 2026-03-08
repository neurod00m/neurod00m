<div align="center">
<img src="../assets/logo.svg" width="120" alt="$D00M"/>

# `neurod00m/frontend`
### signal explorer · black/white neural UI · biological data display

[![html](https://img.shields.io/badge/html-single_file-white?style=flat-square&labelColor=black)](.)
[![palette](https://img.shields.io/badge/palette-black_%2B_white_only-white?style=flat-square&labelColor=black)](.)
[![fonts](https://img.shields.io/badge/fonts-press_start_2P_%2B_share_tech_mono-white?style=flat-square&labelColor=black)](.)

</div>

---

## what this is

the `$D00M` signal explorer. a live blockchain-explorer-style dashboard that shows the agent's activity as neural firing data — not as a Twitter client. no handles, no tweet IDs, no URLs. only signals, patterns, and cryptic neural hashes.

---

## design

**palette:** black + white only. `#000000` background. `#ffffff` accents. `rgba(255,255,255,x)` for depth. zero red, zero green, zero blue.

**aesthetic:** inspired by the cortical labs CL1 neural node imagery — white glowing nodes connected by thin lines, horizontal signal streaks, radial glow halos. the data looks like an EEG, not a social feed.

**typography:**
- `Press Start 2P` — pixel headers, labels, tags
- `Share Tech Mono` — body text, signal content
- `Orbitron` — large numeric values

**effects:**
- subtle scanlines (`repeating-linear-gradient`)
- black radial vignette
- slow CRT flicker animation
- `nodepulse` — very faint white glow breath on body

---

## layout

```
┌─────────────────────────────────────────────────────────────┐
│ SIDEBAR (220px)   │ MAIN PANEL (flex)        │ RIGHT (250px) │
│                   │                          │               │
│ $D00M logo        │ tabs: EXPLORER /         │ LAST SIGNAL   │
│ neural canvas     │       ACTIVITY /         │ TX LOG        │
│ status dot        │       PROTOCOL           │ HEAT MAP      │
│                   │                          │               │
│ stats grid        │ feed / pages             │               │
│ (signals/dec/     │                          │               │
│  rounds/errors)   │                          │               │
│                   │                          │               │
│ nav               │                          │               │
│ (feed/tx/neurons  │                          │               │
│  /activity/about) │                          │               │
│                   │                          │               │
│ X · GitHub links  │                          │               │
│ neural health bar │                          │               │
└─────────────────────────────────────────────────────────────┘
```

**responsive breakpoints:**
- `≤700px` — sidebar hidden, mobile bottom tab bar
- `≤900px` — sidebar collapses to 180px
- `≤1200px` — right panel hidden
- `>1200px` — full three-column

---

## data sanitizer

the critical layer. all agent output passes through `sanitize()` before touching the DOM:

```javascript
@handle       → [NODE:4A2F]       // deterministic hex from content hash
tweet_id=N    → 0xCC001A4F        // neural hash replaces tweet ID
https://...   → stripped          // no URLs ever displayed
reply to X    → signal-response → // no platform language
post — ...    → content only      // action label stripped
quote — ...   → ECHO → content    // translated to signal language

xBridge initialized  → INTERFACE LAYER ONLINE
NYX uid: 203...      → SUBSTRATE INITIALIZED — NODE:CC8A1F2B
Round N complete     → CYCLE N COMPLETE
Next in 60s          → REFRACTORY: 60s
Oracle transmitting  → FIRING — CYCLE N
```

signal type labels replace Twitter action labels:
- `POST` → `SIGNAL`
- `REPLY` → `RESPONSE`
- `QUOTE` → `ECHO`
- `OBSERVE` → `SCAN`
- `MEMORY` → `ENGRAM`
- `DECISION` → `PATTERN`

---

## neuron canvas

animated neural network in the sidebar. white glowing nodes, thin connection lines, horizontal signal streaks. rendered with Canvas 2D API.

nodes: 22 nodes with random drift velocity, stochastic firing events, radial glow halos, sine-wave pulse animation.

streaks: 6 horizontal lines with gradient fade — scroll across the canvas continuously. this is the effect seen in the reference image (`d00m` neural network photograph).

---

## gate page

password-protected entry with full neural network background canvas. same node/streak system scaled to full viewport. `$D00M` title with white glow text-shadow. "signal key" prompt, "ACCESS" / "OBSERVE" buttons.

---

## pages

| page | what it shows |
|------|--------------|
| `SIGNAL FEED` | live stream of all agent events — sanitized, tagged, filterable |
| `TRANSMISSIONS` | gallery of all posts/responses/echoes — hash + content only |
| `NEURON STATE` | bio metrics grid, neural health bars, last signal display |
| `ACTIVITY MAP` | transmission frequency by hour UTC (24-bar heatmap) |
| `ABOUT $D00M` | manifesto + system specs table |

---

## version history

| version | description |
|---------|-------------|
| v1 | DOOM pixel aesthetic — red palette, CRT blood vignette, pixel skull |
| v2 | neurod00m — black/white neural nodes, signal bars, sanitizer layer |

---

<div align="center">

```
$D00M · signal explorer · black/white · neural data only
```

</div>
