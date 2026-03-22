# Workflow Plugins Marketplace

Knowledge management and workflow automation plugins for Claude Code.

## Installation

Add this marketplace to Claude Code:

```bash
/plugin marketplace add 21-BreakinCode/workflow-plugins-marketplace
```

## Available Plugins

### autoimprove-agents

**Description:** Modular CLAUDE.md architecture + project/cross-project knowledge base + self-improvement loop for agents.

**Install:**
```bash
/plugin install autoimprove-agents@workflow-plugins-marketplace
```

**What you get:**
- `/autoimprove-agents:setup` — interactive first-time configuration
- `/autoimprove-agents:init` — set up modular CLAUDE.md in any project
- `/autoimprove-agents:sync-kb` — capture session learnings to project KB
- `/autoimprove-agents:review-kb` — review and archive stale KB entries
- `/autoimprove-agents:self-improve` — review and apply agent instruction improvements
- Cross-project knowledge agent for surfacing patterns across all projects
- Optional NotebookLM integration for queryable knowledge stores

**Repository:** https://github.com/21-BreakinCode/autoimprove-agents

---

### zettelkasten-capture

**Description:** Transform Claude session output into structured Obsidian Zettelkasten draft notes with excalidraw stubs.

**Install:**
```bash
/plugin install zettelkasten-capture@workflow-plugins-marketplace
```

**What you get:**
- Automatic draft note generation in Obsidian inbox after each session
- Excalidraw stub creation when architectural topics are detected
- `/zettelkasten-capture:setup` — configure Obsidian vault path
- `/zettelkasten-capture:finalize` — promote drafts to permanent notes
- `/zettelkasten-capture:push-to-kb` — sync notes to project KB (requires autoimprove-agents)

**Soft dependencies:** session-learner, autoimprove-agents (both optional)

**Repository:** https://github.com/21-BreakinCode/zettelkasten-capture

---

### session-learner

**Description:** Session memory persistence, git-aware context injection, strategic compact suggestions, and /take-away reflections.

**Install:**
```bash
/plugin install session-learner@workflow-plugins-marketplace
```

**What you get:**
- Automatic session memory saved to `~/.claude/sessions/`
- Git-aware context injection (detects codebase changes between sessions)
- Strategic `/compact` suggestions after configurable tool-call threshold
- Pre-compact annotation of session files
- `/session-learner:take-away` — reflect on session learnings and Zettelkasten card suggestions

**Configuration:** Set `CLAUDE_SESSION_LEARNER_GIT_MODE`, `CLAUDE_SESSION_LEARNER_COMPACT_THRESHOLD`, `CLAUDE_SESSION_LEARNER_MAX_AGE_DAYS` in `~/.zshrc`

**Optional dependency:** `jq` (for full transcript parsing)

**Repository:** https://github.com/21-BreakinCode/session-learner

---

## Marketplace Structure

```
workflow-plugins-marketplace/
├── .claude-plugin/
│   └── marketplace.json       # Plugin catalog
└── README.md                  # This file
```

## License

MIT License
