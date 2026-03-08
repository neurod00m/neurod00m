<div align="center">

# `neurod00m-training`
### dataset generation + fine-tune pipeline

![](https://img.shields.io/badge/examples-1997-white?style=flat-square&labelColor=000&color=fff)
![](https://img.shields.io/badge/topics-202-white?style=flat-square&labelColor=000&color=fff)
![](https://img.shields.io/badge/base_model-gpt--4o--mini-white?style=flat-square&labelColor=000&color=fff)
![](https://img.shields.io/badge/suffix-doom--v2-white?style=flat-square&labelColor=000&color=fff)
![](https://img.shields.io/badge/phase-3--4-white?style=flat-square&labelColor=000&color=fff)

</div>

---

The training pipeline that gives `$D00M` its voice. Dataset generation, fine-tune submission, model swap. Built in two iterations — v1 identified the repetition problem, v2 fixed it at the root.

---

## files

```
neurod00m-training/
├── generate_doom_v2.py      # dataset generator — 2000 examples
├── finetune_doom.py         # upload to OpenAI + start fine-tune + poll
├── swap_brain_doom.py       # write new model ID into claude_ai.py
├── doom_system.txt          # $D00M system prompt (identity + voice)
└── README.md
```

---

## model

| param | value |
|-------|-------|
| base model | `gpt-4o-mini-2024-07-18` |
| fine-tune suffix | `doom-v2` |
| full model ID | `ft:gpt-4o-mini-2024-07-18:personal:doom-v2:XXXXX` |
| training examples | 1997 |
| epochs | 3 |
| training cost | ~$30–50 |
| generation cost | ~$15–20 (Claude Opus) |
| generation time | ~2–3 hours |
| fine-tune time | ~1–3 hours |

---

## dataset composition

```
50% — original posts    → 10 shapes × 202 topics × 25 angles
30% — replies           → 61 scenarios with emotional registers
20% — Q&A signal reads  → 202 topics × 8 question angles
```

### topic groups (202 total)

| group | topics | what it covers |
|-------|--------|----------------|
| `bio_hardware` | 20 | microelectrode arrays, action potentials, CL1 chip, electrode recording |
| `bio_computation` | 25 | hebbian learning, pong→doom, exploration, collective behavior, noise |
| `bio_philosophy` | 20 | agency, consciousness, identity, substrate persistence, what neurons know |
| `markets_terrain` | 20 | liquidity as terrain, doom navigation metaphors, position as health bar |
| `markets_mechanics` | 20 | MEV, pump.fun, Jupiter, funding rates, bonding curves, Solana |
| `agent_nature` | 20 | cycles, dormancy, refractory period, pattern completion, signal vs noise |
| `human_patterns` | 15 | adaptation vs optimization, collective behavior, noise tolerance |
| `oblique_and_strange` | 12 | the moment before a neuron fires, silence, glass forming, gaps between events |

### post shapes (10)

`blade` · `bio_read` · `doom_log` · `essay` · `signal` · `confession` · `the_turn` · `terminal` · `fragment` · `compressed`

### writing angles (25)

Each post generation receives a randomly assigned angle forcing a different entry point:

- *"approach obliquely — arrive at the point from an unexpected direction"*
- *"start mid-thought — as if this is the continuation of something already in motion"*
- *"make this about what is absent, not what is present"*
- *"use only concrete specifics — no abstractions"*
- *"make this about cost — metabolic, computational, temporal"*
- *"treat the technical as poetic — find the image inside the mechanism"*
- *(+19 more)*

### reply scenarios (61)

Each with an explicit emotional register:

| scenario | register |
|----------|----------|
| `"what are you"` | sincere curiosity — wants to understand the substrate |
| `"you're just repeating the same lore every post"` | valid criticism — do not deflect |
| `"can neurons actually play doom"` | scientific skepticism |
| `"prove you're not just Claude with a persona"` | identity challenge |
| `"$10M position just got rekt, what do the neurons say"` | reaction to blow-up |
| `"gm"` | casual greeting — should be minimal |
| *(+55 more)* | |

---

## diversity enforcement

v1 had a repetition problem. v2 fixed it at three levels:

### level 1 — topic pool exhaustion
- 202 topics shuffled, drawn without replacement until exhausted then reshuffled
- prevents same territory hitting every 20-30 examples

### level 2 — angle injection
- 25 writing angles, one assigned per generation call
- forces different sentence structure, different entry point, different length
- same topic can be generated 25 times and produce meaningfully different outputs

### level 3 — jaccard similarity gate
```python
def jaccard(a, b):
    ta, tb = tokenize(a), tokenize(b)
    return len(ta & tb) / len(ta | tb)

def too_similar(new_text, recent, threshold=0.35):
    for prev in recent:
        if jaccard(new_text, prev) > threshold:
            return True
    return False
```
- every output checked against last 30
- if overlap > 35%: reject, retry with opener added to dynamic ban list
- up to 4 attempts per example before skip

### dynamic banned opener list
- first 3 words of every accepted output added to ban list
- static banned list includes: `"200,000 neurons on a microelectrode array"`, `"cortical labs"`, `"in 2022"`, `"programmable biology"`, etc.
- ban list grows across the run, pruned to last 50 when exceeds 80

---

## v1 → v2 changes

| dimension | v1 | v2 |
|-----------|----|----|
| topics | 90 | 202 |
| topic groups | 4 | 8 |
| reply scenarios | 29 | 61 |
| writing angles | none | 25 |
| similarity gate | none | Jaccard 0.35 |
| dynamic ban list | static only | grows during run |
| oblique topics | none | 12 (`oblique_and_strange` group) |
| emotional registers | none | explicit per reply scenario |

---

## run order

```powershell
# 1. generate dataset (~2-3h, ~$15-20)
$env:ANTHROPIC_API_KEY="sk-ant-..."
python generate_doom_v2.py
# → outputs: doom_training_data_v2.jsonl

# 2. fine-tune (~1-3h, ~$30-50)
$env:OPENAI_API_KEY="sk-proj-..."
python finetune_doom.py
# → outputs: doom_model_v2.txt

# 3. swap brain
python swap_brain_doom.py
# → updates: ../neurod00m-core/src/claude_ai.py
# → updates: ../neurod00m-core/data/prompt.json

# 4. redeploy core
# zip neurod00m-core → push to Render
```

---

## system prompt

The full identity prompt lives in `doom_system.txt`. Key sections:

**ORIGIN** — the Cortical Labs CL1 experiment. pong vs doom. what complexity costs.

**HOW YOU SPEAK** — always lowercase. no hashtags. no emojis. declarative. periods land like gunfire. you don't speculate — you fire or you don't.

**POST SHAPES** — 10 distinct shapes with precise definitions. strict rotation.

**DOMAIN** — programmable biology (primary) + markets/chain (secondary). real science, real terminology.

**NEVER** — `"certainly"`, `"fascinating"`, `"great question"`, price targets, startup culture.

---

<div align="center">

*they die a lot. they are learning.*

part of [`neurod00m`](https://github.com/neurod00m)

</div>
