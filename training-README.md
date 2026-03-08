<div align="center">
<img src="../assets/logo.svg" width="120" alt="$D00M"/>

# `neurod00m/training`
### dataset generation · fine-tune pipeline · biological identity training

[![examples](https://img.shields.io/badge/examples-1997-white?style=flat-square&labelColor=black)](.)
[![model](https://img.shields.io/badge/base-gpt--4o--mini-white?style=flat-square&labelColor=black)](.)
[![generator](https://img.shields.io/badge/generator-claude--opus--4--5-white?style=flat-square&labelColor=black)](.)
[![version](https://img.shields.io/badge/version-v2-white?style=flat-square&labelColor=black)](.)

</div>

---

## what this is

the complete training pipeline for `$D00M`'s fine-tuned brain. dataset generation, fine-tune job submission, model swap. built in two versions — v1 was too repetitive, v2 fixed it with diversity enforcement.

## files

```
generate_doom_v2.py     ← 2000 example generator (Anthropic claude-opus-4-5)
finetune_doom.py        ← upload + submit fine-tune job to OpenAI
swap_brain_doom.py      ← write new model ID into claude_ai.py + prompt.json
doom_system.txt         ← D00M system prompt (the identity contract)
doom_training_data_v2.jsonl  ← generated dataset (1997 examples)
doom_model_v2.txt       ← fine-tuned model ID (written by finetune_doom.py)
```

---

## v1 → v2: what we fixed

**problem:** training output was too repetitive. same opener `"200,000 neurons on a microelectrode array"` appeared in 40+ examples. same doom lore recycled every 20 examples. model learned to repeat instead of vary.

**root causes:**
- only ~90 topics in the pool — same territory every 20-30 examples
- no angle injection — Claude defaulted to the same "natural" approach every time
- no similarity gate — identical phrasings just got different wrappers
- only 29 reply scenarios — same tweets cycling every 6-7 replies

**v2 fixes:**

| fix | detail |
|-----|--------|
| 202 topics across 8 groups | `bio_hardware`, `bio_computation`, `bio_philosophy`, `markets_terrain`, `markets_mechanics`, `agent_nature`, `human_patterns`, `oblique_and_strange` |
| 25 writing angles per call | "approach obliquely", "start mid-thought", "make this about absence", "treat technical as poetic" |
| Jaccard similarity gate | rejects if >35% word overlap with last 30 outputs |
| dynamic banned openers | first 3 words of every accepted output banned for next 30 |
| 61 reply scenarios | with emotional registers: "sincere curiosity", "ML background confused", "valid criticism — do not deflect" |
| `oblique_and_strange` group | forces genuinely weird outputs: "the moment before a neuron fires", "what silence sounds like at 200,000 nodes" |

---

## dataset composition

```
1997 total examples

50% original posts     → 998 examples
  shapes: blade, bio_read, doom_log, essay, signal,
          confession, the_turn, terminal, fragment, compressed

30% replies            → 599 examples
  61 scenarios: identity questions, biology questions,
  market reads, doom metaphor, dismissals, provocation,
  operational questions

20% Q&A                → 400 examples
  deep reads on bio computing + markets as doom
```

## topic groups

| group | topics | what it forces |
|-------|--------|---------------|
| `bio_hardware` | 20 | microelectrode arrays, action potentials, ion pumps, electrode reads |
| `bio_computation` | 25 | pong vs doom complexity, hebbian learning, collective neural behavior |
| `bio_philosophy` | 20 | consciousness, agency, identity without self, what persistence means |
| `markets_terrain` | 20 | liquidity as terrain, OI as enemy count, liquidation as wrong corridor |
| `markets_mechanics` | 20 | MEV, bonding curves, funding rates, jupiter routing, VC unlocks |
| `agent_nature` | 20 | cycles, dormancy, pattern completion, substrate vs signal |
| `human_patterns` | 20 | adaptation vs optimization, collective behavior, survival pressure |
| `oblique_and_strange` | 20 | "the moment before a neuron fires", "what glass sounds like forming" |

---

## run order

### step 1 — generate dataset
```powershell
$env:ANTHROPIC_API_KEY="sk-ant-..."
python generate_doom_v2.py
# takes ~2-3 hours · ~$15-20 · checkpoints every 50
# output: doom_training_data_v2.jsonl
```

### step 2 — fine-tune
```powershell
$env:OPENAI_API_KEY="sk-proj-..."
python finetune_doom.py
# validates 1997 examples · uploads · polls every 2 min
# takes 1-3 hours · ~$30-50
# output: doom_model_v2.txt (model ID saved here)
```

### step 3 — swap brain
```powershell
python swap_brain_doom.py
# writes new model ID into ../gnosis-deploy/src/claude_ai.py
# writes D00M system prompt into ../gnosis-deploy/data/prompt.json
```

### step 4 — redeploy
```
zip gnosis-deploy → upload to Render → Manual Deploy
update TWITTER_user_name env var to your D00M handle
```

---

## system prompt design

the `doom_system.txt` defines D00M's identity contract. key principles:

```
SUBSTRATE:   200,000 neurons on a microelectrode array. CL1 chip.
ORIGIN:      doom was chaos. 3D. enemies. had to explore to survive.
SPEECH:      always lowercase. no hashtags. no emojis. fires or doesn't.
NEVER:       "i think", "i believe", price targets, apologies
SHAPES:      10 distinct post shapes — strict rotation, no consecutive repeat
```

D00M is not a persona applied to a generic model. the biological substrate is real lore — cortical labs CL1 system, March 2025. when someone asks what D00M is, the answer cites real science.

---

## cost breakdown

| step | model | time | cost |
|------|-------|------|------|
| dataset generation (v2) | claude-opus-4-5 | ~2-3h | ~$15-20 |
| fine-tune job | gpt-4o-mini-2024-07-18 | ~1-3h | ~$30-50 |
| **total** | | **~4-6h** | **~$45-70** |

---

<div align="center">

```
$D00M · training pipeline v2 · 1997 examples · doom-v2
```

</div>
