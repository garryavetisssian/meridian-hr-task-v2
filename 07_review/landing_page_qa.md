# Landing Page QA Review — Meridian HR (Part 2)

**Reviewer role:** Senior Product Designer + Frontend QA
**Scope reviewed:** `08_landing_page/index.html`, `08_landing_page/landing.css`, `08_landing_page/landing.js` only.
**Method:** Every finding below is from an actual grep/parse/trace pass against the real files — file existence checks, HTML parse validation, JS syntax check, a full font-size audit, an anchor-link integrity check (every `href="#id"` matched against an actual `id=` in the document), and a manual read of the CSS against `03_tokens/design_tokens.json`. Not a general impressions pass.

---

## Passed Checks

- **All three referenced files exist and load correctly**: `../06_ui_design/foundations.css`, `landing.css`, `landing.js` — confirmed present at the paths `index.html` actually references.
- **HTML parses cleanly** (Python `html.parser`, no exceptions) and **`landing.js` has no syntax errors** (`node --check`).
- **Every in-page anchor link resolves.** All five internal `href="#..."` targets (`#top`, `#solution`, `#trust`, `#final-cta`, `#main-content`) have a matching `id` in the document — no broken in-page navigation.
- **No `<img>` tags at all**, so no missing-alt-text risk from that vector — the logo is inline SVG, and every decorative SVG in the document (6 total: nav brand, nav toggle icon, 3 feature-tile icons, footer brand) correctly carries `aria-hidden="true"`.
- **No raw hex colors anywhere in `landing.css`** — every color is a `var(--...)` reference into the shared token set. No parallel/duplicated design system was created.
- **Heading hierarchy is fundamentally sound**: exactly one `<h1>` (the hero), `<h2>` for every major section (Problem, Solution, Trust, Final CTA), `<h3>` for the three feature tiles nested correctly under the Solution `<h2>`. No level was skipped within the main content outline.
- **Section flow matches `part2_landing_design_direction.md` exactly**: Nav → Hero → Problem → Solution → Trust → Final CTA → Footer, in that order, with no extra sections and none of the explicitly-excluded ones (FAQ, Process, testimonials) added back in.
- **Hero communicates value immediately** — the headline names a specific outcome ("One login. Every client, their own portal.") rather than a category, matching the positioning decided in `research_landing_cro.md` §1.1.
- **CTA hierarchy is clean**: exactly one CTA style (`.btn-primary`, reused verbatim from `foundations.css`, not redefined) appears in exactly three places — nav, hero, final CTA — with no competing secondary button anywhere.
- **The hero's product visual is a legitimate, deliberate reuse of real product tokens, not a violation.** The mock browser preview uses the actual `.status-badge.waiting` / `.status-badge.with-hr` component classes — this *does* pull from `color.semantic.employeeStatus.*`, which `landing_page_architecture.md` §4 otherwise rules out for this page. On inspection this is correct, not a mistake: that constraint exists to stop the landing page from borrowing product-state *colors* for unrelated marketing meaning. Here, the mock browser is explicitly depicting the real product's real UI — using the real status badge is what "product proof, not illustration" (§6 of the same document) actually requires. Flagged here so it reads as a verified, intentional decision rather than something a future reviewer flags as a false positive.
- **No AI-looking generic patterns**: the Solution section is an asymmetric bento grid (not a uniform 3-card layout), the Problem section is a specific named before/after comparison (not generic bullet "benefits"), and the hero visual is a real interface mock, not stock photography or abstract illustration.

---

## Problems Found

### Medium

**1. Four font-sizes fall outside the authorized 7-step scale (12/14/16/18/24/32/48).** This is the same category of token-discipline bug caught and fixed once already in the Part 1 build:
- `.mock-portal__brand` — `13px` (`landing.css` line 72)
- `.landing-footer__brand span` — `15px` (line 127)
- `.landing-footer__tagline` — `13px` (line 128)
- `.landing-footer__column a` — `13px` (line 132)

*Recommended fix:* `13px → 12px` (caption) for the three small/secondary instances; `15px → 14px` (bodyMedium) for the footer wordmark.

**2. Anchor navigation scrolls section headings under the sticky nav.** `.landing-nav` is `position: sticky`, but no target section (`#solution`, `#trust`, `#final-cta`) has `scroll-margin-top` set. Clicking "Product," "Security," or any footer link that jumps to an anchor will land with the section's heading partially hidden behind the nav bar — confirmed by inspecting the CSS, not assumed. *Recommended fix:* add `scroll-margin-top` (roughly the nav's rendered height) to `.landing-section`, `.hero`, and `.final-cta`.

