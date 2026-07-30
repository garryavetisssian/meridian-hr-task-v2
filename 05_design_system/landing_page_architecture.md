# Landing Page Component Architecture — Meridian HR (Part 2)

**Prepared by:** Senior Product Designer / Design System Architect
**Inputs:** `02_research/part2_product_analysis.md`, `02_research/part2_landing_design_direction.md`, `02_research/research_landing_cro.md`, `03_tokens/design_tokens.json` (v1.1.0), `05_design_system/component_architecture.md`
**Purpose:** The handoff from landing-page product direction to implementation — same role `component_architecture.md` played for Part 1. Defines every section and component the landing page needs, anatomy, states, and the exact token path each visual property binds to. No HTML/CSS, no screens — that's the next phase.

**Hard constraint governing this entire document:** every color, spacing, radius, and type value cited below is a path into `03_tokens/design_tokens.json` — the same file `06_ui_design/foundations.css` already runs on. Nothing here introduces a new value or a parallel "marketing" design system. Where a component already exists in `component_architecture.md` (buttons, specifically), it's reused by reference, not redefined.

---

## 1. Landing Page Structure

Seven sections, per `part2_landing_design_direction.md` §4. No section here was added without a justification traceable to the brief or the CRO research — none of "Benefits" (separate from Solution), "Process," or "FAQ" made the cut; see §2 for why.

| Section | Business goal | User goal | Required content | Layout intention | Responsive behavior |
|---|---|---|---|---|---|
| **Nav** | Keep the CTA reachable at every scroll depth | Confirm this is a real product and re-orient if needed | Logo, 2–3 in-page anchor links, Log In (text), Book a Demo (button) | Full-width bar, fixed/sticky to viewport top, logo left, links center-right, CTA far right | Out of required scope (brief: desktop-only for Part 2). Not designed here — see `part2_landing_design_direction.md` §7. |
| **Hero** | Earn the scroll in 5 seconds | "Does this understand my specific situation?" | Eyebrow, specific-outcome headline, one-sentence subhead, primary CTA, proof line, real product visual | Two-zone: copy+CTA (left, ~55%), product visual (right, ~45%) | Out of required scope. |
| **Problem (pain comparison)** | Make the cost of staying with the status quo visible | "Do they get what my day-to-day looks like?" | Section label, headline, 5-row before/after comparison, one-line takeaway | Two-column comparison, full-width, contrast between columns felt visually (see §3) | Out of required scope. |
| **Solution (feature breakdown)** | Show what changes, priority-ordered | "What do I get, and what matters most?" | Section intro line, 3 feature tiles, asymmetric sizing (portal largest) | Bento grid: one large tile (~2/3 width or 2× height) + two smaller tiles | Out of required scope. |
| **Trust / Proof** | Remove the buyer's specific data-safety fear | "Can I trust this with several clients' data on one system?" | Headline, one-paragraph architectural claim, 2–3 supporting points | Single wide card/band, not a grid | Out of required scope. |
| **Final CTA** | Convert a visitor who read the whole page | "What happens if I click this?" | Headline, one supporting line, CTA, micro-copy reassurance | Centered, generous whitespace, no competing content | Out of required scope. |
| **Footer** | Utility, not persuasion | "Where do I find X later?" | Logo, minimal link columns, legal, copyright | Multi-column, low visual weight | Out of required scope. |

## 2. Reusable Components

Components included below are each traceable to a specific section's required content in §1. Two components explicitly named in this task's prompt are deliberately **not** included, and the reasoning is stated rather than silently skipped:

- **No FAQ component.** Not requested by the brief, and `part2_landing_design_direction.md` §4/§8 already ruled out adding unrequested sections to a page the brief wants kept tight and specific, not exhaustive.
- **No testimonial / customer-logo-wall component.** The brief supplies no real customers, logos, or quotes, and `research_landing_cro.md` §2.3 established a no-fabricated-social-proof constraint. Rather than build a component with nothing honest to put in it, trust is carried entirely by the **Trust Statement** component (§3.5) — an architectural claim, not a social-proof pattern. If real customer proof exists by launch, that's a future addition to this inventory, not a placeholder to design around now.
- **No Process/Steps component.** Same reasoning as the section-level decision in §1 — not requested, and explaining implementation is the demo call's job.

**Components in this inventory:**

