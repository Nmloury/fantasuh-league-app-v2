# ADR-0007: OpenAI API for editorial generation, behind a provider-agnostic seam

Date: 2026-08-01
Status: accepted

## Decision

Editorial narrative generation uses the OpenAI API, selected by the
commissioner on cost-for-quality grounds. All generation code is written
against a thin internal interface (facts JSON in, schema-validated editorial
JSON out) so provider and model are configuration, not architecture.

## Context

- Workload: roughly one league recap + six matchup recaps/previews weekly in
  season, schema-constrained JSON from validated facts. Low single-digit
  dollars/month at mid-tier model pricing; ~$15/month headroom exists.
- The prior app ran on gpt-5-mini with a similar pattern.
- Claude API was the assistant's default recommendation; the commissioner
  chose OpenAI for price. The seam makes this cheap to reverse either way.

## Consequences and riders (provider-independent, from the planning brief)

- Versioned prompt templates AND inputs stored with every generated report
  (extend the old app's inputs_json + prompt-hash instinct to cover the
  template itself).
- Monthly spend cap with automatic fallback to a cheaper model.
- Generation is always downstream of deterministic, validated facts; the
  model never computes statistics.
- Structured outputs (JSON schema) enforced at the API level where supported.

## Revisit if

- Output quality on league-tone prose disappoints (swap model/provider via
  config), or
- Pricing shifts make another provider clearly better.
