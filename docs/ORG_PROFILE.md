# The Ace Base: Organization Profile (source of truth)

Status: DRAFT for human confirmation. Evidence date: 2026-12-17. Every fact is tagged:
- CONFIRMED: seen in repo or live page (source given)
- CONFLICT: sources disagree
- UNCONFIRMED: needs a human decision; do not publish until resolved

Rule: all site copy, JSON-LD, README and llms.txt text derive from this file. Change this file first.

## 1. Organization

| Field | Value | Status / source |
|---|---|---|
| Name | The Ace Base (short: Ace Base; alias: TAB) | CONFIRMED (org JSON-LD) |
| Slogan | "Where Better Begins..." (docs/.github use "Where Better Begins.") | CONFLICT (punctuation) |
| Description (proposed canonical) | "The Ace Base is an independent, self-funded technology company, founded in 2025, building identity infrastructure, developer tools and typography." | UNCONFIRMED (current wording varies, see section 6) |
| Founded | 2025 (year only everywhere) | CONFIRMED year; exact date UNCONFIRMED |
| Funding | Independent, self-funded | CONFIRMED (ace-base.cc/about) |
| Legal status | Unregistered organization. No company, LLP, GST or trademark registration claimed anywhere. Do not use "Pvt Ltd", "Inc", "registered". | CONFIRMED by brief |
| Location | India. Varanasi appears only on the founder portfolio. Org site gives no location. No street address, office or branch exists; do not invent one. | UNCONFIRMED whether Varanasi may be public for the org |
| Team size | 2 (org JSON-LD `numberOfEmployees: 2`). "Employees" is questionable for an unregistered org; consider "team of two". | UNCONFIRMED wording |
| Org contact | hello@ace-base.cc (stated reply time: typically within 48 hours) | CONFIRMED (ace-base.cc/contact) |
| Security contact | `.well-known/security.txt` on ace-base.cc, typace.ace-base.cc | CONFIRMED present; contents not yet reviewed |
| Founder contact | aceyash-dev@proton.me (portfolio only) | CONFIRMED; personal, keep off org pages |
| Social | Bluesky bsky.app/profile/ace-base.cc; Instagram instagram.com/tab.gl | CONFIRMED |
| GitHub | Org-like account `tab-gl`; founder `aceyash-dev`; second member `acetheticsx` | CONFIRMED |

Note: three GitHub owners (`tab-gl`, `aceyash-dev`, `acetheticsx`) plus npm scopes `@tab-gl` and `@the-ace-base` split the entity. For clarity (and AI entity resolution) pick one canonical org handle. UNCONFIRMED.

## 2. People

| Person | Public alias | GitHub | Role | Status |
|---|---|---|---|---|
| Yash Gupta | Ace Yash | aceyash-dev | Founder and CEO. Leads direction, products, engineering. | CONFIRMED (org site, docs, portfolio agree) |
| Swastik Gupta | acetheticsx | acetheticsx | "CCO and Design Lead" (ace-base.cc, llms.txt) vs "CCO & Technology: communications and technical development" (docs.ace-base.cc/about) | CONFLICT: confirm exact title and responsibilities |

Never mix names, aliases or accounts between the two.
Founder relationship: Yash is founder and CEO of The Ace Base and also personally builds web and Android software. The portfolio should say which projects are his personal work and which are company products (currently blurred).

## 3. Product portfolio

| Product | What it is | Status | Official URL | Repo | License | Docs |
|---|---|---|---|---|---|---|
| Ace ID | Identity and account platform: OIDC provider (Authorization Code + PKCE), passkeys, TOTP MFA, device/session control, connected apps, audit export | Live site; beta/live label not shown (UNCONFIRMED) | identity.ace-base.cc | aceyash-dev/ace-id (private) | None. Closed source. Never call it open source. | docs.ace-base.cc |
| AIDC (Ace Identity Developer Console) | Console to manage Ace ID apps, OAuth/OIDC clients, redirects, credentials | Live site (root fetch failed once; see AUDIT F9) | console.ace-base.cc | tab-gl/AIDC (public) | NO LICENSE file. Public source without a license is "all rights reserved"; do not call it open source. UNCONFIRMED intent | docs.ace-base.cc |
| Ace ID SDK | Client libraries: TS/JS, React, server, Android, iOS (Swift), Go, Python, Rust. npm package `ace-id`, v0.2.6 | Released (0.2.x) | npm `ace-id` | tab-gl/aid-sdk (public) | MIT. Copyright line: "aceyash-dev" | docs.ace-base.cc/projects |
| Ace ID CLI | Rust CLI `aid`, v2.1.0 (2026-12-15), npm + Homebrew + Scoop distribution | Stable release | docs only | tab-gl/aid-cli (public); tab-gl/homebrew-tap; tab-gl/scoop-bucket | MIT. Copyright line: "Ace Base" | docs.ace-base.cc/projects/aid-cli |
| Typace | Font library, CDN and API | Live | typace.ace-base.cc | aceyash-dev/Typace (public) | App code MIT ("The Ace Base"). Font files are NOT open source; each keeps its own licence and attribution. Always state both separately. | docs + typace.ace-base.cc/developers |
| AceID (Android app) | Android app mirroring the web app | UNKNOWN | none | tab-gl/AceID (public) | not inspected | none |
| Hush | Removed from all public listings by decision | Removed | none | repo must not be deleted, archived or modified | n/a | none |

Verification: no reference to Hush exists in any of the 10 inspected repos. `acetheticsx/aid-cb` (private) was not inspected; purpose UNKNOWN.

Internal vs public: Ace ID backend is internal/closed. Public developer tools are the SDK, CLI, AIDC console and Typace.

Maintainer per product: not stated publicly anywhere. UNCONFIRMED; propose "maintained by The Ace Base" until confirmed.

## 4. Verified traction

None measured yet. No user counts, download counts or uptime figures are published, and none may be. Portfolio counters ("4+ shipped products", "100% type-safe & SSR") are not measurements. See GROWTH.md for the measurement plan.

## 5. Naming rules (for consistency and entity disambiguation)

- Organization: "The Ace Base" on first mention, "Ace Base" after. Never "Ace Base Inc/Ltd".
- Products: "Ace ID" (not AceID, not Ace-ID), "AIDC (Ace Identity Developer Console)", "Ace ID SDK", "Ace ID CLI", "Typace".
- Package names: `ace-id` (npm SDK), `aid` (CLI binary). Document them as package names only.
- Always pair the org with its domain: ace-base.cc, to separate it from unrelated "Ace Base" names.

## 6. Description variants found (pick one)

- "independent technology company" (ace-base.cc)
- "independent technology group" (docs About)
- "independent technology house" (.github profile)
- "software studio" / "software and digital-infrastructure studio" (portfolio)

## 7. Open questions for you

1. Swastik's exact title and responsibilities.
2. Canonical description wording and slogan punctuation.
3. May "Varanasi, India" appear on the org site and JSON-LD?
4. Primary portfolio domain: ace.devs.surf or aceyash-dev.github.io?
5. AIDC repo: add a license (which), or make private?
6. One copyright holder for all MIT licenses (e.g. "The Ace Base"; note it is unregistered, so a person or "The Ace Base contributors" may be safer; ask a lawyer).
7. Status labels (live/beta) for Ace ID, AIDC, Typace.
8. Exact founding date.
9. What are `tab-gl/AceID` and `acetheticsx/aid-cb`?
10. Preferred canonical GitHub org handle.
