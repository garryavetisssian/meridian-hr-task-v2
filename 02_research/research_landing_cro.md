# CRO Research & Landing Page Strategy — Meridian HR

**Prepared by:** Agent 2 — B2B CRO & Positioning Strategist
**Inputs:** `brief.pdf`, `02_research/research_ux_audit.md`
**Deliverable:** CRO research with sourced conclusions, ICP + positioning reasoning, and production-ready landing page copy for a single desktop page selling Meridian HR to HR outsourcing firms.

**How to read this document:** Part 1 is the evidence base — what actually moves B2B SaaS conversion, sourced, with a verdict on what applies here and what doesn't. Part 2 is the reasoning — who we're selling to and why the page is shaped the way it is. Part 3 is the finished copy, ready to hand to the design pass. If you only need the copy, skip to Part 3 — but the ordering and emphasis decisions in it are justified in Part 2, not arbitrary.

---

# Part 1 — CRO Research

Scope, per the brief: not a general "landing page best practices" dump, but research into what converts for **this category** — B2B SaaS sold to a small-business/agency buyer, on a considered, relationship-driven sales motion rather than self-serve signup. Findings below are sourced; each one closes with a verdict on whether it applies to Meridian HR specifically, because a lot of generic CRO advice doesn't survive contact with a specific buyer.

## 1.1 Specificity in the headline is the single highest-leverage decision on the page

High-converting B2B SaaS headlines name a **specific outcome**, not a product category, are short enough to register in one read (research puts the average high-performing headline under eight words), and speak to the person who actually feels the pain — not a generic "team" or "business." One cited case study rewrote a hero from a category claim to a specific-outcome headline and saw bounce rate drop from 67% to 38%, with a 45% lift in demo-request progression. Vague headlines ("The future of productivity") are named as the single most common failure mode; the fix is naming who it's for and what changes for them, in the headline itself.

**Verdict for Meridian HR:** Directly applicable, and it's the reason the hero headline below doesn't say "HR platform" or "client management software" anywhere — it says what changes for the specific buyer (running every client from one place instead of one spreadsheet per client).

## 1.2 A single, unambiguous call-to-action outperforms multiple competing ones

Pages with one primary CTA convert at roughly 13.5% versus 10.5% for pages offering multiple competing actions — a ~29% lift attributed to reduced cognitive load: the visitor isn't asked to decide between two paths, just to take the one being offered.

**Verdict for Meridian HR:** Applicable, and it aligns with a constraint already set in the brief — the product has a single CTA button style system-wide, with emphasis created through placement rather than a second button treatment. The copy below repeats **one** CTA ("Book a Demo") at every decision point on the page rather than introducing a second action (e.g., a free trial or a "learn more") that would split attention.

## 1.3 For this buying motion, "Book a Demo" beats a self-serve free trial

Enterprise/considered-purchase SaaS sees demo-driven funnels convert at 55–75% through to a qualified conversation, versus 10–15% for self-serve trials in the same segment, because demo-sourced buyers already have internal alignment before they show up — trial-sourced traffic is often just feature curiosity. Demo-acquired customers also retain meaningfully better post-sale. The category logic: products with real per-account setup (multi-stakeholder buy-in, data migration, configuration) don't benefit from a self-serve trial, because the trial can't reproduce the real environment.

**Verdict for Meridian HR:** Strongly applicable, arguably more than for most SaaS. Meridian isn't a single-user tool — it's infrastructure an HR outsourcing firm sets up once *per client company they serve*. A free trial would show a prospect an empty shell with no real client data in it, which proves nothing. A demo, walked through by someone who can show a populated multi-client setup, is the only version of "try it" that actually demonstrates the value. This settles the nav/hero CTA decision: **"Book a Demo," never "Start Free Trial."**

## 1.4 Bento-style asymmetric feature grids outperform uniform three-card layouts for scanability

Uniform three-column feature cards with matching icons are now a recognized "this was clearly a template" signal. Bento-style grids — where tile *size* encodes *priority*, letting a visitor scan 6–9 value propositions in seconds — have become the standard replacement precisely because they force a hierarchy decision the three-card layout avoids. The caveat found in research: a bento grid where every tile is still the same size is "a card layout with rounded corners wearing a trendy name" — the pattern only works if the sizing is doing real editorial work.

**Verdict for Meridian HR:** Applicable, and it maps naturally onto the product's own hierarchy: white-labeled client portals is the thing that changes how the agency's *own clients* perceive them (the highest-stakes claim), so it should be the largest tile; centralized requests and the knowledge base are supporting, still real, still specific, but secondary — smaller tiles. This also directly satisfies the brief's own instruction to avoid "three identical feature cards with the same icon set."

