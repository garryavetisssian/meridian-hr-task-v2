# Process Writeup — Meridian HR Test Task

This documents the pipeline that actually produced this repository — six sequential agent stages, ending in a working HTML/CSS/JS build for both parts, not a Figma file. An earlier version of this document described a four-stage pipeline ending in Figma; that was the plan at the time it was written, not what shipped. This version was regenerated against the repository as it currently stands, per the discipline this document argues for in its own closing section.

---

## 1. Pipeline Architecture & Workflow

The work ran as a **six-stage sequential pipeline inside a single Claude Code session**, gated between stages rather than fully autonomous. Each stage is a standalone prompt file in `01_agents/`, run in order, with its markdown output read in full before the next stage started:

| Stage | Agent | Reads | Writes |
|---|---|---|---|
| 1 | UX & Heuristic Auditor | `brief.pdf`, MVP screenshots | `02_research/research_ux_audit.md` |
| 2 | B2B CRO & Positioning Strategist | `brief.pdf`, `research_ux_audit.md` | `02_research/research_landing_cro.md` |
| 3 | Design Tokens & System Architect | `brief.pdf`, brand assets | `03_tokens/design_tokens.json` |
| 4 | Process Writeup Synthesizer | all prior outputs + the repository itself | `process_writeup.md` (this file) |
| 5 | Product Designer & UX Architect | `research_ux_audit.md`, `design_tokens.json` | `02_research/product_design_direction.md`, `05_design_system/` |
| 6 | UI Designer | all of the above | `06_ui_design/` (8 HTML screens + `app.js` + `foundations.css`), `08_landing_page/` |

Stage 6's brief, written early, described its own output as Figma frames. That plan changed during execution — the actual deliverable is hand-written HTML/CSS/JS, built directly against the Stage 3 token file, with `app.js` wiring up the interactive parts of the prototype. `README.md` §3 describes this same pipeline compressed into five higher-level phases (Audit → Research & positioning → System foundation → Build → QA) rather than one row per agent file; the two accounts describe the same work at different granularity, not two different projects.

**Why staged files, not one generation:** splitting research, positioning, and system decisions into separately-reviewed markdown artifacts means each stage's output is inspectable before the next stage builds on it. Stage 3's token file doesn't just produce a palette — it explicitly notes that its `actionRequired` token exists *because* Stage 1's audit flagged a specific role-boundary gap. That link only exists because Stage 1's reasoning was captured as text Stage 5 and 6 could actually read, not held as ephemeral context in one long generation.

**What this pipeline is not:** it isn't a multi-agent orchestration system with agents spawning agents autonomously. It's one model, run six times, with the discipline of writing structured intermediate artifacts to disk and reviewing each one before the next stage starts.

---

## 2. Automation vs. Human Design Judgment

Three concrete places where the process caught or corrected a default the model would otherwise have shipped:

### Visual grid choice — bento over the 3-card default
Left unprompted, a feature-section generation defaults to three symmetric cards with matching icons — the brief names it explicitly as an anti-pattern. This was ruled out *before generation*, during Stage 2's research pass: live search on B2B SaaS feature-section patterns produced a sourced finding that a uniform grid reads as generic unless tile size encodes real priority (`research_landing_cro.md` §1.4). That finding became a constraint the copy and layout were built against: the White-Labeled Portals feature — the one that maps to the buyer's actual highest-stakes pain point — gets the large tile; the other two are visibly secondary.

### Accessibility — the token file's amber/emerald problem
The brief hands over `#F59E0B` (amber) and `#10B981` (emerald) as status colors with no contrast guidance. Stage 3 computed actual WCAG relative-luminance contrast for both against white:

- Amber-500 on white: **2.15:1** — fails AA (needs 4.5:1 for text)
- Emerald-500 on white: **2.54:1** — fails AA

Darker `-700` variants were derived and verified before being written into the system:

- `amber-700` (`#B45309`) on white: **5.02:1** — passes AA
- `emerald-700` (`#047857`) on white: **5.49:1** — passes AA

Both weights now exist in `design_tokens.json` under `color.primitive.status`, explicitly annotated by use — 500-weight for dots/tints only, 700-weight for text — and the derived color is the one actually shipped in `foundations.css`, not just declared in the token file.

### UX and security architecture — the role-boundary error in the MVP
The MVP screenshot shows two live, editable dropdowns in the employee's case view — a status selector and a priority selector — controls the brief itself says belong exclusively to HR. Stage 1's audit calls this out as its top-severity finding, and it's the reason Stage 3's token file includes a dedicated `actionRequired` semantic token, distinct from ordinary status color, so Stage 6's build has a structural way to tell the employee "HR needs something from you" *without* giving them a control that changes ticket state.

**The general pattern across all three:** the model's default output isn't unusable, but it's underspecified — it produces the median answer unless something forces it to check that median against either evidence (CRO research) or a hard constraint (accessibility math, a stated permission model). The value the process adds is putting that check *before* the artifact is generated, not applying it as editing after the fact.

