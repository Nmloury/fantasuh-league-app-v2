# Supabase + Railway: platform research for Fantasuh League App rebuild

Research date: 2026-08-01. All claims below are sourced from official docs/pricing pages unless marked **[community]**. Retrieval dates noted per source in the Sources section.

App shape assumed throughout: 12-user private league app, Postgres DB, responsive web frontend, nightly + weekly ingestion jobs, occasional multi-hour Python backfills, LLM-generated weekly content, no login in v1. Total budget ceiling is **$20/month for hosting + database + LLM combined**, not $20 for infra alone — this matters for the cost model below.

---

## 1. Decision-relevant summary

- **The $20/month ceiling is tight once you account for the LLM budget line, not just infra.** Any infra combo that eats the full $20 leaves nothing for weekly LLM content generation. Design toward infra costing well under $20 (realistically $5–15/mo) so $5–10/mo remains for LLM calls.
- **Supabase free tier is plausible long-term for this app's scale**, not just a bridge: 500 MB DB, 50k MAU auth (12 users is nothing), 1 GB storage, 5 GB egress, unlimited API requests, RLS included. The real constraints are (a) the 500 MB DB cap — unknown how much historical NFL/fantasy data this will hold, flagged below — and (b) automatic pausing after 7 days of no database activity, which a scheduled nightly job trivially prevents.
- **Free-tier pausing is not scary but is not zero-risk either.** Confirmed from Supabase's own docs: pause trigger is 7 days of no DB activity; restore is one click and preserves all data **as long as you restore within 90 days** (self-service one-click restore disabled after 90 days; after 1 year, restore is no longer possible via Studio at all and requires manual backup download + reimport). A single nightly cron job hitting the DB makes this a non-issue in practice.
- **Supabase free tier has no automated backups or PITR at all.** Free-tier "backup strategy" is: run `supabase db dump` yourself and store it somewhere. This is a real gap for a project with irreplaceable historical league data — worth a periodic manual/scripted dump regardless of tier.
- **Supabase Pro ($25/mo) alone consumes the entire budget ceiling** once you add any Railway compute, leaving nothing for the LLM line. Pro's value (daily backups, no pausing, 8 GB DB, 100 GB storage, 250 GB egress) is real but not obviously necessary at 12-user, low-write-volume scale — treat it as a fallback if the 500 MB free cap or pausing becomes an actual problem in practice, not a default.
- **PITR is irrelevant at this budget** — it's a $100/mo add-on on Pro, 4-5x the entire budget ceiling. Not a real option; daily backups (Pro) or manual dumps (Free) are the realistic ceiling.
- **Railway has no free "always-on service" tier that persists** — the Free plan's $1/month credit does not cover meaningful compute, and Trial-account stateful volumes are deleted 30 days after trial credits expire. Any real Railway usage means the Hobby ($5/mo base) or Pro ($20/mo base) plan, plus usage-based overage on top of the included credit.
- **A small always-on Railway web service is genuinely expensive relative to the budget.** Railway bills $10/GB RAM/month and $20/vCPU/month continuously. A modest 0.5 vCPU / 0.5 GB always-on service costs ~$15/mo in raw compute before the $5 Hobby subscription credit is applied, netting to roughly **$15/mo total** (base $5 + ~$10 overage) for just that one service — before cron jobs, backfills, or egress. This alone is 75% of the entire budget ceiling.
- **Railway cron jobs are cheap by comparison** — they bill only for the minutes they actually run, with a 5-minute minimum interval and no execution-time cap (jobs run to completion; if a prior run is still active when the next is due, that run is skipped). Nightly + weekly ingestion jobs that run for a few minutes each will likely cost low single-digit dollars/month.
- **Multi-hour Python backfills are not a problem on Railway** — no platform-imposed max execution time on regular services/one-off runs (unlike Supabase Edge Functions, capped at 150s free / 400s paid). Cost is purely usage-based for the hours actually consumed, so an occasional 4-hour backfill costs cents, not dollars.
- **The consolidated architecture that best fits the $20 ceiling: static/edge-hosted frontend (Cloudflare Pages, free, unlimited bandwidth) talking directly to Supabase's API, with Railway used only for scheduled jobs (cron + occasional backfill), not an always-on web/API service.** This avoids the ~$15/mo always-on compute charge entirely. Estimated total: Supabase free ($0) + Railway cron-only usage (~$2-6/mo) = **~$2-6/mo for infra**, leaving $14-18/mo for LLM generation. This is the strongest candidate given the constraint and should be the default architecture assumption pending the open questions below.
- **The Lenny's Newsletter promo is a time-boxed dollar-value credit, not a permanent plan change, and both platforms' behavior after it lapses is only partially confirmed from official sources** (Supabase: uses credit balance first, then bills card on file, unclear if it auto-downgrades to Free if no card is on file; Railway: definitively bills a "post-paid card" per platform requirements). **Do not assume the promo silently converts to a free-forever plan; assume it converts to active billing unless you manually downgrade before it lapses.**
- **There is a real ambiguity in what the Railway Lenny's grant actually is** — official/promo-adjacent sources describe it as "1 year free Railway Hobby" but value it at $245, which doesn't reconcile with Hobby's $5/mo × 12 = $60 list price. It's plausible the grant includes elevated monthly usage credit (e.g., ~$20/mo, Pro-level) bundled under the "Hobby" label, but this is not confirmed from an authoritative source — see owner questions below.
- **Both promo offers were "new customer only" at time of grant** — if the owner had ever previously paid for either product, or redeemed a prior bundle code for it, the free year would not have applied. This is a reason to directly verify what tier is actually active on each account rather than assume the promo language describes current reality.
- **Migration/portability tooling is solid on both platforms.** Supabase: full CLI (`supabase start` for local dev via Docker, `supabase migration`/`db push`/`db dump` for schema + data, all usable independent of hosting tier) — this de-risks a later platform switch since it's just Postgres underneath. Railway Postgres is an unmanaged, self-hostable "official Postgres Docker image" wrapper — also standard `pg_dump`-portable, no proprietary lock-in. Neither platform traps your data.

