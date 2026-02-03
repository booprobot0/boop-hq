# Boop Ops (GitHub Projects v2) — How to Use It

**Board URL (View 1):** https://github.com/users/booprobot0/projects/2/views/1

This is the canonical async task board. Chat is a notification surface; the board is the ledger.

## What the board is
- A **GitHub Projects v2** project owned by `booprobot0`
- Title: **Boop Ops**
- Used for tracking *everything* that takes > ~10 minutes or produces an artifact

## Columns / Fields (current)
### Status
- Todo
- In Progress
- Done

### Boop Lane (custom)
- Backlog
- Doing
- Blocked
- Done
- Shipped

**Rule of thumb:**
- Use **Boop Lane** for workflow (“Doing/Blocked/Done/Shipped”).
- Use **Status** as a light summary (often mirrors Lane, but doesn’t have to).

## Operating procedure (required)
### 1) When to create a card
Create a Boop Ops item when:
- starting any non-trivial research/build/admin task (> ~10 minutes or produces an artifact)
- spawning a coding agent session (Claude Code, etc.)
- creating a new repo / PR / release

### 2) What every card must contain
In the item body, include:
- **Intent:** what we’re trying to accomplish
- **Current state:** what’s done so far
- **Next action:** the *very next step* (single bullet)
- **Artifacts:** links + local paths

Minimum template:
```md
Intent:
- …

Current:
- …

Next:
- …

Artifacts:
- Repo: …
- Issue/PR: …
- Files: …
```

### 3) State machine
**Start**
- Set **Boop Lane = Doing**
- Set **Status = In Progress** (optional but recommended)

**Blocked**
- Set **Boop Lane = Blocked**
- Add the *exact question* needed to proceed

**Done**
- Set **Boop Lane = Done**
- Set **Status = Done**
- Add artifact links (repo/PR/dashboard/file path)

**Shipped**
- Set **Boop Lane = Shipped**
- Add link to the deployment/release or the confirming message

## How Boop updates the board (automation)
Boop updates the board via the GitHub API using `gh api graphql`.

### Identifiers (as of today)
- Project ID: `PVT_kwHOD2YbW84BOKYY`
- Status field ID: `PVTSSF_lAHOD2YbW84BOKYYzg88eDE`
  - Todo: `f75ad846`
  - In Progress: `47fc9ee4`
  - Done: `98236657`
- Boop Lane field ID: `PVTSSF_lAHOD2YbW84BOKYYzg88eMc`
  - Backlog: `e64d85eb`
  - Doing: `c862e7e8`
  - Blocked: `8b7e5a16`
  - Done: `8b48463c`
  - Shipped: `6838bb3d`

If these fields/options change, re-discover them with GraphQL:
- list projects: `user(login:"booprobot0") { projectsV2 { nodes { id title number } } }`
- list fields: `node(id:"<projectId>") { ... on ProjectV2 { fields { ... } } }`

### Token scopes
The GitHub auth token used by `gh` must have:
- `project` / Projects v2 access
- `read:project` (at minimum)

## Definition of Done
A task is “done” when:
- the primary artifact exists (repo/file/dashboard)
- the card includes links and can be understood without chat history
- Boop Lane is updated (Done/Shipped)

## Common failure modes (and fixes)
- **Done in chat, not on board:** always update the card before saying “done”.
- **Links in the wrong repo:** don’t guess; search project items by title keyword first.
- **Pivoting mid-task:** set `memory/heartbeat-state.json.currentFocus` and stick to it.
