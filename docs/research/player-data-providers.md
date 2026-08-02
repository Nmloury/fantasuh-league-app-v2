# Player Data Providers: Filling Yahoo's Gaps

Research pass for the Fantasuh League App rebuild. Scope: which external source(s) should
supply projections, historical stats, injury data, average auction values (AAV), and
replacement-level baselines that Yahoo's own Fantasy Sports API is expected to be weak on —
within a **$20/month total budget for all hosting and services combined**, for a private,
non-commercial, 12-team/~12-user league app.

Retrieved: 2026-08-01 (all dates below use this as "today").

---

## 1. Decision-relevant summary

**Preliminary recommendation:** a two-source core, both cheap/free and both legitimate
(non-scraping) access paths:

1. **nflverse (`nflreadpy` in Python, or `nflreadr` in R)** as the backbone — free, CC-BY 4.0
   licensed, actively maintained via GitHub Actions. Supplies historical actual player stats
   (play-by-play and weekly/seasonal back decades), weekly injury reports back to 2009, current
   FantasyPros-sourced ADP/consensus rankings, and — critically — a player ID crosswalk
   (`load_ff_playerids()`) that includes a `yahoo_id` field alongside `sleeper_id`, `espn_id`,
   `gsis_id`, etc. This is what makes any other source joinable back to Yahoo's own player IDs.
2. **FantasyPros official API, Premium tier ($8.99/mo, bundled with a FantasyPros HOF
   subscription)** for current-season stat-line projections, expert consensus rankings, ADP, and
   injury designations/news. This is a sanctioned first-party API program with an explicit
   personal/non-commercial license — not a scrape — so it carries none of the ToS risk that
   ESPN's unofficial API or `ffanalytics`-style scraping does.

Combined cost: **$8.99/month**, leaving ~$11/month of the $20 ceiling for hosting/DB/other
services.

**This recommendation hinges on three things this research could not fully close:**

- Whether Sleeper's general (non-API-specific) "personal and non-commercial use" license,
  read strictly, actually covers a shared 12-user app rather than single-user personal use
  (see §7, unresolved). If it doesn't, Sleeper should be dropped to "informational only,
  don't rely on it" rather than treated as a safe supplementary source.
- Whether the `yahoo_id` field in nflverse's crosswalk is actually populated at usable
  coverage for this league's specific 12-team roster (not verified — docs describe the field's
  format but not its fill rate; would require downloading and profiling the actual file).
