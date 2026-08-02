# Yahoo Fantasy Sports API — data availability &amp; operational constraints

Research date: 2026-08-01. Scope: what the Yahoo Fantasy Sports API can provide for Fantasuh League (Yahoo league id 576892, 2020–2025 seasons, half-PPR, superflex since 2025, $200 auction, FAAB), and what constraints govern getting it. Read-only research — no credentials used, no calls made against the live API.

**Confidence key:** CONFIRMED (primary source, current or archived-but-structurally-verified) / INFERRED (reasoned from confirmed facts, not directly stated) / UNRESOLVED (searched, no authoritative answer found).

---

## 1. Decision-relevant summary

**The rebuild is feasible on the Yahoo API for essentially everything except player-level projections and explicit tiebreaker rules.** Nothing here should block the rebuild; two things should change how it's built:

1. **The prior app's OAuth pattern (materialize `oauth2.json` from a GitHub Actions secret each run, discard the refreshed token) is not durable and is the most likely reason a rebuild would need re-auth more often than expected.** Yahoo's own OAuth2 FAQ states the refresh token "may change" on every refresh and instructs clients to always persist the latest one. A `yahoo_oauth`-based flow that discards the refreshed `refresh_token` after each CI run keeps re-submitting a token that may already have been superseded — this is precisely the `INVALID_REFRESH_TOKEN` failure mode reported against `yahoo_oauth` in the wild. **Recommendation: the new pipeline must write the refreshed token file back to persistent storage (e.g., update the GitHub Actions secret via API) after every run, not discard it.**

2. **Historical weekly rosters with selected positions for past seasons — the sub-question flagged as most doubtful — are confirmed available.** `/team/{team_key}/roster;week={week}` is a first-class, documented parameter (not a workaround), returns `selected_position` per player, and is exactly what `yahoo_fantasy_api`'s `Team.roster(week=N)` wraps. This unblocks historical lineup-efficiency analysis (optimal-vs-actual lineup by week) for all six seasons, contingent only on the league's game keys/history remaining enumerable (which they are — see §3).

Everything else of note:

- **Rate limits are real but unpublished as a number.** Yahoo returns a nonstandard **HTTP 999** status when you exceed its request limits (confirmed in `yfpy` source, which special-cases it). No documented requests/hour or requests/day threshold exists in any source found — budget for polite pacing and retry/backoff, not a known quota.
- **Standings, matchups/scores, draft results (with auction cost), transactions (with FAAB winning bid + timestamp), player weekly stats, and injury/status are all confirmed available**, including for past seasons, through documented resources.
- **Losing FAAB bids are confirmed unavailable** — the Transaction schema has no field for rejected/competing bid amounts; only successful transactions are logged at all.
- **Player-level projections (current-week or rest-of-season) are not exposed by the documented API.** Team-level projected points exist (`team_projected_points`), but no player-level "projected stats" endpoint is modeled by either major Python wrapper, and the community's own projection-scraping tools bypass the API entirely and scrape Yahoo's HTML pages instead. Historical (past-season) projections: no evidence any such endpoint ever existed — treat as unavailable.
- **Tiebreaker settings (which stat breaks a tie) are not exposed anywhere in the League Settings schema.** Playoff *structure* (bracket size, start week, reseeding, consolation bracket) is exposed and the bracket itself is reconstructable from scoreboard + standings data, but the tiebreak rule itself is a UI-only setting.
- **Manager identity is solved:** `manager.guid` is a stable, account-level Yahoo GUID that persists across seasons and leagues — use it (not the season-scoped `team_key`) as the manager join key in the data model. Co-managers are separate `Manager` entries under a team with `is_comanager=1`.
- **The classic Fantasy Sports API reference docs at `developer.yahoo.com/fantasysports/guide/*` no longer resolve** — they now 308-redirect to a generic `sports.yahoo.com/developer` landing page. The reference material used below was retrieved via the Wayback Machine (2013 vintage) and cross-validated against two actively-maintained wrapper libraries whose test suites and source exercise recent game keys (2024–2025 seasons), so the *behavior* is current even though the canonical docs page is gone. This itself is worth flagging: **there is currently no live, official, field-by-field API reference to link the rebuild's contributors to** — the two wrapper libraries' source/docstrings are the best current field-level reference.

