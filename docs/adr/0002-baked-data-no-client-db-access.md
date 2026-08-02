# ADR-0002: All page data baked at build time; no client-side database access

Date: 2026-08-01
Status: accepted

## Decision

The build step bakes all page data (HTML plus JSON payloads for interactive
tables). The browser never talks to Postgres/Supabase; no anon key ships to
the client. Postgres is a purely internal warehouse consumed only by the
pipeline and the site build.

## Context

- v1 access model: private link, no login (standing decision).
- A browser-held Supabase anon key would make the readable schema a de facto
  public API for anyone holding the key, defeating the private-link model.
- League data is small; generous precomputation is cheap.

## Alternatives considered

- Client-side Supabase reads with anon key + RLS hardening: enables ad-hoc
  queries from the browser, at the cost of a real security surface (RLS
  design, anon-role audits) that v1 otherwise does not need.

## Consequences and tradeoffs

- Interactive views (sorting, filters, season/manager toggles) work off baked
  JSON + client JS; only non-precomputed ad-hoc queries are impossible.
- Every new view is a pipeline/build change, not an ad-hoc client query.
- The brief's Supabase security checklist (RLS, anon exposure) collapses to
  "the database has no public consumers."

## Revisit if

- Per-manager authentication arrives (would pair Supabase Auth with client
  reads or edge-gating), or
- A feature genuinely needs query shapes we cannot precompute.
