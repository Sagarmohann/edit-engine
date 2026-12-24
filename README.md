# edit-engine

Teach your AI agent an editing style from videos you admire, then have it plan your next edit in that style.

It comes as two agent skills:

- **`train-style`** studies your reference videos and writes down how they are edited: hooks, pacing, transitions, type, colour and sound. Every claim carries a timestamp, so you can check it.
- **`edit-blueprint`** takes your script or footage and one trained style, and writes the full edit plan: timeline, cut list, graphics, captions, grade and sound.

You make the edit in whatever you use: Premiere Pro, After Effects, DaVinci Resolve or CapCut. edit-engine plans; it does not render video.

## Install

```bash
npx skills add sagarmohansingh02-cloud/edit-engine -g
npx skills add bradautomates/claude-video -g --skill watch
```

The second one lets your agent watch videos, and training needs it. You also need an agent that supports [Agent Skills](https://agentskills.io) and can read images, such as Claude Code, Codex or Cursor.

Two optional skills replace estimates with measurements:

```bash
npx skills add sagarmohansingh02-cloud/video-to-after-effects -g   # exact cuts and ease curves
npx skills add sagarmohansingh02-cloud/agent-ears -g               # hits, tempo, loudness, silence
```

## Use it

Train a style. Two or three references make it usable, and five or more make it sharp.

```
/train-style my-explainer https://youtu.be/VIDEO_1 https://youtu.be/VIDEO_2
```

Then plan an edit with it:

```
/edit-blueprint my-explainer ~/scripts/my-video.md, 6 minutes, YouTube 16:9
```

If your agent has no slash commands, ask in plain words: "learn this editing style, call it my-explainer".

When you correct a plan ("never use zoom transitions"), the agent offers to save that to the style, so the next plan starts from it.

## Where your styles live

In a private folder on your own computer, `~/edit-engine-vault` by default. It is plain Markdown that you can read, edit and open in Obsidian.

```
edit-engine-vault/
├── index.md
├── log.md
├── styles/
│   └── my-explainer/
│       ├── profile.md               signature moves and sources
│       ├── hooks-structure.md
│       ├── pacing-cuts.md
│       ├── transitions.md
│       ├── typography-graphics.md
│       ├── color-grade.md
│       └── sound-design.md
└── blueprints/
```

If a style page is wrong, fix the page. Every later plan uses the correction.

## Good to know

- **It ships empty.** There are no ready-made styles.
- **Training uses a lot of tokens**, because the agent reads many frames as images. It tells you how many before it starts and lets you choose fewer.
- **edit-engine itself uploads nothing.** Your agent still sends the frames it reads to its own AI provider.
- **Study the technique, not the content.** Don't publish a trained copy of someone else's style as your own product.

## Guides

- [How it works](docs/how-it-works.md)
- [Training a sharp style](docs/training-guide.md)
- [Getting a good blueprint](docs/blueprint-guide.md)
- [FAQ](docs/faq.md)
- [Changelog](CHANGELOG.md)

Bug reports from real edits help most. See [CONTRIBUTING](CONTRIBUTING.md).

## Credits

Made by [Sagarmohan](https://github.com/sagarmohansingh02-cloud), a video editor. The watch skill is [claude-video](https://github.com/bradautomates/claude-video) by Brad Bonanno.

## License

[MIT](LICENSE)