## 1.5 Trust signals should be architectural, not badge-shaped, for a buyer this size

Cross-tenant data isolation is repeatedly identified as the concrete mechanism enterprise and SMB B2B buyers actually care about — not the abstract word "secure," but a specific guarantee: one client's data cannot leak into another's. Formal certification badges (SOC 2, ISO 27001) matter more as deal-stage checkboxes for larger enterprise procurement than as top-of-funnel persuasion for a 5–30-client HR outsourcing shop, which is closer to an SMB buyer evaluating a vendor on trust and competence, not running a formal security review.

**Verdict for Meridian HR:** Applicable with a specific implication: the trust section should lead with the thing that's structurally true and directly relevant to *this buyer's actual fear* — a client company ever seeing another client company's people, documents, or requests — rather than reaching for compliance badges the product may not hold yet. Certification language is included but framed honestly as a roadmap item, not asserted as fact (see §3.6, footnote in copy).

## 1.6 Form friction and page load speed compound each other but are execution details, not positioning decisions

Reducing form fields from 11 to 4 measured a 160% conversion lift; sub-1-second load times convert roughly 3x better than 5-second loads; intent-matched, custom-built pages convert at roughly 3x the rate of generic templates (11.6% vs. 3.8%).

**Verdict for Meridian HR:** Applicable as build constraints, not copy decisions — noted here so the design/build pass inherits them: the demo-request form should ask for the minimum (name, work email, company, team size or client count — four fields, not eleven), and the page itself should be built custom rather than assembled from a generic template, which the brief already mandates via the design-system requirement.

## 1.7 What we're deliberately *not* doing, and why

Per the CRO anti-patterns named in the agent brief, and confirmed by the research above, this page avoids:

- **"All-in-one platform" as a claim.** It's the least specific sentence available in this category and was directly called out as a bounce-rate driver in the specificity research above (§1.1).
- **Symmetric three-card feature grids with stock icons.** Superseded by asymmetric bento sizing (§1.4) and named explicitly in the brief as a generated-looking pattern to avoid.
- **Vague CTA copy ("Get Started Today," "Learn More").** Replaced with a single, specific, repeated action across the page (§1.2, §1.3).
- **A free-trial path.** Wrong funnel shape for a multi-client, setup-heavy product sold to a considered buyer (§1.3).

