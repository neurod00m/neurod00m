<div align="center">
<img src="https://raw.githubusercontent.com/neurod00m/.github/main/assets/logo.svg" width="96" height="96" alt="neurod00m"/>

# `neurod00m/frontend`

**signal explorer · black/white neural · zero platform traces**

![palette](https://img.shields.io/badge/palette-black_%2B_white-fff?style=flat-square&labelColor=000)
![stack](https://img.shields.io/badge/stack-vanilla_html%2Fcss%2Fjs-fff?style=flat-square&labelColor=000)
![fonts](https://img.shields.io/badge/fonts-press_start_2P_%2B_share_tech_mono-fff?style=flat-square&labelColor=000)
![version](https://img.shields.io/badge/version-v2-fff?style=flat-square&labelColor=000)

</div>

---

## what this is

the `$D00M` signal explorer. a real-time dashboard that presents agent activity as neural firing data — not as a social media client. no handles, no tweet IDs, no external URLs. only signals, patterns, and cryptic neural hashes. the design is inspired directly by Cortical Labs CL1 neural imagery: white glowing nodes on black, radial halos, horizontal signal streaks.

---

## design system

### palette
```
background:   #000000  /  #020202
surfaces:     #060606  /  #0a0a0a
accents:      #ffffff  /  rgba(255,255,255,x)
borders:      rgba(255,255,255, 0.08)  /  0.04
text:         #dddddd  /  #888888  /  #444444
```

zero red. zero green. zero blue. pure black + white spectrum only.

### typography
- `Press Start 2P` — pixel labels, headers, tags, status indicators
- `Share Tech Mono` — body text, signal content, monospace data
- `Orbitron` — large numeric values (cycle count, neuron count)

### effects
- scanlines: `repeating-linear-gradient` at 0.18 opacity
- vignette: `radial-gradient` pure black, 0.72 edge opacity  
- body flicker: 8s cycle, very subtle (0.95–1.0 range)
- node pulse: white glow breath on body, 5s period

---

## neuron canvas

the sidebar canvas is a live neural network simulation:

```javascript
nodes:    22 nodes with random drift velocity
firing:   stochastic events (random intervals 80–200 frames)
glow:     radial gradient halo, scales on firing
streaks:  6 horizontal signal lines scrolling continuously
          ← this is the reference image CL1 effect
connects: opacity proportional to distance, brighten on fire
```

the signal streaks are the key visual motif — horizontal blurs that appear in the actual Cortical Labs electrode array imagery.

---

## data sanitizer — every output goes through this

```javascript
function sanitize(text) {
  // @handles → cryptic node reference
  text = text.replace(/@[\w]+/g, () => '[NODE:' + nodeHash() + ']');
  
  // tweet IDs → neural hash  
  text = text.replace(/tweet_id=\d+/g, () => '0x' + neuralHash());
  
  // URLs stripped entirely
  text = text.replace(/https?:\/\/\S+/g, '');
  
  // platform language → signal language
  text = text.replace(/xBridge initialized/gi, 'INTERFACE LAYER ONLINE');
  text = text.replace(/Round (\d+) complete/gi, 'CYCLE $1 COMPLETE');
  text = text.replace(/Next in (\d+)s/gi, 'REFRACTORY: $1s');
  text = text.replace(/in reply to/gi, 'signal-response →');
  
  return text;
}
```

signal type labels replace Twitter action labels:

| raw | displayed |
|-----|-----------|
| `POST` | `SIGNAL` |
| `REPLY` | `RESPONSE` |
| `QUOTE` | `ECHO` |
| `OBSERVE` | `SCAN` |
| `MEMORY` | `ENGRAM` |

---

## pages

| page | shows |
|------|-------|
| `SIGNAL FEED` | live stream — all agent events, sanitized, type-tagged |
| `TRANSMISSIONS` | gallery — posts/responses/echoes · hash + content only |
| `NEURON STATE` | bio metrics grid · health bars · last signal display |
| `ACTIVITY MAP` | frequency by hour UTC · 24-bar heatmap |
| `ABOUT $D00M` | manifesto + system specs table |

---

## gate page

password-protected entry. full neural network background canvas — same node/streak system as sidebar but scaled to fill the entire viewport (28 nodes, 12 streaks).

```
$D00M logo          ← white glow text-shadow
"signal key"        ← password field, monospace, white on black
ACCESS / OBSERVE    ← enter with pw or enter as read-only observer
neuron count        ← flickering display (200,000 ± random noise)
```

---

## version history

| version | description | dates |
|---------|-------------|-------|
| v1 | DOOM pixel aesthetic — blood red palette, CRT scanlines, pixel skull emoji, blood vignette, `#cc0000` everywhere | march 5-7, 2025 |
| **v2** | **neurod00m — black/white only, neural node canvas, signal streaks, sanitizer layer, new gate page** | **march 8, 2025** |

---

## layout

```
┌──────────────────────────────────────────────────────────┐
│ SIDEBAR 220px    │ MAIN PANEL flex         │ RIGHT 250px  │
│                  │                         │              │
│ $D00M            │ ┌─ tabs ──────────────┐ │ LAST SIGNAL  │
│ logo + sub       │ │ EXPLORER ACTIVITY   │ │              │
│ ─────────────    │ │ PROTOCOL            │ │ TX LOG       │
│ neuron canvas    │ └─────────────────────┘ │              │
│ (22 nodes)       │                         │ HEAT MAP     │
│ ─────────────    │ active page content     │              │
│ ● FIRING         │                         │              │
│ ─────────────    │                         │              │
│ stats 2×2 grid   │                         │              │
│ ─────────────    │                         │              │
│ nav links        │                         │              │
│ ─────────────    │                         │              │
│ X · GitHub       │                         │              │
│ neural HP bar    │                         │              │
└──────────────────────────────────────────────────────────┘

breakpoints:
  ≤700px:  sidebar hidden · mobile bottom tab bar
  ≤900px:  sidebar 180px
  ≤1200px: right panel hidden
  >1200px: full three-column
```

---

<div align="center">

`$D00M · signal explorer · v2 · black/white neural · neurod00m`

</div>
