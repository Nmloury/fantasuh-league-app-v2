# ADR-0001: Static-first publication, no always-on server

Date: 2026-08-01
Status: accepted

## Decision

The app is built as a statically-generated site on a free edge host. A
scheduled Python pipeline (ingest -> metrics -> editorial generation) writes
to Postgres as the canonical store and triggers a site rebuild that bakes
current data into pages. No server process runs between visits.

## Context

- 12 users, weekly-editorial cadence (nightly + post-game publishes).
- Budget ceiling $20/month total including LLM spend; platform research
  (docs/research/supabase-railway.md) showed a modest always-on service costs
  ~$15/month by itself, starving the LLM budget.
- v1 access model is a private link with no login.

## Alternatives considered

- Always-on SSR app (e.g. Next.js on Railway) reading the DB per request:
  buys live-on-every-view data and server-side link gating; costs ~$15/month
  before anything else and adds an always-on service to operate.

## Consequences and tradeoffs

- Pages update when the pipeline publishes, not live. "Live during games" is
  explicitly out of scope; Yahoo's own app serves that job.
- A future live feature would be an architecture change, not a toggle.
- Hosting is ~$0, pages are fast on mobile, and there is nothing to keep
  alive or monitor between publishes.

## Revisit if

- The league genuinely demands in-game views, or
- The publish-triggered rebuild flow proves too slow/brittle in practice.
