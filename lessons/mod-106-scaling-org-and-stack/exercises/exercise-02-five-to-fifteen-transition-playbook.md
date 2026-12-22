# Exercise 02 — Five-to-Fifteen Transition Playbook

**Module:** `mod-106-scaling-org-and-stack`
**Planned time:** ~3 hours
**Chapter this builds on:** [`02-five-to-fifteen-first-structure.md`](../02-five-to-fifteen-first-structure.md),
supported by [`mod-104` chapter 05 on tech-lead
promote-vs-hire](../../mod-104-first-engineering-hires-and-team-topology/05-first-em-tech-lead-vp-eng-and-promote-vs-hire.md)
and [`mod-102` chapter 02 on ADRs](../../mod-102-architecture-under-uncertainty/README.md).

## Problem statement

Author the **six-artifact 5-to-15 transition
playbook** as a single `docs/eng-handbook/` sub-tree in
the working repo (or the reference startup you used in
exercise 01). The six artifacts:

1. **Tech-lead role charter** (one page).
2. **On-call rotation v1** (one page + a page-path
   document + a handoff-doc template).
3. **Blameless post-mortem template** (one page,
   plus an empty archive directory).
4. **RFC process document** (one page + an RFC
   template + an example first RFC).
5. **Product-engineering planning cadence document**
   (one page).
6. **Engineering handbook v0 outline** (one page —
   the table-of-contents, not the full handbook).

The playbook is what you hand to the *first tech
lead* when they take on the role. They should be able
to run the 5-to-15 transition from the playbook without
the CTO having to re-explain any of it. The exercise's
discipline is the *artifact quality* — a real team
should be able to adopt the playbook Monday morning
without needing three follow-up Slack threads to
disambiguate the ambiguous bits.

## Requirements

All six artifacts live under `docs/eng-handbook/` (or
equivalent) in the working repo. Directory shape:

```
docs/eng-handbook/
  README.md                 # v0 outline (artifact 6)
  tech-lead-charter.md      # artifact 1
  on-call/
    README.md               # rotation v1 (artifact 2)
    page-path.md
    handoff-template.md
  post-mortem/
    template.md             # artifact 3
    archive/
      README.md             # empty for now, the archive lives here
  rfc/
    README.md               # process doc (artifact 4)
    template.md
    0001-example.md         # first RFC (see below)
  planning-cadence.md       # artifact 5
  onboarding-checklist.md   # named in artifact 6's ToC
```

### Artifact 1 — Tech-lead role charter

One page. Sections:

- **Scope.** Which slice / subsystem does the tech
  lead own? Named, with the current-team roster.
- **Responsibilities.** 5-8 bullet points. Cover:
  design review for the slice, RFC end-to-end,
  on-call escalation for the slice, mentorship of
  ICs on the slice, technical roadmap for the slice.
- **What the tech lead is NOT.** 3-5 bullet points.
  Cover: 1:1s (still the CTO or EM), hiring loops
  (still shared), performance reviews (still shared).
- **Escalation.** Where does the tech lead escalate
  cross-slice questions? To whom, on what cadence?
