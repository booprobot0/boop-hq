# Boop Ops Procedure (board-first async work)

This procedure exists to prevent "where did that go?" in async agent work.

## Source of truth
The **Boop Ops** GitHub Project is canonical.
Chat is a notification surface; the board is the ledger.

## When to create a card
Create a Boop Ops item when:
- starting any non-trivial research/build/admin task (> ~10 minutes or produces an artifact)
- spawning a coding agent session
- opening a PR / repo for a new project

## Required fields
Each item should include:
- a short title that names the artifact or outcome
- a body that includes: intent, current state, next action, and links/paths to artifacts
- **Boop Lane** set appropriately

## State machine
### Start
- Create item
- Set **Boop Lane = Doing**
- Add: how to verify success / what artifact will exist

### Blocked
- Set **Boop Lane = Blocked**
- Body must include the *exact question* needed to proceed

### Done
- Set **Boop Lane = Done**
- Attach artifact links (repo URL, PR URL, file path, dashboard URL)

### Shipped
- Set **Boop Lane = Shipped**
- Add link to the Discord message / deployment / release

## Notification policy
When an item hits **Done** (or a major milestone), Boop must send Ben a short Discord update with:
- what shipped
- link(s)
- the next decision point (if any)

## Automation notes
We use `gh project …` commands. Token must include scopes: `project` and `read:project`.