---

## 3. Base Design System Adaptation Strategy

The design-system decision drew on **shadcn/ui as a structural and interaction reference** — its component set (dropdown, select, dialog, tabs) already matches the interaction set this screen needs, and its theming approach (CSS-variable-driven) maps conceptually onto a token file with no translation layer in *principle*. It is a reference, not a build dependency: the actual implementation is hand-written CSS with its own naming (`06_ui_design/foundations.css`, `08_landing_page/landing.css`) — there is no Tailwind, no Radix, and none of shadcn's own token names anywhere in the repository. Every value in `design_tokens.json` would need remapping to actually compile against shadcn's theme layer; nothing here does that today, and the token file's own language has been corrected to stop implying otherwise.

shadcn's *default* aesthetic — small radii, subtle shadows, muted-neutral grays, system-font stack — is close to the opposite of Meridian's brand direction, which is the point: the token overrides are where that gap gets closed:

| shadcn/ui default | Meridian override | Where it's enforced |
|---|---|---|
| System font stack (e.g. Geist/Inter) | **Outfit**, single typeface for headings and body | `typography.fontFamily.primary` |
| `rounded-lg` cards (~8px) | **24px** card radius | `radius.semantic.card` → `radius.primitive.xl` |
| Mixed button shapes/radii per variant | **One** full-pill button style, `9999px`, system-wide | `radius.semantic.button`, `component.button.primary` |
| Soft default shadows on cards | **Flat** — `elevation.none` on all cards; one subtle shadow reserved for dropdowns/modals only | `elevation.none` / `elevation.overlay` |
| Sidebar as its own dark/neutral panel (the common admin-shell pattern shadcn examples ship with) | **No panel** — sidebar sits directly on the page canvas | `component.sidebar.background` is a literal reference to `color.semantic.background.canvas`, not an independent value |

That last row is the one worth calling out as a deliberate architectural choice: the brief's "ONE HARD NO" (no dark sidebar panel) is enforced at the token-reference level. `component.sidebar.background` doesn't get its own hex value — it points at the same token as the page body, so a future edit that tried to darken the sidebar would have to break that reference on purpose, a visible, reviewable change rather than a quiet drift.

---

## 4. Time & Efficiency Metrics

All six stages happened in this session and are measured against actual turn count and task complexity — there is no separate "estimated, happens later" phase, because the build already exists in the repository rather than being a Figma file planned for afterward.

| Stage | What happened | Approx. time |
|---|---|---|
| 1 — UX audit | Heuristic evaluation of MVP screenshots against Nielsen heuristics + RBAC principles | ~15–20 min |
| 2 — CRO & positioning | Live web research (headline specificity, CTA psychology, bento grids, multi-tenant trust signals), full landing-page copy | ~30–40 min |
| 3 — Design tokens | Palette extraction, WCAG contrast computation, primitive→semantic→component token architecture | ~25–35 min |
| 4 — Process writeup | Cross-referencing prior outputs and the repository itself for citable claims | ~10–15 min |
| 5 — Product design direction | Information architecture, screen inventory, component requirements from the audit | ~20–30 min |
| 6 — UI build | 8 HTML screens + `app.js` interactivity + landing page, built directly against the token file | ~2.5–3.5 hrs |
| **Total** | | **~4–5.5 hrs** |

This lines up with the brief's own framing — traditionally a week of work, achievable in "around a day, without straining" with a real pipeline. Stage 6 is the largest single share of the time because it's real, working markup and script logic, not a static visual comp — every interactive path (search, validation, drag-and-drop state, filter persistence) had to actually work, not just look plausible in a screenshot.

---

## 5. On This Document's Own History

The version of this document originally submitted described a four-stage pipeline ending in manual Figma work, sourced from the plan in `01_agents/`'s early prompts rather than from the repository's final state. Two of those prompts (`01_agents/05_product_designer.md`, `01_agents/06_ui_designer.md`) genuinely did describe Figma as the target output at the time they were written — the plan was real, it simply changed during execution, and nothing in the original pipeline re-ran the writeup stage against the *result* rather than the *plan*. `01_agents/04_process_writer.md` has since been corrected to require inspecting the actual repository state — agent count, build artifacts, and README's own account — before drafting, specifically so this document can't drift from the work again the same way.

---

## Where This Pipeline Would Break, If It Did

The weakest link in this process is Stage 2's competitive research. The Zendesk/Intercom/JSM/PeopleForce patterns cited in `research_landing_cro.md` are drawn from live web search and general product knowledge of those tools' current UX conventions, not from fresh screenshots of their live requester-side interfaces taken during this session. With browser automation and more time, the next step before finalizing the visual design would be pulling current screenshots of at least one of those four products' actual requester view, to confirm the cited patterns (status-as-read-only, chat-bubble sender attribution) are still accurate rather than remembered.