- That **no source found, at any price compatible with the $20/mo ceiling, exposes a historical
  archive of past pregame projections.** The only confirmed source for that data
  (Fantasy Football Analytics' commercial API, projections back to 2008/2015) costs
  $1,000–$1,500/**season** — 50–75x the entire monthly budget. If historical projection
  accuracy/backtesting matters to the product, the only budget-compatible path is to start
  archiving current-season projections (FantasyPros API or nflverse's weekly ADP snapshot)
  going forward — there is no way to backfill the past within budget.

**Explicitly not recommended as a primary path:**

- **ESPN's unofficial fantasy API** — technically capable (projections, live box scores) and
  popular in hobbyist tooling, but ESPN's terms of service explicitly prohibit automated
  scraping/data-mining, and the API has a history of undocumented breaking changes (v2→v3 in
  2019, base-URL change in 2024). Treat as elevated legal/reliability risk, not a foundation to
  build on.
- **`ffanalytics`-style scraping aggregation** — scrapes CBS, ESPN, FantasyPros, FantasySharks,
  FFToday, NumberFire, FantasyFootballNerd, NFL.com, RTSports, and Walterfootball. Several of
  those sites (ESPN, FantasyPros) have their own ToS that prohibit exactly this kind of
  automated collection, and FantasyPros separately offers a sanctioned API — scraping it directly
  conflicts with FantasyPros's own official access terms. The package's own docs also state
  scraping historical periods "will not be successful," so it doesn't even solve the historical-
  projections gap. Flagged as a legal/operational risk, not a recommendation, per the research
  protocol.
- **`nfl_data_py`** — officially deprecated by its own maintainers in favor of `nflreadpy`.
  Don't start new work on it.

### Comparison table

| Source | Projections (current) | Historical projections | Historical stats | Injuries | AAV | Yahoo ID crosswalk | Cost | ToS risk (private/non-commercial use) | Maintained in 2026? |
|---|---|---|---|---|---|---|---|---|---|
| **Sleeper public API** | No | No | No | Live `injury_status` field only, no archive | No | No | Free | Ambiguous — general ToS says "personal and non-commercial," no API-specific terms found; redistribution prohibited | Yes, actively documented |
| **nflverse (`nflreadpy`/`nflreadr`)** | ADP/consensus rankings only (via FantasyPros feed), not full stat-line projections | No (only current-week snapshot each week; no confirmed archive) | Yes — play-by-play, weekly, seasonal, back to ~1999+ | Yes — weekly official injury reports back to 2009 | No | **Yes** — `yahoo_id` confirmed present in `load_ff_playerids()` | Free (CC-BY 4.0, attribution required) | Low — permissive open license | Yes — GitHub Actions automation, `nfl_data_py`→`nflreadpy` migration completed |
| **ESPN unofficial API** | Yes (live box-score projections) | No | Partial (community reports data disappearing for old years) | Yes (live) | No | No | Free | **High — ToS explicitly prohibits scraping/automated collection** | Functionally yes, but undocumented and has broken twice (2019, 2024) |
| **FantasyPros official API** | Yes — full stat-line projections | Not confirmed as an exposed endpoint (only "historical/bulk access" mentioned for commercial tier, undefined) | No (rankings/projections vendor, not a stats archive) | Yes — designations + news | Calculator only (derives $ from projections + league settings), not a raw AAV dataset | Provides its own canonical IDs + "external ID cross-references" (Yahoo inclusion not independently confirmed) | Free (prototyping only) / **$8.99/mo Premium (personal, non-commercial)** / custom commercial | Low — sanctioned first-party API with explicit personal-use license | Yes |
| **Tank01 (RapidAPI)** | Yes, updated hourly per vendor | Not confirmed | Not confirmed | Yes (tied to roster updates) | ADP yes; AAV not confirmed | Not documented | Free (1,000 hits/mo cap) / $10/mo Pro (1,000/day) / $25/mo Ultra | Low — sanctioned commercial API | Yes — "updated for 2026 season" per vendor |
| **`ffanalytics` scraping** | Yes, aggregated across ~10 sites | Explicitly does not work for historical periods (per package docs) | No | Varies by scraped site | No | No | Free | **High — several scraped sites' ToS prohibit this** | Package itself active (379+ commits), but scrape targets can break at any time |
| Fantasy Football Analytics commercial API | Yes | **Yes — seasonal back to 2008, weekly back to 2015** | Via projections history | Not confirmed | Not confirmed | Not confirmed | **$1,000–$1,500/season** | Low (paid, licensed) but **out of budget by 50–75x** | Yes, but priced for commercial buyers |
| Fantasy Football Data Pros (free API) | Current-only (2020 ESPN-derived projections mentioned) | No | Weekly back to 1999, seasonal back to 1970 | Not confirmed | No | No | Free | Low, minimal stated terms ("Copyright, all rights reserved" — no explicit reuse grant) | Uncertain — docs referenced dated to ~2020 |

---

## 2. Per-source detail

### Sleeper public API
- **Coverage:** users, leagues, rosters, matchups, transactions, drafts, and a bulk player
  metadata endpoint (position, team, college, `injury_status`). No projections, no historical
  stats archive, no AAV.
- **Update cadence:** live for league/roster data; the bulk player endpoint is explicitly meant
  to be pulled "once per day at most."
- **Historical depth:** none for stats/projections — this is a live league-state API, not a
  stats warehouse.
- **Rate limits:** informal guidance of staying under 1,000 calls/minute to avoid an IP block;
  no formal documented limit or response headers found.
- **Licensing:** general Terms of Use grant "a limited, personal, revocable, non-transferable
  and non-exclusive right... for your personal and non-commercial use." Redistribution,
  sublicensing, and creating derivative works from Sleeper's data are explicitly prohibited.
  No API-specific terms document was found separate from the general ToS — meaning how a
  shared, multi-user private app (vs. strictly single-user personal use) is treated is not
  spelled out. Trending-data attribution is requested.
- **Verdict:** fine as a free, low-risk source of live injury-status flags and player metadata;
  not a projections/historical-stats source at all.

### nflverse ecosystem (`nflreadr` / `nflreadpy`; `nfl_data_py` deprecated)
- **Coverage:** play-by-play, weekly and seasonal player stats, rosters, schedules, combine
  results, and — via `load_ff_rankings()` — a weekly snapshot of FantasyPros consensus
  rankings/ADP (sourced through the community `dynastyprocess`/`ffpros` pipeline, not a full
  stat-line projection engine). `load_injuries()` returns official weekly injury reports back
  to 2009. `load_ff_playerids()` returns a 20-column ID crosswalk (`mfl_id`, `sportradar_id`,
  `fantasypros_id`, `gsis_id`, `pff_id`, `sleeper_id`, `nfl_id`, `espn_id`, **`yahoo_id`**,
  `fleaflicker_id`, `cbs_id`, `rotowire_id`, `rotoworld_id`, `ktc_id`, `pfr_id`, `cfbref_id`,
  `stats_id`, `stats_global_id`, `fantasy_data_id`, `swish_id`).
- **Update cadence:** automated via GitHub Actions; injury/roster/ranking data refreshed
  on a regular in-season cadence (weekly for rankings/injuries).
- **Historical depth:** deep for actual stats (decades). Shallow/none for pregame projections —
  it surfaces only the *current* week's consensus rankings snapshot each time you pull, with no
  confirmed archive of what the rankings looked like in past weeks/seasons unless you capture
  and store snapshots yourself going forward.
- **Licensing:** CC-BY 4.0 for the large majority of nflverse data (FTN-sourced data is
  CC-BY-SA 4.0) — permissive, attribution required, no non-commercial restriction found.
- **Maintenance status:** actively maintained. `nfl_data_py` (the original Python package) is
  **officially deprecated by its own maintainers** in favor of `nflreadpy`, a from-scratch
  Python port of the R `nflreadr` package (uses Polars, not pandas). Use `nflreadpy`, not
  `nfl_data_py`, for any new build.
- **Yahoo ID crosswalk caveat:** presence of the field is confirmed; its fill-rate/completeness
  for this league's actual 12-team roster was not verifiable from documentation alone (see
  unresolved questions).

### ESPN unofficial fantasy API
- **Coverage:** scores, rosters, box scores, live projected points (via `mBoxScore`/
  `mScoreBoard`/`mLiveScoring`/`mMatchupScore` views), news, standings — reverse-engineered from
  ESPN's own web/app traffic, not officially documented or supported.
- **Update cadence:** live, tied to ESPN's own site refresh.
- **Historical depth:** inconsistent; community reports note ESPN has deleted/removed access to
  some prior-season league data over time.
- **Licensing/ToS:** ESPN's terms of use explicitly prohibit "harvesting bots, robots, spiders,
  or scrapers" and "automated data mining techniques to catalog, download, store or otherwise
  reproduce content." Community consensus is that using the API for read-only access to *your
  own* league data sits in a gray area, but that's a practical/enforcement judgment, not a
  documented exception in ESPN's terms.
- **Reliability history:** breaking base-URL/path changes have occurred at least twice
  (Feb 2019 v2→v3 migration; ~April 2024 `lm-api-reads.fantasy.espn.com` prefix change), each
  requiring downstream tools to be patched.
- **Verdict:** flagged as legal/operational risk per the research protocol, not recommended as
  a foundation.

### FantasyPros API (official)
- **Coverage:** expert consensus rankings (ECR) and ADP from 130+ ranked experts with tiers and
  spread-of-opinion; weekly and rest-of-season projections with full stat lines; canonical
  player IDs with "external ID cross-references" (Yahoo inclusion not independently confirmed
  in this pass); breaking player news, injury designations, and practice-report status;
  accumulated fantasy scoring. Covers NFL, MLB, NBA, NHL.
- **Update cadence:** not separately documented in the pages fetched; rankings/projections are
  understood industry-wide to update multiple times weekly in-season (not independently
  confirmed here).
- **Historical depth:** current-season focus. "Historical/bulk access" is mentioned only in the
  context of commercial-tier discussions, with no defined scope, so do not assume a historical
  projections archive is included even at the commercial tier without confirming directly.
- **Rate limits:** free tier described as having a "generous daily call limit" with no published
  number; Premium described as "higher rate limits" than free, also with no published number.
  The public API docs page (`api.fantasypros.com/public/v2/docs/`) did not render usable content
  via automated fetch in this pass (likely requires an API key or JS rendering) — **exact rate
  limits are unresolved** (see §7).
- **Licensing/pricing:** Free tier = $0, personal/non-commercial, "prototyping and testing with
  sample data," explicitly **not** for production use. Premium = $8.99/month (billed annually,
  bundled with FantasyPros HOF), grants a "Personal-use license" for personal/non-commercial
  production apps with higher rate limits than free. Commercial = custom-priced, requires
  contacting FantasyPros sales, needed for paid apps, redistribution, or high-volume platforms.
- **Verdict:** best-fit paid source for this project — sanctioned, explicitly licensed for
  personal non-commercial production use, and within budget at $8.99/mo.

### Tank01 (RapidAPI marketplace)
- **Coverage:** real-time in-game stats, box scores with custom-scoring fantasy points, player
  fantasy projections (vendor states updated hourly), rosters, schedules, standings, news,
  betting odds/props, and ADP.
- **Update cadence:** vendor states projections update hourly; rosters/injuries tied to roster
  updates; live game data in real time.
- **Historical depth:** not documented on the vendor's marketing page; not independently
  confirmed for either historical stats or historical projections.
- **Rate limits/pricing (RapidAPI tiers):** Basic (free) = hard cap of 1,000 hits/month; Pro =
  $10/month, 1,000 requests/day, $0.01/extra request; Ultra = $25/month, 15,000 requests/day;
  Mega = $100/month, 500,000 requests/day.
- **Player ID mapping:** not documented on the pages reviewed — whether Tank01 IDs map cleanly
  to Yahoo player IDs is unresolved.
- **Licensing/ToS:** standard RapidAPI marketplace terms; no explicit non-commercial-use
  restriction found, vendor markets itself for "fantasy website or mobile app" use generally.
- **Verdict:** a viable paid fallback/supplement for live projections and odds if FantasyPros
  alone doesn't cover a need, and it fits budget at the Pro tier ($10/mo), but adds a second
  paid subscription on top of FantasyPros Premium if used together — would need to check
  whether $8.99 + $10 plus hosting still clears the $20/mo ceiling (it does not, by itself
  that's $18.99/mo before any hosting cost — tight). Better used as an either/or with
  FantasyPros than as a stack.

### `ffanalytics`-style scraping aggregation (risk characterization, not a recommendation)
- **What it is:** an actively-committed (379+ commits) open-source R package that scrapes
  current-week/current-season projections from CBS, ESPN, FantasyPros, FantasySharks, FFToday,
  NumberFire, FantasyFootballNerd, NFL.com, RTSports, and Walterfootball, then lets you compute
  custom-weighted composite projections and points.
- **Legal/ToS risk:** at least two of its ten scrape targets (ESPN, FantasyPros) have their own
  terms of service that restrict this kind of automated collection; FantasyPros additionally
  offers a sanctioned API specifically to avoid the need to scrape it. Using this package means
  inheriting the ToS posture of every site it touches, which was not individually verified for
  the other eight sources in this pass.
- **Reliability:** the package's own documentation states scraping historical periods "will not
  be successful" — i.e., it cannot backfill past projections even if you accept the ToS risk.
  It can only capture what's live *right now*, so any historical archive would have to be
  self-built by running it repeatedly over time.
- **License:** not stated on the GitHub overview page as fetched; not independently confirmed.
- **Verdict:** flagged as a legal/operational risk per the research protocol. If used at all, it
  should be scoped narrowly (e.g., only scraping the sources whose ToS you've separately
  confirmed permit it), and even then it does not solve the historical-projections gap.

### Fantasy Football Analytics (commercial API) — mentioned for completeness
- **Coverage:** "all the data used to build [FFA's] draft and daily fantasy tools," including
  seasonal projections back to 2008 and weekly projections back to 2015 — this is the only
  source found in this pass that confirms a true historical *pregame* projections archive
  exists anywhere.
- **Pricing:** Basic (preseason-only access) $1,000/season; Premier (in-season access)
  $1,500/season. Explicitly marketed at commercial users; personal users are pointed instead to
  FFA's free `ffanalytics` R package or web apps.
- **Verdict:** out of budget by roughly 50–75x on an annualized basis; included in this report
  only because it's the clearest confirmation that historical pregame projections are a real,
  purchasable dataset — just not one this project can afford.

### Fantasy Football Data Pros (free API) — mentioned for completeness
- **Coverage:** free, no-auth-required weekly actual stats back to 1999 and seasonal actual
  stats back to 1970 (passing/rushing/receiving/fumbles; kickers/defense limited). Some
  2020-season ESPN-derived projections mentioned, but framed as a one-off comparison dataset,
  not an ongoing projections feed.
- **Licensing:** page states only "Copyright 2020. All rights reserved," with no explicit reuse
  grant — ambiguous for reuse beyond casual/personal reference despite being offered for free
  and without auth.
- **Verdict:** possibly useful as a secondary free check on historical actuals, but not a
  projections or crosswalk source, and its licensing posture is unclear enough to not lean on
  it as a primary dependency.

---

## 3. Reframed (not sourcing) questions

- **Average auction value (AAV):** no source in this pass exposes a raw historical-AAV dataset.
  FantasyPros offers an auction-value *calculator* that derives dollar values from current
  consensus projections plus your league's own settings (teams, budget, scoring) — which may
  actually be the right tool for the job (computing *this league's* target values from current
  projections) rather than needing *someone else's* historical AAV numbers. Separately, Yahoo's
  own API should already return this specific league's own past auction-draft prices paid,
  which is arguably the more relevant "AAV" data point for a 12-team keeper of that history —
  worth checking against Yahoo's actual draft-results endpoint before treating this as an
  external-sourcing problem at all.
- **Replacement-level baselines:** this isn't really a data-provider question — it's a
  calculation (e.g., VORP) performed on top of historical actual stats (from nflverse) combined
  with this league's own roster/scoring settings (from Yahoo). No external source "provides"
  replacement level as a dataset; flag this as an internal computation task, not a sourcing
  decision.

---

## 4. Unresolved sub-questions

1. **`yahoo_id` fill-rate in nflverse's crosswalk is unverified.** The field's existence and
   format ("usual format is an integer with ~5 digits") are documented, but not its coverage
   rate. This needs a direct data-profiling pass (download `load_ff_playerids()` output, check
   null rate on `yahoo_id`, specifically for this league's ~200+ rostered/relevant players) —
   not resolvable from documentation alone.
2. **FantasyPros exact rate limits (free vs. Premium) are unpublished.** The public API docs
   page at `api.fantasypros.com/public/v2/docs/` did not return usable content via automated
   fetch (likely requires a signed-in API key or JS rendering). Needs a direct signup/key
   request to confirm actual request-per-day/minute ceilings before committing to it as the
   sole projections source.
3. **Sleeper's non-API-specific ToS leaves shared-app use ambiguous.** No API-specific terms
   document was found distinct from the general consumer ToS, so whether a 12-user shared app
   (vs. strictly single-user personal use) is covered by "personal and non-commercial use" is
   an interpretation, not a confirmed fact. Low practical risk given the tiny, non-commercial,
   non-redistributed scope, but worth a direct read of Sleeper's full ToS/API-specific terms
   (if one exists that wasn't surfaced here) before relying on it beyond casual/live metadata.
4. **No confirmed budget-compatible source for historical pregame projections.** Only the
   $1,000+/season FFA commercial API confirms this data exists at all. Whether a cheaper or
   free hobbyist-maintained archive exists (e.g., an old Kaggle dataset of past FantasyPros/
   ESPN projections, or a personal blog's archived CSVs) was not found in this search pass and
   would need a more targeted follow-up search specifically for "archived" or "backtest"
   fantasy projection datasets.
5. **Tank01's free-tier 1,000-hits/month cap sufficiency is unconfirmed** — depends on whether
   its projection/roster endpoints are bulk (one call for all players) or per-player, which
   wasn't documented on the pages reviewed. Matters for deciding whether the free tier is usable
   at all for a weekly 12-team workflow or whether the $10/mo Pro tier is a hard requirement.
6. **Whether FantasyPros's "external ID cross-references" actually include a Yahoo player ID**
   was asserted by the vendor's marketing copy but not shown in an actual schema/response
   sample — worth confirming directly against a real API response before assuming it, since
   nflverse already independently confirms `yahoo_id` and may be sufficient on its own for the
   crosswalk need.

---

## 5. Sources (retrieved 2026-08-01)

- Sleeper API docs — https://docs.sleeper.com/
- Sleeper API guide (Zuplo) — https://zuplo.com/learning-center/sleeper-api
- Sleeper General Terms of Use — https://support.sleeper.com/en/articles/5486620-general-terms-of-use
- nflreadr GitHub — https://github.com/nflverse/nflreadr
- nflreadr FF Player IDs dictionary — https://nflreadr.nflverse.com/articles/dictionary_ff_playerids.html
- nflreadr `load_injuries` reference — https://nflreadr.nflverse.com/reference/load_injuries.html / https://rdrr.io/cran/nflreadr/man/load_injuries.html
- nflreadr `load_ff_rankings` reference — https://nflreadr.nflverse.com/reference/load_ff_rankings.html
- nflreadpy (Python port) GitHub — https://github.com/nflverse/nflreadpy
- nfl_data_py GitHub (deprecated notice) — https://github.com/nflverse/nfl_data_py
- nflreadr CRAN package page (license/version info) — https://cran.r-project.org/web/packages/nflreadr/nflreadr.pdf
- ffpros (FantasyPros R package) GitHub — https://github.com/ffverse/ffpros ; https://ffpros.ffverse.com/
- FantasyPros API landing page — https://www.fantasypros.com/api-data/
- FantasyPros API access request support article — https://support.fantasypros.com/hc/en-us/articles/49749297704475-How-do-I-request-access-to-the-FantasyPros-API
- FantasyPros v2 public API docs (title only rendered) — https://api.fantasypros.com/public/v2/docs/
- ESPN Fantasy Football hidden API guide (community) — https://dev.to/zuplo/unlocking-espns-hidden-api-a-developers-guide-1pp7
- ESPN hidden API endpoint gist (community) — https://gist.github.com/akeaswaran/b48b02f1c94f873c6655e7129910fc3b
- ESPN v3 API migration notes (Steven Morse) — https://stmorse.github.io/journal/espn-fantasy-v3.html
- ESPN-Fantasy-Football-API v2→v3 migration issue — https://github.com/mkreiser/ESPN-Fantasy-Football-API/issues/95
- ESPN scraping ToS discussion (community) — search aggregation citing ESPN's prohibition on automated harvesting/scraping tools
- Tank01 Fantasy Sports Data (vendor site) — https://www.tank01.com/
- Tank01 NFL API on RapidAPI (pricing tiers) — https://rapidapi.com/tank01/api/tank01-nfl-live-in-game-real-time-statistics-nfl
- ffanalytics GitHub (FantasyFootballAnalytics org) — https://github.com/FantasyFootballAnalytics/ffanalytics
- Fantasy Football Analytics commercial API page — https://fantasyfootballanalytics.net/2018/06/fantasy-football-analytics-api.html
- Fantasy Football Data Pros API — https://www.fantasyfootballdatapros.com/our_api
- SportsData.io fantasy sports API / developer portal (context only, not deeply evaluated) — https://sportsdata.io/fantasy-sports-api ; https://sportsdata.io/developers
- FantasyPros auction values calculator (context for AAV reframe) — https://www.fantasypros.com/nfl/auction-values/calculator.php

**Note on method:** all extraction above was performed via automated web search and fetch
(WebSearch/WebFetch tools) rather than manual browsing; a small number of pages (FantasyPros'
public API docs, Yahoo's developer portal) did not return usable content due to JS-rendering,
redirects, or auth walls, and are called out explicitly in §4 rather than guessed at.
