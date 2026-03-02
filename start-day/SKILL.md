---
name: start-day
description: >-
  Pull up yesterday's plan and blockers to orient the start of the day.
  Use when asked to "start my day", "what's on my plate", "morning standup",
  "what should I work on today", or similar requests for daily planning.
---

# Start Day

Read-only skill. Fetches the most recent daily note and presents the planned work and blockers so the user can orient their day.

## Configuration

This skill is written to work with a **Notion database** via the **Notion MCP server**, but you can adapt it to whatever daily-log backend you prefer.

If using Notion, set these values:

| Placeholder | What to put |
|-------------|-------------|
| `DAILY_NOTES_DATA_SOURCE_ID` | Notion data source ID for your Daily Notes database (get it from the `<data-source>` tag when you fetch the database) |
| `gh pr list --repo` repos | Your GitHub org/repo(s) |

## Step 1 — Fetch Previous Entry

Query the Daily Notes database for the most recent entry:
```
SELECT url, "Title", "date:Date:start" FROM "collection://<DAILY_NOTES_DATA_SOURCE_ID>"
ORDER BY "date:Date:start" DESC LIMIT 1
```

Fetch its full page content via `notion-fetch`.

## Step 2 — Extract Relevant Sections

From the previous entry's content, pull out:
- **Tomorrow** — planned next steps
- **Blocked** — unresolved blockers

If neither section exists (e.g., entry was never populated by wrap-up-day), say so and skip to Step 3.

## Step 3 — Check for Fresh Context

Supplement with quick checks:
- Open PRs: `gh pr list --repo <org>/<repo> --author @me --state open --json number,title,url,headRefName`
- Repeat for additional repos the user works in
- Memory files: skim `~/.claude/projects/*/memory/MEMORY.md` for active workstreams
- Planning docs: skim planning directories if they exist

Surface anything relevant that wasn't in the previous entry's Tomorrow section (e.g., a PR that got review comments overnight, a new blocker mentioned in memory).

## Step 4 — Present the Agenda

Format the output as a concise agenda:

```
## Today's Plan

From {previous entry title} ({date}):

### Carry-forward
- Item from yesterday's Tomorrow
- Item from yesterday's Tomorrow

### Blocked
- Blocker from yesterday (if any)

### Also on your radar
- Open PR #N needs review comments addressed
- (anything from Step 3 not already covered)
```

Ask the user: "Does this look right? Anything to add or reprioritize?"

This is **read-only** — no Notion writes. The `wrap-up-day` skill handles creating and populating today's entry at end of day.