---

## 2. Rough monthly cost models

All figures are **estimates built from documented unit prices**, not verified against actual usage — real usage should be checked against the accounts directly once the app is running. Assumptions stated per scenario.

### (a) Supabase Free + Railway paid, with an always-on Railway web/API service
Assumptions: one small always-on service (frontend+API combined, e.g. Next.js SSR) at ~0.5 vCPU / 0.5 GB RAM 24/7, plus nightly+weekly cron jobs (few minutes each), plus occasional backfill runs (hours, infrequent), negligible egress for 12 users.

| Item | Cost/mo |
|---|---|
| Supabase Free | $0 |
| Railway Hobby base | $5 |
| Always-on compute overage (≈$15 raw − $5 credit already counted above) | ≈$10 |
| Cron jobs (nightly+weekly, few min/run) | ≈$1–3 |
| Occasional backfill (hours, infrequent) | <$1 |
| **Infra subtotal** | **≈$16–19/mo** |
| **Remaining for LLM** | **≈$1–4/mo** |

This scenario technically fits under $20 but leaves almost no LLM budget — a real constraint if weekly content generation uses anything beyond a very cheap model at low volume.

### (b) Supabase Pro + Railway (same always-on shape as above)
| Item | Cost/mo |
|---|---|
| Supabase Pro (includes Micro compute, 8GB disk, 100GB storage, 250GB egress, daily backups) | $25 |
| Railway (same as scenario a) | ≈$16–19 |
| **Total** | **≈$41–44/mo** |

**Exceeds the $20 ceiling by more than 2x.** Not viable post-promo unless the budget ceiling itself is renegotiated, or Railway usage is cut drastically (see scenario c).

### (c) Consolidated: Supabase (Free or Pro) + Cloudflare Pages (frontend) + Railway for scheduled jobs only
Assumptions: frontend is static/edge-rendered on Cloudflare Pages (free, unlimited bandwidth, up to 20,000 files, 500 builds/mo) and talks to Supabase directly via its API/client SDK — no always-on Railway service required. Railway hosts only the nightly/weekly cron jobs and the occasional backfill.