---

## 2. OAuth lifecycle (sub-question 1)

**CONFIRMED — access token lifetime:** 1 hour (3600s). `yahoo_oauth`'s `token_is_valid()` treats a token as expired after 3540 elapsed seconds (60s safety buffer before the real 3600s cutoff):

```python
def token_is_valid(self,):
    elapsed_time = time.time() - self.token_time
    if elapsed_time > 3540:
        return False
    return True
```
Source: `yahoo_oauth/oauth.py`, github.com/josuebrunel/yahoo-oauth, master branch, retrieved 2026-08-01. Corroborated by Yahoo's own docs: "The access token has a 1-hour lifetime." (developer.yahoo.com/oauth2/guide/flows_authcode/, retrieved 2026-08-01, live page — not redirected/archived).

**CONFIRMED — refresh tokens rotate (are not guaranteed stable):** Yahoo's official OAuth2 FAQ states:

> "Not always. The best practice is to store the latest refresh token as the refresh token may change."

(developer.yahoo.com/oauth2/guide/faq/, retrieved 2026-08-01, live page.) The token-refresh response documented at developer.yahoo.com/oauth2/guide/flows_authcode/ explicitly includes a `refresh_token` field on every refresh call, not just the initial grant. The same FAQ confirms: "Yes, all your refresh tokens are revoked after you change your password" — a second, unrelated invalidation trigger.

`yahoo_oauth`'s implementation always overwrites `self.refresh_token` from whatever Yahoo returns on *every* call — initial auth and refresh alike (`oauth2_access_parser()`, same file). So the library itself handles rotation correctly *in-memory and in its local token file*. The risk is entirely in how a caller persists (or fails to persist) that file.

**INFERRED — the "materialize a static token file each CI run, discard refreshes" pattern is not durable long-term.** Mechanically: CI run N starts from a secret-derived `oauth2.json` holding refresh token R0. Since CI runs are typically more than an hour apart, the access token is expired, forcing a refresh; Yahoo may issue a new refresh token R1 and — per its own "may change" language — R0 can no longer be assumed valid afterward. If the refreshed file (with R1) is discarded rather than written back to the secret store, run N+1 retries with the stale R0 and can fail. This exact failure signature — `INVALID_REFRESH_TOKEN` / "Failed to decode/encode refresh token" — is reported against `yahoo_oauth` in production use:
- github.com/josuebrunel/yahoo-oauth/issues/51 ("Refresh Token Issue"), opened 2018-11-20 (secondary, dated).
- github.com/josuebrunel/yahoo-oauth/issues/49 ("yahoo refresh token problem"), opened 2016-09-26 — this one is against the older OAuth1 flow, less directly applicable, noted for completeness (secondary, dated).

**Recommendation for the rebuild:** persist the refreshed `oauth2.json` back to durable storage (updated GitHub Actions secret via the GitHub API, or a small database/blob store) after every run that performs a refresh — do not treat the token file as disposable.

**UNRESOLVED:** exact refresh-token rotation cadence (every refresh vs. occasionally) — Yahoo's language ("may change") deliberately avoids committing to a rule, and no source quantifies it further.

---

## 3. Rate limits and error behavior (sub-question 2)

**CONFIRMED — Yahoo signals rate limiting with a nonstandard HTTP 999 status code**, not 429. From `yfpy`'s request handler:

```python
# when you exceed Yahoo's allowed data request limits, they throw a request status code of 999
if status_code == 999:
    raise HTTPError("Yahoo data unavailable due to rate limiting. Please try again later.")
```
Source: `yfpy/query.py`, github.com/uberfastman/yfpy, main branch, retrieved 2026-08-01.

**UNRESOLVED — no documented numeric threshold.** Extensive searching found no Yahoo-published requests/hour or requests/day limit. Community consensus (multiple GitHub issues checked) is that no such documentation exists publicly; blocking is apparently tied to the registered app id/consumer key and is time-limited but undefined in duration.

Secondary corroboration: github.com/whatadewitt/yahoo-fantasy-sports-api/issues/81, opened 2021-07-28 — reports Yahoo returning a "Request denied" response (uncatchable JSON-parse failure in that JS library) when blocked, tied to the app's registered id. github.com/uberfastman/yfpy/issues/51 ("Yahoo Fantasy API Potential Rate Limits") reports connection resets (`RemoteDisconnected`) under repeated per-week calls across multiple seasons but the reporter explicitly notes finding no Yahoo rate-limit documentation either.

