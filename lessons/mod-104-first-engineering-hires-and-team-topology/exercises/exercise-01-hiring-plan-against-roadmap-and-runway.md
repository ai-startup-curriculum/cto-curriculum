# Exercise 01 — Hiring Plan Against Roadmap and Runway

**Module:** `mod-104-first-engineering-hires-and-team-topology`
**Planned time:** ~3 hours
**Chapter this builds on:** [`01-hiring-plan-against-roadmap-and-runway.md`](../01-hiring-plan-against-roadmap-and-runway.md)

## Problem statement

Author a **one-page hiring plan** for the next twelve
months of your (or a real reference) startup that
would survive a board conversation about **runway** and
**hiring pace**. The plan must be pinned to the
technical roadmap (why *these* hires and not others),
to the current runway (can we afford them), and to a
funding-stage-appropriate compensation band (at what
price), and must use a **fully-loaded per-engineer
cost** — not base salary — in its arithmetic.

The point of the drill is not to fill in a template. It
is to convert an implicit "we should hire soon" into an
explicit, defensible sequence that names the trigger for
each role, the cost per year, and the contingency if the
next raise slips a quarter.

## Requirements

Produce a **one-page hiring plan** (roughly one screen
when rendered), plus a **short summary paragraph** on
the runway impact and the two sensitivity scenarios the
board is likely to press on.

### The plan itself

- **Between 4 and 8 rows.** Each row is one role. Fewer
  than 4 is under-planning at seed / Series-A; more
  than 8 in twelve months is either an unusually well-
  funded startup (in which case say so) or an
  unrealistic pace.
- **Every row must include** all of the following
  columns; do not drop any:
  - `#` — the target hire order.
  - `Role` — the noun; be specific ("senior back-end
    engineer with distributed-systems depth", not
    "engineer").
  - `Seniority` — a level on your (or a plausible
    placeholder) career ladder — see chapter 06.
  - `Team` — the team this hire joins, per the topology
    of the target stage (see [`chapter 04`](../04-team-topologies-at-startup-scale.md)).
  - `Trigger (roadmap item / signal)` — the specific,
    observable condition that makes this hire the right
    next hire. "We need more capacity" is not a trigger.
    "CTO IC time drops below 40% for two consecutive
    weeks and code-review lead time exceeds one business
    day" is.
  - `Target start` — a month offset from today (e.g.
    "month +5"), not a calendar date; the plan is
    trigger-driven, not calendar-driven.
  - `Fully-loaded cost / year` — using the fully-loaded
    multiplier from chapter 01 (typically 1.3-1.5x base
    in the US); note the multiplier you used and the
    source you got it from.
  - `Comp band source` — the public reference the base
    and equity are pulled from — e.g. Levels.fyi,
    Pave, Carta, Index Ventures Option Plan.
  - `Contingent on` — cash-in-bank, next-raise close,
    a specific customer commitment, or a specific
    other hire being made first.
  - `Hiring manager` — the person who owns the loop
    for this role. If it is "TBD", the row is not
    ready.

### The summary paragraph

After the table, write **200-500 words** that answer:

- **Total added burn per year** — the sum of the
  fully-loaded costs.
- **Resulting months-of-runway shift** — assuming no
  revenue change and no raise, how many months of
  runway does this plan consume?
- **Sensitivity scenario A — raise slips one quarter.**
  Which rows come off the plan? Which move to a later
  target start? What happens to the roadmap items
  those rows were the answer to?
- **Sensitivity scenario B — you cannot find the two
  most senior hires inside the target window.** What
  is the fallback? (Two mid-senior hires? Roadmap
  slip? Delayed platform investment?)
- **The specific board question you are most nervous
  about.** Name it, and note the answer you would give
  today.

### Format and location

Author the plan as a Markdown table in a real repo, in
a `docs/hiring/hiring-plan.md` or equivalent path. The
summary paragraph belongs in the same file, below the
table.

The plan is a *living* artifact. Add a `Version: v0`
and today's date at the top; add a `Next review:`
date one month out. The plan is intended to be re-read
at every monthly board update.

### Canonical reading list

A short section at the bottom of
`docs/hiring/hiring-plan.md` listing the public
primary-source references the `Fully-loaded cost / year`
and `Comp band source` columns rest on — listed once
here rather than re-cited row-by-row. Each row cites the
slug (e.g. `Levels.fyi`, `Index Ventures Option Plan`);
the URL and the one-line note on what the reference is
load-bearing for live here:

