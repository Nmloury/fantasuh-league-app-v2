# ADR-0004: Astro frontend with React islands, TypeScript throughout

Date: 2026-08-01
Status: accepted

## Decision

The site is built with Astro in static-output mode. Interactive components
(sortable tables, charts, toggles) are React islands. TypeScript everywhere.

## Context

- ADR-0001/0002 commit to a fully static, baked-data publication.
- Mobile-first readability is a product principle; Astro ships zero JS by
  default and hydrates only islands.
- Implementation will be done largely by coding agents (Claude/Codex); React
  is the most agent-trodden UI ecosystem, and the islands model confines the
  fiddly interactive code to React while the framework's defaults (content
  collections, static routing) match the editorial-publication shape.

## Alternatives considered

- Next.js `output: 'export'`: maximum agent familiarity, but a server-first
  framework stripped of its server — image handling and framework defaults
  fight the static commitment.
- SvelteKit static: capable, but less agent-mainstream than either option
  with no offsetting advantage here.

## Consequences and tradeoffs

- Astro is a notch less universally known than Next/React; mitigated by
  React islands carrying the genuinely complex UI.
- Charts/tables should be chosen as client-side island components; data
  arrives as baked JSON per ADR-0002.

## Revisit if

- Agent-authoring friction with Astro proves material in practice, or
- The product pivots away from the static publication model (would reopen
  ADR-0001 first).
