# Product Design Direction — Meridian HR Requests (Employee Role)

**Prepared by:** Agent 5 — Product Designer & UX Architect
**Inputs:** `brief.pdf`, `research_ux_audit.md`, `research_landing_cro.md`
**Purpose:** This is the handoff between research and pixels. It defines product logic, states, information architecture, and component requirements for the Requests flow — not layout, not typography, not spacing. Every decision below traces back to a specific line in the brief or a specific finding in the audit; where I've made a call the research didn't hand me pre-decided, I've said so and said why.

---

## 1. Product Understanding

**Who the employee is.** Not an HR professional, not a power user, not someone who thinks in tickets. They're an employee at one of the outsourcing firm's client companies — a person who opens this product a handful of times a year, usually because they need something specific: a certificate, a leave approval, a copy of their contract, a benefits question. Per the brief, this is explicitly "the lightest role, with no back-office complexity" — the product should feel that light to use, not just be architecturally simple under the hood.

**What problem they're solving.** Today, per the brief, this is an email: "when will my certificate be ready," "I would like to take leave in May," "I cannot find my contract," "my bank details changed." An email has no status, no confirmation it was seen, and nothing to check back against except scrolling a thread. The employee isn't trying to "manage a case" — they're trying to get an answer and know where things stand without having to ask twice.

**What Meridian HR should help them accomplish:**
- Ask HR something once, with confidence it was received and someone will see it.
- Check back later and immediately know: is this still with HR, or is something expected of me?
- Provide information or a document when HR asks for it, without hunting for where to reply.
- Look back at old requests as a personal record ("did I already ask about this policy") without them cluttering the active view.
- Do all of this without learning any vocabulary specific to how the outsourcing firm's internal team works.

**What the employee should NOT manage.** This is the load-bearing constraint for everything downstream, and it's not a style preference — it's the audit's top-severity finding. Per the brief: *"Triage, assignment, priority and status changes happen on the HR side... The employee follows their request rather than managing it."* Concretely, that means:
- **Status** is never a control. The employee never sets Open/In Progress/Waiting/Resolved/Closed — they only ever read it.
- **Priority** (Low/Normal/High/Urgent) is an HR triage concern with no meaning to the requester. It should not be prominently shown, and it is never editable by the employee, per `research_ux_audit.md` §1 and the `priority.usageNote` already established in the token work.
- **Assignment** is largely invisible to the employee. Showing "Assigned to Unassigned," as the current build does, tells the employee something is broken or ignored when it isn't — it's exposing an internal staffing detail with no requester-facing value. If assignment is surfaced at all, it should be a soft trust signal ("HR is on it"), never a raw field name.

The mental model this section should teach, end to end: **you talk, HR acts, the screen tells you whose turn it is.** Everything in this document optimizes for that model being obvious within the first few seconds of looking at any screen in the flow.

---

## 2. Core Design Principles

1. **Employee communicates, HR manages operations.** Every control in this flow either lets the employee say something (message, attachment, new request) or shows them something (status, history) — nothing lets them operate the ticket. Directly enforces `research_ux_audit.md` §1.

2. **Conversation is the primary content; the audit trail is supporting material.** The current build gives a status-change log line the same visual weight as a human sentence. This flow inverts that: what a person wrote is always the loudest thing on screen; what the system logged is always the quietest. From `research_ux_audit.md` §3 (signal-to-noise ratio finding).

3. **Status explains progress, not internal workflow.** The employee doesn't need to know the difference between "Open" and "In Progress" — both mean the same thing to them: *HR has it, you don't need to do anything.* Plain-language, collapsed status display over exposing the raw state machine, per the Zendesk/Intercom pattern in `research_ux_audit.md` §5.

4. **Every visible control must have a clear, single owner.** If it's on screen, it must be unambiguous who acts on it. This is why status/priority disappear as controls, and it's also why the composer is never ambiguous about what happens when you use it (see the Closed-state edge case in §7).

5. **The interface's job is to answer "do I need to do anything right now?"** — and to answer it loudly exactly once per request, not ambiently all the time. Most of the lifecycle should be calm; the one moment HR is waiting on the employee should visually interrupt that calm, not blend into it. Directly derived from the audit's closing recommendation in "What This Means for the Design Pass."

6. **One request, one branded space, no shared-tool feeling.** `research_landing_cro.md` builds the entire buyer pitch around each client company getting a portal that "looks like it was built for them specifically — not a shared tool with their name pasted on top." That promise has to be true inside the product the employee actually uses, not just on the marketing page selling it to their employer. The Requests flow should never look like a shared vendor console with this employee's name in the corner.

---

## 3. Employee Request Lifecycle

