# FAQ

## Setup & hosts

**Which agents does it work on?**
Any [Agent Skills](https://agentskills.io) host whose agent can read images — Claude Code, Cursor, Codex, Antigravity, Gemini CLI, GitHub Copilot, and 50+ more. Install: `npx skills add sagarmohansingh02-cloud/edit-engine -g`.

**Why do I also need the claude-video skill?**
edit-engine is the brain; it needs eyes. The [claude-video](https://github.com/bradautomates/claude-video) `/watch` skill handles downloading (yt-dlp), frame extraction (ffmpeg), and transcripts (captions/Whisper). Any equivalent watching skill works — the engine just needs frames + a timestamped transcript.

**Where is my vault? Can I move it?**
Wherever you chose on first run (default `~/edit-engine-vault`). Location is stored in `~/.config/edit-engine/config`. To move it: move the folder, update the `VAULT_PATH` line.

**Can I use my existing Obsidian vault?**
Yes — point `VAULT_PATH` at a subfolder of it. The engine keeps to its own structure (`styles/`, `blueprints/`, `index.md`, `log.md`) inside that folder.

## Cost & tokens

**What does training cost?**
Frame reading dominates. A 10-minute reference at full fidelity is typically 100–250 scene-change frames; each frame is an image in your agent's context. Your agent reports the exact count and asks how deep to read before spending anything. Sampled reads and focused runs (`--start`/`--end` style windows via the watch skill) cut cost sharply.

**What does a blueprint cost?**
Much less — reading the style folder is cheap text; watching raw footage runs at moderate frame detail. Script-only blueprints are nearly free.

## Rights & ethics

**Is training on someone's published videos okay?**
Studying published work and writing your own analysis is what every editor does — the engine just does it systematically. It never copies, stores, or redistributes the video content itself; filed pages are original analysis with timestamp citations. Keep vaults private; don't sell or publish a trained imitation of a specific creator's style as a product.

**Does the engine upload anything?**
edit-engine itself uploads nothing and has no telemetry. Your agent does send the frames it reads to its own AI provider, as with any image you show it. The other network activity is the watch skill downloading videos you asked it to watch, plus optional Whisper API transcription if you configured a key.

## Using it

**Can I train my own editing style?**
Yes — feed it your own videos. That's arguably the best use: the engine becomes a documented, transferable version of *your* taste (great for delegating to other editors or agents).

**Can I combine two styles in one blueprint?**
Not yet — blending ("structure from A, graphics from B") is on the roadmap. Today: pick the dominant style, then iterate ("swap the graphics treatment to how <other style> does it" works if both are trained).

**The blueprint made a decision I hate. Now what?**
Follow its citation to the vault page. If the page is *wrong about the style*, correct it. If the page is right but you want something different, tell the agent — durable preferences get filed into the vault so every future blueprint respects them.

**Can two people share an engine?**
The vault is just files — a shared private repo works for a team (e.g. an agency's house styles). The privacy contract is about not *publishing* it, not about forbidding collaboration you choose.

## Troubleshooting

**"The engine isn't set up" on blueprint runs** — you haven't trained anything yet; run `train-style` first (it creates the vault and config).

**Agent can't watch videos** — the watch companion isn't installed or its dependencies (`ffmpeg`, `yt-dlp`) aren't; the watch skill walks you through setup on first run.

**Claims feel vague / numbers feel soft** — check the page's `fidelity:` frontmatter. `sampled` or `transcript-only` training produces soft claims by design; retrain that reference at full fidelity.

**Two references gave conflicting conventions** — that's the ⚠️ contradiction flag doing its job. Decide which convention is "the style" and tell the agent, or leave both and let blueprints default to the newer one.
