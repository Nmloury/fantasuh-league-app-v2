# ADR-0003: Scheduled jobs on GitHub Actions; Railway dropped; Yahoo token stored in Postgres

Date: 2026-08-01
Status: accepted

## Decision

All scheduled work (nightly in-season sync, post-game/weekly publish runs,
manually-dispatched historical backfills) runs as GitHub Actions workflows on
the private repo. Railway is removed from the architecture. The Yahoo OAuth
token lives in Postgres (or Supabase Vault), read and written back by each
job run; GitHub secrets hold only static credentials (Supabase, LLM API).

## Context

- GH Actions free tier (2,000 min/month private) covers the workload at $0
  vs ~$2-6/month for Railway cron; it also removes a vendor and the unresolved
  Railway promo question.
- The commissioner already ran this exact pattern (uv + Python workflow) for
  the 2025 season.
- The old app's failure mode: Yahoo rotates refresh tokens, and a token
  materialized from a static GitHub secret on an ephemeral runner eventually
  goes stale (see docs/research/yahoo-api.md). Persisting the token in the
  database survives runners and requires no secret-rotation automation.

## Alternatives considered

- Railway cron-only (the platform research's default shape): ~$2-6/month,
  slightly more predictable cron timing, but another vendor for no capability
  we need.

## Consequences and tradeoffs

- GH cron is best-effort (late starts, occasional skips). Mitigation, required
  by the brief anyway: freshness monitoring keyed on "last successful sync,"
  alerting the commissioner, rather than trust in the schedule.
- Backfills fit the 6-hour job limit and run via workflow_dispatch.
- Job code stays a plain container/uv project, so moving to Railway later is
  cheap if cron flakiness ever materially bites.

## Revisit if

- GH cron reliability proves insufficient for post-game publishes, or
- Job runtime needs exceed free-tier minutes or the 6-hour cap.
