# Job Requirements — Co-Founder / CTO

<!-- aicg:site-banner -->
> 🎓 Part of the free, open-source **AI Career Curriculum** ecosystem — [Infrastructure](https://github.com/ai-infra-curriculum) · [ML Engineering](https://github.com/ml-engineering-curriculum) · [AI Engineering](https://github.com/ai-engineering-curriculum) · [Governance](https://github.com/ai-governance-curriculum) · [Startup](https://github.com/ai-startup-curriculum) · [Workforce](https://github.com/ai-workforce-curriculum). Start at **[ai-curriculum-project.github.io](https://ai-curriculum-project.github.io/)**.
<!-- /aicg:site-banner -->

> Human-readable summary of [`.aicg/job-requirements.json`](./.aicg/job-requirements.json). The JSON is the source of truth; this document mirrors it in table form for reviewers, hiring managers, and learners deciding whether the curriculum fits their real role.

## Status — 2026-12 cycle merged 40 postings (26 carried forward + 14 fresh)

Merged corpus of 40 real postings in the 2026-09-04 → 2026-12-03 window (last 90 days). The cycle is a fourth continuity top-up: 26 postings from the 2026-11 merged corpus (14 from the 2026-10 top-up + 12 from the 2026-11 top-up) still sit inside the current 90-day window and are carried forward; 14 fresh postings were sampled 2026-11-04 → 2026-12-03. The entire 15-posting 2026-09 carry-forward batch (post-01, 02, 03, 04, 05, 07, 13, 17, 26, 32, 33, 36, 37, 38, 39) aged out of window (newest 2026-09 date_posted was post-01 at 2026-09-02, one day before the new 2026-09-04 window cutoff) and is archived in [`.aicg/research/runs/cto-2026-09/postings.raw.json`](./.aicg/research/runs/cto-2026-09/postings.raw.json). No duplicates against prior-cycle URLs this cycle; three raw candidates were dropped for falling below co-founder-grade thresholds (Heather AI, Skandax Nexus, Trcym).

Distribution:

- **Sources**: Wellfound 26, ycombinator.com company pages 11, Welcome to the Jungle / Otta 2, Techstars 1.
- **Titles**: Technical Co-Founder / Founding CTO variants 35, Founding Engineer / Founding AI Engineer variants 4, Head of Engineering (startup) 1, VP Engineering (startup) 0. (Founding Engineer count fell sharply as all seven 2026-09 FE postings aged out and only one fresh FE posting came in — post-C14 Paradev.)
- **Stage**: pre-seed 32, seed 8, series-a 0 (**Series-A gap persists for the THIRD consecutive cycle** — Bantor surfaced on Hacker News Dec 2026 'Who is hiring?' as Series-A-adjacent but was email-only with no canonical permalink; PunttAI surfaced as Series-A-adjacent but was framed as Head of Engineering rather than CTO; next cycle MUST actively prioritise Series-A sourcing through direct outreach to YC Series-A graduates, Lenny's startup board, Techstars Series-A tracks, First Round referenced companies).
- **AI-native mix**: true 29, false 11 (~73% AI-native, up ~12pp from 2026-11 as the fresh 2026-11-04 → 2026-12-03 batch surfaced 13 AI-native postings out of 14 — the highest fresh-batch AI-native share across the four cycles).
- **Geo**: US (SF, NY, Boston, LA, Palo Alto, Philadelphia, Toronto, Dewey Beach DE, Frisco TX, Providence RI, Cleveland/Pittsburgh, remote-US), EU (Paris, Amsterdam, London, Cologne, Düsseldorf, Aachen, Turin, Birmingham, Stockholm, Siegen DE), MENA (Doha), India (Jaipur, Mumbai), APAC (Tokyo + Asia-remote), Brazil (remote-LatAm), Canada (Toronto). GBP@1.30 and EUR@1.10 conversion applied.
- **Sources attempted but gated**: workatastartup.com continues to 403 headless fetches (represented via canonical ycombinator.com company job permalinks), app.welcometothejungle.com returned landing-page shells again in the Nov-Dec window (two 2026-10 Otta carry-forwards remain in-window), jobs.techstars.com surfaced no fresh founding-track titles in-window, startup.jobs/cto-jobs returned HTTP 403, WorkInStartups.com detail gated by auth, LinkedIn returned auth-walled search shells, Hacker News Dec 2026 'Who is hiring?' thread surfaced one Series-A/founding-engineer lead (Bantor) but the application was email-only with no canonical permalink. No fabricated data.
- **Exclusions applied**: fractional / interim CTO postings and post-Series-B / growth-stage / public-company CTO postings, per the ownership rule. The sub-agent dropped three raw candidates this cycle for falling below co-founder-grade thresholds: Heather AI (2-3% equity), Skandax Nexus (0.1-1% equity), Trcym (hired-executive comp structure at $270K-$350K, no founder equity, 1-month-old repost at window edge).

**Tagging-consistency reconciliation**: the 2026-12 top-up sub-agent was prompted with the same explicit strict-tagging rubric adopted in 2026-11. Under this tight rubric on the fresh C-batch: T01 was tagged on 1 of 14 postings (post-C08 Shin AI Labs — the only JD explicitly staging technical vision and engineering-org-from-zero framing). T26 was tagged on 4 of 14 fresh postings (Verix, NapX, Telar, Pagyz — all with explicit 'generational company not just a paycheck' / 'with me (founder)' / 'co-founder' rejection-of-hire-framing). T28 (0-to-1 velocity) was tagged on 3 of 14 fresh postings (PieceWise 'Comfortable building fast with AI coding tools', Telar 'rather ship something real this week than plan it for a month', Paradev 'ship a feature to production in your first few days'). On the merged corpus, T01 EASES from 0.44 → 0.375 (aging out the 2026-09 batch which had every posting tagged T01 under the pre-strict rubric normalises the frequency downward). T26 RISES from 0.56 → 0.65 — now the second-highest theme after mod-102 architecture; the +0.09 climb under strict tagging continues the signal observed since 2026-10. T28 steadies at 0.45. **T07 (founder-scope security/compliance) crosses the 0.30 net-new-content threshold for the first time**, climbing from 0.24 → exactly 0.30 (12/40) — driven by regulated-domain fresh postings (post-C09 Abovo, post-C10 Ceryva, post-C11 Telar) on top of the 2026-11 regulated-domain climb. mod-107 ownership is unchanged; no net-new content.

**Delta this cycle**: no net-new curriculum modules, exercises, or projects. **All ten ≥0.30 themes already have an owner** (mod-101: T01, T26; mod-102: T02; mod-103 AI-native slice: T18, T19; mod-104: T04; mod-106: T28; mod-107: T07 (newly crossing); prereq ladder: T09; peer cpo-curriculum: T10). See [`.aicg/curriculum-plan-delta.json`](./.aicg/curriculum-plan-delta.json) for the empty-additions rationale, [`.aicg/job-requirements.json`](./.aicg/job-requirements.json) for the per-theme evidence, [`.aicg/research/runs/cto-2026-12/postings.compact.json`](./.aicg/research/runs/cto-2026-12/postings.compact.json) for the Nov-Dec top-up sample, [`.aicg/research/runs/cto-2026-11/postings.compact.json`](./.aicg/research/runs/cto-2026-11/postings.compact.json) and [`.aicg/research/runs/cto-2026-10/postings.compact.json`](./.aicg/research/runs/cto-2026-10/postings.compact.json) for the fully-carried-forward prior top-ups, and [`.aicg/research/runs/cto-2026-09/`](./.aicg/research/runs/cto-2026-09/) for the 2026-09 raw sample (aged out entirely this cycle; retained for historical traceability).

## Ownership rule

Assign primary coverage to the lowest-level role that genuinely requires the skill. Higher-level tracks link to that owner unless additional depth, architectural context, or leadership scope is required.

The **Co-Founder / CTO (level 25, Startup Leadership family)** sits at the top of the engineering org of a pre-seed → Series-A startup and owns the **engineering-leadership craft** of turning technology into a company capability:

- Technical strategy under uncertainty
- Build-vs-buy and platform choices
- First engineering hires and team topology
- Technical debt portfolio management
- Stage-by-stage org and stack scaling (0 → 5 → 50 engineers)
- Founder-scope security and compliance
- The CTO↔CEO / CTO↔board relationship, including technical due diligence

**Peer to** the other Startup Leadership tracks (see the pathway coverage table in [`CURRICULUM.md`](./CURRICULUM.md)) — `cpo-curriculum` (Product), `founder-ceo-curriculum` (Strategy / Fundraising / CEO), `startup-operations-governance-curriculum` (People / Governance), `startup-finance-fundraising-curriculum` (Finance), and `startup-product-gtm-curriculum` (GTM / Sales / Marketing).

**Defers down** to `startup-foundations` for the shared functional groundwork (company formation, stage vocabulary, unit-economics basics) and to the AI Infrastructure ladder for engineering-craft prerequisites (`ai-infra-junior-engineer` level 10, `ai-infra-engineer` level 20).

**Defers sideways** on engineering-craft depth to `ai-infra-team-lead` (level 30 — day-two engineering-management craft), `ai-infra-mlops` and `ai-infra-ml-platform` (level 25-30 — MLOps / platform depth for AI-native startups, including the *hands-on shipping* of LLM/agent product features surfaced at 0.51 this cycle), and `ai-risk-engineer` (level 25 — AI-safety hygiene the AI-native CTO consumes before hiring a dedicated risk engineer).

**Defers up** to `ai-infra-senior-architect` (level 45), `ai-infra-principal-engineer` (level 50), `ai-infra-principal-architect` (level 55) for post-Series-B scale-up architectural depth, and to `chief-ai-officer` (level 70) for AI-org executive scope at C-suite.

**Out of scope**: legal opinion (CTO briefs counsel, consumes counsel's opinion), external audit attestation (CTO owns readiness and evidence, not the attest opinion), and specialist advisor scope (patent, immigration, tax).

## Requirement themes

Coverage abbreviations:

- **mod-1XX** — a numbered module in this curriculum
- **peer** — deferred to a peer track (deep depth linked out)
- **prereq** — assumed prerequisite (documented in [`PREREQUISITES.md`](./PREREQUISITES.md))
- **up** — deferred up to a higher-level track

Frequency is `posting_count / 40`. The ≥0.30 net-new-content threshold requires ≥12 postings (12/40 = 0.30 exactly).

| # | Theme | Owner | Coverage | Frequency (n=40, 2026-12) | Δ vs 2026-11 |
|---|---|---|---|---|---|
| 01 | CTO role position on the ladder, stage-by-stage self-development plan | `cto` | mod-101 | **0.375 (15)** ✓ | -0.065 |
| 02 | Architecture under uncertainty — ADRs, C4, monolith-first, evolutionary architecture, ISO/IEC 25010 trade-offs | `cto` | mod-102 | **0.875 (35)** ✓ | +0.165 |
| 03 | Build-vs-buy and platform choices — cloud economics, vendor selection, AI-stack decisions | `cto` | mod-103 | 0.15 (6) | -0.05 |
| 04 | First engineering hires and team topology — hiring plan, interview loop, Team Topologies patterns | `cto` | mod-104 | **0.60 (24)** ✓ | +0.06 |
| 05 | Technical debt as a business decision — portfolio, cost-to-carry, refactor budget, deprecation vs. StranglerFig rewrite | `cto` | mod-105 | 0.025 (1)† | -0.025 |
| 06 | Scaling the org and the stack — 0 → 5 → 15 → 50 → 150 engineers transitions | `cto` | mod-106 | 0.05 (2) | -0.07 |
| 07 | Founder-scope security and compliance — SOC 2 Type I, GDPR / CCPA, HIPAA baseline, OWASP ASVS, SLSA, vendor DPA / BAA | `cto` | mod-107 | **0.30 (12)** ✓§ | +0.06 |
| 08 | CTO↔CEO relationship, board technical communication, technical due diligence | `cto` | mod-108 | 0.20 (8) | +0.03 |
| 09 | Python / TypeScript / cloud fluency at technical-co-founder depth | `ai-infra-junior-engineer` / `ai-infra-engineer` | prereq | **0.85 (34)** ✓ | +0.17 |
| 10 | Product discovery, roadmap, delivery-cadence fluency | `cpo-curriculum` | peer | **0.40 (16)** ✓ | +0.03 |
| 11 | CEO strategy, fundraising cadence, cap-table literacy | `founder-ceo-curriculum` | peer | 0.175 (7) | +0.005 |
| 12 | HR / people-ops / compensation / performance-management basics | `startup-operations-governance-curriculum` | peer | 0.175 (7) | -0.065 |
| 13 | Finance / runway / unit-economics basics | `startup-finance-fundraising-curriculum` | peer | 0.00 (0)‡ | — |
| 14 | GTM / enterprise-sales-motion basics | `startup-product-gtm-curriculum` | peer | 0.075 (3) | -0.025 |
| 15 | Delivery cadence, DORA four-key signals, blameless post-mortems | `cto` | mod-106 (slice) | 0.10 (4) | — |
| 16 | Day-two engineering-management craft (1:1s, career ladders, performance-management) | `ai-infra-team-lead` | peer | 0.025 (1) | -0.025 |
| 17 | Deep platform, distributed-systems, multi-region architecture beyond ~50 engineers | `ai-infra-senior-architect` / `ai-infra-principal-architect` | up | 0.025 (1) | +0.005 |
| 18 | AI-native platform decisions — foundation-model API vs. self-host, RAG / fine-tune / tool-use, inference cost economics | `cto` | mod-103 (AI-native slice) | **0.65 (26)** ✓ | +0.09 |
| 19 | Hands-on shipping of production LLM / agent product features (not demos) | `cto` (build-vs-buy) + `ai-infra-mlops` / `ai-infra-ml-platform` / `applied-ai-engineer` for shipping craft | mod-103 (AI-native slice) + peer | **0.525 (21)** ✓ | +0.035 |
| 20 | MLOps / model-lifecycle basics — evaluation, guardrails, fallbacks, monitoring, human-review paths | `ai-infra-mlops` | peer | 0.175 (7) | -0.025 |
| 21 | AI safety / responsible-AI hygiene at founder scale | `ai-risk-engineer` | peer + mod-107 slice | 0.075 (3) | -0.025 |
| 22 | Data privacy for AI — multi-tenant isolation, PII in prompts / logs, retention with foundation-model vendors | `cto` | mod-107 (privacy slice) + mod-103 (multi-tenancy) | 0.275 (11) | +0.055 |
| 23 | Enterprise-readiness — SSO / SAML / OIDC, SCIM, audit logs, ISO 27001 / SOC 2 as GTM enabler | `cto` | mod-103 (auth build-vs-buy) + mod-107 (compliance) + peer product-gtm | 0.075 (3) | -0.025 |

✓ = crosses the ≥0.30 net-new-content threshold — every one already has an owner (this repo or a peer track).
§ = **T07 newly crosses the threshold this cycle** (0.24 → 0.30 exactly), driven by regulated-domain fresh postings (Abovo authorization/testing/documentation, Ceryva fintech/accounting/responsible-AI, Telar GDPR-by-default). Fully covered by existing mod-107 at the founder-scope depth the JDs describe (SOC 2 TSC, GDPR, OWASP ASVS, DPA/BAA). No net-new module per the continuity-bias rule.
† = mod-105 retained despite low posting frequency because CTO Craft, Fournier, Larson, and Fowler all treat technical-debt framing as core CTO craft; the low frequency reflects JD blind spot, not curriculum irrelevance.
‡ = zero verbatim hits across four cycles reflects a persistent JD blind spot (founders/CEOs rarely name runway/unit-economics in the CTO JD even where the CTO opines on it), not curriculum irrelevance. Keep peer-linked.

## Emerging themes (threshold-crossing watch + below-threshold)

Fourth-cycle re-sampling under the strict-tagging rubric confirmed that every ≥0.30 theme already has a home. T07 newly crosses the threshold this cycle but is fully covered by mod-107. T26 (founder identity) continued to climb to 0.65 — now the second-highest theme after mod-102 architecture. See [`.aicg/job-requirements.json`](./.aicg/job-requirements.json) `emerging_themes_below_threshold` for full evidence per theme.

| Theme | 2026-12 Frequency (n=40) | 2026-11 Frequency (n=41) | Current coverage / recommendation |
|---|---|---|---|
| **Founder identity / equal-ownership expectation** — postings explicitly reject "CTO-in-name" or "senior hire" framing and demand a genuine co-founder | **0.65 (26)** ✓ | 0.56 (23) ✓ | mod-101 lesson 01 (`cto-ladder-pre-seed-to-series-b.md`) + exercise-04 (`curriculum-scope-and-deferral-contract.md`) already teach the co-founder-vs-hire distinction. The three-cycle trajectory 0.43 → 0.56 → 0.65 under strict tagging is a sustained signal. Fresh C-batch contributed 4 of 14 under strict reading (NapX "generational company not just a paycheck", Verix explicit co-founder, Telar "with me (founder)" + 3-month-unpaid framing, Pagyz "tech co-founder m/w/d"). **No new module or exercise this cycle** per the 'prefer citing existing content' rule, but this remains the strongest watch-item: if a next-cycle reviewer judges mod-101 exercise-04 reads too generically against this fresh JD vocabulary, a targeted mod-101 exercise forcing diagnosis of a verbatim JD is the right proposal. |
| **0-to-1 shipping velocity / MVP-in-weeks** | 0.45 (18) ✓ | 0.44 (18) ✓ | mod-102 (spikes with kill criteria) + mod-106 lesson 01 (`01-zero-to-five-first-process.md`) + exercise-01 (`exercise-01-zero-to-five-first-process-drill.md`) already teach the discipline. Under 2026-12 strict tagging only 3 of 14 fresh postings qualify (PieceWise "Comfortable building fast with AI coding tools", Telar "rather ship something real this week than plan it for a month", Paradev "ship a feature to production in your first few days") — consistent with the prior criterion. **No new module or exercise this cycle.** If a next-cycle reviewer judges mod-106 exercise-01 reads too abstractly against fresh JD language, add a targeted mod-106 exercise defending a 2-4 week MVP cadence. |
| **AI-native engineering workflow fluency** — Claude Code, Cursor, Codex, MCP tools in daily hands-on use | 0.15 (6) | 0.10 (4) | Prereq-owned by ai-infra-engineer. Climbed to 0.15 this cycle — 4 of 14 fresh postings carry explicit "AI coding tools / coding agents daily" framing (PieceWise, Abovo, Telar, Paradev). Still well below threshold but upward across the four-cycle series. Track in PREREQUISITES.md; if it crosses 0.25 next cycle, flag to the ai-infra-engineer / ai-infra-senior-engineer owner. |
| **Cost / FinOps for GPU / inference workloads** | 0.075 (3) | 0.05 (2) | Adjacent to mod-103 AI-native slice. Ticked up to 3 postings (Nixora infra abstraction + Aurify consumer-AI token-cost framing + Peptok foundation-model GPU/PyTorch infra cost). Reference; do not expand. |
| **Open-source strategy as moat** | 0.00 (0) | 0.03 (1) | Fell to 0 this cycle as the sole prior hit (post-01 Dunetrace) aged out. Adjacent to mod-103 and mod-108. Reference; do not expand. |
| **Fractional CTO / CTO-as-a-service** | 0.00 (0) | 0.00 (0) | Excluded on exclusion filter; separate market segment. Not covered. |
| **CTO community-of-practice membership** (CTO Craft, CTO Connection) | N/A | N/A | Not a JD-observable requirement. Documented in references; informational. |

## Authoritative references (grounding for canon-level material)

Grouped by kind. Full citations with `use` notes are in [`.aicg/job-requirements.json`](./.aicg/job-requirements.json) → `authoritative_references`.

**Startup-track shared foundation**

- [`startup-foundations` — FUNCTIONAL_CURRICULA.md and STARTUP_STAGES.md](https://github.com/ai-startup-curriculum/startup-foundations)
- [Y Combinator — Startup School Library](https://www.startupschool.org/library) and [Work at a Startup](https://www.workatastartup.com/)
- [Stanford CS183F — 'How to Start a Startup' (Sam Altman lecture series)](https://startupclass.samaltman.com/)
- [Paul Graham — Essays](https://paulgraham.com/articles.html)
- [Y Combinator's `The Startup CTO's Handbook` (Zach Goldberg, open source)](https://github.com/ZachGoldberg/Startup-CTO-Handbook)
- [CTO Craft community resources](https://www.ctocraft.com/)

**Engineering leadership canon**

- [Camille Fournier — 'The Manager's Path'](https://www.oreilly.com/library/view/the-managers-path/9781491973882/)
- [Will Larson — 'An Elegant Puzzle: Systems of Engineering Management'](https://lethain.com/elegant-puzzle/)
- [Will Larson — 'Staff Engineer: Leadership Beyond the Management Track'](https://staffeng.com/book)
- [Ben Horowitz — 'The Hard Thing About Hard Things'](https://www.harpercollins.com/products/the-hard-thing-about-hard-things-ben-horowitz)
- [Elad Gil — 'High Growth Handbook'](https://growth.eladgil.com/)
- [Charity Majors — 'The Engineer/Manager Pendulum' and 'What is a CTO?' essays](https://charity.wtf/2019/01/04/engineering-management-the-pendulum-or-the-ladder/)
- [Michael Lopp — 'Managing Humans' / Rands in Repose](https://randsinrepose.com/)

**Architecture and quality**

- [Michael Nygard — 'Documenting Architecture Decisions' (ADRs)](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [Simon Brown — C4 Model for visualising software architecture](https://c4model.com/)
- [Ford, Parsons, Kua — 'Building Evolutionary Architectures'](https://www.oreilly.com/library/view/building-evolutionary-architectures/9781491986356/)
- [Martin Fowler — 'StranglerFigApplication' and 'MonolithFirst'](https://martinfowler.com/bliki/StranglerFigApplication.html)
- [Sam Newman — 'Building Microservices' (2nd edition)](https://samnewman.io/books/building_microservices_2nd_edition/)
- [Martin Kleppmann — 'Designing Data-Intensive Applications'](https://dataintensive.net/)
- [Werner Vogels — 'Eventually Consistent'](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html)
- [ISO/IEC 25010:2023 — SQuaRE Software Quality Model](https://www.iso.org/standard/78176.html)
- [Matthew Skelton and Manuel Pais — 'Team Topologies'](https://teamtopologies.com/book)

**Product management (for the CTO ↔ CPO handshake)**

- [Marty Cagan — 'Inspired'](https://www.svpg.com/books/)
- [Marty Cagan and Chris Jones — 'Empowered'](https://www.svpg.com/books/)

**Delivery cadence and DORA**

- [Forsgren, Humble, Kim — 'Accelerate' + DORA State of DevOps reports](https://dora.dev/)
- [Winters, Manshreck, Wright (eds.) — 'Software Engineering at Google'](https://abseil.io/resources/swe-book)

**Vendor / platform reference (for build-vs-buy)**

- [ThoughtWorks Technology Radar](https://www.thoughtworks.com/radar)
- [CNCF Landscape](https://landscape.cncf.io/)
- [OpenAI Enterprise Privacy / BAA and vendor DPA references](https://openai.com/enterprise-privacy)

**Security and compliance (founder scope)**

- [AICPA — SOC 2 Trust Services Criteria](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2)
- [ISO/IEC 27001:2022 — Information security management systems](https://www.iso.org/standard/27001)
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [NIST SP 800-53 Rev. 5](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf)
- [GDPR (Regulation (EU) 2016/679)](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [CCPA / CPRA](https://oag.ca.gov/privacy/ccpa)
- [HIPAA Security Rule](https://www.hhs.gov/hipaa/for-professionals/security/index.html)
- [OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/)
- [OpenSSF SLSA](https://slsa.dev/)
- [OpenSSF Secure Software Development Fundamentals](https://openssf.org/education/)

**CTO ↔ CEO / board / technical due diligence**

- [Andreessen Horowitz — a16z operator library](https://a16z.com/library/) and [technical due-diligence checklist](https://a16z.com/tech-diligence-checklist/)
- [Sequoia Capital — Arc / Company Design library](https://www.sequoiacap.com/article/company-design-and-the-role-of-founders/)
- [First Round Review](https://review.firstround.com/)
- [Lenny's Newsletter — Engineering / CTO track](https://www.lennysnewsletter.com/)
- [NFX / Founders Fund founder content](https://www.nfx.com/)

**Foundational startup framing**

- [Eric Ries — 'The Lean Startup'](https://theleanstartup.com/)

## Salary evidence (2026-12 cycle, n=40)

Cash disclosed on 17 postings; equity disclosed on 36 postings. USD conversion applied to GBP@1.30 and EUR@1.10. One Japanese (Aurify) and one Indian (Zintellix) posting show local-market cash bands well below US/UK/EU and should not be averaged with Western figures.

**Deliberately not aggregated across stages** — the Co-Founder / CTO market is bimodal (pre-funded technical co-founders with founder equity and near-zero cash vs. post-Series-A CTOs with market-rate cash and smaller equity) AND geo-stratified (US / EU / UK bands differ sharply from Asia / India / Japan bands).

| Stage | Cash-disclosed n | Cash range (USD) | Cash representative band | Equity notes |
|---|---|---|---|---|
| pre-seed | 6 | $0–$140K spread | Pre-seed pre-funding cash remains cash-light / equity-heavy. The six 2026-12 disclosures span $0 (equity-only: Elisa For Life, GV Correct) → $60K-$80K (NapX) → $100K-$140K (PieceWise — a notable upward signal but not yet a trend) + Telar's "3 months unpaid; competitive post-raise" framing. Treat the 2026-09 cycle's ~$90K-$180K USD US pre-seed band as the aspirational post-funding band. | Co-founder equity continues to dominate — 30 of 32 pre-seed postings disclose equity, bimodal: genuine co-founder 8-50% (26 postings, up from 21) vs. senior founding-hire 1.5-4% (3 postings — including Shin AI Labs 1.5-4% which reads as hired-executive pre-seed). European pre-seed postings cluster around 20-30% with multi-month unpaid runway (Telar, Pagyz, Verix). |
| seed | 11 | $14K–$270K spread | ~$150K–$225K USD US seed CTO cash band holds steady — fresh Paradev $175K-$225K sits mid-band. Non-US seed postings calibrate much lower: Peptok $39K-$52K (UK £30K-£40K — notably below the US band despite UK/EU premium), Aurify $40K-$70K (Japan), Zintellix $14K-$22K (India). Include non-US in geo-stratified analysis; exclude when quoting a US CTO benchmark. | Founding-engineer / early-CTO-hire equity remains 0.10-2.00% for US seed postings (Paradev 1.0-1.5%). European seed CTO postings skew founder-grade even at seed (Peptok 15-20% — reflects a technical-founder-less startup with very-hands-on CTO role). Asia seed opens wider (Zintellix 1-10%, Vi3W 1-10%). |
| series-a | 0 | N/A | **N=0 FOR THE THIRD CONSECUTIVE CYCLE** — all 2026-09 Series-A postings aged out by 2026-10, and no new Series-A CTO postings were sampled in the 2026-10, 2026-11, or 2026-12 top-up windows. The 2026-12 sub-agent surfaced two Series-A-adjacent leads (Bantor on HN Dec 2026 — email-only; PunttAI on Wellfound — Head of Engineering framing, not CTO) but neither qualifies. Treat the pre-existing $180K-$300K US Series-A CTO band as informational only. Next cycle MUST actively re-prioritise Series-A sourcing through direct outreach: YC Series-A graduate list, Lenny's startup board (Series-A filter), Techstars Series-A tracks, First Round referenced companies, Meritech / Accel / a16z portfolio-at-Series-A listings. | No Series-A equity data for the third consecutive cycle (n=0). |

Full ranges (verbatim, USD) in [`.aicg/job-requirements.json`](./.aicg/job-requirements.json) `salary_evidence.per_stage_ranges`.

---

<!-- aicg:maintained-by -->
Maintained by [VeriSwarm.ai](https://veriswarm.ai)