1. `Landing/Nav` — new
2. `Landing/Hero` — new
3. `Landing/PainComparison` — new
4. `Landing/FeatureTile` — new
5. `Landing/TrustStatement` — new
6. `Landing/FinalCTA` — new
7. `Landing/Footer` — new
8. `Controls/Button/Primary` — **reused directly from `component_architecture.md` §1.3, not redefined.** This is the only filled-button component on the page, per the brief's single-CTA-style constraint.
9. `Controls/Button/TextLink` — **reused directly**, for Log In and any secondary text actions (footer links, etc.).

## 3. Component Anatomy

### 3.1 `Landing/Nav`
- **Structure:** Logo mark + wordmark (left) → 2–3 anchor links (center-right, e.g. "Product," "Security") → `Controls/Button/TextLink` "Log In" → `Controls/Button/Primary` "Book a Demo" (far right).
- **Content hierarchy:** Logo is identity, not a link target requiring emphasis; nav links are peers to each other; the CTA is the single highest-emphasis element in the bar.
- **Variants:** None — one nav configuration for the whole page (no scroll-triggered restyle; see §5).
- **States:** Nav links — Default, Hover (color shift to `text.brand`), Focus-visible (standard ring). No "active/current" state — this is a single-page site with anchor scrolling, not a multi-page nav with a current-page indicator.
- **Spacing relationships:** `spacing.semantic.pageMargin` horizontal inset; `spacing.primitive.6`–`8` gap between nav-link group and CTA.
- **Token references:** `color.semantic.background.surface` (bar fill), `color.semantic.border.subtle` (bottom hairline), `typography.scale.bodyMedium` (links), `component.button.primary.*`, `component.button.textLink.*`.

### 3.2 `Landing/Hero`
- **Structure:** Eyebrow label (caption, uppercase) → Headline (`typography.scale.display`) → Subhead (`bodyLarge`) → `Controls/Button/Primary` → micro-copy line beneath the button → proof line (small, honest, per `research_landing_cro.md` §2.3) → product visual (right column).
- **Content hierarchy:** Headline is the single loudest element on the entire page — nothing else should compete with it in size or color saturation.
- **Variants:** None.
- **States:** N/A — static content block. The CTA within it inherits `Controls/Button/Primary`'s own states.
- **Spacing relationships:** `spacing.semantic.sectionGap` above/below the whole hero block; `spacing.primitive.4`–`6` between headline/subhead/CTA stack elements.
- **Token references:** `typography.scale.display` (headline), `typography.scale.bodyLarge` (subhead), `typography.scale.caption` (eyebrow, proof line), `color.semantic.text.primary`/`text.secondary`, `radius.semantic.card` if the product visual is framed in a card.

### 3.3 `Landing/PainComparison`
- **Structure:** Section label (caption) → headline (`h2`) → two-column table/grid, 5 rows, left column "today," right column "on Meridian" → one-line takeaway beneath.
- **Content hierarchy:** The contrast between columns *is* the content — left column should read visually "busier" (per `research_landing_cro.md` Part 3 design note), right column calmer, reinforcing the argument without needing extra copy to state it.
- **Variants:** None.
- **States:** N/A — static.
- **Spacing relationships:** `spacing.semantic.sectionGap` above/below; `spacing.primitive.4` row gap; `spacing.primitive.8` column gap.
- **Token references:** `typography.scale.h2` (headline), `typography.scale.bodyMedium` (row content), `color.semantic.text.secondary` (left/"today" column, deliberately lower-emphasis text color to reinforce "this is the tired old way"), `color.semantic.text.primary` (right/"Meridian" column, full-emphasis).

