# Ace Base: Consistency, SEO and Credibility Audit

Evidence date 2026-12-17. Sources: 10 cloned repos plus WebFetch of 5 live sites (console root fetch failed). Confidence tags: CONFIRMED / INFERRED / UNKNOWN.
Fix type: SAFE = technical, non-factual, I will implement. APPROVE = factual, legal or policy; waits for your decision (see ORG_PROFILE.md section 7).

## Findings (most important first)

| ID | Sev | Where | Evidence | Fix | Type |
|---|---|---|---|---|---|
| F1 | High | ace-base.cc `/about/ /team/ /products/ /contact/` | Each page body is 99.9% identical to home (95 KB of 95 KB). Same visible H1/H2s on every URL. Content swapped by client JS via `data-page`. Only head tags differ. CONFIRMED (repo) | FIXED e6f7704: nav links are real paths (JS router kept via click interception), each route page shows its own section in static HTML, `scripts/sync-routes.mjs --check` stops body drift. REMAINING: other sections still sit hidden in each file (needs a true multi-page build to remove) | SAFE |
| F2 | High | ace.devs.surf | Canonical, og:url, sitemap, robots all point to aceyash-dev.github.io, but profile README and the sites link ace.devs.surf. Two hosts for one page. CONFIRMED | Make the primary domain canonical everywhere, 301 the other | APPROVE (which is primary) |
| F3 | High | ace-base.cc vs docs.ace-base.cc | Swastik: "CCO and Design Lead" vs "CCO & Technology". CONFLICT | Single title from ORG_PROFILE | APPROVE |
| F4 | Med | all | Org described four ways: company / group / house / studio (ORG_PROFILE s6) | One canonical sentence everywhere | APPROVE |
| F5 | Med | tab-gl/AIDC, aceyash-dev/ace-id | AIDC public, no LICENSE file; ace-id no license (private). Sites correctly make no open-source claim for them. CONFIRMED | Decide license or visibility; keep "open source" wording off until a license exists | APPROVE |
| F6 | Med | MIT files | Copyright holder differs: "The Ace Base" (Typace), "aceyash-dev" (SDK), "Ace Base" (CLI) | One holder; ask lawyer since org is unregistered | APPROVE |
| F7 | Med | ace.devs.surf | Counters "4+ shipped products", "100% type-safe & SSR" are unmeasured. Description calls Ace Base a "software studio", differing from org site | Remove or replace with sourced facts | APPROVE |
| F8 | Med | robots.txt on all sites | Explicitly allows CCBot on org, docs, portfolio; Typace allows 25 agents incl. Bytespider, Diffbot, cohere-ai. No distinction between search/answer bots and training crawlers. Robots is advisory only | Policy: allow retrieval bots (OAI-SearchBot, ChatGPT-User, PerplexityBot, Claude-SearchBot, Claude-User, Bingbot, Googlebot); choose stance on training bots (GPTBot, ClaudeBot, Google-Extended, CCBot, Bytespider) | APPROVE (policy) |
| F9 | Med | console.ace-base.cc | Root WebFetch failed (client_error) once; `/robots.txt` returned the SPA shell metadata, so no real robots.txt. No canonical, no OG, title "AIDC @ Ace Identity Developer Console". Uptime cause UNKNOWN | FIXED 1274a61 (tab-gl/AIDC): robots.txt (disallow /api/, /auth/), canonical, OG. Kept indexable (policy call: noindex if you do not want the console in search). Availability still UNKNOWN | SAFE |
| F10 | Low | typace.ace-base.cc | Static HTML has no body headings or text without JS (fetch). JSON-LD present (WebApplication, WebSite, Organization). CONFIRMED | PARTLY MITIGATED: font, FAQ and format pages are already server-rendered, and a noscript existed. FIXED 779bef7: noscript now has H1, description, licensing split and links | SAFE |
| F11 | Med | identity.ace-base.cc | No status (beta/live), no contact email on page. Good: no fake stats ("482 913" is a UI demo) | Add status label and hello@ link | APPROVE (status) |
| F12 | Info | ace-docs repo | 86 `docs/.vitepress/dist` files are tracked although `.gitignore` lists it. INTENTIONAL: `.github/workflows/docs-build.yml` runs `git add -f docs/.vitepress/dist/` and commits "chore: update generated docs [skip ci]". Do NOT untrack | none (repo bloat/drift risk only) | n/a |
| F13 | Med | org JSON-LD | No address/areaServed, `numberOfEmployees` for an unregistered org, FAQPage present (Google limits FAQ rich results to a few site types, so no rich-result gain; harmless if visible) | Add `areaServed`/`address.addressCountry: IN` after approval; keep FAQ as AEO content | APPROVE |
| F14 | Low | docs About/Home/Projects | Deliberate archaic voice ("thee", "thy", "wherefore", "Fear not") on docs pages. Not a typo, but it differs from the plain-language principle and from the other sites, and can hurt clarity for AI summaries and non-native readers | Keep or switch to plain English; your call | APPROVE (tone) |
| F15 | Low | naming | "Ace ID" vs "AceID" (portfolio, Android repo); package scopes `@tab-gl`, `@the-ace-base`; three GitHub owners | Naming rules in ORG_PROFILE s5 | APPROVE |
| F16 | Low | docs home | CLI mentioned in text but has no project card | FIXED b6335e0 (ace-docs) | SAFE |
| F17 | Low | org sitemap | All `lastmod` identical (2026-11-27); changefreq/priority ignored by Google | FIXED e6f7704 | SAFE |
| F18 | Low | org pages | 175 KB HTML per page (inline CSS/JS/JSON-LD repeated) | Resolved by F1 prerender | SAFE |
| F19 | Info | Hush | Zero references in the 10 repos. Matches removal decision | none | n/a |
| F21 | Low | aceyash-dev/Typace tests | 3 of 81 tests fail at HEAD (also before my change). Two are brittle single-line regexes: the focus ring (`base.css` 3px accent outline) and `.cookie-accept` accent/ink colours exist, only the formatting differs after the stylesheet split. Third (landing test expects `src="/icon-192.png"`) is UNKNOWN: no such reference in `src`. CONFIRMED failing, root cause INFERRED | Loosen the regexes; decide whether the landing contract is still wanted. Contrast itself not yet measured | SAFE (next) |
| F20 | UNKNOWN | all | Not yet measured: Core Web Vitals, broken links, alt text, accessibility scan, response headers (shell cannot reach non-allowlisted hosts) | Run Lighthouse/link check from a machine with network access, or Search Console | pending |

## Good (keep)
Unique titles/meta/OG on org pages; canonical tags; valid JSON-LD graph with stable `@id`s; llms.txt on org, docs, Typace, Ace ID (supplementary only); Ace ID robots disallows account/auth routes; security.txt on org and Typace; Typace licensing wording (code MIT, fonts separate) is consistent across site, docs and README.

## Implementation order
1. SAFE now: F12, F14, F16, F17, then F1/F9/F10 per repo (one branch per concern, one shared head/JSON-LD helper per repo, no new duplicates).
2. APPROVE batch: answer ORG_PROFILE section 7, then apply F2-F8, F11, F13, F15 in one consistent pass.
3. Verification: build/lint/tests per repo, link and metadata check, report.
