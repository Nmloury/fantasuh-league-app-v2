# ADR-0005: Cloudflare Pages hosting; private link via obscurity with an auth-wall upgrade path

Date: 2026-08-01
Status: accepted

## Decision

The static site deploys to Cloudflare Pages via GitHub integration. The
private link is an unguessable path/subdomain with noindex headers. If real
access control is ever wanted, Cloudflare Access (email OTP for the 12
members) can gate the same site with zero application code changes.

## Context

- Free tier: unlimited bandwidth, per-branch preview deployments (satisfies
  the brief's preview-environments requirement), custom domains.
- ADR-0001/0002: fully static site; host needs are CDN + previews only.

## Alternatives considered

- GitHub Pages: simplest, but no preview deployments and no later auth-wall
  option.
- Vercel: great previews, but free-tier bandwidth caps and non-commercial
  terms buy nothing extra for a static site.

## Consequences and tradeoffs

- Publishing = pushing to the repo (or a pipeline-triggered deploy hook);
  PR previews come free with the GitHub integration.
- Link privacy is obscurity by explicit decision (v1 access model);
  Cloudflare Access is the recorded hardening path, not a v1 requirement.

## Revisit if

- The league wants real authentication (enable Cloudflare Access or reopen
  the access-model decision), or
- Cloudflare free-tier terms change materially.