- **[U.S. Bureau of Labor Statistics — Employer Costs
  for Employee Compensation (ECEC)](https://www.bls.gov/news.release/ecec.toc.htm)**
  — the canonical US primary source for employer costs
  by compensation component. The quarterly release
  publishes hourly employer costs and each component's
  share of total compensation, split into **wages and
  salaries** and **total benefits**, with benefits
  broken into **paid leave**, **supplemental pay**,
  **insurance**, **retirement and savings**, and
  **legally required benefits** (see the BLS
  [ECEC technical note](https://www.bls.gov/ncs/ect/)
  and the [NCS Handbook of Methods](https://www.bls.gov/opub/hom/ncs/)
  for the standing component definitions and the
  scope boundary of what the release measures). Two
  rows carry most of the signal for a US seed /
  Series-A hiring plan: the **private-industry** row
  (reported in the civilian-workers table and the
  private-industry table of the current release) and
  the **"management, professional, and related"**
  occupational row (reported in the occupational-group
  table). The ECEC-derived multiplier the plan uses
  in the `Fully-loaded cost / year` column is computed
  as the inverse of the wages-and-salaries share of
  total compensation for the row that most closely
  matches the plan's hiring profile — not against the
  1.3-1.5x rule of thumb alone.

  **ECEC is a lower bound on the chapter's fully-
  loaded cost model, not a drop-in substitute for
  it.** ECEC measures the compensation components that
  flow through payroll — wages and salaries, paid
  leave, supplemental pay (bonuses, shift
  differentials), insurance (health, life, STD / LTD),
  retirement and savings (401(k) match, pension), and
  legally required benefits (Social Security, Medicare,
  unemployment insurance, workers' compensation) —
  because those are the components inside the National
  Compensation Survey's scope of "employer costs for
  employee compensation." The chapter's fully-loaded
  number also includes line items the NCS scope does
  not cover: **recruiting cost** (agency fee or the
  loaded cost of in-house recruiter time and founder /
  CTO interview hours), **per-seat vendor cost**
  (GitHub, Linear / Jira, Datadog, cloud IDE, Notion,
  1Password, laptop-management, VPN), and **one-off
  ramp cost** (laptop and peripherals, relocation /
  immigration, the productive time of the team members
  onboarding the new hire). Treat the inverted ECEC
  ratio as the **payroll-side** multiplier and add the
  off-payroll components from the chapter's model on
  top, each cited to the invoice, agency contract, or
  SaaS-seat cost that generates it. Record the
  release quarter in the plan footer so the next
  reader can tell which ECEC snapshot the payroll-
  side multiplier rests on and can re-run the lookup
  when the next quarterly release lands.
  <!-- needs-research: the current-quarter ECEC
  wages-as-share-of-total-compensation ratio for the
  "management, professional, and related" row and
  the private-industry row, published in the latest
  quarterly ECEC release at
  https://www.bls.gov/news.release/ecec.toc.htm.
  Record the release quarter alongside the ratio and
  cross-reference against the chapter's 1.3-1.5x
  multiplier range, noting that the ECEC-derived
  figure is the payroll-side lower bound and the
  chapter's range folds in the off-payroll
  components (recruiting, per-seat vendor, ramp) that
  the NCS scope excludes. -->
- **[Levels.fyi](https://www.levels.fyi/)** —
  crowdsourced base + equity by level and geography.
  Primary source for the base-salary side of rows at
  seed / Series-A stage; the FAANG columns are
  denser, but the seed / Series-A columns are
  sufficient to calibrate trajectory shape per role.
- **[Index Ventures Option Plan](https://www.indexventures.com/optionplan/)**
  — the founder-facing public reference for founding-
  engineer and early-employee equity ranges by stage.
  Primary source for the equity side of the comp band
  on the first three to five rows.
- **[Carta — State of Startup Compensation](https://carta.com/blog/)**
  — Carta's aggregated cap-table and equity data,
  published on a roughly semi-annual cadence. Primary
  source for the equity-grant band by stage on the
  post-founding rows; use alongside Index Ventures
  Option Plan rather than instead of it.
- **[Y Combinator Startup School library](https://www.startupschool.org/library)**
  — YC's founder-facing rules of thumb on founding-
  engineer equity, published for the YC batch audience.
  Used as the seed-stage equity calibration when the
  Carta or Index Ventures row does not resolve the
  specific grant.
- **[Pave](https://www.pave.com/)** — the paid People /
  HR benchmark the comp band is formally priced against
  before an offer is drafted. Typically not CTO-
  accessible directly; annotate affected rows
  `<comp: pending Pave / Radford benchmark>` and cite
  the Levels.fyi placeholder in the interim.

Bundling the references here, rather than scattering
them across the starter-guidance bullets, is what makes
the plan reproducible: the next reader (first EM,
fractional CFO, lead investor) can replay the lookups
without hunting through prose.

## Starter guidance

- **Base is not the cost.** If your plan's per-row
  cost is the base salary, redo the arithmetic. The
  fully-loaded multiplier (typically 1.3-1.5x in the
  US) must be applied and cited.
- **Do not invent numbers you cannot verify.** If you
  do not know your current burn, write `<burn: CFO to
  confirm; using $X placeholder>`; do not guess. If
  you do not know the current comp band from a public
  reference, write `<comp: [Levels.fyi](https://www.levels.fyi/)
  / [Pave](https://www.pave.com/) lookup pending>` and
  use a placeholder.
- **Anchor each hire to the roadmap.** The trigger
  column should reference a specific roadmap item
  (customer commitment, compliance milestone, scale
  threshold, build-vs-buy row from [`mod-103`
  exercise 01](../../mod-103-build-vs-buy-and-platform-economics/exercises/exercise-01-build-vs-buy-matrix-for-five-real-choices.md))
  or a specific engineering-operations signal (CTO
  calendar composition, code-review lead time, on-call
  load).
- **Distinguish cash-in-bank hires from raise-
  contingent hires.** Every row's `Contingent on`
  column should be explicit. Blurring the two is how
  offer letters go out that cannot be funded.
- **Name the hiring manager.** At founding-team scale
  it is the CTO for every row; that is fine, but write
  it down. At Series-A the first EM (chapter 05) will
  own some rows; note the split.
- **Name the primary sourcing channel per row, not
  just the hiring manager.** [Chapter 01's board-
  conversation section](../01-hiring-plan-against-roadmap-and-runway.md#board-conversation-shape)
  is direct: a competent board member will not ask
  "have you thought about diversity" as a surprise
  fifth question — but a plan whose pipeline defaults
  to `referral` on every row *is* the failure mode
  that question would be surfacing, and the CTO
  should have named the referral-network bias before
  the meeting. For each row, record the primary
  sourcing channel the plan assumes — `referral`,
  `inbound via a named public artifact` (a specific
  conference talk, blog post, or open-source project
  the role is meant to pull candidates from),
  `agency / specialist recruiter` (name the firm or
  the agency class), `direct-sourced against a named
  candidate list` (e.g. a conference attendee list, a
  GitHub-topic shortlist), or `contract-to-hire via
  [specific platform / network]` — alongside the
  trigger. More than two consecutive `referral-only`
  rows is a flag that the pipeline will look like the
  CTO's existing network — whose shape is set by past
  collaborators, past employers, and the communities
  the CTO already participates in — rather than by
  the roadmap's archetype mix, and is the specific
  anti-pattern chapter 01 names. The channel-bias
  rubrics and the interview-loop that actually
  consumes this pipeline are authored in
  [`exercise 02`](exercise-02-interview-loop-and-rubrics-authoring.md);
  this bullet is the hand-off to that exercise, not
  a substitute for it. Where the channel is not yet
  decided, write `<sourcing: TBD; default assumption
  referral>` so the ambiguity is visible rather than
  silent.
- **Do not put all founding-engineer archetypes in
  the plan.** By hire #4 or #5 the roadmap requires
  specialists — a data engineer, a security engineer,
  a first platform / SRE — not five more T-shaped
  generalists. Use chapter 04's topology to steer the
  specialism mix.
- **Include the first-EM row** (chapter 05) if the
  team crosses 6-8 direct reports to the CTO inside
  the plan horizon. Skipping it is the most common
  omission at the seed → Series-A transition.
- The exercise composes with — but does not require —
  the [`mod-102` exercise 02 ADR set](../../mod-102-architecture-under-uncertainty/exercises/exercise-02-adr-authoring-for-three-real-decisions.md)
  and the [`mod-103` exercise 01 matrix](../../mod-103-build-vs-buy-and-platform-economics/exercises/exercise-01-build-vs-buy-matrix-for-five-real-choices.md).
  If either is authored, use it as the source for
  which "build" rows have hiring consequences.
- **Cite the public references in the `Comp band source`
  column.** Chapter 01 names the canonical set; use the
  ones you have access to and cite the URL so the next
  reader can reproduce the lookup:
  - [Levels.fyi](https://www.levels.fyi/) for base +
    equity by level and geography. The seed / Series-A
    columns are thinner than the FAANG columns but
    sufficient to calibrate the trajectory shape.
  - [Index Ventures Option Plan](https://www.indexventures.com/optionplan/)
    for founding-engineer and early-employee equity
    ranges by stage; the canonical founder-facing public
    reference for the equity side of the band.
  - [Carta State of Startup Compensation](https://carta.com/blog/)
    posts for equity-grant band by stage, drawn from
    Carta's aggregated cap-table data.
  - [Y Combinator Startup School library](https://www.startupschool.org/library)
    for the YC founder-facing rules of thumb on
    founding-engineer equity.
  - [Pave](https://www.pave.com/) if your People lead
    subscribes to the paid benchmark; otherwise note
    `<comp: pending Pave / Radford benchmark>` in the
    affected rows and cite the Levels.fyi row you used
    as the placeholder.
- **The fully-loaded multiplier is a CFO number, not a
  CTO guess.** Chapter 01's 1.3-1.5x rule of thumb is a
  calibration band, not a sourced figure for your
  jurisdiction; your CFO or fractional-CFO computes the
  actual multiplier against your real benefits plan,
  payroll-tax jurisdiction, and recruiting-cost
  assumption. The primary-source cross-check is the
  [BLS ECEC](https://www.bls.gov/news.release/ecec.toc.htm)
  wages-as-share-of-total-compensation ratio for the row
  that most closely matches your hiring profile (see the
  ECEC entry in the [Canonical reading list](#canonical-reading-list)
  above for which rows to read and which components the
  release breaks total compensation into); the inverse
  of that ratio is the component-summed multiplier that
  the 1.3-1.5x rule of thumb is a rounded, US-wide
  version of. Note the multiplier you used *and*
  whether it is the placeholder, the ECEC-derived
  cross-check, or the CFO-confirmed number computed
  against your actual benefits plan and jurisdiction.
- **Equity is a dilution budget, not a cash cost.** The
  `Fully-loaded cost / year` column is cash; the equity
  grant is tracked separately per the chapter's
  distinction. Do not fold the equity grant's dollar-
  value snapshot into the burn arithmetic — it hides
  the cash picture the board is actually pressing on.

## Acceptance criteria

Your plan is complete when a reader (co-founder,
first EM, technical advisor, or first-round investor)
can:

- Read the table and understand the twelve-month
  sequence of hires, why each is next, and what
  triggers each — without asking a follow-up
  question.
- Identify at a glance which rows the company can
  afford out of current cash and which are contingent
  on the next raise closing.
- Sum the fully-loaded costs and reproduce your
  runway-shift number.
- Read the two sensitivity paragraphs and see that
  the plan has thought about what happens when the
  world doesn't cooperate.
- Cross-reference the plan to at least one roadmap
  item (customer commitment, compliance milestone,
  build-vs-buy row) per hire — no orphan rows.
- Identify the hiring manager for each row; no "TBD"
  entries in that column.
- Identify the **primary sourcing channel** for each
  row — referral, inbound via a named public
  artifact, agency / specialist recruiter, direct-
  sourced against a named candidate list, or
  contract-to-hire. More than two consecutive
  `referral-only` rows is a flag that the pipeline
  will mirror the CTO's existing network rather than
  the roadmap's archetype mix;
  [chapter 01's board-conversation section](../01-hiring-plan-against-roadmap-and-runway.md#board-conversation-shape)
  names this as the specific anti-pattern a competent
  board member would surface if the plan does not
  surface it first. The downstream channel-bias and
  interview-loop rubrics are authored in
  [`exercise 02`](exercise-02-interview-loop-and-rubrics-authoring.md).

The output of this exercise feeds directly into every
subsequent exercise in this module:

- Exercise 02 authors the interview loop that fills
  the earliest role in the plan.
- Exercise 03 authors the founding-engineer profile
  that the first three rows draw against.
- Exercise 04 draws the topology the plan populates.
- Exercise 05 runs the promote-vs-hire drill for the
  first-EM row.
- Exercise 06 authors the ladder and comp band the
  plan's `Seniority` and `Fully-loaded cost` columns
  reference.

The plan also becomes an artifact in the capstone
[`project-101`](../../../projects/project-101-first-year-technical-strategy-for-one-seed-startup)
first-year technical-strategy package.
