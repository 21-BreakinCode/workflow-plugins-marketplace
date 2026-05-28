# workflow-plugins-marketplace — DEPRECATED

> **This marketplace has moved to [21-BreakinCode/cc-plugins](https://github.com/21-BreakinCode/cc-plugins).**

All five plugins now live in a single monorepo: `cc-plugins`. This repo is kept only so existing installs (`/plugin marketplace add 21-BreakinCode/workflow-plugins-marketplace`) continue to work — the plugin sources here have been rewritten to proxy to `cc-plugins` via `git-subdir`.

## Recommended action

Switch to the new marketplace:

```bash
/plugin marketplace remove workflow-plugins-marketplace
/plugin marketplace add 21-BreakinCode/cc-plugins
```

Then install plugins from the new marketplace:

```bash
/plugin install autoimprove-agents@cc-plugins
/plugin install zettelkasten-capture@cc-plugins
/plugin install session-learner@cc-plugins
/plugin install autoresearch@cc-plugins
/plugin install remotion-maker@cc-plugins
```

## What's in cc-plugins

| Plugin | Description |
| --- | --- |
| `autoimprove-agents` | Modular CLAUDE.md + project/cross-project KB + self-improvement loop |
| `zettelkasten-capture` | Session output → Obsidian Zettelkasten draft notes + excalidraw stubs |
| `session-learner` | Session memory, git-aware context, compact suggestions, take-away, /digest |
| `autoresearch` | Iterative improvement loop with eval-driven keep/discard + live dashboard |
| `remotion-maker` | Generate Remotion videos with consistent style + multi-tier verification |

This repository will be archived shortly. New issues, PRs, and releases happen at [cc-plugins](https://github.com/21-BreakinCode/cc-plugins).
