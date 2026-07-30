# Component Architecture — Meridian HR Requests (Employee Role)

**Prepared by:** Component Architect
**Inputs:** `02_research/product_design_direction.md`, `02_research/research_ux_audit.md`, `03_tokens/design_tokens.json` (v1.1.0)
**Note on inputs:** `01_agents/04_component_architect.md` does not exist in this project as of this writing — this document is built from the component/state/output requirements given directly in this task's instructions, cross-checked against the two research documents and the token file.
**Purpose:** This is the handoff from product logic to the UI Designer phase. It defines every reusable component the Requests flow needs — anatomy, variants, states, and the exact token path each visual property binds to. No screens are composed here; screens are an arrangement of the components below.

**Hard constraint governing this entire document:** every color, spacing, radius, and type value cited below is a path into `03_tokens/design_tokens.json`. Nothing here introduces a new value. Where a token doesn't exist for something this flow needs, that's called out as a gap for the token architect, not silently invented.

---

## 1. Application Shell Components

### 1.1 Sidebar Navigation
**Purpose:** Global wayfinding across Overview / People / Documents / Requests / Knowledge / Account. The single component most responsible for the brief's "ONE HARD NO" — it must never acquire a background of its own.

**Anatomy:**
| Part | Notes |
|---|---|
| Logo mark | `logo_sign.svg`, top of sidebar |
| Nav item list | Icon + label pairs, one per section |
| Active indicator | Pill-shaped background behind the current item |
| Account footer | User email (truncated), role label, "Sign out" |

**Variants:** None — one sidebar, one configuration. (No collapsed/rail variant is scoped by the brief; desktop only.)

**States (per nav item):** Default · Hover · Active/Current · Focus-visible

| State | Token |
|---|---|
| Item text (default) | `component.sidebar.textDefault` |
| Item text (active) | `component.sidebar.textActive` |
| Icon (default) | `component.sidebar.iconDefault` |
| Icon (active) | `component.sidebar.iconActive` |
| Active pill background | `component.sidebar.activeBackground` |
| Focus ring | `component.focusRing.color` / `.width` / `.offset` |

**Token references:** `component.sidebar.background` (= `color.semantic.background.canvas`, a direct reference, not an independent value), `spacing.semantic.componentGap` (item spacing), `typography.scale.bodyMedium` (item labels), `radius.semantic.badge` (active pill, full radius for a pill shape).

**Figma structure:** `Shell/Sidebar` (auto-layout frame, vertical) → `Shell/Sidebar/NavItem` (variant component, properties: `State = Default|Hover|Active`, `Icon` as instance-swap) → `Shell/Sidebar/AccountFooter`.

**Usage rules:**
- Never apply a fill other than `color.semantic.background.canvas` to the sidebar frame. If a designer needs to darken it "just a little," that request should be rejected at the token layer, not styled around in Figma.
- The nav item labeled "Requests" and the H1 on the page it opens must be the identical string. This is not a style note — `research_ux_audit.md` finding #6 names the current build's "Requests" nav opening a page titled "Cases" as a specific defect.

---

### 1.2 Page Header
**Purpose:** Replaces the current build's floating, ungrouped breadcrumb (`research_ux_audit.md` finding #7) with one structural component that owns the page's identity: where you are, what this section is for, and the primary action.

**Anatomy:** Breadcrumb (`← Company name`) · Icon + H1 · Supporting one-line description · Primary action slot (right-aligned)

**Variants:** `WithPrimaryAction` (Requests list — carries "New request") · `Plain` (Request detail — no header-level primary action; the composer is the primary action surface there)

**States:** Static — no interactive states of its own; children (breadcrumb link, button) carry their own.

**Token references:** `typography.scale.h1` (title), `typography.scale.bodyLarge` (description), `color.semantic.text.primary` (title), `color.semantic.text.secondary` (description, breadcrumb), `spacing.semantic.pageMargin`, `spacing.semantic.componentGap` (internal rhythm between breadcrumb/title/description).

**Figma structure:** `Shell/PageHeader` (auto-layout, vertical, fixed internal gap bound to `componentGap`) with a nested `Shell/PageHeader/Breadcrumb` and an optional slot for `Controls/Button/Primary`.

