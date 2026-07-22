# Contributing to edit-engine

Thanks for wanting to make the engine better. This project is instructions-as-code: the "source" is markdown that agents execute, so contributions are mostly about making those instructions produce better training and better blueprints.

## Ground rules (the core principles)

PRs that break these won't be merged:

1. **Private vault.** Nothing may cause vault content to enter this repo, a commit, or any shared location. The skills must never require cloud services beyond what the user's watch skill already uses.
2. **Evidence discipline.** Style claims cite `video @ MM:SS`; blueprint decisions cite vault pages. Changes that let unsourced claims into the vault are regressions.
3. **Compound, don't append.** New-reference behavior must integrate into existing pages and flag contradictions, never stack disconnected notes.
4. **No rendering in core.** The engine outputs decision documents. Render integrations live in community recipes (docs), not in the skills.
5. **Host-agnostic.** Skills must work on any Agent Skills host — no harness-specific environment variables or tools in the critical path.

## What's most valuable

- **Real-world training reports.** Train a style, use it, and report what the engine got wrong — vague dimensions, missed conventions, blueprint decisions that didn't land. Open an issue with the (redacted as needed) story. Instruction quality improves fastest from real failures.
- **Sharper skill instructions.** Tighter analysis prompts in `train-style/SKILL.md`, better decision procedures in `edit-blueprint/SKILL.md`.
- **Template improvements.** Better page structures in `skills/*/templates/` — but keep frontmatter fields backward-compatible; existing vaults must keep working.
- **Docs.** Clearer guides, honest FAQ answers, translations.
- **Roadmap items.** See README → Roadmap; open an issue before building something large.

## How to contribute

1. Fork, branch (`fix/...`, `feat/...`, `docs/...`).
2. Make the change. For skill-instruction changes, include in the PR description: what behavior was wrong, what you changed, and a before/after example of agent output if you have one.
3. Keep diffs focused — one behavioral change per PR.
4. PR against `main`.

## Versioning

Semver-ish on the skill frontmatter `version:` fields, kept in sync with [CHANGELOG.md](CHANGELOG.md):

- **patch** — instruction clarifications, doc fixes
- **minor** — new capabilities, template additions (backward-compatible with existing vaults)
- **major** — vault-structure changes that require migration (avoid; if unavoidable, ship migration instructions in the skill)

## Reporting issues

Use GitHub issues. For "the engine produced a bad result" reports, include: host/agent, style source count and fidelity, and the relevant (redactable) excerpt of the page or blueprint. No vault dumps — excerpts only.

## License

By contributing you agree your contributions are licensed under the [MIT License](LICENSE).
