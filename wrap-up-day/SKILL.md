---
name: wrap-up-day
description: >-
  Summarize the day's Claude Code sessions and update Notion daily notes.
  Use when asked to "wrap up", "end of day", "summarize my day", "daily summary",
  "what did I do today", or similar requests for daily work recaps.
---

# Daily Summary

Generate a narrative summary of today's work from Claude Code session logs, then write it to a daily notes database.

## Configuration

This skill is written to work with a **Notion database** via the **Notion MCP server**, but you can adapt it to whatever daily-log backend you prefer.

If using Notion, set these values:

| Placeholder | What to put |
|-------------|-------------|
| `DAILY_NOTES_DATA_SOURCE_ID` | Notion data source ID for your Daily Notes database (get it from the `<data-source>` tag when you fetch the database) |

Additional configuration:

| Setting | What to put |
|---------|-------------|
| Project directories | Your `~/.claude/projects/` subdirectories (see Step 1) |
| GitHub repos | Your org/repo(s) for PR cross-referencing |
| Local timezone | Your timezone for converting UTC timestamps |
| Title format | Default: `{Mon} W{weekOfMonth} • {DayName}` (e.g., "Mar W1 • Mon"). Week numbers are 1-indexed within the month, weeks start Sunday. |

## Step 1 — Collect Sessions

Scan JSONL files across all project directories in `~/.claude/projects/`.

**Project directories** (customize to match your setup):
```
~/.claude/projects/<your-project-dirs>/*.jsonl
```
Pattern: `~/.claude/projects/*/*.jsonl` — **exclude** `*/subagents/*.jsonl`.

For each file:
1. Read the first few lines to extract a `timestamp` field
2. Convert from UTC to your local timezone before filtering
3. Default target date is **today** unless the user specifies otherwise
4. Extract: `sessionId`, `gitBranch`, time range (first/last timestamp), count of `type: "user"` messages
5. **Skip** trivial sessions (fewer than 3 user messages)
6. **Deduplicate** by `sessionId` — a single session may span multiple JSONL files; merge their data (combine timestamps, sum user message counts)
7. Group by project directory (repo)

Use a Bash script with `python3` for parsing — it handles JSON/datetime natively.

## Step 2 — Extract Conversation Content

For each qualifying session, extract content for summarization:

**What to extract:**
- **User messages** (`type: "user"`) — the `message.content` field (string or array of content blocks)
- **Assistant text blocks** (`type: "assistant"`) — only content blocks with `"type": "text"`
- **URLs shared by user** — articles, tweets, PR links (distinct signal type: reference material)
- **Git branch** from top-level `gitBranch` field

**Strip system noise** from user messages before summarizing. Remove these patterns:
- `<system-reminder>...</system-reminder>`
- `<local-command-caveat>...</local-command-caveat>`
- `<local-command-stdout>...</local-command-stdout>`
- `<command-name>...</command-name>`
- `<command-args>...</command-args>`
- `<command-message>...</command-message>`

**Context window management:**
- Truncate each message to 500 characters
- Cap at first 20 messages per session
- For sessions with 20+ messages, also grab the last 5 messages to capture conclusions

## Step 3 — Cross-Reference with GitHub PRs

Auto-discover repos from project directory names. Parse the repo name from the project directory path.

For each discovered repo, run:
```bash
gh pr list --repo <org>/<repo> --author @me --state all --json number,title,url,headRefName,createdAt,updatedAt,state
```

Filter to PRs created or updated on the target date. Match PRs to sessions via branch name.

## Step 4 — Check Memory and Plans

Read context files that inform the Tomorrow section and provide narrative framing:

- `~/.claude/projects/*/memory/MEMORY.md` — ongoing work context
- Planning docs directories, if they exist
- Any other memory files referenced from MEMORY.md

Skim these for active workstreams, blockers, and planned next steps.

## Step 5 — Generate Summary Draft

Using all collected data, generate a summary with these sections:

```
### Eng (or whatever grouping emerges)

**[Theme]** — Narrative framing of why this work happened
- PR [#N](url) — What it does
- PR [#N](url) — What it does
- Non-PR work (docs cleanup, investigation, etc.)

### Learnings
- Insights from conversational sessions that didn't produce PRs

### Tomorrow
- Suggested next steps from plans, open PRs, and session context

### Blocked
- Anything deduced from sessions (or empty if none found)

### General
- Non-engineering observations, articles read, tooling notes
```