| Item | Cost/mo |
|---|---|
| Cloudflare Pages | $0 |
| Supabase Free | $0 |
| Railway Hobby base (covers cron + backfill usage within/near the included $5 credit) | ≈$5 |
| **Infra subtotal** | **≈$5/mo** |
| **Remaining for LLM** | **≈$15/mo** |

If Supabase Pro is later needed (pausing or 500MB cap becomes a real problem):

| Item | Cost/mo |
|---|---|
| Cloudflare Pages | $0 |
| Supabase Pro | $25 |
| Railway (cron-only) | ≈$5 |
| **Total** | **≈$30/mo** — still exceeds ceiling |

**Conclusion: scenario (c) with Supabase Free is the only modeled combination that comfortably fits the $20/mo ceiling while leaving real room for LLM spend.** Any path to Supabase Pro requires either dropping Railway to near-zero (unlikely to fully offset $25) or accepting the budget ceiling will be breached. This should be flagged as an explicit tradeoff to the owner rather than assumed away.

---

## 3. Supabase — per-tier detail

Source: official pricing page and docs (see Sources).

| | Free | Pro | Team |
|---|---|---|---|
| Price | $0/mo | $25/mo | $599/mo |
| DB size | 500 MB, shared CPU/RAM | 8 GB disk included, then $0.125/GB | same as Pro |
| Compute | Shared, no dedicated instance | Micro instance included ($10/mo credit, covered by the $25 base); larger sizes $15–$1,870/mo | same |
| Connections (Micro) | n/a | 60 direct, 200 pooler | same |
| Auth MAU | 50,000 | 100,000, then $0.00325/MAU | 100,000, then $0.00325/MAU |
| Storage | 1 GB | 100 GB, then $0.0213/GB | 100 GB, then $0.0213/GB |
| Egress | 5 GB + 5 GB cached | 250 GB, then $0.09/GB | 250 GB, then $0.09/GB |
| Backups | None (manual `db dump` only) | Daily, 7-day retention | Daily, 14-day retention |
| PITR | Not available | Add-on: ~$100/mo per 7-day retention (requires Small compute minimum) | same add-on pricing |
| Edge Functions | 500,000 invocations included | 2,000,000 included, then $2/million | same |
| Realtime | 200 connections | 500, then $10/1000 | same |
| Project pausing | Paused after 7 days of no DB activity | Not subject to pausing | Not subject to pausing |
| Active project limit | 2 active free projects | n/a | n/a |
| Compliance | — | — | SOC2 & ISO 27001 |

