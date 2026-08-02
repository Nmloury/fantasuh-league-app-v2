# ADR-0008: Observability and backups sized for a hobby app

Date: 2026-08-01
Status: accepted

## Decision

Four mechanisms, nothing heavier:

1. `ingestion_runs` table in Postgres: every job run records start/end,
   status, per-entity row counts, and errors. Source of truth for freshness.
2. Baked status page on the site (private by the same obscurity as the rest):
   last successful sync, last publish, row-count deltas, days-since-backup,
   rendered from that table at build time.
3. GitHub Actions native failure emails, plus a weekly freshness-watchdog
   workflow that deliberately fails when the last successful sync exceeds a
   threshold — converting silent cron skips into loud notifications.
4. Backups: nightly `pg_dump` (compressed) uploaded as a GitHub Actions
   artifact with `retention-days: 30`, alongside Supabase Pro's daily backups
   during the credit year. When Pro lapses, the already-battle-tested dump
   script becomes primary.

## Context

- Two silent failures were discovered in one day during planning: the old
  app's CI auth had died unnoticed, and the old database was lost to
  free-tier pausing with no backups. The failure modes that matter here are
  "data stopped flowing" and "data got lost."
- GitHub free plan includes 500 MB Actions artifact storage on private
  repos; a compressed league dump is single-digit MB, so 30-day retention
  stays comfortably under quota at $0. Status page tracks dump size; if
  quota is ever threatened, shorten retention or rotate weekly.

## Alternatives considered

- Sentry / uptime monitors / metrics dashboards: ceremony for a static site
  plus two cron jobs serving 12 people.

## Revisit if

- Artifact storage approaches quota, or
- Failure modes appear that the watchdog + status page cannot surface.
