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

## Wayfinding operations

- The map is one Linear issue labeled `wayfinder:map` in the project; tickets
  are sub-issues of the map.
- Ticket types are labels: `wayfinder:research`, `wayfinder:prototype`,
  `wayfinder:grilling`, `wayfinder:task`.
- Blocking uses Linear's native blocked-by relations.
- Frontier = open sub-issues of the map, unassigned, with no open blockers.
- Resolution: answer as a comment on the ticket, state Done, one-line pointer
  appended to the map's "Decisions so far".