Additional confirmed details:
- **pg_cron**: bundled as a native Postgres extension (creates a `cron` schema, `cron.job` table); jobs schedulable from every second to once a year. Recommended limit: ≤8 concurrent jobs, each ≤10 minutes. Docs do not gate this by plan tier — it appears to be a Postgres-extension feature available wherever extensions can be enabled, not an explicitly paid feature. **Not independently confirmed as free-tier-available from a dedicated pricing-page line item — verify by enabling it on the actual free project.**
- **Edge Functions runtime limits**: 150s max wall-clock duration on Free, 400s on paid plans; 256 MB max memory; 2s max CPU time per request (excludes async I/O wait); 150s idle timeout before a 504. These limits make Edge Functions unsuitable for the multi-hour Python backfills — those belong on Railway (or run locally), not as Supabase Edge Functions.
- **RLS (Row Level Security)**: native Postgres feature, not gated by plan in the docs reviewed. Standard practice for any tier.
- **CLI / local dev**: `supabase start` spins up a full local stack (Postgres, Auth, Storage, etc.) via Docker (or Podman/Rancher/OrbStack) — free, offline, no project-quota usage. `supabase init`, `supabase migration`, `supabase db push`/`db dump` handle schema migrations and data export; same CLI manages both local and hosted (linked) projects, so migration tooling is uniform regardless of tier.
- **Connection pooling**: Supavisor (Supabase's pooler) offers session mode (persistent, good for long-lived apps) and transaction mode (PgBouncer-style, for serverless/transient connections — no prepared statements). Direct connections require IPv6 unless you buy the IPv4 add-on; if a client (e.g., a Railway-hosted backfill script) is IPv4-only, use the Supavisor session-mode pooler instead of direct connection.
- **Data portability**: `supabase db dump` for logical/schema backups; Dashboard access to daily backups (paid tiers) for restoration; Management API for programmatic backup handling. Important gap: **database backups do not include Storage API objects** — files in Supabase Storage need separate export/backup handling.
- **Free-tier pausing mechanics** (confirmed from `supabase.com/docs/guides/platform/free-project-pausing`): trigger is low DB activity over a rolling 7-day window (a few queries/day is enough to avoid it); restoring is a one-click "Resume project" in the dashboard, returning full prior state including data; **paid-plan projects are never auto-paused**. Community sources **[community]** add nuance not found verbatim in that page: one-click restore becomes unavailable after 90 days paused (must download backup and manually reimport into a fresh project), and restoration via Studio is impossible at all after 1 year paused (manual backup + reimport still possible).

---

## 4. Railway — service model, pricing, and job behavior

Source: official Railway docs and pricing page (see Sources).

### Plans
| | Trial | Free | Hobby | Pro |
|---|---|---|---|---|
| Cost | $5 one-time credit, 30 days | $0/mo, $1/mo credit | $5/mo, incl. $5/mo credit | $20/mo per workspace, incl. $20/mo credit |
| vCPU/RAM cap per service | 2 vCPU / 1 GB (community notes state up to 32 vCPU/32GB for Tasks; treat exact cap as needing live verification) | 1 vCPU / 0.5 GB | 48 vCPU / 48 GB | 1,000 vCPU / 1 TB |
| Replicas | 2 | 1 | 6 | 42 |
| Log retention | 7 days | 3 days | 7 days | 30 days |
| Volume storage | 0.5 GB | 0.5 GB | 5 GB | 1 TB |

### Usage-based unit pricing (applies beyond included credit, all plans)
- RAM: $0.00000386/GB-second ≈ **$10/GB/month** continuous
- CPU: $0.00000772/vCPU-second ≈ **$20/vCPU/month** continuous
- Volumes: ≈ **$0.15/GB/month** (per-second rate ≈$0.00000006/GB-s)
- Network egress: **$0.05/GB** (services)
- Object storage: $0.015/GB-month with free egress (separate product from volumes)

### Cron jobs
- Execute a service's start command on a crontab schedule (5-field, UTC only).
- **5-minute minimum interval**; no minute-level precision guarantee (can drift by a few minutes).
- If a prior run hasn't finished when the next is due, **that run is skipped** (no overlap/queueing).
- No documented max execution duration for the job itself once running — it must simply complete before the next scheduled tick. This makes cron suitable for nightly/weekly ingestion but not for a job whose runtime could exceed its own schedule interval.
- Billed on the same usage-based compute pricing as any service, but only for the time actually running — not idle.

### Long-running jobs / backfills
- **[community, cross-checked against docs language]** No platform-level maximum execution time for regular services or one-off runs — this is a container platform, not a serverless FaaS, so multi-hour Python backfills are supported by the model; you pay only for CPU/RAM-seconds consumed while running.
- Best practice for an occasional multi-hour backfill: run it as a manually-triggered one-off deploy/service invocation rather than a cron job, so it isn't constrained by the 5-minute cron interval logic.

### Managed Postgres
- Deployed via Railway's own SSL-enabled Postgres image (based on the official Docker Hub Postgres image) — explicitly described in docs as **"unmanaged"**: you control configuration/maintenance yourself, and Railway states it does not plan to add bundled extensions to the Postgres template.
- Storage billed via the volume pricing above.
- No PITR/backup-as-a-service feature was found documented at the product level in this pass — Railway's own guidance points to community backup templates / DIY backup strategy rather than a built-in managed-backup product. **This is a meaningful gap vs. Supabase Pro's built-in daily backups if Railway Postgres were used as the primary DB** — not directly relevant to this app's architecture (which uses Supabase for Postgres), but relevant if the "everything on Railway" consolidated alternative is considered.
- Portability: standard Postgres, so `pg_dump`/`pg_restore` works; no proprietary export format.

### GitHub deploys / CI / preview environments
- Autodeploy on push to a connected branch; branch selectable per service.
- "Wait for CI" gate: holds deploy until a GitHub Actions workflow succeeds.
- **PR (preview) environments**: created automatically per-PR when enabled in Project Settings → Environments, deleted on merge/close. "Focused PR Environments" optimize monorepo resource usage (framed as a priority-boarding/possibly-paid-tier feature in docs, not confirmed free on Hobby).

### Logs, secrets, restart behavior
- Log retention scales by plan: 3 days (Free) → 7 days (Hobby) → 30 days (Pro) → 90 days (Enterprise). Rate-limited to 500 log lines/sec/replica across all plans; long-term retention requires shipping to a third-party sink (Vector, Fluent Bit, OTel).
- Secrets: environment variables scoped to project/service/shared; "sealed variables" encrypt values so they're hidden from UI/API and cannot be un-sealed once set (tradeoff: they don't propagate to PR environments or duplicated environments).
- Restart policy: "On Failure" restarts only on crash/non-zero exit, with exponential backoff; **capped at 10 restarts on the Free plan**, unlimited/configurable restart count on paid plans.
- Trial-account specific: **stateful volumes are deleted 30 days after trial credits expire** — relevant only if the Lenny's Railway grant is technically implemented as an extended trial rather than a true Hobby/Pro subscription (unconfirmed — see owner questions).

