# edit-engine

**An editing engine you train yourself.**

Give your AI coding agent reference videos in any editing style you love — it watches them frame by frame and builds a private style vault on your machine. Then hand it a script or raw footage and ask for the edit *in that style*: it returns the complete blueprint — timeline, cut list, graphics briefs, captions, sound design — ready to execute in Premiere, After Effects, CapCut, DaVinci, or anything else.

A hobby project by [Sagarmohan](https://github.com/sagarmohansingh02-cloud). Free for everyone, on every agent (Claude Code, Cursor, Codex, Antigravity, Gemini CLI, Copilot, and 50+ [Agent Skills](https://agentskills.io) hosts).

```
TRAIN  →  "train on this style" + reference videos
          your agent studies every cut, transition, graphic pop, grade shift
          → files what it learns into YOUR private vault

EDIT   →  "edit this in <my-style>" + script or footage
          → full edit blueprint, grounded in what YOU trained it on
```

Your styles are yours. The repo ships the engine — empty. Nobody sees what you train it on.

## Install

```bash
npx skills add sagarmohansingh02-cloud/edit-engine -g
```

`-g` installs globally for your user across all projects; drop it to scope per-project. Works on any Agent Skills host — Claude Code, Cursor, Codex, Antigravity, Gemini CLI, Copilot, and more.

**Companion (the eyes):** the engine needs a video-watching skill so your agent can actually *see* the references:

```bash
npx skills add sagarmohansingh02-cloud/claude-video -g
```

## Quickstart

**1. Train a style** — name it, feed it references:

```
/train-style vox-explainer https://youtu.be/<explainer-you-love>
```

Your agent watches it frame by frame and files a style vault: hook conventions, cut rhythm with real shot-length numbers, the transition vocabulary, how text enters and exits (down to frame counts), the grade, the sound design — every claim pinned to `video @ MM:SS`.

Feed it more references and the vault **compounds**: claims get confirmed across sources, numbers get sharper, and when the style evolved between videos, the contradiction is flagged instead of buried.

**2. Get the edit:**

```
/edit-blueprint vox-explainer ~/scripts/my-video.md
/edit-blueprint my-podcast-style ~/footage/episode-14.mp4
```

Out comes the blueprint: timeline table with per-section pacing targets, cut list, a brief for every graphic (what appears, on which word, entrance/exit frame counts), b-roll list, caption spec, grade notes, music and SFX placement. Every decision traces back to a page in your vault — disagree with one, retrain that page, and every future edit inherits the fix.

**3. Make it yours.** Train as many styles as you want — a motion-graphics style, an explainer style, a retention-cut style, your own signature style. Corrections you give during blueprints can be filed back into the vault, so the engine keeps learning your taste.

## The vault (your trained model)

Plain markdown with wikilinks — **Obsidian-compatible**, so you can open it as a vault and see your styles as a graph. Lives wherever you choose (default `~/edit-engine-vault/`), never inside this repo, never committed anywhere unless *you* put it in your own private repo.

```
edit-engine-vault/
├── index.md                      # every style + every ingested reference, one line each
├── log.md                        # append-only training & blueprint history
├── styles/
│   └── <your-style>/
│       ├── profile.md            # identity + signature moves + sources
│       ├── hooks-structure.md    # how videos open, how they're shaped
│       ├── pacing-cuts.md        # rhythm, shot lengths, where cuts land
│       ├── transitions.md        # the transition vocabulary, frame counts
│       ├── typography-graphics.md# text & graphics behavior
│       ├── color-grade.md        # palette, grade, per-segment shifts
│       └── sound-design.md       # music, SFX, silence, ducking
└── blueprints/                   # every edit blueprint, dated
```

## Why a vault instead of a prompt?

A prompt forgets. The vault **compounds**: the second reference video sharpens the numbers the first one produced; the tenth makes the style unmistakable. Contradictions between references are kept and flagged — style evolution is signal. And because it's markdown you own, you can read exactly what your agent believes about a style, correct it, and watch every future edit inherit the correction.

## What it doesn't do

- **No rendering.** The engine decides the edit; your editing software executes it. Tool-agnostic on purpose.
- **No shipped styles.** The repo is an empty engine. Your taste, your references, your training.
- **No cloud.** Nothing leaves your machine except the video downloads your watching skill performs.

## Repo structure

```
.
├── skills/
│   ├── train-style/        # TRAIN — reference videos → private style vault
│   │   ├── SKILL.md
│   │   └── templates/      # style profile + dimension page templates
│   └── edit-blueprint/     # EDIT — script/footage + style → edit blueprint
│       ├── SKILL.md
│       └── templates/      # blueprint template
├── AGENTS.md               # generic-agent entry point
└── LICENSE                 # MIT
```

## Credits

Built by [Sagarmohan](https://github.com/sagarmohansingh02-cloud) — video editor, making founders look inevitable. The engine grew out of my own nightly workflow: studying reference edits frame by frame with an AI agent and filing what we learned into an Obsidian second brain.

The companion watching skill is [claude-video](https://github.com/sagarmohansingh02-cloud/claude-video), originally created by [Brad Bonanno](https://github.com/bradautomates) (MIT).

MIT license — free to use, modify, and share.