**Key principles:**
- **Narrative voice**: Frame work thematically, not chronologically. Explain the "why" connecting deliverables.
- **PRs as first-class bullets**: Each PR gets its own line with link and one-line description.
- **Preserve reference material**: URLs/articles the user shared stay in the output.
- **Non-PR work is still work**: Docs cleanup, investigations, learning conversations all get captured.
- **Omit empty sections**: If there are no learnings or blockers, leave the section out entirely.

**Notion page mentions:** Search Notion for task pages matching PR titles, branch names, or task IDs. Use `<mention-page url="..."/>` links where found; use plain text where not.

## Step 6 — Interactive Review

Present each section one at a time to the user using `AskUserQuestion`:

1. Show **Deliverables** (the themed engineering sections) — ask: "Anything missing or to adjust?"
2. Show **Learnings** — ask: "Anything to add?"
3. Show **Tomorrow** — ask: "Does this look complete? Anything to add or reprioritize?"
4. Show **Blocked** — ask: "Any blockers I missed?"
5. Show **General** — ask: "Anything else?"

After each answer, incorporate feedback into the draft. Skip review for sections the user confirms are fine.

## Step 7 — Reconcile with Yesterday

After the draft is finalized (ground truth of what actually happened), fetch the previous daily note as a sanity check.

1. Query for the most recent entry before today:
   ```
   SELECT url, "Title" FROM "collection://<DAILY_NOTES_DATA_SOURCE_ID>"
   WHERE "date:Date:start" < '{TODAY_YYYY-MM-DD}'
   ORDER BY "date:Date:start" DESC LIMIT 1
   ```
   Fetch its page content via `notion-fetch`.
2. Compare yesterday's **Tomorrow** section against today's draft:
   - Items from yesterday's Tomorrow that were completed today — good, no action needed
   - Items from yesterday's Tomorrow that don't appear in today's draft — flag these to the user: "Yesterday you planned to do X but I didn't find evidence of it today. Did it happen, get deferred, or become irrelevant?"
   - Items in today's draft that weren't anticipated yesterday — fine, just note as context
3. Present any divergences to the user and ask them to resolve before writing

This step is a **check**, not a guide — the draft was already built from session ground truth. The goal is to catch dropped threads, not to shape the narrative.

## Step 8 — Write to Notion

### Daily Notes Database
- Data source: `collection://<DAILY_NOTES_DATA_SOURCE_ID>`
- Properties: `Title` (title), `Date` (date)

### Finding or Creating Today's Entry

Query the database for today's date:
```
SELECT url, "Title" FROM "collection://<DAILY_NOTES_DATA_SOURCE_ID>"
WHERE "date:Date:start" = '{YYYY-MM-DD}'
```

If an entry exists, use `notion-update-page` with `replace_content` to write the summary.
If no entry exists, use `notion-create-pages` with the data source as parent.

### Title Format
`{Mon} W{weekOfMonth} • {DayName}` — e.g., "Mar W1 • Sun", "Mar W1 • Mon"

Week number is within the month (1-indexed). Weeks start on **Sunday**:
- Days 1-7 with Sunday in them = W1
- The week containing the first Sunday of the month starts W1

Day names: Sun, Mon, Tue, Wed, Thur, Fri, Sat

### Content Format
Use Notion-flavored Markdown (see `notion://docs/enhanced-markdown-spec`). Key syntax:
- `### Heading` for section headers
- `- bullet` for list items
- `**bold**` for emphasis
- `[link text](url)` for links
- `<mention-page url="..."/>` for Notion page references

After writing, confirm with the user that the page looks correct.

## JSONL File Format Reference

Each line is JSON with these fields:
- `type`: `"user"` | `"assistant"` | `"progress"` | `"file-history-snapshot"` | `"queue-operation"`
- `timestamp`: ISO-8601 UTC (top-level field, not inside `message`)
- `sessionId`: UUID
- `gitBranch`: string
- `cwd`: working directory path
- `message.content`: string or array of content blocks

Content block types (when `message.content` is an array):
- `{"type": "text", "text": "..."}` — readable content
- `{"type": "tool_use", "name": "...", ...}` — skip for summarization
- `{"type": "tool_result", ...}` — skip for summarization
- `{"type": "thinking", ...}` — skip for summarization