---

## 5. The Lenny's Newsletter Product Pass deal

Source: `lennysproductpass.com`, `lennysnewsletter.com/p/productpass` and related posts (official partner-program pages), cross-checked against secondary write-ups **[community, labeled]**.

### Confirmed from official/partner pages
- Lenny's Product Pass is a benefit bundled with a **paid annual** ($200/yr "Annual") or **Insider** ($350/yr) subscription to Lenny's Newsletter — monthly subscribers are not eligible.
- **Supabase**: grants **1 year of Supabase Pro**, stated value **$300**. Per one fetched source, this specific perk is gated to **Insider tier only** (marked with an asterisk in the original announcement) — the Annual tier may not include it. This tier-gating should be verified against the account actually used to redeem.
- **Railway**: grants **1 year of Railway Hobby**, stated value **$245**. (See open discrepancy below — $245 doesn't reconcile cleanly with Hobby's $5/mo × 12 = $60 list price.)
- **"New customer only"** condition, quoted directly from Lenny's own post: *"you must be a new customer to take advantage of the free year. If you've already paid for one of the products yourself (monthly or yearly) or redeemed a code from one of our previous bundles, you won't be able to get a free additional year."*
- **Redemption mechanics**: claim a code at LennysProductPass.com, then redeem directly on the partner's (Supabase's / Railway's) own site. The free year clock starts **at redemption on the partner site, not at Lenny's subscription purchase**.
- **Continuity condition**: *"Your access to the Product Pass is contingent on your subscription remaining active. If you cancel or don't renew your paid subscription at any time, your codes and active trials may be deactivated."* — implies the Lenny's subscription itself must stay active for the full promo year, not just at redemption time.
- Supabase was added to the Product Pass bundle around **April 2026**; Railway was added around **January 2026** (per secondary reporting on the announcement timeline — dates not independently re-verified against a dated official post in this pass).

### Not confirmed from official sources — genuine open questions
- **What happens automatically when each free year lapses** is not spelled out in the Product Pass terms pages fetched. General Supabase billing docs confirm the *mechanism* (credit balance is drawn down first, then the payment method on file is charged) but not what "credit exhausted, no valid card" does — auto-downgrade to Free vs. failed charge vs. suspension is unconfirmed.
- Railway's general billing docs did not surface a "post-paid card required" policy in this research pass; a secondary source claimed a March 2026 policy change requiring a post-paid card on Railway generally, but this was **not independently verified against an official Railway pricing/billing doc** in this session — flag as unconfirmed.
- **The $245 valuation for "1 year Railway Hobby"** doesn't reconcile with Hobby's own list price ($5/mo × 12 = $60). Plausible explanations (elevated usage credit bundled in, e.g. ~$20/mo Pro-level credit for a year ≈ $240) are speculation, not confirmed by any source fetched.

