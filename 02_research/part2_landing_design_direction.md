# Part 2 — Landing Page Product Direction

**Prepared by:** Senior Product Designer, handoff for the landing page design phase
**Inputs:** `02_research/part2_product_analysis.md`, `02_research/research_landing_cro.md`, `02_research/product_design_direction.md`, `03_tokens/design_tokens.json`, `brief.pdf`
**Purpose:** The bridge between research and pixels for Part 2, same role `product_design_direction.md` played for Part 1. This is not a rewrite of `research_landing_cro.md` — that document already did the CRO research, the positioning reasoning, and wrote the copy. This document translates that into what a UI designer needs to actually build the page: structure, section-by-section requirements, visual direction, and constraints. Where prior research already answered a question here, it's cited, not re-derived.

**Scope discipline:** No UI screens, no component specs, no layout decisions below the section level. That's the next phase.

---

## 1. Landing Page Positioning

**Core value proposition:** Meridian HR replaces the spreadsheet-per-client, email-per-question operation with one platform where every client company gets its own branded, self-service portal — while the outsourcing firm runs all of them from a single place. Established and reasoned through in `research_landing_cro.md` §2.1; not being revisited here, only restated as the fixed north star the rest of this document builds toward.

**Main message hierarchy:** Specific outcome (hero) → the buyer's actual daily reality named accurately (pain) → the one feature that changes how the buyer's own clients see them (portal, primary) → the two features that change how much of the buyer's week goes to repeat questions (requests, knowledge base — secondary) → the one architectural fact that removes the buyer's biggest fear about pooling multiple clients' data on one platform (segregation) → a single, repeated, low-friction ask (demo). This ordering was reasoned through in `research_landing_cro.md` §2.2 and is treated here as decided, not re-opened.

**What Meridian HR should communicate immediately** (first five seconds, above the fold): that this page understands the visitor runs *multiple client companies*, not one internal HR function. That single detail is what separates this page from every generic HR-tech landing page a small outsourcing firm has already bounced off of. If a visitor can't tell within five seconds that this product knows what "running 12 client companies" actually means, the hero has failed regardless of how polished it looks.

**Differentiation from competitors:** Per `part2_product_analysis.md` §3, the real competitor is the status quo (spreadsheets, shared drives, email), not a named rival product — so the page's differentiation job is against inertia, not a feature-comparison table. Where the page *does* implicitly differentiate from other HR software, it's on one specific axis: **per-client white-labeling.** Generic HR/HRIS tools sell one workspace to one company. Meridian sells one workspace that *presents as many different branded portals* to many different client companies simultaneously — that's the structural differentiator, and it should be legible without ever naming a competitor.

## 2. Target Audience Psychology

**Primary visitor:** The owner-operator or ops lead at a small HR consulting/outsourcing firm running 5–30 client companies — established in `part2_product_analysis.md` §2. Not an HR generalist evaluating a tool for their own single company; a business owner evaluating infrastructure for their own operation.

**Pain points**, ranked by what actually threatens their business rather than what's merely annoying (full reasoning in `research_landing_cro.md` §2.1):
1. Looking unprofessional in front of *their own clients'* leadership — the highest-stakes pain, because it's a credibility risk to their business, not just an efficiency loss.
2. Email volume from routine employee questions across every client, with no structure or status.
3. Operational mess that doesn't compound — every new client is a fresh manual setup.
4. Liability exposure from lost contracts/paperwork.
5. No repeatable, demonstrable onboarding process to point to.

