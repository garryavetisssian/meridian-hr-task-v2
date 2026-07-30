# Part 2 Analysis — Meridian HR Landing Page

**Purpose:** A clean requirements distillation from `brief.pdf`, read in full, scoped specifically to Part 2 (the landing page). This is analysis only — no copy, no layout, no visual direction decisions are made here. Where Part 2's requirements depend on brand/system rules that apply to the whole project (not just the landing page), those are cited from the brief's shared sections, not invented. Where prior work in this project (`research_landing_cro.md`, `design_tokens.json`, `06_ui_design/`) already answers a question this analysis raises, that's noted explicitly rather than re-derived — this document's job is to state what the brief requires, not to redo work already done.

---

## 1. Objectives

**Primary:** Convert a visiting HR outsourcing firm's decision-maker into a booked demo. The brief names the buyer's motion explicitly enough (a considered, sales-assisted purchase, not a self-serve signup) that "demo booked" — not "trial started," not "email captured" — is the objective the page is built around.

**Secondary:** Establish Meridian HR as a specific, purpose-built platform for HR outsourcing — not a generic HR-tech tool the buyer has to squint at to see themselves in. The brief's own language ("Not a general competitor audit," "say something specific about a specific product to a specific buyer") makes this a stated objective, not just good practice.

**Tertiary, but real:** The brief is explicit that this whole exercise is being read as evidence of how the candidate works with AI ("This is not really a test of whether you can push pixels... It is more about how you work with AI"). For the landing page specifically, the brief's evaluation table names "not generated-looking" as "the first thing we look at." That's a genuine, stated objective of this deliverable, distinct from the page's own commercial objective — worth naming plainly rather than pretending the only audience is the fictional buyer.

## 2. Target Users

**The landing page's visitor is not the Part 1 employee.** These are two different people with two different jobs, and the brief is explicit about this split: *"Who it sells to: HR consulting firms and small HR outsourcing providers who currently run their clients on spreadsheets, email threads and shared drives, and want one branded portal instead."* Conflating them — writing employee-facing language ("ask HR a question") into a page meant for the firm's owner — is a real, specific failure mode this analysis exists partly to rule out.

**Primary visitor:** The owner-operator or ops lead at a small HR consulting/outsourcing firm, per the brief's "Current state" section, running HR for multiple client companies at once ("Small HR consulting firms handle HR for other companies... Most of them run all of it on spreadsheets, shared drives and email threads, separately for every client they serve"). This person is evaluating Meridian HR as infrastructure for their own business, not as a personal productivity tool.

**Secondary/plausible, not explicitly named in the brief:** Someone inside that firm evaluating on the owner's behalf (an ops manager), or — less likely but worth flagging rather than assuming away — one of the firm's own end-client CEOs who gets referred to the page to see what platform their HR provider runs on. The brief doesn't name this second group, so the page shouldn't be designed around them, but it's a reasonable "who else might land here" note for the eventual design pass.

## 3. Business Goals

- **Generate qualified demo requests** — the funnel the entire page should be built toward (this project's own prior CRO research, `research_landing_cro.md` §1.3, already established why demo beats free-trial for this specific product; that reasoning isn't repeated here, just referenced as settled).
- **Displace the true competitor: the status quo, not other software.** Per the brief's "Current state" section, the alternative to Meridian HR isn't a rival platform in most cases — it's spreadsheets, shared drives, and email threads. The page's business goal is winning against inertia, not feature-comparison against a named competitor.
- **Support a considered, relationship-based sale rather than a self-serve one.** The brief never mentions pricing, plans, or a self-serve signup path anywhere in Part 2 — consistent with a sales-assisted motion where the page's job is to earn a conversation, not close a transaction on its own.
- **Build credibility for a product with no visible track record yet.** The brief never supplies customer logos, testimonials, or usage numbers, and states plainly this is real, currently-being-built work ("a real product we are actively building"). A business goal implicit in that gap: the page has to earn trust through specificity and architecture (e.g., how data segregation works) rather than social proof that doesn't exist yet.

## 4. Required Deliverables

Per the brief's "What to deliver" section, scoped to what applies to Part 2:

1. **The design** — landing page, desktop, single page, "whatever your process produces, in a form we can open and look at."
2. **Research, as markdown** — specifically for Part 2: CRO research for this product category, and positioning reasoning ("why this message, this hierarchy, this order of arguments, for this particular buyer"). The brief is explicit this should be *findings with conclusions attached, rather than competitor screenshots on a board*. **Status: already delivered** — `02_research/research_landing_cro.md` covers both the CRO research and the positioning reasoning, plus full copy.
3. **Copy** — written specifically for this buyer, not lorem or generic SaaS-speak; the brief states this will "count against you" if generic. **Status: already delivered** as part of `research_landing_cro.md` Part 3.
4. **Process writeup** — covers the whole project, not a Part-2-specific artifact. **Status: already delivered** at the project root (`process_writeup.md`), though it predates the landing page work and would need a Part 2 addendum once that design phase runs.

