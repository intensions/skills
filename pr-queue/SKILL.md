---
name: pr-queue
description: >-
  Show open PRs you authored and PRs awaiting your review.
  Use when asked to "show my PRs", "PR status", "my pull requests",
  "review queue", "check my reviews", or similar requests.
---

# PR Queue

Show the user's full PR picture: what they've sent out and what's waiting for their review.

## Configuration

Set these values for your repos:

| Placeholder | What to put |
|-------------|-------------|
| `<org>/<repo>` | Your GitHub org/repo(s) — duplicate the queries for each repo you work in |

## Step 1 — Gather PRs

Run all queries in parallel (duplicate per repo):

**Authored (outgoing):**
```bash
gh pr list --repo <org>/<repo> --author @me --state open \
  --json number,title,url,headRefName,reviewDecision,reviewRequests,latestReviews,isDraft
```

**Review requested (incoming):**
```bash
gh pr list --repo <org>/<repo> --search "review-requested:@me" --state open \
  --json number,title,url,author,additions,deletions,isDraft,createdAt
```

## Step 2 — Present Results

### Authored PRs

For each authored PR, derive a status label:

| Condition | Label |
|-----------|-------|
| `isDraft` is true | **Draft** |
| `reviewDecision` = `APPROVED` and `reviewRequests` is empty | **Approved — ready to merge** |
| `reviewDecision` = `APPROVED` and `reviewRequests` has entries | **Approved (bot/partial) — awaiting review from {names}** |
| `reviewDecision` = `REVIEW_REQUIRED` and `latestReviews` has human `CHANGES_REQUESTED` | **Changes requested by {name}** |
| `reviewDecision` = `REVIEW_REQUIRED` and `latestReviews` has only bot reviews or is empty | **Awaiting review** |
| `reviewDecision` = `CHANGES_REQUESTED` | **Changes requested by {name}** |

Bot authors (e.g. `claude`, `chatgpt-codex-connector`) don't count as human reviews.

```
## Your PRs

| URL | Title | Status |
|-----|-------|--------|
| https://github.com/org/repo/pull/123 | Add caching layer | Approved — ready to merge |
| https://github.com/org/repo/pull/456 | Fix auth flow | Awaiting review |
```

### Review Requests

```
## Awaiting Your Review

| URL | Title | Author | Size | Created |
|-----|-------|--------|------|---------|
| https://github.com/org/repo/pull/789 | Add tracing | teammate | +442/-21 | today |
```

Size = `+{additions}/-{deletions}`. Note draft PRs separately if any exist.

If either section is empty, say so in one line (e.g., "No PRs awaiting your review.").