**Concerns before they'll actually book a demo** (the real objections standing between "this looks relevant" and "I'll give them 30 minutes"):
- *"Is this actually going to look the way it does on the marketing page once I'm using it, or is this the usual gap between the pitch and the product?"* — addressed by showing real product screenshots, not illustration (see §6).
- *"Can I trust a platform I don't already know with multiple clients' confidential HR data on one system?"* — the single most important concern for this specific buyer, given they're being asked to pool several separate clients' sensitive data (people records, documents, requests) on one platform. This is the concern the Trust section exists to answer, and it should be answered architecturally (data segregation), not with a vague "we take security seriously" line.
- *"Is switching worth the disruption, given I already have something that technically works?"* — addressed by the pain section naming their actual current process accurately enough that the cost of staying becomes visible, not asserted.
- *"Is this a real, stable company, or an early-stage product I'd be an early guinea pig for?"* — this one is genuinely harder to fully resolve without real customer proof, which doesn't exist yet (see Design Constraints, §8). The honest answer available right now is specificity itself: a page that clearly wasn't written for a generic HR buyer reads as a team that actually understands this niche, which is real (if partial) evidence of legitimacy.

**What builds trust, specifically for this visitor:**
- Concrete, correct detail about *their* operation (the shared-drive folder, the buried inbox thread) — proof the product was built for this category, not adapted from a generic HRIS.
- An explicit, architectural trust claim (data isolation per client), not an abstract security platitude.
- Real interface material, not stock photography or abstract illustration.
- The absence of inflated claims — no fabricated logos or numbers is itself a (quiet) trust signal to a buyer who's tired of being oversold to; see `research_landing_cro.md` §2.3.

## 3. Conversion Strategy