**Usage rules:**
- Breadcrumb, icon, title, and description must live in one auto-layout frame with token-bound spacing — never four independently-positioned layers, which is exactly how the current build's disconnected breadcrumb happened.

---

### 1.3 Foundational Controls
Defined once here; every other section in this document references these by name rather than re-specifying them.

**Button — Primary**
- **Purpose:** The single CTA style for the entire system, per the brief's explicit constraint.
- **States:** Default · Hover · Active/Pressed · Disabled · Focus-visible
- **Token references:** `component.button.primary.background/.backgroundHover/.backgroundActive/.backgroundDisabled`, `.text/.textDisabled`, `.radius` (= `radius.semantic.button`, full pill), `.paddingX/.paddingY`, `.typography` (= `typography.scale.bodyMedium`).
- **Figma structure:** `Controls/Button/Primary`, variant property `State = Default|Hover|Active|Disabled`.
- **Usage rule:** This is the only filled button component in the library. A second filled-button variant is not a design option — emphasis is size and placement only.

**Button — Text Link**
- **Purpose:** Every secondary action (Cancel, "View all," Log In-equivalent).
- **Token references:** `component.button.textLink.text/.textHover`, background `transparent`.
- **Figma structure:** `Controls/Button/TextLink`, variant property `State = Default|Hover`.
- **Usage rule:** No border, no fill, no radius token applied — it must be visually incapable of being mistaken for a second button style.

**Input — Text Field**
- **Token references:** `component.input.background/.border/.borderFocus/.radius` (= `radius.semantic.input`, 12px), `.text/.placeholderText`, `.paddingX/.paddingY`.
- **Figma structure:** `Controls/Input/TextField`, variant property `State = Default|Focus|Disabled|Error` (Error state token gap noted in §9).

---

## 2. Request List Components

### 2.1 Request Card
**Purpose:** The single most-repeated component in the flow — one card per request in the list. Must let an employee triage without opening anything, per `product_design_direction.md` §4.

**Anatomy:**
| Part | Notes |
|---|---|
| Needs-you accent | Left-edge or dot accent, only rendered when relevant |
| Title | Request subject |
| Status badge | Plain-language employee status (see §3.1) |
| Last-activity timestamp | Relative or absolute, right-aligned |

**Variants:** One structural variant; visual state is entirely driven by the status badge variant it contains (see 3.1). Never carries a priority indicator — `product_design_direction.md` §1 and `design_tokens.json`'s `priority.usageNote` both exclude priority from employee-facing surfaces.

**States:** Default · Hover · Selected (currently open in the detail pane) · Focus-visible

**Token references:** `component.requestCard.background/.border`, `component.requestCard.needsYouAccent` (= `color.semantic.employeeStatus.waitingForYou.accent` — only applied when status is Waiting for you), `component.requestCard.titleTypography` (= `typography.scale.h3`), `.metaTypography` (= `typography.scale.caption`), `radius.semantic.card`, `spacing.semantic.cardPadding`.

**Figma structure:** `List/RequestCard` (variant component, properties: `Status = WithHR|WaitingForYou|Resolved|Closed`, `Selected = True|False`).

**Usage rules:**
- The needs-you accent is the *only* attention-drawing element allowed at list level. No second visual signal (bold title, colored background fill on the whole card, etc.) competes with it — one card, one accent mechanism, consistent with the "single owner" principle in `product_design_direction.md` §2.
- Never render the status badge inside this card as anything resembling a control (no chevron, no dropdown affordance) — this is the list-level enforcement of the audit's top-severity finding.

### 2.2 List Filter Tabs
**Purpose:** Replaces the current build's `Open / Resolved / All` tabs with the action-oriented grouping recommended in `product_design_direction.md` §4.

**Variants (tab labels):** `Needs you` · `All`

**States (per tab):** Default · Selected · Hover

**Token references:** `color.semantic.background.surfaceSelected` (selected tab background), `color.semantic.text.brand` (selected tab label), `color.semantic.text.secondary` (unselected), `typography.scale.bodyMedium`, `radius.semantic.badge` (pill-shaped tab group, consistent with the button/badge pill language).

**Figma structure:** `List/FilterTabs` (horizontal auto-layout) → `List/FilterTabs/Tab` (variant, `State = Default|Selected|Hover`).