**3. "Log In" is unreachable on mobile.** `.landing-nav__links-inline` (which wraps the Log In link) is hidden entirely at the 860px breakpoint via `.landing-nav__actions .landing-nav__links-inline { display: none; }`, and — unlike "Product"/"Security" — it was never added to the collapsible `#landing-nav-links` menu that opens on mobile. Below 860px there is currently no way to reach Log In at all. *Recommended fix:* move the Log In link inside `#landing-nav-links` so it appears in the mobile menu alongside Product/Security.

### Low

- **Footer headings use `<h4>` with no `<h3>` in that landmark.** `<footer>` is its own landmark region, not nested under any section's `<h2>`, so this isn't a hard violation — but it's worth a conscious note rather than an accidental one, consistent with how the same pattern was treated in Part 1's `component_architecture.md`.
- **Log In, About, Contact, Privacy, and Terms all point to `href="#"`.** Expected and acceptable — none of those destinations (an auth flow, a legal/about page) are in this task's scope — but worth stating explicitly as a known placeholder rather than leaving it to look like an oversight.

---

## Final Readiness Assessment (original pass)

**Structurally and visually ready; two small, mechanical fixes stand between this and "ship it."** The information architecture, section flow, copy, and token discipline are fundamentally sound — nothing here requires a design rethink. The two Medium findings (off-scale font-sizes, missing scroll-margin-top) are both quick, contained CSS fixes with no ripple effect elsewhere, and the mobile Log In gap is a one-line markup move. None of the three should block calling this page functionally complete, but none should be waved through silently either — all three are real, confirmed, and worth a short follow-up pass before this is presented as finished.

---

## Refinement Pass — Update

### Improvements Made

- **Fixed the actual scrolling root cause.** `08_landing_page/index.html` links `../06_ui_design/foundations.css`, which sets `body { overflow: hidden; height: 100%; }` for the *product* app-shell's contained-scroll pattern (fixed sidebar, only inner panes scroll). The landing page has no sidebar and was silently inheriting that rule anyway — the page could not scroll at all before this fix. `landing.css` now explicitly overrides it (`body { overflow: visible; height: auto; min-height: 100vh; }`), confirmed by direct grep against the shipped file.
- **All three previously-logged Medium/Low findings from the original pass are resolved:**
  1. The four off-scale font-sizes (13px ×3, 15px ×1) are now 12px/14px — reverified, only the seven authorized values remain anywhere in `landing.css`.
  2. `scroll-margin-top` is now set on `.hero`, `.landing-section`, and `.final-cta` — anchor navigation no longer lands with a heading hidden behind the sticky nav.
  3. "Log In" now lives inside `#landing-nav-links`, so it's reachable in the mobile menu — the separate, mobile-hidden `.landing-nav__links-inline` wrapper was removed entirely rather than patched around.