### Sources
- [B2B conversion rate optimization: 2025 strategies & benchmarks — Unbounce](https://unbounce.com/conversion-rate-optimization/b2b-conversion-rates/)
- [Best Practices for Designing B2B SaaS Landing Pages – 2026 — Genesys Growth](https://genesysgrowth.com/blog/designing-b2b-saas-landing-pages)
- [B2B SaaS Landing Page Benchmarks & Conversion Guide — Growthspree](https://www.growthspreeofficial.com/blogs/b2b-saas-landing-page-best-practices-demo-conversion-2026)
- [25 Landing Page Conversion Rate Statistics for B2B SaaS Companies — Flint](https://www.tryflint.com/blog/landing-page-conversion-rate-statistics)
- [SaaS Hero Section Design: How to Write and Design the One Section That Determines Everything — Studio Maydit](https://studiomaydit.com/blog/saas-hero-section-design)
- [B2B SaaS Value Proposition Messaging That Converts — SaaS Hero](https://www.saashero.net/strategy/b2b-saas-value-prop-messaging/)
- [Why Enterprise SaaS Trials Convert at 10% (And Demos at 75%) — Growleads](https://growleads.io/blog/b2b-saas-trials-vs-demo-sales-conversion/)
- [We Analyzed 5625 B2B SaaS CTAs, This Is What We Found — Navattic](https://www.navattic.com/blog/saas-cta-analysis)
- [Bento Grids Are Quietly Winning B2B SaaS Homepages in 2026 — Pravin Kumar](https://www.pravinkumar.co/blog/bento-grids-b2b-saas-homepage-design-trend-2026)
- [Designing Bento Grids That Actually Work: A 2026 Practical Guide — SaaSFrame](https://www.saasframe.io/blog/designing-bento-grids-that-actually-work-a-2026-practical-guide)
- [Data isolation in multi-tenant SaaS environments — Redis](https://redis.io/blog/data-isolation-multi-tenant-saas/)
- [Multi-Tenant Security: The Invisible Shield Protecting Your Agency — Yuktis](https://yuktis.com/blog/multi-tenant-security-client-data-isolation)

---

# Part 2 — ICP, Positioning & Page Reasoning

## 2.1 Who this page is actually talking to

**ICP:** The owner-operator or ops lead at a small HR consulting or HR outsourcing firm, running HR for **5–30 client companies** at once. This is not an HR generalist inside one company evaluating an HRIS for their own headcount — that's a different buyer entirely, and a page written for them (feature-list-heavy, "manage your team's PTO" language) would miss this one completely. This buyer runs *other companies'* HR as their business. Their product is trust and responsiveness; their current toolkit is a spreadsheet-and-email operation stretched across every client, and it's starting to visibly cost them.

**What they're actually managing today, concretely:**
- One shared-drive folder structure per client, hand-maintained, drifting out of sync the moment two people touch it.
- Employee HR questions arriving as email — no queue, no status, no way to tell what's still open without checking a thread.
- Contracts, policies, and onboarding paperwork scattered across whichever tool each client happened to use when the relationship started.
- An org chart that's accurate the week it's built and stale within a quarter.

**Primary pain points, ranked by what actually threatens the business (not just what's annoying):**

| Pain | Why it matters to *this* buyer specifically |
|---|---|
| **Looking unprofessional to client CEOs** | This buyer's entire value proposition to their clients is "let us handle this so you don't have to think about it." A shared spreadsheet undercuts that promise every time a client's CEO sees it. This is a credibility risk, not just an efficiency one — and it's the pain most landing pages in this category under-address, because it's not about the outsourcing firm's own efficiency, it's about how they look to *their* customer. |
| **Email clutter from routine employee requests** | Every "when's my certificate ready" or "what's the parental leave policy" question is an email with no structure, competing for attention against everything else in the inbox, with no way to show a client's HR lead "here's what's actually outstanding." |
| **Operational mess across client accounts** | Every client is a slightly different set of folders, docs, and habits. Nothing compounds — every new client is a fresh manual setup, and nothing learned on client #3 makes client #4 easier. |
| **Lost contracts and paperwork** | Direct liability exposure, not just annoyance — a missing signed policy acknowledgment or contract amendment is a real problem if it's ever needed. |
| **Manual onboarding tracking** | New hires at any client company are currently tracked ad hoc; there's no repeatable, visible process the outsourcing firm can point to as their method. |

**Core value proposition:** Meridian HR replaces the spreadsheet-per-client operation with one platform where every client company gets its own branded, self-service portal — while the outsourcing firm runs all of them from a single place. The pitch is not "software that makes you more efficient." It's **"infrastructure that makes you look like the professional operation you actually are, to every client you serve."**

## 2.2 Why this message, in this order, for this buyer

The page is built to survive the way this specific buyer actually reads it: fast, skeptical of SaaS marketing (they've been sold "all-in-one platforms" before), and only really listening once they see something that describes their actual Tuesday.

1. **Hero states the specific outcome, not the category.** This buyer doesn't need "HR platform" explained to them — they need to see, in one sentence, that this page understands they run *multiple client companies*, not one internal HR function. That's the detail every generic HR-tech landing page gets wrong for this audience, and naming it correctly in the first five seconds is what earns the scroll (§1.1).

2. **Pain section comes immediately after the hero, before any feature claims.** CRO research on this category consistently shows buyers need to see themselves in the problem before they'll trust the solution (§1.1, §1.7). This buyer has heard "all-in-one platform" pitches before; the fastest way to disqualify Meridian as one more of those is to describe their actual current process — the shared-drive folder, the email with no owner — accurately enough that it reads as observed, not assumed.

3. **Feature breakdown leads with the white-labeled portal, not with request management.** Of the three features specified, the white-labeled client portal is the one that maps directly onto the buyer's single highest-stakes pain point (§2.1: looking unprofessional to client CEOs). Request management and the knowledge base are real, valuable, and specific — but they're operational improvements. The portal is a *credibility* improvement, which is the thing this buyer is actually shopping for even when they describe the problem in operational terms. This is also why it gets the largest tile in the bento grid (§1.4): size communicates priority, and the priority here is deliberate, not decorative.

4. **Trust and data segregation come after the features, not before.** This is a business decision this buyer is making about their own liability across multiple clients — putting security before they understand what the product even does would be answering a question they haven't asked yet. Once they've seen that each client gets a distinct branded space, "and no client can ever see another client's data" becomes the obvious, necessary next sentence rather than a cold compliance interruption.

5. **The CTA never changes shape or wording.** One action, "Book a Demo," appears in the nav, the hero, and the closing section — never competing with a second CTA, never re-labeled (§1.2, §1.3). For a setup-heavy, multi-client product, a demo is the only credible way to "try" it, and repeating the same ask removes any decision cost for a buyer who's already convinced.

## 2.3 Design-system constraints this copy was written against

- **Single CTA button style, system-wide.** Every "Book a Demo" instance is copy-identical and assumes the same pill-button treatment; emphasis is created by size and placement (hero CTA larger/more prominent than nav CTA), never by a second button style, per the brief's explicit constraint.
- **Brand voice:** friendly-professional, not corporate-enterprise and not casual-startup. This buyer is often a former HR practitioner running a small business, not a procurement team — copy is written to sound like a competent peer, not a pitch deck.
- **No fabricated social proof.** No invented customer names, logos, or usage numbers appear anywhere in this document. Where a social-proof element is structurally called for (hero snippet, testimonial slot), it's written as an honest, specific claim about the product itself, or explicitly flagged as a placeholder for real material once it exists. Fabricating a customer quote or a "500+ companies trust us" number for a product with no shipped customers yet would be the exact "says nothing in particular" failure mode this whole exercise is trying to avoid — just dishonestly.

---

# Part 3 — Landing Page Copy (Production-Ready)

Desktop, single page. Section order matches the reasoning in Part 2. All CTA instances read **"Book a Demo"** and share one button style; hierarchy is by size/placement only, per the design-system constraint.

## Navigation

```
[Meridian HR logo — logo_light.svg]

Product     Portals     Requests     Knowledge     Security

                                          Log In     [ Book a Demo ]
```

- **Log In** — plain text link, no button chrome (this is a returning-user path, not a conversion path; giving it button weight would create the second competing CTA that §1.2 says to avoid).
- **Book a Demo** — the one button on the page, pill-shaped, brand-blue fill.

## Hero

**Eyebrow:** `FOR HR OUTSOURCING & CONSULTING FIRMS`

**Headline:**
> One login. Every client, their own portal.

**Subheadline:**
> Meridian HR replaces the shared drive, the inbox, and the spreadsheet-per-client with one platform: a branded, self-service portal for every company you serve — while you run all of them from a single place.

**Primary CTA:** `Book a Demo` (pill button, brand blue)

**Supporting line under the CTA (no second button, plain text):**
> 30-minute walkthrough, using a setup that looks like yours.

**Hero proof snippet** (small, beneath the fold line — honest and specific rather than a fabricated number):
> Built for firms running HR across 5–30 client companies — not a single internal HR team.

*(Note for design: if real client logos or a usage number exist by launch, this line is the slot to replace with them. Until then, this line stays specific and true rather than inventing a metric.)*

**Visual direction (for the design agent, not copy):** hero art should be a real interface preview — a glimpse of two differently-branded client portals side by side (e.g., a warm-toned client space and a cooler-toned one, same underlying product) — showing the "one platform, many branded fronts" claim rather than illustrating it abstractly. Product screenshots outperform generic hero illustrations for this exact reason: they let the visitor confirm the claim in the headline within seconds.

---

## Pain Point Section

**Section label:** `THE PART NOBODY BUILT SOFTWARE FOR`

**Headline:**
> You're running six client companies out of a shared drive and a shared inbox.

**Body:**
> Every client gets a folder. Every folder gets a naming convention that made sense in month one. Every HR question from every employee at every client lands in the same inbox, with no status, no owner, and no way to show a client's leadership team what's actually outstanding. It's not that it doesn't work — it's that it doesn't scale, and it doesn't look like the operation you actually are.

**Two-column comparison** (design direction: left column visually "busier"/cluttered treatment, right column clean — the contrast should be felt, not just read):

| Running it today | Running it on Meridian |
|---|---|
| A shared Drive folder per client, renamed "v3_FINAL" more times than anyone wants to admit. | One workspace. Every client gets their own branded portal, generated once, current forever. |
| Employee HR questions land in a shared inbox — no status, no owner, easy to lose. | Every question becomes a tracked request with a clear status and a clear next step. |
| An org chart that was accurate the week you built it. | A people directory and org chart that update as your clients' teams change. |
| Digging through email threads when someone asks "where's my contract." | Every document, policy, and form, organized by client — not by inbox archaeology. |
| One password, shared by whoever's covering that client this week. | One login for your whole team, scoped per client, per person. |

**Key takeaway line, closing the section:**
> None of this is a headcount problem. It's a systems problem — and it's the one thing every client you serve can actually see.

---

## Feature Breakdown (Bento Grid)

**Section label:** `WHAT YOU'RE ACTUALLY BUYING`

**Section intro:**
> Three things change the day you turn this on. One changes how your clients see you. The other two change how much of your week goes to answering the same questions twice.

**Tile 1 — large, primary (White-Labeled Client Portals):**

> ### A portal for every client, branded like it's theirs — because it is.
> Each client company gets its own space: their logo, their people, their org chart, their policies, their documents. They log in and see a portal that looks like it was built for them specifically — not a shared tool with their name pasted on top. You manage every one of them from a single dashboard on your side. Your clients never see each other, never see your other accounts, and never see anything that looks like a shared back-office tool.

**Tile 2 — medium (Centralized Request Management):**

> ### Every "quick question" becomes a request, not an email.
> When an employee asks about a certificate, a leave policy, or a benefits question, it opens as a tracked request — visible to them, assigned on your side, with a clear status instead of a buried thread. You see every open request across every client in one queue. They see exactly where their question stands, without emailing you twice to check.

**Tile 3 — medium (Self-Service Knowledge Base):**

> ### The policy answer, before the question gets asked.
> Publish each client's policies, guides, and how-tos once, in their branded knowledge base. Employees find "how do I request PTO" or "what's the parental leave policy" themselves — in their portal, in their client's voice — instead of it becoming your afternoon.

**Layout note for design:** Tile 1 spans roughly two-thirds of the grid width or double the vertical height of Tiles 2–3 — the asymmetry is deliberate (§1.4, §2.2): it's not a three-card grid with rounded corners, it's a stated priority. Consider a small live-feeling detail inside Tile 1 (e.g., two miniature branded portal headers, different logos/colors, same layout) to make the "same platform, different brand" claim visible rather than asserted.

---

## Trust & Compliance Section

**Section label:** `HOW WE KEEP YOUR CLIENTS SEPARATE`

**Headline:**
> Client A never sees Client B. Not their people, not their documents, not their requests.

**Body:**
> Every client company on Meridian HR is fully data-segregated — not just visually separated by a different logo, but isolated at the platform level. Access is scoped per client and per role: an employee at one company has no path, accidental or otherwise, to another company's information, and neither does anyone outside the access you've explicitly granted. It's the same guarantee you already make to your clients when you take on their HR — we just make sure the software keeps it too.

**Three supporting points (small, inline — not a second card grid):**
- **Isolated by design.** Each client company's people, documents, and requests are architecturally separated, not just permission-flagged.
- **Role-based access, down to the individual.** What an employee sees is scoped to their own company and their own role — never broader by default.
- **Compliance roadmap, stated honestly.** *[Placeholder — insert actual current certification status at time of launch, e.g. "SOC 2 Type II in progress" or specific completed certifications. Do not publish an unearned claim here.]*

---

## Final Conversion CTA

**Headline:**
> See it running with a setup that looks like yours.

**Body:**
> Bring your actual client list to the call if you want — we'll show you what their portals would look like on day one.

**CTA:** `Book a Demo` (same pill button, largest instance on the page)

**Micro-copy under the button:**
> 30 minutes. No setup required to take the call.

---

## Footer

```
[Meridian HR logo — logo_light.svg]
The client portal for HR outsourcing firms.

Product              Company            Legal
— Portals            — About            — Privacy
— Requests           — Contact          — Terms
— Knowledge Base                        — Security

                                    © 2026 Meridian HR
```

- Footer stays minimal and utilitarian by design — this is a considered-purchase B2B page, not a consumer site; the footer's job is to be findable and boring, not to sell again. Everything that sells lives above it.

---

## Copy Discipline Notes (for whoever builds this next)

- Every specific claim in this copy (client counts, the "v3_FINAL" folder detail, the shared-inbox scenario) is written from the ICP research in Part 2, not invented for flavor — if any of it is factually off for the real buyer, it should be corrected with something equally specific, not softened into something vague. A vague version of a true claim is worse than no claim.
- No instance of "all-in-one," "seamless," "empower," "streamline," or "revolutionize" appears anywhere in this document. If one shows up in a future edit, that's a signal the copy has drifted back toward the anti-patterns this research explicitly ruled out (§1.7).
- The word "portal" is used deliberately and repeatedly rather than varied for style — it's the one word this buyer already uses to describe what they're missing, and consistent terminology matters more here than lexical variety.
