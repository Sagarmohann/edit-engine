# Blueprint guide — getting great edits out

## What to hand the engine

The blueprint skill takes **material + a trained style name + constraints**. The more of these you give up front, the fewer round trips:

| Input | Why it matters |
|-------|----------------|
| Script (text/markdown) | Structure source — beats, hook candidates, payoffs |
| Raw footage (path/URL) | Reality source — usable takes, b-roll, sync points |
| Both together | Best results: structure from script, reality from footage |
| Target duration | Pacing math depends on it (`8:00` vs `0:45` are different edits) |
| Platform & aspect | `YouTube 16:9` vs `Reels 9:16` changes framing, captions, pacing |
| Hard requirements | Sponsor segment, CTA placement, mandatory shots |

## Reading the blueprint

Output sections, in order (see the [template](../skills/edit-blueprint/templates/blueprint.md)):

1. **The hook** — opening frame, first line, what's promised, when the premise lands.
2. **Timeline** — section table: time ranges, target average shot length per section, what happens.
3. **Cut list** — footage: `IN → OUT` timestamps per clip. Script-only: cut points marked on the exact word of narration.
4. **Graphics briefs** — one per graphic: what appears, at which timestamp/word, entrance (with frame counts), hold, exit.
5. **B-roll & assets** — what's needed, where it lands, what to search or shoot.
6. **Captions & typography** — font/weight/casing/placement/emphasis conventions.
7. **Color & grade** — per segment type.
8. **Sound design** — music energy map, SFX on cuts and graphics, deliberate silences, ducking.
9. **Decisions & trade-offs** — beats killed and why; where style conventions conflicted and which won; anything labeled `(general craft — not from your training)`.
10. **Open items** — calls only you can make.

**The citations are load-bearing.** `[[my-style/pacing-cuts]]` after a decision means: this came from your training, and this is where to look (and retrain) if you disagree.

## Executing it

The blueprint is deliberately tool-agnostic — timestamps, words, frame counts, and briefs translate directly into any NLE:

- **Premiere / Resolve** — work through the cut list on the timeline; graphics briefs become your Essential Graphics / Fusion to-dos.
- **After Effects** — each graphics brief is effectively a comp spec (entrance/exit frame counts included).
- **CapCut** — timeline table + captions spec covers most of the work.
- Handing it to a human editor works too — it reads as a director's edit document.

## Iterating

Refinements update the same blueprint file (frontmatter `updated:` bumps):

```
"tighter hook — premise by 0:10"
"section 2 drags, re-cut it at the fast pacing"
"swap G4 for a full-screen stat card"
```

**Teach, don't just correct.** When a correction is really a durable preference — *"I never want zoom transitions"*, *"captions always sentence-case"* — the agent offers to file it into the style vault. Accept: that's the fine-tuning loop, and it's what makes blueprint #10 better than blueprint #1.

## Quality expectations

Honest calibration:

- With a **well-trained style** (3+ full-fidelity sources), expect a blueprint you'd execute at 80–90% as-is, with the remaining 10–20% being taste calls the Open Items section explicitly hands back to you.
- With a **1-source style**, expect a strong structured draft with soft numbers.
- With a **thin dimension** (e.g. sound design was barely observable in your references), that section leans on general craft and *says so* — feed the engine a reference where that dimension shines.
