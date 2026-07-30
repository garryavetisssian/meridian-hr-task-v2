# UI Design QA Review — Meridian HR Requests (Employee Role)

**Reviewer role:** Senior Product Designer, QA pass
**Scope reviewed:** `02_research/product_design_direction.md`, `03_tokens/design_tokens.json` (v1.1.0), `05_design_system/component_architecture.md`, and every file in `06_ui_design/`.
**Status:** Refinement pass complete. This document now records which findings were fixed, and which were deliberately left open because they fell outside the refinement instructions' explicit scope (no redesign, no new visual direction, no layout changes). Nothing below was silently dropped — every original finding is still listed with its outcome.

---

## Critical Issues — all fixed

**1. Unauthorized text sizes — FIXED.** Every hardcoded font-size in `foundations.css` (13px ×~12 sites, 15px, 11px ×2, and one previously-unflagged 10px on the sidebar logo tag found during the final sweep) has been replaced with one of the seven authorized values (12/14/16/18/24/32/48). Verified by grepping every `font-size:` declaration in the file post-fix — only those seven values remain.

**2. Progress Tracker didn't distinguish Waiting from With HR — FIXED.** The tracker now renders a fourth, conditional step for "Waiting for you" (`03-request-detail-waiting.html`, current step shown blue, matching the Status Badge and Action-Required Callout). Screens where status ≠ Waiting (`02`, `05`, `06`) correctly omit that step rather than showing a generic always-3-step tracker.

**3. Core interactive elements had no keyboard/screen-reader access — FIXED.** `Request Card`, `Filter Tab`, and `Category Chip` are now real `<button type="button">` elements with `aria-pressed`/`aria-current` where applicable, styled with a reset that preserves the exact prior visual result (no layout change). All are now natively keyboard-focusable and receive the standard focus ring.

**4. Focus ring suppressed on text inputs — FIXED.** `.input:focus { outline: none; ... }` had the `outline: none` line removed. Inputs now receive the global `:focus-visible` ring like every other interactive element; the border-color shift remains as an additional, non-exclusive cue.

**5. Resolved detail state never built — FIXED.** New screen `06-request-resolved.html` includes the request header, 3-step tracker (Resolved as current step), full conversation, and the `.resolved-prompt` component ("Did this answer your question?") that `product_design_direction.md` §3 specifically required and that did not exist anywhere before this pass.

**6. Attachment-chip remove control was inaccessible — FIXED.** The `✕` control is now a real `<button aria-label="Remove [filename]">`, keyboard-focusable with a proper accessible name, in `04-create-request.html`.

---

## Medium Issues — mixed

- **Reply composer had no drag-and-drop visual state — FIXED.** `.composer.drag-over` added to `foundations.css` (reuses the existing focus-color and blue-50 tokens, no new colors), and demonstrated in the new `08-composer-drag-state.html` alongside the default state for comparison.
- **No `for`/`id` association on Create Request form fields — FIXED.** `Title` and `Describe your request` labels are now programmatically linked via `for`/`id`; the category selector is now a `<fieldset>`/`<legend>`/`role="group"` instead of an unassociated `<span>`.
- **Second Empty State variant (no results for filter) never built — FIXED.** New screen `07-requests-no-results.html`, using the neutral (not brand-tinted) empty-state treatment and a "Clear search" action, distinct from `01-requests-empty.html`'s inviting/CTA-forward variant.
- **Redundant inline-opacity dimming behind the Create Request drawer — FIXED.** The `style="opacity:.4"` override was removed; the background content is now inert via `aria-hidden="true"` + `pointer-events:none` only, and the token-backed `.scrim` overlay does the actual dimming, as originally intended.
- **Hover states for Request Card / Filter Tab / Sidebar Nav Item — NOT ADDRESSED this pass.** Fixing this properly requires a new `background.surfaceHover` token, which `component_architecture.md` itself flagged as not yet existing. Adding a new token is outside this refinement's scope ("do not create new visual directions" / fix existing violations, don't introduce new ones). Recommend a follow-up token-architecture pass specifically for this.
- **No rich-text controls in the composer — NOT ADDRESSED.** Out of scope: this refinement pass fixes token/accessibility/state violations, not feature gaps in the composer's editing capability. Still owed if the product decides to keep this from the original audit's recommendation.
- **Category shown as plain text in Request Card instead of reusing the CategoryChip component — NOT ADDRESSED.** Fixing this would visually change the Request Card's layout (adding a chip changes row height/wrapping), which the refinement instructions explicitly excluded ("do not change the overall layout or style").
- **No Input error/validation state — NOT ADDRESSED.** This is a missing component variant, not a "violation to fix" — building it is a design task (new visual state) rather than a correction of an existing one, so it's out of this pass's scope.
- **Status colors diverge from the brief's literal "green/amber/red" instruction — NOT ADDRESSED, and shouldn't be "fixed" via this pass.** This is a product/brief decision requiring stakeholder sign-off, not a code defect. Restated here so it isn't lost.
- **Default selection in the Requests List doesn't match sort order — NOT ADDRESSED.** Undecided product behavior, not a token or accessibility violation — no code change made pending a decision.

---

## Minor / Polish Issues — mixed

- **3px/6px values not on the spacing scale — FIXED.** `border-left` accents and the status-badge dot now use `4px` (the nearest authorized step) throughout.
- **Icon set inconsistency, missing avatars, no chevron on grouped system events, breadcrumb visual grouping, untokenized layout widths — NOT ADDRESSED.** All of these are visual-language or layout decisions explicitly out of bounds for this pass ("keep existing visual language," "do not change layout or style," "do not create new visual directions"). Left as-is, listed here so they aren't lost for a future visual-refinement pass.

---

## Final Consistency Check (this pass)

- `grep -oE "font-size:\s*[0-9]+px" foundations.css | sort -u` → `12px 14px 16px 18px 24px 32px 48px` only. No unauthorized type sizes remain anywhere in the stylesheet.
- All `border-left` / dot-size declarations now resolve to `4px` (`spacing.primitive.1`), no orphaned 3px/6px values.
- No `opacity:` inline styles remain in any HTML file (confirmed via grep across `06_ui_design/*.html`).
- All 8 HTML files (`01`–`08`) parse cleanly under Python's `html.parser` with no exceptions raised — confirms no malformed markup was introduced while converting `<div>`/`<span>` elements to `<button>`.
- Every color, radius, and spacing value touched during this pass draws from an existing token in `design_tokens.json` — no new hex, px, or line-height value was introduced anywhere in `foundations.css`.