**Primary CTA:** "Book a Demo" — one wording, one visual treatment, repeated everywhere it appears. Already decided in `research_landing_cro.md` §1.3 (demo-first is the correct funnel shape for this buyer and this product's setup complexity, not a stylistic choice) and enforced structurally in `design_tokens.json`/`component_architecture.md` (one filled-button style, system-wide).

**Secondary CTA: none, deliberately.** Per `research_landing_cro.md` §1.2, a single CTA outperforms competing ones for this category. "Log In" appears in the nav for returning users, but it's a text-link utility, not a second conversion path — it doesn't compete with "Book a Demo" for a first-time visitor's attention, and the design phase should resist the temptation to add a softer secondary action ("Learn more," "See pricing") that would split focus.

**CTA placement logic:** Nav (persistent, always reachable while scrolling), hero (first, largest instance — the visitor's fastest path to yes), and the closing section (last, largest instance — for a visitor who needed the full page to be convinced). Same button, same copy, three placements — emphasis comes from size and position, never from a new style, per the brief's explicit single-CTA-style constraint.

**Trust-building sections:** One dedicated section (data segregation/architecture), positioned *after* the feature breakdown, not before it — a visitor has to understand what the product does before "and here's how we keep your clients' data separate" lands as a relevant answer rather than a cold compliance interruption. Reasoning already established in `research_landing_cro.md` §2.2 point 4.

**Objection handling:** The pain section pre-empts "is this worth switching" by naming the current process accurately. The trust section pre-empts the data-safety concern. The one objection *not* yet addressed anywhere in the existing research is implementation friction — "what does getting started actually involve." The brief doesn't require a dedicated section for this, and adding one risks bloating a page the brief wants kept tight and specific rather than exhaustive. The lighter-touch fix already present in the copy — *"30 minutes. No setup required to take the call"* near the final CTA — is sufficient reassurance for a page whose job is to get a conversation booked, not to fully de-risk implementation before that conversation happens.

## 4. Information Architecture

The brief gives no section list and explicitly wants that structure argued for, not assumed (`part2_product_analysis.md` §5, §7). Mapped against the example shape given for this task, with the deviations named and justified rather than silently adopted or silently ignored:

```
Nav
 ↓
Hero                (specific outcome, not category — §1)
 ↓
Problem              (the buyer's actual current process, named accurately)
 ↓
Solution              (the three features, bento-weighted — portal first)
 ↓
Trust / Proof         (data segregation — the buyer's real, specific fear)
 ↓
Final CTA
 ↓
Footer
```

**Deviations from the example shape, and why:**
- **No separate "Benefits" section, distinct from "Solution."** For a single considered-buyer page this size, restating the same three features a second time as abstracted "benefits" reads as padding, not persuasion — exactly the kind of filler the brief's evaluation criteria penalize ("copy that says nothing in particular"). The Solution/feature section already carries the benefit framing inside each feature's own copy (`research_landing_cro.md` Part 3, Feature Breakdown), so a standalone Benefits section would be redundant rather than additive.
- **No separate "Process" section.** The brief never asks for an onboarding/how-it-works walkthrough, and for a sales-assisted, demo-first funnel, explaining implementation in detail is the demo call's job, not the landing page's. A full section here would be scope the brief didn't ask for. The single reassurance line near the final CTA (§3) does the necessary work without manufacturing an unrequested section.

## 5. Section Requirements

| Section | Purpose | User question answered | Required content | UX reasoning |
|---|---|---|---|---|
| **Nav** | Persistent orientation + always-reachable CTA | "Is this a real product, and can I act on this later if I scroll past?" | Logo, minimal product links, Log In (text), Book a Demo (button) | CTA must be reachable without scrolling back up — a real cost for a busy owner-operator skimming mid-scroll. |
| **Hero** | Earn the scroll in five seconds | "Does this understand my specific situation?" | Specific-outcome headline (not category), one-sentence subhead naming the mechanism, primary CTA, honest proof line, real product visual | This is the single highest-leverage section on the page (`research_landing_cro.md` §1.1) — a vague headline here loses the visitor before anything else has a chance to work. |
| **Problem** | Make the visitor see their own current process described accurately | "Do they actually get what my day-to-day looks like?" | Named specifics (shared-drive folder, buried inbox thread), before/after contrast | A buyer who's heard "all-in-one platform" pitches before needs proof of understanding before they'll trust a solution claim. |
| **Solution (feature breakdown)** | Show what changes, in priority order | "What do I actually get, and which part matters most?" | Three features, asymmetric weighting (portal largest), each tied to a concrete mechanic, not an abstraction | Priority-encoded layout (large/small tiles) does real editorial work the brief's own anti-pattern list requires — see `research_landing_cro.md` §1.4. |
| **Trust / Proof** | Remove the specific fear this buyer has about pooling client data | "Can I trust this with several clients' confidential information on one system?" | Explicit data-segregation claim, stated architecturally, not a compliance platitude | Positioned after Solution deliberately — see §3. |
| **Final CTA** | Convert a visitor who read the whole page | "What happens if I click this?" | Repeat of the same CTA, low-friction framing, brief reassurance line | Closing the loop with zero new information reduces last-step hesitation for someone already convinced. |
| **Footer** | Utility, not persuasion | "Where do I find [X] if I need it later?" | Logo, minimal links, legal | Deliberately boring — everything that sells lives above it (`research_landing_cro.md` Part 3). |

## 6. Visual Direction

**Overall design personality:** Identical to the product's — light, airy, modern, friendly-professional, per the brief's stated visual character. The landing page is not a separate "marketing site" with its own mood; a visitor who books a demo and then logs into the product should feel zero visual discontinuity between the page that sold them and the product they bought.

**Relationship with the existing Meridian HR system:** Strict reuse, not a parallel token set. Every color, radius, spacing, and type value on the landing page comes from `03_tokens/design_tokens.json` — the same file `06_ui_design/` already runs on. Two specific carry-overs worth naming explicitly: the single filled-button style (`component.button.primary`) is the *only* button anywhere on the page, and the page must **not** reach for `color.semantic.employeeStatus.*` (waiting/resolved/closed tokens) — those are product-specific semantics with no meaning on a marketing page, and using them here would be a category error even though they're technically "existing tokens."

**Typography usage:** Outfit throughout, no second typeface. `typography.scale.display` (48px) reserved for the hero headline only, matching its documented purpose in the token file. Section headers use `h1`/`h2`, lead paragraphs use `bodyLarge`, supporting/secondary copy uses `bodyMedium`, and any small labels (eyebrows, footer links) use `caption`.

**Color usage:** Brand blue (`brand.blue.500`) as accent only — buttons, the one active/selected state per section, key numerals or small icon accents — never as a large surface fill, per the brief's explicit constraint. Backgrounds and card surfaces use the same `background.canvas`/`background.surface` pair the product uses. Status-family colors (amber/emerald/red) have no role on this page at all.

**Imagery direction:** Real product interface material is the page's primary imagery, not stock photography or custom illustration. Now that a working prototype exists (`06_ui_design/`), the hero and feature sections are in a position to show an actual branded-portal view rather than an abstract stand-in — this was recommended as a direction in `research_landing_cro.md`'s hero visual note even before the prototype existed, and it's now directly executable.

**Illustration/photo recommendations:** Avoid generic B2B stock photography (people in blazers shaking hands, laptop-in-café shots) — this is precisely the genre of imagery the brief's "reads as generated" critique targets, and it communicates nothing specific about this product. Avoid introducing a custom illustration system for a single page; that's a second visual language the product doesn't have anywhere else, disproportionate to what one page needs. If any non-screenshot graphic device is needed (e.g., a simple diagram for the trust section), it should use the same flat, line-based icon language already established in `06_ui_design/` — not a new illustrative style.

## 7. Responsive Considerations

**Desktop behavior:** This is the actual, required scope. The brief specifies "Desktop, single page" for Part 2 with no mobile mention at all — unlike Part 1, where mobile is explicitly named as "a nice bonus." Desktop-only is not a floor here; it's the full deliverable.

**Mobile priorities — informational only, not a deliverable requirement.** Noted here as professional context for whoever eventually touches this page again, not as scope this phase owes: hero message + CTA would need to survive first, the bento feature grid would need to collapse to a single stacked column (losing the size-encoded priority unless re-expressed via order/scale in a single column), and the trust section would need to condense to its core claim. None of this should be designed now — flagging it prematurely would risk scope creep against an explicit, desktop-only brief requirement.

**Content hierarchy changes:** Not applicable at this phase, for the same reason — there is one hierarchy to design (desktop), not two.

## 8. Design Constraints

**What should not be done:**
- No second button style or shape for "more important" CTAs — placement and size only.
- No new colors, type sizes, radii, or spacing values outside `design_tokens.json`.
- No fabricated social proof — no invented customer logos, quotes, or usage numbers (`research_landing_cro.md` §2.3; reasoning restated in `part2_product_analysis.md` §6).
- No generic, uniform three-card feature grid — the brief names this as an anti-pattern explicitly.
- No stock corporate photography or a bespoke illustration system.
- No employee-facing product language on a page written for the firm's owner (mixing up the two audiences from `part2_product_analysis.md` §2).
- No dedicated pricing, onboarding-walkthrough, or FAQ section — none are requested by the brief, and adding them un-asked risks diluting a page meant to be tight and specific rather than exhaustive.

**Common landing-page mistakes to avoid, specific to this project:**
- A hero that promises a category ("HR platform") instead of a specific outcome for this specific buyer — the brief's own research-backed failure mode (`research_landing_cro.md` §1.1).
- Message drift — the hero promising one thing and the rest of the page arguing something slightly different. Every section in §5 above should trace back to the same core value proposition in §1, not introduce a new angle.
- Burying the CTA below a wall of features, or diluting it with a second, softer action competing for the same click.
- Treating "trust" as a badge/checkbox exercise (generic security iconography) instead of the one specific, architectural claim this buyer actually needs answered.
- Writing to "an HR buyer" in the abstract instead of the actual owner-operator running 5–30 client companies — the fastest way to slide back into the generic HR-tech voice this whole page exists to avoid.
