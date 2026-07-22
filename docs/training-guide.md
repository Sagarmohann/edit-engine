# Training guide — getting sharp styles

The engine is only as good as its training. This guide is about feeding it well.

## Choosing references

**Consistency beats quantity.** Five videos that are genuinely the same style produce a sharp engine; ten videos that are "sort of similar" produce mush. Ask: *would the same editor have cut all of these the same way?* If not, split into separate styles.

**Good style boundaries:**
- One creator, one format: `vox-explainer` (not "vox-everything" — their shorts cut differently)
- One era, if the creator evolved a lot — or train across eras deliberately and let the contradiction flags map the evolution
- One client/brand: `client-x-brand-style`
- Your own best work: train on your own videos to make the engine cut like *you*

**Reference count guidance:**

| Sources | What you get |
|---------|--------------|
| 1 | A sketch — usable, but every claim is single-source |
| 2–3 | A usable style — repeats get confirmed, numbers stabilize |
| 5+ | A sharp engine — signature moves are unambiguous, rare moves surface |
| 10+ | Diminishing returns unless the style is very complex |

## Fidelity: the depth dial

Frame reading is the cost center — every frame is an image in the agent's context. The trade:

- **Full fidelity (read every extracted frame)** — required to catch what actually defines styles: transition frame counts, sub-second graphic pops, grade shifts. Use for styles you'll use repeatedly. This is the recommended default for training.
- **Sampled (~20–40 frames)** — fine for a first pass to decide if a style is worth full training, or for structure/pacing-only questions. Pages get `fidelity: sampled` in frontmatter so you know which claims are soft.
- **Transcript-only** — not style training (blind to visuals). The skill labels it accordingly and only offers it as a last resort.

The agent always tells you the extracted frame count before reading and asks how deep to go. There's no silent budget decision.

## Focused runs

You can weight a training run: *"train on this, focus on the motion graphics"* or *"just study the first 60 seconds — I care about hooks."* The agent still touches every dimension briefly (so the vault stays coherent) but spends its attention where you pointed. Focused runs are also the cheap way to deepen one thin dimension of an existing style — check `profile.md → Open questions` for what the vault itself says it's missing.

## Multi-style strategy

Styles are cheap — they're folders. Train liberally:

- `my-shorts-style`, `my-launch-film-style`, `my-podcast-clips` — per format
- `competitor-x-hooks` — a style trained *only* for its hook conventions, used for hook-focused blueprints
- `<client>-brand` — per client, so blueprints come out on-brand automatically

The blueprint skill takes one style at a time (blending is on the roadmap), so name styles at the granularity you'll actually request edits in.

## Maintaining the vault

- **Read your vault.** It's the whole point — the model is legible. Skim `profile.md` after each run; if a signature move looks wrong, say so and the agent corrects the page (with the correction logged).
- **Watch the contradiction flags.** They accumulate where a style is evolving or where your references were less consistent than you thought. Either is worth knowing.
- **Prune dead styles** by deleting their folder and their `index.md` lines — or keep them; unused folders cost nothing.
- **Back it up privately.** The vault is plain files: Time Machine, a private git repo, any synced folder. Never a public repo — it's your trained edge (and your analysis of others' work).

## Anti-patterns

- ❌ Mixing creators into one style name ("cool-edits") — the numbers average into nonsense.
- ❌ Training once and expecting mastery — single-source claims are hypotheses.
- ❌ Correcting blueprints in chat forever without filing the correction — taste that stays in chat is lost; taste filed in the vault compounds.
- ❌ Publishing a trained vault of someone else's style — legally murky, ethically worse, and it gives away your edge.