**Usage rule:** Exactly two tabs. Do not reintroduce raw-status tab names (Open/Waiting/Resolved/Closed as separate tabs) — that reproduces the triage burden this component exists to remove.

### 2.3 Search Input
**Purpose:** Reuses `Controls/Input/TextField` (§1.3) with a leading search icon. Per `product_design_direction.md` §7, must search message content, not only titles — a data/backend requirement noted here because it affects what the input's placeholder copy should promise ("Search requests" not "Search titles").

**Token references:** Identical to §1.3 Input — no new tokens.

### 2.4 List Container
**Purpose:** Scroll region holding Request Cards, ordered with Waiting-for-you requests first regardless of recency (`product_design_direction.md` §4).

**Token references:** `spacing.semantic.componentGap` (gap between cards), `spacing.semantic.pageMargin` (container inset).

**Figma structure:** `List/Container` (vertical auto-layout, gap bound to `componentGap`).

**Usage rule:** Ordering logic (needs-you first) is a component behavior, not a visual toggle — do not build a manual "sort by" control for this in the Employee role; the brief scopes triage as automatic, not a task handed to the employee.

---

## 3. Request Detail Components

### 3.1 Status Badge
**Purpose:** The read-only, glanceable state indicator — the direct structural fix for `research_ux_audit.md`'s critical finding (editable status/priority dropdowns in the current build).

**Variants:** `WithHR` · `WaitingForYou` · `Resolved` · `Closed` — exactly the four employee-facing states defined in `product_design_direction.md` §3 and `design_tokens.json`'s `color.semantic.employeeStatus`. There is no fifth "In Progress" variant in this component — Open and In Progress are pre-collapsed upstream of this component, per the token file's `revisionNotes`.

**States:** Static display only. This component has no hover, focus, active, or disabled state, because **it is not interactive.** That absence is intentional and load-bearing — do not add an `onClick` or a chevron affordance to this component under any circumstance.

**Token references:**
| Variant | Background | Text | Dot/Border |
|---|---|---|---|
| WithHR | `employeeStatus.withHr.background` | `employeeStatus.withHr.text` | `employeeStatus.withHr.dot` |
| WaitingForYou | `employeeStatus.waitingForYou.background` | `employeeStatus.waitingForYou.text` | accent: `employeeStatus.waitingForYou.accent` |
| Resolved | `employeeStatus.resolved.background` | `employeeStatus.resolved.text` | `employeeStatus.resolved.dot` |
| Closed | `employeeStatus.closed.background` (transparent) | `employeeStatus.closed.text` | `employeeStatus.closed.border` |

All paths above are shorthand for `color.semantic.employeeStatus.*`. Shape: `component.badge.radius` (full pill), `.paddingX/.paddingY`, `.typography` (= `typography.scale.caption`).

**Figma structure:** `Detail/StatusBadge`, variant property `Status = WithHR|WaitingForYou|Resolved|Closed`. No other variant axis.

**Usage rules:**
- This component must never be built from, or swapped for, a Figma dropdown/select component, even visually. If a UI Designer reaches for a select-style asset here, that's the single most severe deviation this document can flag.
- `Closed` renders with `background: transparent` and a visible `border` — the only badge variant that is outlined rather than filled, deliberately, so it reads as archived rather than ambient-active (see `design_tokens.json` revisionNotes 3).

### 3.2 Progress Tracker (optional companion)
**Purpose:** Richer, purely visual alternative sitting alongside the Status Badge inside the detail view — Submitted → With HR → (Waiting, conditional) → Resolved. Never replaces the Status Badge; only supplements it.

**Anatomy:** Step dot × N, connector line between each.

**States (per step):** Complete · Current · Upcoming

**Token references:** `component.progressTracker.stepColors` → `color.semantic.progressTracker.stepComplete/.stepCurrent/.stepUpcoming` and `.connectorComplete/.connectorUpcoming`; `component.progressTracker.stepSize` (8px, deliberately small — this component is a companion, not the primary indicator).

**Figma structure:** `Detail/ProgressTracker` (horizontal auto-layout) → `Detail/ProgressTracker/Step` (variant, `State = Complete|Current|Upcoming`).