### Owner-account questions (cannot be answered from public docs — check your own dashboards)
1. **Supabase**: What plan does your project actually show right now (Settings → Billing) — Free, Pro-via-credit, or something else? What is the exact credit balance and expiry/renewal date shown?
2. **Supabase**: Is a payment method on file? If the Pro credit runs out with no card on file, does the project auto-downgrade to Free, or does it risk suspension? (Test this is safer to ask Supabase support than to assume.)
3. **Railway**: What plan does your workspace show (Hobby vs. something else), and what is the actual credit balance / expiry date in Settings → Billing?
4. **Railway**: Is a payment method already on file (relevant given the unconfirmed "post-paid card required" claim)?
5. **Both**: Set a calendar reminder ~2-3 weeks before whichever expiry date is earlier, to decide deliberately (downgrade, cancel, or accept billing) rather than being auto-billed.
6. **Supabase**: Current database size (Dashboard → Database → Database size) — needed to know how much headroom exists against the 500 MB free cap / 8 GB Pro cap, especially once historical backfill data lands.
7. **Supabase**: Which perk tier applies to your account — the Insider-only gating mentioned in one source needs confirming against whichever Lenny's tier is actually subscribed to.

---

## 6. Portability / exit paths and consolidated alternatives

### Exit paths
- **Supabase → elsewhere**: it's plain Postgres underneath. `supabase db dump` / standard `pg_dump` gets schema+data out; Auth and Storage are the only pieces with any Supabase-specific shape (Auth users table, Storage object metadata) and would need a migration script if leaving those subsystems, not just the DB. CLI-based local dev means the schema/migration history is already portable by design (SQL migration files, not a proprietary format).
- **Railway → elsewhere**: services are just containers/Docker images; Railway Postgres is an admittedly "unmanaged," standard Postgres-in-Docker instance — no special export step beyond `pg_dump`. No proprietary build format lock-in for the app services either, assuming a standard Dockerfile/Nixpacks-buildable app.