**Recommendation:** implement retry-with-backoff (yfpy's own approach: incremental backoff, several retries) and avoid tight loops issuing many requests per second; there's no known safe numeric ceiling to design against.

---

## 4. Historical league access (sub-question 3)

**CONFIRMED — a user's full multi-season league history is enumerable via a documented collection endpoint**, not a workaround:

```
GET /fantasy/v2/users;use_login=1/games
GET /fantasy/v2/users;use_login=1/games/teams
```
"Fetch all games for the logged in user." Source: archived Games-collection resource doc, developer.yahoo.com/fantasysports/guide/games-collection.html, retrieved via Wayback Machine 2026-08-01 (snapshot dated 2013; page is 308-redirected at its live URL as of this research — see §1).

**CONFIRMED, current implementation:** `yahoo_fantasy_api`'s `Game.league_ids(seasons=[...])` (actively maintained, master branch) issues:
```
users/games/leagues?use_login=1&is_available=&game_types=&game_codes=&seasons={comma-separated years}
```
Source: `yahoo_fantasy_api/yhandler.py::get_leagues_raw`, github.com/spilchen/yahoo_fantasy_api, master branch, retrieved 2026-08-01. This directly answers the sub-question: yes, league ids can be filtered/enumerated by year, via a currently-shipped code path (not a deprecated one — the same file marks an older team-key-parsing approach `_league_ids_deprecated()` as legacy).

**CONFIRMED — game keys are permanent, season-scoped identifiers** (`{game_key}.l.{league_id}`), consistent with the pattern the user already knows (`461.l.576892.t.N` for 2025). The library's own test fixtures reference game keys 370/388/396/449/458 spanning multiple recent seasons, and a real sample response in its test suite (`sample.users_leagues.json`) shows a league from game 449 (season 2024) with a `renew`/`renewed` field pair —

```json
"league_key": "449.l.751781", "renew": "423_71785", "renewed": ""
```
— linking a league to its prior-season incarnation. This gives the rebuild a second, API-native way (beyond matching manager GUIDs across team rosters) to trace one franchise's league across years.

**UNRESOLVED — no stated retention cutoff.** No Yahoo source (official or community) states how far back or how long league data remains queryable. Absence of any cutoff statement, combined with the API's fundamental design (permanent per-season game keys, an enumerate-by-season endpoint, and old sample docs from 2009–2013 that still describe live, currently-implemented endpoint shapes) is suggestive but not a positive confirmation of indefinite retention. Given this league only goes back to 2020, this is a low-risk gap for the rebuild either way.

---

## 5. Per-season data availability (sub-question 4)

All of the following resources are namespaced under a league or team key and were confirmed both in the archived official docs and in the current `yahoo_fantasy_api`/`yfpy` model source (both retrieved 2026-08-01):

| Data | Status | Resource / field | Notes |
|---|---|---|---|
| Standings, final results | CONFIRMED | `league/{key}/standings` → `team_standings` (rank, W/L/T, `playoff_seed`, `outcome_totals`) | |
| Matchups & scores | CONFIRMED | `league/{key}/scoreboard;week={week}` → `Matchup` (`is_playoffs`, `is_consolation`, `is_matchup_of_the_week`, `week_start`/`week_end`) | Full bracket is reconstructable by combining this with playoff-round `Settings` fields and `playoff_seed`; Yahoo does not expose one "bracket" object. |
| **Weekly rosters w/ selected position, past seasons** | **CONFIRMED** | `team/{team_key}/roster;week={week}` (NFL) or `;date=` (MLB/NBA/NHL) | Documented parameter, not inferred. Returns `selected_position`, `starting_status`, `eligible_positions` per player. Directly wrapped by `Team.roster(week=None, day=None)` in `yahoo_fantasy_api`. This was the most doubtful item going in — it's solid. |
| Draft results incl. auction prices | CONFIRMED | `league/{key}/draftresults` → `DraftResult.cost` | `Settings.is_auction_draft` flags draft type per season. |
| Transactions w/ timestamps, winning FAAB bids | CONFIRMED | `league/{key}/transactions` → `Transaction.timestamp`, `Transaction.faab_bid` | |
| **Losing FAAB bids** | **CONFIRMED unavailable** | — | No field anywhere in the Transaction schema for rejected/competing bid amounts. The transactions log only records completed (`status="successful"`) transactions by design — a losing bid never becomes a transaction at all. |
| Player weekly stats | CONFIRMED | `player/{key}/stats;type=week;week={n}` (also `season`, `average_season`, `date`, `lastweek`, `lastmonth`) | Works within any league/game context, including old game keys. |
| Player projections (current/ROS) | **NOT AVAILABLE at player granularity** | Team-level only: `team_projected_points` (`coverage_type` = week/date/season) | Neither `yahoo_fantasy_api` nor `yfpy` — both actively maintained — model or expose a player-level projected-stats call; no `type=projected` parameter is documented anywhere found. Community projection tooling (e.g., `FantasyFootballAnalyticsR`'s Yahoo script) scrapes Yahoo's public HTML pages instead of using the API, which is itself evidence the API doesn't offer this. |
| Historical (past-season) projections | **INFERRED unavailable** | — | No evidence any such endpoint exists even for the current season at player level; forward-looking data of this kind is not the sort of thing retained after the fact. Not independently verified beyond absence of any contrary evidence. |
| Injury/status data | CONFIRMED | `Player.status` (abbrev: `O`, `Q`, `IR`, `PUP`, `DL`, etc.), `status_full`, `injury_note`, `on_disabled_list` | Seen directly in an archived roster sample (a player shown with `<status>DL</status>`, `<on_disabled_list>1</on_disabled_list>`). |
| Playoff bracket **structure** | CONFIRMED | `league/{key}/settings`: `num_playoff_teams`, `playoff_start_week`, `num_playoff_consolation_teams`, `has_playoff_consolation_games`, `uses_playoff_reseeding`, `uses_lock_eliminated_teams` | Structure yes; the realized bracket must be assembled client-side from scoreboard + seeds. |
| **Tiebreaker settings** | **CONFIRMED unavailable** | — | Checked exhaustively against `yfpy`'s `Settings` model (34 documented fields covering draft, roster, waiver, trade, and playoff configuration) and the archived official settings sample XML — no tiebreak-rule field exists in either. This is a genuine gap in the API, not a research gap. |

---

## 6. Manager identity across seasons (sub-question 5)

**CONFIRMED — `manager.guid` is the stable, account-level identifier.** It is a Yahoo account GUID, independent of any particular team/season/league, e.g. `VZVEVUCLSJAHSM73FMJ4BYFIKU` (seen in the archived roster-resource sample). Source: `Manager` model, `yfpy/models.py`, github.com/uberfastman/yfpy, main branch, retrieved 2026-08-01 — field list: `guid`, `manager_id` (league-scoped), `nickname`, `is_comanager`, `is_commissioner`, `is_current_login`, `felo_score`/`felo_tier`.

**CONFIRMED — co-managers are represented as additional `Manager` entries** under a team's `managers` collection, each with `is_comanager=1` and their own `guid`. A team can have more than one manager listed; the rebuild's data model should treat "team" and "manager" as a many-to-many relationship keyed on `guid`, not assume one manager per team-season.

**Recommendation:** use `manager.guid` (not `team_key`, which is season-scoped: `{game_key}.l.{league_id}.t.{team_id}`) as the durable join key for "same person across seasons" in the rebuild's schema.

---

## Sources

Primary — official Yahoo documentation:
- [OAuth 2.0 FAQ — Yahoo Developer Network](https://developer.yahoo.com/oauth2/guide/faq/) — live, retrieved 2026-08-01
- [Authorization Code Flow for Server-side Apps — Yahoo Developer Network](https://developer.yahoo.com/oauth2/guide/flows_authcode/) — live, retrieved 2026-08-01
- Fantasy Sports API guide (`developer.yahoo.com/fantasysports/guide/*`) — **live URL now 308-redirects to https://sports.yahoo.com/developer (generic landing page); no field-level reference resolves there as of 2026-08-01.** Retrieved via Wayback Machine instead:
  - [Games collection](https://web.archive.org/web/2020/http://developer.yahoo.com/fantasysports/guide/games-collection.html) — archived 2013, retrieved 2026-08-01
  - [Users collection](https://web.archive.org/web/2020/http://developer.yahoo.com/fantasysports/guide/users-collection.html) — archived 2013, retrieved 2026-08-01
  - [League resource](https://web.archive.org/web/2024/https://developer.yahoo.com/fantasysports/guide/league-resource.html) — archived 2013, retrieved 2026-08-01
  - [Roster resource](https://web.archive.org/web/2024/https://developer.yahoo.com/fantasysports/guide/roster-resource.html) — archived 2013, retrieved 2026-08-01
  - [Team resource](https://web.archive.org/web/2020/http://developer.yahoo.com/fantasysports/guide/team-resource.html) — archived 2013, retrieved 2026-08-01
  - [Player resource](https://web.archive.org/web/2013/http://developer.yahoo.com/fantasysports/guide/player-resource.html) — archived 2013, retrieved 2026-08-01
  - [Transaction resource](https://web.archive.org/web/2024/https://developer.yahoo.com/fantasysports/guide/transaction-resource.html) — archived 2013, retrieved 2026-08-01

Primary — library source code (both actively maintained as of this research):
- [josuebrunel/yahoo-oauth](https://github.com/josuebrunel/yahoo-oauth) — `yahoo_oauth/oauth.py`, `yahoo_oauth/utils.py`, `README.md` — master branch, retrieved 2026-08-01
- [spilchen/yahoo_fantasy_api](https://github.com/spilchen/yahoo_fantasy_api) — `league.py`, `team.py`, `game.py`, `yhandler.py`, `docs/authentication.rst` — master branch, retrieved 2026-08-01
- [uberfastman/yfpy](https://github.com/uberfastman/yfpy) — `yfpy/models.py`, `yfpy/query.py` — main branch, retrieved 2026-08-01 (used as a cross-check/richer field reference alongside the two libraries named in the task; more comprehensively documented than `yahoo_fantasy_api` for schema-level fields like `Settings`, `Manager`, `Transaction`, `Matchup`)

Secondary — community evidence (labeled and dated):
- [josuebrunel/yahoo-oauth issue #51 "Refresh Token Issue"](https://github.com/josuebrunel/yahoo-oauth/issues/51) — opened 2018-11-20, retrieved 2026-08-01
- [josuebrunel/yahoo-oauth issue #49 "yahoo refresh token problem"](https://github.com/josuebrunel/yahoo-oauth/issues/49) — opened 2016-09-26, retrieved 2026-08-01 (OAuth1-era, lower relevance)
- [whatadewitt/yahoo-fantasy-sports-api issue #81](https://github.com/whatadewitt/yahoo-fantasy-sports-api/issues/81) — opened 2021-07-28, retrieved 2026-08-01
- [uberfastman/yfpy issue #51 "Yahoo Fantasy API Potential Rate Limits"](https://github.com/uberfastman/yfpy/issues/51) — retrieved 2026-08-01, exact comment date not captured
- [FantasyFootballAnalyticsR — Yahoo Projections.R](https://github.com/FantasyFootballAnalytics/FantasyFootballAnalyticsR/blob/master/R%20Scripts/Projections/Yahoo%20Projections.R) — used as evidence that community projection tooling scrapes Yahoo's web UI rather than using the Fantasy Sports API, retrieved 2026-08-01

---

## Unresolved questions for follow-up

- Exact refresh-token rotation cadence (every call vs. occasional) — Yahoo's FAQ deliberately hedges ("may change").
- Any numeric rate-limit threshold (requests/hour or /day) — not published anywhere found; only the HTTP 999 signal is confirmed.
- Formal data-retention cutoff for old leagues — no cutoff is stated anywhere, but nothing positively confirms indefinite retention either; low risk for a league that only goes back to 2020.
- Whether a player-level "projected stats" call exists under an undocumented parameter Yahoo simply doesn't publish — searched but not ruled out with certainty, since absence of documentation isn't proof of absence of the underlying capability. If the rebuild wants weekly projections, plan to source them externally (e.g., a projections API/feed) rather than betting on discovering an undocumented Yahoo parameter.
