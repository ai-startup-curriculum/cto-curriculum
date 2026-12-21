# Exercise 06 — Org Chart, Career-Ladder v0, and Comp-Band Authoring

**Module:** `mod-104-first-engineering-hires-and-team-topology`
**Planned time:** ~3.5 hours
**Chapter this builds on:** [`06-org-chart-career-ladder-and-comp-band.md`](../06-org-chart-career-ladder-and-comp-band.md)

## Problem statement

Author the **three artifacts** that chapter 06 names —
the **org chart**, the **career-ladder v0**, and the
**compensation band** — for your (or a real reference)
startup, wired together as a single reviewable package
that a first-round investor's technical due-diligence
reviewer could read in fifteen minutes.

The point of the drill is not to draft polished HR
paperwork. It is to force the CTO to make the specific
decisions the artifacts *encode* — who reports to whom
at your current stage, what "senior" actually means on
your team, and what the company pays a level 2 engineer
in your target geography — and to have written them
down before the first calibration cycle, the first
compensation-review conversation, or the first
technical-DD reviewer forces the question.

## Requirements

Produce **three files** in a `docs/org/` directory (or
the equivalent in your repo), cross-linked from a
short `docs/org/README.md` index:

- `docs/org/org-chart.md` — the one-page org chart.
- `docs/org/career-ladder-v0.md` — the ladder v0.
- `docs/org/comp-band.md` — the compensation band.

Every file has a **version and date** at the top and a
`Next review:` date one to twelve months out per
chapter 06's re-run rhythm. A v0 without a version and
a review cadence is a v0 that will not survive contact
with the next stage transition.

### Artifact 1 — the org chart

Author a **one-page** org chart, Mermaid or ASCII (do
not use an HR-tool export; chapter 06 is direct on
why). It must show, for the *current* headcount at your
startup:

