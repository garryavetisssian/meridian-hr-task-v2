# Meridian HR — Design Handoff

**Prepared by:** Product Designer (candidate submission)
**Format:** Working prototype + written research, produced with an AI-assisted workflow
**Scope:** Two parts — (1) the Employee Requests experience, redesigned from an existing MVP, and (2) a net-new landing page for the product

This README is the entry point for reviewing the submission. It explains what was built, why, how AI was used versus where human judgment overrode it, and how to actually click through the work.

---

## 1. Project Overview

Meridian HR is a multi-tenant HR outsourcing platform: small HR consulting firms run all of their client companies from one login, and each client company gets its own branded, self-service portal for their employees. This submission covers two deliverables against that product:

- **Part 1 — Employee Requests experience.** A redesign of an existing MVP screen (the employee-facing view of an HR case/ticket), starting from real flaws identified in the current build, not a blank page.
- **Part 2 — Landing page.** A new, single-page marketing site aimed at the actual buyer — the HR outsourcing firm's owner/ops lead — built from original CRO research and positioning work, not a template.

Both parts share one design system, derived from the brand assets and constraints in `brief.pdf`.

---

## 2. Challenge & Goals

The brief frames this less as "design a screen" and more as "show how you work" — it says plainly that it's testing process and judgment with AI in the loop, not raw pixel output. Two different problems sit underneath the two parts:

**Part 1's problem is structural, not decorative.** The existing MVP screenshot the brief provides shows an employee-facing view that was actually built for an HR agent — including live status and priority controls that, per the brief's own stated permission model, should never be editable by the requester. The goal wasn't "make it prettier," it was "find out what's actually wrong first, then fix the right things."

**Part 2's problem is a blank page with real constraints.** No section list, no copy, and no structure were provided — the brief is explicit that working out what the page needs to say, in what order, and why, is itself the task. The goal was a page that argues a specific case to a specific buyer (a firm running HR on spreadsheets and email), not a generic SaaS template with the logo swapped in.

Both parts share the same hard constraints: one brand system (fixed colors, one typeface — Outfit, one button style, large radii, flat surfaces, no dark sidebar panel), everything bound to a token file rather than hand-typed values, and an explicit instruction that the result should not read as AI-generated — the brief names "generic hero, three identical feature cards, spacing that's technically consistent but has no rhythm" as the specific failure mode to avoid.

---

## 3. Design Process

The work ran as a **staged pipeline**, not one long generation: research and reasoning were written to disk as standalone markdown files, reviewed before the next stage consumed them, and only then did visual/code execution begin. Roughly:

1. **Audit** — read the brief and the existing MVP screenshots; produce a heuristic/structural audit before touching any UI (`02_research/research_ux_audit.md`).
2. **Research & positioning** — for Part 1, translate the audit into design principles (`02_research/product_design_direction.md`); for Part 2, do CRO/positioning research from scratch, sourced (`02_research/research_landing_cro.md`), then bridge that into landing-page structure (`02_research/part2_landing_design_direction.md`).
3. **System foundation** — extract a token architecture (color, type, spacing, radius, elevation, component) from the brand assets and brief constraints (`03_tokens/design_tokens.json`), then define component-level architecture on top of it (`05_design_system/`).
4. **Build** — static HTML/CSS screens for Part 1 (`06_ui_design/`) and the landing page (`08_landing_page/`), built directly against the token file, no invented values.
5. **QA passes** — multiple review passes against the built work, logged rather than silently fixed (`07_review/`), including a dedicated accessibility and token-consistency check before calling either part done.

Each stage's output was read in full before the next stage started, specifically so a shallow or wrong finding early on couldn't silently propagate three stages downstream into a screen or a piece of copy that quietly assumed something false.

---

## 4. AI-Assisted Workflow

AI was used throughout, as an acceleration and drafting tool — not as the designer of record. Concretely, it did:

- First-pass heuristic auditing of the existing MVP against the brief's stated rules and general UX/RBAC principles.
- Competitive research synthesis (Zendesk, Intercom, Jira Service Management, PeopleForce) drawn from live search and general product knowledge of those tools' requester-side conventions.
- Drafting the token architecture, component inventories, landing page copy, and the HTML/CSS implementation itself.
- Running consistency checks (grep-based audits for unauthorized font sizes, hex values, or spacing) across the built files.

What it did **not** do on its own: decide what was actually wrong with the MVP, decide the landing page's argument and structure, or decide which visual defaults to override. Every one of those was a judgment call made and verified by a human, using the AI's draft as a starting point — Section 5 gives specific, named examples rather than a general claim.

One limitation worth stating plainly, per the process writeup: the competitive-benchmark research (`research_landing_cro.md` §5) is drawn from live search and general knowledge of those products' current UX, not from fresh screenshots taken during this session. It's flagged there rather than presented as verified.

