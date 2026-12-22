# Exercise 06 — Platform Investment Sizing per Stage

**Module:** `mod-106-scaling-org-and-stack`
**Planned time:** ~3 hours
**Chapter this builds on:** [`06-platform-investment-sizing.md`](../06-platform-investment-sizing.md),
supported by [`mod-103`](../../mod-103-build-vs-buy-and-platform-economics/README.md)
on the earn-its-keep test that every platform
investment runs, [`mod-105`](../../mod-105-technical-debt-as-business-decision/README.md)
on the cost-to-carry frame the platform-investment
sizing uses, and [`05-dora-four-keys-as-signal.md`](../05-dora-four-keys-as-signal.md)
on the numbers the platform investment moves.

## Problem statement

Author a **per-stage platform-investment sizing
matrix** as a `docs/scaling/platform/` sub-tree in
the working repo. The matrix sizes the four platform
categories from chapter 06 — **test infrastructure,
deploy infrastructure, observability, developer
platform** — at each of the four stages (0-5, 5-15,
15-50, 50-150), with a per-stage rationale, the
earn-its-keep test result, and the explicit
deferral list to
[`ai-infra-senior-architect`](../../../ai-infra-senior-architect-learning)
(level 45) and
[`ai-infra-principal-architect`](../../../ai-infra-principal-architect-learning)
(level 55) for the deep architectural depth that
belongs beyond the CTO's scope.

The exercise's discipline is *anticipating* the tax
the next stage will impose — CI wall-clock at 15,
observability opacity at 50, developer-platform ramp
cost at 100 — and sizing enough of the investment
pre-cliff that the DORA numbers do not regress. The
matrix is the artifact that names the sizing calls
concretely enough that the CTO cannot avoid the
decision by deferring it.

## Requirements

Directory shape:

```
docs/scaling/platform/
  README.md                        # index and framing (this file's twin)
  matrix.md                        # the 4x4 sizing matrix
  test-infrastructure.md           # per-category deep-dive (artifact 2)
  deploy-infrastructure.md         # per-category deep-dive (artifact 3)
  observability.md                 # per-category deep-dive (artifact 4)
  developer-platform.md            # per-category deep-dive (artifact 5)
  earn-its-keep-results/
    README.md                      # convention
    <one file per current-stage platform-team candidate>
  deferral-list.md                 # what belongs to the senior architect
```

### `docs/scaling/platform/README.md`

One page. Sections:

- **Purpose.** One paragraph on why the org sizes
  platform investment per stage, framed against the
  cliff-avoidance discipline from chapter 06.
- **The four categories**, one sentence each, linking
  to the per-category deep-dive files.
- **The four stages** (0-5, 5-15, 15-50, 50-150),
  linking to the matrix.
- **The earn-its-keep test.** One paragraph, pointing
  at [`mod-103`](../../mod-103-build-vs-buy-and-platform-economics/README.md)
  and at the `earn-its-keep-results/` directory.
- **The deferral list.** One paragraph, pointing at
  `deferral-list.md` and at the higher-altitude
  tracks (`ai-infra-senior-architect`,
  `ai-infra-principal-architect`).
