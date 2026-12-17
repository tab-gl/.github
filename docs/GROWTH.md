# Ace Base: Growth Plan (traction, SEO, GEO, AEO, DevRel)

One file for Phases 5 and 9. Nothing here contains measured traction: none exists yet. Every number must come from a source in section 1. Keyword ideas are hypotheses until Search Console data validates them (no search-volume data was available to me; I did not estimate any).

Scope decision: Hush keyword clusters, Hush FAQ and Hush content are EXCLUDED because Hush was removed from public listings. Reinstate only if you say so.

## 1. Traction measurement plan (Phase 5)

| Metric | Source | Method | Period / definition | Status |
|---|---|---|---|---|
| Registered Ace ID accounts | Ace ID database (Supabase PostgreSQL) | `count(*)` on users table, excluding test/internal accounts | Cumulative, snapshot at month end | Collectable now. Needs your authorization and the exact table/filter |
| Monthly active users | Ace ID | Distinct users with a successful sign-in in 30 days | Rolling 30 days. Define "active" before publishing | Collectable now if sign-ins are stored. Do not route through PostHog on the auth path (project rule) |
| Active OAuth/OIDC integrations | AIDC / Ace ID client table | Distinct clients with at least one token issuance in 30 days, excluding Ace Base's own apps, labelled internal vs external | Rolling 30 days | Collectable now |
| External deployments | Same | External clients only (not owned by team accounts) | Snapshot | Collectable now |
| SDK downloads | npm registry downloads API for `ace-id` | Public API, no auth | Last month and last year; npm counts include CI and mirrors, label as "downloads" not "users" | Collectable now |
| CLI downloads | npm package, GitHub release assets (`tab-gl/aid-cli`); Homebrew/Scoop give no public counts | GitHub API `download_count` plus npm | Per release, cumulative | Partly collectable |
| Typace font downloads / API calls | Vercel analytics or function logs, Typace `/api/*` endpoints | Count requests to download and API routes, exclude bots by user agent | Monthly | Needs instrumentation (privacy-conscious, no personal data) |
| Docs traffic | Search Console + privacy-friendly analytics on docs.ace-base.cc | Page views, top pages, search queries (Ask TAB usage if logged) | Monthly | Needs analytics |
| GitHub stars/forks/contributors/releases | GitHub API for tab-gl and aceyash-dev repos | Public | Snapshot | Collectable now |
| Uptime and incidents | External monitor (free tier: UptimeRobot, Better Stack, or a GitHub Actions ping) on all 5 production URLs | HTTP 200 check every 5 minutes; keep an incident log | Monthly percentage with the formula stated | Not set up. console.ace-base.cc root failed once in my fetch: set this up first |

Publication rules:
- Publish only measured values, each with source, period and definition on the same page.
- Label anything estimated "estimate". Nothing is estimated in this plan.
- Show small numbers honestly. Early-stage honest numbers beat inflated ones in front of sponsors.
- Remove the unmeasured counters on the portfolio ("4+ shipped products", "100% type-safe & SSR") or replace with sourced facts.

## 2. Technical SEO status (details and IDs in AUDIT.md)

Already good: unique title/description/OG per org page, canonical tags, stable JSON-LD `@id` graph, sitemaps, llms.txt on four sites, Typace server-rendered font/FAQ/format pages, security.txt.
Fixed: F1, F9, F10, F16, F17. Open: F2 (portfolio canonical host), F8 (crawler policy), F13 (JSON-LD address), F20 (Core Web Vitals, link and a11y scans, not measurable from this sandbox).

Rules kept: no keyword pages, no new pages without a unique intent.

## 3. Keyword and search-intent map (hypotheses)

Each cluster maps to an existing page. "Validate" means: check Search Console impressions after 8 weeks before writing anything new.

| Cluster | Existing page | Intent | Validate with |
|---|---|---|---|
| "The Ace Base", "Ace Base company" (brand) | ace-base.cc, /what-is-ace-base/ | Navigational: who is this | Branded impressions; disambiguation from other "Ace Base" names |
| independent identity provider, OpenID Connect provider | identity.ace-base.cc | Commercial/evaluation | Non-branded queries containing "OIDC provider", "passkey sign-in" |
| passkey authentication guide | docs.ace-base.cc Ace ID pages | Informational | Docs queries |
| OAuth 2.0 PKCE / OIDC client setup | docs AIDC page, console | Informational/how-to | Docs queries; start with a tutorial (section 6) |
| Ace ID SDK, "ace-id npm" | docs SDK pages, npm README | Navigational/developer | npm page views, GitHub traffic |
| web fonts CDN, free fonts for developers, font CSS | typace.ace-base.cc, /font/:slug pages | Commercial/informational | Typace impressions per font page |
| Ace Yash, Yash Gupta developer | ace.devs.surf | Navigational (person) | Branded person queries (fix F2 first) |

Competitive keywords (e.g. generic "identity management", "multi-factor authentication") are dominated by large vendors. Do not target them; focus on long-tail developer queries where the product is genuinely specific.

## 4. GEO entity plan

Goal: AI systems resolve "The Ace Base" to one entity with consistent facts.