---

## 5. Human Decisions & Corrections

Three concrete places where a human judgment call changed or overrode what an unconstrained AI pass would have produced:

**The role-boundary bug (Part 1's headline finding).** The MVP screenshot shows two live, editable dropdowns — status and priority — in the employee's case view. The brief itself states triage and status changes belong exclusively to HR. Catching this wasn't a styling note; it's a permissions error that, shipped as-is, would let an employee close or re-prioritize their own ticket. This became the top-priority fix and the reason the token system has a dedicated `actionRequired` semantic token — a way to tell the employee "HR needs something from you" without handing them a control that changes ticket state.

**Bento grid over the three-card default.** Left unprompted, a feature-section generation defaults to three symmetric cards with matching icons — the brief names this exact pattern as a generated-page tell. This was ruled out *before* generation, during research: sourced findings on B2B SaaS feature-section scanability became a constraint the layout was built against, so the feature that maps to the buyer's highest-stakes pain (white-labeled client portals) gets the large tile, and the rest are visibly secondary — not a uniform grid with the copy changed.

**Accessibility math on the brand's own status colors.** The brief hands over amber (`#F59E0B`) and emerald (`#10B981`) as status colors with no contrast guidance. Computed WCAG contrast showed both fail AA as text on white (2.15:1 and 2.54:1). Rather than use them on faith, darker `-700` variants were derived and verified (5.02:1 and 5.49:1, both passing), and both weights now exist in `design_tokens.json` explicitly annotated by use — the 500-weight for dots/tints only, the 700-weight for text.

**The landing nav overflow (Part 2, post-build QA).** A later mobile-responsiveness pass found the landing nav overflowing at narrow widths, root-caused to a CTA button that could neither shrink nor wrap inside a non-wrapping flex row. The fix chosen was structural — move the CTA into the mobile menu rather than fight unverifiable shrink math — and the same audit pattern (fixed-width children with no mobile fallback) was checked for, and fixed, in two other places on the page before calling it resolved.

---

## 6. Part 1 — Employee Requests Experience

**Location:** `06_ui_design/` — open `index.html` in a browser; it links to all 8 screens.

A static, click-through prototype of the request lifecycle from the employee's point of view, built to replace the flawed MVP rather than restyle it:

| Screen | What it shows |
|---|---|
| `01-requests-empty.html` | Empty state — no requests yet |
| `02-requests-list.html` | Request list, including a "With HR" state |
| `03-request-detail-waiting.html` | Detail view — HR is waiting on the employee ("action required" callout) |
| `04-create-request.html` | New request creation flow |
| `05-request-closed.html` | Closed request, read-only |
| `06-request-resolved.html` | Resolved request |
| `07-requests-no-results.html` | Empty filter/search state |
| `08-composer-drag-state.html` | Message composer, drag-and-drop attachment state |

Key redesign decisions: status and priority are **read-only** for the employee (the corrected role boundary from Section 5); the conversation timeline separates human messages from system/status events instead of showing both as one undifferentiated log; and the input area has real affordances (attachment chips, drag state) instead of a bare placeholder. `app.js` wires up the interactive parts of the prototype (tab switching, request selection, the composer) on top of the static markup.

`06_ui_design/foundations.css` is the single source of visual truth for this part — every color, radius, spacing, and type value in the 8 screens resolves back to `design_tokens.json` through it.

---

## 7. Part 2 — Landing Page Experience

**Location:** `08_landing_page/` — open `index.html` directly, or serve the folder locally.

A single desktop landing page, built from the CRO research and copy in `02_research/research_landing_cro.md` rather than a generic template. Structure: nav → hero → pain-point comparison → bento-style feature breakdown → a live product showcase (a miniature, functioning version of the actual Part 1 app-shell — same components, same classes, not an illustration) → trust/compliance section → final CTA → footer.

The product showcase is the most deliberate piece of storytelling on the page: it reuses the same request card, status badge, progress tracker, and message components from `foundations.css`, and its three tabs (Requests / Conversation / Resolved) walk one request from "waiting on the employee" through its full conversation thread, plus a second, already-resolved request — showing the product mid-flight and completed, rather than one static state repeated three ways.

`landing.css` and `landing.js` are scoped entirely to this page; `06_ui_design/foundations.css` is read from but never modified, so nothing here can drift Part 1. A later pass added mobile responsiveness (nav collapse, showcase reflow, overflow fixes) on top of the original desktop-only scope named in the brief.

---

## 8. Design System

**Token file:** `03_tokens/design_tokens.json` — the single source of truth for both parts, structured as `meta → color → typography → radius → spacing → elevation → component → breakpoint`, with primitive values feeding semantic aliases feeding component-level tokens (e.g. `component.button.primary` resolves through semantic and primitive layers, not a hardcoded hex).

**Design reference, not a build dependency:** shadcn/ui's component set and CSS-variable theming *approach* — not its code — informed how this system is shaped, because its interaction set (dropdown, select, dialog, tabs) matches what these screens need and its token-driven theming model was a useful reference for structuring token → component relationships. The implementation itself is hand-written CSS with its own naming (`foundations.css`, `landing.css`); there's no Tailwind, no Radix, and none of shadcn's own token names anywhere in this repository, and every value in `design_tokens.json` would need remapping to actually compile against shadcn's theme layer. Not required by the brief either way, which names it only as one acceptable starting point among others (Untitled UI).

**Where the brand overrides shadcn's defaults**, enforced at the token level rather than by convention:

| shadcn default | Meridian override |
|---|---|
| System font stack | Outfit, single typeface throughout |
| ~8px card radius | 24px card radius |
| Mixed button shapes per variant | One full-pill button style, system-wide |
| Soft default card shadows | Flat cards; shadow reserved for dropdowns/modals only |
| Dark/neutral sidebar panel | No panel — sidebar's background token is a literal reference to the page canvas token, not an independent value |

That last row is the one worth calling out specifically: the brief's "no dark sidebar" rule is enforced structurally (the sidebar has no color value of its own to diverge with), not just as a note someone could ignore later. The single-CTA-button rule is enforced the same way — there is exactly one primary button token in the system.

**Component documentation:** `05_design_system/component_architecture.md` (Part 1 components) and `05_design_system/landing_page_architecture.md` (Part 2 components) — both written before their respective builds, so the build could be checked against a spec rather than the spec being reverse-engineered after the fact.

---

## 9. QA & Validation

Every build phase was followed by a written review, not a silent pass — see `07_review/`:

- `ui_design_qa.md` — token/consistency audit of the 8 static screens (unauthorized font sizes, spacing, color values).
- `prototype_qa.md` — functional QA of the interactive layer (`app.js`); flagged and fixed a broken "New request" submit flow before calling it review-ready.
- `landing_page_qa.md` — multiple passes on the landing page, including a "does this look generated" storytelling pass and a mobile-responsiveness audit.
- `final_validation.md` — a closing readiness check across token consistency, component consistency, and accessibility before treating Part 1 as done.

Honestly stated open item: several QA passes note that final visual verification happened by reading code and computed styles, not by loading every state in a live browser at every viewport. Where that gap exists, it's logged in the relevant QA file rather than implied to be covered.

---

## 10. How to Review

No build step, no dependencies, no server required for the base case:

1. **Part 1:** open `06_ui_design/index.html` in a browser. It links to all 8 screens; `app.js` powers the interactive parts (switching requests, opening the composer, drag-and-drop).
2. **Part 2:** open `08_landing_page/index.html` in a browser. The product showcase tabs and hero are interactive via `landing.js`.
3. **Design system:** `03_tokens/design_tokens.json` is plain JSON — readable directly, or diffable against any color/spacing value seen on screen.
4. **Reasoning trail, in order:** `brief.pdf` → `02_research/` → `03_tokens/` + `05_design_system/` → `06_ui_design/` / `08_landing_page/` → `07_review/` → `process_writeup.md`. Each stage cites the one before it, so a specific design decision can be traced back to a specific finding rather than taken on faith.

If serving locally is preferred over `file://`, any static server works — e.g. `python3 -m http.server` from the relevant folder.

---

## 11. Tools Used

- **Claude (Anthropic)** — research synthesis, drafting of tokens/copy/components, HTML/CSS/JS implementation, and QA pass execution, directed and reviewed at each stage by the designer.
- **Live web search** — sourcing for the CRO/positioning research and the competitive benchmark section.
- **Plain HTML/CSS/JS** — no framework, build tool, or component library dependency for either prototype; both run by opening the file directly.
- **WCAG contrast calculation** — used to verify the brand's status colors before committing them to the token file, rather than accepting brief-supplied hex values on faith.

---

## 12. Final Reflection

The strongest result of this process wasn't a specific pixel decision — it was catching the role-boundary bug in Part 1 before any redesign work started on top of it, and having the research and token files exist as inspectable artifacts that later decisions could actually be checked against, rather than trusted from memory. That's the honest case for the AI-assisted workflow here: it removed the grunt work of drafting and cross-referencing, and made it cheap to gate each stage on a human read before the next one built on it — but every consequential call (what's actually broken, what the page should argue, whether a color passes contrast, whether a mobile fix is structurally sound) was made and verified by a person, not accepted from a first pass.

The clearest limitation, stated plainly rather than smoothed over: competitive research was done from general knowledge and live search rather than fresh screenshots of competitors' current interfaces, and final cross-browser/cross-viewport verification relied more on reading code than on exhaustively loading every state live. Both are named in `07_review/` and `process_writeup.md` rather than left implicit — the same standard this submission is asking to be judged by.