- **Canonical reading list.** The six load-bearing
  references the four per-category deep-dives
  rest on — *Continuous Delivery*
  ([continuousdelivery.com](https://continuousdelivery.com/))
  and Nygard's *Release It!*
  ([pragprog.com/titles/mnee2/release-it-second-edition](https://pragprog.com/titles/mnee2/release-it-second-edition/))
  for test and deploy discipline; the Google SRE
  book chapters on
  [*Practical Alerting*](https://sre.google/sre-book/practical-alerting/)
  and
  [*Service Level Objectives*](https://sre.google/sre-book/service-level-objectives/)
  for observability discipline; Team Topologies
  ([teamtopologies.com](https://teamtopologies.com/))
  and
  [platformengineering.org](https://platformengineering.org/)
  for developer-platform discipline. Listed once
  here (mirroring chapter 06's own load-bearing-
  references section) rather than re-cited in
  each per-category deep-dive.

### Artifact 1 — The 4x4 sizing matrix

`matrix.md` — one to two pages. A table or a
per-category-per-stage list that names, at each
intersection of {test infrastructure, deploy
infrastructure, observability, developer platform}
and {0-5, 5-15, 15-50, 50-150}:

- **Investment shape.** No dedicated hire /
  ~10% of one engineer / 2-4 engineer platform team
  / multi-team platform investment. Concrete.
- **Named tooling / vendor at this stage.** GitHub
  Actions public runners at 0-5; Grafana +
  Prometheus + OpenTelemetry at 15-50; Backstage at 50-150;
  etc. Cite the primary source per row (see the
  chapter-06 links).
- **Expected DORA impact.** Which of the four keys
  this investment protects (Lead Time for the CI
  investment, Deployment Frequency for the
  progressive-rollout investment, MTTR for the
  observability investment, etc).
- **Cost line at this stage.** Rough
  engineer-weeks per year plus SaaS spend
  ($/month or $/year). Concrete ranges, not
  placeholder ranges — see the starter guidance
  below on comp-band-derived costing.
- **Cliff trigger for the next-stage transition.**
  The named operational signal that moves this
  cell from this stage's shape to the next's.
  Problem-statement reference: *"CI wall-clock at
  15, observability opacity at 50, developer-
  platform ramp cost at 100"*. Concrete at cell
  level: *"CI wall-clock on the median PR exceeds
  15 minutes on the main branch"* moves the 5-15
  test-infrastructure cell to 15-50 (the
  25-minute-at-15-engineers scenario chapter 06's
  Motivation section opens with); *"MTTR on the
  third serious incident climbs past the
  single-team-opacity threshold because every
  incident starts with 'whose log stream is
  this?'"* moves the 15-50 observability cell to
  50-150 (chapter 06's thirty-minute-to-three-
  hour example); *"the org has 30+ services and
  the new-engineer ramp-up time breaches the
  chapter-02 handbook's named baseline"* moves
  the 15-50 developer-platform cell to 50-150
  (chapter 06's *"defer until the org has 30+
  services"* threshold for the internal
  developer portal). Calibrate the trigger
  against the
  [dora.dev/research](https://dora.dev/research/)
  bands as a situating tool — a cell whose
  trigger is *"Lead Time drops out of the
  high-performer band"* is a concrete signal;
  *"get Lead Time to elite"* is the
  goal-ification slip the starter guidance below
  warns against. The 50-150 row carries no
  next-stage trigger within this exercise's
  scope — either leave the cliff-trigger cell
  blank with a one-line pointer to
  [`ai-infra-senior-architect`](../../../ai-infra-senior-architect-learning)
  or name the deeper-architectural cliff the
  deferral list covers (multi-region, multi-
  tenancy, bespoke platform layer).

The matrix at minimum has 16 populated cells —
all 16 carry the four stage-local dimensions
(investment shape, named tooling, DORA impact,
cost line), and the 12 cells at 0-5 / 5-15 / 15-50
also carry a named cliff trigger for the next-
stage transition. Each row references the
per-category deep-dive; each column references
the stage's chapter (chapter 01 for 0-5, chapter
02 for 5-15, chapter 03 for 15-50, chapter 04 for
50-150). Without the cliff-trigger annotation the
matrix reads as a static per-stage snapshot; the
problem statement's *"anticipating the tax the
next stage will impose"* discipline is what the
annotation operationalises.

### Artifacts 2-5 — Per-category deep-dive files

One file per category, one to two pages. Same
shape across all four:

- **Definition.** One paragraph on what this
  category covers (chapter 06's four-category
  list).
- **Why this category matters at each stage.** 4
  short paragraphs, one per stage, on the
  specific pain the category resolves and the
  specific cliff it prevents.
- **The staged investment.** For each of the four
  stages: what is bought / built / hired, what is
  deferred, and what triggers the transition to
  the next stage's investment level.
- **The named vendors / open-source projects.**
  A short list, with primary-source links, of
  the concrete tools at each stage. From
  chapter 06:
  - **test-infrastructure.md** — GitHub Actions
    ([docs.github.com/actions](https://docs.github.com/en/actions)),
    GitLab CI, CircleCI, Buildkite,
    plus the discipline references *Continuous
    Delivery*
    ([continuousdelivery.com](https://continuousdelivery.com/))
    and *Release It!*
    ([pragprog.com/titles/mnee2/release-it-second-edition](https://pragprog.com/titles/mnee2/release-it-second-edition/)).
  - **deploy-infrastructure.md** — feature-flag
    vendors (LaunchDarkly
    [launchdarkly.com](https://launchdarkly.com/),
    Unleash [getunleash.io](https://www.getunleash.io/),
    Flagsmith [flagsmith.com](https://flagsmith.com/),
    PostHog [posthog.com](https://posthog.com/)),
    progressive-rollout tooling (Argo Rollouts
    [argoproj.github.io/argo-rollouts](https://argoproj.github.io/argo-rollouts/),
    Flagger [flagger.app](https://flagger.app/)),
    GitOps tooling (Argo CD
    [argo-cd.readthedocs.io](https://argo-cd.readthedocs.io/en/stable/),
    Flux [fluxcd.io](https://fluxcd.io/), Spinnaker
    [spinnaker.io](https://spinnaker.io/)).
  - **observability.md** — OpenTelemetry
    ([opentelemetry.io](https://opentelemetry.io/)),
    Prometheus, Grafana (Loki / Mimir / Tempo),
    Honeycomb ([honeycomb.io](https://www.honeycomb.io/)),
    Datadog, Sentry, plus the SRE-book chapters
    on alerting
    ([sre.google/sre-book/practical-alerting](https://sre.google/sre-book/practical-alerting/))
    and SLOs
    ([sre.google/sre-book/service-level-objectives](https://sre.google/sre-book/service-level-objectives/)).
  - **developer-platform.md** — Backstage
    ([backstage.io](https://backstage.io/)),
    OpsLevel, Cortex, Port, plus
    [platformengineering.org](https://platformengineering.org/)
    for the vocabulary and Team Topologies
    ([teamtopologies.com](https://teamtopologies.com/))
    on the platform-team interaction mode.
- **The at-this-stage anti-pattern.** 2-3 bullets
  on the specific way this category most-often
  gets over- or under-invested. From chapter 06:
  the imported big-tech platform stack at 15-50;
  the platform team without an earn-its-keep test;
  the multi-region deploy the CTO tries to
  personally design at 50-150.
- **References.** The primary sources cited above.

### Artifact 6 — Earn-its-keep test results

`earn-its-keep-results/README.md` — a short
convention document:

- File naming — `<category>-<stage>-<slug>.md`
  (e.g., `observability-15-to-50-shared-tracing.md`).
- Each result file follows the five-question
  framework from chapter 03 artifact 2 and
  [`mod-103`](../../mod-103-build-vs-buy-and-platform-economics/README.md):
  named internal customer(s), sized cost-to-carry
  (in engineer-hours per week — reference the
  sizing methodology from
  [`mod-105` chapter 03](../../mod-105-technical-debt-as-business-decision/03-cost-to-carry-and-depreciation-schedule.md)),
  explicit vs.-buy alternative with vendor
  named, product-team-first alternative, time-
  boxed pilot with cancel criteria, and a
  decision (charter / defer / buy).
- **Author at least one earn-its-keep result** for
  the platform-team candidate at the *current
  stage* of your working-repo scenario. If your
  scenario is at 15-50, that is the first platform-
  team charter (usually build / CI-and-deploy per
  chapter 06's first-in-order list); at 5-15 the
  result is usually *"defer, size the investment
  as ~10% of one engineer's time on a rotation"*;
  at 0-5 the result is usually *"defer, no
  investment"*.

Each result file carries the five-question
framework as a headings-level skeleton so the
decision cannot be smuggled past a missing
section. Named in order:

1. **Named internal customer(s).** Which stream-
   aligned team(s) is the investment serving, and
   what is the concrete pain they are currently
   paying (slow CI, opaque incident, manual
   deploy, slow onboarding)? No *"all of
   engineering"* — name the team(s).
2. **Sized cost-to-carry.** Engineer-hours per
   week, computed against the sizing methodology
   in
   [`mod-105` chapter 03](../../mod-105-technical-debt-as-business-decision/03-cost-to-carry-and-depreciation-schedule.md),
   and dollarised against the comp-band-derived
   engineer cost from
   [`mod-104` chapter 06](../../mod-104-first-engineering-hires-and-team-topology/06-org-chart-career-ladder-and-comp-band.md).
   If the carry is below the earn-its-keep
   threshold in
   [`mod-103`](../../mod-103-build-vs-buy-and-platform-economics/README.md),
   the decision is already *defer*.
3. **Explicit vs.-buy alternative, with named
   vendor and sourced price.** The buy option is
   not *"some SaaS"* — name the vendor, cite the
   product page, and quote the pricing-page tier
   you sized the carry against. The matrix's
   named-tooling column is the lookup table for
   this row.
4. **Product-team-first alternative.** What
   happens if the stream-aligned team solves this
   without a platform investment? If the answer
   is *"it is already solved and the platform
   team is just centralising it for its own
   sake"*, the earn-its-keep test fails. Chapter
   06's *"it is important that we have a
   platform team"* failure mode lives here.
5. **Time-boxed pilot with cancel criteria.**
   The pilot is 1-2 quarters at most, has a
   named acceptance test (which DORA number
   moves by how much, which carry-cost line
   drops by how much), and has a *cancel*
   criterion that is concrete enough that the
   CTO cannot avoid cancelling by renegotiating
   the test at the end.

The file closes with the **decision** —
*charter*, *defer*, or *buy* — plus one-line
rationale. A result file where the decision is
*charter* but any one of the five sections is a
placeholder is not a passing test; it is the
compliance artifact the chapter warns against.

The `earn-its-keep-results/` directory can start
with a single result file plus the README; the
directory grows over time as more platform
candidates get tested.

### Artifact 7 — Deferral list

`deferral-list.md` — one page. What the CTO
explicitly defers to the higher-altitude tracks.
Sections:

- **Defers to
  [`ai-infra-senior-architect`](../../../ai-infra-senior-architect-learning)
  (level 45).** 3-6 bullets. From chapter 06's
  list: multi-region / data-residency architecture;
  multi-tenancy isolation model at scale (silo /
  pool / bridge — see the AWS SaaS Lens at
  [docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html));
  distributed-consensus / storage-layer choices
  for a scale-critical subsystem; the bespoke
  platform layer (custom scheduler / storage
  engine / networking layer) if the product
  actually needs one.
- **Defers to
  [`ai-infra-principal-architect`](../../../ai-infra-principal-architect-learning)
  (level 55).** 3-4 bullets. From chapter 06's
  list: cross-region / multi-cloud strategy at
  scale; compliance-critical architecture
  decisions (FedRAMP, HIPAA-at-scale, SOC 2
  Type II — with
  [`mod-107`](../../mod-107-founder-scope-security-and-compliance/README.md)
  as the CTO-scope adjacent module); multi-year
  platform-team roadmap that spans multiple
  platform teams.
- **The CTO's role in those decisions.** One
  paragraph. Approving the architect's proposal;
  understanding it well enough to defend it to
  the board; ensuring it fits company strategy;
  *not* authoring it. Cite chapter 04's CTO-role
  delta.
- **The trigger for hiring the architect.** Named.
  Usually one or more of: multi-region requirement
  landed as a customer / compliance ask; the
  team is at 50+ engineers and the deep-technical
  gap is bottlenecking the roadmap; a specific
  scale-critical subsystem is failing under
  load and the current team lacks the domain
  depth.

### Canonical reading list

A short section at the bottom of
`docs/scaling/platform/README.md` listing the public
primary-source references the seven artifacts rest on
— listed once here rather than re-cited in each of
the four per-category deep-dives. Each row cites the
author (where a book), the title, the URL, and the
one-line note on what the reference is load-bearing
for. The set mirrors chapter 06's
load-bearing-references section, bundled so a next
reader (the CFO on the platform-investment slice of
the budget, the VP Eng on the operational execution,
the senior architect inheriting the deferred
decisions) can replay the lookups from one place
without hunting through the per-category deep-dives.

**Test and deploy discipline — read for the CI and
rollout substrate:**

- **Jez Humble & David Farley — *Continuous
  Delivery*** —
  [continuousdelivery.com](https://continuousdelivery.com/).
  The canonical reference on the build / test /
  deploy pipeline as a single engineered system.
  Load-bearing for `test-infrastructure.md` and
  `deploy-infrastructure.md`, specifically the
  5-15 → 15-50 rows where the CI pipeline becomes
  dedicated-runner-sized and the deploy pipeline
  introduces progressive rollout.
- **Michael Nygard — *Release It!* (2nd ed.)** —
  [pragprog.com/titles/mnee2/release-it-second-edition](https://pragprog.com/titles/mnee2/release-it-second-edition/).
  The canonical reference on stability patterns
  (circuit breakers, bulkheads, timeouts) that the
  deploy-infrastructure deep-dive inherits for the
  15-50 → 50-150 progressive-rollout and rollback
  design.

**Observability discipline — read the Google SRE
chapters, not aggregator summaries:**

- **Google SRE Book — *Practical Alerting*** —
  [sre.google/sre-book/practical-alerting](https://sre.google/sre-book/practical-alerting/).
  The canonical reference on symptom-based alerting
  — paging only on things a human needs to act on.
  Load-bearing for the observability deep-dive's
  15-50 and 50-150 rows, specifically the
  alerting-on-SLO practice the MTTR number depends
  on.
- **Google SRE Book — *Service Level Objectives*** —
  [sre.google/sre-book/service-level-objectives](https://sre.google/sre-book/service-level-objectives/).
  The canonical reference on the SLI / SLO /
  error-budget vocabulary. Load-bearing for the
  observability deep-dive at 50-150, where the
  service catalogue (developer-platform category)
  takes SLOs as a first-class attribute per
  service.

**Developer-platform discipline — read the Team
Topologies vocabulary and the platform-engineering
community:**

- **Matthew Skelton & Manuel Pais — *Team
  Topologies*** —
  [teamtopologies.com](https://teamtopologies.com/).
  The canonical reference on platform-as-a-product
  and the four team types (stream-aligned,
  enabling, complicated-subsystem, platform).
  Load-bearing for `developer-platform.md`,
  specifically the platform-team interaction mode
  at the 15-50 and 50-150 stages and the "the
  platform team's customer is the stream-aligned
  team" framing.
- **platformengineering.org** —
  [platformengineering.org](https://platformengineering.org/).
  The community site for the internal developer
  platform movement. Load-bearing for the
  developer-platform deep-dive's 50-150 row where
  the Backstage / Cortex / Port / OpsLevel vendor
  selection assumes shared terminology for golden
  paths, service catalogues, and self-service.

**DORA calibration — read the research entry
point, not the per-year report summaries:**

- **DORA — Research** —
  [dora.dev/research](https://dora.dev/research/).
  The DORA research site — primary source for the
  four keys, the elite / high / medium / low
  cutoffs, and the capability catalogue the four
  platform categories map to. Load-bearing for
  the DORA-impact column of the matrix, cited as a
  calibration reference rather than as a numeric
  target per the starter-guidance bullet on
  goal-ification.

**Compensation sourcing — the matrix's cost-line
rows need named rows, not invented numbers:**

- **Levels.fyi** —
  [levels.fyi](https://www.levels.fyi/) —
  **Pave** — [pave.com](https://www.pave.com/) —
  **Index Ventures Option Plan** —
  [indexventures.com/optionplan](https://www.indexventures.com/optionplan/).
  The three sourcing frames for the engineer-cost
  the matrix's cost-line column rests on; the
  comp-band-derived methodology is specified in
  [`mod-104` chapter 06](../../mod-104-first-engineering-hires-and-team-topology/06-org-chart-career-ladder-and-comp-band.md).
  Cite one of these rows (plus the fully-loaded
  multiplier noted in
  [`mod-104` exercise 01](../../mod-104-first-engineering-hires-and-team-topology/exercises/exercise-01-hiring-plan-against-roadmap-and-runway.md))
  against each cost-line entry.

**Build-vs-buy discipline — the earn-its-keep
test's five-question framework lives in `mod-103`:**

- **[`mod-103`](../../mod-103-build-vs-buy-and-platform-economics/README.md)**.
  The five-question framework the
  `earn-its-keep-results/` files inherit (named
  internal customer, sized cost-to-carry,
  explicit vs.-buy alternative,
  product-team-first alternative, time-boxed
  pilot with cancel criteria). Load-bearing for
  artifact 6 specifically, and for the matrix's
  investment-shape column insofar as any
  "charter a platform team" cell is a
  build-decision the test has to clear.

**Big-tech engineering blogs — directional
references, not reference architectures:**

- **Uber Engineering blog** —
  [uber.com/en-US/blog/engineering](https://www.uber.com/en-US/blog/engineering/).
  **Airbnb Tech Blog** —
  [medium.com/airbnb-engineering](https://medium.com/airbnb-engineering).
  **Netflix Tech Blog** —
  [netflixtechblog.com](https://netflixtechblog.com/).
  Entry points to the primary publications, not
  aggregator recaps. Cited in a matrix cell or a
  per-category deep-dive as a *directional*
  reference per the starter-guidance anti-pattern
  on imported big-tech stacks; the earn-its-keep
  test is what converts the signal into a local
  sizing call.

**Senior-architect deferrals — the one primary
source cited by `deferral-list.md`:**

- **AWS SaaS Lens** —
  [docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html).
  The silo / pool / bridge multi-tenancy
  vocabulary cited in the senior-architect
  deferral row. Load-bearing for the deferral
  entry on multi-tenancy isolation at scale;
  cited so the CTO can discuss the architect's
  proposal at the board level without having to
  author the architecture themselves (per
  chapter 04's CTO-role delta).

Bundling the references here, rather than
scattering them across the four per-category
deep-dives, is what makes the platform-investment
matrix reproducible: a next reader can replay the
lookups from one place and can tell at a glance
whether a matrix cell's named vendor, cost line,
or DORA impact is backed by a cited reference or
is the author's own rule of thumb.

## Starter guidance

- **Fill the matrix at your current stage first,
  then the next stage.** The 0-5 and 5-15 cells
  are easy if your scenario is at 15-50 — they
  are the historical baseline. The 50-150 cells
  are the ones CTOs cheat on, either by importing
  a big-tech reference architecture wholesale or
  by writing *"TBD"*. Neither is acceptable — the
  matrix is the artifact that forces you to size
  the future stages *now*, based on the chapter's
  heuristics rather than a reference org's
  choices.
- **The comp-band-derived cost line is where the
  sizing gets real.** *"~10% of one engineer"* at
  the mid-band from
  [`mod-104` chapter 06](../../mod-104-first-engineering-hires-and-team-topology/06-org-chart-career-ladder-and-comp-band.md)
  is a concrete number (engineer-weeks per year
  and dollar cost per year), not an abstract
  fraction. Compute it. A platform investment
  that costs *"about a quarter of an engineer"*
  is invisible; a platform investment that costs
  *"$60k of engineering time per year, plus $18k
  of SaaS spend, against a $2.4M engineering
  budget"* can be defended (or refused) on
  concrete grounds.
- **Do not import big-tech reference stacks
  wholesale.** Chapter 06's 15-50 anti-pattern is
  the CTO who reads an Uber / Airbnb / Netflix
  platform-engineering post and imports the full
  stack. Read the posts as directional
  references. Cite the reference. Then size your
  own stack against your team's actual load, not
  the reference org's. If you cannot articulate
  what your team's Kubernetes / Backstage
  investment specifically *pays for*, defer it.
- **The earn-its-keep test is the discipline that
  keeps the platform team from existing as an
  aesthetic choice.** Chapter 06's failure mode
  ("*it is important that we have a platform
  team*") is the one to guard against. If your
  earn-its-keep result on the current-stage
  platform-team candidate is *"the tests do not
  pass yet"*, that is a valid answer — write down
  the negative result and defer. If every
  earn-its-keep result authored in every
  exercise instance ended in *"yes, charter it"*,
  the discipline is not real.
- **The deferral list is a CTO-role artifact,
  not a hedge.** *"We do not do multi-region
  yet"* is not a deferral; *"multi-region
  architecture, if / when required by a customer
  or compliance ask, is delegated to a hired
  senior architect and not authored by the CTO"*
  is. The deferral list is where the CTO writes
  down what they will *not* try to personally
  own, which is the honest counterpart to the
  CTO-role delta memo from
  [exercise 04](exercise-04-fifty-to-onefifty-first-vp-eng-transition.md).
- **Read the four per-category deep-dives
  against the matrix.** The matrix is the summary;
  the deep-dives are the reasoning. If a matrix
  cell says *"2-4 engineer platform team"* but
  the deep-dive does not name what that team
  actually builds and what earn-its-keep test it
  passed, the matrix is a placeholder rather
  than a plan. Revise until the two agree.
- **The DORA impact per row is a check on the
  investment thesis.** Each platform investment
  should protect a specific one (or two) of the
  four DORA keys. If a row cannot name the
  DORA number it protects, the investment thesis
  is under-cooked. Reference the DORA
  measurement plan from
  [exercise 05](exercise-05-dora-four-key-measurement-plan.md).
- **Cite each matrix cell's tooling by product
  page, not by vendor name alone.** The matrix
  row's named-tooling column should carry the
  primary-source URL so the sizing can be
  reproduced by the next reader. Chapter 06 names
  each vendor's URL — carry it forward into the
  matrix row rather than re-flattening the name.
  For the CI transition out of public runners,
  the GitHub Actions
  [larger-runner docs](https://docs.github.com/en/actions/using-github-hosted-runners/about-larger-runners)
  and the [Actions pricing page](https://github.com/features/actions)
  are the specific sub-pages the 5-15 → 15-50
  pricing call depends on; for the 50-150
  developer-platform row, cite
  [backstage.io/docs](https://backstage.io/docs/)
  rather than the product homepage — the docs
  are what will hold the sizing to reality.
- **The DORA bands are a calibration reference,
  not a per-cell sizing target.** The
  "the DORA numbers do not regress" discipline
  in the problem statement uses the
  [dora.dev/research](https://dora.dev/research/)
  elite / high / medium / low cutoffs as a
  situating tool at the annual re-read, not as a
  numeric target in any matrix cell. Do not
  write *"get Lead Time to elite"* into a cell
  — name the practice the investment protects
  (fast CI, progressive rollout, SLO
  instrumentation, service catalogue) and let
  the number follow. [Exercise 05 artifact 5](exercise-05-dora-four-key-measurement-plan.md)
  is the local defence against the goal-
  ification slip.
- **The cliff trigger is the matrix's
  anticipation column, not a prediction column.**
  Chapter 06's Motivation section opens with the
  25-minute CI at 15 engineers and the three-
  hour MTTR at 50 engineers — not as forecasts
  but as the *predictable* outcomes of
  under-investing the stage before. The cliff-
  trigger annotation per cell is where that
  predictability becomes an operational signal
  the CTO can watch: *"when CI wall-clock on the
  median PR crosses 15 minutes"*, *"when the
  third serious incident starts with 'whose log
  stream is this'"*, *"when the org crosses 30+
  services and new-engineer ramp-up time
  breaches the chapter-02 handbook baseline"*.
  The trigger is a signal, not a schedule — the
  cell at 5-15 does not know *when* CI will
  cross 15 minutes, only that it will, and that
  the investment shape at 15-50 is the response.
  Do not write *"Q3 2026"* into the cliff-
  trigger cell; write the signal. The
  [dora.dev/research](https://dora.dev/research/)
  band-drop (high → medium) is the annual-
  re-read calibration against the signal; the
  per-cell trigger is the operational one.
- **The comp-band-derived cost line is a
  [`mod-104` chapter 06](../../mod-104-first-engineering-hires-and-team-topology/06-org-chart-career-ladder-and-comp-band.md)
  output, not a new number.** The *"$60k of
  engineering time per year"* worked example
  above assumes a specific seed / Series-A
  engineer cost at a 1.3-1.5x fully-loaded
  multiplier; the sources are
  [Levels.fyi](https://www.levels.fyi/),
  [Pave](https://www.pave.com/), and the
  [Index Ventures Option Plan](https://www.indexventures.com/optionplan/),
  with the multiplier being a CFO number per
  [`mod-104` exercise 01's starter guidance](../../mod-104-first-engineering-hires-and-team-topology/exercises/exercise-01-hiring-plan-against-roadmap-and-runway.md).
  Cite the Levels.fyi row (or the Pave / Radford
  row, if your People lead has access) you
  derived the engineer-cost against — a $60k
  line item without a sourced row is an invented
  number. The per-stage *sizing fractions* the
  cost line multiplies against — *"~10% of one
  engineer"* at 5-15, *"2-4 engineer platform
  team"* at 15-50, *"multi-team platform
  investment"* at 50-150 — are
  [chapter 06](../06-platform-investment-sizing.md)'s
  own heuristic rather than a cited universal.
  Team Topologies
  ([teamtopologies.com](https://teamtopologies.com/))
  frames the platform team as a product-serving
  interaction mode whose size is set by the
  stream-aligned teams it supports, not by a
  stage-indexed headcount; the
  platformengineering.org community
  ([platformengineering.org](https://platformengineering.org/))
  publishes the vocabulary and the reference
  patterns without pinning a specific headcount
  at these bands either. Apply the chapter's
  fractions to your team's actual load — CI
  wall-clock, service count, incident volume,
  ramp-up time — and defend the resulting
  number against the earn-its-keep test; do not
  carry the fractions through to the matrix as
  if they were a sourced constant.
- **Big-tech reference stacks are directional
  blog posts, not reference architectures.**
  When chapter 06's 15-50 anti-pattern (the
  imported Uber / Airbnb / Netflix platform
  stack) is invoked in the matrix or in a
  per-category deep-dive, link the specific
  post as a *directional* reference rather than
  as a target. Entry points to the primary
  publications, not aggregator recaps:
  [Uber Engineering blog](https://www.uber.com/en-US/blog/engineering/),
  [Airbnb Tech Blog](https://medium.com/airbnb-engineering),
  [Netflix Tech Blog](https://netflixtechblog.com/).
  The citation makes clear to the next reader
  that the sizing was informed by a specific-
  scale org's writeup, not adopted wholesale as
  a validated architecture; the earn-its-keep
  test is what converts that signal into a
  local sizing call.

## Acceptance criteria

Your drill output is complete when:

- The `docs/scaling/platform/` directory contains
  the seven artifacts in the shape above.
- The matrix has all 16 cells (4 categories × 4
  stages) populated with investment shape, named
  tooling, DORA impact, and cost line (engineer-
  weeks per year plus SaaS spend range).
- The 12 cells at 0-5, 5-15, and 15-50 each name
  a concrete cliff trigger for the next-stage
  transition (an operational signal, not a date
  or a forecast) — chapter 06's Motivation
  section is the source for the three archetypal
  triggers (CI wall-clock crossing 15 minutes,
  MTTR climbing on the opacity-of-shared-logs
  tax, developer-platform cost after 30+
  services). The 50-150 row either leaves the
  cliff-trigger cell blank with a pointer to
  [`ai-infra-senior-architect`](../../../ai-infra-senior-architect-learning)
  or names the deeper-architectural cliff the
  deferral list covers. Cells that cite the
  [dora.dev/research](https://dora.dev/research/)
  bands do so as a band-drop signal (*"Lead Time
  drops out of the high-performer band"*), not
  as a target (*"get to elite"*).
- Each per-category deep-dive names the stage-by-
  stage investment, at least one primary-source
  citation per stage, and the at-this-stage
  anti-pattern.
- At least one earn-its-keep result exists for
  the platform-team candidate at your working-
  repo scenario's *current* stage, with all five
  test elements and a decision.
- The deferral list names 3-6
  senior-architect deferrals, 3-4 principal-
  architect deferrals, the CTO's role in those
  decisions, and the trigger for hiring the
  architect.
- Cost lines in the matrix use comp-band-derived
  numbers (in dollars), not abstract fractions
  of engineers.
- The matrix and the per-category deep-dives
  agree; a reader can start with the matrix and
  drill into the deep-dive without a
  contradiction.
- The seven artifacts together can be handed to
  the CFO for the platform-investment slice of
  the annual budget, plus to the VP Eng /
  platform lead for the operational execution,
  without a follow-up round of clarifications.

## What this feeds into

- **Exercise 07** — the delivery-cadence and
  on-call design assumes the platform investments
  named here (progressive rollout for deploy,
  SLI / SLO for observability, runbook-per-
  service for developer platform).
- **The 15-to-50 platform-team charter** — the
  earn-its-keep result from artifact 6 is the
  substrate for the platform-team charter in
  [exercise 03](exercise-03-fifteen-to-fifty-first-em-and-platform-team.md);
  the two exercises should agree if both are
  authored.
- **The lab** — the platform-investment matrix is
  a cross-cutting section of the `docs/scaling/`
  runbook. Every stage-transition slice
  references its column.
- **`mod-108`** — the annual budget cycle
  ([`mod-108`](../../mod-108-cto-ceo-and-board-communication/README.md)
  for the CFO conversation shape) uses the
  cost-line column of the matrix as a
  defensible input.

The platform-investment sizing is the exercise
where the CTO writes down what the org will build,
what it will buy, what it will defer, and what it
will delegate up-track. If the matrix reads like a
big-tech reference stack borrowed from a blog
post, the discipline has drifted; go back to the
earn-its-keep results and re-check whether each
row is genuinely earning its keep at your
current stage. The matrix's success is measured
by whether the DORA numbers hold across the next
transition, not by whether the stack looks
sophisticated.