### Consolidated alternatives worth naming (not fully evaluated)
- **Cloudflare Pages** (frontend): confirmed free tier — unlimited bandwidth, 500 builds/mo, 20,000 files/site, 25 MiB/file, 100 custom domains, commercial use allowed. Pairs naturally with Supabase-as-backend since the frontend can call Supabase's API directly with no server in between, eliminating the need for an always-on Railway web service (this is the basis for cost model scenario (c) above).
- **Vercel Hobby** (frontend): free tier is capped at 100 GB bandwidth/mo and, per Vercel's own ToS, is **explicitly non-commercial-use only** — a private hobby league app for friends is a defensible gray area but worth noting the ToS restriction exists, unlike Cloudflare Pages which explicitly allows commercial use on free.
- **Everything-on-Railway** (Railway Postgres + Railway web service + Railway cron, no Supabase): collapses to one platform/one bill, but loses Supabase's bundled Auth/Storage/RLS/pg_cron and its built-in daily-backup product; Railway Postgres backup is DIY. Given Auth isn't needed for v1 (private link) this is more viable than it first looks, but the always-on web service cost problem from scenario (a)/(b) above still applies unless the frontend is also decoupled to a free static host.
- **Neon** (Postgres-only alternative to Supabase) **[community-sourced comparison, not independently verified against Neon's own pricing page in this pass]**: reported free tier of 100 projects × 0.5 GB storage, 100 compute-hours/month, scale-to-zero billing (pay only when active) — potentially cheaper than Supabase at very low, bursty usage since compute isn't charged while idle, but would require sourcing Auth/Storage/RLS-adjacent functionality elsewhere (RLS is native Postgres so that part transfers; Auth/Storage would need separate services or DIY). Worth a dedicated look only if Supabase's 500 MB cap turns out to be the binding constraint.
- **Render**: web services from $7/mo, cron jobs billed per-minute with a $1/mo minimum per cron service, Postgres free tier expires after 30 days (paid from $6/mo). Structurally similar to Railway; not obviously cheaper for this shape and not deep-dived here.

---

## 7. Sources (all retrieved 2026-08-01)

**Supabase — official**
- https://supabase.com/pricing — tier pricing, quotas
- https://supabase.com/docs/guides/functions/limits — Edge Function runtime limits
- https://supabase.com/docs/guides/platform/backups — backups/PITR
- https://supabase.com/docs/guides/local-development — CLI/local dev
- https://supabase.com/docs/guides/platform/free-project-pausing — pausing trigger/restore mechanics
- https://supabase.com/docs/guides/database/connecting-to-postgres — connection pooling (Supavisor)
- https://supabase.com/docs/guides/auth/row-level-security — RLS (plan-gating not addressed on this page)
- https://supabase.com/docs/guides/platform/credits — credit balance/billing mechanics
- https://supabase.com/docs/guides/cron — pg_cron (plan-gating not addressed on this page)

**Railway — official**
- https://railway.com/pricing — plan pricing, resource limits
- https://docs.railway.com/reference/cron-jobs — cron scheduling, limits
- https://docs.railway.com/reference/pricing/plans — plan comparison table
- https://docs.railway.com/guides/github-autodeploys — GitHub deploy workflow
- https://docs.railway.com/reference/environments — PR/preview environments
- https://docs.railway.com/reference/logging — log retention, rate limits
- https://docs.railway.com/guides/variables — secrets/env var management
- https://docs.railway.com/guides/postgresql — managed Postgres details
- https://docs.railway.com/reference/pricing/free-trial — trial/free plan transition, volume deletion policy
- https://docs.railway.com/deployments/restart-policy — restart-on-failure semantics (via search snippet, not directly fetched)

**Lenny's Newsletter — official/partner pages**
- https://www.lennysproductpass.com/ — perk grants, values, eligibility terms
- https://www.lennysnewsletter.com/p/productpass — Product Pass overview/FAQ
- https://www.lennysnewsletter.com/p/new-a-free-year-of-cursor-google — Supabase perk announcement, new-customer terms

**Consolidated alternatives — official**
- https://developers.cloudflare.com/pages/platform/limits/ — Cloudflare Pages free tier limits
- https://vercel.com/pricing — Vercel Hobby tier limits, non-commercial ToS note

**Secondary / community (labeled [community] inline above; not primary-source-confirmed)**
- Search-aggregated results referencing: Supabase 90-day/1-year paused-project restore behavior nuances (troubleshooting docs pages exist at supabase.com/docs/guides/troubleshooting/restore-project-after-90-days-pause per search snippet, not directly fetched and verified in this pass)
- Kuberns, makerkit.dev, and similar third-party pricing-explainer blogs referenced for Railway "post-paid card" policy claim and Neon pricing comparison — not independently verified against Neon's or Railway's own pages in this pass
- Render pricing aggregator results (g2.com, saaspricepulse.com, kuberns.com) for the brief Render mention — not fetched from render.com/pricing directly in this pass

---

## 8. Explicitly unresolved / needs follow-up

1. Exact composition of the Railway Lenny's grant (plan tier vs. bonus usage credit) — the $245 valuation doesn't reconcile with list pricing; needs either an official Railway/Lenny's clarification or direct inspection of the redeemed account.
2. Auto-downgrade vs. auto-bill behavior on both platforms when the promo credit is exhausted — not found in official docs in this pass; may require contacting support or testing directly (carefully, near the actual expiry date).
3. The claimed March 2026 Railway "post-paid card required" policy change — sourced only from a secondary aggregator, not confirmed against an official Railway page.
4. pg_cron's exact plan-gating (is it truly available on Supabase Free, or only Pro+?) — the docs page describing it doesn't state plan restrictions either way; the pricing page also doesn't list it as a line item to check against. Needs direct verification by attempting to enable it on a free-tier project.
5. Actual current data footprint of the historical backfill data set — needed to size against the 500 MB (Free) / 8 GB (Pro) Supabase caps; this is app-specific and can't be answered from platform docs.
