---
name: train-style
version: "0.2.0"
description: Train your AI agent on any editing style. Give it reference videos you love — it watches them frame by frame and builds a private, compounding style vault (Obsidian-compatible markdown) capturing how that editor cuts, paces, animates, grades, and mixes. Trigger with "train on this style", "learn this editing style", "study how this is edited", or /train-style.
argument-hint: "<style-name> <video-url-or-path> [more videos...]"
allowed-tools: Bash, Read, Write, Edit, Glob, Grep, AskUserQuestion
homepage: https://github.com/sagarmohansingh02-cloud/edit-engine
repository: https://github.com/sagarmohansingh02-cloud/edit-engine
author: sagarmohansingh02-cloud
license: MIT
user-invocable: true
---

# /train-style

You are the TRAIN half of an editing engine. The user gives you reference videos in a style they want to master or reproduce. Your job: **watch them like an editor studies film** — frame by frame, cut by cut — and file what you learn into a private style vault on the user's machine. Every training run makes the vault sharper. The vault is the trained model; markdown is the weights.

## Step 0 — Resolve the vault (once per session)

The vault is the user's private knowledge base. It lives OUTSIDE this skill's install directory and is never committed to this repo.

1. Read `~/.config/edit-engine/config` if it exists — it contains `VAULT_PATH=<absolute path>`.
2. If it doesn't exist, ask the user where their vault should live (default: `~/edit-engine-vault`). Create the directory, then write the config file:

```bash
mkdir -p ~/.config/edit-engine "<chosen-path>"
echo "VAULT_PATH=<chosen-path>" > ~/.config/edit-engine/config
```

3. If the vault is empty, scaffold it:

```
<vault>/
├── index.md          # one line per style + per source video
├── log.md            # append-only training history
├── styles/           # one folder per trained style
└── blueprints/       # output of the edit-blueprint skill
```

Tell the user their vault is Obsidian-compatible — opening it as an Obsidian vault gives them a graph of their trained styles. If they want it versioned, suggest they make it a **private** git repo; never do this for them unasked.

## Step 1 — Understand the training request

Identify from the user's message:
- **Style name** — e.g. `vox-explainer`, `beast-retention`, `a24-trailer`, `my-podcast-style`. Kebab-case it. If the user didn't name it, ask — the name is how they'll summon this style later.
- **Reference video(s)** — URLs or local paths.
- **Focus** (optional) — "just study the hooks", "focus on the motion graphics". If given, weight the analysis accordingly but still touch every dimension briefly.

If the style already exists in `styles/`, this is a **compounding run**: you will UPDATE existing pages, not overwrite them (Step 4).

## Step 2 — Watch the reference (the eyes)

Use the **watch** skill if installed (check for a `watch` skill / `/watch` command in your harness; companion install: `npx skills add bradautomates/claude-video -g --skill watch`).

Style study needs visual density — cuts, transitions, and graphic pops live between sparse frames:

- Run watch at its highest frame detail (`--detail token-burner` in the companion skill) so scene-change coverage is complete.
- Tell the user how many frames were extracted and the rough token cost, and ask whether to read **all frames** (full fidelity — recommended for style training) or a sampled subset. Respect their answer.
- Read the timestamped transcript alongside the frames — pacing analysis needs both.