- Every current person, by role — names OK if the file
  is internal-only; otherwise archetypes ("Senior FE
  engineer #1"). Do **not** include personally
  identifying information in a file that will be shared
  beyond a private founder audience.
- Every open requisition from your exercise 01 hiring
  plan, marked `TBD — <role>`, positioned in the team
  it will join.
- The reporting lines — including the CTO's own direct
  reports, and any temporary reporting lines (an
  enabling engineer embedded with a stream-aligned
  team, an IC on a temporary rotation).
- The **team-type label** for each team — stream-
  aligned / platform / enabling / complicated-subsystem
  — per exercise 04's topology map. If your exercise 04
  output covers three stages, this file uses the stage
  closest to your *current* headcount as the canonical
  chart, and links to the 15 / 25 diagrams as
  successors.
- The **version and date** in the header. A chart
  without a version is one nobody trusts is current.

Below the diagram, write a **short caption paragraph**
(100-200 words) that answers:

- Which topology stage (from exercise 04) does this
  chart correspond to?
- Which reporting line is the one you are *least sure
  about* — and what would tell you it is wrong?
- Where does the CTO's own IC time land on the chart —
  named team, or "player-coach across teams"?

### Artifact 2 — the career-ladder v0

Author a **ladder v0** with **two tracks** — engineering
IC and engineering management — and **three or four
levels per track** (chapter 06's compression bar). More
levels at v0 is over-fitting; fewer than three is
under-specified.

For each level on each track, fill in the **four
dimensions** with **two-to-four short behavioural
anchors** each:

- **Scope** — how large is the surface this person
  owns? How ambiguous can the surface be?
- **Impact** — the size of outcome this level is
  responsible for.
- **Behaviour** — how they work with others; mentoring,
  feedback, disagreement, collaboration.
- **Craft** — technical depth expected (IC track) or
  management craft expected (EM track).

**Anchors must reference your actual systems and
teams.** Chapter 06's guidance is that copying anchors
from a public ladder produces a document that describes
a company you are not. Do not copy the anchors from
[Rent the Runway](https://dresscode.renttherunway.com/blog/ladder),
[CircleCI](https://github.com/circleci/engineering-competency-matrix),
or any of the ladders on
[progression.fyi](https://www.progression.fyi/); read at
least two of them *for structure*, then rewrite the
anchors against the subsystems and product surfaces
your team actually has.

**Explicit "v0" header.** The file must open with a
statement of what the ladder is and is not — v0, not
final; expected rewrite at the first-EM trigger, and
again at Series-B; describes what levels *are* and not
what an individual engineer must accomplish to be
promoted; maps to but is not the same as the
compensation band. Chapter 06's "what the ladder v0 is
*not*" list is the source for this section.

### Artifact 3 — the compensation band

Author the compensation band for the levels in your
ladder v0, with:

- **Base salary band** — low / mid / high per level,
  per geography tier (or as a single number if you have
  a location-independent policy). Publish the tier
  definition or the location-independent policy
  explicitly.
- **Equity grant band** — low / mid / high per level,
  expressed as **percent of the current cap table**
  (with the current-round implied dollar value included
  as a *snapshot*, not a promise).
- **Non-cash benefits band** — the health plan tier,
  the 401(k) match rate, the parental leave policy, the
  equipment budget. A single canonical description per
  band — not a bullet per benefit copied from the
  vendor.
- **Geography rule** — explicitly *one* of:
  location-adjusted (with tier definition) or location-
  independent. "We'll negotiate per candidate" is *not*
  a geography rule and is the failure mode chapter 06
  is written against.
- **Reference footnote** — cite the public references
  the band is calibrated against. At minimum:
  [Levels.fyi](https://www.levels.fyi/), the [Index
  Ventures Option Plan](https://www.indexventures.com/optionplan/),
  and either [Pave](https://www.pave.com/) (if you or
  your People lead subscribes) or the [Carta State of
  Startup Compensation](https://carta.com/blog/) posts
  for equity bands by stage.

**Do not invent numbers you cannot verify.** If your
company has not benchmarked against a paid survey yet,
mark the affected cells `<comp: pending [Pave](https://www.pave.com/)
/ [Radford](https://radford.aon.com/) benchmark; using
[Levels.fyi](https://www.levels.fyi/) seed row as placeholder>`
and cite the placeholder. Chapter 06's failure mode
"the comp band without a geography rule" and the
sibling failure mode "the comp band with fabricated
numbers" both start with a CTO who guessed rather than
annotated.

### The index — `docs/org/README.md`

A short (200-400 word) file that:

- Links to the three artifacts.
- Names the **stage transition** that will trigger the
  v0 → v1 rewrite of the ladder, per chapter 06 (first-
  EM trigger, VP-Eng trigger, Series-B).
- Names the **hand-off boundary** to the two peer
  tracks: [`ai-infra-team-lead`](../../../ai-infra-team-lead-learning)
  (day-two management craft) and
  [`startup-operations-governance-curriculum`](https://github.com/ai-startup-curriculum/startup-operations-governance-curriculum)
  (People pillar). State explicitly what the CTO owns
  in these files, and what the two peer tracks own that
  the CTO consumes.
- Names the **annual re-run rhythm** for each artifact
  — org chart at every topology change, ladder at every
  calibration cycle (~6 months) and at each stage
  transition, comp band annually and at each material
  hiring-plan shift.
- Includes the two-sentence answer to the meta-question
  below.

### The meta-question

At the bottom of the index file, answer in 200-400
words:

- Which of the three artifacts was **hardest to write
  down**, and why? (Common honest answers: "the ladder,
  because we don't have a shared vocabulary yet"; "the
  comp band, because I don't want the team to see the
  low end of the range".)
- Which failure mode from chapter 06 is your v0 **most
  susceptible to** — the unwritten ladder, the copied
  ladder, the geography-free comp band, the untrusted
  org chart, or the v0-that-was-v-final? Name the one,
  and name the specific counter-measure you built into
  the artifact against it.
- Which line in your ladder v0 do you expect to **argue
  hardest about** in the first calibration cycle
  (typically 6 months out)? Name it now, so future-you
  is not surprised.

### Canonical reading list

A short section at the bottom of `docs/org/README.md`
listing the public primary-source references the three
artifacts rest on — listed once here rather than
re-cited in each artifact. Each row cites the slug
(e.g. `Levels.fyi`, `Index Ventures Option Plan`); the
URL and the one-line note on what the reference is
load-bearing for live here. The set mirrors chapter
06's two reference sub-sections ("Public references to
borrow structure from" for the ladder and "Public
references for calibrating the band" for the comp
band), bundled so a next reader (first EM, People lead,
technical-DD reviewer) can replay the lookups without
hunting through prose.

**Org chart — the four team-type labels, read for
the vocabulary itself (not the examples):**

- **Matthew Skelton and Manuel Pais — *Team
  Topologies: Organizing Business and Technology
  Teams for Fast Flow*** (IT Revolution Press) —
  [teamtopologies.com/book](https://teamtopologies.com/book).
  The primary source for the four team types the
  chart labels each team with — **stream-aligned**,
  **platform**, **enabling**,
  **complicated-subsystem** — and for the three
  interaction modes (Collaboration, X-as-a-Service,
  Facilitating) a chart with temporary reporting
  lines (an enabling engineer embedded with a
  stream-aligned team) is implicitly annotating.
  Exercise 04 is the module's primary applier of
  the vocabulary; Artifact 1 here inherits the
  labels unmodified so the org chart and the
  topology map are reading the same glossary.
- **[Team Topologies — Key Concepts](https://teamtopologies.com/key-concepts)**
  — the public summary page the book's authors
  maintain. Load-bearing as the shorter reference
  when a next reader (first EM, People lead) is
  skimming the labels rather than reading the book.

**Ladder structure — read for shape, not for anchors:**

- **[progression.fyi](https://www.progression.fyi/)**
  — the public library of published engineering
  ladders from real companies (Rent the Runway,
  Kickstarter, Monzo, GitLab, and dozens of others).
  The single best-organised starting point for the two
  "read for structure" passes chapter 06 asks for.
- **[Rent the Runway engineering ladder](https://dresscode.renttherunway.com/blog/ladder)**
  — the ladder Camille Fournier open-sourced during her
  time as CTO, the one *The Manager's Path* itself
  points toward. Mirrored at
  [github.com/renttherunway/dresscode-project](https://github.com/renttherunway/dresscode-project).
  Load-bearing for the four-dimensions-per-level shape
  (scope / impact / behaviour / craft) the v0 inherits.
- **[CircleCI engineering competency matrix](https://github.com/circleci/engineering-competency-matrix)**
  — a public competency matrix with the IC and EM
  tracks separated and the level anchors written at a
  granularity comparable to a startup v0; context at
  [circleci.com/blog](https://circleci.com/blog/). Load-
  bearing as the second structural read.

**Compensation calibration — cite the row, not the
aggregate:**

- **[Levels.fyi](https://www.levels.fyi/)** —
  crowdsourced base + equity by level, location, and
  stage. Primary source for base-salary rows at seed /
  Series-A; the FAANG columns are denser than the seed
  / Series-A columns but the trajectory shape is
  sufficient to calibrate per-level ratios.
- **[Index Ventures — The Option Plan](https://www.indexventures.com/optionplan/)**
  — the founder-facing public reference for founding-
  engineer and early-employee equity ranges by stage.
  Primary source for the equity side of the first three
  to five rows of the comp band.
- **[Carta — State of Startup Compensation](https://carta.com/blog/)**
  — Carta's aggregated cap-table and equity data,
  published on a roughly semi-annual cadence. Primary
  source for the equity-grant band by stage on the
  post-founding rows; use alongside the Index Ventures
  Option Plan rather than instead of it.
- **[Y Combinator Startup School library](https://www.startupschool.org/library)**
  — YC's founder-facing rules of thumb on founding-
  engineer equity, published for the YC batch audience.
  Useful as the seed-stage cross-check when the Carta
  or Index Ventures row does not resolve the specific
  grant.
- **[Pave](https://www.pave.com/)** — the paid startup-
  compensation benchmark most People leads at seed /
  Series-A subscribe to. Typically not CTO-accessible
  directly; annotate affected rows `<comp: pending Pave
  / Radford benchmark>` and cite the Levels.fyi
  placeholder in the interim.
- **[Radford Global Technology Survey](https://radford.aon.com/)**
  — the established enterprise-compensation survey.
  Less useful at seed than Pave but appears in later-
  stage conversations and in the People-lead hand-off
  once the comp band becomes a shared artifact.

**Books the artifacts anchor to:**

- **Camille Fournier — *The Manager's Path*** —
  [oreilly.com](https://www.oreilly.com/library/view/the-managers-path/9781491973882/).
  The CTO / VP-Eng / EM chapters describe the
  behaviour-anchor structure the v0 uses, and the
  calibration-meeting chapter is the closest canonical
  reading on the ladder's re-run rhythm.
- **Will Larson — *Staff Engineer*** —
  [staffeng.com/book](https://staffeng.com/book). The
  Tech-Lead / Architect / Solver / Right-Hand archetype
  vocabulary the top-of-IC-track (L3) anchors reference.

Bundling the references here, rather than scattering
them across the starter-guidance bullets, is what makes
the package reproducible: a next reader can replay the
lookups from one place and can tell at a glance whether
a cell in the comp band is backed by a cited row or by
a placeholder annotation.

## Starter guidance

- **Read at least two public ladders for structure —
  do not copy anchors.** The starting set:
  [progression.fyi](https://www.progression.fyi/),
  [Rent the Runway](https://dresscode.renttherunway.com/blog/ladder)
  (Camille Fournier's open-sourced ladder — the one
  *The Manager's Path* references), and the [CircleCI
  Engineering Competency Matrix](https://github.com/circleci/engineering-competency-matrix).
  Structure travels; anchors do not.
- **Wire the three artifacts together.** The org chart
  references the ladder for level (the "Senior FE
  engineer" node on the chart is a specific level on
  the ladder); the ladder references the comp band per
  level; the comp band references the geography of the
  ladder's assumed employees. A package where the three
  artifacts don't reference each other is three
  documents, not a package.
- **Cross-link the topology (exercise 04) and the plan
  (exercise 01).** The org chart's teams are exercise
  04's teams; the open requisitions on the org chart
  are exercise 01's plan rows. If the chart and the
  plan disagree, one is wrong; do not paper over the
  disagreement.
- **Use the *Team Topologies* vocabulary unmodified
  for the team-type labels.** The four labels —
  stream-aligned, platform, enabling,
  complicated-subsystem — are the Skelton / Pais
  glossary from *Team Topologies*
  ([teamtopologies.com/book](https://teamtopologies.com/book);
  the [Key Concepts page](https://teamtopologies.com/key-concepts)
  is the shorter reference). Do not coin your own
  synonyms ("product team", "infra team", "DX team")
  on the chart: the whole point of the labels is
  that they are the same labels the topology map
  (exercise 04) uses, the same labels chapter 04 is
  written against, and the same labels a next reader
  (first EM, People lead, technical-DD reviewer) has
  already looked up. Rename a label and the cross-
  link to exercise 04 silently breaks — the chart
  reads as an HR title inventory rather than a
  topology view. If a team genuinely does not fit
  the four labels, prefer **complicated-subsystem**
  as the escape hatch (the book's own deliberate
  catch-all for teams whose remit is a specialist
  sub-system that is not itself a product surface)
  over coining a fifth label.
- **Cross-link the first-EM decision (exercise 05).**
  If the promote-vs-hire memo landed on "promote", the
  org chart must show the promoted person in the EM
  role and note the change to their IC responsibilities.
  If it landed on "hire", the chart shows the open EM
  requisition with a `TBD` name and a hiring-manager
  attribution.
- **Publish the comp band internally.** Chapter 06 is
  direct: a band that is only ever quoted as the
  outcome of a negotiation does not do the equity work
  a band is supposed to do. Note in the file whether
  the band is (a) fully published to the team, (b)
  shared with a specific audience (the founding team +
  first EM), or (c) still CTO-only — and if it is not
  (a), name the trigger that would move it to (a).
- **Name what you consume from the peer tracks.** The
  boundary sentences from chapter 06 are the specific
  language:
  [`ai-infra-team-lead`](../../../ai-infra-team-lead-learning)
  (level 30) for day-two management craft (1:1s,
  feedback, performance-management, difficult
  conversations); [`startup-operations-governance-curriculum`](https://github.com/ai-startup-curriculum/startup-operations-governance-curriculum)
  (People pillar) for HR / people-ops / compensation
  depth. Do not re-teach either.
- **Do not invent numbers.** If a comp cell needs a
  benchmark you have not run, annotate the cell and
  leave a placeholder — the annotation is the artifact,
  not the guess.
- **Cite the readings.** At minimum: Fournier's *The
  Manager's Path*
  ([oreilly.com](https://www.oreilly.com/library/view/the-managers-path/9781491973882/))
  for the ladder-as-artifact framing; Larson's *Staff
  Engineer* ([staffeng.com/book](https://staffeng.com/book))
  for the L3 IC-track archetypes; and the Index
  Ventures Option Plan
  ([indexventures.com/optionplan](https://www.indexventures.com/optionplan/))
  for the equity band.
- **Cite the comp-band references by row, not by
  aggregate total.** Chapter 06 names the canonical set;
  link the specific row or post you calibrated against so
  the next reader can reproduce the lookup:
  - [Levels.fyi](https://www.levels.fyi/) for base and
    equity by level and geography. The seed / Series-A
    columns are thinner than the FAANG columns but
    sufficient to calibrate the trajectory shape at your
    stage.
  - [Pave](https://www.pave.com/) and [Radford](https://radford.aon.com/)
    for the paid-survey benchmarks a People lead would
    normally subscribe to; cite the row you used, or
    mark the affected cells `<comp: pending Pave /
    Radford benchmark>` and cite the Levels.fyi
    placeholder.
  - [Carta State of Startup Compensation](https://carta.com/blog/)
    posts for equity-grant bands by stage, drawn from
    Carta's aggregated cap-table data.
  - [Y Combinator Startup School library](https://www.startupschool.org/library)
    for the YC founder-facing rules of thumb on
    founding-engineer equity — a useful cross-check for
    the early-employee end of the band.
- **The "~6 month" calibration cadence is an industry
  convention inherited from the twice-yearly perf-
  review cycle, not a sourced figure for the ladder
  itself.** Chapter 06 names a half-yearly re-read for
  the ladder because the ladder is re-read *when the
  calibration meeting is held*, and the calibration
  meeting at a tech company is typically run on the
  company's perf-review cycle — which most tech
  companies default to twice a year. The chain of
  reasoning is sourced only at its middle link:
  Camille Fournier's *The Manager's Path*
  ([oreilly.com](https://www.oreilly.com/library/view/the-managers-path/9781491973882/))
  describes the calibration-meeting *mechanics* (how
  the conversation is run, who attends, what the
  artifacts are) as a load-bearing manager practice,
  but the book does not pin the *frequency* of the
  meeting as six months or any other number. The first
  link — "twice-yearly perf-review cycles are the US
  tech-industry default" — rests on industry convention
  rather than a single primary source. The actual
  right cadence for your company is therefore a
  function of your perf-review rhythm (if you have one
  yet), your calibration maturity, and the rate at
  which headcount is churning the ladder's scope
  anchors. Name the cadence you chose in the index,
  name the perf-cycle it is tied to (or name "no
  perf-cycle yet; cadence driven by headcount churn"),
  and name the trigger that would move it earlier. If
  the company has no perf-cycle yet at seed, "re-read
  at the first calibration meeting" is a more honest
  cadence than "every six months, counting from today"
  — the trigger is the cycle, not the calendar.
  <!-- needs-research: a sourced primary reference
  that pins the twice-yearly perf-review cycle as the
  US tech-industry default at pre-Series-B scale
  (currently cited as industry convention; Fournier's
  *The Manager's Path* describes calibration-meeting
  mechanics without pinning the cadence, and a Lattice
  or CultureAmp vendor-documentation citation is not a
  substitute for a primary source). -->

## Acceptance criteria

Your three-artifact package is complete when a reader
(co-founder, first EM, first-round investor's
technical-DD reviewer) can, in **fifteen minutes**:

- Look at the **org chart** and know every person's
  team and reporting line, the open requisitions, and
  the team-type labels. See a version and a date.
- Read the **ladder v0** and see, for every level on
  both tracks, what the level *is* on scope / impact /
  behaviour / craft — with anchors that reference *your*
  systems, not somebody else's. See the explicit "v0,
  expected rewrite at <trigger>" header.
- Read the **compensation band** and see, per level and
  per geography tier (or per the location-independent
  policy), a base range, an equity range, and a
  benefits summary. See at least three cited public
  references and any placeholder annotations.
- Read the **index** and see the three artifacts
  cross-linked, the annual re-run rhythm named, and the
  boundary to the two peer tracks
  ([`ai-infra-team-lead`](../../../ai-infra-team-lead-learning),
  [`startup-operations-governance-curriculum`](https://github.com/ai-startup-curriculum/startup-operations-governance-curriculum))
  stated explicitly.
- Read the **meta-question** answer and see that the
  CTO has identified where the v0 is weakest and the
  failure mode it is most susceptible to.

The package is not complete if:

- The three artifacts do not reference each other
  (three documents, not a package).
- The ladder's anchors are pasted from a public
  reference (a copied ladder, per chapter 06).
- The comp band has no geography rule ("we'll negotiate
  per candidate" is the failure mode).
- The org chart shows people but no team-type labels
  and no open requisitions.
- The index does not name a review cadence for each
  artifact.

The output of this exercise is one of the six
artifacts bundled by the module lab
(`lab-01-first-year-hiring-and-org-package-for-your-startup`)
and is a load-bearing artifact in both capstones
[`project-101`](../../../projects/project-101-first-year-technical-strategy-for-one-seed-startup)
(the first-year technical-strategy package) and
[`project-103`](../../../projects/project-103-scaling-plan-from-five-to-fifty-engineers)
(the 5 → 50 scaling plan, which uses this v0 as the
baseline the 50-engineer ladder is a rewrite of).