What remains **not yet delivered** for Part 2 specifically: the actual visual design of the landing page itself (Part 2's equivalent of `06_ui_design/`). That's explicitly out of scope for this analysis phase per this task's own instruction ("Do not create UI yet").

## 5. Success Criteria

Drawn from the brief's "How we evaluate" table, interpreted for what applies to a landing page rather than a product UI:

- **Doesn't read as generated** — named first in the brief's own evaluation table. For a landing page specifically, the brief spells out what failure looks like: *"Generic hero sections, three identical feature cards with the same icon set, copy that says nothing in particular, spacing that is technically consistent but has no rhythm."*
- **Research quality** — *"Findings that visibly changed the design."* The bar isn't "was CRO research attached," it's "can a reviewer point at a specific design decision and trace it back to a specific finding." `research_landing_cro.md` was written to meet exactly this bar (each section decision cites the finding it came from); the eventual visual design needs to preserve that traceability, not just inherit the copy.
- **System discipline** — *"Everything bound to the design system, variables included."* The landing page must draw from the same `design_tokens.json` already built for Part 1, not introduce a parallel marketing-page palette or type scale.
- **Craft** — *"Typography, rhythm, grid, precision."* Standard visual-design bar, unqualified for marketing vs. product context.
- **Copy specificity** — the brief's explicit, named risk: *"Lorem or vague SaaS-speak will count against you. The page needs to say something specific about a specific product to a specific buyer."*
- **Structural judgment, since none was given** — because the brief deliberately withholds a section list ("No copy, no section list, no structure... Working out what this page needs to say, in what order and why, is the task"), an implicit success criterion is whether the resulting structure reads as a deliberate argument for this buyer, not a default template with the logo swapped.

## 6. Constraints

- **Desktop only, single page.** Stated directly; no responsive/mobile requirement for the landing page (mobile is called a "nice bonus" for Part 1 only, and isn't mentioned at all for Part 2 — treat desktop-single-page as the full scope, not a floor).
- **Brand identity is fixed, not up for reinterpretation.** Logos, the `#001EFF` accent color (explicitly *"not as a fill for large surfaces"*), the cool neutral scale, Outfit as the single typeface, and the stated visual character (*"Light, airy, modern, friendly-professional... white cards on light grey background... large radii, around 24... buttons full pill... flat, almost no shadows... blue in precise accents only"*) all apply to the landing page exactly as they apply to the product — this is one brand, not two.
- **Single CTA button style, system-wide.** The brief's constraint — *"The product has a single CTA button style across the whole system. If something needs more prominence, it gets there through placement and hierarchy rather than a new button style"* — applies to the landing page's own CTAs, and specifically means the landing page's "Book a Demo" button must be the *same* button component already defined in `design_tokens.json`/`component_architecture.md`, not a marketing-page-specific variant.
- **Must be built on a real design system, strictly.** *"Every element in both parts should come from that system... colors, spacing, radii and type styles all bound to the system rather than typed in by hand... we will be checking this carefully."* This is a hard constraint on *how* the page gets built, not just how it looks.
- **No fabricated social proof.** Not stated as a literal brief rule, but a direct consequence of two things the brief does state: there's no customer base to draw real proof from yet ("a real product we are actively building"), and the brief's own definition of a generated-looking page includes copy that "says nothing in particular" — a fake logo bar or invented testimonial would fail on both honesty and specificity grounds simultaneously. Already established as a working constraint in `research_landing_cro.md` §2.3; restated here because it materially limits what the eventual visual design can include in a trust/proof section.

## 7. Expected UX/UI Output

Describing the *shape* the eventual design phase needs to produce — not designing it here.

- **One scrollable desktop page**, not a multi-page marketing site. No secondary pages (pricing, about, docs) are in scope per the brief.
- **A structure the design phase argues for, not inherits from a template.** `research_landing_cro.md` §2.2 already reasons through an order (hero → pain point → feature breakdown → trust → closing CTA → footer) and *why* each section sits where it does for this specific buyer. The visual design phase should treat that ordering as the starting structural argument to execute against, not a blank slate to re-solve from scratch — re-deriving it from nothing would waste the research work already done and risk arriving somewhere less defensible.
- **An asymmetric, priority-encoded feature layout** (the brief's own anti-pattern list rules out "three identical feature cards with the same icon set" by name) rather than a uniform grid.
- **Product proof, not illustration.** Because a working prototype now exists (`06_ui_design/`), the landing page is in a position to show real interface material — an actual branded portal view — rather than an abstract hero illustration standing in for a product screenshot.
- **One CTA button style, repeated at every decision point** (nav, hero, closing section), sized and placed for emphasis rather than restyled.
- **Full token compliance from the first pixel** — colors, type sizes, radii, and spacing sourced from `design_tokens.json`, the same file the product UI already uses, with no page-specific exceptions.

---

**What this analysis deliberately does not do:** propose section copy, a wireframe, a visual layout, or new design decisions beyond what `research_landing_cro.md` and `design_tokens.json` already establish. Per this task's scope, that's the next phase's job.
