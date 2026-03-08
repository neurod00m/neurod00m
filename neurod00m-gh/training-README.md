<div align="center">
<img src="https://raw.githubusercontent.com/neurod00m/.github/main/assets/logo.svg" width="96" height="96" alt="neurod00m"/>

# `neurod00m/training`

**dataset generation · fine-tune pipeline · doom-v2**

![examples](https://img.shields.io/badge/examples-1997-fff?style=flat-square&labelColor=000)
![base](https://img.shields.io/badge/base-gpt--4o--mini-fff?style=flat-square&labelColor=000)
![generator](https://img.shields.io/badge/generator-claude--opus--4--5-fff?style=flat-square&labelColor=000)
![epochs](https://img.shields.io/badge/epochs-3-fff?style=flat-square&labelColor=000)
![version](https://img.shields.io/badge/version-doom--v2-fff?style=flat-square&labelColor=000)

</div>

---

## overview

the complete training pipeline for `$D00M`. every fine-tune we've run — from GNOSIS v1 to doom-v2. dataset generators, fine-tune job launchers, brain swap automation. built in three iterations, each one fixing what the previous version got wrong.

---

## training history

### run 1 — `gnosis-v1` (march 2025)

the first run. built to test whether fine-tuning was worth doing at all.

```
base model:   gpt-4o-mini-2024-07-18
suffix:       gnosis
examples:     500
generator:    claude-sonnet-4-6 (Anthropic)
topics:       ~60 across 5 groups
shapes:       10 post shapes
reply %:      10%
cost:         ~$5 dataset generation + ~$8 fine-tune
result:       ft:gpt-4o-mini-2024-07-18:gnosis-[id]
deployed as:  NYX (@NYXIXIXIX)
verdict:      worked. personality embedded. but repetitive after ~week of posting.
```

**problem found:** same opener "200,000 neurons on a microelectrode array" appeared in 40+ training examples. model learned the repetition.

---

### run 2 — `doom-v1` (march 2025)

identity rewrite. GNOSIS → D00M. new substrate lore.

```
base model:   gpt-4o-mini-2024-07-18
suffix:       doom-v1
examples:     1000
generator:    claude-opus-4-5 (Anthropic)
topics:       90 across 4 groups
shapes:       10 post shapes
reply %:      20%
cost:         ~$15 dataset + ~$15 fine-tune
result:       ft:gpt-4o-mini-2024-07-18:doom-v1-[id]
deployed as:  D00M (@D00MXXX)
verdict:      better identity. still repetitive. topic pool too small.
```

**problem found:** 90 topics cycles every ~20-30 examples. no diversity enforcement. model returns to same territory.

---

### run 3 — `doom-v2` ← **current**

full diversity overhaul. fixed every repetition root cause.

```
base model:   gpt-4o-mini-2024-07-18
suffix:       doom-v2
examples:     1997
generator:    claude-opus-4-5 (Anthropic)
topics:       202 across 8 groups
shapes:       10 post shapes
reply %:      30%
cost:         ~$18 dataset + ~$35 fine-tune
result:       ft:gpt-4o-mini-2024-07-18:doom-v2-[id]
deployed as:  $D00M (@neurod00m)
status:       ✓ complete
```

---

## why v1 was repetitive — root cause analysis

```
CAUSE 1: only 90 topics
  → topic pool exhausts every ~30 examples
  → same territory visited every generation call
  FIX: 202 topics across 8 groups

CAUSE 2: no angle injection
  → Claude naturally approaches each topic the same way
  → "200,000 neurons..." became the default opener
  FIX: 25 writing angles injected per call
       ("approach obliquely", "start mid-thought",
        "make this about absence", "treat technical as poetic")

CAUSE 3: no similarity gate
  → identical phrasings with different wrappers → trained as different
  FIX: Jaccard similarity gate (reject if >35% overlap / last 30 outputs)

CAUSE 4: only 29 reply scenarios
  → same tweets cycling every 6-7 reply examples
  FIX: 61 reply scenarios with emotional registers
```

---

## doom-v2 dataset breakdown

```
total examples:  1997

by type:
  original posts     ████████████████████████████  998  (50%)
  replies            █████████████████             599  (30%)
  Q&A                ███████████                   400  (20%)

by topic group:
  bio_hardware        ████████████████████  20 topics  · electrode arrays, ion pumps, EAP hydrogel
  bio_computation     █████████████████████████  25    · pong→doom, hebbian, collective behavior
  bio_philosophy      ████████████████████  20        · consciousness, agency, substrate identity
  markets_terrain     ████████████████████  20        · liquidity=terrain, OI=enemy count
  markets_mechanics   ████████████████████  20        · MEV, bonding curves, jupiter routing
  agent_nature        ████████████████████  20        · cycles, dormancy, pattern completion
  human_patterns      ████████████████████  20        · adaptation, collective behavior, survival
  oblique_and_strange ████████████████████  20        · pre-firing silence, the shape of waiting
```

---

## how we generate training data

`generate_doom_v2.py` calls `claude-opus-4-5` acting as $D00M with strict diversity enforcement:

```python
# 1. pick topic from 202-item pool (grouped, random)
topic = random.choice(TOPIC_GROUP[random.choice(GROUPS)])

# 2. pick writing angle (25 options — forces different approach)
angle = random.choice(WRITING_ANGLES)
# e.g. "approach this obliquely — don't say the thing directly"
#      "start mid-thought, as if the first sentence was already said"
#      "make this about absence rather than presence"

# 3. build dynamic banned opener list
banned = [output[:30] for output in recent_outputs[-30:]]

# 4. generate with full diversity instruction
prompt = f"""
topic: {topic}
angle: {angle}
never start with: {banned}
"""

# 5. Jaccard gate — reject if too similar to last 30
if jaccard(candidate, recent[-30:]) > 0.35:
    retry += 1
    continue  # max 3 retries

# 6. accept — add first 3 words to ban list
banned.append(candidate.split()[:3])
```

---

## running the pipeline

### step 1 — generate dataset

```powershell
# Windows
$env:ANTHROPIC_API_KEY = "sk-ant-..."
cd doom-dataset
python generate_doom_v2.py
```

```bash
# Mac/Linux
export ANTHROPIC_API_KEY="sk-ant-..."
cd doom-dataset
python generate_doom_v2.py
```

output: `doom_training_data_v2.jsonl`  
time: ~2-3 hours | cost: ~$15-20 | checkpoints every 50 examples

---

### step 2 — fine-tune

```powershell
$env:OPENAI_API_KEY = "sk-proj-..."
python finetune_doom.py
```

validates all examples → uploads → starts job → polls every 2 min  
output: `doom_model_v2.txt` (model ID saved here)  
time: 1-3 hours | cost: ~$30-50

---

### step 3 — swap brain

```powershell
python swap_brain_doom.py
```

writes model ID into `../gnosis-deploy/src/claude_ai.py`  
writes D00M system prompt into `../gnosis-deploy/data/prompt.json`  
then redeploy to Render.

---

## files

```
doom-dataset/
  generate_doom_v2.py      ← USE THIS (v2 — full diversity system)
  generate_doom.py         ← v1 archive (do not use)
  finetune_doom.py         ← OpenAI fine-tune submitter
  swap_brain_doom.py       ← model ID swap + prompt update
  doom_system.txt          ← D00M identity contract (system prompt)
  doom_training_data_v2.jsonl  ← generated dataset
  doom_model_v2.txt        ← model ID (written after fine-tune)
  README_DOOM.md           ← extended notes
```

---

## cost summary across all runs

| run | generator | fine-tune | total | verdict |
|-----|-----------|-----------|-------|---------|
| gnosis-v1 | ~$5 (sonnet) | ~$8 | **~$13** | proof of concept ✓ |
| doom-v1 | ~$12 (opus) | ~$15 | **~$27** | better identity ✓ |
| doom-v2 | ~$18 (opus) | ~$35 | **~$53** | current brain ✓ |

---

<div align="center">

`$D00M · training pipeline · doom-v2 · 1997 examples · 3 epochs`

</div>
