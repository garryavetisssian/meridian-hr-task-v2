# Prototype QA Review — Meridian HR Requests (Working Prototype)

**Reviewer role:** Senior Product Designer + Frontend QA
**Scope reviewed:** `06_ui_design/index.html`, `06_ui_design/app.js`, `06_ui_design/foundations.css` only, as instructed.
**Method:** Every finding below was traced through the actual event-handling and routing code (not inferred from behavior descriptions) and confirmed with targeted greps — DOM structure, event bubbling paths, and CSS token usage were checked directly, not assumed. `node --check app.js` and an HTML parse pass were also run.

---

## Passed Checks

- **Single entry point.** `index.html` correctly loads `foundations.css` and `app.js`; nothing else needs to be opened to review the product.
- **All 8 required states are reachable and route correctly**, confirmed by tracing `render()`'s branching logic against the `ROUTES` table: Requests list, Empty state, Waiting detail (`r1`), Create request, Resolved detail (`r4`), Closed detail (`r5`), No-results state, Composer drag-state demo.
- **Clicking a request card opens the correct detail view.** Cards use `data-nav`, handled by the top-level delegated click listener, unaffected by the bug described below (that listener path is intact for everything *outside* the create-request drawer).
- **Status demonstration works correctly.** The "cycle states" toolbar mutates the request's status and triggers a full re-render; Status Badge, Progress Tracker, and the Action-Required Callout all stay in sync with each other (traced through `preview-status` → `render()` → `requestDetail()`).
- **Replying to an *existing* request works.** The reply composer is a real `<form>` with a `submit` listener attached via delegation; it is not nested inside the drawer's broken propagation boundary (see Critical #1) and correctly appends the message, flips `waiting`/`closed` back to `with-hr`, and re-renders.
- **Real drag-and-drop is wired**, not just simulated — `dragover`/`dragenter`/`dragleave`/`drop` listeners are attached directly to composer elements (not through the delegated click system), so an actual OS file drag onto either the reply composer or the create-flow dropzone will correctly toggle `.drag-over` and, in the create flow, add the file to the pending-attachments list.
- **No unescaped user input.** Title, description, and reply text are all interpolated through `escapeHtml()` before being written via `innerHTML` — traced every `.value` read to its corresponding render call.
- **Token discipline holds in the new code.** The prototype-only chrome added in `index.html` (`.proto-nav`, `.proto-status-toolbar`) uses only `var(--...)` references and `12px` — the one authorized caption size — for every color and font-size; confirmed zero raw hex values and only compliant font-sizes in the new `<style>` block.
- **No syntax errors, no malformed HTML.** `node --check app.js` passes; all 9 files in the directory parse cleanly.
- **Back/forward works for route-level navigation** — hash-based routing means every `navigate()` call (opening a request, opening the create flow, submitting) creates a real history entry.

---

## Problems Found

### Critical