- **Time allocation.** What split of the tech
  lead's week is non-IC (design review, mentorship,
  RFC authoring, on-call escalation, roadmap) vs.
  IC coding? Fournier's *The Manager's Path*
  ([oreilly.com](https://www.oreilly.com/library/view/the-managers-path/9781491973882/))
  frames the role as deliberately hybrid — enough
  hands-on IC work to keep technical judgement
  calibrated, enough non-IC time for the lead's
  actual work — without pinning a universal
  percentage. Name your target split as a concrete
  range for this specific team (e.g., *"roughly a
  3-day / 2-day split"*), name what the lead gives
  up when the split drifts in either direction, and
  name the mechanism by which the CTO notices the
  drift (the weekly 1:1, the end-of-week review).

### Artifact 2 — On-call rotation v1

Three files.

`on-call/README.md` — the rotation:

- **Trigger.** Name the moment that prompted the
  rotation — chapter 02's load-bearing claim is that
  the trigger is *"the first customer incident that
  happened at a time when the CTO was not looking at
  their phone"*, not a headcount threshold. Naming
  the trigger in the artifact grounds the rotation
  in a specific incident rather than a vague
  *"we are big enough now"* and keeps the escape
  hatch from the CTO-is-always-primary anti-pattern
  (chapter 02) on paper.
- **Roster.** 4-6 engineers on a weekly rotation.
- **Primary / secondary / escalation.** Ack windows,
  named escalation targets. The primary / secondary /
  tech-lead / CTO ladder is the chapter 02 default;
  the primary-ack window (chapter 02 convention: 15
  minutes) should be calibrated against the service's
  SLO burn rate rather than cited as a universal —
  see the SRE book's
  [*Being On-Call*](https://sre.google/sre-book/being-on-call/)
  for the toil-budget framing the ack-window choice
  sits inside.
- **Comp.** The stipend / PTO / comp adjustment. Name
  the number (or the range, if it is comp-band
  dependent).
- **On-call handoff cadence.** Friday afternoons, 15
  minutes.
- **Runbook pointer.** One or two sentences noting
  that every page-worthy alert eventually needs a
  runbook link in the payload (the
  rotation-without-runbook anti-pattern from chapter
  02 — the primary is paged and does not know what
  to do). The full runbook-per-service discipline and
  the alert-curation loop live in
  [chapter 07](../07-delivery-cadence-and-on-call.md)
  and [exercise 07](exercise-07-delivery-cadence-and-on-call-design.md);
  the SRE book's
  [*Practical Alerting*](https://sre.google/sre-book/practical-alerting/)
  is the primary read on runbook-linked, symptom-
  based alerting. At 5-15 the pointer and the
  convention are enough; the enforcement is a 15-50
  thing.

`on-call/page-path.md` — the operational path:

- **What pages.** Named alerts and named criteria
  (customer-visible outage, specific dashboard
  threshold).
- **What does NOT page.** Named non-actionable
  events (log warnings, non-critical dashboard
  changes).
- **Vendor.** PagerDuty / Opsgenie / incident.io /
  Grafana OnCall / other. Cite the chosen vendor.

`on-call/handoff-template.md` — the weekly handoff
document template:

- **Open incidents.** With current status and next
  action.
- **Ongoing issues.** Non-page-worthy but
  worth-watching.
- **Follow-ups.** Post-mortem action items whose
  owner is on the outgoing rotation.
- **Contacts.** Any customer or partner escalation
  points the incoming primary needs.

### Artifact 3 — Blameless post-mortem template

One file at `post-mortem/template.md`. The six-section
template from chapter 02 artifact 3 — list the sections
inline rather than deferring to the chapter so a
reader who opens the template straight from the
archive can fill it in without a second tab:

- **What happened.** User-visible impact, with times.
- **Timeline.** Detection, first response, mitigation,
  resolution. Facts only — no narrative, no
  attribution to a person.
- **Root cause(s).** Plural. Asserting exactly one
  cause is a warning sign; the plural-root-cause
  discipline is the one the template inherits from
  Sidney Dekker's
  [*The Field Guide to Understanding 'Human Error'*](https://sidneydekker.com/books/).
  The template's section heading reads *"Root
  cause(s)"* rather than *"Root cause"* so the
  discipline is visible before the author starts
  filling it in.
- **What went well.** The response, the alert, the
  recovery. Named.
- **What went badly.** Named, and **attributed to the
  system, not the individual on call.** The
  template's placeholder language should push a
  reader toward system attribution — e.g., *"the
  [alert / runbook / test coverage] did [not] X"*
  rather than *"the on-call engineer did / did not
  Y"*. See John Allspaw — *Blameless PostMortems and
  a Just Culture* (Etsy, 2012) —
  [www.etsy.com/codeascraft/blameless-postmortems](https://www.etsy.com/codeascraft/blameless-postmortems)
  for the just-culture framing the attribution
  language inherits.
- **Action items.** Owned. Dated. Landed in the
  engineering backlog with the same priority weight
  as feature work. Chapter 02's discipline is that an
  action item without a named owner and a date
  rots — the template's heading should name both
  explicitly rather than relying on the author to
  remember.

Plus a short process-notes block at the top of the
template so a reader of the completed post-mortem
sees the discipline framing before the six sections:

- **Published to the eng org.** The completed
  post-mortem is posted to the engineering team —
  not left in a private folder, not sent only to the
  incident participants. The *"first two or three
  post-mortems set the culture"* claim in chapter 02
  is why: a template that quietly files the document
  trains the team on compliance, a template that
  publishes it trains the team on just-culture. The
  operational translation of the discipline lives in
  [sre.google/sre-book/postmortem-culture](https://sre.google/sre-book/postmortem-culture/).
- **Pointer to the archive.** The top of the
  template links `post-mortem/archive/` with a
  one-line note on the naming convention so the
  author knows where to drop the completed document
  without hunting.

Plus an empty `post-mortem/archive/README.md` that
explains the archive convention (one file per
incident, named `YYYY-MM-DD-short-slug.md`) and
names the archive as public within the eng org — the
same publication-to-the-team discipline applies to
every past post-mortem, not just the newest one.

### Artifact 4 — RFC process document

`rfc/README.md`:

- **What an RFC is** and when to write one. Rule of
  thumb: *"a change that affects someone who is not
  in the room"*.
- **Who approves.** Named — the tech lead of the
  affected slice, with the CTO as final approver on
  cross-slice.
- **How review happens.** In the same tool as pull
  requests (usually GitHub / GitLab PR review).
- **RFC states.** Draft / Under review / Accepted /
  Rejected / Withdrawn. Pointer to
  [github.com/rust-lang/rfcs](https://github.com/rust-lang/rfcs)
  and
  [rfd.shared.oxide.computer](https://rfd.shared.oxide.computer/)
  as references.

`rfc/template.md`:

- **Summary** (one paragraph).
- **Motivation.**
- **Proposal.**
- **Alternatives.** At least two, with rejection
  reasons.
- **Open questions.**
- **Decision** (filled in when accepted / rejected /
  withdrawn).

`rfc/0001-example.md`:

- A **first RFC** on a real (or plausibly-real)
  change your team is considering. Not a
  hypothetical *"consider making a change"*; a
  specific decision the team could make this
  quarter. Suggested topics: adopting a specific
  observability vendor; standardising a specific
  code-review policy; introducing feature flags;
  splitting a monorepo package.
- Fully filled out — every section including a
  Decision.

### Artifact 5 — Planning-cadence document

`planning-cadence.md`:

- **Weekly rhythm.** Which meetings run every week,
  by whom, with what outcome.
- **The 2-to-6-week roadmap review.** Who attends
  (engineering + product + CEO if applicable), what
  the outcome is.
- **Quarterly review.** Length, attendees, output.
- **Kanban-vs-sprint call.** Which one your team is
  running and why. Cite either
  [leankanban.com/kanban-books](http://leankanban.com/kanban-books/)
  or
  [scrumguides.org](https://scrumguides.org/) or
  both.
- **The DORA-cadence tie.** One paragraph on where
  the four DORA numbers (deployment frequency, lead
  time for changes, change failure rate, MTTR) are
  read inside the weekly rhythm. Chapter 02's
  posture at 5-15: the four numbers are a
  *diagnostic* on which of the six artifacts is or
  isn't landing (slow lead time → the tech-lead
  delegation hasn't taken hold; rising change
  failure rate → the RFC gate isn't catching cross-
  slice work; flat MTTR → the on-call rotation is a
  rotation on paper). Cite the DORA research entry
  point at [dora.dev/research](https://dora.dev/research/)
  and point to
  [exercise 05](exercise-05-dora-four-key-measurement-plan.md)
  for the measurement plan the reading sits on.
- **CEO / CTO 1:1.** Cadence, agenda, output. (This
  is a hand-off to
  [`mod-108`](../../mod-108-cto-ceo-and-board-communication/README.md);
  a one-sentence pointer is sufficient.)

### Artifact 6 — Engineering handbook v0 outline

`README.md`:

- **What the handbook is.** One paragraph.
- **Table of contents** — the list of sections that
  the handbook will contain in v1. At v0 many
  sections are stubs; the ToC is the outline. The
  v0 ToC names at minimum: the four ADRs from
  [exercise 01](exercise-01-zero-to-five-first-process-drill.md),
  the five artifacts above, and the onboarding
  checklist (see below).
- **Ownership and update cadence.** Who owns each
  section, when it is reviewed. Rule of thumb: each
  section reviewed monthly by its named owner (10
  minutes).
- **Pointer to industry examples** —
  [about.gitlab.com/handbook/engineering](https://about.gitlab.com/handbook/engineering/)
  and
  [basecamp.com/gettingreal](https://basecamp.com/gettingreal)
  — with the note that GitLab's is far past the
  size a 5-15 team should be reading as a template.

Plus a short `onboarding-checklist.md` — the chapter's
sixth sub-artifact. The checklist is the ordered list
of tasks a new hire completes in their first week —
chapter 02's example: accounts provisioned, local dev
environment running against the ADR-0004 bring-up
path, first PR merged, first on-call shadow shift,
first RFC read end-to-end, first post-mortem read. One
page; concrete tasks rather than aspirations; owner
named per task. The checklist is the artifact that
converts the rest of the handbook from a reference
document into an operational onboarding path.

### Canonical reading list

A short section at the bottom of
`docs/eng-handbook/README.md` listing the public
primary-source references the six artifacts rest on —
listed once here rather than re-cited in each
artifact. Each row cites the slug (e.g. `Google SRE
Book`, `Rust RFCs`); the URL and the one-line note on
what the reference is load-bearing for live here. The
set mirrors chapter 02's in-prose citations, bundled
so a next reader (the first tech lead, the first
on-call primary, the first new hire) can replay the
lookups from one place without hunting through the
six artifacts.

**Tech-lead role — read for the role vocabulary:**

- **Camille Fournier — *The Manager's Path*** —
  [oreilly.com](https://www.oreilly.com/library/view/the-managers-path/9781491973882/).
  The tech-lead chapter distinguishes the lead-of-a-
  slice variant from the engineering-manager role.
  Load-bearing for the "what the tech lead is NOT"
  section of artifact 1.

**On-call rotation — read for the operational shape:**

- **Google SRE Book — *Being On-Call*** —
  [sre.google/sre-book/being-on-call](https://sre.google/sre-book/being-on-call/).
  The canonical operational framing — ack windows,
  escalation ladders, toil budget. Load-bearing for
  the rotation design in artifact 2 and the
  `on-call/page-path.md` document specifically.
- **PagerDuty** —
  [pagerduty.com](https://www.pagerduty.com/) —
  **Opsgenie** —
  [atlassian.com/software/opsgenie](https://www.atlassian.com/software/opsgenie)
  — **incident.io** —
  [incident.io](https://incident.io/) —
  **Grafana OnCall** —
  [grafana.com/products/oncall](https://grafana.com/products/oncall/).
  The four vendor product pages, cited by product
  page rather than category so the next reader can
  reproduce the pricing-tier and feature-matrix
  lookup without re-searching.

**Blameless post-mortem — read for the just-culture
lineage:**

- **Sidney Dekker — *The Field Guide to Understanding
  'Human Error'*** —
  [sidneydekker.com](https://sidneydekker.com/books/).
  The academic ancestor of the just-culture framing;
  substrate reading for arguing against a "we need to
  hold someone accountable" pushback in the incident
  review.
- **John Allspaw — *Blameless PostMortems and a Just
  Culture*** (Etsy, 2012) —
  [etsy.com/codeascraft/blameless-postmortems](https://www.etsy.com/codeascraft/blameless-postmortems/).
  The essay that landed the just-culture framing in
  industry practice. Load-bearing for the
  what-went-badly attribution language the template
  in artifact 3 inherits.
- **Google SRE Book — *Postmortem Culture*** —
  [sre.google/sre-book/postmortem-culture](https://sre.google/sre-book/postmortem-culture/).
  The operational translation of the just-culture
  framing — six-section template, action-items-as-
  code, publish-to-the-team discipline.

**RFC process — read the primary entry points, not
aggregator writeups:**

- **Rust RFCs** —
  [github.com/rust-lang/rfcs](https://github.com/rust-lang/rfcs).
  The repo README defines the
  [when-you-need-to-follow-this-process](https://github.com/rust-lang/rfcs#when-you-need-to-follow-this-process)
  rule; the template and the closed-PR history are
  the primary reference.
- **Oxide RFD 1** —
  [rfd.shared.oxide.computer/rfd/0001](https://rfd.shared.oxide.computer/rfd/0001)
  and the public blog introduction at
  [oxide.computer/blog/rfd-1-requests-for-discussion](https://oxide.computer/blog/rfd-1-requests-for-discussion).
  An industry example of a startup running the
  process from day one.
- **Python PEPs** —
  [peps.python.org](https://peps.python.org/). The
  primary source of the status-transition vocabulary
  (Draft / Accepted / Rejected / Withdrawn) artifact
  4's process doc inherits.

**Planning cadence — cite the primary framing:**

- **David Anderson — *Kanban: Successful Evolutionary
  Change for Your Technology Business*** —
  [leankanban.com/kanban-books](http://leankanban.com/kanban-books/).
  The primary source for the WIP-limited continuous-
  flow framing.
- **The Scrum Guide** —
  [scrumguides.org](https://scrumguides.org/). The
  primary source for the two-week sprint framing.
  Cite one or both depending on which the cadence
  in artifact 5 inherits from.

**Engineering handbook — read for shape, not
wholesale import:**

- **GitLab's public engineering handbook** —
  [about.gitlab.com/handbook/engineering](https://about.gitlab.com/handbook/engineering/).
  Far past the size a 5-15 team should maintain;
  useful as the far-right reference for how big the
  handbook can get.
- **Basecamp / 37signals — *Getting Real*** —
  [basecamp.com/gettingreal](https://basecamp.com/gettingreal).
  Short, opinionated, closer in size to the 5-15
  handbook. The counter-frame to GitLab's.

Bundling the references here, rather than scattering
them across the six artifacts, is what makes the
playbook reproducible: a next reader can replay the
lookups from one place and can tell at a glance
whether an artifact's claim is backed by a cited
reference or is the author's own rule of thumb.

## Starter guidance

- **Do not import a template wholesale.** GitLab's
  handbook is thousands of pages. The 5-15 handbook
  is closer in size to *Getting Real*
  ([basecamp.com/gettingreal](https://basecamp.com/gettingreal)).
  Read the references, then write your own — do not
  copy-paste.
- **The first RFC is the load-bearing artifact.** A
  process document without an example is a
  compliance artifact. Writing an actual first RFC
  forces you to notice which parts of the process
  are ambiguous.
- **The tech-lead charter should name the person, if
  possible.** *"The tech lead's role is..."* is
  weaker than *"Alice is the tech lead of the
  billing slice; her scope is..."*. If you cannot
  yet name the person, name what the person should
  look like (skills, seniority, tenure, comp band).
- **The on-call comp must be a real number, not a
  placeholder.** *"Comp TBD"* is not on-call comp;
  it is the absence of a rotation. Set the number
  against your comp band from
  [`mod-104` chapter 06](../../mod-104-first-engineering-hires-and-team-topology/06-org-chart-career-ladder-and-comp-band.md).
- **The blameless post-mortem template's discipline
  is in the *what-went-badly* section**. Read Etsy's
  writeup at
  [www.etsy.com/codeascraft/blameless-postmortems](https://www.etsy.com/codeascraft/blameless-postmortems)
  before authoring it. The section should be
  attributed to the *system*, not the individual;
  the template's language should push a reader in
  that direction.
- **Read the six artifacts together at the end.**
  They should be consistent: the tech-lead's
  responsibilities should include RFC end-to-end and
  on-call escalation; the on-call escalation path
  should reference the tech lead; the planning
  cadence should reference the RFC process for
  cross-slice work. If the six do not cross-
  reference, they are six documents rather than one
  playbook.
- **Name the anti-patterns the chapter calls out in
  the artifacts they live in.** The on-call rotation
  should name the *CTO-is-always-primary* failure
  mode and the escape hatch (the CTO explicitly
  rotates off for stretches at a time), and the
  *rotation-without-runbook* failure mode and its
  pointer (every page-worthy alert eventually needs a
  runbook link in the payload; the full discipline is
  deferred to [exercise 07](exercise-07-delivery-cadence-and-on-call-design.md));
  the RFC process should name the *RFC-required-for-every-
  change* bottleneck and the escape rule (*"a change
  that affects someone who is not in the room"*);
  the planning cadence should name the *cadence-
  becomes-governance-layer* failure mode and the
  cut-back posture (meetings grow; cut them back
  ruthlessly); and the post-mortem template should
  name the *individual-attribution* failure mode and
  the system-attribution escape (the what-went-badly
  placeholder language nudges the author toward
  *"the [system / process / tool] did [not] X"*
  rather than *"the on-call engineer did / did not
  Y"* — see Allspaw's
  [Etsy essay](https://www.etsy.com/codeascraft/blameless-postmortems/)).
  An artifact that only names the happy path is a
  compliance artifact, not a playbook.
- **The handbook's failure mode is staleness, not
  absence.** Chapter 02's remedy is the monthly
  per-section 10-minute review by the named owner.
  Artifact 6's "ownership and update cadence" is
  where that discipline lives — if the handbook has
  no named owner per section, it rots inside the
  first two hires.
- **Cite the on-call vendor by product page, not by
  category.** The four vendors named in artifact 2's
  page-path live at [PagerDuty](https://www.pagerduty.com/),
  [Opsgenie](https://www.atlassian.com/software/opsgenie),
  [incident.io](https://incident.io/), and
  [Grafana OnCall](https://grafana.com/products/oncall/).
  Whichever you pick, link the product page in the
  artifact so the next reader can reproduce the
  pricing-tier and feature-matrix lookup without
  re-searching. The SRE book's
  [*Being On-Call*](https://sre.google/sre-book/being-on-call/)
  chapter is the operational framing the vendor
  choice should sit under.
- **Read the RFC-process references' primary entry
  points, not aggregator writeups.** Rust's RFC
  process is defined by the
  [repo README](https://github.com/rust-lang/rfcs#when-you-need-to-follow-this-process);
  Oxide's RFD process is defined by
  [RFD 1 itself](https://rfd.shared.oxide.computer/rfd/0001)
  and the
  [public blog introduction](https://oxide.computer/blog/rfd-1-requests-for-discussion).
  The status-transition vocabulary (Draft / Under
  review / Accepted / Rejected / Withdrawn) comes
  from Python's PEP tradition at
  [peps.python.org](https://peps.python.org/); cite
  the primary source rather than a secondary
  summary.
- **The blameless post-mortem template's anchor is
  a sourced *just culture* framing.** The lineage
  is Sidney Dekker's
  [*Field Guide to Understanding 'Human Error'*](https://sidneydekker.com/books/),
  carried into engineering practice by Allspaw's
  [Etsy essay](https://www.etsy.com/codeascraft/blameless-postmortems/),
  translated operationally by the Google SRE Book's
  [Postmortem Culture chapter](https://sre.google/sre-book/postmortem-culture/).
  Cite at least one in the template itself; a
  template with no citation reads as *"we invented
  this discipline"* and reviewers push back on the
  attribution.

## Acceptance criteria

Your drill output is complete when:

- The `docs/eng-handbook/` directory contains all
  the files in the shape above.
- Each artifact is one page or the equivalent (a
  reader should get through it in 5 minutes).
- The first RFC is fully filled out including a
  Decision section — a hypothetical open question is
  not enough.
- The on-call rotation names a comp number, a
  vendor, 4-6 named or roleplayed engineers, the
  trigger moment that prompted the rotation
  (chapter 02's *"the first customer incident that
  happened at a time when the CTO was not looking at
  their phone"* framing — your artifact should name
  the concrete incident or roleplayed equivalent),
  and a one-sentence runbook pointer that
  acknowledges the rotation-without-runbook
  anti-pattern and defers the full discipline to
  [exercise 07](exercise-07-delivery-cadence-and-on-call-design.md).
- Each of the four artifacts whose chapter 02 anti-
  patterns are explicit (on-call rotation, RFC
  process, planning cadence, post-mortem template)
  names the anti-pattern and its escape hatch in the
  artifact itself, not only in the starter guidance.
  An artifact that lists only the happy path reads
  as a compliance artifact; the anti-pattern naming
  is what makes it a playbook.
- The blameless post-mortem template's language
  attributes what-went-badly to the system, not the
  individual. If a reader could infer *"whose fault
  is this"* from the template, revise.
- The six artifacts cross-reference each other
  where they naturally should (tech-lead charter →
  on-call, RFC, planning cadence; on-call README →
  post-mortem template).
- The handbook v0 outline names an owner for every
  section. Unowned sections rot.
- The onboarding checklist names concrete first-week
  tasks (accounts, dev-env bring-up, first PR, first
  on-call shadow, first RFC read, first post-mortem
  read), with an owner per task.
- The planning-cadence spec names where the four
  DORA numbers are read in the weekly rhythm, with a
  pointer to [exercise 05](exercise-05-dora-four-key-measurement-plan.md)
  for the measurement plan.
- The full playbook can be handed to a new hire on
  their first day and they can read it in under 45
  minutes and act on it.

## What this feeds into

- **Exercise 03** — the 15-50 playbook builds on
  this. The first EM's role charter is the natural
  next artifact, above the tech-lead charter.
- **Exercise 05** — the DORA measurement plan is
  read in the weekly planning-cadence meeting from
  artifact 5.
- **Exercise 07** — the on-call rotation v1 from
  artifact 2 is the base the 15-50 rotation
  evolves from; the blameless post-mortem template
  from artifact 3 is reused in exercise 07's
  incident-response playbook.
- **The lab** — the six artifacts, plus the four
  ADRs from exercise 01, are the substrate for the
  `docs/scaling/` runbook.

The 5-to-15 handbook is the artifact that survives
the founder's memory. The exercise is not complete
until the handbook is short enough to read but complete
enough to run the team from.
