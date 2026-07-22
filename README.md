# edit-engine

**An editing engine you train yourself.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-blue)](https://agentskills.io)
[![Version](https://img.shields.io/badge/version-0.1.0-orange)](CHANGELOG.md)
[![Works on](https://img.shields.io/badge/works%20on-Claude%20Code%20·%20Cursor%20·%20Codex%20·%20Antigravity%20·%20Gemini%20CLI-8A2BE2)](#install)

Give your AI coding agent reference videos in any editing style you love. It watches them **frame by frame** — every cut, transition, graphic pop, grade shift — and builds a **private style vault** on your machine. Then hand it a script or raw footage and ask for the edit *in that style*: it returns the complete **edit blueprint** — timeline, cut list, graphics briefs, captions, sound design — ready to execute in Premiere, After Effects, CapCut, DaVinci Resolve, or anything else.

```
┌────────────────────────────  THE LOOP  ────────────────────────────┐
│                                                                    │
│   TRAIN                          EDIT                              │
│   "learn this style"             "edit this in <my-style>"         │
│   + reference videos             + script or raw footage           │
│        │                              │                            │
│        ▼                              ▼                            │
│   agent watches                  agent loads your vault,           │
│   frame by frame,                designs the edit in YOUR          │
│   files what it learns           trained style                     │
│        │                              │                            │
│        ▼                              ▼                            │
│   📁 your private                📄 full edit blueprint             │
│      style vault                    (execute it in any NLE)        │
│                                                                    │
│   more references → sharper vault → better blueprints              │
└────────────────────────────────────────────────────────────────────┘
```

The repo ships the engine — **empty**. Your styles, your references, your training, your machine. Nobody sees what you feed it.

---

## Table of contents

- [Why](#why)
- [How it works](#how-it-works)
- [Install](#install)
- [Quickstart](#quickstart)
- [Usage in depth](#usage-in-depth)
- [The vault — your trained model](#the-vault--your-trained-model)
- [Design principles](#design-principles)
- [What it doesn't do](#what-it-doesnt-do)
- [Documentation](#documentation)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Credits & license](#credits--license)

---

## Why

Every editor trains the same way: rewatch the videos you admire, scrub frame by frame, reverse-engineer the cuts, and internalize the style until you can reproduce it. It works — and it takes years.

AI agents can already *watch* videos. What they couldn't do is **remember and compound** what they saw. Ask an agent to "edit like Vox" and you get generic vibes from its training data — not the actual conventions of the actual videos *you* consider the standard.

**edit-engine closes that loop.** Your agent studies the exact references you choose, writes down what it learns with timestamp evidence, and gets measurably better with every video you feed it. The result is not a prompt — it's a **trained editing model in markdown**, owned by you, readable by you, correctable by you.

## How it works

The engine is two [Agent Skills](https://agentskills.io) sharing one vault:

### 1 · `train-style` — the learning half

```
reference video ──▶ watch skill ──▶ frames + timestamped transcript
                                          │
                                          ▼
                              analysis along 6 dimensions
                    hooks/structure · pacing/cuts · transitions
                    typography/graphics · color/grade · sound design
                                          │
                                          ▼
                          style vault (markdown + wikilinks)
                     every claim pinned to  (video @ MM:SS)
```

- The agent uses a video-watching skill (see [Install](#install)) to extract **scene-change frames** and a **timestamped transcript**, then reads every frame like an editor studying film.
- Observations are filed into per-dimension pages with hard evidence: not "cuts feel fast" but *"avg shot length ≈ 1.2s in explainer sections, cuts land on stressed syllables (video-a @ 02:14, 03:41)"*.
- **Compounding:** the second reference *updates* the same pages — claims repeated across sources get marked confirmed, numbers get averaged, and where the style evolved between videos the contradiction is **flagged, not overwritten**.
- A **signature moves** list captures the 3–7 habits that make the style recognizable — the things you'd copy first.

### 2 · `edit-blueprint` — the output half

```
script or footage + style name
        │
        ▼
load ENTIRE style folder  ──  profile + all 6 dimension pages
        │                     (the vault IS the model)
        ▼
design the edit, decision by decision
        │
        ▼
📄 blueprint  ──  timeline · cut list · graphics briefs ·
                  b-roll · captions · grade · sound design
                  every decision cites its vault page
```

- Script in → beats are broken down, cut points marked **on the exact word**.
- Footage in → the agent watches it, logs usable takes and b-roll with timestamps, and maps material to structure.
- Every non-obvious decision cites the vault page it came from (`[[my-style/pacing-cuts]]`), so you can trace *why* — and retrain the page if you disagree.
- Blueprints are saved to your vault, versioned by date, and refined in place ("tighter hook", "re-cut section 2 faster").
- **The engine learns your taste:** when a correction reveals a preference ("I never want zoom transitions"), the agent offers to file it into the vault permanently.

## Install

**Requirements:** an Agent Skills-compatible AI coding agent, plus a video-watching skill (the engine's eyes).

```bash
# 1. The engine
npx skills add sagarmohansingh02-cloud/edit-engine -g

# 2. The eyes — lets your agent actually watch video
npx skills add sagarmohansingh02-cloud/claude-video -g
```

`-g` installs globally for your user across all projects; drop it to scope per-project.

| Host | Status |
|------|--------|
| Claude Code | ✅ (also: `/plugin marketplace add sagarmohansingh02-cloud/claude-video` for the watch companion) |
| Cursor | ✅ |
| Codex | ✅ |
| Antigravity | ✅ |
| Gemini CLI | ✅ |
| GitHub Copilot | ✅ |
| 50+ other Agent Skills hosts | ✅ |

<details>
<summary>Manual install</summary>

```bash
git clone https://github.com/sagarmohansingh02-cloud/edit-engine.git
ln -s "$(pwd)/edit-engine/skills/train-style"    ~/.claude/skills/train-style     # or ~/.codex/skills, ~/.cursor/skills…
ln -s "$(pwd)/edit-engine/skills/edit-blueprint" ~/.claude/skills/edit-blueprint
```
</details>

## Quickstart

**Train** (first run asks where your vault should live — default `~/edit-engine-vault`):

```
/train-style vox-explainer https://youtu.be/<explainer-you-love>
```

**Deepen** — same style, more references, sharper engine:

```
/train-style vox-explainer https://youtu.be/<another-one> https://youtu.be/<and-another>
```

**Edit:**

```
/edit-blueprint vox-explainer ~/scripts/my-video.md
/edit-blueprint my-podcast-style ~/footage/episode-14.mp4
```

No slash commands on your host? Plain language works: *"train on this editing style, call it vox-explainer: \<url\>"* / *"give me the edit blueprint for this script in my vox-explainer style"*.

## Usage in depth

**Training tips**

- **2–3 references** make a usable style; **5+** make a sharp one. One video is a sketch.
- Pick references that are *actually the same style*. Mixing a creator's 2019 and 2026 videos is fine — evolution gets flagged — but mixing two different creators into one style name muddies the numbers. Train them as two styles.
- Frame reading is token-heavy by design (style lives *between* sparse frames). Your agent tells you the frame count and asks how deep to read — full fidelity is worth it for styles you'll use often.
- You can focus a run: *"train on this, focus on the motion graphics"* — the agent weights that dimension.
- Train styles per **format**, not just per creator: `my-shorts-style`, `my-launch-film-style`, `client-x-brand-style`.

**Blueprint tips**

- Give the target duration and platform up front (`8 min YouTube 16:9`, `45s Reels 9:16`) — pacing math depends on it.
- Raw footage + script together produces the best blueprints: structure from the script, reality from the footage.
- Iterate in place: *"kill section 3, stretch the hook"* updates the same blueprint file.
- Disagree with a recurring decision? Fix the **vault page**, not just the blueprint — that's the difference between prompting and training.

**A real session, compressed:**

```text
you   ▸ /train-style kurz-style https://youtu.be/aaaa https://youtu.be/bbbb
agent ▸ 212 + 188 scene frames extracted. Read all (full fidelity) or sample?
you   ▸ all
agent ▸ Trained kurz-style (2 sources). Signature moves: (1) flat-design
        metaphor swap every ~8s, (2) stat pops enter in 4 frames with
        bounce-out, (3) narration pauses ~0.6s before every reveal…
        ⚠️ contradiction: video A cuts on the beat, video B leads by ~2 frames.
you   ▸ /edit-blueprint kurz-style ~/scripts/why-sleep-matters.md, 6 min YouTube
agent ▸ Blueprint saved → vault/blueprints/2026-07-23-why-sleep-matters.md
        Hook: cold-open on the strongest stat (per kurz-style/hooks-structure)…
        41 cuts · 12 graphics briefs with frame counts · music map…
```

## The vault — your trained model

Plain markdown with `[[wikilinks]]` — **Obsidian-compatible**, so your trained styles render as a knowledge graph. Lives wherever you choose, never inside this repo. If you want it versioned or synced, make it a **private** repo — it's just files you own.

```
edit-engine-vault/
├── index.md                       # every style + every reference, one line each
├── log.md                         # append-only training & blueprint history
├── styles/
│   └── <your-style>/
│       ├── profile.md             # identity · signature moves · sources · open questions
│       ├── hooks-structure.md     # how videos open, how they're shaped
│       ├── pacing-cuts.md         # rhythm, shot lengths, where cuts land
│       ├── transitions.md         # transition vocabulary, frame counts
│       ├── typography-graphics.md # text & graphics behavior
│       ├── color-grade.md         # palette, grade, per-segment shifts
│       └── sound-design.md        # music, SFX, silence, ducking
└── blueprints/                    # every edit blueprint, dated
```

Every page carries YAML frontmatter (`style`, `sources`, `updated`, `fidelity`) so Obsidian Dataview can query your engine: *which styles have the most sources? which dimensions are thin?*

## Design principles

1. **Markdown is the weights.** The trained model is human-readable. You can audit exactly what your agent believes about a style, correct it in a text editor, and every future edit inherits the fix.
2. **Evidence or it didn't happen.** Style claims cite `video @ MM:SS`; blueprint decisions cite vault pages. No vibes without receipts.
3. **Compound, don't append.** New references strengthen, sharpen, or contradict existing pages — they never pile up as disconnected notes.
4. **Contradictions are signal.** When a style evolved, both versions stay, flagged. The blueprint skill defaults to the newer convention and says so.
5. **Private by contract.** The vault never enters this repo, never gets committed by the skills, never leaves your machine (except the video downloads your watch skill performs).
6. **Tool-agnostic on purpose.** The engine decides the edit; your NLE executes it. No renderer lock-in, nothing to break when software updates.

## What it doesn't do

- ❌ **No rendering.** It will not export a video. It gives you the complete decision document; you (or a future tool of your choice) execute it.
- ❌ **No shipped styles.** Zero pre-trained content. An engine with someone else's taste isn't yours.
- ❌ **No cloud, no telemetry.** Nothing is collected, nothing is uploaded.

## Documentation

| Doc | What's inside |
|-----|---------------|
| [docs/how-it-works.md](docs/how-it-works.md) | The full pipeline: frame analysis, the six dimensions, compounding rules, blueprint construction |
| [docs/training-guide.md](docs/training-guide.md) | Getting sharp styles: reference selection, fidelity trade-offs, focused runs, multi-style strategy |
| [docs/blueprint-guide.md](docs/blueprint-guide.md) | Getting great blueprints: inputs, reading the output, iterating, teaching the engine your taste |
| [docs/faq.md](docs/faq.md) | Tokens/cost, hosts, copyright, vault management, troubleshooting |

## FAQ

**Do I need to know how to edit?** It helps but isn't required — blueprints are written to be executable by a careful beginner, and every decision explains itself.

**Which agent works best?** Any Agent Skills host with vision (reads images) works. The heavier the frame reading, the better the training — use whatever agent you already pay for.

**Is training on someone's videos legal?** You're studying published work and writing your own analysis — the same thing every editor does by watching. The engine never copies or redistributes video content, and your vault is private. Don't publish trained vaults of someone else's style as your product.

**What does training cost?** Frame reading is image-token-heavy. A typical 10-minute reference at full fidelity is a few hundred images. The agent always tells you the count before reading and lets you choose depth.

More in [docs/faq.md](docs/faq.md).

## Roadmap

- [ ] `style-report` — a one-page printable summary of a trained style (share your *engine's shape* without sharing the training)
- [ ] Multi-style blending — "structure from style A, graphics from style B"
- [ ] Footage logging as a standalone skill (raw-material database in the vault)
- [ ] Community recipes for connecting blueprints to render pipelines (kept out of core by design)

Suggest more via [issues](https://github.com/sagarmohansingh02-cloud/edit-engine/issues).

## Contributing

PRs welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). The short version: keep the core principles (private vault, evidence discipline, no rendering in core), improve the skills' instructions and templates, bring real-world training reports.

## Credits & license

Built by [Sagarmohan](https://github.com/sagarmohansingh02-cloud). The engine grew out of my nightly workflow: studying reference edits frame by frame with an AI agent and filing what we learned into an Obsidian second brain. This repo is that loop, packaged for everyone.

The companion watching skill is [claude-video](https://github.com/sagarmohansingh02-cloud/claude-video), originally created by [Brad Bonanno](https://github.com/bradautomates) (MIT).

[MIT](LICENSE) — free to use, modify, and share.
