# Issue Tracker: Linear

Issues live in Linear: team "Nehemiah Loury", project "Fantasuh League App
Rebuild". Agents operate Linear through the Linear MCP tools in their session.
If no Linear tools are available, stop and ask the user; do not fall back to
GitHub Issues or local markdown.

PRs as a request surface: off (private solo repo).

## Operations

- Create: save_issue with team, project, title, Markdown body, labels.
- Fetch: get_issue by identifier (includeRelations: true to see blockers);
  list_issues filtered by project/label/state for queries.
- Claim: assignment IS the claim. save_issue with assignee "me" BEFORE any
  work; an open, unassigned issue is unclaimed.
- Block / relate: native relations via save_issue blockedBy / blocks /
  relatedTo (append-only; remove* fields to undo).
- Comment: save_comment with issueId.
- Close: save_issue with state "Done" ("Canceled" for ruled-out work).
- Statuses (Backlog/Todo/In Progress/In Review/Done/Canceled/Duplicate) are
  workflow states. Triage roles are labels and never map to statuses.

## Delegation to implementation agents (Codex)

Planning sessions (Claude) own architecture, ADRs, issue decomposition,
requirement quality, cross-issue consistency, and milestone review. Codex
Cloud is the primary implementation agent for routine build work. Linear is
the durable source of truth; never treat either agent's conversation history
as essential project state.

Vocabulary mapping — do NOT create parallel labels; these concepts already
exist here:

| Codex-workflow term | This repo's construct                                  |
| ------------------- | ------------------------------------------------------ |
| codex-ready         | `ready-for-agent` label + status Todo + no open blockers |
| needs-human         | `ready-for-human` label                                |
| needs-design        | `needs-triage` or `needs-info` label                   |
| blocked             | native blocked-by relations only (never a label)       |
| in-progress         | status In Progress                                     |
| needs-review        | status In Review                                       |

Delegation rules:

- Delegate by setting the issue's `delegate` field to Codex (the human
  assignee stays the accountable owner). Use the `delegate` field ONLY —
  adding an `@codex` comment as well spawns a second independent session
  that redoes the whole task and produces divergent commits (observed
  2026-08-02 on NEH-16). Reserve `@codex` comments for follow-up
  instructions within an already-running session.
- Delegation instructions should state: implement in
  `Nmloury/fantasuh-league-app-v2`, follow AGENTS.md and the acceptance
  criteria, run every validation command in the issue, **push a branch and
  open a PR** (work left only in the sandbox is lost), and report unmet
  criteria or assumptions honestly rather than claiming completion.
- **Verify acceptance criteria against the repository, never against the
  agent's self-report.** Codex has reported "all acceptance criteria are
  met" while the PR criterion was unmet. Check `gh pr list` and the actual
  diff before accepting.
- Codex Cloud's environment must have this repo linked with push
  credentials; without a configured git remote its sandbox commits go
  nowhere.
- The repository is `Nmloury/fantasuh-league-app-v2`. Never delegate work
  against `Nmloury/fantasuh-league-app` (read-only prior app).
- Never delegate an issue with open blockers, without `ready-for-agent`, or
  missing template sections below.
- Codex posts progress and results on the issue; review happens on the PR
  with the issue moved to In Review. Substantial rework goes back to the
  issue as new requirements — reviewers do not silently rewrite the work.

## Implementation issue template

An implementation issue must contain these sections before it may carry
`ready-for-agent`:

- **Objective** — the outcome, one paragraph.
- **Context** — product and technical background; links to the spec, ADRs,
  and domain terms involved.
- **Requirements** — what must be true when done.
- **Non-goals** — explicit scope boundaries.
- **Acceptance criteria** — checkable, exhaustive.
- **Dependencies** — native blocking relations wired, plus any soft context.
- **Likely affected areas** — files/modules expected to change (conflict
  avoidance for parallel work).
- **Validation commands** — the exact commands to run (lint, type-check,
  tests, build) and what must pass.
- **Constraints** — relevant ADRs or invariants the change must respect.

Issues should be tracer-bullet vertical slices demonstrable on their own,
not layer tickets ("database", "frontend").

## Wayfinding operations

- The map is one Linear issue labeled `wayfinder:map` in the project; tickets
  are sub-issues of the map.
- Ticket types are labels: `wayfinder:research`, `wayfinder:prototype`,
  `wayfinder:grilling`, `wayfinder:task`.
- Blocking uses Linear's native blocked-by relations.
- Frontier = open sub-issues of the map, unassigned, with no open blockers.
- Resolution: answer as a comment on the ticket, state Done, one-line pointer
  appended to the map's "Decisions so far".
