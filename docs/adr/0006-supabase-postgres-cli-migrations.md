# ADR-0006: Supabase-hosted Postgres as internal warehouse; Supabase CLI SQL migrations

Date: 2026-08-01
Status: accepted

## Decision

Postgres stays on Supabase, used purely as an internal warehouse (no client
consumers per ADR-0002). Schema is owned as versioned SQL migration files in
the repo via the Supabase CLI; local development uses `supabase start`
(Dockerized Postgres). Migrations are language-neutral SQL — not
Alembic/ORM-owned — consumed by both the Python pipeline and the TS build.

## Context

- One year of Pro is covered by the Lenny's $300 credit (daily backups
  included); the commissioner knows the platform; agents already operate it
  through a working Supabase MCP connector.
- With no client access, the requirement is "a managed Postgres," which made
  alternatives (notably Neon free tier) genuinely credible.

## Alternatives considered

- Neon free serverless Postgres: $0 indefinitely, but advantages are price
  only — at a moment when the price is already $0 — and switching costs a
  re-setup for no new capability.
- Alembic/Python-owned migrations: couples schema to one language; SQL files
  are boring and shared.

## Consequences and tradeoffs

- Plain-Postgres portability (pg_dump) keeps exit cost near zero.
- Decision point recorded for ~Aug 2027 when credits lapse: downgrade to
  Free (fine at this scale; requires a year-round weekly ping job to prevent
  free-tier pausing, and scripted pg_dump backups — non-negotiable after the
  2026-08 data loss) or pay $25/month against the $20 ceiling.

## Revisit if

- Credit lapse arrives (scheduled decision point), or
- Supabase free-tier terms change, or the pipeline outgrows the tier limits.