The underlying data model has five statuses (Open, In Progress, Waiting, Resolved, Closed). The employee-facing lifecycle below maps onto those, but is not a 1:1 skin over them — two states are deliberately collapsed, and two more are UI moments that don't correspond to a status value at all. Each is called out below.

### Empty State
*No status — this is a list-level condition, not a request state.*
- **User goal:** Understand this is where you go to ask HR something, and feel invited to start rather than confused by a blank screen.
- **Information needed:** None yet. The screen's job is to explain the section's purpose in one line and remove any doubt about what to do next.
- **Main UI emphasis:** A single, clear "New request" action. Secondary: a pointer toward the Knowledge base for common questions that don't need a request at all — a genuinely self-service option shown before asking someone to file something, echoing the CRO research's own framing of the knowledge base as answering "the question before it gets asked."
- **Available actions:** Create a request. Nothing else competes for attention here.

### Creating a Request
*Not a status — a compose flow that precedes "Open."*
- **User goal:** Describe the need clearly enough that HR can act without a round trip just to clarify what was meant.
- **Information needed:** A short description of the request (the message itself is the primary field — this should feel like writing a message, not filling out a form) and, optionally, an attachment. I'd recommend a lightweight, optional category chip (Benefits / Payroll / Documents / Leave / Other) to help HR route it — this is not in the brief's raw data model, and it's worth flagging as a recommendation rather than a given: unlike priority or status, categorizing your own question is something the requester is the best-positioned person to do, so it doesn't cross the role boundary the way a triage field would.
- **Main UI emphasis:** The message field, full width, generous. Attachment affordance visible from the first frame, not discovered later.
- **Available actions:** Submit (single CTA button), Cancel (text link, not a second button style, per the brief's single-CTA constraint).

### Submitted (transient confirmation)
*Underlying status: Open. A UI moment, not a distinct status.*
- **User goal:** Trust that the message actually went somewhere. This anxiety is real and currently unaddressed — the MVP gives no feedback loop at all.
- **Information needed:** Brief confirmation, then immediate handoff into the request detail view already showing the request in its "With HR" state — no dead-end confirmation screen requiring an extra click to see what happens next.
- **Main UI emphasis:** A short, unobtrusive confirmation (e.g. inline banner), then the detail view.
- **Available actions:** None required; the employee is already looking at the live request.

### HR Reviewing ("With HR")
*Underlying status: Open or In Progress — deliberately collapsed into one employee-facing label.*
- **Design decision, stated explicitly:** Open and In Progress are meaningfully different for HR's internal queue and meaningfully identical for the employee — both mean "you don't need to do anything." Rather than exposing both as separate badges, this flow shows one plain-language state, something like **"With HR."** This directly follows Principle 3 and the Zendesk-pattern finding in the audit. If the product team later needs the employee to see the Open/In Progress distinction, that's a reversible decision — but nothing in the research supports it being useful to them today.
- **User goal:** Confirm the request is being handled and know nothing is expected of them.
- **Information needed:** Current state label, plus a last-updated timestamp so a request that's sat for a while doesn't read as abandoned.
- **Main UI emphasis:** Calm and ambient. No callout, no urgency treatment — deliberately, because nothing is actually required. This is the resting state of the product; it should look like it.
- **Available actions:** The employee can still add a message or attachment proactively (composer stays available), but nothing prompts them to.

### Waiting for Employee Response ("Your turn")
*Underlying status: Waiting. The single most important state in this document.*
- **User goal:** Understand exactly what HR needs and provide it in one pass.
- **Information needed:** HR's actual question or ask, foregrounded as the most prominent content on the screen — not buried beneath status-change log lines, which is exactly how the current build fails this moment.
- **Main UI emphasis:** A distinct, high-attention callout — not the same visual language as the ambient status badge used in "With HR." This is the direct product implementation of the audit's top recommendation: replace the easy-to-miss WAITING badge with something that actually tells the employee an action is expected. This state should also surface at the **list level**, not only inside the detail view — an employee with three open requests needs to see which one needs them without opening each one.
- **Available actions:** Reply (composer emphasized, possibly auto-focused on open), Attach.

### Employee Reply (in-progress moment)
*Not a distinct status — the act of responding, typically from within Waiting.*
- **User goal:** Give HR what they asked for, ideally in one message, and get immediate confirmation the action registered.
- **Information needed:** HR's original ask should stay visible while composing the reply — don't make the employee scroll away from the question to answer it.
- **Main UI emphasis:** Composer prominent, attachment control real (not a placeholder string, per the audit's input-area findings).
- **Available actions:** Send. Immediately after sending, the "your turn" callout must visibly clear and the state must visibly shift back to "With HR" — the current build gives zero feedback that an action changed anything, which is exactly the ambiguity this state exists to resolve.

### Resolved
*Underlying status: Resolved.*
- **User goal:** Confirm the actual question got an actual answer — not just that a status flipped.
- **Information needed:** The resolution should always be paired with a visible message from HR. A bare status change with no accompanying content (which the current build allows) isn't a resolution the employee can evaluate.
- **Main UI emphasis:** A positive, low-key confirmation treatment (success/green family) plus a soft, optional prompt — something like "Did this answer your question?" — rather than a hard dead-end.
- **Available actions:** Reply (to follow up or reopen) or do nothing, which should lead naturally toward Closed.

### Closed
*Underlying status: Closed.*
- **User goal:** Reference a finished request later. This is a personal record, not an active task.
- **Information needed:** Full conversation history remains visible and readable — nothing is hidden or deleted — but the visual treatment recedes rather than competing with active requests.
- **Main UI emphasis:** Muted/archived, not the bright "success" treatment used for Resolved. Worth flagging for the visual pass: Resolved and Closed are different *moments* to the employee (one is "we just fixed it," the other is "this is old business") even if the current token system gives them the same badge color per the brief's literal spec — if that reads as insufficiently distinct once it's on screen, it's worth a second look with the token architecture rather than assumed as fixed.
- **Available actions:** A single, low-friction way back in. Directly resolving the audit's flagged ambiguity (finding #9 — no affordance for messaging into a closed case): the composer stays visible, relabeled ("This request is closed — sending a message will reopen it"), and sending a reply *is* the reopen mechanism. No separate "Reopen" button is needed — one action, one clear consequence, consistent with Principle 4.

---

## 4. Information Architecture

**Requests list.** The entry point and the only place an employee sees all their requests at once. Its job is triage the current build doesn't do: default ordering should surface anything in "Waiting for you" state first, regardless of recency — that's the one thing this product should never make the employee hunt for, per Principle 5.

**Request detail.** The single-record deep-dive: conversation, current state, and available actions for exactly one request. This is where all seven lifecycle states above actually render.

**Conversation area.** The primary content region per Principle 2. Holds only what people actually wrote — the original request and every reply, employee and HR, visually attributed to whoever sent them.

**Status/progress area.** Deliberately separate from the conversation area, not just differently styled within it. Its job is to be glanceable *without reading a single message* — someone should be able to tell "With HR" from "Waiting for you" from "Closed" from across the room. This is the direct structural fix for the audit's finding that the current build mixes state metadata and conversation into one undifferentiated feed.

**Attachments.** Given the brief's own examples of what employees actually need HR for — a contract, a certificate, updated bank details — attachments aren't a minor feature of this screen, they're close to the point of it. Beyond appearing inline in the message that carries them, they need a persistent, dedicated summary (a small "Files in this request" list) so an employee doesn't have to scroll a months-old thread to re-find a document HR sent them weeks ago.

**Empty states (plural, not singular).** Two distinct conditions that must not share one generic component: "you have no requests at all" (first-touch, should sell the feature) versus "no results for this filter/search" (should offer to clear the filter, not re-explain what the section is for). Conflating them is a common shortcut that reads as lazy the moment a real user hits the second case.

**Closed request handling.** Closed requests stay in the product — they're the employee's own record — but shouldn't dilute the default view. The current build's Open/Resolved/All tab structure is a reasonable pattern worth *keeping* in spirit, but I'd reframe it around Principle 5 rather than raw status: something like **Needs you / All**, rather than status-named tabs that make the employee do the mental work of knowing which statuses count as "needs my attention."

---

## 5. Screen Inventory

| # | Screen | Purpose |
|---|---|---|
| 1 | Requests — empty state | First-touch experience for an employee with no requests yet; must sell the feature, not just explain it's empty. |
| 2 | Requests — list, populated, mixed states | The default working view; validates the "needs you first" ordering and the plain-language status labels at realistic density (4+ items, mixed statuses). |
| 3 | Requests — list, empty search/filter result | Distinct from #1; confirms the two empty states don't collapse into one lazy component. |
| 4 | Request creation flow | The compose moment — recommend a drawer/overlay rather than a full page navigation, since filing a request is meant to be quick and low-ceremony, not a context switch away from the list. |
| 5 | Request detail — "With HR" | The resting/ambient state; most requests will spend most of their life here — needs to read as calm, not empty or stalled. |
| 6 | Request detail — "Waiting for you" | The single most important screen in this inventory — validates that the action-required callout is genuinely unmissable against the calm baseline established in #5. |
| 7 | Request detail — Resolved | Validates that a resolution always reads as an answer, not a bare status flip. |
| 8 | Request detail — Closed | Validates the muted/archived treatment and the "reply to reopen" composer relabel. |
| 9 | Request detail — long conversation (QA screen) | Not a new state, but a necessary screen in its own right: verifies system-event grouping/collapsing actually keeps a heavily-updated thread readable at realistic volume, not just in a 2-message mockup. |

---

## 6. Component Requirements

| Component | Purpose |
|---|---|
| **Navigation** | Global wayfinding across Overview / People / Documents / Requests / Knowledge / Account. Must sit directly on the page canvas — no dark panel of its own, per the brief's explicit constraint and `research_ux_audit.md` §2. The nav label and the page's own H1 must use the identical noun ("Requests" everywhere) — the current build's "Requests" nav item opening a page titled "Cases" is a named finding, not a style note. |
| **Request card (list item)** | Scannable summary of one request: title, plain-language status, last-activity time, and a legible "needs you" treatment when applicable — replacing the current build's unexplained status dot (audit finding #8). Never displays priority. |
| **Status indicator** | Read-only, always. Never renders as a dropdown or any control-like affordance — this is the direct fix for the audit's top-severity finding. Plain-language labels only ("With HR," not "In Progress"). |
| **Progress tracker** | An optional, richer companion to the status indicator inside the detail view — a linear Submitted → With HR → (Waiting, conditional) → Resolved sequence, borrowed from the Intercom pattern cited in `research_ux_audit.md` §5. Purely visual, never interactive. |
| **Message bubble** | Renders actual human conversation content only. Must visually distinguish employee vs. HR (alignment and/or color), and must be visually heavier/more prominent than system-event rows — the direct fix for the audit's signal-to-noise finding. |
| **System event (log row)** | Represents status-change / audit-trail entries. Visually subordinate to message bubbles by design — smaller type, muted color, no bubble chrome — and groupable when consecutive (e.g., "Status updated 3 times," expandable) so a long history doesn't drown the conversation. This is a genuinely separate component from the message bubble, not a variant of it; the current build's core failure is treating them as the same thing. |
| **Composer** | Where the employee writes a new request or a reply. Needs a real drag-and-drop state (not just placeholder copy claiming the capability), an attach control styled as clearly actionable rather than a plain text caption, and a context-aware label for the Closed state ("sending a message will reopen this request"). |
| **Attachment preview** | Two contexts: what's queued to send in the composer (filename, size, remove control, before sending — entirely absent from the current build) and what already exists in the thread (surfaced both inline and in the persistent Attachments summary from §4). |
| **Empty state component** | Two variants, not one: "no requests yet" (inviting, CTA-forward) and "no results for this filter" (neutral, offers to clear the filter). |
| **Buttons** | Exactly one filled/pill CTA style system-wide, per the brief's single-CTA constraint. Every secondary action (Cancel, "View all," etc.) uses a text-link treatment — never a second button shape competing for prominence. |
| **Inputs** | Text fields and the optional category selector at creation. Always paired with a visible label — this is a self-service product for an occasional, non-technical user, not an internal tool where ambiguous fields get tolerated. |

---

## 7. Edge Cases

**Employee opens a closed request.** Composer stays visible, clearly relabeled to state that a reply reopens the request. No separate "Reopen" button — one mechanism, one consequence, per Principle 4. Directly resolves the ambiguity flagged in `research_ux_audit.md` finding #9 (a message sent weeks after closure with no UI acknowledgment of what it did).

**HR requests more information.** This *is* the Waiting state (§3). The specific ask must be the most visually prominent thing on the screen the moment the employee opens the request — not one line among several status-change entries, which is how the current build buries it today.

**Employee attaches a large document.** The current build gives no feedback here at all — there's no attachment UI to fail. This flow needs: visible upload progress in the composer, and a clear inline error near the attach control if a file exceeds whatever limit engineering sets (not a specification I'm making here — that's a backend constraint, not a design one — but the *requirement that failure is visible and explained* is a design requirement).

**No requests exist.** Covered in §3/§5 as the Empty State, restated here because it's this product's single most common first impression for a newly onboarded employee — it needs to explain the feature's value in one glance, not just confirm there's nothing to see.

**Multiple requests exist (list at realistic scale).** The list needs to hold up well beyond the four items shown in the current screenshot — pagination or infinite scroll, and the existing search bar (worth keeping) needs to search message content, not just titles, since an employee is far more likely to remember what they asked than the exact title they typed weeks earlier.

**Long conversations.** This is where the system-event grouping component (§6) stops being a nice-to-have and becomes load-bearing — a request with many status changes and many replies needs its log entries collapsed by default, or the conversation becomes unreadable exactly at the point where being readable matters most.
