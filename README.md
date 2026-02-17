# /start — Claude Code Skill

A Claude Code skill that loads project context at the start of a conversation.

## What it does

When you run `/start`, Claude will:

1. Read `.claude/CLAUDE.md` for project context, conventions, and architecture
2. Read `README.md` for public documentation
3. Read `CHANGELOG.md` for version history
4. Summarize what's new or relevant

## Installation

### Option 1: Copy to your project (recommended)

Copy the `.claude/skills/start/` folder to your project:

```bash
mkdir -p .claude/skills/start
curl -o .claude/skills/start/SKILL.md https://raw.githubusercontent.com/jasonschulke/claude-code-skill-start/main/.claude/skills/start/SKILL.md
```

### Option 2: Copy to personal skills

For use across all projects:

```bash
mkdir -p ~/.claude/skills/start
curl -o ~/.claude/skills/start/SKILL.md https://raw.githubusercontent.com/jasonschulke/claude-code-skill-start/main/.claude/skills/start/SKILL.md
```

## Usage

```
/start
```

## Prerequisites

For best results, your project should have:

- `.claude/CLAUDE.md` — Project context for Claude
- `README.md` — Project documentation
- `CHANGELOG.md` — Version history

## License

MIT
