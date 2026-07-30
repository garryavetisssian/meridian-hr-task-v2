# Final Validation — Meridian HR Requests (Employee Role)

**Reviewer role:** Senior Product Designer, final sign-off pass
**Scope reviewed:** `02_research/product_design_direction.md`, `03_tokens/design_tokens.json` (v1.1.0), `05_design_system/component_architecture.md`, `07_review/ui_design_qa.md`, and every file in `06_ui_design/` (9 files: `foundations.css` + 8 HTML screens).
**Method:** This is not a re-read of the refinement pass's own claims — every claim in `ui_design_qa.md`'s "resolved" list was independently re-checked against the actual files with grep-based verification (font-size audit, element-type audit, aria-attribute audit, HTML parse validation) before being accepted here. Findings below are what that verification actually showed, including one place where the refinement pass's own documentation undersold what it did (see Bonus Fix, under Resolved Issues).

---

## Resolved Issues — Confirmed

All 6 Critical and the addressed portion of the Medium/Minor findings from `ui_design_qa.md` were independently re-verified, not assumed:

| # | Finding | Verification performed | Result |
|---|---|---|---|
| C1 | Unauthorized text sizes | `grep -oE "font-size:\s*[0-9]+px" foundations.css \| sort -u` | Exactly `12/14/16/18/24/32/48px` remain — the 7 authorized values, nothing else. (Includes a 10px sidebar-logo-tag instance the refinement pass caught in its own final sweep and fixed to 12px — not in the original QA list, correctly self-caught.) |
| C2 | Progress Tracker didn't distinguish Waiting from With HR | Counted `.step` classes per screen | `02` (With HR) = 3 steps, current on step 2. `03` (Waiting) = 4 steps, current on step 3 — the conditional Waiting step is present and distinct. `05` (Closed) = 3 steps, all complete. `06` (Resolved) = 3 steps, current on step 3. All four agree with their respective Status Badge. |
| C3 | Request Card / Filter Tab / Category Chip not keyboard-accessible | Grepped for remaining `<div class="request-card`, `<div class="filter-tab`, `<span class="category-chip` | Zero remain in the five live, reachable screens (`02, 03, 05, 06, 07`) — all converted to `<button type="button">` with `aria-current`/`aria-pressed` as appropriate. |
| C4 | Focus ring suppressed on inputs | Read `foundations.css` line 203 | `.input:focus { border-color: var(--border-focus); }` — the `outline: none` is gone; inputs now receive the global `:focus-visible` ring. |
| C5 | Resolved detail screen missing | Opened `06-request-resolved.html` | Present: header, 3-step tracker, conversation, and the `.resolved-prompt` component ("Did this answer your question?") specified in `product_design_direction.md` §3. |
| C6 | Attachment remove control inaccessible | Grepped `04-create-request.html` | `<button type="button" class="remove" aria-label="Remove id-photo.jpg">✕</button>` — real button, real accessible name. |
| M | Drag-and-drop composer state missing | Read `foundations.css` + `08-composer-drag-state.html` | `.composer.drag-over` exists and is demonstrated (default vs. drag-over side by side). Not yet wired live into every screen's default markup, but the state exists and is documented — acceptable for a component-state reference at this stage. |
| M | No `for`/`id` label association | Grepped `04-create-request.html` | `for="req-title"`/`id="req-title"` and `for="req-description"`/`id="req-description"` both present; category selector now a `<fieldset>`/`<legend>`/`role="group"`. |
| M | Second empty-state variant missing | Opened `07-requests-no-results.html` | Present, uses the neutral (not brand-tinted) treatment and a "Clear search" action — visually and semantically distinct from `01-requests-empty.html`. |
| M | Redundant inline-opacity drawer dimming | Grepped all HTML for `opacity:` | Zero matches. The dimmed background in `04-create-request.html` is now `aria-hidden="true"` + `pointer-events:none` only; the token-backed `.scrim` does the actual dimming. |
| Minor | 3px/6px values off the spacing scale | Grepped `border-left:` and `.dot` rules | All now `4px` (`spacing.primitive.1`) — no orphaned values. |

**Bonus fix, not claimed in `ui_design_qa.md` but present in the code:** the Send button in `06-request-resolved.html`'s composer is rendered with the `disabled` attribute (empty textarea) — the first place in the entire screen set that actually demonstrates the disabled-button token (`interactive.primaryDisabledBackground`/`.Text`) rather than only defining it in CSS. Worth carrying this pattern into the other composer instances in a future pass, since right now it's the only screen where it's visible.

---

## Remaining Risks

Everything below was correctly left open by the refinement pass — re-confirmed here as still open, not re-litigated as new findings:

