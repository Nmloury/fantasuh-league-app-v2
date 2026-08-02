# Fantasuh League App v2

Ground-up rebuild of a private fantasy football league companion app for a
12-team Yahoo league (half-PPR, superflex since 2025, $200 auction, FAAB)
running since 2020. League analytics, history and record book, weekly
editorial content, and commissioner tools. ~12 users, mobile-first,
distributed through the league WhatsApp group.

## Authoritative references

- Planning brief (authoritative for scope and process):
  https://app.notion.com/p/3af74c6efb2a81a18047e0da3f287d7c
- Prior application (read-only evidence; never modify):
  https://github.com/Nmloury/fantasuh-league-app

## Current phase: planning

No production code until the commissioner approves: product brief, MVP set,
data feasibility, domain model, metric definitions, architecture, security
approach, AI editorial boundaries, WhatsApp strategy, and the implementation
issue tree. Small throwaway experiments are allowed only to answer a clearly
stated feasibility or design question.

## Standing decisions

- v1 access model: private link, no login.
- Budget: <= $20/month steady-state; exceeding it needs explicit justification.
- WhatsApp: prefer sanctioned automation if reliable; fall back to
  commissioner-review-then-share.
- Live before the 2026 draft is desirable, not a hard gate.
- Deterministic facts before generated prose; explainable metrics over opaque
  composite scores; distinguish draft-time knowledge from hindsight.

## Agent skills

### Issue tracker

Linear (team "Nehemiah Loury", project "Fantasuh League App Rebuild") via the
Linear MCP tools. See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical labels, verbatim. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `CONTEXT.md` + `docs/adr/` at the repo root. See
`docs/agents/domain.md`.