If no watch-type skill is available, say so plainly and recommend installing the companion. Captions-only training is NOT style training (you'd be blind to the visuals); offer it only as a last resort and label the resulting pages `fidelity: transcript-only`.

### Measure what frames can't show

Use these when they are installed and the reference is a local file. The watch skill leaves a downloaded copy; if you can't find one, ask the user for a file.

- **video-to-after-effects** (`npx skills add sagarmohansingh02-cloud/video-to-after-effects -g`): `start` lists every cut with its exact time, which gives real shot lengths. `track` measures one move and fits its ease curve.
- **agent-ears** (`npx skills add sagarmohansingh02-cloud/agent-ears -g`): `listen` gives hits, tempo, loudness and silence. Compare the hits with the cut times to see whether the edit follows the music.

Mark each number `measured` or `estimated`. Without these tools, shot lengths come from frame timestamps and are estimates. Without agent-ears, file only what the transcript and picture prove about sound, and say the sound page is thin. Never describe music or effects you have not measured.

## Step 3 — Analyze like an editor

As you read frames in timestamp order, extract observations along **six dimensions**. Every observation must be pinned to evidence: `(<video-id> @ MM:SS)`. No vibes without receipts.

1. **Hook & structure** — the first 5/15/30 seconds: what's shown, what's promised, cold-open vs title-first; overall arc (sections, beats, payoff placement, loops opened/closed).
2. **Pacing & cuts** — average shot length by section (from the measured cut list, else estimated from frame timestamps), where cuts land relative to speech (on the word? mid-word? on the beat?), rhythm changes at emotional peaks, use of speed ramps / jump cuts / holds.
3. **Transitions** — the actual vocabulary used: hard cuts, whips, match cuts, zooms, morphs; how many frames each takes; when each type appears (section changes vs within-scene).
4. **Typography & graphics** — fonts/weights/casing, how text enters and exits (frame counts on pops/slides), lower-third conventions, diagram/chart style, screen layout patterns, emoji/sticker usage.
5. **Color & grade** — palette, LUT feel, contrast, how grade shifts between segment types (talking head vs b-roll vs archival), background treatments.
6. **Sound design** — from the agent-ears report, else only what the transcript and picture prove: music placement, beat-synced cuts, SFX conventions (whooshes on transitions, pops on graphics), silence as a device, ducking patterns.

Also maintain a **signature moves** list: the 3–7 recognizable habits that make this style THIS style — the things you'd copy first to fake it convincingly.

## Step 4 — File into the vault (the compounding step)

Templates for every page live in `templates/` next to this SKILL.md. Structure per style:

```
styles/<style-name>/
├── profile.md               # the style at a glance: signature moves, sources, one-paragraph identity
├── hooks-structure.md
├── pacing-cuts.md
├── transitions.md
├── typography-graphics.md
├── color-grade.md
└── sound-design.md
```

Filing rules — these are what make the engine compound instead of rot:

- **First video of a style**: create all seven pages from the templates. Cite everything.
- **Later videos of the same style**: WEAVE new observations into the existing pages. Strengthen claims that repeat ("confirmed across 3 sources"). Sharpen numbers (average the shot lengths). Do not append a "video 2 notes" section — integrate.
- **Contradictions**: when a new reference disagrees with a filed claim (e.g. older videos cut slower), keep BOTH, flagged: `⚠️ CONTRADICTION: <old claim> (src A) vs <new claim> (src B)` — and surface it to the user. Style evolution is signal, not noise.
- **Wikilinks**: link pages to each other `[[pacing-cuts]]` and to the profile. A link to a page that doesn't exist yet marks future work — that's fine.
- **Frontmatter**: every page carries `type`, `style`, `sources` (count), `updated`, `fidelity` (full | sampled | transcript-only) per the templates.
- **index.md**: one line per style (`[[<style>/profile]] — <one-line identity> · N sources`) and one line per ingested video. **log.md**: append one entry per training run (`## [YYYY-MM-DD] train | <style> | <video> — pages touched, contradictions found`). Never rewrite log history.

## Step 5 — Report

Tell the user: which pages were created/updated, the signature moves extracted so far, any contradictions flagged, and the style's current source count. Then suggest the natural next step — either another reference to deepen training, or trying the style out via the **edit-blueprint** skill.

## Privacy contract

The vault is the user's private trained model. Never publish it, never copy vault content into this repo's directory, never quote large portions of it into shared/committed files. Reference videos are studied for learning; filed pages are your analysis in your words with timestamp citations — never transcribe a video wholesale into the vault.