1. **No hover-state CSS exists for Request Card, Filter Tab, or Sidebar Nav Item.** Confirmed: `grep ":hover" foundations.css` returns only `.btn-primary`, `.btn-text`, and `.attachment-chip .remove`. This is a real gap for a Figma builder to be aware of — there is currently no token or value to reference for these three components' hover treatment. **Recommend resolving before Figma work starts on interactive states**, since "what does hovering a request card look like" is a question the Figma file will have to answer with or without a token backing it.
2. **Status color palette still diverges from the brief's literal "green/amber/red" instruction.** This is unchanged from the original audit and is not a code defect — it's a product decision (`design_tokens.json` v1.1 `revisionNotes`) that has not been confirmed with whoever owns the brief. **This should be resolved before Figma styles are finalized**, since reverting it later means re-touching every status-dependent component.
3. **No Input error/validation state exists anywhere** — not in tokens, not in CSS, not demonstrated on any screen. A Figma builder will need to either invent one (against the "no new visual direction" instruction that governed this pass) or have one specified first.
4. **Composer drag-and-drop is demonstrated in isolation (`08`) but not live in the default markup of `02`, `03`, `05`, `06`.** A Figma builder rebuilding those screens from the live HTML alone would miss the drag-over variant unless they also open `08`. Worth a note in the handoff, not a blocker.
5. **Category is shown as plain secondary text on the Request Card, not the CategoryChip component used at creation.** Deliberately left inconsistent to avoid a layout change; a Figma builder should decide once, not carry the inconsistency forward by accident.
6. **Rich-text composer controls, sender avatars, grouped-event expand affordance, and icon-library consistency remain unaddressed**, per the original audit and QA pass. None are blockers for a first Figma pass, but none should be assumed "already decided" either.

---

## Token Consistency Verification

- **Typography:** Fully compliant. Only the 7 scale values (`12/14/16/18/24/32/48px`) appear anywhere in `foundations.css`, confirmed by direct grep, not sampling.
- **Color:** No hardcoded hex values appear in `foundations.css` outside the `:root` primitive block itself (verified — zero matches for a hex pattern outside `:root`). The only hex values in the HTML files are `fill="#001EFF"` on the inline logo mark SVG, present identically on every screen — this exactly matches `color.primitive.brand.blue.500`, so it's value-consistent with the token even though it isn't a CSS variable reference (logo assets are conventionally exempt from the token system, per the brief's own asset-file handoff — not a violation).
- **Spacing/Radius:** All `border-left` and dot-size values resolve to `4px` (`spacing.primitive.1`); all radii trace to `radius.semantic.*` or `radius.primitive.*`. No new values introduced during the refinement pass beyond what was already flagged and fixed.
- **Elevation:** Unchanged from the original build — `elevation.none` on cards, `elevation.overlay` on the drawer only. Still correct.

## Component Consistency Verification

- **Status Badge:** All four employee-facing states (`with-hr`, `waiting`, `resolved`, `closed`) render consistently across every screen that uses them, with matching color/text/dot tokens in every instance — no stray "in-progress"/"open" labels leaked through anywhere.
- **Progress Tracker:** Now genuinely state-aware (see table above) rather than a static 3-dot decoration repeated regardless of status — this was the most structurally significant fix in the whole pass.
- **Request Card / Filter Tab / Category Chip:** Uniformly `<button>`-based across all live screens. The one exception (`04-create-request.html`'s dimmed background list, still `<div>`/`<span>`) is correct as-is: that content sits inside an `aria-hidden="true"`, `pointer-events:none` container — it's inert backdrop, not a reachable interactive surface, so it's exempt from the semantic-element requirement rather than an oversight.
- **Composer:** Consistent structure (textarea + footer with attach/send) across `02, 03, 05, 06`; the new drag-over state is defined once in `foundations.css` and shared, not duplicated per screen.

## Accessibility Verification

- **Keyboard access:** Every interactive control on every live, reachable screen is now a native `<button>`, `<input>`, `<textarea>`, or `<a>` — no remaining `<div>`/`<span>` masquerading as a control outside the one documented, correctly-inert exception above.
- **Focus visibility:** The global `:focus-visible` ring (`2px solid` brand blue, `2px` offset) now applies to every interactive element without exception, inputs included.
- **Accessible names:** The attachment remove control and the drawer close button both have explicit `aria-label`s. Form fields in the Create Request drawer have real `for`/`id` pairs. The category-chip group and filter-tab group both carry `role="group"`/`aria-label`.
- **Non-text content:** Decorative SVG icons still lack a blanket `aria-hidden="true"` sweep — this was correctly out of scope for this pass (not in the QA's Critical/Medium list) but is worth a cheap follow-up pass, since it's mechanical and low-risk.
- **HTML validity:** All 8 files parse cleanly under Python's `html.parser` with no exceptions — no malformed markup was introduced while converting elements to buttons.

## Final Readiness Verdict for Figma Recreation

**Ready to proceed to Figma, with three items to settle first, not during.**

The token system, component structure, and accessibility baseline are now consistent enough that a UI designer could rebuild every screen in Figma using Figma Variables bound 1:1 to `design_tokens.json` and get a faithful, correct result — the Critical-severity structural problems (the progress tracker lying about state, uncontrollable/inaccessible core interactions, a missing required screen) are genuinely fixed, not just documented as fixed.

Before that Figma pass starts, resolve — not defer further — the three items in Remaining Risks #1–3 (hover-state token, the green/amber/red sign-off, and a decision on whether an Input error state is in scope). All three are cheap to decide now and expensive to retrofit once fifty Figma component instances already assume an answer. Everything else in Remaining Risks can legitimately travel into the Figma phase as open, known, and tracked — not silently absent.