- **New Product Showcase section** (`#product`, between Solution and Trust, matching the requested Hero → Problem → Solution → Product → Trust → CTA flow). Three tabs — Requests, Conversation, Resolution — each reusing real component classes verbatim from `foundations.css` (`.request-card`, `.status-badge`, `.message-bubble`, `.conversation-feed`, `.system-event-group`, `.progress-tracker`, `.resolved-prompt`), not lookalike or invented components. Content mirrors the actual seeded data in the Part 1 prototype (`06_ui_design/app.js`'s `r1` benefits thread), so a reviewer who's seen both isn't shown two different fictional products.
- **Hero visual replaced.** The previous abstract "two portal name bars" mock is now a cropped `.detail-header` + `.status-badge` + `.message-bubble` composition — the same markup pattern rendered live in `06_ui_design/03-request-detail-waiting.html`, not a new illustration.
- **Subtle scroll-reveal added** (`.reveal`/`.is-visible`, IntersectionObserver-driven, single-fire per element) on the four major sections below the fold, respecting `prefers-reduced-motion` in both CSS and JS, with a `<noscript>` fallback forcing full visibility if JavaScript doesn't run at all — see Remaining Issues for why that fallback exists.
- **Feature tiles gained a hover state** (subtle lift + `elevation.overlay` shadow, both already-existing tokens) — previously deliberately static; now tastefully interactive without inventing a new shadow value.
- **Tab interaction is keyboard-accessible**: arrow-key navigation between the three showcase tabs, correct `role="tablist"`/`aria-selected`/`tabindex` roving pattern, not just click-only.

### Remaining Issues

- **Self-caught during this pass, then fixed immediately:** the reveal-animation elements would have stayed permanently invisible (`opacity: 0`) if JavaScript failed to load, since nothing but the JS observer ever adds `.is-visible`. A `<noscript>` override was added before this was left as an open finding — noted here for the record rather than silently folded into "passed checks," since it was a real gap this same pass introduced and then closed.
- **Unchanged from the original pass, still low-severity and still acceptable:** footer `<h4>` with no `<h3>` in that landmark; `href="#"` placeholders on Log In/About/Contact/Privacy/Terms (destinations genuinely out of this task's scope).
- **Not yet verified in an actual browser** — every check in both passes is static (grep, parse, syntax-check, manual trace). Nothing here substitutes for opening the page and clicking through the mobile menu, the showcase tabs, and the reveal animation directly.

### Final Visual Quality Assessment

The page now argues for itself with the product, not around it — the hero and the showcase section are both literally the same markup and classes as the Part 1 prototype, not a marketing team's impression of what the product might look like. That's the difference between "illustrated SaaS page" and "this is the actual platform," and it's the thing this refinement pass was actually for. Structurally the page was already sound; what it was missing was proof, motion restraint, and a functioning scroll — all three are addressed now without introducing a second visual language anywhere in the process.

---

## Humanization Pass — Update

### Final Humanization Changes

- **More real product surface area, not just more product presence.** The Requests showcase panel gained a decorative (intentionally non-interactive) list-toolbar — search field + filter tabs, matching the real product's `.list-toolbar` pattern — so it reads as a genuine list view rather than three cards floating in space. The Resolution panel gained a mini `.detail-header` (title + Resolved badge) and a real `.attachments-summary`, giving that tab an actual identity ("Updated my bank details") instead of a generic, unlabeled resolved-state diagram.
- **Realistic attachment workflow added**, reusing real data already established in the Part 1 prototype rather than inventing new placeholder content: the Conversation panel now shows HR sending `2026-benefits-guide.pdf` (the same file from `06_ui_design/app.js`'s `r1` seed data), and the Resolution panel shows `voided-check.pdf` (from `r4`'s seed data) — a visitor who's seen both the landing page and the Part 1 prototype sees the same product, the same files, the same people, not two different fictional demos.
- **Micro-interactions added, each tied to meaning rather than decoration:**
  - Button hover transitions (`.btn-primary`/`.btn-text`) — timing added in `landing.css` only; `foundations.css` was not touched (confirmed via checksum after this pass).
  - A slow, subtle pulse on the "Waiting for you" status dot everywhere it appears on the page — this reinforces the one specific thing that status means (something needs a reply), not a generic loading/attention gimmick.
  - A subtle hover tint on showcase request cards, scoped to `.showcase-panel .request-card` only — the shared `.request-card` component in the actual product still has no hover state defined, unchanged from Part 1 (a previously-logged, deliberately deferred gap — not touched here).
  - A re-triggerable fade-in on the active showcase panel each time a tab is switched, implemented with a remove/reflow/re-add class trick in `landing.js` so it replays on every switch rather than once.
  - All new animation is wrapped in a single `prefers-reduced-motion` block (verified: 2 of 2 new animated rules have a reduced-motion override) alongside the existing scroll-reveal guard from the prior pass.

### Interaction Improvements, Verified

- HTML still parses cleanly and `landing.js` still passes `node --check` after these changes.
- All six internal anchor targets (`#top`, `#solution`, `#product`, `#trust`, `#final-cta`, `#main-content`) still resolve correctly.
- Font-size audit still shows only the seven authorized values — no new off-scale values were introduced while adding the mini detail-header/attachments-summary markup.
- No raw hex colors introduced — every new rule uses existing `var(--...)` tokens (`--bg-surface-selected`, `--neutral-50`, `--border-subtle`, etc.).
- `../06_ui_design/foundations.css` confirmed unmodified (checksum captured post-pass) — every micro-interaction was added as a landing-page-scoped rule in `landing.css`, which only this page ever loads, so nothing here can reach Part 1 regardless.
- The scroll fix from the prior pass (`body { overflow: visible; height: auto; }`) is still intact — this pass didn't reintroduce the app-shell's contained-scroll rule.

### Remaining Issues

- **Not yet verified in an actual browser**, same caveat as the prior pass — every check across both refinement passes has been static (grep, parse, syntax-check, manual trace). The pulse animation, the panel re-trigger, the hover tints, and mobile layout at the 860px breakpoint all need a real visual pass before this is called fully done.
- **Decorative list-toolbar in the Requests panel is intentionally inert** (search field and filter tabs don't do anything if clicked) — a deliberate choice to avoid a second, unexplained interactive layer inside an already-interactive tab panel, but worth flagging explicitly so it isn't mistaken for an oversight if a reviewer clicks it expecting a response.
- Everything logged as Low severity in the original pass (footer `<h4>` without `<h3>`, `href="#"` placeholders on out-of-scope destinations) remains unchanged and still acceptable.

---

## Product Storytelling Pass — Update

### Final Storytelling Improvements

- **Hero is now a workflow moment, not a static crop.** Three `.hero-frame` elements cycle automatically (~3.2s each): HR asks a question ("Waiting for you") → the employee replies → the status flips to "With HR" with a "Reply sent" system event. This isn't decorative motion — it's the exact status-transition logic `06_ui_design/app.js` already runs when a real reply is sent (`if (status === 'waiting') status = 'with-hr'`), so the hero now demonstrates the product's actual behavior rather than illustrating a single frozen moment of it. Under `prefers-reduced-motion`, the interval never starts and frame 1 — the single most informative state — stays static.
- **Product Showcase rebuilt as a miniature app-shell, not three disconnected panels.** It now has a persistent sidebar icon rail (matching the real product's five nav items, Requests marked active), a persistent request list (all three cards, always visible), and a detail pane that changes with the active tab. Switching tabs now does two things together — swaps the detail content *and* moves the `.selected` state to the corresponding request card in the list — so a visitor sees cause and effect (click a tab → a different request highlights → its detail appears) instead of a status appearing from nowhere.
- **A real narrative arc across the three tabs**, all reusing the same request rather than three unrelated examples: **Requests** tab shows the Benefits request selected, with its status badge, a 4-step progress tracker mid-way through "Waiting for you," and the action-required callout explaining what's being asked. **Conversation** tab keeps that same request selected and shows the full thread, including HR's message with the real `2026-benefits-guide.pdf` attachment. **Resolution** tab shifts selection to a different, already-resolved request (bank details) and shows its completed progress tracker, the resolved-prompt, and its own attachment (`voided-check.pdf`) — a visitor sees one request mid-flight and a second one all the way through, which is a more honest, more complete picture of the product than one static state repeated three ways.
- **No new sections, no new design system, no decorative animation added** — every new element (sidebar icons, request cards, progress tracker, action-required callout, attachments summary) is the same component class already defined in `foundations.css`; the only new CSS is layout for the mini app-shell frame and the three motion rules (hero fade, panel fade, status pulse), all wrapped in the existing `prefers-reduced-motion` pattern.

### Final Visual QA

- HTML parses cleanly, `landing.js` passes `node --check`, both reverified after this pass's changes.
- All six anchor targets and both `data-select-card` references resolve correctly against real element IDs in the document — confirmed by direct lookup, not assumed.
- Font-size audit: still exactly the seven authorized values, no drift introduced while building the new markup.
- **`06_ui_design/foundations.css` confirmed byte-for-byte unchanged** — checksum taken before and after this pass matches exactly (`01eb991df98690f8b890be85823250cd`), the strongest available confirmation that Part 1 was never touched across any of these three refinement passes.
- Reduced-motion coverage now spans three animated rules in CSS (status pulse, panel fade, hero-frame fade) and two guard checks in JS (reveal observer, hero sequence interval) — every animation added across all three passes has a static fallback.
- **Still not verified in an actual browser** — this remains true across every pass in this review. The hero cycling, the tab-to-card selection sync, and the mobile layout at 860px all need a real visual pass before final sign-off; nothing in this document should be read as a substitute for that.

### Remaining Issues

- The browser-verification gap above is the one substantive open item across all three passes combined.
- Everything previously logged as Low severity (footer heading level, `href="#"` placeholders) remains unchanged, still acceptable, and still out of this task's scope to resolve.