**Usage rule:** Purely decorative/informational — no click targets, no tooltips implying interactivity.

### 3.3 Action-Required Callout
**Purpose:** The direct implementation of `research_ux_audit.md`'s top recommendation — the one moment in the entire flow that's allowed to visually interrupt the calm baseline.

**Anatomy:** Icon · Message ("HR needs more information from you," or similar, sourced from the actual HR ask) · Optional inline "Reply" affordance pointing focus to the composer.

**States:** Present / Not present — this is a conditional component, not a component with visual states. It only ever renders when status = `WaitingForYou`; it does not have a "resolved" visual variant of its own because it simply stops rendering once resolved.

**Token references:** `color.semantic.actionRequired.background/.accent/.text` (an alias of `employeeStatus.waitingForYou` — same visual language as the Status Badge in that state, per the token file's explicit "one treatment, three placements" design decision), `radius.semantic.card` (banner shares the card radius family), `spacing.semantic.cardPadding`.

**Figma structure:** `Detail/ActionRequiredCallout` (single variant — no `State` property; visibility is a layer toggle driven by data, not a design variant).

**Usage rule:** Exactly one visual treatment exists for "your turn" across the entire product — this banner, the Status Badge's `WaitingForYou` variant, and the Request Card's needs-you accent all draw from the identical token trio. Do not introduce a second "urgent" color anywhere in this flow.

### 3.4 Attachments Summary Panel
**Purpose:** Persistent, scroll-independent list of every file in the request, so an employee doesn't have to scroll a long thread to re-find a document (`product_design_direction.md` §4).

**Anatomy:** Panel label ("Files in this request") · Attachment Chip × N (§5.3, read-only/no-remove variant here) · Empty inline message when no files exist yet.

**Token references:** `typography.scale.h3` (panel label), `component.attachmentChip.*` (see §5.3 — reused, not redefined), `color.semantic.text.secondary` (empty inline message, borrowing the same neutral tone as `emptyState.noResultsForFilter` rather than a new empty-state component — see §9 for why a third full empty-state component was deliberately not created here).

**Figma structure:** `Detail/AttachmentsSummary` (vertical auto-layout).

### 3.5 Closed Notice Banner
**Purpose:** Resolves `research_ux_audit.md` finding #9 — the current build's silent ambiguity about what happens when a message is sent into a closed case.

**Anatomy:** Single-line notice ("This request is closed — sending a message will reopen it.")

**Token references:** `component.composer.closedNotice.background` (`neutral.100` — informational, not error-red, since reopening is an expected low-friction action per `product_design_direction.md` §3/§7), `.text`.

**Figma structure:** `Detail/ClosedNotice` — sits directly above the Composer when status = `Closed`.

**Usage rule:** Never pair this with a disabled composer. The composer must remain fully functional in the Closed state — this banner is informational, not a lock.

---

## 4. Conversation / Message Components

### 4.1 Message Bubble — Employee
**Purpose:** Renders the employee's own authored content, visually distinguished from HR — the direct fix for `research_ux_audit.md`'s "no message hierarchy between HR and employee" finding.

**Token references:** `component.messageBubble.employee` → `color.semantic.message.employee.background` (`brand.blue.50` tint — a tint, not a large solid fill, honoring the brief's "blue... not as a fill for large surfaces" constraint), `.text` (= `color.semantic.text.primary`); shape: `component.messageBubble.radius` (16px, `radius.primitive.lg` — deliberately distinct from the 24px card radius so bubbles read as content within a card, not as cards themselves), `.padding`, `.maxWidth` (`spacing.semantic.messageBubbleMaxWidth`, 560px), `.typography` (`typography.scale.bodyLarge`).

**Figma structure:** `Conversation/MessageBubble/Employee` — right-aligned within the conversation container by layout convention (alignment is a container-level auto-layout property, not a token).

### 4.2 Message Bubble — HR
**Purpose:** HR's authored content — same component family, opposite alignment and surface treatment.

**Token references:** `component.messageBubble.hr` → `color.semantic.message.hr.background` (`color.semantic.background.surface`, plain white), `.border` (`color.semantic.border.subtle`), `.text`. Shape/type tokens identical to §4.1.

**Figma structure:** `Conversation/MessageBubble/HR` — left-aligned by container convention.

**Usage rule (both bubble variants):** Message bubbles render only actual authored content. A status change, an assignment change, or any other system-generated event must never be rendered inside a Message Bubble component — that conflation is the root cause of `research_ux_audit.md`'s core finding. System-generated content always uses §4.3.

### 4.3 System Event Row
**Purpose:** Status-change / audit-log entries. The structurally separate component that fixes the audit's signal-to-noise finding by construction, not by styling a shared component differently.

**Anatomy:** Small icon · Event description ("Status changed to Resolved") · Timestamp

**Variants:** `Single` · `Grouped` (collapsed summary of N consecutive events, e.g. "Status updated 3 times," expandable) — required per `product_design_direction.md`'s long-conversation edge case and the token file's `component.systemEventRow.groupable: true`.

**Token references:** `color.semantic.message.systemEvent.text/.icon/.background` (transparent — no bubble chrome, ever), `typography.scale.caption`.

**Figma structure:** `Conversation/SystemEventRow`, variant property `Display = Single|Grouped`.

**Usage rule:** No card, no border, no bubble radius applied to this component under any variant — its entire job is to recede. If a System Event Row is visually competing with a Message Bubble for attention in a design review, that's a defect, not a style choice.

### 4.4 Conversation Feed Container
**Purpose:** Orders and groups Message Bubbles and System Event Rows into one coherent, readable thread; owns the collapsing behavior for consecutive system events.

**Token references:** `spacing.semantic.componentGap` (between distinct entries), `spacing.primitive.2` (tighter gap for consecutive same-sender bubbles, if grouped visually).

**Figma structure:** `Conversation/Feed` (vertical auto-layout, mixed children: `MessageBubble/Employee`, `MessageBubble/HR`, `SystemEventRow`).

---

## 5. Composer Components

### 5.1 Composer Root
**Purpose:** Where the employee authors a new request or a reply — the flow's primary authored-content surface.

**States:** Default (empty) · Focused · Drag-over · Closed-context (paired with §3.5, not a visual state of the composer itself)

**Token references:** `component.composer.background/.border`, `.borderDragOver` (= `color.semantic.border.focus` — reused rather than a new "drag" color, since both communicate the same "this is now an active target" meaning), `.radius` (= `radius.semantic.input`).

**Figma structure:** `Composer/Root` (variant property `State = Default|Focused|DragOver`).

**Usage rule:** The drag-over state must be a real, visible border/fill change on this component — not implied by placeholder copy. `research_ux_audit.md` finding #10 exists specifically because the current build only *claims* drag-and-drop in text.

### 5.2 Attach Control
**Purpose:** Explicitly actionable file-attach trigger — replacing the current build's plain text link (audit finding #4/#10, "Attach as a plain text link, not a button").

**Token references:** Uses `Controls/Button/TextLink` (§1.3) as its base, but paired with an icon — this is the one place a text-link component is expected to read as more actionable than a bare caption, achieved via the icon pairing, not a new button style.

**Figma structure:** `Composer/AttachControl`.

### 5.3 Attachment Chip
**Purpose:** Filename/size preview, shown both queued (pre-send, in the Composer) and already-sent (inline in a message, and in the Attachments Summary Panel, §3.4) — entirely absent from the current MVP.

**Variants:** `Queued` (has a remove control) · `Sent` (read-only, no remove control — used in §3.4 and inline in message bubbles)

**Token references:** `component.attachmentChip.background/.border/.icon/.text`, `.removeIcon/.removeIconHover` (Queued variant only; `.removeIconHover` = `status.red.500`, the one place this red token is used in the Employee-role UI), `.radius` (= `radius.semantic.chip`, full pill).

**Figma structure:** `Composer/AttachmentChip`, variant property `Mode = Queued|Sent`.

### 5.4 Send Button
**Purpose:** Commits the composed message. Reuses `Controls/Button/Primary` (§1.3) directly — this is not a distinct component, it's a placement instance.

**Usage rule:** Must never render in the muted/low-contrast style the current build's Send button uses (audit finding #11, "Send button reads as disabled"). When the field has content, the button uses `component.button.primary.background` at full value — no separate "ready" treatment exists because the default *is* the ready treatment; only `Disabled` (empty field) drops to `.backgroundDisabled`.

### 5.5 Category Chip / Selector
**Purpose:** Optional, request-creation-only categorization (Benefits / Payroll / Documents / Leave / Other), recommended in `product_design_direction.md` §3 as something the requester — not HR — is best positioned to set, so it does not cross the role boundary the way a priority field would.

**Token references:** `component.categoryChip.background/.text/.radius` — deliberately neutral (`neutral.100` / `textMuted`), never a status hue, so it can never be visually confused with a real status badge.

**Figma structure:** `Composer/CategoryChip`, used only inside the Request Creation flow, never inside an existing request's detail view.

---

## 6. Empty States

### 6.1 Empty State — No Requests Yet
**Purpose:** First-touch experience; must sell the feature, not just announce absence (`product_design_direction.md` §5).

**Anatomy:** Icon in a tinted circle · Headline · One supporting line · Primary CTA ("New request") · Secondary text-link to Knowledge base.

**Token references:** `component.emptyState.noRequestsYet.iconBackground` (`brand.blue.50`), `.iconColor` (`brand.blue.500`) — the one empty-state variant permitted to use brand color, deliberately, because it's the inviting/CTA-forward case. `typography.scale.h2` (headline), `typography.scale.bodyLarge` (supporting line), `Controls/Button/Primary` for the CTA.

**Figma structure:** `Empty/NoRequestsYet`.

### 6.2 Empty State — No Results For Filter
**Purpose:** A search or filter returned nothing — a categorically different situation from §6.1 and must not share its component (`product_design_direction.md` §4 explicitly warns against this shortcut).

**Anatomy:** Icon in a neutral circle · Headline ("No requests match your search") · "Clear filter" text-link action.

**Token references:** `component.emptyState.noResultsForFilter.iconBackground` (`neutral.100`), `.iconColor` (`neutral.400`) — deliberately neutral, not brand-tinted, to read as a state rather than an invitation.

**Figma structure:** `Empty/NoResultsForFilter`.

**Usage rule (both variants):** These are two separate Figma components, not one component with a "variant" toggle between them — the anatomy genuinely differs (CTA vs. clear-filter action), and collapsing them into one flexible component is exactly the shortcut this section exists to prevent.

---

## 7. Component State Matrix

Consolidated view of every stateful component and the token(s) that drive each state. Components with no interactive states (Status Badge, Progress Tracker, Action-Required Callout, System Event Row) are intentionally excluded — their absence from this table is itself a usage rule: nothing should be added to make them interactive.

| Component | Default | Hover | Focus-visible | Active/Selected | Disabled |
|---|---|---|---|---|---|
| Button — Primary | `interactive.primaryDefault` | `interactive.primaryHover` | `component.focusRing.*` | `interactive.primaryActive` | `interactive.primaryDisabledBackground` / `.Text` |
| Button — Text Link | `text.brand` | `brand.blue.600` | `component.focusRing.*` | — | `text.disabled` |
| Input — Text Field | `component.input.border` | — | `component.input.borderFocus` | — | `text.disabled` fill, reduced opacity |
| Sidebar Nav Item | `sidebar.textDefault` / `.iconDefault` | subtle background lift (non-tokenized — see §9 gap) | `component.focusRing.*` | `sidebar.textActive` / `.iconActive` / `.activeBackground` | n/a |
| Request Card | `requestCard.background/.border` | subtle background lift (see §9 gap) | `component.focusRing.*` | `background.surfaceSelected` | n/a |
| List Filter Tab | `text.secondary` | subtle lift | `component.focusRing.*` | `background.surfaceSelected` / `text.brand` | n/a |
| Composer Root | `composer.background/.border` | — | `composer.border` → `border.focus` | `composer.borderDragOver` (drag-over, not a click state) | n/a |
| Attachment Chip (Queued) | `attachmentChip.*` | `removeIconHover` (remove icon only) | `component.focusRing.*` (remove icon) | — | n/a |

---

## 8. Figma Naming Conventions

**Pattern:** `Category/ComponentName/Variant` — matching the section groupings in this document exactly, so a UI Designer can navigate the Figma component list using this file as the index.

**Categories used:** `Shell/` · `Controls/` · `List/` · `Detail/` · `Conversation/` · `Composer/` · `Empty/`

**Variant properties:** Use Figma variant properties (not separate detached components) for anything listed as a "Variant" or "State" above — e.g. `Detail/StatusBadge` is one component with a `Status` variant property carrying four values, not four separate components named `StatusBadgeWithHR`, `StatusBadgeWaiting`, etc.

**Boolean vs. variant properties:** Use a boolean property for binary conditions (`Selected = True/False` on Request Card); use a variant (enum) property for anything with 3+ mutually exclusive states (`Status` on Status Badge, `Mode` on Attachment Chip).

**Icon slots:** Any component with a swappable icon (Sidebar Nav Item, Empty State) exposes it as an instance-swap property named `Icon`, not a nested, non-swappable vector layer.

**Examples, drawn directly from this document's components:**
- `Shell/Sidebar`, `Shell/Sidebar/NavItem`, `Shell/PageHeader`
- `Controls/Button/Primary`, `Controls/Button/TextLink`, `Controls/Input/TextField`
- `List/RequestCard`, `List/FilterTabs/Tab`, `List/Container`
- `Detail/StatusBadge`, `Detail/ProgressTracker/Step`, `Detail/ActionRequiredCallout`, `Detail/ClosedNotice`
- `Conversation/MessageBubble/Employee`, `Conversation/MessageBubble/HR`, `Conversation/SystemEventRow`
- `Composer/Root`, `Composer/AttachmentChip`, `Composer/CategoryChip`
- `Empty/NoRequestsYet`, `Empty/NoResultsForFilter`

---

## 9. Strict Design Rules

Non-negotiable constraints, each traceable to the brief, the audit, or the token file — not house style preference.

1. **No new colors, spacing, radii, or type styles.** Every value in this document is a path into `design_tokens.json`. If a component in the eventual UI needs a value this file doesn't define, that's a token-file gap to raise with the token architect — not something to eyeball in Figma.
2. **Status is never a control.** `Detail/StatusBadge` has no click state, no chevron, no hover affordance. This is the single highest-priority rule in this document, directly enforcing `research_ux_audit.md`'s critical finding.
3. **Priority is never shown in this build.** No component in this document renders `color.semantic.priority.*`. Those tokens exist in the file for a future HR-role interface only.
4. **One CTA style, system-wide.** `Controls/Button/Primary` is the only filled button. Emphasis is achieved by size and placement, never a second filled variant.
5. **The sidebar has no background of its own.** `component.sidebar.background` is a reference, not a value — enforce this at the component level by never overriding the fill in an instance.
6. **Message content and system events never share a component.** `Conversation/MessageBubble` renders only authored human content; `Conversation/SystemEventRow` renders only machine-generated log entries. No shared "timeline item" component that flexes between the two — that conflation is the root cause this architecture exists to fix.
7. **Two distinct empty states, never one flexible component.** `Empty/NoRequestsYet` and `Empty/NoResultsForFilter` are separate components with genuinely different anatomy.
8. **The Closed state never disables the composer.** It gets an informational banner (`Detail/ClosedNotice`) instead — replying is how a closed request reopens.
9. **The action-required visual language appears in exactly one form.** `Detail/ActionRequiredCallout`, `Detail/StatusBadge`'s `WaitingForYou` variant, and `List/RequestCard`'s needs-you accent all draw from `employeeStatus.waitingForYou` / `actionRequired` — never a second "urgent" hue introduced anywhere in this flow.
10. **Nav label parity.** Any component displaying the section name ("Requests") must match the page's own H1 exactly — enforced as a content rule on `Shell/Sidebar/NavItem` and `Shell/PageHeader`.

**Open gap, flagged rather than silently patched:** the hover states for `List/RequestCard`, `List/FilterTabs/Tab`, and `Shell/Sidebar/NavItem` (noted as "subtle background lift" in §7) don't yet have a dedicated token in `design_tokens.json` — v1.1 defines `background.surfaceSelected` for the *active/selected* state but not a distinct, lighter hover-only tone. Recommend the token architect add a `background.surfaceHover` token (a fainter tint than `surfaceSelected`) before these components are built in Figma, rather than having a UI Designer improvise a one-off hover value.