### 3.4 `Landing/FeatureTile`
- **Structure:** Icon or small visual accent → Headline (`h3`) → Body (`bodyMedium`).
- **Content hierarchy:** Headline states the outcome, body explains the mechanism in one or two sentences — matches the brevity discipline already established for the product's own components.
- **Variants:** `Large` (the portal feature — spans ~2/3 grid width or double height) · `Medium` (the other two features). This is the asymmetric, priority-encoded sizing `research_landing_cro.md` §1.4 and `part2_landing_design_direction.md` §6 both require — not a stylistic flourish.
- **States:** None — not interactive. These tiles are informational content, not clickable controls; no hover state is defined, deliberately, rather than inventing one with no functional purpose.
- **Spacing relationships:** `radius.semantic.card` (24px) on every tile regardless of size; `spacing.semantic.cardPadding` internal padding; `spacing.primitive.4`–`6` grid gap between tiles.
- **Token references:** `color.semantic.background.surface` (tile fill), `color.semantic.border.subtle`, `typography.scale.h3`, `typography.scale.bodyMedium`, `color.primitive.brand.blue.500` (icon accent only — never a tile background fill, per the brief's "not as a fill for large surfaces" constraint).

### 3.5 `Landing/TrustStatement`
- **Structure:** Section label → headline (`h2`) → body paragraph (`bodyLarge`) → 2–3 supporting points (short, `bodyMedium`, not a second card grid — inline list).
- **Content hierarchy:** The headline carries the specific claim ("Client A never sees Client B..."); the body explains the mechanism; supporting points are reinforcement, not new claims.
- **Variants:** None.
- **States:** N/A — static.
- **Spacing relationships:** `spacing.semantic.sectionGap` above/below; `spacing.semantic.cardPadding` if presented as a single bordered band (recommended, per `part2_landing_design_direction.md` §4 — one wide band, not a grid).
- **Token references:** `radius.semantic.card`, `color.semantic.background.surface`, `color.semantic.border.subtle`, `typography.scale.h2`/`bodyLarge`/`bodyMedium`. No status-color tokens (`employeeStatus.*`) — explicitly out of bounds per `part2_landing_design_direction.md` §6; this is a marketing trust claim, not a product-state indicator, and reaching for those tokens would be a category error even though they're technically defined in the same file.

### 3.6 `Landing/FinalCTA`
- **Structure:** Headline (`h2`) → one supporting line (`bodyLarge`) → `Controls/Button/Primary` (largest instance on the page) → micro-copy beneath.
- **Content hierarchy:** Deliberately introduces nothing new — this section's entire job is to remove friction from a decision the visitor has already effectively made by scrolling this far.
- **Variants:** None.
- **States:** N/A — the CTA inherits `Controls/Button/Primary`'s states.
- **Spacing relationships:** Generous `spacing.semantic.sectionGap` above/below, centered content, no competing elements in the same viewport band.
- **Token references:** `typography.scale.h2`/`bodyLarge`, `component.button.primary.*`.

### 3.7 `Landing/Footer`
- **Structure:** Logo + one-line tagline (left) → 2–3 link columns (Product / Company / Legal) → copyright line.
- **Content hierarchy:** Deliberately low — per `research_landing_cro.md` Part 3, the footer's job is to be findable and boring, not to sell again.
- **Variants:** None.
- **States:** Link hover only (`Controls/Button/TextLink`-equivalent treatment).
- **Spacing relationships:** `spacing.semantic.sectionGap` above; `spacing.primitive.6`–`8` between columns.
- **Token references:** `color.semantic.text.secondary` (links, low emphasis), `typography.scale.caption`/`bodyMedium`, `color.semantic.border.subtle` (top hairline separating footer from Final CTA).

---

## 4. Design System Usage

**Tokens reused (all from `design_tokens.json`, none invented):**
- **Color:** `color.semantic.background.canvas`/`.surface`, `color.semantic.border.subtle`/`.strong`, `color.semantic.text.primary`/`.secondary`/`.inverse`/`.brand`, `color.primitive.brand.blue.50`/`.500`/`.600`/`.700`. **Explicitly not used:** `color.semantic.employeeStatus.*` and `color.semantic.priority.*` — both are product-state semantics with no meaning on a marketing page.
- **Typography:** All seven scale steps are legitimately used somewhere on this page (`display` reserved for the hero headline only — no other headline on the page should reach for it, even if a designer is tempted to make a section headline equally large).
- **Radius:** `radius.semantic.card` (24px) for every card-like surface (feature tiles, trust band) — the same radius the product's own cards use. `radius.semantic.button`/`.chip` (full pill) for the CTA and any label/eyebrow chip.
- **Spacing:** Full `spacing.primitive.*` scale plus the semantic aliases already defined (`cardPadding`, `sectionGap`, `componentGap`, `pageMargin`). `sectionGap` (64px) is the default rhythm between the seven major sections in §1 — a landing page with inconsistent section spacing is one of the more common "reads as generated" tells, so this value should not be eyeballed per section.
- **Elevation:** `elevation.none` for every surface on this page. The product is flat by brief mandate ("almost no shadows"), and the landing page inherits that exactly — no drop shadows on feature tiles or the trust band to make them "pop," even though that's a common marketing-page instinct.

**Color usage rule, stated plainly:** brand blue is an accent — button fills, one icon accent per feature tile, focus rings. It is never a section background, never a large card fill. This is the single most brand-defining constraint on this page and the easiest one to accidentally violate under "make it feel more energetic" pressure.

**No arbitrary values:** if a value is needed that doesn't exist in the token file (a specific max-width for the hero copy column, for instance), that's a gap to flag for the token architect, not a number to invent silently — same discipline already established and enforced in `component_architecture.md` §9.

## 5. Interaction Rules

- **Hover states:** `Controls/Button/Primary` and `Controls/Button/TextLink` use their existing, already-defined hover states — not redefined here. `Landing/Nav` links get a simple color shift to `text.brand` on hover. `Landing/FeatureTile` and `Landing/TrustStatement` have **no** hover state — they're not interactive, and giving static content a hover treatment (a common default-template tell) would misrepresent them as clickable.
- **Button behavior:** Every "Book a Demo" instance is the same component, same copy, same destination (a demo-booking flow, out of scope for this document) — never relabeled, never restyled per placement.
- **Navigation behavior:** Nav links scroll to their corresponding on-page section (anchor/smooth-scroll), not to separate pages — this is a single-page site. The nav bar itself stays fixed/sticky at the top so the CTA in it is reachable at any scroll depth, directly implementing the requirement stated in `part2_landing_design_direction.md` §3/§5.
- **Mobile interactions:** Not required scope for Part 2 per the brief (see §1's responsive-behavior column and `part2_landing_design_direction.md` §7) — noted here only so it isn't silently forgotten: if this page is ever adapted for mobile, the sticky nav would need to collapse the anchor links behind a simple menu affordance while keeping the CTA visible, since "CTA always reachable" is the one nav behavior that matters most and shouldn't be lost first under space pressure.

## 6. Conversion-Focused Rules

- **Where CTAs appear:** exactly three places — Nav, Hero, Final CTA. No other section carries a CTA of its own; Problem, Solution, and Trust sections build the case, they don't ask for the click. This matches `part2_landing_design_direction.md` §3's single-CTA-style, three-placement rule precisely.
- **How sections support conversion:** Hero earns attention; Problem builds recognition ("this is written for me"); Solution proves the mechanism, priority-ordered so the highest-stakes feature (the portal) is seen first even by a skimming reader; Trust removes the one concrete objection this buyer actually has; Final CTA closes with zero new information, minimizing last-step hesitation. Every section has exactly one job in this chain — a section that tries to do two things (e.g., Solution also attempting to build trust) dilutes both.
- **How trust is communicated:** Architecturally, once, in the `Landing/TrustStatement` component — not scattered as badges/icons across multiple sections, and never via fabricated proof. If a security certification becomes real before launch, it's an addition to that one component, not a new section.

## 7. Implementation Guidance

- **Extend `06_ui_design/foundations.css` — do not create a parallel stylesheet.** The landing page's CSS custom properties are the same ones already defined in that file's `:root`. New component classes for this page (e.g. `.landing-nav`, `.feature-tile`, `.pain-comparison`, `.trust-statement`) should sit alongside the existing product component classes in the same file, following the same naming and commenting conventions already established there (see `component_architecture.md` §8's naming pattern — extend it with a `Landing/` category rather than inventing a new convention).
- **Reuse the button markup pattern exactly.** `Controls/Button/Primary` and `Controls/Button/TextLink` already exist as working CSS (`.btn-primary`, `.btn-text` in `foundations.css`) and JS-renderable patterns (`06_ui_design/app.js`). The landing page's "Book a Demo" and "Log In" should use those same classes verbatim, not new landing-specific button classes.
- **Build the hero's product visual from the actual prototype**, not a new illustration — per `part2_landing_design_direction.md` §6, a real branded-portal view (e.g., a framed screenshot or lightly-styled crop of one of the `06_ui_design/*.html` screens) is the correct asset, not stock imagery or an abstract graphic.
- **Sequence the build in the section order from §1**, top to bottom, checking each section's token usage against §4 before moving to the next — this catches token drift early rather than requiring a separate audit pass at the end, the way the Part 1 build did.
- **Do not start building until copy is final.** `research_landing_cro.md` Part 3 already contains production-ready copy for every section in this inventory — implementation should consume that copy directly, not placeholder text, consistent with the brief's explicit warning against lorem/generic SaaS-speak.