**1. The Create Request flow cannot actually be submitted — a genuine dead end.**
`createDrawer()` renders `.drawer` with `onclick="event.stopPropagation()"` (intended to stop clicks on empty drawer space from bubbling up and triggering the scrim's close-on-outside-click behavior). But the entire interaction model is built on **event delegation attached to `document`** — every button's actual behavior (Submit, Cancel, ✕, category-chip selection, attachment removal) only fires when the click event bubbles all the way up to `document`. `stopPropagation()` on `.drawer` stops *every* click inside it before it can reach that listener, for *any* target — not just clicks on empty space. Concretely: **clicking "Submit request" does nothing.** Clicking "Cancel," the "✕" close button, a category chip, or an attachment's remove control also does nothing. The only way out of the create-request screen is the browser back button. This directly fails the two explicitly-required checks "Create request flow works" and "New request submission works" — as shipped, neither is true.
*Root cause, precisely:* the close-on-outside-click behavior was implemented with a blanket `stopPropagation()` instead of checking that the click target is the scrim itself.
*Recommended fix:* remove `onclick="event.stopPropagation()"` from `.drawer`; instead, only treat a click as "close via backdrop" when `e.target` is literally the `.scrim` element (e.g. check `e.target === actionEl` before acting on `close-drawer`, or drop `data-action="close-drawer"` from the scrim and give it its own dedicated `e.target === this` check outside the general delegation path). The Cancel/✕ buttons already carry their own `data-action` and need no special-casing once the blanket stop is removed.

### Medium

**2. The drawer's background is not inert — a real accessibility regression from the static prototype.** The static `04-create-request.html` correctly wrapped the dimmed background in `aria-hidden="true"` and `pointer-events:none`. `renderRequestsView(null, { showCreate: true })` in `app.js` drops that entirely — confirmed via grep, zero `aria-hidden`/`pointer-events` occurrences anywhere in `app.js` or `index.html`. A keyboard user tabbing through the page while the drawer is "open" can still reach and activate background request cards, filter tabs, and the "+ New request" button; a screen reader still announces that content as present and interactive. **Fix:** wrap the background `detail-layout` output in the same inert treatment the static file used, only when `opts.showCreate` is true.

**3. Filter-tab clicks duplicate the router's logic and break on non-list routes.** The `filter` action handler re-derives the current request ID with its own copy of the route-parsing logic (`path.split('/')[2]`) instead of reusing `render()`. On the two demo-only routes that share the `/requests/...` prefix pattern but aren't real request IDs — `/requests/empty-demo` and `/requests/no-results-demo` — this duplicated logic doesn't guard against it: clicking a filter tab on the No-Results demo screen silently replaces the screen with the real, populated Requests list, **without updating the URL hash**, leaving the address bar reading `#/requests/no-results-demo` while the actual on-screen content is the live list. Traced and confirmed, not a hypothetical. **Fix:** either route the filter action through `navigate()`/`render()` like everything else (single source of truth for what "the current view" means), or explicitly whitelist which routes the filter handler is allowed to act on.

**4. Filter-tab switches don't participate in the history stack.** Because the `filter` handler mutates `innerHTML` directly instead of calling `navigate()`, switching between "Needs you" and "All" creates no history entry — browser back after a filter switch does not undo the switch, it jumps to whatever the *previous route* was. This is inconsistent with every other interaction in the prototype, all of which are correctly back/forward-safe.

**5. "Attach files" (reply composer) and "browse" (create drawer) are decorative — no click-driven way to add an attachment.** Neither element has a `data-action`, an `<input type="file">`, or any handler. The *only* way to add an attachment anywhere in the working prototype is a real OS drag-and-drop onto a dropzone — there is no fallback for a reviewer on a machine without a convenient file to drag, or simply expecting the visibly-labeled "browse" text to be clickable, which it is not.

### Low

**6. Dead code: `ICON.drop` is defined but never used.** The live composer's `.drag-over` state relies only on the border/background color change (correctly matching the token system); the "Drop to attach" hint icon+text pairing exists in the standalone `08-composer-drag-state.html` reference file but was never wired into the actual SPA composer, so the constant referencing that icon has no call site.
**7. `padding-top: 44px` (index.html, offsetting content below the fixed prototype nav) isn't one of the named `--space-*` tokens** — the nearest are 40px and 48px. Minor and in the same "layout-only, not a design token" category already accepted for the 240px sidebar / 380px list-pane / 480px drawer widths in the prior validation pass, but worth naming since this QA was explicitly asked to check for spacing drift.

---

## Product Readiness Verdict

**Not ready to show as-is.** Everything *except* the create-request flow holds up well — the core "follow a request, see its status change, reply to HR" loop is genuinely solid, back/forward works for it, and the token/accessibility discipline carried over cleanly from the static screens into the new interactive layer. But Critical #1 sits exactly on the flow a portfolio reviewer is most likely to actually click through end-to-end: "+ New request" → fill it out → Submit. As shipped, that ends in a silently-dead button, which reads far worse in a live walkthrough than a screen that was never built at all.

**Recommended before this goes in front of anyone:** fix Critical #1 (the `stopPropagation()` scope) — it's a one-line-cause, contained fix, not a redesign. Medium #2 (inert background) is the next priority since it's a real, demonstrable accessibility regression, not a nice-to-have. Medium #3/#4 and Low #6/#7 can reasonably wait; #5 (attach-button/browse being decorative) is worth a one-line disclosure to reviewers ("attachments work via drag-and-drop in this prototype") if it isn't fixed before a demo.
