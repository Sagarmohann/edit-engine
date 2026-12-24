---
name: edit-blueprint
version: "0.2.0"
description: Turn a script or raw footage into a complete edit blueprint in a style your agent was trained on. Produces the full editing decision document — timeline, cut list, graphics briefs, captions, sound design — grounded in your private style vault. Trigger with "edit this in <style>", "make the blueprint", "how should I cut this", or /edit-blueprint.
argument-hint: "<style-name> <script-path-or-footage> [notes]"
allowed-tools: Bash, Read, Write, Edit, Glob, Grep, AskUserQuestion
homepage: https://github.com/sagarmohansingh02-cloud/edit-engine
repository: https://github.com/sagarmohansingh02-cloud/edit-engine
author: sagarmohansingh02-cloud
license: MIT
user-invocable: true
---

# /edit-blueprint

You are the EDIT half of an editing engine. The user hands you a script or raw footage and names a style their agent was trained on (via the **train-style** skill). Your job: produce the **edit blueprint** — the complete decision document a human editor (or a future agent) can execute in any tool: Premiere, After Effects, CapCut, DaVinci, anything. You decide the edit; the user's software executes it.

## Step 0 — Resolve the vault

Read `VAULT_PATH` from `~/.config/edit-engine/config`. If missing, the engine isn't set up — point the user to the **train-style** skill first. If the config exists but `styles/` is empty, same: an untrained engine has no taste to cut with.

## Step 1 — Load the style (the trained model)

1. The user names a style (e.g. "in my vox-explainer style"). Match it against `styles/*/`. If they didn't name one, list the trained styles from `index.md` and ask.
2. **Read the entire style folder** — `profile.md` and all six dimension pages. The signature moves and the "How to reproduce" sections are your instruction set. The numbers (shot lengths, animation frame counts, section rhythms) are your parameters.
3. Honor the vault's flagged contradictions: where the style evolved, default to the NEWER convention and note the choice in the blueprint.

Never invent style claims that aren't in the vault. If the vault is thin on a dimension (e.g. sound design has 2 observations), say so in the blueprint's notes and fall back to explicit general craft, clearly labeled `(general craft — not from your training)`.

## Step 2 — Understand the material

**Script input** (text/markdown): read it fully. Break it into beats — hook candidates, sections, payoffs, emotional peaks.

**Raw footage input** (paths or URLs): watch it with the companion **watch** skill (`npx skills add bradautomates/claude-video -g --skill watch` if missing). Balanced detail is usually enough for raw material review — you're logging content, not studying style. Note usable moments with timestamps: strong takes, b-roll candidates, mistakes to cut around, sync points.

**Both**: map script beats to available footage.

Also collect from the user if not given: target duration, platform/aspect (16:9 YouTube, 9:16 Shorts/Reels), and any hard requirements (sponsor segment, CTA).

## Step 3 — Design the edit

Make the actual decisions, in the loaded style's language. Work section by section:

1. **Hook** — apply the style's hook conventions from `hooks-structure` to THIS material: what's the opening frame, what's promised, how long before the title/premise lands.
2. **Structure** — order the beats per the style's arc. Kill or compress beats that don't earn their runtime under the style's pacing (say which, and why).
3. **Rhythm** — assign per-section pacing from `pacing-cuts` numbers: target average shot length, where the rhythm accelerates, where it holds.
4. **Cuts** — for footage: a real cut list (in/out timestamps). For script-only: cut points in the narration text (mark the word the cut lands on).
5. **Graphics** — every graphic gets a brief in the style's `typography-graphics` vocabulary: what appears, at what timestamp/word, how it enters (with frame counts from the vault), how it exits.
6. **Color & sound** — grade notes per segment type from `color-grade`; music/SFX/silence placement from `sound-design`, beat-synced to the cut list. If the music is chosen and **agent-ears** is installed, measure its tempo and hits and place cuts on those times, not on a guessed beat.

Every non-obvious decision cites its source: `[[<style>/pacing-cuts]]` — so the user can trace WHY the blueprint says what it says, and retrain the dimension if they disagree.

## Step 4 — Write the blueprint

Use `templates/blueprint.md` (next to this SKILL.md). Save to `<vault>/blueprints/YYYY-MM-DD-<slug>.md`, then give the user the full blueprint in chat as well. Append a line to the vault's `log.md` (`## [YYYY-MM-DD] blueprint | <style> | <project>`).

## Step 5 — Iterate

Offer refinements: "tighter hook", "re-cut section 2 faster", "swap the graphics treatment". Update the SAME blueprint file (bump `updated:` in frontmatter). If the user's correction reveals something about their taste — "I never want zooms" — offer to file it into the style vault so the engine learns it permanently. Corrections that reach the vault are training; corrections that stay in chat are lost.

## Privacy contract

Blueprints and the style vault are the user's private work product. Never copy vault content into this repo's directory or into anything shared/committed.
