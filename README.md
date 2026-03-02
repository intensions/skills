# Claude Code Skills

Claude Code skills for daily work journaling and PR tracking.

## Skills

### `start-day`
Pulls up your most recent daily note (planned work + blockers), cross-references open PRs and memory files, and presents a morning agenda. Read-only — no writes.

### `wrap-up-day`
Scans the day's Claude Code session logs, cross-references GitHub PRs and planning docs, generates a themed narrative summary with interactive review, and writes it to your daily notes database.

### `pr-queue`
Shows open PRs you've authored (with review status labels) and PRs awaiting your review. Used standalone or called by `start-day`.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [Notion MCP server](https://github.com/makenotion/notion-mcp-server) configured in Claude Code
- A Notion database for daily notes (with `Title` and `Date` properties)
- `gh` CLI authenticated for PR cross-referencing

## Installation

Copy the skill directories into your Claude Code skills folder:

```bash
cp -r start-day ~/.claude/skills/
cp -r wrap-up-day ~/.claude/skills/
cp -r pr-queue ~/.claude/skills/
```

Then update the `<DAILY_NOTES_DATA_SOURCE_ID>` placeholders in each `SKILL.md` with your Notion database's data source ID. You can find this by fetching your database with the Notion MCP server and looking for the `<data-source url="collection://...">` tag.

## Usage

In Claude Code:

- `/start-day` — Orient your morning
- `/wrap-up-day` — Summarize your day and write it to Notion
- `/pr-queue` — See your authored PRs and review requests
