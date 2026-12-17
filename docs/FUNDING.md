# Ace Base: Funding Proposal Outline, Budget and Readiness Checklist (USD 100,000 target)

Status: DRAFT. Budget and milestones are PROPOSALS for you to edit; they are not facts. The organization is unregistered and has no measured traction yet (see GROWTH.md section 1). Nothing here implies incorporation, grant eligibility or traction.

## 1. Honest readiness assessment

| Blocker | Why it matters | Fix |
|---|---|---|
| No legal entity | Most programs need someone who can sign a contract, receive foreign funds and issue invoices | Legal checklist, section 6 (needs CA/lawyer) |
| No measured traction | Sponsors ask for users, downloads, uptime | Instrument first (GROWTH.md s1), publish after one clean month |
| Open-source scope is narrow | Most grants fund open-source output. Open today: SDK (MIT), CLI (MIT), Typace app code (MIT). Closed or unlicensed: Ace ID backend, AIDC (no license file) | Decide AIDC license; fund open pieces; keep Ace ID closed as a product |
| One-off USD 100k from grants alone is unlikely | Verified grant sizes below top out lower per award, so the target needs a blend | Tranche plan, section 4 |

## 2. Funding objective and proposed 12-month milestones

Objective: USD 100,000 over 12 months to harden and document the identity tooling and make it verifiably usable by outside developers. (Edit freely.)

| Quarter | Milestone (each is checkable) | Evidence a sponsor can verify |
|---|---|---|
| Q1 | Legal entity registered; uptime monitor and privacy-friendly analytics live; first monthly traction report published; AIDC licensed or its status stated | Registration number, public status page, report URL |
| Q2 | Independent security review of Ace ID and SDK scoped and commissioned; accessibility fixes (Typace AA contrast, focus) verified; two technical articles published | Review scope document, test results, article links |
| Q3 | SDK and CLI feature releases with changelogs; OIDC conformance suite extended and published; documentation gaps closed | GitHub releases, conformance report (98 vectors exist today) |
| Q4 | External-integration programme: onboard a target number of outside apps via AIDC; year-end public report | Count of external clients (measured, GROWTH.md s1), report |

## 3. Proposed budget (USD 100,000, draft)

| Line | USD | % | Notes |
|---|---|---|---|
| Founder and engineer stipends (2 people, 12 months) | 55,000 | 55 | Largest honest cost. Tax and payment route depends on entity (CA) |
| Independent security review / audit | 12,000 | 12 | Obtain quotes; amount is a placeholder, not a quote |
| Infrastructure (hosting, database, storage, monitoring) | 8,000 | 8 | Replace with actual current monthly costs |
| Legal, registration, accounting, compliance | 8,000 | 8 | CA/lawyer quotes needed |
| Design, accessibility and testing | 5,000 | 5 | |
| Documentation and community work | 5,000 | 5 | |
| Contingency | 7,000 | 7 | |
| Total | 100,000 | 100 | |

Replace every placeholder with a real quote or invoice before sending to anyone.

## 4. Funding types and candidate programs

Verified = I read the official page on 2026-12-17 (or its stored copy, dated). "Terms not verified" means check before applying.