1. One canonical description (ORG_PROFILE.md section 1) reused verbatim as the first sentence on ace-base.cc, /what-is-ace-base/, docs About, `.github` profile README, each llms.txt and JSON-LD `description`.
2. Same product names and one-line descriptions everywhere (ORG_PROFILE section 5). Each product page states capabilities AND limits (for example, Typace fonts are not open source; AIDC has no license file yet).
3. `sameAs` on Organization: GitHub org, Bluesky, Instagram (already present). Add only profiles that exist and are owned by you.
4. `Person` markup for Yash and Swastik linked to `worksFor` the Organization, only with roles confirmed (AUDIT F3).
5. Authorship and maintainer shown on docs pages (page footer: "Maintained by The Ace Base").
6. Crawler policy (decision needed, AUDIT F8). Recommended default: allow search and retrieval agents (OAI-SearchBot, ChatGPT-User, PerplexityBot, Claude-SearchBot, Claude-User, Bingbot, Googlebot) so answers can cite you; decide separately on training crawlers (GPTBot, ClaudeBot, Google-Extended, CCBot, Bytespider, Diffbot). Keep private routes disallowed on Ace ID and AIDC. robots.txt is advisory, not access control.
7. llms.txt stays supplementary. Keep content identical to the visible pages; no unique claims only in llms.txt.
8. No claim of AI-search visibility until you have evidence (manual prompt tests logged with date, query, engine, result, never extrapolated).

## 5. AEO question plan

| Question | Where it is answered today | Gap |
|---|---|---|
| What is The Ace Base? | /what-is-ace-base/ and home FAQ | Make the first sentence the canonical description |
| What products does it develop? | same | none |
| What is Ace ID / how do passkeys work in Ace ID? | identity.ace-base.cc "Questions", docs | Add a short numbered "how passkey sign-in works" in docs, based on the implementation |
| What is AIDC / how does it support OAuth 2.0 and OIDC? | docs AIDC page | Add a setup walkthrough with the actual flow (Authorization Code + PKCE) and a redirect-URI example |
| What is Typace? | typace FAQ, docs | none |
| Who maintains these products? | org team page | State maintainer per product (ORG_PROFILE open question) |
| Where is the documentation? | home, docs | none |
| How do I contact or collaborate? | /contact/ | Add a "partnership and sponsorship" line once FUNDING.md is approved |

FAQPage markup: keep only where the questions are visible on the page. It will not produce Google rich results for most sites (Google restricted them in 2023); value is clarity for answer engines, not rich snippets. Do not promise rich results.

## 6. Developer relations (articles from real engineering)

Only write what the code supports. Candidate topics, each with a standalone technical value and one natural link:

1. How the SDK keeps tabs consistent: BroadcastChannel plus Web Locks refresh rotation (from the 0.2.6 changelog).
2. Cross-language OIDC conformance: one vector file, four runtimes (TS, Python, Go, Rust; 98 vectors per the changelog).
3. Authorization Code + PKCE walkthrough using AIDC and the SDK.
4. A Rust CLI replacing a Node CLI: what changed in v2 (use the changelog).
5. Serving a font catalog as an API: Typace architecture and licensing split.
6. Passkey sign-in with `@passwordless-id/webauthn` on Express (generic tutorial; the library is a real dependency of Ace ID).

Where: GitHub (release notes, Discussions), Dev.to or Hashnode (canonical link back to docs), Show HN or Reddit only for a release with something genuinely new, and only once each. Product Hunt after traction numbers exist. Indian communities and newsletters: submit via their normal editorial route. No mass directory submissions, no purchased links, no fabricated reviews.

## 7. Backlinks and authority

Earn links through: documentation referenced from the SDK npm page and READMEs (already linked), open-source contributions to OIDC and WebAuthn libraries you use, tutorials above, and being listed in OpenID Connect certification or developer directories you genuinely meet the criteria for. Check certification claims before saying "certified": none is claimed today and none should be.

## 8. Monthly SEO/GEO/AEO report (template)

Month, tool, and value for each row. Blank if not measured.

| Section | Metric | Source |
|---|---|---|
| Index | Indexed pages per property | Search Console, Bing Webmaster |
| Search | Impressions, clicks, CTR, avg position; branded vs non-branded | Search Console |
| Traffic | Organic visitors, referrers, docs engagement | Analytics |
| Product | Sign-ups, SDK/CLI downloads, Typace API calls (section 1) | npm, GitHub, logs |
| AI visibility | Manual prompt test log (query, engine, cited yes/no, date) | Manual |
| Health | Uptime %, incidents | Monitor |
| Business | Qualified sponsorship/partnership inquiries | Inbox log |
| Changes | What shipped this month | Git log |

Baseline: record the first report before further SEO changes. Verify all five properties in Search Console and Bing Webmaster Tools first (needs your account access; I cannot do this).

## 9. Prioritized backlog

1. Decide F2, F8 and the ORG_PROFILE questions (unblocks everything factual).
2. Verify properties in Search Console and Bing; submit sitemaps; record baseline.
3. Set up uptime monitor; investigate console availability.
4. Add privacy-friendly analytics (docs, Typace) and the Ace ID metric queries.
5. Apply approved factual corrections in one pass across all sites and llms.txt.
6. Publish two tutorials (items 1 and 3 in section 6).
7. Monthly report from month two.
