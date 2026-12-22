# devloop

A traffic light in the Mac menu bar that shows every open development loop
(**Jira ticket → agent session → PR**) and lets you close it explicitly.

## Why

With agents (Claude Code and the like) we run more work in parallel: we used to handle
1–2 tickets at a time, now it is 4–6, with open sessions and half-finished PRs. That
causes:

- **Attention fog:** you lose track of what state each thing is in.
- **Open loops:** work never quite gets closed, so it never frees the mental space it
  takes up.

devloop takes those loops out of your head and puts them in plain sight, so that closing
them becomes a deliberate gesture.

## Initial spec (v0)

### Scope

- Runs locally on the maintainers' Macs. Not packaged for distribution (yet).
- Includes a **demo mode** with made-up data.
- **Tool-agnostic:** it does not depend on Orca or on any specific agent. Today we use
  Claude Code; tomorrow it could be something else.
- **Out of scope:** deployment. In our workflow, a closed ticket is a deployed ticket.

### Platform

- [SwiftBar](https://github.com/swiftbar/SwiftBar) plugin (`brew install swiftbar`): a
  script prints the menu and SwiftBar refreshes it every X seconds.
- Script language: to be decided (proposal: TypeScript with Bun/Node, or Python).
- The logic could later be reused in a native app (`MenuBarExtra` in Swift).

### Model: the git branch is the backbone

Everything is linked through the branch, the only thing every tool has in common.

| Link | How |
|---|---|
| Session → branch | Claude Code stores each session in `~/.claude/projects/<folder>/<id>.jsonl`; each line carries `cwd` and `gitBranch`. |
| Branch → ticket | The key is part of the branch name: `feat/demo-104-…` → `DEMO-104`. |
| Branch → PR | `gh pr list --head <branch> --state all --json number,state,isDraft,mergedAt,url` |
| Ticket status | Jira REST API with a token (`JIRA_EMAIL` + `JIRA_API_TOKEN`). |

**Required convention:** one branch per ticket, with the key in its name.

### Pluggable sources

Each source is a piece with the same interface, so it can be swapped or extended:

- **Agent sessions:** Claude Code first (opencode or others later).
- **Tickets:** Jira.
- **PRs:** GitHub through `gh`.

### Is the session still open?

The `.jsonl` file exists even after the session is closed. Two options (to be decided):

1. **Live processes:** look for `claude` processes and their working directory
   (`lsof`/`ps`). Quick to build, more fragile.
2. **Claude Code `SessionStart`/`SessionEnd` hooks** that write the state to a file (e.g.
   `~/.devloop/sessions.json`). More reliable, but needs setup.

### States per column

| Column | Values |
|---|---|
| Ticket (Jira) | In progress · Closed |
| Session | Open · Closed |
| PR | No PR · Draft · Open · Merged |

### Traffic light per row

| Colour | Meaning | Example |
|---|---|---|
| 🟡 In progress | Consistent ongoing work | Ticket in progress, session open, draft PR |
| 🔴 Inconsistent | Something was left unclosed | PR merged but ticket in progress; ticket closed but session open |
| 🟢 Aligned | Everything closed: ticket closed, PR merged, session closed | Ready to **Close loop** |

Example panel (made-up data):

```
DEMO-104  In progress  Open    Draft   🟡 In progress
DEMO-103  In progress  Closed  Merged  🔴 Ticket not closed
DEMO-102  Closed       Open    Merged  🔴 Leftover session
DEMO-101  Closed       Closed  Merged  🟢 Ready → [Close loop]
```

### "Close loop"

- A **manual** menu action on green rows. This is on purpose: closing a loop should
  be a deliberate act.
- When clicked, the row disappears from the panel (the key is saved in a local file of
  closed loops, e.g. `~/.devloop/closed.json`).
- Each row links to the ticket, the PR and the session folder.

### Configuration

A local file outside the repo (tokens are never committed):

```env
JIRA_BASE_URL=https://<org>.atlassian.net
JIRA_EMAIL=...
JIRA_API_TOKEN=...
REFRESH_SECONDS=60
```

### Known risks

- Branches without a ticket key cannot be linked to Jira (show them separately or ignore
  them).
- Several sessions on the same branch: group them into one row.
- Jira API limits: cache the status between refreshes.

### Demo mode

Shows how devloop works without exposing real tickets, sessions, branches or PRs.

- Sessions, tickets and PRs come from a file of made-up data. The traffic light and
  "Close loop" run the real logic.
- It makes no calls to Jira or GitHub, and row links do not open real pages.
- It can be reset, so closed rows come back.

## Open decisions

- [ ] Script language.
- [ ] How to detect open sessions (processes vs. hooks).
- [ ] Final name (devloop is provisional).