| Type | Programme | What I verified | Fit for Ace Base now |
|---|---|---|---|
| Cash sponsorship | [GitHub Sponsors](https://docs.github.com/en/sponsors/getting-started-with-github-sponsors/about-github-sponsors) | India is a supported region. Personal accounts: no fees. Organization sponsors pay up to 6% (3% card + 3% GitHub, 3% avoidable by invoice). Recipient must reside or legally operate in a supported region | Quick and low effort. Small amounts. Needs traction to attract sponsors |
| Cash (project grant) | [Zerodha FLOSS/fund](https://zerodha.com/open-source) | Annual commitment of USD 1 million for open-source projects worldwide (headline only). Grant sizes, eligibility and deadlines not on the page I could read; details are on floss.fund | Good candidate for the MIT SDK/CLI. Terms not verified |
| Cash (project grant) | [NLnet / NGI Zero](https://www.nlnet.nl/commonsfund) | Commons Fund: EUR 5,000 to 50,000, results must be free/open source. That fund's final call closed 2026-06-01. NLnet's general call next deadline shown as 2027-01-03. Eligibility page not read | Possible for open SDK/CLI work. Verify general-call terms |
| Cash (service contract) | [Sovereign Tech Fund](https://sovereign.tech/programs/fund) | Open digital base technology; project cost over EUR 50,000; technology must be established with dependants; applicant must be able to sign a binding contract; freely reusable code and docs | Not a fit yet (not an established dependency, no entity) |
| Individual fellowships | Not researched | none | Individual income, personal tax; check each programme's age/location rules |
| In-kind credits | Cloud and hosting startup/OSS programmes (for example Vercel, Supabase, Cloudflare, PostHog) | Not verified | Reduces infrastructure line item; not cash. Do not count in the USD 100k |
| Equity investment | Accelerators and angels | Not researched | Requires a company; FEMA/valuation rules apply to foreign investors (lawyer). Conflicts with "independent, self-funded" wording on the site |

Priority: cash first (Sponsors, FLOSS/fund, NLnet general call), then in-kind to cut costs, equity last. A blend of several small to mid awards is more realistic than one USD 100k award.

## 5. Sponsorship section on ace-base.cc (not built yet, on purpose)

Planned content, in this order: organization profile (from ORG_PROFILE.md), portfolio overview, technical achievements (changelogs, conformance suite, releases), verified traction (only measured values with source and period), funding objective, 12-month milestones, budget allocation, expected outcomes, partnership and reporting approach (monthly report, public changelog), contact (hello@ace-base.cc).

I did not build it because the brief forbids a page filled with unsupported claims: it needs (a) your answers to ORG_PROFILE section 7, (b) at least one month of measured traction, (c) your approval of milestones and budget. After that it is a single page using the site's existing styles and the shared head/JSON-LD pattern, added as one new route (one new unique intent: "sponsor The Ace Base").

## 6. Legal and financial checklist (not legal advice; every item needs a qualified Indian CA or lawyer)

I have not verified any of the points below against current Indian law. Treat as questions to ask, not answers.

| Area | Question to ask | Who |
|---|---|---|
| Entity | Sole proprietorship, partnership, LLP, OPC or private limited for two co-founders? Effect on liability, grants, equity, compliance cost | CA + lawyer |
| Registration | Udyam (MSME), GST, PAN/TAN, professional tax, state shops and establishment rules as applicable | CA |
| Ownership and IP | Written founder agreement: equity/ownership split, roles (CEO, CCO), IP assignment from both founders (and any contributors) to the entity, so licenses (MIT copyright line) name the right holder | Lawyer |
| Licensing | Which licence for AIDC; one copyright holder across repos; font file licences and attribution compliance for Typace | Lawyer |
| Trademarks | Search and file for "The Ace Base", "Ace ID", "AIDC", "Typace" if desired. No trademark is claimed today; keep it that way until filed | Lawyer |
| Banking | Business current account after registration; separate from personal accounts | CA |
| Foreign receipts | How sponsorships and grants from abroad are received, classified (export of services vs grant vs donation), documented (bank remittance advice), and reported; FEMA; whether any scheme (FCRA) applies | CA |
| Tax | Income tax and GST treatment of grants and sponsorships; TDS; advance tax; GST on exports and Letter of Undertaking | CA |
| Fellowships | Treatment as personal income vs entity income | CA |
| Invoicing | Invoice format, numbering, GST fields, sponsor reporting obligations and what each funder requires | CA |
| Privacy and policy | Ace ID collects personal data: confirm privacy policy, DMCA agent and data-protection obligations (India's DPDP Act) are adequate | Lawyer |
| Equity raising | Valuation, share issue, foreign investment reporting | Lawyer + CA |

## 7. Wording rules for any funder-facing material

- Say "independent, self-funded, unregistered organization based in India" until registration completes. Never "company incorporated", "Pvt Ltd", "registered", "certified" or "trusted by".
- Quote only measured traction with source and period. If a number is small, show it.
- Separate what is open source (SDK, CLI, Typace app code) from what is not (Ace ID, AIDC unlicensed, font files).
