# Changelog

All notable changes to edit-engine. Format follows [Keep a Changelog](https://keepachangelog.com); versioning is semver on the skills' `version:` frontmatter.

## [0.2.0] — 2026-12-24

### Added
- `train-style` can use measured cut times, ease curves and sound, through the optional video-to-after-effects and agent-ears skills.
- Every number in the vault is marked `measured` or `estimated`.
- `edit-blueprint` places cuts on measured hits when the music is chosen.

### Changed
- `train-style` no longer describes sound it has not measured. Before, it inferred sound from the transcript.
- The watch companion is now installed from its original repo, [bradautomates/claude-video](https://github.com/bradautomates/claude-video).
- Shorter README.

Vaults made with 0.1.0 keep working. Their unmarked numbers count as estimates.

## [0.1.0] — 2026-07-23

Initial release.

### Added
- **`train-style` skill** — train the engine on any editing style from reference videos: frame-by-frame study via a companion watch skill, six-dimension analysis (hooks/structure, pacing/cuts, transitions, typography/graphics, color/grade, sound design), signature-moves extraction, and filing into a private Obsidian-compatible style vault with timestamp evidence, compounding updates, and contradiction flagging.
- **`edit-blueprint` skill** — turn a script or raw footage plus a trained style into a complete edit blueprint: timeline with per-section pacing targets, cut list (timestamps for footage, exact-word cut points for scripts), per-graphic briefs with frame counts, b-roll list, captions spec, grade notes, and a sound design map — every decision cited to its vault page. Blueprints saved and iterated in the vault; durable corrections offered back to the vault as training.
- **Vault spec** — `VAULT_PATH` config at `~/.config/edit-engine/config` (default `~/edit-engine-vault`), `styles/<name>/` with profile + six dimension pages, `blueprints/`, `index.md`, append-only `log.md`. Templates for every page type.
- **Docs** — how-it-works, training guide, blueprint guide, FAQ, contributing guide.
