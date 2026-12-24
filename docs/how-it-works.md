# How edit-engine works

The engine is two Agent Skills — `train-style` and `edit-blueprint` — that read and write one shared **vault**. This page walks the full pipeline.

## The mental model

Think of the vault as a model and training runs as gradient steps:

| ML concept | edit-engine equivalent |
|------------|------------------------|
| Model weights | Markdown pages in `styles/<name>/` |
| Training data | Reference videos you choose |
| Forward pass | Agent watches frames + transcript |
| Backprop | Filing observations into pages (integrate, don't append) |
| More epochs | More references → confirmed claims, averaged numbers |
| Inference | `edit-blueprint` loads the whole style folder and designs an edit |
| Fine-tuning on feedback | Your blueprint corrections filed back into the vault |

The difference from actual ML: **every weight is human-readable**, auditable, and editable in any text editor.

## Training pipeline (`train-style`)

### 1. Seeing the video

The skill delegates watching to a companion video skill (e.g. [claude-video](https://github.com/bradautomates/claude-video)), which:

- pulls a **timestamped transcript** (native captions first, Whisper fallback),
- extracts **scene-change frames** — one JPEG per visual event, timestamped.

Frames and words can't give exact cut times, eases or anything about sound. Two optional tools measure those: [video-to-after-effects](https://github.com/sagarmohansingh02-cloud/video-to-after-effects) for cuts and moves, [agent-ears](https://github.com/sagarmohansingh02-cloud/agent-ears) for hits, tempo, loudness and silence. Measured numbers are marked `measured` in the vault; everything else is marked `estimated`.

Style study runs at the highest frame detail available, because editing style lives *between* sparse frames: a 6-frame whip transition or a 4-frame text pop simply doesn't exist at low sampling rates. The agent reports the frame count and rough token cost, and you choose full or sampled reading.

### 2. The six dimensions

As the agent reads frames in timestamp order (transcript alongside), it extracts observations along six dimensions — chosen because together they're sufficient to reproduce a style:

| Dimension | What's captured | Example claim |
|-----------|-----------------|---------------|
| **Hooks & structure** | First 5/15/30s conventions; overall arc, beats, payoff placement | "Cold-opens on the outcome, premise lands at ~0:19 (vid-a @ 0:19)" |
| **Pacing & cuts** | Shot lengths by section, where cuts land vs speech, rhythm changes | "Avg shot 1.2s in explainers; cuts land on stressed syllables" |
| **Transitions** | The actual vocabulary + frame counts + when each type appears | "Whip-pans only at section boundaries, ~7 frames" |
| **Typography & graphics** | Fonts, casing, entrance/exit animation frame counts, layout patterns | "Keywords pop in 4 frames w/ overshoot, exit on next cut" |
| **Color & grade** | Palette, contrast, grade shifts between segment types | "Talking head neutral; b-roll +10 warmth, lifted blacks" |
| **Sound design** | Music placement, beat-sync, SFX conventions, silence as device | "0.6s of silence before every reveal" |

Every claim carries evidence: `(<video-id> @ MM:SS)`. This is enforced by the skill's instructions — an observation without a timestamp doesn't get filed.

On top of the dimensions, the **profile page** holds the *signature moves*: the 3–7 recognizable habits that make the style THIS style. This is the executive summary the blueprint skill reaches for first.

### 3. Compounding (the point of the whole system)

Filing rules, in priority order:

1. **First reference of a style** → create all seven pages from templates.
2. **Later references** → *weave in*: strengthen repeats ("confirmed across 3 sources"), average the numbers (keeping per-source values), sharpen vague claims. Never a "video 2 notes" section.
3. **Contradictions** → keep both claims, flagged (`⚠️ CONTRADICTION: … (src A) vs … (src B)`), surface to the user. A creator's 2019 and 2026 conventions differing is *information about the style's evolution*, not an error.
4. **Bookkeeping** → `index.md` gets one line per style and per reference; `log.md` gets an append-only entry per run. Never rewritten — corrections are new entries.

This is why the vault beats a prompt: a prompt is write-once; the vault is a living document that gets *more precise* with each reference, and its history is inspectable.

## Blueprint pipeline (`edit-blueprint`)

### 1. Loading the model

The skill reads the **entire style folder** — profile plus all six dimension pages. The "How to reproduce" sections are its instruction set; the measured numbers (shot lengths, animation frame counts) are its parameters. Flagged contradictions resolve to the newer convention, noted in the blueprint.

Two honesty rules:

- The agent may not invent style claims that aren't in the vault.
- Where the vault is thin on a dimension, the blueprint says so and labels fallback decisions `(general craft — not from your training)` — so you always know what came from *your* engine vs. generic knowledge.

### 2. Understanding the material

- **Script** → broken into beats: hook candidates, sections, payoffs, emotional peaks.
- **Footage** → watched (moderate detail — this is content logging, not style study); usable takes, b-roll, mistakes, and sync points logged with timestamps.
- Plus: target duration, platform/aspect, hard requirements (sponsor read, CTA).

### 3. Designing the edit

Section by section, the agent makes real decisions in the style's language: opening frame, beat order (including which beats to kill and why), per-section pacing targets, actual cut points (timestamps for footage; the exact word for script-only), a brief for every graphic with entrance/exit frame counts, grade notes per segment type, and a music/SFX/silence map synced to the cut list.

**Traceability:** every non-obvious decision cites its vault page. Disagree with a decision → follow the citation → fix the page → every future blueprint inherits the fix.

### 4. Output & iteration

The blueprint is saved to `vault/blueprints/YYYY-MM-DD-<slug>.md` and delivered in chat. Refinements update the same file. Corrections that reveal durable taste ("never use zooms") are offered back to the vault — the fine-tuning loop.

## The vault spec

See the templates for exact page formats:

- [`skills/train-style/templates/profile.md`](../skills/train-style/templates/profile.md)
- [`skills/train-style/templates/dimension.md`](../skills/train-style/templates/dimension.md)
- [`skills/edit-blueprint/templates/blueprint.md`](../skills/edit-blueprint/templates/blueprint.md)

Conventions: YAML frontmatter on every page (queryable via Obsidian Dataview), `[[wikilinks]]` between pages, kebab-case filenames, append-only log. Vault location is stored in `~/.config/edit-engine/config` (`VAULT_PATH=…`), default `~/edit-engine-vault`.

## Privacy architecture

- The vault lives **outside** the skill install and outside this repo.
- The skills are instructed never to copy vault content into committed/shared locations.
- `.gitignore` in this repo blocks `*vault*/` and `blueprints/` as a second line of defense.
- edit-engine uploads nothing itself. Your agent sends the frames it reads to its own AI provider. The other network activity is the watch skill downloading videos you asked it to watch (and optional Whisper API transcription, if you configured it).
